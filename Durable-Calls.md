# Durable Calls

A durable call is request/response work that must survive caller and receiver
restarts, permit cancellation, and clean up after permanent abandonment. It is
not a synchronous connection made longer-lived. It is a small protocol built
from ordinary EntroQ tasks, docs, queues, and atomic `Modify` operations.

Use this recipe when the caller must recover the outcome later or cancel work
without locating the process currently doing it. For one-way work, or a normal
pipeline entirely inside one EntroQ, regular task transitions are simpler.

The safety model is **at-least-once work, claim-version-fenced advancement, and
one caller-observed outcome**. Work performed by a receiver must still be replay-safe;
EntroQ makes the durable transition authoritative, not arbitrary external side
effects.

## The call frame

One logical call has a stable `call_id`, four durable objects, and one ephemeral
result queue:

| Object | Written by | Purpose |
|---|---|---|
| Caller task | Caller workers | Durable ownership of waiting for and consuming the outcome |
| Caller control doc | Caller side | Run/suspend/cancel desired state |
| Current receiver task | Receiver workers | Leased ownership of the current work phase |
| Receiver status doc | Receiver side | Durable phase progress and receiver liveness |
| Response queue | Receiver writes, caller consumes | Result value or optional cancellation acknowledgement |

Each side writes only its own doc and observes the other side's doc. The caller
worker claims its task and control doc together; the receiver worker claims its
current task and status doc together. This avoids two stale workers writing the
same channel after a lease handoff.

![Caller and receiver communication through control and status docs](images/durable-calls-two-document-channel.svg)

*Each side owns one durable document and observes the other. Document
disappearance is the terminal signal.*

Every task payload carries the call ID, both doc references, and the response
queue. It also carries deadlines, retention policy, result disposition, and any
authorization provenance the worker needs. Do not use the current receiver task
ID as a durable address: phase transitions delete it and insert a new task.

## Establish the frame atomically

The originating event creates all four durable objects in one `Modify`:

1. Insert the caller task and caller control doc.
2. Insert the initial receiver task and receiver status doc.
3. Give every object the same call ID and references.

Use deterministic setup identities derived from the call ID where ambiguous
client outcomes must be recoverable. Because establishment contains only
inserts, a collision means the frame already exists; the whole transaction
rolls back rather than creating a partial second call. Explicit task IDs are an
idempotence device here, not a general durable-reference convention.

If another worker task originates the call, its acknowledgement and creation of
the frame belong in that same `Modify`. There must never be a state in which the
originating task is gone but the call frame is absent.

## Advance receiver work in bounded phases

The receiver claims its phase task and status doc, reads the control doc, and
does one bounded, replay-safe phase. Progress is committed at phase boundaries;
the handler does not mutate a claimed doc in the middle of a worker run.

A non-final transition is one atomic operation shaped like:

```go
Modify(
    currentPhase.Delete(),
    status.Change(WithContent(nextStatus)),
    InsertingInto(nextQueue, WithValue(nextPhase)),
)
```

That operation deletes phase N, inserts phase N+1 (possibly for another worker
class), and updates and releases the same status doc. Receiver task and status
versions fence competing receiver attempts. The worker reads control
optimistically before work and at convenient boundaries, but ordinary progress
does not depend on the control-doc version. A cancellation or suspension race
may create one extra phase task; that task checks control before doing work.

Final success is likewise one operation:

```go
Modify(
    finalPhase.Delete(),
    status.Delete(),
    InsertingInto(responseQueue, WithValue(result)),
)
```

The result and status deletion therefore become visible together. Status-doc
disappearance is the receiver's terminal signal; the response queue says
whether success committed. The final operation deliberately does not depend on
the control doc. Like ordinary progress, terminalization is optimistic. If
cancellation races with final success, the caller has already abandoned the
outcome and the late result expires with the response queue.

Long phases may poll the control doc so they stop promptly. Polling controls
latency. Control is desired state, not a transaction lock on ordinary progress.

![Receiver work advancing through bounded phases](images/durable-calls-receiver-loop.svg)

*Each phase is bounded by a claimed task and the stable status doc. Ordinary
progress and terminal cleanup do not depend on control.*

## Wait and recover on the caller side

Caller workers share one logical caller-task queue. Any worker can reclaim a
call because the task contains the complete frame. While holding the caller
task and control doc, a caller worker periodically:

1. Tries to claim a result from the response queue.
2. Reads the receiver status doc for progress and terminal state.

When the status doc disappears, perform one final response claim:

- A response exists: success committed.
- No response exists: cancellation or deadline cleanup won.

On success, consume the response and acknowledge the caller task in the same
`Modify`; delete the control doc there as well. Product-specific publication
may need the [[Exactly Once Across Boundaries]] recipe if it cannot join that
transaction.

If a caller process crashes, its leases expire. Another caller worker claims the
same frame and resumes the wait on the same response queue. A synchronous HTTP
request may wait for convenience, but its connection is never the durable state.

![The caller's durable observation loop](images/durable-calls-caller-loop.svg)

*The caller reconstructs its wait from durable references. Timeouts are benign;
cancellation is an explicit mutation.*

![Fungible caller and receiver workers coordinated through EntroQ](images/durable-calls-worker-hub.svg)

*Caller and receiver workers are fungible. They coordinate through EntroQ
rather than direct process-to-process connections.*

## Cancel by changing durable state

Cancellation targets the control channel, not a receiver process. The caller
side deletes the control doc and normally deletes its caller task in the same
transition. A cancellation endpoint should route a request to the caller-side
owner (directly while it is local, or through durable work); it should not
force-edit a doc held by another worker.

The receiver notices the missing control doc while polling or before beginning
its next claimed phase. It then cooperatively stops and atomically deletes its
current task and status doc. An acknowledgement may be placed on the response
queue, but correctness does not require one: an abandoned acknowledgement is
harmless and expires with the queue.

For the caller and its UI, successful deletion of the control doc is immediate
logical cancellation: stop waiting and report the call as canceled. Receiver
quiescence and durable cleanup are eventually consistent, ordinarily converging
between roughly half a lease and one lease later. After logical cancellation,
any racing task, status doc, or result is garbage awaiting bounded collection.

This is intentionally cooperative cancellation. An external effect already in
progress cannot be rolled back by a queue; it must be idempotent, interruptible,
or reconciled by application code.

Cancellation is irrevocable. A deleted control doc is never recreated and a
canceled call ID is never reused. Because no later instruction can make cleanup
incorrect, cancellation does not need a control-doc fence. A late phase handoff
is harmless: the next worker observes cancellation before doing work, while a
late terminal result expires with the response queue.

## Suspend and resume reversibly

Suspension preserves caller interest and a durable continuation while releasing
the receiver task and lease. The control doc contains the caller's desired state
(`running` or `suspended`); the status doc reports the receiver's observed state
and, while suspended, holds a complete continuation task specification.

Normal progress remains optimistic. Transitioning into suspension is different:
it obeys a reversible instruction and therefore depends on the exact paused
control-doc version that the receiver observed. At a safe phase boundary, the
receiver attempts:

```go
Modify(
    currentPhase.Delete(),
    status.Change(WithContent(Suspended{
        Continuation: continuationTask,
    })),
    pausedControl.Depend(),
)
```

If suspension is observed before phase work begins, the continuation is the
current task. If it is observed after a phase completes, the continuation is the
next task the receiver would otherwise insert. The transaction deletes the
runnable task and leaves the status doc as the durable continuation; a suspended
call therefore occupies no worker or task lease.

Resume may revoke suspension between the receiver's observation and its commit.
In that race, `pausedControl.Depend()` fails atomically: neither the task deletion
nor the status update applies. Treat that dependency failure as an expected
`RetryError` with backoff. Configure the worker with a generous enough maximum
attempt count (`WithMaxAttempts`) that repeated suspend/resume races do not
quarantine valid work.

To resume, the caller reads the continuation from the suspended status doc and
performs one atomic modification:

```go
Modify(
    control.Change(WithContent(Running{})),
    InsertingInto(
        continuation.Queue,
        WithID(continuation.ID),
        WithRawValue(continuation.Value),
        WithSkipColliding(true),
    ),
)
```

If suspension committed first, the insertion restores the deleted task. If
resume won the race or is retried, the task already exists; the skippable
collision is discarded while the control-doc update still commits. The
insertion is not fenced on status: resume must be able to revoke a pause while a
receiver still holds that doc. A stale control-doc change remains an error. The
status doc stays `suspended` until the receiver claims the continuation and
reports `running`, so `control=running` with `status=suspended` naturally means
resume requested but not yet observed.

The governing rule is: **progress is optimistic; obedience to a reversible
instruction is fenced; irreversible terminal transitions are not.**

Pause and Resume handlers are idempotent setters, not literal invert
operations. Repeating the same desired state does not rewrite the control doc or
churn its version; Resume may still retry the skippable task insertion. Users
may alternate Pause and Resume freely: every committed request leaves a valid
state, commit order selects the resulting desired state, stale suspension loses
its exact-version fence, and duplicate resume insertion collapses on the stable
task ID. If the UI must preserve literal last-click order across overlapping
requests, it serializes commands or includes a monotonic client sequence.

![Suspend and resume state convergence under repeated requests](images/durable-calls-suspend-resume-races.svg)

*Desired and observed state converge safely. Idempotent setters absorb repeats;
exact-version fencing and stable task identity make alternating requests safe.*

## Retention and garbage collection

Permanent caller abandonment must have a finite cost. Apply EntroQ's `gc=` path
convention to:

- the ephemeral response queue,
- the primary keys of the control and status docs, and
- caller-task queues or retention buckets that may be abandoned.

Doc GC operates on a complete primary-key group, so all docs under a collected
control or status key disappear together. A live claim protects the group.

Retention ordering is part of the protocol:

- The control doc must outlive allowed receiver execution, unless its expiry is
  deliberately the call deadline and therefore means cancellation.
- The response queue must cover the caller recovery window.
- Status and caller-side state need enough grace for recovery and observability.
- No safety tombstone or idempotency record may expire while a retry can still
  arrive.

## Failure cases

- **Receiver crash:** its phase-task and status-doc leases expire; another
  receiver repeats the phase and only a version-valid commit advances it.
- **Caller crash:** another caller worker reclaims the caller task and control
  doc and reconstructs the wait from their payloads.
- **Cancellation races with success:** both terminal transitions may commit.
  The caller has abandoned the outcome, any late result is unobserved, and GC
  removes it.
- **Caller never returns:** receiver work may finish, while GC eventually removes
  the unconsumed result and remaining caller-side state.
- **Multi-stage work:** each phase deletes its task and inserts the next one;
  the stable docs and call ID carry continuity across queues and worker classes.

## What is worth abstracting

This protocol can support a library, but it is not yet one universal `eqlink`
transport. Reusable pieces include:

- call-frame naming and deterministic establishment,
- typed task/doc reference envelopes,
- receiver phase and final-commit builders,
- the caller's response-versus-status wait loop,
- suspension fencing and retention validation, and
- OpenTelemetry for caller-pool saturation and phase duration.

The library cannot decide how to split application work into replay-safe phases,
how cancellation reaches the caller-side owner, which authority crosses the
boundary, or how a product publishes a result. Those are precisely the parts
that make an all-purpose sidecar abstraction less durable than the underlying
recipe. Implement the protocol directly first; extract helpers when several
callers share a genuinely identical frame.
