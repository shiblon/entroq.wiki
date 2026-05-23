# TypeScript Workers

This tutorial covers the TypeScript/JavaScript client for EntroQ. Like the
Python client, it talks to the HTTP/JSON API on port 9100.

```sh
docker run --rm --name entroq -p 9100:9100 ghcr.io/shiblon/entroq-mem:latest
```

Install the client:

```sh
npm install entroq
```

Connect:

```ts
import { EntroQClient, EntroQWorker } from "entroq";

const client = new EntroQClient({ baseUrl: "http://localhost:9100" });
```

## Inserting tasks

Workers process tasks; something has to put them there first. Insert via
`modify`, the same call workers use internally:

```ts
await client.modify({
  inserts: [{ queue: "/inbox", atMs: "0", value: { file: "photo.jpg" } }],
});
```

Insert several at once — all land atomically:

```ts
await client.modify({
  inserts: [
    { queue: "/inbox", atMs: "0", value: { file: "a.jpg" } },
    { queue: "/inbox", atMs: "0", value: { file: "b.jpg" } },
    { queue: "/inbox", atMs: "0", value: { file: "c.jpg" } },
  ],
});
```

Schedule a task to arrive in the future (`atMs` is milliseconds since epoch
as a string):

```ts
await client.modify({
  inserts: [{
    queue: "/inbox",
    atMs: String(Date.now() + 5 * 60_000),
    value: { file: "photo.jpg" },
  }],
});
```

**The key pattern — atomic pipeline step.** A worker deleting its input task
and inserting the next task in the same `modify` call means there is no window
where work disappears or gets processed twice. This is the core reliability
guarantee:

```ts
await worker.run("/inbox", async (task, docs) => {
  const result = await doWork(task.value);
  return {
    deletes: [{ id: task.id, version: task.version, queue: task.queue }], // ack
    inserts: [{ queue: "/results", atMs: "0", value: result }],           // forward
  }; // both happen atomically — no ack/next race
});
```

## Workers

The worker owns the claim-renew-modify lifecycle. You define what to do with
each task; the worker handles everything else: blocking until a task arrives,
renewing the lease in the background while work runs, and committing the result
atomically once work is done.

### Defining a handler

The simplest handler is a plain async function passed directly to `run()`. It
receives the claimed task and a (possibly empty) list of docs, and returns a
modify request describing what to do next.

```ts
const worker = new EntroQWorker(client);

await worker.run("/inbox", async (task, docs) => {
  console.log("Working on", task.id, task.value);
  return { deletes: [{ id: task.id, version: task.version, queue: task.queue }] };
});
```

`run()` loops forever, claiming one task at a time, until the process is killed,
the handler throws `EntroQStopWorker`, or `worker.stop()` is called.

Pass an array to claim from whichever queue has a task available, chosen
randomly if more than one does:

```ts
await worker.run(["/high-priority", "/normal"], async (task, docs) => { ... });
```

### Returning a modify request

The handler returns a plain object matching the modify request shape. The worker
fixes up task and doc versions to the latest renewal before submitting it, so
you never need to track version numbers yourself.

```ts
await worker.run("/inbox", async (task, docs) => {
  const result = await doHeavyWork(task.value);
  return {
    deletes: [{ id: task.id, version: task.version, queue: task.queue }],
    inserts: [{ queue: "/results", atMs: "0", value: result }],
  };
});
```

Common patterns:

| Operation | Shape |
|---|---|
| Delete task | `deletes: [{ id, version, queue }]` |
| Move to another queue | `changes: [{ oldId: { id, version, queue }, newData: { queue: "/done", atMs: "0", value } }]` |
| Insert a new task | `inserts: [{ queue: "/next", atMs: "0", value }]` |
| Insert a future task | `inserts: [{ queue: "/retry", atMs: String(Date.now() + 60_000), value }]` |
| Version-pin without modifying | `depends: [{ id, version, queue }]` |

All operations in one request are applied atomically. `atMs: "0"` means
available immediately.

### Error handling

Throw one of three sentinel errors from your handler to control flow without
crashing the worker:

```ts
import { EntroQStopWorker, EntroQRetryError, EntroQMoveError } from "entroq";

await worker.run("/inbox", async (task, docs) => {
  try {
    return await callExternalService(task);
  } catch (e) {
    if (isTransient(e)) throw new EntroQRetryError("service unavailable");
    if (isBadPayload(e)) throw new EntroQMoveError(e.message, "/inbox/err");
  }
  if (shouldStop) throw new EntroQStopWorker();
});
```

| Error | Effect |
|---|---|
| `EntroQRetryError(msg)` | Re-queue with `atMs` advanced by `retryDelayMs`; increments `attempt` |
| `EntroQRetryError(msg, delayMs)` | Same, with a specific delay |
| `EntroQMoveError(msg, queue)` | Move task to the given queue |
| `EntroQMoveError(msg)` | Move to `errQueue` configured on the worker (or let claim expire if none) |
| `EntroQStopWorker()` | Let the current claim expire naturally, then exit `run()` |

Any other thrown value is logged and the worker continues with the next task.

### Worker options

Options go to the constructor; queues go to `run()`:

```ts
const worker = new EntroQWorker(client, {
  leaseMs:       30_000,  // lease length and renewal interval
  pollMs:         5_000,  // how long to poll when the queue is empty
  backoffMs:     10_000,  // delay after an infrastructure error
  errQueue:    "/inbox/err", // default destination for EntroQMoveError with no queue
  retryDelayMs:  30_000,  // base delay for EntroQRetryError
  maxAttempts:       5,   // auto-move to errQueue after this many attempts (0 = disabled)
});
```

### Selector and finisher — the builder

When you need a selector or finisher, use `EntroQWorker.handler()` to build
the handler before passing it to `run()`. Each method returns a new immutable
builder:

```ts
const handle = EntroQWorker.handler(async (task, docs) => {
  const config = docs[0];
  return {
    deletes: [{ id: task.id, version: task.version, queue: task.queue }],
    docChanges: [{
      oldId: { namespace: config.namespace, id: config.id, version: config.version },
      newData: { namespace: config.namespace, key: config.key,
                 secondaryKey: config.secondaryKey,
                 content: { ...config.content, lastRun: Date.now() }, atMs: "0" },
    }],
  };
}).selector(async (task) => [
  { namespace: "/config", key: task.queue + "/settings" },
]);

await worker.run("/inbox", handle);
```

The selector runs before work begins. Docs are claimed exclusively and renewed
alongside the task. If a required doc is missing, the task is moved to the
error queue. If the doc is already claimed by another worker, the task is
retried after backoff.

### Custom finalization

If the handler returns `void`, the finisher handles cleanup. If the handler
returns a modify request, the worker applies it and then calls the finisher.
Either way, **the finisher always runs if present**, with stable task and doc
versions — renewal has stopped by the time it is called.

```ts
const handle = EntroQWorker.handler(async (task, docs) => {
  await computeResult(task.value);
  // return void — finisher handles the modify
}).finisher(async (task, docs) => {
  // task and doc versions are stable here
  await client.modify({
    deletes: [{ id: task.id, version: task.version, queue: task.queue }],
  });
});
```

Or use it for side effects alongside a returned modification:

```ts
const handle = EntroQWorker.handler(async (task, docs) => {
  return { deletes: [{ id: task.id, version: task.version, queue: task.queue }] };
}).finisher(async (task, docs) => {
  auditLog.record(task.id, "completed");
});
```

Selector, handler, and finisher can all be chained in one expression:

```ts
const handle = EntroQWorker.handler(async (task, docs) => { ... })
  .selector(async (task) => [...])
  .finisher(async (task, docs) => { ... });
```

## Claiming tasks directly

`EntroQWorker` is the right tool for processing loops, but you can claim tasks
directly when you need fine-grained control.

`claim` blocks until a task is available:

```ts
const { task } = await client.claim(["/inbox"], 30_000);
```

`tryClaim` returns immediately — `task` is absent if nothing is available:

```ts
const { task } = await client.tryClaim(["/inbox"]);
if (!task) console.log("nothing ready");
```

When claiming directly you are responsible for renewing and finalizing the task
before the lease expires. `EntroQWorker` handles all of that for you in the
normal processing loop.

## Modifying tasks and docs

All mutations go through a single atomic `modify` call:

```ts
const resp = await client.modify({
  deletes: [{ id: task.id, version: task.version, queue: task.queue }],
  inserts: [{ queue: "/results", atMs: "0", value: { status: "done" } }],
});

const newTask = resp.inserted?.[0];
```

`modify` throws on any failure — a version mismatch, a missing expected task,
or a doc that was claimed by another worker. The operation is all-or-nothing;
nothing is applied on failure.

## Listings

These calls return a best-effort snapshot of current state. They are not
coordinated with `modify` and should not be used for correctness decisions —
use `depends` in a modify request for that.

**Queue stats:**

```ts
const { queues } = await client.queues();
for (const q of queues) {
  console.log(q.name, q.numAvailable, "/", q.numTasks);
}
```

Filter by prefix or exact name:

```ts
const { queues } = await client.queues({ matchPrefix: ["/inbox"] });
const { queues } = await client.queues({ matchExact: ["/inbox", "/results"] });
```

**Tasks in a queue:**

```ts
const { tasks } = await client.tasks({ queue: "/inbox" });
const { tasks } = await client.tasks({ queue: "/inbox", limit: 10 });
const { tasks } = await client.tasks({ queue: "/inbox", omitValues: true });
```

**Docs in a namespace:**

```ts
const { docs } = await client.docs({ query: { namespace: "/config" } });
const { docs } = await client.docs({
  query: { namespace: "/config", keyStart: "a", keyEnd: "m" },
});
```

**Doc namespace stats:**

```ts
const { namespaces } = await client.namespaceStats();
for (const ns of namespaces) {
  console.log(ns.name, ns.numDocs, "docs,", ns.numClaimed, "claimed");
}
```

## What's next

- [[Getting Started with eqc]] — explore tasks from the command line without
  writing any code.
- [[Python Workers]] — the Python client, for comparison.
