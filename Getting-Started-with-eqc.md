# Getting Started with eqc

This tutorial walks through spinning up an EntroQ service and using `eqc` — the
command-line client — to insert, inspect, claim, and manage tasks. By the end
you'll have a feel for the task lifecycle and a live view that shows queue state
changing in real time.

## Prerequisites

- Docker
- Go 1.21+ (for installing `eqc`)

## 1. Start the service

The `entroq-mem` image runs an in-memory EntroQ service with a write-ahead
journal for crash recovery. For this tutorial persistence doesn't matter, so
skip the volume. Also note that unless you are using an HTTP JSON client (e.g.,
writing Python workers), you don't have to expose port 9100. It's shown here
anyway.

```sh
docker run --rm --name entroq -p 37706:37706 -p 9100:9100 ghcr.io/shiblon/entroq-mem:latest
```

Two ports are exposed:

| Port  | Protocol      | Used by                                 |
|-------|---------------|-----------------------------------------|
| 37706 | gRPC          | `eqc` and Go clients                    |
| 9100  | HTTP          | JSON/Connect API (Python client), Prometheus `/metrics` |

Leave this running. Open two more terminal windows.

## 2. Install eqc

```sh
go install github.com/shiblon/entroq/cmd/eqc@latest
```

If you don't have Go installed, `eqc` is also available inside the container.
Prefix any command with `docker exec entroq` and it works the same way:

```sh
docker exec entroq eqc stats
docker exec entroq eqc ins -q /inbox -v '"hello"'
```

The rest of this tutorial shows bare `eqc` commands; prepend `docker exec entroq`
if you're going that route.

Verify it can reach the service:

```sh
eqc stats
```

An empty table is a healthy response:

```
QUEUE  SIZE  FUTURE  AVAILABLE  CLAIMED  MAX CLAIMS
```

By default `eqc` connects to `:37706`. Use `-s <host>:<port>` to point it
elsewhere.

## 3. Watch queue stats (Terminal 1)

Keep this running in a dedicated terminal. It refreshes every two seconds and
shows the state of every queue live.

```sh
watch eqc stats
```

Column meanings:

| Column     | Meaning                                          |
|------------|--------------------------------------------------|
| SIZE       | Total tasks in the queue                         |
| FUTURE     | Tasks scheduled to arrive later                  |
| AVAILABLE  | Tasks ready to be claimed right now              |
| CLAIMED    | Tasks currently held by a worker                 |
| MAX CLAIMS | Highest claim count seen on any single task      |

## 4. Insert tasks (Terminal 2)

Task values are **JSON**. A plain word like `hello` is not valid; a JSON string
requires quotes inside the shell quotes:

```sh
# object value
eqc ins -q /inbox -v '{"job": "resize-image", "file": "photo.jpg"}'

# string value — note the inner double quotes
eqc ins -q /inbox -v '"process-report"'

# numeric value
eqc ins -q /inbox -v '42'

# no value (null)
eqc ins -q /inbox
```

Each `ins` call prints the inserted task(s) as JSON, including the assigned ID.
Watch Terminal 1 — `/inbox` appears and AVAILABLE climbs with each insert.

Insert several at once with multiple `-v` flags:

```sh
eqc ins -q /inbox -v '"task-a"' -v '"task-b"' -v '"task-c"'
```

## 5. List tasks

```sh
eqc ts -q /inbox
```

Each task is printed as a JSON object. The `id` field is the ID you'll use for
`rm` and `mod`. The `at` field is when the task becomes available; `claimant`
is non-empty only while it's claimed.

## 6. Claim a task

```sh
eqc claim -q /inbox
```

This blocks until a task is available, then prints the claimed task and exits.
Watch Terminal 1: AVAILABLE drops by one and CLAIMED rises by one. The claim
lasts 30 seconds (the default); after that the task goes back to AVAILABLE if
nobody deleted or modified it. This is the lease — it's how EntroQ tolerates
worker crashes without losing work.

Repeat `-q` to claim from multiple queues at once — whichever has a task
available, chosen randomly if more than one does:

```sh
eqc claim -q /inbox -q /inbox/priority
```

For a non-blocking attempt that returns immediately if all queues are empty:

```sh
eqc claim --try -q /inbox
```

## 7. Schedule a future task

```sh
eqc ins -q /inbox -v '"arrives-in-30s"' -i 30s
```

Watch Terminal 1: FUTURE increments immediately, then ticks down to AVAILABLE
after 30 seconds. Useful for retries, scheduled work, or delayed processing.

## 8. Remove a task

Grab an ID from `eqc ts` output, then:

```sh
eqc rm -t <id>
```

`rm` retries automatically if the task happens to be claimed. Add `--force` to
delete it even if it's currently held by a worker (spoof the claimant).

## 9. Move a task to another queue

```sh
eqc mod -t <id> -Q /processed
```

Watch Terminal 1: `/inbox` SIZE drops, `/processed` appears. Use this pattern
to model pipeline stages — tasks flow from queue to queue as workers pick them
up and route them onward.

You can change the value at the same time:

```sh
eqc mod -t <id> -Q /processed -v '{"status": "done"}'
```

## 10. Get raw JSON from queue stats

`eqc stats` is an alias for `eqc qs` that formats output as a table.
`eqc qs` gives you JSON — a single object keyed by queue name — which pipes
well into `jq`:

```sh
eqc qs | jq '.["/inbox"]'
```

## What's next

- [[Go Workers]] — write a worker that claims and processes tasks in a loop,
  with automatic lease renewal and structured error handling.
