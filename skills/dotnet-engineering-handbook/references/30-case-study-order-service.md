# Worked case study | An order and fulfillment service

[Back to the handbook](index.md)

The service in this chapter is fictional. It translates recurring observations from the archive into decisions a team can inspect together. The numbers are example planning values. The point is to exercise the decisions as a connected system, from a request through SQL, concurrency, delivery, and operation. The source discussions include a developer who used a feature-oriented C# API, a project that mixed EF Core writes with direct projections or SQL reads, and a practitioner who set up programmable .NET orchestration to tighten the feedback loop. [HN on feature organization](https://news.ycombinator.com/item?id=47577322) · [HN on separating read and write data access choices](https://news.ycombinator.com/item?id=46054829) · [HN on building a repeatable .NET environment](https://news.ycombinator.com/item?id=49332693)

## Specify the workflows before drawing an architecture

An authenticated buyer submits an order for an organization they belong to. A request contains a client-generated operation key and one to twenty order lines with a SKU and quantity. The system accepts an order only if all SKUs are available. It returns the accepted order ID and supports a way to retry if the original response was lost. A fulfillment worker eventually receives accepted orders. A support employee can check the status of orders for organizations assigned to them without changing an order. The app must remain responsive during a burst of normal orders and provide a clear signal when fulfillment is delayed.

These requirements suggest three workflows. The first is acceptance, which updates inventory, saves order state, and records work for delivery. The second is read and support access, which projects a limited status view. The third is asynchronous delivery and reconciliation. Start with a single app and a worker hosted alongside it or deployed separately using a small hosting configuration. A modular code boundary is sufficient early on. Split deployment when web traffic and worker throughput need different scaling, when independent rollout matters, or when the worker needs separate privileges or failure containment. Keep the product boundaries and stored facts consistent across the change.

Choose an actual unit for each promise. Define the HTTP latency target for successful writes at a given load. Define fulfillment in terms of time from accepted order to durable downstream acknowledgement. Track long-tail delays by tenant tier or other bounded classes, with a documented strategy for avoiding noisy cardinality. A 99% percentile statement with no window, normal input constraints, or successful-request denominator is hard to use. Equally, track whether acceptance and fulfillment are individually healthy so one problem does not hide inside the other's metric.

### The initial data model

| Record | Purpose | Constraints and notes |
| --- | --- | --- |
| `Inventory` | Current bookable stock per tenant and SKU | Composite identity, quantity stays nonnegative, concurrency token or database update condition |
| `Order` | Durable accepted order and its basic status | Tenant-scoped reads; check legal status transitions; unique order identifier |
| `OrderLine` | Canonical SKU, authorized quantity, and price at acceptance | Actual price source is selected in the workflow, with monetary semantics defined explicitly |
| `Operation` | Stored outcome of an idempotent client operation | Unique tenant and key, normalized request meaning, reference to an accepted result if present |
| `Outbox` | Fulfillment intent to deliver after order commit | Unique stable event identity, order association, serialization version, bounded retry state |

Select the system of record for each fact. Inventory and the accepted order live in the database. A broker records work in transit. An external fulfillment acknowledgement may carry its own durable identity. The UI shows an interpretation of those states. During recovery, use the correct system for the answer. A count of messages on the broker cannot establish how many orders were accepted, since duplicates, retries and successful delivery can erase the correspondence.

## Design request acceptance and idempotency together

Parse request DTOs at the HTTP edge. Resolve the actor and tenant from trusted state. Normalize the representation used for duplicate comparison only according to business semantics. If the order of lines is irrelevant, aggregate repeated SKUs or use a sorted representation with documented behavior. If input order determines presentation or fulfillment, preserve it. Hashing arbitrary JSON bytes is a valid exact-byte comparison contract, but it will treat insignificant representation differences as distinct unless a canonicalization contract says otherwise. Choose and test the intended equality.

Return the original durable result on an identical repeat. Report a conflict when the same key is reused for a different legitimate request under the same tenant. Keep failures visible to the caller. For a rejected order, decide which results are terminal at a given operation key. A team may allow a client to retry insufficient stock later by using a new operation key. A timeout when stock may already have been allocated belongs to a different category. Retrying the same operation key can resolve uncertainty. Record the retention window in client documentation and consider any downstream duplicate-delivery risk beyond it.

Use a unique database constraint as the final arbiter on the operation record. Two replicas can receive the same request at once. A `SELECT` that returns no record on either host cannot decide on its own that both writes are safe. If one insert wins and the other loses on the constraint, handle that specific conflict after the failed transaction is resolved, then find the winner's stored outcome. Some approaches instead reserve the operation first and use a state machine to complete it. That requires deciding how to recover an abandoned reservation and how clients observe a pending result. Choose based on transaction shape and recovery needs.

The domain operations that protect an invariant should be explicit. If all inventory lines must succeed together, put the stock updates, accepted order, operation result, and outbox insert in one relational transaction. Use conditional decrements or a proven optimistic concurrency approach. Sort affected keys consistently if your driver and write strategy permit it, and measure contention on popular SKUs. On an optimistic conflict, retry the whole transaction only if the application can correctly recompute state from fresh data, within a bounded budget. Do not retry only the final save on stale state. [HN on constructing and protecting invariants](https://news.ycombinator.com/item?id=47276538) · [Microsoft on EF Core concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency)

### Sketch the handler contract

```csharp
public sealed record PlaceOrder(
    Guid TenantId,
    string OperationKey,
    IReadOnlyList<RequestedLine> Lines);

public abstract record PlaceOrderResult
{
    private PlaceOrderResult() { }

    public sealed record Accepted(Guid OrderId, bool Replayed) : PlaceOrderResult;
    public sealed record UnknownSku(string Sku) : PlaceOrderResult;
    public sealed record Unavailable(string Sku) : PlaceOrderResult;
    public sealed record KeyConflict : PlaceOrderResult;
}
```

This sketch exposes decisions at the boundary without choosing a bus or result package. A result type can be mapped to an HTTP response, an internal operation status, or an administrative UI. The result concerns expected domain outcomes. Unexpected persistence or host failures are handled by the application's error and retry policy. A successful replay can return the same status and representation as the original operation, or an explicitly documented replay indicator. Monitor how frequently it occurs. A rise in replays can reflect upstream timeouts, a client retry bug, or good recovery from a network incident. [HN on representing C# outcomes in controller-facing services](https://news.ycombinator.com/item?id=46849121)

## Make fulfillment at least once with convergent effects

The outbox worker selects a bounded group of ready messages, claims or leases them according to the database design, and sends them with a stable event ID. Partition ordered work by order or another business key only if that order matters. Describe what is guaranteed within a partition and what happens if a handler is delayed or has a poison input. A global order can make every customer wait for one failure. The receiver records the event identity and applies its durable state change with a suitable atomicity boundary, or uses the downstream system's idempotency mechanism where available.

Trace three failure timelines during design. The process may die before committing the acceptance transaction. The HTTP response is absent and no accepted order exists, so the retry can proceed normally. The process may die after commit and before the response. The retry returns the stored order. The worker may die after downstream acceptance and before recording success. A later delivery uses the same event identity and the receiver treats it as a duplicate. These checks require fault injection in a controlled environment where the specific boundary is observable. Exercise at least one real concurrent pair of HTTP calls and one process restart. Single-threaded happy-path tests cannot demonstrate the uniqueness invariant under contention.

Track oldest pending outbox age as a service signal. The number of pending records is useful, but a worker can keep accepting easy items while one old order remains undelivered. Emit accepted, delivered, duplicate, deferred and terminal outcomes with bounded dimensions. Use IDs for trace or audit correlation under the application's retention policy. If downstream is unavailable, set a backoff appropriate to its recovery. The app can still accept orders during a short outage if product and capacity rules allow it. Establish the depth and age at which acceptance must be slowed or paused to protect recovery. Tell customer-facing users what status means while a dispatch is pending.

## Keep reading and support workflows focused

For order status, project the requested fields to a stable view and constrain tenant scope in the query. The user may need identifier, created time, independent line count, total, and fulfillment state. Avoid pulling the entire tracked graph and exposing internal operation keys or dispatch errors in a general API. Create an indexed order-history query that uses a deterministic ordering and a bounded page size. Decide what consistency the API promises for immediate reads after a write. If it routes to replicas or separate read models, start by meeting the workflow's actual confirmation needs.

When a page slows after real histories grow, measure SQL commands and data volume. HN's travel-system example reported substantial gains after removing repeated ORM queries in customer-facing paths. Another engineer warned that parameter typing can change execution plans even in straightforward C# and SQL Server integrations. Inspect command counts, representative application parameter metadata, and backend plans. Adopt a better projection or direct SQL where justified and retain the same database constraints and application semantics. [HN on fixing repeated queries in customer pages](https://news.ycombinator.com/item?id=46360722) · [HN on parameter metadata and indexing](https://news.ycombinator.com/item?id=47283225)

Operator views deserve their own permissions and contracts. A support employee needs to answer whether the order was accepted and whether fulfillment is late. The operational workflow may require dispatch attempt history and a way to request a safe redelivery. Give redelivery its own scoped permission and record the event in audit logs. Make it clear whether the action resets a lease, reuses an event identifier, or sends a new authorized instruction. Resolve ordinary issues by operation key, order ID, or trace ID so operators can investigate without exporting raw payloads.

## Write a high-signal verification plan

Use domain tests for quantity, price and order-state rules. Use production-engine integration tests for scoped unique keys, optimistic conflicts, transaction rollback and resource queries. Use the actual ASP.NET Core host for policy and public response behavior. The following grid makes failure and its public observation explicit. A 2025 comment argues that tests tightly bound to implementation details create more churn than confidence. Define the promise first, then use the smallest test boundary that actually includes its owner. [HN on testing observable behavior](https://news.ycombinator.com/item?id=43600169)

| Exercise | Expected outcome | Scope required |
| --- | --- | --- |
| Submit one valid order | Accepted receipt, inventory changes exactly once, one delivery intent | Published request pipeline and database |
| Submit same operation twice concurrently | Same durable order outcome, single stock decrement | Two real requests sharing a real database |
| Reuse key for different contents | Explicit conflict, stored order untouched | HTTP API and operation table |
| Submit an insufficient-stock order | Useful expected failure, inventory and outbox unchanged | Real database transaction with several lines |
| Lose the response after commit | Same key resolves stored acceptance | Controlled application failpoint or external interruption with verified commit |
| Worker terminates after acknowledgement | Duplicate delivery harmless on restart | Worker, receiver, and durable boundary |
| Read another tenant's order | Disallowed and no cross-tenant data exposed | Actual authorization and query path |
| Roll previous app and new app together | Both understand the overlap schema and event versions | Database, worker, and representative deployment settings |

Prepare deterministic fixtures with two tenants, several SKUs, a hot SKU, and an authorized buyer for each. Respect the same uniqueness constraints and mappings as production. Track how many attempts run and test what a cancellation before acknowledgement means to each side. Use controlled completion and failure points instead of sleeps when checking the race. Once those cases are in place, remove the relevant constraint or handler guard on a scratch branch and confirm the test can detect the change. Clean up after the experiment.

## Ship a changeset and rehearse failure

For a new fulfillment status, add an optional column and keep previous consumers reading the older shape during the transition. Deploy compatible readers before requiring a new field from writers. Backfill in measured batches if needed and track completeness. After the rollback window and once old artifacts are gone, tighten the constraint. The same compatibility idea applies to events sent to downstream services. Use an event version policy with a known period during which new and old recipients interoperate. Rehearse both forward change and operational rollback with real data shapes.

Set up a release dashboard with acceptance rate and latency, database pool wait, count of operation-key conflicts, oldest pending age, and delivery success. Include a link from the deployment revision to the source and artifact identity. Capture actual startup and health signals in the post-release smoke run. Run a load scenario with a slow fulfillment receiver and a second scenario with contention on one SKU. Observe the backlog and order acceptance independently. Agree on when the operator should stop promotion, reduce admission or concurrency, and trigger a known-good release path.

At the end of the first iteration, re-evaluate complexity using evidence. If there has never been significant contention and interactive queries are straightforward, a direct EF projection and a single worker may continue to serve the workload well. If a partner repeatedly times out or operations must scale independently, you now have the right boundaries and evidence to improve them. The useful deliverable is a system whose guarantees can be demonstrated under the failures the product actually sees.

## Tabletop exercise | The backlog that made a healthy API look broken

Consider a first operational exercise a month after release. The accepted-order API is returning successful responses within its usual latency. An operator sees fulfillment age rising. Support tickets say several buyers clicked again after waiting for a status update. The team has three inputs. The application's acceptance rate is normal, its duplicate-operation observations increased, and the fulfillment worker reports a combination of successes and ambiguous timeouts. Those observations are compatible with several possible incidents, from a downstream slowdown to a client UI bug. Start by finding the boundary where useful work stopped advancing. Separate what the application knows from what the downstream system has acknowledged.

Choose a few authorized case IDs and classify them in a table. Determine when each was submitted, when the order and outbox record committed, how many outbound attempts it had, and what is known about each result. Compare the worst age against the oldest deliverable item and against the age of messages waiting on future backoff. If dashboards present age without those categories, one poison message can obscure a broadly healthy queue, or categorizing only active sends can hide a stalled backlog. Keep a raw operational query that answers the two questions explicitly. Use safe keys rather than payload content to join the relevant records and logs.

Take one case where the external call timed out. Query the supported downstream reconciliation interface by the sender's stable operation identity if it exists. If the external system already acted, record the observed outcome using the application's reconciliation workflow. Treat it as confirmation rather than a new operation. If its state is unknown and the partner's idempotency contract is strong, allow the original worker path to retry with the same identity. If no safe verification or duplicate prevention is available, preserve the uncertain state and use the agreed business escalation. Sending a new event with a new identifier can create a second shipment precisely when the original one is about to become visible.

In this exercise, imagine that the first few samples all resolve to active external orders, but newer records reveal a different pattern. The downstream endpoint is receiving many retries, starts new work more slowly, and times out more often when retries accumulate. Each instance individually respects a limit, while the fleet-wide total still exceeds the usable downstream quota. Compare the concurrent outbound-call distribution against past healthy intervals. Check when replicas were added and whether each worker ran the same retry policy. Read the actual number of attempts emitted as well as the number of stored orders. This evidence can support a reduction in effective concurrency as a first recovery step, while preserving durable orders in the application. [HN on overlapping I/O and its benefits](https://news.ycombinator.com/item?id=47800975) · [HN on task coordination primitives](https://news.ycombinator.com/item?id=46052735)

Define observable recovery criteria before changing anything. For example, stop adding new worker capacity, lower the outbound concurrency to a preapproved setting, and confirm that success rate improves while accepted work stays intact. Watch backlog age as well as count. It may grow temporarily as incoming demand exceeds the deliberately reduced rate. Once observed useful delivery rate exceeds the normal acceptance rate, forecast whether the system can drain in time. Use a range rather than extrapolating from the first seconds after a change. Preserve the ability to pause new admission if product and policy thresholds require intervention.

Now check the client retry behavior. If users saw “sending” after the order was already persisted and refreshed manually, the API's correct handling of duplicate calls may have protected stock but left users confused. Add an example to the client contract showing which response carries the order ID and how the UI checks durable state after its own timeout. Render acceptance and fulfillment as separate visible transitions. If the operation is pending external confirmation, give a safe update action and a clear status. Keep any automatic retries tied to the original operation key. Test a departure and return to the page so a browser refresh cannot replace the operation key before recovery.

### Debrief the exercise with concrete evidence

| Question | Evidence you want before closing the exercise |
| --- | --- |
| Did the system lose accepted work? | Durable accepted records and correlated outbox messages agree for the affected time window, with explained exceptions |
| Did any orders trigger duplicate fulfillment? | Reconciled send identities and external acknowledgements, including ambiguous timeout cases |
| Did the observed health signal reflect user impact? | Separate acceptance and fulfillment measures linked to the user-facing status contract |
| Is the new worker limit safe? | A repeatable workload showing improved useful delivery rate under the constrained dependency |
| Can support answer buyer questions? | An auditable lookup path and clear actions for accepted, delayed, confirmed, and uncertain outcomes |
| What prevents a recurrence? | Explicit fleet-level capacity ownership and a repeatable timeout or restart scenario in staging |

Run the debrief without collapsing business and engineering facts. Engineers can establish which side accepted each operation and which guard held. Product and support decide what buyers should be told and when the workflow can accept more orders while old ones wait. Record the new operating playbook and revise the next load exercise to cover the pattern across replicas. Retain a small fixture that models the incident without using production customer data. If a future dependency migration changes acknowledgement semantics, the fixture should tell maintainers which part of the recovery flow must change with it.

## Follow-up change | Add price reservations without widening the transaction

Months later, product wants to hold quoted prices for 15 minutes. It might seem natural to call the pricing service from the inventory transaction. Trace the impact first. A remote call holds database resources during its network and retry budget. Its failure can lengthen the transaction and amplify contention on already popular SKUs. The pricing call and local transaction do not automatically share atomicity. The correct boundary depends on what a quote promises and how downstream pricing communicates expiry.

Write a quote contract containing a stable quote identity, beneficiary, eligible items, price and currency, validity interval, and trusted source. A quote lookup can run before the local transaction when it returns an immutable authorization that can be checked for scope and expiry. Store the chosen quote identity and accepted amount in the order. If the pricing system permits the same quote to be redeemed only once across services, decide where that single-use guarantee lives. A local uniqueness constraint suffices only for a product where every redemption uses the same local authority. If quote reservation must happen remotely, design a recorded intermediate state and a workflow that can release or reconcile the reservation. [HN on preserving invariants through public operations](https://news.ycombinator.com/item?id=47276538)

Confirm the exact instant that counts as acceptance for a time-limited quote. A request that arrives one second before expiry may still wait before committing. The product can honor the request's time of validated admission, or require the quote to be valid at the durable transition. Either can be implemented when explicitly chosen, and each has implications for clocks, fairness, and recovery. Inject a `TimeProvider` where application decisions depend on time, store the chosen reference instant, and test the edge around expiry. When retrying an already committed request, find the original outcome before re-evaluating expiry. Otherwise the client may get an expiry response after the system previously placed the order. [HN on controlling time in asynchronous .NET tests](https://news.ycombinator.com/item?id=47836682)

Plan a data migration for multiple app versions. Add optional quote fields and ensure old orders still load with their original pricing behavior. Deploy consumers that understand optional quote information before any event producer relies on it. A job backfilling a display projection must distinguish “old model had no quote” from “quote was expected but the data is corrupt.” Add targeted monitoring on exceptions for the latter. Restrict writes that depend on new schema until enough of the fleet can enforce them. Define when clients can rely on the new response fields and whether another API version is justified. Use one reversible transition at a time so a failed rollout does not require reconstructing lost pricing information.

For verification, create controlled quote fixtures with one valid record, one expired, one owned by another tenant, and one that conflicts with the amount a client supplied. Exercise concurrent usage if the same quote is single-use. Simulate the pricing service being slow before local admission and assert that the inventory transaction did not begin while waiting. Exercise a worker rendering an old order beside a new quoted order. Compare the public response, the payment and dispatch events, and the operator view against the policy. Test the same operations from a previously deployed client version and one from the new client build. This increasingly complete exercise exposes where apparently small domain changes cross more boundaries than the initial endpoint suggests.
