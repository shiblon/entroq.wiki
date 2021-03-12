# WAL Proposal for In-Memory Implementation

The in-memory implementation of EntroQ is extremely fast, even though it relies on whole-system locks to manage tasks. Tasks are easily found in memory, and queues are each given their own heap structure, making true multi-user parallel access unnecessary for any reasonable application. Indeed, Google's original Task Master (Workflow System) on which this idea is based (from the SRE Book) is single-threaded.

What is lacking in the in-memory implementation is persistence: it is truly, completely ephemeral. To get persistence behavior in early 2021, you currently have to use the PostgreSQL backend implementation. That implementation is fairly performant, but not everyone wants to manage a PostgreSQL instance.

To add persistance, a write-ahead log (WAL) would be helpful. This proposal is about the changes needed to implement a WAL in the existing in-memory implementation, including a discussion of some of the potential tradeoffs inherent in tying file sync operations to EntroQ task management in what would otherwise be a completely in-memory (and thus very fast) solution.

## WAL Implementations

Contrary to popular belief, WALs are not exactly rocket science. There are some subtleties hiding in them, such as how to handle end-of-file corruption in early termination contexts, but by and large they are quite simple: you write records, one at a time, to the end of a file. When the file gets to a certain capacity, you switch to a new file. Using standard naming conventions, you can always tell which files are which, ensuring that their names are lexicographically ordered. So long as only one process is accessing the WAL, correctness is relatively easy to achieve.

This description of its simplicity, of course, exposes a few things that are *not* simple:

- When more than one process writes to the log, there can be weeping and wailing involved with the level of intense corruption that results.
- File syncs are quite expensive, but without a sync for every entry written, there is no guarantee that the data arrived to disk.
- End-of-file corruption must be handled gracefully so that restarts result in successful reads. Depending on how corrupt end-of-file states are handled (e.g., whether the process ignores bad records and just moves on with life), middle-of-file corruption may also need to be detected and handled appropriately.
- Log rotation and compaction is a little bit tricky, as well. Several approaches exist, all of which have associated trade-offs.

We discuss an implementation below that we feel strikes a balance between implementation simplicity, efficiency, and safety.

## Consistent Overhead Byte Stuffing

An important technique for ensuring that corruption in a log can be detected and ignored is called [Consistent Overhead Byte Stuffing](https://www.pvk.ca/Blog/2021/01/11/stuff-your-logs/), or COBS. The idea is to use a self-synchronizing data representation. An excellent and common example of this idea is the UTF-8 standard, where continuation bytes and and initial bytes differ in their high bits: you can thus tell them apart.

Essentially, a COBS strategy picks a byte as a separator, then encodes the data to avoid that byte. This isn't quite the same as simply "escaping" a certain byte, though. See the article for details. It _is_ simple to implement, however, and it has some lovely properties, so we make use of it in this proposal.

## In-Use Logging

Assuming a simple COBS log writer/reader implementation is created for this purpose, we have essentially a write-ahead log at our disposal. With this at the ready, every mutating operation in EntroQ can then be written to this log as it is also performed in memory. Mutating operations include claims, deletions, insertions, and changes. As a reminder, claims are mutating because they set the ETA, update the claim count, and increment a task's version. This last part, the version increment, is the most critical, as it ensures that other lagging claimants cannot commit changes to a task that has been reassigned. Essentially, anything that increments a task's version number is considered a mutating operation. Plain reads are not mutating, though mutating operations that include dependencies (which do not mutate, but do depend on task ID/version pairs _existing_) will include that dependency information in the log: it is an essential part of whether a transaction succeeds.

### WAL Entry Format

There is already a protocol buffer definition that describes a `Claim` or `Modify` operation, and this can be reused as the format for the WAL entries. That is convenient, but not likely to be very performant: protocol buffer creation and serialization is not known for being fast. Alternatively, the `entroq.Modification` struct could be an interesting candidate, using [`encoding/gob`](https://pkg.go.dev/encoding/gob) to do serialization. This is the approach assumed here. What remains is a way of signaling that a record is a claim or a modification, but this can easily encoded into a prefix byte.

### WAL Write Strategy

Assuming good serialization of records and an existing WAL implementation, it remains to add WAL writes to the in-memory implementation of EntroQ. With filesystem caching and sync disabled (except at OS-specified intervals, the default being about 30 seconds, typically), high throughput can be achieved if writes are performed synchronously with in-memory operations. The operation can simply not return until a write  returns, as well.

For particularly sensitive situations, a user option to sync every time can also be added, drastically reducing performance, but increasing reliability of the system in the face of events like power loss. This is expected to be used only rarely, however, as fault-tolerant systems such as LevelDB find that they do not really require this level of fault tolerance in actual practice.

If desired, an option to sync every N commits can also be given, striking a balance between safety and performance. To ensure that these commits are serialized without incurring an unnecessary sync penalty on random transactions, they can be pushed into a write operation channel consumed by a single goroutine, and that goroutine can be responsible for counting the remaining steps to a forced filesystem sync operation. With an appropriately sized channel buffer, this can be relatively non-blocking. It will still result in slowdowns in some cases, as syncs are not free and systems under heavy load will likely fill the buffer quickly, but it can smooth out usage spikes.

### Recovery from the WAL

TODO

### WAL Compaction

TODO