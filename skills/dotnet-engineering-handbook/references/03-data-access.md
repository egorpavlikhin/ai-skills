# Relational data access with EF Core and SQL

[Back to the guide](index.md)

## Choose data access per operation

A November 2025 commenter described using EF Core change tracking for writes and either projections or Dapper for reads. In an August 2026 comment, a developer valued Dapper for SQL queries with several result shapes. A December 2025 contributor described fixing recurring customer-page N+1 calls by migrating selected paths to SQL and Dapper. Together, those comments support a practical default. Use EF Core for operations that benefit from tracking, relationship handling, and a unit of work. Start ordinary reads with a small projection. Use hand-written SQL when a critical query is clearer or easier to tune that way. You can make the choice per query while retaining one schema and one deployment process. [HN on projections and writes](https://news.ycombinator.com/item?id=46054829) · [HN on Dapper result mapping](https://news.ycombinator.com/item?id=49413171) · [HN on an N+1 cleanup](https://news.ycombinator.com/item?id=46360722)

Use a short-lived `DbContext` scoped to a request or unit of work. Let the application workflow decide which changes belong together and where `SaveChangesAsync` happens. Use tracking when you intend to update the loaded entities or need identity resolution and a consistent tracked graph. A pure DTO projection usually contains no entity instance to track. For read-only entity queries, `AsNoTracking()` can remove tracking overhead when its semantics fit. If the projection includes an entity, check the actual materialization behavior. Avoid returning a live query or a tracked entity from a boundary whose caller cannot reasonably know when the context closes. [Microsoft on efficient querying](https://learn.microsoft.com/en-us/ef/core/performance/efficient-querying) · [Microsoft on tracking](https://learn.microsoft.com/en-us/ef/core/querying/tracking)

## Start with the SQL shape and the row count

Suppose a page needs open order numbers, dates, and total amounts. Pull those columns only, cap the result, and make the ordering deterministic. For an interactive pageable view, pair the ordering with an index shape justified by the query plan and by the write cost of maintaining it. This example returns the first page and assumes a unique `Id` within the result.

```csharp
var page = await db.Orders
    .Where(order => order.AccountId == accountId && order.Status == OrderStatus.Open)
    .OrderByDescending(order => order.CreatedAt)
    .ThenByDescending(order => order.Id)
    .Select(order => new OrderRow(order.Id, order.CreatedAt, order.Total))
    .Take(50)
    .ToListAsync(cancellationToken);
```

For the next page, a cursor can carry both the last `CreatedAt` and `Id`. The predicate follows the ordering by requesting rows with an earlier timestamp, or the same timestamp and a smaller ID. Preserve the exact timestamp precision from the database. If callers need arbitrary page jumps, offset pagination may fit better. Measure it at realistic offsets and define what happens when rows are inserted or removed while someone pages. For an export, consider streaming or bounded batches with a stable boundary and observe how long the operation holds a database connection. [Microsoft on EF Core pagination](https://learn.microsoft.com/en-us/ef/core/querying/pagination)

An N+1 query hides a network round trip behind a per-row operation. Observe command count alongside elapsed time. Reproduce with one and a hundred parent rows and watch whether the number of queries grows with the number of parents. Project through the relationship, fetch children in a bounded batch, or write a query that matches the actual shape. A single query can also multiply rows if it joins sibling collections. An order with ten lines and eight adjustments can generate 80 joined rows for that order before materialization. Recent EF discussion called this out directly. Compare projection, a split query, or a small read model. Split queries can introduce extra commands and consistency considerations if concurrent writes occur during the read. Use the behavior of your provider and EF Core version to decide whether a transaction or another shape is justified. [HN on cartesian explosion](https://news.ycombinator.com/item?id=48879398) · [Microsoft on single and split queries](https://learn.microsoft.com/en-us/ef/core/querying/single-split-queries)

## Inspect parameter metadata along with the execution plan

The March 2026 Dapper discussion surfaces a SQL Server problem that can survive both code review and a quick console test. A parameter whose type differs from the indexed column can trigger an implicit conversion. In a particular schema and collation, that can change plan quality or index use. A second commenter reported seeing the class of issue with Entity Framework too. The lesson applies to both tooling choices. Capture the command with representative parameters and their database types, lengths, and precision. Reproduce the application parameter shape when asking the database for its plan. Confirm the effects using actual rows and logical reads. [HN on a Dapper parameter surprise](https://news.ycombinator.com/item?id=47283225) · [HN on the same risk with EF](https://news.ycombinator.com/item?id=47282723)

For EF, check provider mappings and configure actual storage types deliberately. For Dapper, pass parameters, using explicit metadata where inference is unsuitable. For instance, confirm whether your SQL Server schema expects an ANSI or Unicode parameter. Parameterize values and map any genuinely dynamic SQL syntax, such as a sort field, from a small allowlist of known choices. Test null and empty values, skewed data and common parameter distributions. Use query tags or safe identifiers to correlate slow commands in production, and keep sensitive parameter values out of shared logs.

## Give every retriable write a consistency story

Use a transaction for relational updates that need to commit together. Make concurrency explicit where a stale read could overwrite a newer result. With EF optimistic concurrency, catch the conflict at the boundary that can either ask the caller to reload or deliberately recompute against the current state. Use database uniqueness or conditional updates to protect invariants shared across replicas. For retries, check whether the first attempt could already have committed, and implement idempotency on stable business or operation identifiers. [Microsoft on EF Core concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency) · [Microsoft on transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions)

For example, creating an order and requesting a fulfillment message are two different durable effects. Write the order and an outbox row in one database transaction. A separate worker sends the message and records delivery progress. A crash between send and acknowledgement can lead to duplicates, so give the message a stable identity and let consumers handle repeated delivery. Test duplicate submissions against the database constraint and test a worker restart at the delivery boundary. Keep this machinery for operations whose recovery requirements warrant it.

## Deploy migrations as reviewed changes

A 2025 comment notes how convenient EF migrations make rebuilding a development database. For production, inspect and rehearse the actual migration. Decide who applies it, how long it can lock a heavily used table, and how the old and new application versions behave while both are running. Build a reviewed script or migration bundle and run it in a controlled deployment step with its own privileges. Record its outcome. For a column replacement, a common sequence adds the new shape, backfills in bounded batches, serves both application versions, then removes the old shape after the rollback window. Test fresh creation and upgrade from a realistic prior schema. Rehearse recovery differently for reversible schema changes and destructive data changes. [HN on migrations and local setup](https://news.ycombinator.com/item?id=45495302) · [Microsoft on applying EF Core migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying)

## Review a database change

- Check expected row cardinality, command count, parameter types, and plan on the production engine.
- Locate execution, context lifetime, and ownership of any database transaction.
- Exercise simultaneous writes with the same logical key and confirm the losing request's contract.
- Confirm query correctness on large, empty, and unevenly distributed datasets.
- Rehearse the schema transition with both versions of the app present.
