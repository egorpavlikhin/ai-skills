# Imports, exports, and batch processing

[Back to the handbook](index.md)

## Define the reproducibility contract before choosing a file format

A 2026 HN author describes expanding a .NET data tool because users needed a particular storage format. Another developer, writing about network-bound ETL, observed that delay, paging, and external dependencies dominated language runtime speed for their jobs. Those examples point to requirements an import or export design needs early. Identify who produces files, who consumes them, the schema and encoding they actually support, the data and snapshot policy, and whether a job should give the same output if retried tomorrow with its original parameters. [HN on adding formats for real .NET data workloads](https://news.ycombinator.com/item?id=47208272) · [HN on network and pagination costs in ETL](https://news.ycombinator.com/item?id=49988490)

A CSV export for analysts, a reconciliation file signed for an external partner, and a Parquet snapshot loaded into a warehouse may share source tables but have different promises. CSV is often human-inspectable, and dialect and escaping details affect interoperability. An export containing a literal multiline note needs a parser that respects quoting and record boundaries. A columnar snapshot can support efficient analytical scans and carry rich types, but consumers must agree on schema evolution and partition semantics. A partner format can have uncommon requirements for ordering, line endings, decimal placement, character repertoire, and filenames. Put these in a versioned contract and include several realistic fixtures.

Document whether the job reports a point-in-time view, an ordered stream of updates, or a fresh read at each step. A file that claims to represent the final state as of midnight needs a repeatable database or source boundary. A sequence of page queries over a changing table can produce duplicates or miss records depending on the ordering and update patterns. A cursor alone gives a traversal order. Choose a snapshot transaction where the engine and load support it, capture a stable upper-bound watermark with immutable ordering, materialize source identifiers, or read from a deliberate historical view. Describe what happens to edits and deletions after the job starts. [HN on split-query correctness and deterministic ordering](https://news.ycombinator.com/item?id=40508619)

## Break jobs into durable stages with clear commit points

For an import, useful stages are received, classified, parsed, validated, applied, and final. Decide which changes may become visible before the last stage. An inventory snapshot spelling every SKU's stock often needs atomic publication. A system can load a staging table, record valid counts and validation errors, then switch the active snapshot in a short transaction. A transaction encompassing millions of rows can lock or retain state for too long. A stream of independent events may admit smaller committed batches, provided the source gives stable identity and the result tolerates partial completion with resumability.

For an export, record requested parameters and the chosen snapshot boundary before starting work. Write to a temporary destination or an immutable object name. Count rows and record a checksum where it helps the consumer verify transfer and provenance. Publish a manifest or indicate completion only when the whole artifact is durable and visible. For multipart outputs, include the segment order, length, and version in the manifest. A downloader should be able to distinguish an empty export, an actively running export, and a failed job with an incomplete object without inspecting temporary filenames.

Durable progress is not the same thing as UI progress. Job duration and item counts can be provisional. A persisted checkpoint is meaningful only when its associated data is safe and the next attempt can continue from it. For a batch apply, update the checkpoint in the same transaction as the committed rows if both live in the same store. When data and checkpoint live in different systems, design a convergence mechanism. Using stable row or message IDs can turn repeating a committed batch after a crash into an ordinary recovery path. The workload benefits from the same separation of authorization, acceptance, and durable outcome discussed in the [consistency chapter](21-consistency-and-recovery.md).

## Track identity and duplicates at the right level

Give the submitted file an immutable association with its import job. If storage version identifiers are available, retain them. A content hash helps identify an unchanged upload, and should not by itself be used to infer that two people intended the same action. Include tenant, format version, and relevant options in the job's identity policy. Give each committed source row a stable key when repeats are allowed. For a historical snapshot with one record per SKU, a natural key plus the snapshot identity may suffice. For an append-only event stream a source event ID is usually needed. Document whether conflicting repeats are rejected, merged, or treated as corrections.

An example importing 200,000 customer updates can process chunks into a staging table with columns for import ID, row number, canonical source ID, and parse status. A set-based validation finds duplicate source IDs and missing references. The application then produces an actionable error file or applies the validated changes according to policy. Store the line and field names needed for corrections. Keep sensitive values out of broad logging and only include them in appropriately protected error artifacts where the user must see them. A retry of the same job should agree about row identities and not append a second copy of already applied changes.

For API-based ETL, store the upstream record version or time window alongside your progress if the source exposes it. Record per-tenant or per-stream pagination positions. A partner may expire an opaque cursor after a delay. Decide whether you can rebuild from a bounded time or order range with deduplication. Reconcile expected counts and high-water marks regularly. Track where the foreign system's ordering guarantee ends and where a local reordering or tie-breaker begins. This is especially important if more than one importer can update the same local record.

## Use bounded parsing and controlled concurrency

Before scaling parsing, separate network transfer, decoding, validation, and database write times. If the database is saturated by row-by-row writes, five more parser tasks can create a backlog without raising throughput. Set an explicit buffer capacity and maximum record size. When possible, apply set-based writes through a tested provider path. Ensure test fixtures use batch shapes and error handling compatible with the production provider. An HN example on C# file reading and deserialization helps motivate inspecting the actual pipeline before optimizing individual operations. [HN on understanding the file-to-object workload](https://news.ycombinator.com/item?id=46415619) · [HN on base library I/O optimizations](https://news.ycombinator.com/item?id=46426883)

A bounded pipeline can read decoded records, validate them using CPU-limited workers, and send stable batches to a database writer whose concurrency follows measured connection capacity. For many workloads one staging writer with good bulk operations is adequate. Be explicit when parallel work changes ordering. If a consumer needs diagnostic row order, carry a sequence or row number so logs and reports can be resolved even if stages complete out of order. Capacity that scales with available CPU is useful only when the slowest stage benefits from it. Measure backpressure as queue occupancy and age, along with queueing delays reported at each boundary.

For parsing, declare the encoding, delimiters, quoting, whitespace rules, and control characters. Decide what a missing header and a duplicated column mean. Validate exact IDs using appropriate ordinal or canonicalization rules, and parse money and dates according to the format specification rather than process locale. Reject out-of-range values as recoverable row errors where safe. Stop the entire job when metadata or structure is ambiguous and the parser cannot reliably locate the next record. A bounded list of error examples can accompany counts grouped by category. An unrestricted error list can consume memory and storage on the very input you designed to reject.

### Plan a precise checkpoint

This sketch assumes a transaction over the checkpoint and database writes, and an ordered source whose cursor can be reopened consistently. `NextCursor` is the first point after the committed records, according to the chosen source contract. A version check or exclusive lease ensures a stale worker cannot move the cursor backwards. Retry starts from the last durable checkpoint.

```csharp
await using var transaction = await db.Database.BeginTransactionAsync(token);
var checkpoint = await checkpoints.LoadForBatchAsync(jobId, token);
checkpoint.RequireExpectedCursor(batch.StartCursor);

await writer.StageRowsAsync(jobId, batch.Rows, token);
checkpoint.Advance(batch.NextCursor, batch.Rows.Count);

await db.SaveChangesAsync(token);
await transaction.CommitAsync(token);
```

The example assumes `writer` and `checkpoints` share the transaction. If the writer invokes bulk loading over a separate connection, it must explicitly participate in the same transaction where supported, or use an alternative generation-based protocol. An opaque API cursor may be a string rather than a computed byte position. For compressed or variable-width input, recovering by naïvely seeking to a byte offset can resume within an encoded character or unaligned frame. Prefer a format-supported cursor or a restart strategy that can safely re-read and deduplicate.

## Report meaningfully to clients and operators

Publish phases and durable outcomes the operator can act on. For an import, useful totals include bytes consumed, rows parsed, rows accepted, rows rejected, and rows actually applied. In a staging architecture, accepted and applied can differ until publication. Include elapsed time and time since the last successfully committed checkpoint. For an export, use an artifact publication state with checksum and size when complete. Avoid a percentage when the denominator is unknown or shifting. A phase plus rows processed is often clearer than progress that stalls near 100 percent for an unknown amount of time.

Preserve a stable way to inspect job details after the triggering request ends. The initial HTTP call can acknowledge a persisted job and return its identifier. A subsequent read determines scope from the caller's authenticated identity and projects safe status. Any cancellation endpoint has a contract with the stage machine. It can attempt to stop future work, but a committed transaction or published artifact may have already succeeded. Record the final outcome with enough detail to make retry or cleanup safe. [HN on cancellation ownership and cooperation](https://news.ycombinator.com/item?id=47676004)

Separate retryable errors from user-fixable errors and forced stops. Network timeouts, provider rate limits, a missing source object, and unsupported schema all need different next actions. Retries should have bounded attempts and account for upstream request budgets. Preserve the cause and phase in operator-facing diagnostics without exposing sensitive data. A third-party provider that changes payload shape can fail an entire job family. Alert on a clustered increase in rejected jobs and allow the configured pause to stop new admission while preserving input artifacts for controlled recovery.

## Verify with larger and less well-behaved inputs

Create fixtures that represent a tiny run, typical run, high-percentile run, and one above the advertised limit. Include malformed but realistic cases such as quoted newlines, empty values, duplicate keys, incorrect encoding, a stale cursor, and a conflicting update after the initial read. Stop a worker before and after the commit and verify resumability. In export tests, compare manifest counts with bytes and records actually delivered. For representative large files, compare storage cleanup on success, cancellation, and error. Check how many imports can run before database and host limits are reached.

Reconcile counts outside the job as well as inside it. An external system can acknowledge fewer records than your local sender considers complete. Define who compares count and checksum, who owns support for differences, and how long artifacts are available. A replay should reference the original source and target contracts instead of silently running with new field mappings. If schema or validation changed intentionally, migrate the job or create a new version with clear lineage. Never change what an existing checkpoint means in place while old workers can still use it.

## Review a batch workflow

- Identify the source version, ordering, snapshot semantics, and the durable point at which a record becomes visible.
- Bound record size, work queued, concurrency, and storage use at every stage.
- Test continuation across failures from the actual durable checkpoint.
- Give operators separate measures of parsed, accepted, applied, and rejected work.
- Verify temporary artifacts and credentials are cleaned up under both successful and interrupted runs.
