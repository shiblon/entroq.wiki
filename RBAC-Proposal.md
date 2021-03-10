# RBAC Proposal

## CURRENT STATUS

This proposal is implemented, with example Open Policy Agent configuration, in [Pull Request 25](https://github.com/shiblon/entroq/pull/25). The details look a little different than what is found in this document, but the essential characteristics are the same.

EntroQ was altered to speak directly to Open Policy Agent, sending it a special `authz.Request` and accepting an `authz.AuthzError`. Some core OPA modules are available, as well as examples of how to provide them with what they need (a username and a list of allowed queue specs for the current user).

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

Standard facilities for getting an appropriately structured error from an `error` type (`errors.Is` and `errors.As`) can be used to obtain structured data for the error, and its string representation lays out the queues and actions that were disallowed when the error is not `nil`.

### OPA Query

An OPA query will consist of enough information that a user can be allowed or disallowed from performing a particular task. This will include the following information (which will be represented in the `proto` file, and sent as JSON):

- Authorization Context / User information
  - Authorization token(s) from gRPC context (e.g., HTTP headers sent from gRPC client libraries)
- `Request` (as above)
  - Indicates a set of queues or queue patterns, each with a list of desired actions.
  - Note that actions do not perfectly mirror requests. Things like "depend" are really "read" actions, and changes from one queue to another are "delete" and "insert" actions from an authorization point of view.
  - It may be worth considering adding a `Work` constant, as well, since workers always need to do all of `Claim`, `Change` (for refresh), and `Delete`, and these are common enough that making them easy to specify is likely worth the effort.

In all of these cases, access will in all cases be mediated at the queue level, not the task level: if a user has access to do something to a queue, that user has access to do it to all tasks within that queue.

The response to an OPA request will look much like the request: a list of queues and their actions that were not allowed. An empty list indicates authorization success.

When communicating such errors back to the client over gRPC, the status will be converted to an appropriate gRPC error code, and the details will be added as they are now for `Modify` errors, allowing the client library to convert them to easily-inspected structures, as is currently done with `Modify`.

## Envoy

It turns out that Envoy has an OPA filter, where it can capture gRPC and forward it to OPA for decision-making. This seems, on the surface, to mean that the EntroQ service itself does not need any changes to support RBAC: so long as access is determined by static factors, not by dynamic system state (such as the presence or absence of a particular queue), then access can be managed before traffic comes to the service itself.

The allure of Envoy is strong because of this, but unfortunately a gRPC-based system will struggle in that environment: Envoy would need access to the proto definitions, and would need to know how to unpack those structures by field. Envoy does support gRPC communication with OPA, but from what is available in documentation and examples, it appears that this is limited to API communication itself, not communication of protobuf structure with attached descriptors that would allow for name-based reflection on the protocol buffer.

This, unfortunately, rules out Envoy as complete solution without modifying EntroQ: the easiest way to manage passing information about the user (tokens) and desired actions (request, as above), is to add that minimal functionality to the EntroQ `qsvc`: it can intercept requests, pull tokens from the context, and assemble an authorization request for an OPA lookaside. This compromise seems like a reasonable one in this situation, eliminating an additional proxy from the requirements, requiring only an OPA service sidecar.

## OPA

When using OPA, particularly from Go code, there is a question of how to deploy it. It has Go libraries that work faster without network round trips to a separate service, which seems attractive.

That said, getting code into OPA while also allowing for

- flexibility in authz token handling
- flexibility in data sources (permissions structures, indicating what users are allowed to do)
- robustness in reconfiguration when configs and data change

makes it better to start with a more standalone OPA setup. The only configuration that EntroQ needs to know about is the formulation of the authorization request, which can be similar for many systems, including an internal one. When using OPA within Go directly, many standard facilities have to be reimplemented, such as metrics, file reload, etc.

### Division of Concerns

EntroQ is responsible for two things:

- Pass authorization header information to OPA from the gRPC Authorization context, and
- Compose and produce an OPA `input` message containing what the user is requesting access to.

Users deploying OPA are then responsible for the remaining things:

- Getting user/role data into OPA (including config refreshes), and
- Determining whether the authorization request should be satisfied, and if not, why not.

To this end, a set of OPA Rego files are provided that do foundational work:

- Functions for comparing queue names/patterns and action lists.
- A standard module for producing appropriately-shaped results for authorization queries.

Within the standard modules that provide queue comparison functions and result formatting, there are a couple of hooks that system deployers can engage:

- A method for determining the username.
- A method for parsing the data indicating what people are able to do.
- Optionally, a completely different way of working with roles, bindings, etc.

The point is that, so long as a deployer can write basic Rego to convert a token into a username, and a username into a list of allowed `QueueSpec`-shaped structures, then their work is done.

Among other things, this allows system deployers to use all kinds of strategies for getting data into the system and keeping it updated, all natively in OPA. Similarly, we do not tie them to a specific kind of data shape for those permissions. They can just use usernames, they can have roles, they can do more complicated role/user/rolebinding techniques, etc. It's up to them.

We provide a default approach to data that can be included and used, as well.
