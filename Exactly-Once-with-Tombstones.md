# Exactly-Once with Tombstones

A recipe for making an operation happen **exactly once in effect**, even across
crashes and retries, using nothing but the primitives EntroQ already has: an
atomic `Modify`, an insert keyed by an explicit ID, an arrival time, and a
delete worker.

It powers `eqlink pull` (exactly-once cross-instance task handoff) and any
"do this unique thing once" producer that might crash and restart. Reach for it
whenever a naive retry would double an effect and the obvious dedup key gets
consumed before the retry arrives.

Examples below are in Go, but the pattern is client-agnostic: every client
exposes `Modify`, explicit-ID inserts, and arrival times.

## The problem

You want to perform an effect once — deliver a task, enqueue a work item, apply
a side effect — but the step that performs it can crash and be retried. The
naive fix is "check whether we already did it, then do it," but that check races
the retry, and worse: the thing you'd check for (the delivered task) is often
*consumed* by a downstream worker before the retry runs, so the evidence that
"we already did it" is gone exactly when you need it.

## The recipe

Perform the effect and, **in the same atomic `Modify`**, insert a **tombstone**:
a value-stripped marker task whose **ID is a deterministic function of the
operation's identity**.

```go
_, err := eq.Modify(ctx,
    entroq.InsertingInto(effectQueue, entroq.WithRawValue(payload)), // the effect
    entroq.InsertingInto(tombstoneQueue,                             // the dedup record
        entroq.WithID(transferID),          // deterministic, not auto-assigned
        entroq.WithArrivalTimeIn(ttl)),      // reaped after ttl (see Cleanup)
)
```

- **On the first attempt** both inserts commit: the effect lands, and a durable
  tombstone records that it happened.
- **On a retry** the tombstone insert *collides* on its ID. Because a colliding
  explicit-ID insert is not skippable, the collision aborts the **entire**
  `Modify` — the effect insert is rolled back too. Nothing is duplicated. The
  caller sees a `DependencyError` with `HasCollisions()` and treats it as
  "already done."

The tombstone is a separate task from the effect, so it survives after the
effect task is claimed, processed, and deleted. That is the whole point: the
dedup key must outlive the thing it deduplicates.

## Why it works (and why it's an insert)

Dedup is fundamentally a "proceed only if this hasn't happened" guard — a
dependency on *absence*. Absence can't be held or locked; you can only check it
at commit. `Insert` is the one operation that atomically turns "was absent" into
"now durably present," so it both wins the race and leaves proof. That is why
the tombstone is created with an insert, and why the check and the effect must
share one atomic `Modify`.

## The tombstone ID

The ID must be **deterministic and collision-resistant**, derived from the
operation's stable identity, so any retry recomputes the same ID without having
persisted it anywhere:

- Derive it from something stable (e.g. a source task ID), not from a value that
  changes between attempts.
- It must identify *this physical operation instance*, never a reusable business
  key — otherwise a legitimately-second operation is silently deduped as a replay.
- It must fit EntroQ's 64-character task-ID limit, so **hash** rather than
  concatenate (`"tomb-" + base64(sha256(source + ":" + id))` fits comfortably).
- Namespace it (mix in a source/instance discriminator) so unrelated producers
  can't collide.

## Cleanup and the one safety knob

A tombstone is a retained record, so it needs reaping. Encode its lifetime as
its arrival time — insert it `At = now + TTL` — and run a **delete worker** on
the tombstone queue. Claiming only ever returns tasks whose `At` has passed, so
the reaper deletes each tombstone exactly when its TTL expires, and never touches
one that is still within its window:

```go
worker.New[json.RawMessage](eq, worker.WithDoModify(
    func(_ context.Context, t *entroq.Task, _ json.RawMessage, _ []*entroq.Doc) ([]entroq.ModifyArg, error) {
        return []entroq.ModifyArg{t.Delete()}, nil
    })).Run(ctx, worker.Watching(tombstoneQueue))
```

**The TTL is the dedup-retention window and the single safety knob.** A duplicate
is only possible if a retry arrives *after* the tombstone has been reaped — i.e.
only if recovery takes longer than the TTL. Size the TTL comfortably above your
worst-case recovery time and duplicates become effectively impossible. This is
*effectively-once* with a bounded, tunable window, not provably-once-forever;
that bound is the honest cost of dedup without an external database (the
tombstone queue *is* your dedup table, living in EntroQ).

## Optional: eager cleanup

If, at some point, the operation's retry source is provably gone (no future
retry can occur), delete the tombstone immediately instead of waiting out the
TTL. `eqlink pull` does this: once it has deleted the source task, no re-delivery
is possible, so it deletes its own tombstone on the spot and leaves the reaper to
handle only crash orphans. This keeps tombstone volume proportional to incidents
rather than throughput. It is an optimization; correctness rests entirely on the
insert-collision plus the TTL reaper.

## When to use it

- **Cross-instance handoff** — move a task from one EntroQ instance to another
  exactly once (`eqlink pull`).
- **Idempotent enqueue** — a producer inserts N unique work items and may crash
  and re-run the whole batch; already-enqueued items collide and are skipped,
  with no external dedup store.
- **Any exactly-once effect** whose natural dedup key is consumed downstream.

## Primitives used

`Modify` (atomicity) · `Inserting…WithID` + collision (the guard) ·
`WithArrivalTimeIn` (TTL as arrival time) · a delete worker (the reaper). No
special backend support; it works on any EntroQ backend.
