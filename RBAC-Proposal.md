# RBAC Proposal

## Introduction

There are often situations where access to EntroQ should be restricted to certain users. One may want, for example, to only allow certain users to claim from a certain queue, while allowing other users to add tasks to that queue, but not to delete them.

This implies that a role-based access control mechanism should be in place for EntroQ, which minimally allows for

- Authorization information to be passed with each request
- Controls based on actions (e.g., modify-insert, claim, list) and objects (e.g., queue equality, queue pattern match, system stats)

Ideally, this system will stand the test of time, allowing for changes in security policies without constantly editing the EntroQ code itself, and allowing multiple authentication systems to be used for producing authorization for a given user or group.

## Design

To ensure flexibility and some degree of standardization, the [Open Policy Agent](https://openpolicyagent.org) will be supported, and authorization tokens will be accepted in the gRPC context as opaque values passed on to a running agent as configured in service flags.

The Open Policy Agent (OPA) is fairly flexible: it can accept relatively arbitrary queries and produce relatively arbitrary results. In this design, we define the shape of those queries and results, and leave the implementation of policy rules to the OPA configuration, which is up to the system user to determine.

### Errors

Currently, a `Modify` action in EntroQ can only (typically) fail due to connectivity or dependency errors: if any of the referenced task ID/Version pairs are not present, a dependency error is returned. With the introduction of RBAC, a new set of authorization errors will need to be allowed and understood, as well. As the `DependencyError` is simply a Go `error` with additional information obtained using type assertions, sending a new kind of error with its own additional context will not be difficult, nor will it interfere with backward compatibility.

The basic data structures in play look like this:

```go
// Action is an authorization-style action that can be requested (and
// allowed or denied) for a particular queue spec.
type Action string

const (
	Claim  Action = "CLAIM"
	Delete Action = "DELETE"
	Change Action = "CHANGE"
	Insert Action = "INSERT"
	Read   Action = "READ"
	All    Action = "ALL"
)

// Request conatins an authorization request to send to OPA.
type Request struct {
	// Authz contains information that came in with the request (headers).
	Authz *AuthzContext `json:"authz"`
	// Queues contains information about what is desired: what queues to
	// operate on, and what should be done to them.
	Queues []*QueueSpec `json:"queues"`
}

// AuthzContext represents per-request authz information. It can ideally come in many
// forms. The first supported form is a "token", such as from an Authorization
// header.
type AuthzContext struct {
	// An HTTP Authorization header is split into its type and credentials and
	// included here when available.
	Type        string `json:"type"`
	Credentials string `json:"credentials"`

	// Never use this in practice. This allows the user to be set directly for testing.
	// The code checks for this and creates an error if present, unless
	// specifically allowed for testing.
	TestUser string `json:"testuser"`
}

// QueueSpec contains information about a single queue (it is expected that
// only one match string will be specified. Behavior of multiple specifications
// is not necessarily well defined, and depends on policy execution order.
type QueueSpec struct {
	// Exact match queue string.
	Exact string `yaml:",omitempty" json:"exact,omitempty"`
	// Prefix match queue string.
	Prefix string `yaml:",omitempty" json:"prefix,omitempty"`
	// Actions contains the desired things to be done with this queue.
	Actions []Action `yaml:",flow" json:"actions"`
}

// AuthzError contains the reply from OPA, if non-empty. An empty UnmatchedQueues field implies
// that the action is allowed.
type AuthzError struct {
	User string `json:"user"`
	// Failed contains the queue information for things that were not
	// found to be allowed by the policy. It will only contain the actions that
	// were not matched. If multiple actions were desired for a single queue,
	// only those disallowed are expected to be given back in the response.
	Failed []*QueueSpec `json:"failed"`
}
```

### OPA Query

An OPA query will consist of enough information that a user can be allowed or disallowed from performing a particular task. This will include the following information (which will be represented in the `proto` file, and sent as JSON):

- User information
  - Authorization token(s) from gRPC context (e.g., HTTP headers sent from gRPC client libraries)
- Endpoint information
  - QueueStats
    - Queue query
  - Tasks
    - Queue query
  - Modify
    - Insert queues
    - Delete queues
    - Modify queues
    - Dependency queues
    - Whether the claimant ID is overridden
  - Claim
    - Queue query (pattern or list)

In all of these cases, the endpoint is the verb (list tasks, modify tasks, claim from queues, get stats, etc.) and the queue queries represent the objects of those endpoints. Access will in all cases be mediated at the queue level, not the task level: if a user has access to do something to a queue, that user has access to do it to all tasks within that queue.

The Modify endpoint is special, in that it can be used by administrators to, for example, delete tasks that are currently claimed by another client. These procedures are typically accomplished by spoofing the claimant ID for those tasks, so the presence of a claimant ID override in a modify endpoint will also be sent to the OPA service, allowing policies to be crafted that allow dangerous things to be done by a subset of users that can normally access the relevant queues.

The response to an OPA request should contain enough information that software can react sanely without parsing error messages. For example, if a Modify procedure fails because a dependent queue cannot be read, that should be listed in a structured way in the error output.

Allowed actions all look the same: a simple "OK" response suffices in those cases. Disallowed actions are what need special attention. It is proposed here that we reuse the `DependencyError` structure, and that a field be added to it to indicate that the action was unauthorized, as opposed to structural. The dependency error protobuf currently contains enums for all basic operations (insert, delete, change, depend) and for claim failures. An additional `READ` entry is proposed so that dependency errors can be returned from read-only endpoints like QueueStats and listing operations like Tasks. When the `READ` value is present in a dependency error, it can list the queues that were disallowed for that read operation, with any reasons that the OPA configuration indicates should be returned.

Thus, an OPA response would be structured as a protobuf containing a `ModifyDep` for details. A message like the following might suffice:

```proto
enum AuthorizationStatus {
  ACCESS_OK = 0;
  ACCESS_DENIED = 1;
}

message AuthorizationResponse {
  AuthorizationStatus status = 1;
  ModifyDep details = 2;
}
```

It would be expected to return a JSON version of these protos, and the server code would deserialize that into proto objects to determine what happened.

When communicating such errors back to the client over gRPC, the status will be converted to an appropriate gRPC error code, and the details will be added as they are now for `Modify` errors, allowing the client library to convert them to easily-inspected structures, as is currently done with `Modify`.

## Envoy

It turns out that Envoy has an OPA filter, where it can capture gRPC and forward it to OPA for decision-making. This means, importantly, that the EntroQ service itself does not need any changes to support RBAC: so long as access is determined by static factors, not by dynamic system state (such as the presence or absence of a particular queue), then access can be managed before traffic comes to the service itself.

This proposal, including when considered in light of the [[Claim Pattern Proposal]], is directly in line with this kind of RBAC approach: every access decision can be made before the system is ever queried, including for patterns. This means, among other things, that decisions made based on queue prefixes can exclude any patterns that use wildcards in those prefixes.

In other words, it is fine that `/ns=*/path` be rejected when `/ns=mynamespace/path` is otherwise accepted by OPA: it is impossible to determine whether the wildcard matches something that should be rejected without querying the queues themselves. Therefore, exact-match access determination makes sense in all cases, and the two above examples would be considered "not a match".

Because there are many authentication approaches, it is advantageous to avoid pushing authentication knowledge into EntroQ itself, leaving that to systems that are designed to be flexible and to proxy to the system.