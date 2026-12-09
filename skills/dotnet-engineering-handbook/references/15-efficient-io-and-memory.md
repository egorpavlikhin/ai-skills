# Efficient I/O, buffers, and data movement

[Back to the handbook](index.md)

## Give each byte a reason to cross a boundary

A September 2025 discussion described starting with ordinary collections and streams, then adding more specialized C# features as measurement justified them. One participant in the zero-copy thread found spans valuable for slicing a shared buffer. Another expected database and cache time to dominate in a content application. Those reports fit together. The useful unit of analysis is the end-to-end data path, and allocation-sensitive operations are worth identifying inside it. Count requests, bytes transferred, buffer lifetimes, and host limits before choosing an implementation. [HN on progressively refining ordinary C#](https://news.ycombinator.com/item?id=45288165) · [HN on slicing shared memory](https://news.ycombinator.com/item?id=45421154) · [HN on databases and caching dominating some workloads](https://news.ycombinator.com/item?id=45423926)

Consider a customer export. A naive path queries tracked entities, maps every row into a list, serializes that list into a string, encodes it as UTF-8, compresses the entire response into another buffer, and only then begins transmission. Each step might be appropriate in a different product. Together they can lead to several simultaneous representations, long time to first byte, and high memory when exports overlap. Decide which representations the workflow actually needs. Project a stable schema from the database. Stream records or use measured bounded chunks. Encode once. Avoid keeping a complete compressed and uncompressed copy in the same process when the protocol permits a streaming encoder.

First identify which properties require materialization. Signing a complete file, reporting its checksum before transfer, retrying from a named offset, and supporting a downloadable artifact after the request ends can all justify spooling to disk or object storage. Deliberately stage an artifact with bounded storage and a lifecycle rather than holding an open HTTP request and a growing memory stream indefinitely. For interactive downloads where partial output is acceptable, streaming can be simpler. Define how a caller detects incomplete output and whether it can resume or must restart. Memory efficiency by itself cannot select the product contract.

## Count work in flight in bytes as well as messages

A channel with a capacity of 100 work items limits the number of references in its queue. If the item includes an arbitrarily large payload, it may impose little useful bound on memory. Apply size limits at ingestion and queue descriptors for durable payloads when appropriate. A queue of descriptors can let callers retrieve the actual data with bounded buffers when a worker has capacity. Bound the number of active workers, pending work, per-tenant operations, and the maximum size of each buffer. Backpressure should reach the component capable of slowing admission or redirecting work to a durable store.

As a planning calculation, 32 simultaneous exports with at most two 64 KiB buffers per request account for about 4 MiB of those explicit buffers. Add compressed encoder state, database provider batches, transport buffers, and framework overhead before estimating total memory. An unbounded list growing to 10 MiB per export can alone contribute hundreds of MiB at the same concurrency. A calculation like this is an initial budget. Validate with the actual providers and hosting conditions because buffers can be retained, rounded up, or pooled in ways the local code does not expose.

Set an admission policy for traffic exceeding the budget. For a background queue you can often make producers wait up to a deadline or decline and invite retry after delay. For a stream, return an agreed request-too-large response when size can be detected before committing a response. If you accept compressed input, distinguish compressed bytes from decoded bytes and limit both. Set limits based on legitimate inputs and failure behavior. A short payload-size histogram from real workloads can show whether a proposed limit protects the service and still supports expected clients.

## Own buffers and consume borrowed data on time

The HN thread about `ArrayPool<T>` asked how much of a measured improvement comes from the pool policy and how much from explicitly borrowing and returning memory. That is a helpful benchmark question. Pooling trades allocations for a lifecycle contract and potentially higher memory retention. Prefer an ordinary allocation in code that runs infrequently or where returning the resource safely is difficult. Consider pooling for frequently repeated, moderately large buffers when a profiling run demonstrates pressure and the lifetime is easy to prove. [HN on the cost model of ArrayPool](https://news.ycombinator.com/item?id=46646243) · [HN on safe low-level operations in managed code](https://news.ycombinator.com/item?id=46861563)

`Span<T>` represents a temporary view of a range of memory. `Memory<T>` can be stored and may cross asynchronous boundaries, but it does not by itself guarantee that the backing storage stays valid for as long as it is stored. Before passing a view to a collaborator, specify whether the collaborator reads it within the call, awaits its use before returning, or takes ownership beyond the call. If the owner can return or dispose the backing storage, the borrower must finish before that happens. Prefer copying a small view at an asynchronous queue boundary when it materially simplifies the ownership story. [Microsoft on memory and span ownership](https://learn.microsoft.com/en-us/dotnet/standard/memory-and-spans/memory-t-usage-guidelines)

This example is an allocation-conscious sketch for copying with an application-defined maximum. It assumes the destination can be abandoned or discarded if an error is raised after partial output. When the destination represents an object with a durable published name, write to a temporary destination and publish only after the copy succeeds. Limit bytes elsewhere too if an intermediary expands the data after this copy.

```csharp
using System.Buffers;

static async Task<long> CopyWithinLimitAsync(
    Stream input,
    Stream output,
    long maximumBytes,
    bool clearBuffer,
    CancellationToken cancellationToken)
{
    ArgumentOutOfRangeException.ThrowIfNegative(maximumBytes);

    const int chunkSize = 64 * 1024;
    byte[] array = ArrayPool<byte>.Shared.Rent(chunkSize);
    try
    {
        long written = 0;
        while (true)
        {
            int count = await input.ReadAsync(
                array.AsMemory(0, chunkSize), cancellationToken);
            if (count == 0)
                return written;

            if (count > maximumBytes - written)
                throw new InvalidDataException("Input exceeded the maximum size.");

            await output.WriteAsync(array.AsMemory(0, count), cancellationToken);
            written += count;
        }
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(array, clearArray: clearBuffer);
    }
}
```

Before adopting it, compare with built-in copy operations if the limit is enforced elsewhere. A commenter discussing Mono and CoreCLR pointed out that contemporary base class library implementations already make use of spans and pooling. Replacing a built-in based on what its name suggests can shift complexity into code that matches neither its original correctness nor its efficiency. Use the simplest robust API that supplies the actual contract. [HN on memory optimization in the base class library](https://news.ycombinator.com/item?id=46426883)

Test the example with a stream that returns one byte, then several short reads, then end of stream. A stream can produce fewer bytes than the supplied buffer size during a successful read. Also exercise an empty input, an exact limit, one byte above the limit, failure during write, and cancellation between iterations. Use a destination with visible commit behavior to verify that an unsuccessful copy cannot become a labeled completed artifact. For sensitive data, align clearing, logging, and temporary storage with your real handling policy, and avoid assuming that clearing this buffer also clears copies elsewhere in the pipeline.

## Choose streaming abstractions by the consumer

Use `IAsyncEnumerable<T>` when a caller consumes application records one at a time and wants a natural asynchronous iteration model. Track ownership of connections, readers, and files across enumeration. When a database stream is read directly into a slow HTTP response, the speed of the client can determine how long the database connection is occupied. Consider chunking into bounded pages, temporary storage, or separate job delivery if slow clients make connection occupancy unacceptable. Use an explicit cancellation token that reaches the enumerator and underlying I/O, and make early exit dispose the resources it owns. [HN on the usefulness of explicit cancellation](https://news.ycombinator.com/item?id=47676004)

Use `Stream` for straightforward byte copying or for adapters whose external libraries already expose streams. Use `System.IO.Pipelines` when a framed protocol needs efficient incremental parsing across dirty boundaries and you can maintain the extra state. A frame can end in a later segment, and several frames can share one segment. Treat consumed and examined positions as separate decisions. The consumed position is data that can be released. The examined position is how far you inspected before needing more data. If a method reads a frame from pipe buffers, it must finish consuming borrowed data or copy it into memory it owns before advancing the reader past it. [Microsoft on System.IO.Pipelines](https://learn.microsoft.com/en-us/dotnet/standard/io/pipelines)

For a newline-delimited stream, decide whether the final record may omit the newline, whether blank records are accepted, and what encoding is legal. Keep a maximum frame size and stop retaining input when the limit is exceeded. Test delimiters split across buffer boundaries and the end of input while a frame is incomplete. Use a fixture that yields the same record in many segment layouts. For length-prefixed formats, validate and bound the length before renting or allocating, and use checked conversions from external lengths to internal indexes. If the application cannot safely resynchronize after a malformed record, record the failure and close the logical stream according to the protocol.

## Use spans at a narrow, well-tested boundary

If a parser matches a handful of invariant ASCII tokens, it can compare their UTF-8 bytes directly inside a `ReadOnlySpan<byte>`. That can avoid conversion and substring creation. Once the format requires user-facing text or normalization, use text APIs with explicit encoding and comparison rules. Bytes, UTF-16 code units, Unicode scalar values, and displayed characters give different units for length and slicing. Choose the unit from the contract. A fast parser that splits a valid multibyte character or compares culture-sensitive data ordinally in the wrong context breaks correctness.

Keep specialized validation together. Use `TryParse` where malformed input is an expected branch and define how a caller distinguishes bad syntax, overflow, and missing data when the distinction matters. Use `stackalloc` for small predictable buffers that do not escape, with a threshold justified by call depth and input distribution. Data-derived sizes should be bounded before they reach stack allocation. The January and February 2026 discussions note that .NET's memory APIs allow a managed baseline with explicit control where needed. Constrain the optimized path to the part that actually benefits from those choices. [HN on safe scoped allocation](https://news.ycombinator.com/item?id=47003262) · [HN on opting into unsafe code](https://news.ycombinator.com/item?id=48251300)

To validate a span-based tokenizer, keep a readable reference implementation in the tests or compare to the standard parser whose semantics you adopted. Compare accepted and rejected values across empty segments, leading whitespace, exact boundaries, Unicode cases, and very large inputs. Include the replacement's failure path in benchmarks if bad inputs are common. Over-allocating a tiny temporary on a rare failure might be acceptable. Throwing thousands of exceptions from expected parsing failures in an import creates a different workload and a different result.

## Choose JSON mechanisms by contract and payload shape

Use a DTO or explicit JSON contract at public boundaries. Projecting the required values can reduce both CPU and network bytes. Apply naming and enum policies consistently. Define how missing, null, and unknown fields behave. A service that parses external JSON with `JsonDocument` should dispose it at the appropriate boundary. A `JsonElement` borrowed from a disposed document becomes unusable unless it was cloned or otherwise materialized while the document was still valid. Take advantage of streamed parsing when a full tree is unnecessary and the input grammar permits leaving data on the stream.

Source generation is a deployment and performance option. Register every serialization path you rely on, including types carried by a generic envelope, configured polymorphic subtypes, and error contracts that only appear on failure. Test by publishing with the actual settings you plan to deploy. When switching from a library with different JSON defaults, compare date formatting, numeric handling, property names, constructor behavior, dictionaries, omitted values, and unknown-field semantics on representative payloads. Those are compatibility checks alongside performance checks. [Microsoft on source generation in System.Text.Json](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/reflection-vs-source-generation)

## Diagnose a real slow-consumer failure

Suppose an export endpoint is fast in a developer test and memory stays stable with one client. In production, when ten clients download slowly, application memory grows and database queries stop obtaining connections. Compare telemetry for bytes sent, current exports, request time, pending connections, and process memory. Look for the lifetime of each open reader and the point where serialization waits on the network. Check whether the endpoint or middleware buffers responses and whether compression changes buffering. Validate in a controlled test with a deliberately slow but legitimate receiver.

Several solutions may pass single-client benchmarks. Reducing buffer size can cap one part of memory usage but leaves a reader reserved for the whole download. Releasing the reader after a bounded page limits occupancy but needs pagination semantics stable enough for the export. A background worker can spool an artifact and let the web server transfer it independently, at the cost of disk or object storage, time to availability, cleanup, and a job status contract. Compare each against product needs such as point-in-time visibility, maximum export size, secure retention, cancellation, and resume. Run load with the expected mix of slow and fast clients before signing off.

## Batch durable writes behind a completion handle

When many callers each need a durable write, one flush per caller makes the disk or database round trip the bottleneck. A December 2025 practitioner described a pattern used in several .NET messaging implementations. Each caller puts its item and a `TaskCompletionSource` on a local queue. One writer, or a small fixed number, takes a batch from the queue and writes it in one transaction or one flush. The writer then completes or fails every completion source in that batch. The comment pointed to the write processor in Akka.Persistence.Sql as a compact example. [HN on group-commit writers](https://news.ycombinator.com/item?id=46198266)

Use a bounded `Channel<T>` for the queue so producers wait when the writer falls behind. Create each completion source with `TaskCreationOptions.RunContinuationsAsynchronously` so caller continuations do not run on the writer's thread. Close a batch on size, record count or a short time limit, and test that one slow item still makes forward progress. A caller who cancels after its item joined a batch cannot take the write back. Treat that case as an uncertain outcome, as described in the [consistency chapter](21-consistency-and-recovery.md). Databases apply the same idea internally. PostgreSQL's `commit_delay` setting groups commits, and its default is zero. [Microsoft on channels](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels) · [PostgreSQL WAL settings](https://www.postgresql.org/docs/current/runtime-config-wal.html)

## Review the data path

- Draw the input, decoded form, working representation, and output. Locate any time two full copies coexist.
- Put bounds on bytes, concurrency, queued work, and the lifetime of borrowed buffers.
- Test short reads, cancellation, early iterator exit, and failure after partial output.
- Verify encoding, size units, and boundary semantics with representative and adversarially large valid inputs.
- Measure total application impact and resource headroom before replacing a simple API with specialized memory handling.
