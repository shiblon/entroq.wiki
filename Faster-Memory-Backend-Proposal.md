# Faster In-Memory Proposal

The EntroQ in-memory implementation was originally written (as of early 2021) as a quick-and-dirty approach to allow for testing and development. This has turned out very well thus far, but with the proposed introduction of a write-ahead-log ([[WAL Proposal]]), it may end up being simpler to deploy than any database-backed version, and thus is expected to become, over time, the default production implementation.

## Challenges

The current implementation uses a single mutex to lock the entire set of queues simultaneously before allowing any work (or reads!) to occur. This means that potentially computationally intense operations like `QueueStats` can cause all dependent systems to pause, like a bad GC implementation would.

This proposal outlines a two-layered storage plan for the in-memory implementation, reminiscent of but improving upon the way that its [TaskStore](https://github.com/shiblon/taskstore) predecessor implementation functions. A two-layered approach can allow long-running stats operations to block for only a very short period of time, can allow for system-controlled full snapshots while other actions continue happening, and is generally a nicer system to use.

As an alternative, a more fine-grained locking scheme is explored that might answer the needs as well as, if not better than, the two-layered approach. Some of the awkwardness due to locking comes down to unpaginated task listings and stats that much touch every task in the store. As such, the approaches outlined here place less emphasis on these issues that have other fixes.

It is not a nicer system to reason about, however. We outline the basic strategy here, and believe that the efficiency and flexibility gains outweigh any concerns about simplicity.

## Current Implementation

Currently, the EntroQ in-memory implementation (March 2021) keeps track of two maps, treated (and locked) as a single data structure:
- a map of queue name -> task heap, and
- a map of task ID -> task.

These facilitate the major operations that require fast access, and act as indices.

- Task Queue Index: The queue-keyed task heaps are partially ordered on `AT` (arrival time) so that tasks that are ready to be `Claim`ed can be found and randomly (with bias toward older arrival times) returned.
- Task ID Index: The id-keyed task map allows tasks to be found by ID, facilitating all modification and dump operations for a given task by ID. Modifications operate on IDs, and are more common even than claims, which operate on queues. Modification does not need to quickly find tasks of a certain arrival time, only tasks by ID.

When doing any operation on any queue or task, both structures are locked under the same mutex for the duration of the operation, avoiding race conditions entirely.

Computing statistics over any queue, however, can stop all work in its tracks: statistic-gathering also locks the entire structure.

## Proposed 2-Layer Implementation

The proposed implementation has two such systems:

- Read-Only: a read-only Task Structure, and
- Scratch: a read-write Task Structure that also explicitly tracks task deletion.

The proposed implementation also uses two `RWLock` instances, one for each of Read-Only and Scratch. The basic operations and how they work are listed below, but first we outline why this double-structure is considered in the first place.

### Scratch

The Scratch system functions identically to the current EntroQ implementation, with the addition of a "deleted tasks" set: every time a task ID is deleted, that ID is added to the deletion set as a tombstone. We will see why below.

### Read-Only

The Read-Only system is completely static and initially empty. It is never modified by the standard `Claim` and `Modify` methods. It is simply there.

There is one exception to this rule, however, and that is when the system merges Scratch into Read-Only. In that case, Read-Only _is_ modified, and Scratch becomes briefly empty. This process is referred to in this document as "Scratch Depletion" and it can happen periodically or as a result of a certain number of user actions, etc. How and when it is triggered is less important than how it works, which we go into next.

### Depletion

Every so often, ideally with relatively high frequency to keep Scratch small, the Scratch space needs to be merged with the Read-Only space and then reset. This process, called "Depletion", looks at any tasks in the normal scratch structures and overwrites tasks with the same ID in Read-Only with those values, unless those IDs are also in the Deletion set.

It then ensures that any IDs in the Deletion set are deleted from Read-Only, and resets Scratch to be completely empty. Read-Only now contains the current state of the EntroQ system in its entirety.

### Basic Operations

Here we outline how each basic operation functions, with locking strategies and relative benefits. Of particular import are `Claim`, `Modify`, `Tasks`, and `QueueStats`. Additional emphasis is given to `Deplete`, which is not a core user-facing operation, but which must be considered as lock strategies are laid out. In all cases, Go's `sync.RWLock` terminology is used, where `RLock` means "read lock, allowing multiple readers" and `Lock` means "write lock, there can be only one."

We also expect and adhere to Go's `sync.RLock` idiosyncrasies, in particular that if one process calls `RLock`, and another calls `Lock` (which will block), every subsequent call to `RLock` will also block, even though strictly speaking it should be okay to have multiple `RLock` calls coexist: the presence of a blocked `Lock` causes every other subsequent attempt of any kind to block.

While this may seem a bit strict, it works fine in our situation, and makes sense from an anti-starvation point of view.

#### Deplete

- Lock Read-Only, Lock Scratch
- Do depletion as described above
- Unlock Scratch, Unlock Read-Only

Read-Only is locked first to avoid blocking operations that _always_ need to operate on scratch, which are user-critical operations such as `Claim` and `Modify`. Since nothing will be done to Read-Only unless both locks are acquired, any operation that requires access to either Read-Only or Scratch is safe to operate so long as it first acquires a lock on Scratch. If we were to block first on Read-Only, then long-running read operations that need to block depletion would also block the rest of the system from functioning.

#### Claim

- Lock Scratch
- Randomly choose an available task from Scratch and Read-Only, do standard modifications.
- Unlock Scratch

Note that, because the depletion algorithm must lock both Read-Only and Scratch to do its work, accessing Read-Only without a lock is safe, here. If we were to add an `RLock` call, it could end up blocking on a long-running stats gathering exercise. See below for more information.

#### Modify

- Lock Scratch
- Determine dependency presence by looking at both Read-Only and Scratch.
- Modify in Scratch only
- Unlock Scratch

Note that, because the depletion algorithm must lock both Read-Only and Scratch to do its work, accessing Read-Only without a lock is safe, here. If we were to add an `RLock` call, it could end up blocking on a long-running stats gathering exercise. See below for more information.

#### Tasks and QueueStats

- RLock Read-Only, RLock Scratch
- Get snapshot of scratch information (tasks available, stats, deletions)
- Unlock Scratch
- Merge Scratch information with information computed from Read-Only
- Unlock Read-Only

Of note regarding the locking strategy here: critical operations like `Claim` and `Modify`, which occupy the core logic of any worker, are blocked for as little time as possible. These potentially long-running read-only operations only lock Scratch for a short time, then unlock it so that the system may continue progressing. After that, the Read-Only space is `RLock`ed, leaving the way open for other readers to do the same in parallel.

Since depletion must also lock both spaces, this effectively blocks depletion from doing its work. Here we rely on the special non-recursive non-starvation behavior of Go's `RWLock` implementation: if a long-running task listing operation holds a read lock on Read-Only, and depletion attempts to run, depletion will block on `Lock`. This means that any other long-running listing operation will also block, and depletion will run as soon as this one is complete.

Read-only operations are of less importance in the system than critical mutating operations, so occasional slow task listings or queue stats should be a reasonable thing to expect. This idea may need to be revisited, however, if users find that task listings are very commonly needed. It is unclear at this time whether an elegant solution exists that is both correct and maintainable. Some waiting may simply be required (as it is, the current proposal is vastly superior to the existing system for in-memory use).

#### Snapshot

While WAL snapshots are planned to happen in a completely separate, read-only process, this implementation provides some interesting possibilities for cooperative snapshots. It is trivial, for example, to provide a `Snapshot` operation that walks through every task in the system in much the same way that `QueueStats` does (which has to compute information based on the current time, and thus must touch all tasks, at least for now). Each task walked can be output to a file, and this can be done safely, without long disturbance of system functionality: it only needs to hold the Scratch lock long enough to get the smaller space metadata committed to memory, and then can unlock it and proceed with the Read-Only walk.

## Proposed Fine-Grained Locking Implementation

Another approach worth considering is simply increasing lock granularity across the entire system. The current system uses a single `Mutex` to lock all access to the entire set of queues and tasks, but this turns out to be unnecessary in all but the rarest circumstances. Most uses of EntroQ are by workers that are essentially reading from a single queue and writing to one or two others. Thus, most system uses could, with proper isolation between queues, suffer no contention at all while doing work in parallel.

Recall that the existing system has one heap per queue, and a single index mapping task IDs to entries in these heaps. Also recall that a task of a given ID cannot exist in more than one queue at the same time in a single-layered system: these entries are merely pointers.

With the advent of completion of the [[RBAC Proposal]], every operation in the system must have a queue name attached, even if underlying data structures do not strictly require it. Thus, even for task queries where only IDs are given, we can assume that a queue will also be given. We begin by assuming only operations that have a required queue name, and then proceed to situations where we might reasonably accommodate search for an ID with an unknown queue.

### Queue-Level Locking

The core operations always contain a queue in the request:

- Modify (also requires search by ID)
- Claim
- QueueStats
- Tasks (one ID-only exception for convenience)

Additionally, the most common uses of `Tasks` include a queue, such as listing all tasks in a queue or queue prefix. Less common uses include invocation of command-line utilities that try to make life easier on users by allowing them to only specify an ID *so that a queue may be found* for it. These cases can still be supported, but with a per-queue search in this new regime. We also explore an extremely fine-grained locking possibility that may permit them to be supported with a single ID index, as before, with minimal contention.

#### Claim

We begin with the `Claim` operation, as it is fairly subtle and is the *only* use that requires a heap or other ordered structure on time. In order to claim from a set of queues (multiple are permitted), two things must happen:

- The process must _safely_ obtain a list of matching queues, and
- The process must safely walk those queues in search of an "arrived" task, with some randomization applied.

A two-level locking scheme seems appropriate in this case:

- Global `RLock` for accessing available queue names, and
- Multiple individual `Lock`s, one per queue, for walking in search of available tasks.

To manage this procedure safely, the locks would be acquired in this order:

- `RLock` global
- Find all matching queues
- `Unlock` global
- Sort the matching queues list (avoid dining philosophers).
- `Lock` each matching queue
- Walk, finding arrived tasks, pick one
- Mutate the task (more on this below, as this affects a task pointed to by the ID index!)
- `Unlock` all queues

The global lock is held for only a very short time, microseconds, typically. It only needs to be held long enough to find matching queue names. It is then quickly released, and the system uses a `sync.Map` to obtain locks for each queue (if queues disappear, it is important to be sure that we access their locks atomically, hence the `sync.Map` usage that will allow for a disappearing queue to be detected safely after releasing the global `RLock`).

Any processes that are contending for different queue claim patterns will only overlap during the very short `RLock`, and can otherwise proceed completely in parallel without stepping on one another.

One possible exception to this, which will never happen with non-overlapping claim queues, is the fact that the ID index points to tasks that are being modified through access to the queue heaps. As non-overlapping queues cannot have overlapping task IDs, this is safe. Below is described a mechanism for ensuring this, but it is not be needed for competing claims.

#### Modify

The `Modify` operation also has access to queue names in every case that matters. This is especially true with the introduction and implementation of the [[RBAC Proposal]], because operations that could technically be done without a queue before cannot reasonably be done without it now. Thus, the queue name has become, in some ways, an essential part of a task's identity. ID is still unique across the system, but queue and version are still indispensible.

Given that, a similar queue-level locking scheme can be used for `Modify` operations:

- `RLock` global
- Find all relevant task IDs, get associated queues for them.
- Sort queues (avoid dining philosophers)
- Get queue locks lined up using the `sync.Map` containing locks.
- `Unlock` global
- `Lock` all relevant queues, including those that are merely depended on (read-only part of `Modify`)
- Attempt the modification (it should work, we just computed quickly that it would during global lock)
- `Unlock` all relevant queues.

This plays nicely with `Claim` and other parallel `Modify` tasks. It only holds the global lock for a very short time, long enough to determine whether the operation can be safely performed, then locks only the queues affected while performing the operation. Contention can only occur for a short time while tasks are modified, and only if another `Claim` or `Modify` task is operating on a queue in an overlapping set, which is typically much rarer than "every operation".

#### Queue Stats

Queue stats are a little bit tricky in the current implementation because certain statistics are gathered that require full access to all tasks. For example, finding the number of "claimed" tasks involves not just "which tasks have ever been claimed", which would be an easy table update on a `Claim` operation, but it involves finding which tasks are _currently not available_, which necessitates comparing them against the current time.

Unless we employ a process by which tasks are moved from "not-ready" to "ready" during specific time intervals, which could represent a significant CPU load on a system that otherwise doesn't need it, calculating time-relevant statistics is non-trivial and requires touching every task in a queue.

We propose to ignore that for now, continuing along the current course of keeping queue statistics simple but inefficient, and having stat-gathering operations for certain queues require a queue-level `RLock`. This will, unfortunately, block other more essential system processes, so another proposal will be put in place for improving in-memory statistics behavior in the face of system locks. A short preview of that idea is given at the end of this part of the proposal.

Meanwhile, the process for obtaining queue statistics is the same as for `Claim` and `Modify`: obtain a global `RLock`, assemble relevant queue names and queue locks, unlock the global lock, lock relevant queue locks in a predictable order, compute stats, and unlock.

One of the most critically important statistics for a queue, one that is used in actual pipeline logic, is whether the queue is empty, or whether there are any tasks that have never been claimed inside of it. These can be easily updated during modifying operations, and can thus be reported with minimal or no contention at all. It may be worth considering making these tests first class citizens, not tied to the larger `QueueStats` operation.

#### Task Listing

The `Tasks` operation is similar to `QueueStats` and works in essentially the same way. We do want to make this operation faster, but the proper way to do so is to introduce first-class pagination into the system. Listing tasks in a queue is not a transactional operation, but a convenience. It is built into the system semantics that queue listings can never be assumed up to date. If a task is desired in a safe way from a queue, it must be `Claim`ed. Its presence in a listing is not strong enough evidence to take action on, only to use for informational purposes.

TODO: talk about pagination strategies, see if there is a unifying principle for opaque tokens, and mention that this allows us to hold short-lived locks on single queues without blocking important operations, and without dealing with append-only strategies that rely on a special depletion process.

#### Claim Notification and Stats Improvement Preview

Both improvement of time-based stats collection and improvement of claim availability notification can be facilitated by using a different queue-based data structure for holding tasks.

The current structure is a heap, which allows for efficient insertion, deletion, and finding of tasks that are partially ordered based on arrival time: the oldest available tasks are at or close to the top of the heap. This data structure is nice for `Claim`, but terrible queue statistics that need to know how many tasks are on one side of a time threshold.

Furthermore, the notification system in EntroQ only functions when _explicit action_ is taken, like inserting a task into a queue. When that happens, the system is suitably notified, and subscribers can receive that notification to claim the now-existing task. But, if a task is inserted with an arrival time in the future, no notification fires when that future time is reached.

If tasks were _strictly_ ordered instead of _partially_ ordered, this problem would have an elegant solution: a binary search can find the threshold, and the index in the queue-level task slice produces the desired numbers. Furthermore, an efficient goroutine could keep track of the current position in that slice relative to time, by sliding it up and down as the clock ticks, and that same goroutine could notify when a new task becomes available due to the passage of time.

More will be said on these points in a later proposal.

#### Some Conclusions

Unlike the two-layer proposal, this leaves the existing system intact, but does not have the (potentially useful, but perhaps not useful) side benefit of allowing non-disruptive snapshots to be performed. This is not actually likely to be an issue, as snapshots are better and more safely reasoned about when they are performed in parallel, completely outside of the system itself, using only journal files and previous snapshots. So long as live journals are avoided, snapshotting can be safely done by a second process, similar to systems like `pg_backup`.

The single-layer multiple-locks approach has distinct advantages in simplicity, though there are many more locks in play.