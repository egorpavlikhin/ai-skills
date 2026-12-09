# Consistency and recovery across transactional boundaries

[Back to the guide](index.md)

The critical question in a distributed .NET workflow is which component can know that a change occurred. An API can commit before the response reaches the caller. A provider can carry out a request that times out at the client. A relay can publish a message and lose the broker’s confirmation. Each component needs an observable outcome and a recovery rule for the point where its knowledge stops. This chapter treats those cases as persisted state transitions rather than HTTP success codes or exception counts.

## Name the invariant and its owner

Use the module responsible for a business invariant as the starting point. A single relational transaction can ensure that an order and its line items commit together, that an allocation records a decrement and a reservation, or that a ledger entry balances its debits and credits. When there is one store that owns the invariant, keeping all affected writes together is often simpler than introducing coordination between services. Use constraints and suitable transaction semantics to defend invariants that have to survive concurrent requests. A domain rule expressed only as `if (count < limit)` in application code can be true on two replica threads at once.

A January 2026 Hacker News contributor recalled losing domain events after saving their corresponding rows, then moving the publication intent to the same SQL durability boundary. The example matters because a faster message system could never tell whether a disconnected producer had already committed its row. A February reply put an outbox, resumability, and a full durable execution framework on a continuum, useful for deciding how much infrastructure this invariant needs. Start by naming the atomic fact and the downstream systems with latency or consistency commitments. Then list the operations that cross a boundary and can become uncertain independently. [HN on disappearing domain events](https://news.ycombinator.com/item?id=46814870) · [HN on outboxes versus durable execution](https://news.ycombinator.com/item?id=46838704)

| Question | Example for an export order | Recorded fact |
| --- | --- | --- |
| Who accepts the business decision? | The export application validates access and accepts the request. | One operation record scoped to the customer and export command. |
| Who owns the completed effect? | The artifact store owns a published object, and the application names the current result. | Stable object key, checksum or version, and the persisted result pointer. |
| Who can observe external success? | The email provider may accept delivery before the caller receives confirmation. | Provider operation ID plus local observed disposition. |
| Who can correct a discrepancy? | A reconciliation worker checks overdue operations and escalates unresolved cases. | An audited transition based on evidence from the owning system. |

Separate an authoritative resource from its projections. A cache, search index, customer dashboard, or analytics pipeline can lag an order store while the authoritative workflow stays correct. Document the freshness window and show pending states where the delay affects customers. If a recent write must be immediately visible to its caller, route that read to an authoritative location or provide a documented version-aware read mechanism. A generalized claim of eventual consistency gives the operator no way to decide whether a two-minute delay is ordinary or a business incident.

## Design an idempotency contract over one operation

Idempotency means retrying the same logical operation cannot produce an additional business effect. HTTP method semantics can help establish expectations, but they do not guarantee that a particular endpoint implementation actually controls duplication. A caller typically generates one stable operation key at the moment it decides what to do and preserves it across retries. Scope the unique key by authenticated tenant and operation type or route semantics, so one customer cannot find another customer’s result and an unrelated operation does not consume the same namespace. A resource ID can double as the key when the operation contract and namespace support that use. A dedicated idempotency key helps when one resource admits several different actions.

One May 2026 HN commenter described a checkout timeout followed by a changed cart submitted with the old key. The provider replayed success for the original purchase while the user believed it covered the changed item list. The discussion included disagreement about key design and concurrent behavior. A robust interpretation stores a payload fingerprint beside the unique key and compares it on lookup. It does not use the fingerprint as a second component that creates another independently valid identity for an altered payload. An unchanged payload may be intentionally submitted in two distinct purchases, so content hashing alone cannot identify user intent. [HN on checkout key reuse](https://news.ycombinator.com/item?id=48082998) · [HN disagreement about payload-derived keys](https://news.ycombinator.com/item?id=48084048) · [HN on concurrent key enforcement](https://news.ycombinator.com/item?id=48086354)

Choose which fields define sameness. Normalize the validated command when serialization differences such as whitespace or ordering have no business meaning. Include meaningful changes, such as cart revision, currency, shipping destination when it affects the sale, or explicitly supplied options. Use a documented canonicalization rule across versions and serializers. If canonicalization changes during deployment, retain enough metadata to compare repeats under the original version. Storing the original command for comparison can aid investigation but increases data retention obligations. Store a fingerprint of the allowed view when you only need equality checks. Keep personal or sensitive inputs out of operational logs.

Define what each outcome means. A stable key and same fingerprint can return the prior result or a location from which to retrieve it. A stable key with changed input can return a documented conflict and preserve the original operation. A same-key request in progress can wait only if short, bounded transactions make that acceptable and compatible with service latency. For long operations, return the existing operation status and a practical polling policy. Authenticate and authorize the client before revealing any operation details on retry. If the requester no longer has access to a result, respond according to the current access policy while preserving the prior durable outcome. [HN on transaction and replay policy choices](https://news.ycombinator.com/item?id=48098829)

## Enforce the race in the database

Consider two replicas that handle the first submission simultaneously. Each can query and see no earlier record. Both can then attempt a write. A uniqueness constraint means only one can establish ownership for the same tenant, operation type, and key. Map the known conflict into a result by loading the winner in a fresh usable transaction or via a provider-specific atomic acquisition operation. Some database providers invalidate a transaction after a failed command. A generic catch-and-continue on the same context can mask the original conflict or poison subsequent reads. Enforce uniqueness in infrastructure and expose the intended semantics in the application rather than relying on one dictionary or one process lock.

The following sketch shows a local acceptance contract. The database adapter performs the insert or lookup and returns a discriminated result. The command fingerprint is supplied after validated canonicalization. A `Created` result means one operation row and any required local acceptance facts have committed, including an outbox entry when publication is required.

```csharp
public sealed record ExportCommand(
    Guid TenantId,
    string IdempotencyKey,
    string RequestFingerprint,
    Guid DocumentId);

public abstract record ExportAdmission
{
    public sealed record Created(Guid OperationId) : ExportAdmission;
    public sealed record Existing(Guid OperationId) : ExportAdmission;
    public sealed record DifferentRequest : ExportAdmission;
}

public interface IExportAdmissions
{
    Task<ExportAdmission> AcceptAsync(
        ExportCommand command, CancellationToken cancellationToken);
}

static IResult ToHttp(ExportAdmission admission) => admission switch
{
    ExportAdmission.Created(var id) =>
        Results.Accepted($"/operations/{id}", new { id }),
    ExportAdmission.Existing(var id) =>
        Results.Accepted($"/operations/{id}", new { id }),
    ExportAdmission.DifferentRequest =>
        Results.Conflict(new { code = "operation_key_reused" }),
    _ => throw new InvalidOperationException("Unknown admission outcome.")
};
```

Returning the current status directly or replaying the stored original status can also be valid. In this sketch, acceptance is a receipt and clients retrieve the result using its location. Keep the authorization check on that query. Consider how long idempotency records remain. When the allowed replay horizon is seven days, a retry on day eight must still have a defined disposition. The system can reject expired keys, keep lightweight tombstones, or limit the contract explicitly and protect longer-lived business invariants separately. Deleting an idempotency record without a policy can accidentally allow a historic checkout to initiate a new purchase.

Test a concurrent race using a real relational provider. Have two separate contexts start attempts using the same key and fingerprint. Verify one durable outcome and precisely one intended outbox record. Run with changed fingerprints and ensure the winner’s content is preserved. Simulate a caller whose connection is interrupted after the database confirms commit and before it reads the response. An integration test that only calls the endpoint twice in sequence may verify happy-path replay while entirely missing double execution under contention.

## Connect committed state to publication intent

Create an outbox row in the same transaction as the business record that needs announcing. Include enough metadata to publish the event after restart. Examples are event ID, aggregate ID and version, time, routing type, schema version, and either the immutable payload or a reference that can safely reproduce the intended historical state. Serializing a live object after fetching it from the database later can accidentally publish current state with a historic version number. If the downstream consumer expects a snapshot, define when it was captured and the meaning of any reference.

An EF Core entity for an outbox item is ordinary relational data. Build and add it explicitly during the operation or use a carefully tested context-level mechanism when several application paths share the same convention. A save interceptor can centralize plumbing, but the application still owns what signals a real business event and how retries interact with mutation. Materialize event IDs before an operation that may be retried. Verify that the intended insert and event occur in the same transaction for every execution route, including imports or background updates. Adding a publish call to `SaveChangesAsync` cannot make an external broker transactionally share that database commit. [Microsoft on transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-outbox-cosmos)

Separate dispatch from the ambient database transaction. The relay can claim an eligible row in a short transaction and send it while holding a bounded lease. After a broker confirmation, it marks the row published if it still owns the claim. If a process falls over after send and before marking, a second relay can send the same event ID. The consumer must apply its local business effect once. Track oldest unpublished row age, pending rows, dispatch outcome, and stale leases. A table whose last successful send was hours ago needs a stronger signal than a process heartbeat that still reports the relay running.

Choose between a polling relay and change-data capture by measuring throughput, existing infrastructure, acceptable latency, and handoff semantics. Polling can fit a small team that already operates the relational store. Bound polling cost, add an index aligned with eligible records, retain evidence independently of active queue volume, and cap retry churn. A change-feed operation can avoid frequent polling and provide a checkpoint; it still needs replay semantics, ordering rules, and recovery after checkpoint loss. Document how a relay is rebuilt from persisted state and where the downstream deduplication boundary sits.

## Make external ambiguity visible and recoverable

A payment provider, storage service, or email platform can perform an operation that the caller never sees confirmed. A November 2026 HN contributor reported duplicated phone or SMS behavior when an orchestration layer saw an incomplete response and retried an operation already underway. A May payment discussion highlighted stable provider-side idempotency when the caller cannot share a transaction with the provider. The design problem is to tell the difference between not attempted, attempted but still uncertain, successful, and known failed, so recovery starts from the best known fact. [HN on duplicate effects after ambiguous responses](https://news.ycombinator.com/item?id=50479970) · [HN on provider idempotency for ambiguous sends](https://news.ycombinator.com/item?id=48099066)

Create a local intent before invoking the external provider. Store a correlation identity owned by that local intent and use it as a provider idempotency key where the provider supports suitable semantics. Enforce provider retention windows and response behavior. A provider may retain keys for less time than your local job can be unresolved. If the call times out, record an unknown result, request status by provider ID or correlation, or retry with the exact same identity only within the provider’s allowed policy. Establish precedence among a direct response, a webhook, and reconciliation. A webhook can arrive before the client receives success and sometimes arrive more than once. Update state through explicit transitions that accept legitimate duplicates and flag irreconcilable facts.

Plan how to resume after operations that have different failure semantics. A refund or inventory release is a new business operation, not an undo that makes history disappear. It can itself time out, race with fulfillment, or require human approval under the application’s business rules. Give compensation a stable identity, a separate outcome, and a place in the audit trail. Confirm prerequisites before executing it and make its own retry policy safe. If equipment or services physically performed a one-way effect, a recovery path may instead compensate the customer or request manual reconciliation.

A lease is a statement about current ownership. An August 2026 HN discussion pointed out that an earlier worker can resume after losing a lease and still match an untouched row version. A fencing value that increments on ownership changes lets the authoritative writer reject commits from stale holders when validated atomically with the change. Verify that the resource receiving the effect actually checks the fence. A token in application memory cannot defend an unrelated service that accepts writes without knowing it. For an external provider that cannot enforce caller generations, use provider identity, an authoritative status operation, and a defined ambiguity process. [HN on applying a fence at commit](https://news.ycombinator.com/item?id=49346786)

## Decide where a workflow engine earns its place

Persist a simple process as an application state machine when it has a few outcomes, one owner, and straightforward retry windows. The database tracks current state and enough history to reconcile. As the number of waits, callbacks, timers, and long-term retries grows, a workflow engine can offer visible execution history and scheduling as managed responsibilities. Durable actors address a related but different problem by organizing durable state and behavior around an identity. A 2026 HN thread made that distinction explicitly while comparing systems. Evaluate lifecycle through a version-upgrade exercise. A workflow using a replay-based model must evolve execution deterministically according to its platform’s rules, and activities performing external effects need their own idempotency. [HN on durable actors and durable execution](https://news.ycombinator.com/item?id=49996323)

Use representative .NET features when evaluating SDK fit. Does the selected version support the runtime and serialization toolchain you deploy? Can a new handler version resume persisted executions produced by the last release? Can a worker update and a host strategy be tested together? A 2026 practitioner discussing durable execution made .NET SDK availability a threshold for evaluation in their environment. It is a concrete reminder to evaluate the integration you actually operate instead of assuming parity with documentation for another runtime. Link the decision to a specific supported SDK version, then rehearse its migration path. [HN on .NET SDK fit for durable execution](https://news.ycombinator.com/item?id=50464073)

Do not depend on a broker, an ORM, a workflow engine, and an external service interpreting the word transaction the same way. Broker-supported transactions can group operations within defined broker boundaries. A database execution strategy can retry eligible commands and still leave uncertainty around commit. A workflow engine can persist history while an activity runs in a different system. Place each guarantee beside its source, and explicitly describe the handoff between systems. [Microsoft on Service Bus transaction scope](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-transactions)

## Operate reconciliation as a first-class path

Write queries that join unresolved local intent with authoritative evidence within a documented time window. For exports, find jobs older than the completion target whose object key exists while the application still reports pending. For payments, locate provider confirmations without a finalized local operation, or local success with contradictory provider disposition. Include state age and the authoritative reference instead of counting every mismatch since launch. Set classification rules for normal propagation delay, overdue unknown, terminal conflict, and authorized repair. This reduces noise and makes a new burn rate visible during an incident.

Make automatic repairs deterministic and narrow. A worker can safely repair a missing projection when it reads an authoritative event or snapshot and guards the update by version. An operation that would charge or refund a customer deserves more scrutiny about whose records show the current fact and which idempotency identity to reuse. Keep an operator decision record for cases where a system cannot establish the right outcome automatically. Archive enough of the evidence trail to make repeated repair stable after restart.

A recovery rehearsal should inject faults at commit, acknowledgement, and replay boundaries. Crash an outbox relay after send. Run two reservations with the same key at the same instant. Delay a webhook beyond the original caller’s deadline. Send an old worker to apply a valid but superseded change. Purge a duplicate marker only after watching the behavior expected past the replay horizon. Restore a database backup and establish which external events occurred after its watermark. Validate one reconstructed operation manually against both the database and the provider. Confidence comes from the preserved invariant and the operator’s ability to explain who observed and repaired it.
