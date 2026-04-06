# V1 Proposal

**Note:** _all changes are made as of commit 02c149c9a9e5a22b6735f2f0a6609e5a76b6ee56. The change to make queue a first-class citizen was deemed unnecessary, what's there works fine and is convenient enough. The rest are done! They target version 0.10 for now, and V1 when things have settled for that._

EntroQ has been at v0 for a long time, now, and has been incorporated into several production environments, notably for DARPA programs such as MediFor, D3M, and LogX. As it has aged, it has become evident that some of the original choices are not as relevant or sensible as they once were, and version 1 will give us a chance to simultaneously break source-level backward compatibility while guaranteeing future backward compatibility within the minor updates that will happen for version 1.

Note that even though source-level compatibility is expected to change, *API-level* compatibility (e.g., gRPC) is *not* expected to break.

A few things that need to be revisited:

- The use of UUID as the only allowed ID is to be deprecated. It is too rigid.
- Queue information is required everywhere because of RBAC, so it will become a first-class member of all structures and constructors.
- The names of some convenience methods, such as `AsChange` are awkward and may change.

Note that, because these changes will go from v0 to v1, there is no need, indeed it would be needlessly cumbersome, to change the Go import path. Such a change is only necessary [as of version 2](https://blog.golang.org/v2-go-modules). We are permitted to break compabitility in v0 projects, then must retain compatibility in v1 and beyond. From v2 and onward, the import path is required to change, but we are likely very far from that point. The EntroQ system API and design has worked very well for its intended use case, needing only very slight awkward changes to expand greatly into new functionality, so this is a place for the project to make a few small course corrections, not major advancements.

## UUID

The use of UUID was intended to make the question about "what is a valid ID" disappear: make a task, don't bother caring about what the ID should look like, and it is basically guaranteed to be unique for your use case.

There are, however, very valid reasons to want something more flexible than a UUID as a task ID, including tying tasks to other database entries. For example, it may be useful to have a task's ID be related to the hash of some file content that its work represents. Allowing the ID to be flexible provides users the ability to generate interesting systems with multiple data stores more easily. It is possible to pre-create task IDs already, allowing those IDs to be stored in databases in a fault-tolerant order (create ID, create database entry for later filling, create task that triggers fill), but it is also often convenient to have IDs take on whatever shape they might.

We propose here to change the ID value type from `uuid.UUID` to `string`, and to include a default implementation of an ID string comprised of 16 random hex characters when no ID is specified.

### Consequences

Changing the UUID will affect many pieces of the system, in particular:

- The data type will change from `uuid.UUID` to `string`.
- A new default ID function will be provided in `entroq.go`.
- An override option for new IDs will be provided in `entroq.go`.
- The `worker.go` implementation will need to change to use strings.
- The PostgreSQL back-end will need to change the column's data type *and* have code for migrating from v0 types when v1 is run against an existing table.

### Benefits

UUIDs are actually quite cumbersome, and lower-case hex strings are quite a bit more readable in general, as they are familiar to users of git and docker. Lower-case hex strings are a typical hash representation, and are used as IDs ubiquitously.

Furthermore, making ID strings more flexible for users allows them to specify different types of IDs in the same system, e.g., by prefixing an ID with its type or purpose. So long as IDs are globally unique, what those IDs are, precisely, is unimportant.

## Queue Info

The introduction of RBAC into the EntroQ gRPC service necessitated that queue information be added in places that it had not been needed previously. In the original system, `Claim` operations obviously required explicit queue specifications, but among `Modify` operations, only `Insert` and `Change` required queues; `Delete` and `Depend` did not: a task ID and version was sufficient in those cases.

The introduction of RBAC created a need for *every* operation to have an associated queue or set of queues, so that determinations about queue-level authorization could be made *before* the system itself was queried. This meant that the `TaskID` type suddenly needed to carry around information about the queue in which the ID was expected to be found.

As nearly all operations on EntroQ require knowledge of specific queues anyway, this is not an issue in practice. However, because of an attempt to make operations backward-compatible, the `Queue` field of `TaskID` is set via an option, instead of as a first-class function parameter.

### Consequences

Changing the queue name to be a first-class citizen of `TaskID` means that `NewTaskID` will have a new signature, and the `WithIDQueue` option will be removed.

This will impact any user of `NewTaskID`. The impact is expected to be small to non-existent, however, because most production of a `TaskID` is done through its originating task, using the `IDVersion` method, which sets the queue transparently.

Similarly, changes to the way that deletions and dependencies are specified in `Modify` would result from this proposed change. However, creating a task deletion is *also* generally done through the task itself, using the `AsDeletion` method on the task, and this also properly sets the queue name in the ID structure.

This is expected to have only very slight impact, and provided that standard worker code is used, the impact will be close to zero.

### Benefits

Queue information should always have been part of the ID structure, but there hadn't been a real use for it. This corrects that, and should be a strictly positive (though slight) change.

## Convenience Names

Convenience methods such as `AsDeletion` and `AsChange` are very useful and are the standard way of interacting with tasks when making modifications to them. However, the `AsChange` name in particular is quite awkward. Consider the following ways of specifying a task change:

Basic, top-level:
```go
_, _, err := eq.Modify(ctx, Changing(task, QueueTo("foo")))
```

Convenience:
```go
_, _, err := eq.Modify(ctx, task.AsChange(QueueTo("foo")))
```

It's a small thing, but the first one reads better: "modify, changing task queue to foo" reads better than "modify task as change queue to foo".

The proposal here is to use `Changing` instead of `AsChange`, which results in the following:

```go
_, _, err := eq.Modify(ctx, task.Changing(QueueTo("foo")))
```

This now reads better: "modify task, changing queue to foo".

The impact of this is much more user-visible and will impact existing code, precisely because this is the normal way of interacting with a modification of a task. It may be determined that this is too big a change for too little value, however.

For `AsDeletion`, there just doesn't seem to be a nice way to write that. Perhaps something like `DeletingIt` would be a good name:

```go
_, _, err := eq.Modify(ctx, task.DeletingIt())
```

It just feels awkward to me, though, which is one of the reasons that this part of the proposal might never attain escape velocity. There's no obvious way to make it "right" across the board.