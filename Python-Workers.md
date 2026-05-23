# Python Workers

This tutorial covers the Python client for EntroQ. The client talks to the
HTTP/JSON API on port 9100, so that's the port to expose when starting the
service.

```sh
docker run --rm --name entroq -p 9100:9100 ghcr.io/shiblon/entroq-mem:latest
```

Install the client:

```sh
pip install entroq
```

Connect:

```python
from entroq import EntroQWorker, EntroQJSON, Modification, TaskData, DocClaim
from entroq import StopWorker, RetryError, MoveError

eq = EntroQJSON('http://localhost:9100')
```

## Inserting tasks

Workers process tasks; something has to put them there first. Insert via
`modify`, the same call workers use internally:

```python
await eq.modify(Modification(
    Modification.inserting(TaskData(queue='/inbox', value={'file': 'photo.jpg'})),
))
```

Insert several at once — all land atomically:

```python
await eq.modify(Modification(
    Modification.inserting(TaskData(queue='/inbox', value={'file': 'a.jpg'})),
    Modification.inserting(TaskData(queue='/inbox', value={'file': 'b.jpg'})),
    Modification.inserting(TaskData(queue='/inbox', value={'file': 'c.jpg'})),
))
```

Schedule a task to arrive in the future:

```python
from datetime import datetime, timezone, timedelta

await eq.modify(Modification(
    Modification.inserting(TaskData(
        queue='/inbox',
        value={'file': 'photo.jpg'},
        at=datetime.now(tz=timezone.utc) + timedelta(minutes=5),
    )),
))
```

**The key pattern — atomic pipeline step.** A worker deleting its input task
and inserting the next task in the same `modify` call means there is no window
where work disappears or gets processed twice. This is the core reliability
guarantee:

```python
@EntroQWorker.handler
async def process(task, docs):
    result = await do_work(task.value)
    return Modification(
        Modification.deleting(task),                              # ack
        Modification.inserting(TaskData('/results', value=result)), # forward
    )  # both happen atomically — no ack/next race
```

## Workers

The worker owns the claim-renew-modify lifecycle. You define what to do with
each task; the worker handles everything else: blocking until a task arrives,
renewing the lease in the background while work runs, and committing the result
atomically once work is done.

### Defining a handler

The simplest handler is a single async function decorated with
`@EntroQWorker.handler`. It receives the claimed task and a (possibly empty)
list of docs, and returns a `Modification` describing what to do next.

```python
@EntroQWorker.handler
async def process(task, docs):
    print(f"Working on {task.id}: {task.value}")
    return Modification(Modification.deleting(task))
```

Run it:

```python
import asyncio

worker = EntroQWorker(eq, '/inbox')
asyncio.run(worker.run(process))
```

The worker loops forever, claiming one task at a time, until the process is
killed, the handler raises `StopWorker`, or `worker.stop()` is called from
another coroutine.

### Returning a Modification

The handler should return a `Modification` built from the factory classmethods.
The worker fixes up task and doc versions to the latest renewal before applying
it, so you never need to track version numbers yourself.

```python
from entroq import Modification as M, TaskData

@EntroQWorker.handler
async def process(task, docs):
    result = do_heavy_work(task.value)
    return M(
        M.deleting(task),                               # remove the input task
        M.inserting(TaskData('/results', value=result)), # push to next stage
    )
```

Common operations:

| Factory | Effect |
|---|---|
| `M.deleting(task)` | Delete the task |
| `M.changing(task, queue='/done')` | Move to another queue |
| `M.changing(task, value=new_val)` | Update value in place |
| `M.inserting(TaskData(queue, value=v))` | Insert a new task |
| `M.depending(task)` | Version-pin without modifying (optimistic lock) |

All operations in one `Modification` are applied atomically.

### Error handling

Raise one of three sentinel exceptions from your handler to control flow
without crashing the worker:

```python
@EntroQWorker.handler
async def process(task, docs):
    try:
        result = call_external_service(task.value)
    except TemporaryOutage:
        raise RetryError("service unavailable")    # re-queue with backoff
    except BadPayload as e:
        raise MoveError(str(e), queue='/inbox/err') # quarantine
    if should_stop:
        raise StopWorker                            # exit the loop cleanly
    return M(M.deleting(task))
```

| Exception | Effect |
|---|---|
| `RetryError(msg)` | Re-queue with `at` advanced by `retry_delay_s`; increments `attempt` |
| `RetryError(msg, delay_s=10)` | Same, with a specific delay |
| `MoveError(msg, queue='/err')` | Move task to the given queue |
| `MoveError(msg)` | Move to `err_queue` configured on the worker (or let the claim expire if none) |
| `StopWorker` | Finish the current task normally, then exit `run()` |

Any other exception propagates out of `run()` — the worker does not silently
swallow unexpected errors.

### Worker options

```python
worker = EntroQWorker(
    eq,
    '/inbox',               # one or more queue names
    '/inbox/priority',
    claim_duration_s=30.0,  # lease length and renewal interval
    err_queue='/inbox/err', # default destination for MoveError with no queue
    retry_delay_s=30.0,     # base delay for RetryError
    max_attempts=5,         # auto-move to err_queue after this many attempts (0 = unlimited)
)
```

### Claiming docs before work

Some tasks need exclusive ownership of a shared document before work can begin.
Declare that with `@h.selector`:

```python
@EntroQWorker.handler
async def process(task, docs):
    config = next(d for d in docs if d.key == 'settings')
    return M(
        M.deleting(task),
        M.changing(config, content={**config.content, 'last_run': 'now'}),
    )

@process.selector
async def process(task):
    return [DocClaim(namespace='/config', key=task.queue + '/settings')]
```

The selector runs before work begins. Docs are claimed exclusively and renewed
alongside the task. If a required doc is missing, the task is moved to the
error queue. If the doc is already claimed by another worker, the task is
retried after backoff.

### Custom finalization

After the handler returns (whether it returned a `Modification` or `None`),
the worker calls the finisher if one is registered. The finisher always runs
with stable task and doc versions — renewal has stopped by the time it is called.

Return `None` from the handler to skip the automatic `modify` and do all
finalization yourself:

```python
@EntroQWorker.handler
async def process(task, docs):
    compute_result(task.value)
    return None  # skip automatic modify; finisher handles everything

@process.finisher
async def process(task, docs):
    await eq.modify(M(M.deleting(task)))
```

Or return a `Modification` and use the finisher for side effects that need
stable versions — logging, metrics, external notifications:

```python
@EntroQWorker.handler
async def process(task, docs):
    return M(M.deleting(task))

@process.finisher
async def process(task, docs):
    audit_log.record(task.id, "completed")
```

### Class-based handlers

For handlers that carry state, subclass `Handler` directly and implement
`do_work`. Override `select` to declare doc claims and `finish` for custom
finalization.

```python
from entroq import Handler

class MyHandler(Handler):
    def __init__(self, db):
        self.db = db

    async def select(self, task) -> list[DocClaim]:
        return [DocClaim('/locks', task.value['resource'])]

    async def do_work(self, task, docs) -> Modification | None:
        self.result = await self.db.process(task.value)
        return None  # no automatic modify; finish handles everything

    async def finish(self, task, docs) -> None:
        # task and doc versions are stable here — renewal has stopped
        await eq.modify(M(
            M.deleting(task),
            M.inserting(TaskData('/results', value=self.result)),
        ))

worker = EntroQWorker(eq, '/jobs')
asyncio.run(worker.run(MyHandler(db=my_db)))
```

## Claiming tasks directly

`EntroQWorker` is the right tool for processing loops, but you can claim tasks
directly when you need fine-grained control.

`claim` blocks until a task is available:

```python
task = await eq.claim('/inbox', duration_ms=30_000)
```

Pass a list to claim from whichever queue has a task available, chosen
randomly if more than one does:

```python
task = await eq.claim(['/high-priority', '/normal', '/low'], duration_ms=30_000)
```

`try_claim` returns immediately — `None` if no task is available:

```python
task = await eq.try_claim('/inbox')
if task is None:
    print("nothing ready")
```

When claiming directly you are responsible for renewing and finalizing the
task before the lease expires. `EntroQWorker` handles all of that for you in
the normal processing loop.

## Modifying tasks and docs

All mutations go through a single atomic `modify` call. Build a `Modification`
from the factory methods and submit it:

```python
from entroq import Modification as M, TaskData, DocData

result = await eq.modify(M(
    M.deleting(task),
    M.inserting(TaskData(queue='/results', value={'status': 'done'})),
))

new_task = result.tasks_inserted[0]
```

`modify` raises `DependencyError` if any version constraint fails — a task was
renewed by another worker, a doc was modified, or an expected task is missing.
The operation is all-or-nothing; nothing is applied on failure.

```python
from entroq import DependencyError

try:
    await eq.modify(M(M.deleting(task)))
except DependencyError as e:
    print("lost the race:", e)
```

## Listings

These calls return a best-effort snapshot of current state. They are not
coordinated with `modify` and should not be used for correctness decisions —
use `Modification.depending` for that.

**Queue stats:**

```python
queues = await eq.queues()
for q in queues:
    print(q['name'], q['num_available'], '/', q['num_tasks'])
```

Filter by prefix or exact name:

```python
queues = await eq.queues(prefix='/inbox')
queues = await eq.queues(exact=['/inbox', '/results'])
```

**Tasks in a queue:**

```python
tasks = await eq.tasks('/inbox')
tasks = await eq.tasks('/inbox', limit=10)
tasks = await eq.tasks('/inbox', omit_values=True)  # skip payloads for large queues
```

**Docs in a namespace:**

```python
docs = await eq.docs(namespace='/config')
docs = await eq.docs(namespace='/config', key_start='a', key_end='m')
```

## What's next

- [[Getting Started with eqc]] — explore tasks from the command line without
  writing any code.
