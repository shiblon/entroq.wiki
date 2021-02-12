UPDATE: implemented here https://github.com/shiblon/entroq/pull/24

# Worker Retries Proposal

The worker concept has become a valuable and central abstraction on top of the EntroQ primitives. The ability to claim with renewal, and to handle common error types like "move to another queue" has proven to be so convenient that it can be considered foundational behavior.

A common need that is not yet addressed in this scenario is that of retries. Sometimes a worker will claim a task, discover that it cannot fulfill it at this time, and save it for a later attempt. In these situations, it is necessary to track the number of attempts so far made, so that exceeding a maximum number causes the task to finally be moved into an error queue for further study and possible forced retries.

This document proposes a plan to make retries a first-class concept in EntroQ workers by adding an appropriate `Task` field that can track them without the need for deserialization, inspection, and re-serialization of possibly large values.

## Motivation

Currently, if a worker intends to implement retry logic, that is left up to the user. The user must ensure that the *value* inside the task has an appropriate `attempts` field (or similar), which it can then use to determine whether it has had enough after a certain number of retriable failures. This solution suffers from several shortcomings:

- It requires every value structure to contain a slot for retries, and possibly errors, which are not strictly part of the value, but part of the task's lifetime and metadata.
- If a task is moved into an error queue and it is desired to include information about the error itself, the value must be "wrapped" in a structure that can contain that error information, making it hard to see the value itself, and hard to unwrap the value for retries. That logic is tortured and feels unnecessary.
- It is extremely common to need a task retry mechanism. This should be part of the core functionality, allowing common lifetime metadata to be removed from the values, which ought to be more pristine and less aware of the fact that they are part of a task queue system.

## Basic Proposal

The proposal is as follows:

- add two fields to the Task structure: `Attempt` and `Err`,
- change the `MoveTaskError` behavior to not wrap the task value, but to instead use the new `err` field,
- add a `Worker` option that specifies maximum attempts allowed, possibly with backoff configuration,
- add a new `RetryTaskError` that increments `attempt` on a task, and modifies it in place,
- add a new `Modify` behavior that allows `attempt` to be reset when the task is moved, and make this available from `eqc`.

The change to `MoveTaskError` has a few consequences that must be considered. First, it is a breaking change. This means that code relying on the wrapped value behavior will need to change to

- No longer unwrap the value, and
- Get error information from the built-in task `Err` attribute instead.

A positive consequence of this change is that the task placed into the error queue *will have the same ID as the original task* and will retain other statistics like `Claims` and `Created`. This will make task tracing, and therefore debugging, that much simpler.

The breakage present in cases where tasks are moved to an error queue is deemed acceptable for v0 software, and the minor version of the software will be incremented for this change. Once the software reaches v1 status, breaking changes like this will require a major version increment.

This change is therefore proposed to fall under the v0.5 sequence.

## MoveTaskError behavior

Currently, when a worker receives a `MoveTaskError`, it does the following:

- Create a new task value containing the `Err` and `Task` fields.
- Serialize that entire value to bytes (now it has error information and the entire task serialized).
- Look up what error queue to dump it into, based on a provided mapping function (default is same queue + `/err`).
- Delete the original task and insert the error task in a single operation.

This is nice because it preserves the original task *in its entirety*, which might aid in debugging, and does allow the user to restore it exactly as it was, including with its original ID. This, however, is likely to be overkill, and comes with some drawbacks. Namely, information about modification times, claimant ID, number of claims, availability time, etc., are not typically needed in debugging. That said, in the new plan, they will still be available! Furthermore, attempting to run a task again by moving it out of the error queue is not supported in this regime: code must be written to unwrap the task and move it into the error queue.

In the new system, a `MoveTaskError` is handled thus:

- The task has its `Err` field populated,
- The error queue is looked up, and
- The task is moved into that queue.

This has the additional effect of incrementing the task's version number and modified time. All else remains the same. The ID is intact and the value is precisely as before, unchanged. Furthermore, the value does not go through any serialization steps: since it is unchanged, its bytes do not need to be inspected or modified. Other statistics also remain the same.

- RetryTaskError behavior

When a worker receives a new `RetryTaskError`, this contains an error message that can be added to the task for its next retry. Any previous `Err` values are discarded in favor of this new error (it's a retry, after all, and likely to be the same error as before). It was considered to make `Err` a list field that contains all previous errors, but this is likely to be unneeded, and logging should be used to determine what is actually wrong with the system. The task's error is intended to point debugging teams in the right direction, not to be a full diagnostic. Furthermore, a badly configured worker could result in unbounded task sizes, which do not play well with gRPC in extreme circumstances. Keeping the field as a single string helps to encourage sane behavior in this sense.

When this error is received, then, the following occur:

- The message from the RetryTaskError is stored in `Err` of the task,
- The `Attempt` field is incremented, and
- The task is modified in the queue.

All else about the task remains the same.

- Modify behavior

The `Modify` command needs to be updated to understand the new `Attempt` and `Err` fields in the `Task` structure. In particular, it is expected that commonly needed operations for a `Modify` "change task" operation would be

- Increment or reset `Attempt`
- Set or reset `Err`

Similarly, for a `Modify` "move to queue" operation, all of the above would also be needed. It is expected to be common for a user to want, for example, to move a task out of an error queue back into its originating queue while resetting `Attempt` and `Err` field to be at default zero values, triggering a "complete retry" of a task that was previously triggering errors, perhaps after some environmental issue in the system has been repaired.

It is proposed that the following `ChangeArg` be added to the existing list:

- `ErrTo`: Changes the `Err` field to the specified value
- `ErrToEmpty`: A convenience for `ErrTo("")`
- `AttemptToNext`: Add 1 to the `Attempt` field
- `AttemptToZero`: Reset `Attempt` to zero.

To update an attempt number within a worker, the following code could be used:

```go
cli.Modify(ctx, task.AsChange(
  ErrTo(theError),
  AttemptToNext(),
))
```

To move a task into an error queue, the following could be used:

```go
cli.Modify(ctx, task.AsChange(
  QueueTo(errQueue),
  ErrTo(theError),
))
```

To move a task *back out of* an error queue, the following would be used:
```go
cli.Modify(ctx, task.AsChange(
  QueueTo(originalQueue),
  ErrToEmpty(),
  AttemptToZero(),
))
```

Finally, `eqc` would have its `mod` command adjusted to accept flags that accomplish these things for a given task. It already supports queue movement. A new flag allowing `Err` and `Attempt` to be reset simultaneously would also be added, allowing it to be easily moved out of an error queue from the command line.