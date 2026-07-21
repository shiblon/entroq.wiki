# Recipes

These patterns solve common problems when building pipelines with EntroQ. All
examples use the Python client. See [[Python Workers]] for the API basics.

## Fan-out

A fan-out worker atomically splits one task into N sub-tasks. The original task
is deleted and all N sub-tasks are inserted in the same operation — there is no
window where the original is gone but no sub-tasks exist yet.

```python
@EntroQWorker.handler
async def fan_out(task, docs):
    shards = split_into_shards(task.value['data'], n=4)
    ops = [M.deleting(task)]
    for i, shard in enumerate(shards):
        ops.append(M.inserting(TaskData(f'/shards/{i}', value={
            'job_id': task.id, 'index': i, 'shard': shard,
        })))
    return M(*ops)
```

Each downstream queue gets its own tasks and processes them independently. Use
this when there is no need to wait for all shards to complete before moving on.

## Fan-in

Fan-in adds result collection to fan-out: N workers produce partial results and
the last one to finish triggers finalization. EntroQ docs coordinate this
without races.

When fanning out, create one doc per shard. All docs share a primary key (the
job ID) and differ in secondary key (the shard index). When each shard
finishes, it inserts a collect task. The collect worker claims all docs for the
job atomically — this serializes collection — marks one shard done, and if all
are done, finalizes.

### Dispatcher

The shard tasks and their completion-tracking docs are created in one atomic
operation, so neither can exist without the other.

```python
@EntroQWorker.handler
async def dispatch(task, docs):
    n = 4
    shards = split_into_shards(task.value['data'], n=n)
    ops = [M.deleting(task)]
    for i, shard in enumerate(shards):
        ops.append(M.inserting(TaskData('/shards', value={
            'job_id': task.id, 'index': i, 'shard': shard,
        })))
        ops.append(M.inserting(DocData(
            namespace='/job-state',
            key=task.id,
            secondary_key=str(i),
            content={'done': False},
        )))
    return M(*ops)
```

### Shard worker

Each shard worker does its work independently and reports via a collect task.
It has no knowledge of other shards or the overall job state.

```python
@EntroQWorker.handler
async def process_shard(task, docs):
    payload = task.value
    result = await process(payload['shard'])
    return M(
        M.deleting(task),
        M.inserting(TaskData('/collect', value={
            'job_id': payload['job_id'],
            'index':  payload['index'],
            'result': result,
        })),
    )
```

### Collect worker

The selector claims all docs for the job atomically, so only one collect task
runs per job at a time. When the last shard's result arrives, the collect
worker atomically deletes all docs and inserts the finalization task.

```python
@EntroQWorker.handler
async def collect(task, docs):
    payload = task.value

    if not docs:
        # Docs were already deleted during finalization — stale collect task.
        return M(M.deleting(task))

    my_index = str(payload['index'])
    all_done = all(
        d.content.get('done') or d.secondary_key == my_index
        for d in docs
    )

    if all_done:
        results = {d.secondary_key: d.content.get('result') for d in docs
                   if d.secondary_key != my_index}
        results[my_index] = payload['result']
        ops = [
            M.deleting(task),
            M.inserting(TaskData('/finalize', value={
                'job_id': payload['job_id'],
                'results': results,
            })),
        ]
        for doc in docs:
            ops.append(M.deleting(doc))
        return M(*ops)

    # Not all done yet: mark this shard done, release the other doc claims.
    ops = [M.deleting(task)]
    for doc in docs:
        if doc.secondary_key == my_index:
            ops.append(M.changing(doc, content={'done': True, 'result': payload['result']}))
        else:
            ops.append(M.changing(doc))  # release claim; keep existing content
    return M(*ops)

@collect.selector
async def collect(task):
    return [DocClaim(namespace='/job-state', key=task.value['job_id'])]

asyncio.run(EntroQWorker(eq, '/collect').run(collect))
```

`M.changing(doc)` with no overrides releases the doc claim while keeping its
content unchanged. This is how the non-finalized paths return the docs to the
pool for the next collect task.

**Simpler alternative.** When you only need to count completions rather than
track per-shard state, a single coordinator doc works: store
`{'pending': N, 'results': {}}` in one doc (no secondary key), decrement on
each collect task, and finalize when pending reaches zero. Fewer docs, but all
results accumulate in one place.

---

Combining fan-out and fan-in forms a **scatter-gather** pipeline, sometimes
called a trampoline. The dispatcher and the finalizer are the two ends; the
shard workers in between have no knowledge of the overall job structure.

## Microservice bridge with eqlink

`eqlink` lets any HTTP service accept work from a queue without being modified.
It claims `Envelope` tasks from the service's inbox queue, forwards them as
HTTP requests to the local service, and puts the response on a per-request
reply queue for the caller to claim.

### Start the sidecar

```sh
eqlink run \
  --entroq localhost:37706 \
  --queue /svc \
  --upstream http://localhost:8000
```

This watches `/svc/inbox` and forwards each request to `http://localhost:8000`.

### Push a request and claim the response

Each request is an `Envelope` task. Set `response_queue` to any queue name you
will claim from — typically a unique per-request path.

```python
from uuid import uuid4

reply_queue = f'/replies/{uuid4()}'

await eq.modify(M(
    M.inserting(TaskData(
        queue='/svc/inbox',
        value={
            'method': 'POST',
            'path': '/resize',
            'body': {'file': 'photo.jpg', 'width': 800},
            'response_queue': reply_queue,
        },
    )),
))

reply = await eq.claim(reply_queue, duration_ms=30_000)
resp = reply.value  # {'status_code': 200, 'body': {...}}
await eq.modify(M(M.deleting(reply)))
```

If the service is down or busy, the request waits in `/svc/inbox` until a
receiver picks it up. If the receiver crashes mid-request, the task re-appears
and is redelivered — upstream handlers should be idempotent.

### Service-to-service calls

For two services that need to call each other, run `eqlink run` for each and
use the **sender proxy** (the `--addr` port). A call from `svc-a` to
`svc-b.local` via the local proxy becomes an Envelope task on `/svc-b/inbox`;
the receiver on `svc-b`'s side claims it and forwards upstream. Neither service
needs queue-aware code. See
[Asynchronous Thinking for Microservice System Design](Asynchronous-Thinking-for-Microservice-System-Design)
for a detailed walkthrough.

## Exactly-once across boundaries

Within one EntroQ a single atomic `Modify` gives exactly-once for free (see
[Fan-out](#fan-out)): the input task is deleted and its effects applied together.
When a commit must span a boundary the `Modify` can't — another EntroQ instance,
an external store, or a filesystem — see [[Exactly Once Across Boundaries]] for
the recipes: dedup tombstones, two-phase rows, and unique-name file sentinels.

## Durable cancellable calls

When request/response work must survive caller and receiver restarts, use a
durable call frame: a caller task and control doc, a receiver phase task and
status doc, plus an ephemeral response queue. Each side claims and writes its
own pair, observes the other side's doc, and advances only through atomic,
version-fenced `Modify` operations.

This supports retry recovery, cooperative cancellation, multi-phase work across
worker classes, and bounded cleanup after permanent caller abandonment. See
[[Durable Calls]] for the complete protocol and its retention rules.
