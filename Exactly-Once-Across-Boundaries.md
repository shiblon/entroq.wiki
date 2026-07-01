# Exactly-Once Across Boundaries

Within a single EntroQ, exactly-once is **native**: one atomic `Modify` deletes
the input task and applies all of its effects — insert downstream tasks, change
docs, delete other tasks — together, with no window between acknowledgement and
forwarding. The [[Recipes]] fan-out is exactly this. **The commit point is always
that `Modify`.** You do not need any of the recipes below to move work between
queues on one instance.

You need a recipe only when an effect must land **outside** that transaction —
in another EntroQ instance, in an external store, or on a filesystem — because
the `Modify` cannot span the boundary. The whole problem is the gap between "the
external effect happened" and "the `Modify` committed": a crash there re-runs the
work, and if the external side isn't built for it, the re-run duplicates or
corrupts.

## The idea, once

Keep the atomic `Modify` as the real commit. Make the external write **safe to
retry before that commit**, and let a sentinel decide when the external artifact
becomes live. There are two shapes, and which you use is decided by the failure
mode you're guarding against:

- **Deterministic key → collide (dedup).** When the artifact must be exactly one
  and is *consumed* downstream, key it by a deterministic id derived from the
  operation. A retry recomputes the same id and collides, so it's a no-op. Used
  for cross-instance handoff and external rows.
- **Unique key → isolate.** When the hazard is a *half-written or in-use*
  artifact being corrupted or clobbered, give each attempt a unique name and
  publish only the finished one. Retries don't collide — they produce orphans you
  sweep. Used for files.

In every case the external artifact is not "live" until the `Modify` that
references or commits it lands. That `Modify` — and the marker it creates — is the
sentinel. (Cleaning up leftovers is left as an exercise; a periodic sweep of
unreferenced artifacts is enough.)

## Another EntroQ instance — dedup tombstone

Moving a task to a *different* EntroQ instance can't be one `Modify`. The
delivered task is consumed on the far side, so it can't be its own dedup key —
the key would vanish. Instead, in one atomic `Modify` on the destination, insert
the delivered task **and** a value-stripped **tombstone** keyed by a
deterministic transfer id; then delete the source. A crash-retry re-inserts, the
tombstone collides, and the whole `Modify` rolls back — no duplicate.

```go
_, err := dst.Modify(ctx,
    entroq.InsertingInto(inbox, entroq.WithRawValue(payload)),
    entroq.InsertingInto(tombstoneQueue,
        entroq.WithID(transferID),           // deterministic; a retry collides here
        entroq.WithArrivalTimeIn(ttl)),
)
```

The transfer id must be deterministic and collision-resistant (a hash of the
source task's identity, within EntroQ's 64-char id limit), and must identify the
physical operation, not a reusable business key. The tombstone outlives the
delivered task's consumption; reap it after a TTL with a delete worker. That TTL
is the one safety knob: a duplicate is only possible if a retry arrives after the
tombstone is reaped, so size it above worst-case recovery. This is what powers
`eqlink pull`. (If the
source is provably gone — the source task deleted — you may delete the tombstone
eagerly instead of waiting out the TTL.)

## An external store — two-phase row

For a store that can't join the `Modify` — an external, non-transactional
database.

First, the escape hatches, because two of them mean you need no recipe at all:

- If the record can be an **EntroQ doc**, use it. Docs ride *inside* the atomic
  `Modify`, so the task and the doc commit together.
- On **Postgres-backed EntroQ**, your write and the `Modify` can share one
  Postgres transaction.

If neither applies, the next question is **whether you need two phases at all**:

- If the row is a **permanent record** nobody consumes or deletes, an idempotent
  upsert on a deterministic key, then delete the task, is enough — a crash-retry
  re-upserts the same row as a harmless no-op.
- You need the second phase only when the row is **consumable or side-effecting**,
  because idempotency isn't enough there: the row could be processed and deleted
  downstream, and a crash-retry would then *resurrect* it. The row must stay inert
  until the source task is gone.

The two-phase recipe for the consumable case:

1. Claim the task.
2. Write the row in an **inert** (not-yet-final) state, on a deterministic key.
3. In one atomic `Modify`, move the task to a `/finalize` queue carrying the row
   id. This is the commit: past here the write can't re-run.
4. Claim from `/finalize`, flip the row live, delete the task. Make this step
   idempotent — on a retry the row may already be live, or already consumed.

The row goes live in step 4, after the source task has left the work queue in
step 3, so it is never live while the write could re-run.

## Files — unique name and a sentinel task

When consuming a task produces a file, **write to a unique name per attempt**, and
carry that name forward in a downstream task.

**The downstream task is load-bearing: it is the sentinel that says "this file is
ready."** The file's existence on disk is *not* the signal — only the referencing
task is, and it is created in the same atomic `Modify` that deletes the source
task. A crash mid-write leaves an unreferenced orphan that no sentinel points to,
so no consumer can ever read a partial write. Drop the sentinel — let consumers
scan the directory instead — and partial writes get accepted downstream. That is
the failure this prevents.

Unique names (rather than a fixed name) matter for two reasons:

1. A fixed name risks a consumer reading a half-written file.
2. A reclaim — the task re-run after its lease expires — would clobber a file a
   consumer may be reading. Unique-per-attempt can't clobber; the surviving
   sentinel names the one good file, and crashed attempts leave orphans to sweep.

The usual alternative is write-to-temp then **atomic rename**, but atomic rename
is not reliable on many network filesystems or across volumes — so unique name
plus sentinel is the more portable pattern, and worth reaching for by default.

## Request/response

The recipes above move work one way. When you expect a **response**, compose two
connectors: `push` the request up to the hub, `pull` the response back down. The
leaf owns both halves, and the reply travels the same exactly-once path in
reverse.

The request has to say where to reply, so carry the **reply queue name inside the
request's value** — an envelope, exactly as `eqlink`'s microservice sidecar does
with its `response_queue` field (see [[Recipes]]). The hub's inbox is a fan-in of
every unit's requests, so as it consumes them it **multiplexes** the responses
back out — reading each request's reply-queue name and writing that response
there. Each leaf's `pull` drains its own reply queue.

- **Fixed units** can share a stable, well-known reply queue.
- **Ephemeral units** — leaves that come and go — each need a reply queue
  **unique to that unit** on the hub, or responses would cross between units. The
  unit's `--source-name` is a natural basis for that name, and it's the unit's own
  `pull` that drains it; when the unit retires, its reply queue can be swept.

The envelope carrying the reply address is the only addition — the push and the
pull are the same recipes, run in both directions.

## Where to run push and pull (`eqlink`)

Run the connector as a **sidecar to whatever scales** — never as a central
service. The rule mirrors how EntroQ already scales: workers come and go, the
EntroQ they claim from does not.

- A **centralized** instance — a coordination hub, a shared stateless backend —
  is **passive**. It holds queues and serves claims and inserts; it runs no
  connectors. It's the fixed point everything else links to.
- The units that **come and go** — leaf instances, per-tenant instances, edge
  nodes that scale up and down — **own their connector**. Each runs its own
  `eqlink push` (to send work up to the hub) or `eqlink pull` (to draw work down
  from it), co-located with it like a sidecar.

The mental model: treat a whole EntroQ instance as a thing that can scale **like
a worker**. When it does, its `push`/`pull` rides with it. This is what keeps
"just spin one up" working at larger scales — a new leaf arrives already carrying
its connector and links itself to the passive hub, with no central
reconfiguration and no central process to scale; retire the leaf and its
connector goes with it.

The one part you *may* centralize is the tombstone reaper. Because the tombstone
is destination-side, many leaves running `push` would each reap on the shared
hub; a single passive reaper next to the hub is a fine alternative — precisely
because reaping is the shared, non-scaling part.

## In short

The `Modify` is the commit. Make the external write retry-safe — *collide* on a
deterministic key when it must be exactly one and consumed, *isolate* on a unique
name when it must not be corrupted — and let the marker the `Modify` creates (a
tombstone, a finalize task, a downstream sentinel) decide when the artifact goes
live. Sweep the leftovers.
