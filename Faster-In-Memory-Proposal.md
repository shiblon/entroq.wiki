# Faster In-Memory Proposal

The EntroQ in-memory implementation was originally written (as of early 2021) as a quick-and-dirty approach to allow for testing and development. This has turned out very well thus far, but with the proposed introduction of a write-ahead-log ([[WAL Proposal]]), it may end up being simpler to deploy than any database-backed version, and thus is expected to become, over time, the default production implementation.

## Challenges

The current implementation uses a single mutex to lock the entire set of queues simultaneously before allowing any work (or reads!) to occur. This means that potentially computationally intense operations like `QueueStats` can cause all dependent systems to pause, like a bad GC implementation would.

This proposal outlines a two-layered storage plan for the in-memory implementation, reminiscent of but improving upon the way that its [TaskStore](https://github.com/shiblon/taskstore) predecessor implementation functions. A two-layered approach can allow long-running stats operations to block for only a very short period of time, can allow for system-controlled full snapshots while other actions continue happening, and is generally a nicer system to use.

It is not a nicer system to reason about, however. We outline the basic strategy here, and believe that the efficiency and flexibility gains outweigh any concerns about simplicity.

## Current Implementation

Currently, the EntroQ in-memory implementation (March 2021) keeps track of two maps, treated (and locked) as a single data structure:
- a map of queue name -> task heap, and
- a map of task ID -> task.

These facilitate the major operations that require fast access, and act as indices.

- Task Queue Index: The queue-keyed task heaps are partially ordered on `AT` (arrival time) so that tasks that are ready to be `Claim`ed can be found and randomly (with bias toward older arrival times) returned.
- Task ID Index: The id-keyed task map allows tasks to be found by ID, facilitating all modification and dump operations for a given task by ID. Modifications operate on IDs, and are more common even than claims, which operate on queues. Modification does not need to quickly find tasks of a certain arrival time, only tasks by ID.

Together these are called the `Task Structure`, which comprises both index strategies in a single task store.

When doing any operation on any queue or task, both structures are locked under the same mutex, avoiding race conditions entirely.

Computing statistics over any queue, however, can stop all work in its tracks: statistic-gathering also locks the entire structure.

## Proposed Implementation

The proposed implementation has two such systems:

- Read-Only: a read-only Task Structure, and
- Scratch: a read-writeable Task Structure with an added "deleted tasks" set.

The proposed implementation also uses two `RWLock` instances, one for each of Read-Only and Scratch. The basic operations and how they work are listed below, but first we outline why this double-structure is considered in the first place.

### Scratch

The Scratch system functions identically to the current EntroQ implementation, with the addition of a "deleted tasks" tombstone set: every time a task ID is deleted, that ID is added to this set. We will see why below.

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

Read-Only is locked first to avoid blocking operations that _always_ need to operate on scratch, which are user-critical operations such as `Claim` and `Modify`. Since nothing will be done to Read-Only unless both locks are acquired, any operation that requires access to either Read-Only or Scratch is safe to operate so long as it first acquires a lock on Scratch.

#### Claim

- Lock Scratch
- Randomly choose an available task from Scratch and Read-Only, do standard modifications.
- Unlock Scratch

#### Modify

- Lock Scratch
- Determine dependency presence by looking at both Read-Only and Scratch.
- Modify in Scratch only
- Unlock Scratch

#### Tasks and QueueStats

- RLock Read-Only, RLock Scratch
- Get snapshot of scratch information (tasks available, stats, deletions)
- Unlock Scratch
- Merge Scratch information with information computed from Read-Only
- Unlock Read-Only

This allows some computationally intense operations to be safe (locking Scratch) but not hold locks longer than necessary: Read-Only is stable, particularly since a lock is held. The only operation that can manipulate Read-Only is `Deplete`, and that must acquire a lock on Read-Only to do its work.

Because we use an `Rlock` in this case, multiple `Tasks` or `QueueStats` operations can be safely done in parallel. Because Depletion uses `Lock`, it prevents stats from being collected, but it does so for a shorter time: depletion should be run frequently, and should have a small set of things to worry about, so it should finish quickly.

#### Snapshot

While WAL snapshotting is planned to happen purely on disk, this implementation provides some interesting possibilities for cooperative snapshots. It is trivial, for example, to provide a `Snapshot` operation that walks through every task in the system in much the same way that `QueueStats` does (which has to compute information based on the current time, and thus must touch all tasks, at least for now). Each task walked can be output to a file, and this can be done safely, without long disturbance of system functionality: it only needs to hold the Scratch lock long enough to get the smaller space metadata committed to memory, and then can unlock it and proceed with the Read-Only walk.
