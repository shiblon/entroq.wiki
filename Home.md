EntroQ is a task queue built around strong atomicity and reliability.
Producers insert tasks into named queues; workers claim and process them.
What sets EntroQ apart is **inter-queue atomicity**: a worker can delete its
input task and insert results into another queue in a single operation, with
no window between acknowledgement and forwarding. This eliminates the
ack/next race that makes other queue-based systems hard to use correctly in
pipelines.

## Tutorials

- [[Getting Started with eqc]] — spin up a service and explore tasks from the command line.
- [[Python Workers]] — write async workers using the Python client.
- [[TypeScript Workers]] — write async workers using the TypeScript/JavaScript client.
- [[Recipes]] — trampoline, fan-out, fan-in, and microservice mesh patterns.
- [[Durable Calls]] — recoverable request/response work with cancellation and abandonment cleanup.
- [[Exactly Once Across Boundaries]] — exactly-once when a commit spans another EntroQ instance, an external store, or files.

## EntroQ V1 proposals:

- [[V1 Proposal]]

EntroQ design proposals:

- [[Asynchronous Thinking for Microservice System Design]]
- [[Claim Pattern Proposal]]
- [[Faster Memory Backend Proposal]] (implemented)
- [[WAL Proposal]] (implemented)
- [[RBAC Proposal]] (implemented)
- [[Worker Retries Proposal]] (implemented)
- [[Namespaces Proposal]] (convenience functions implemented)
