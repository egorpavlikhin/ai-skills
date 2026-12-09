# Operations casebook for C# and .NET teams

[Back to the guide](index.md)

The cases below are fictional exercises grounded in retry, deployment, and recovery problems described in Hacker News discussions. The timelines and numbers are teaching inputs. Use the cases for a design review or tabletop exercise. For each case, identify the safe invariant, the action that preserves it, the evidence that confirms the action, and the change that would make the next incident easier. The cases work best in isolated staging with synthetic identities and no access to a real payment or customer data flow.

## Case 1. A payment request loses its response

A storefront calls a .NET checkout API with a stable operation key. The API records a checkout intent for cart revision 19 and contacts a payment provider. The provider accepts the charge and its connection drops before the API receives confirmation. The browser shows a spinner and eventually displays a timeout. The shopper goes back, adds another item, and submits cart revision 20. The client code reuses the key from revision 19 because it stores one key per browser checkout session.

In a 2026 HN comment, this class of failure caused a shopper to believe altered cart contents had been purchased while the provider replayed the previous result. Several commenters objected to treating a request hash as the entire identity. They are worth reading together. Use a unique operation namespace scoped to the authenticated account and action, save the original meaningful fingerprint as comparison data, and require a new identity for changed user intent. Keep the provider’s identity for revision 19 stable even if its HTTP request has to be reconstructed. [HN on lost responses and cart changes](https://news.ycombinator.com/item?id=48082998) · [HN on why a hash cannot replace identity](https://news.ycombinator.com/item?id=48084048)

### Establish the record of what happened

At 08:01:44 the app knows it submitted a command. It does not know whether the provider charged. The database records `Submitted` or `Unknown` according to the operation model. A pending browser attempt is still eligible to retrieve the existing operation after reconnecting. The later request with altered cart contents and the old key receives a conflict with a stable code and instructions to retrieve the original operation. The browser retains the new cart and can ask the shopper to decide whether it is a separate order after showing the earlier state. Preserve the original charge, its request fingerprint, its external identity, and its time in the audit trail regardless of the subsequent UI decision.

The exercise begins with a deterministic provider substitute. The fake service persists the provider operation under the supplied idempotency key, then closes the connection before returning a response. A later GET by the supplied operation reference can return the earlier durable outcome. Run a second version in which the provider receives the call and definitively rejects it without creating a charge. A status panel must show the cases differently. An indeterminate timeout is not evidence of rejection, and a stable user-visible outcome should identify whether reconciliation is still underway.

| Injection | Durable fact after the injection | Expected next decision |
| --- | --- | --- |
| Crash after local intent, before external request | Local intent exists, provider sees no confirmed request | Reuse its stable provider identity according to the dispatch contract |
| Disconnect after provider accepted | Provider has charge, local state uncertain | Query or retry using the same provider idempotency policy |
| Webhook precedes response | Provider evidence already recorded at the API | Update state through a guarded transition and ignore compatible duplicates |
| Reuse key with changed cart | Earlier request identity still belongs to revision 19 | Reject reuse and preserve the earlier result |
| Provider no longer remembers a historical key | Local record and durable business evidence remain | Treat a risky reissue as a separate explicitly authorized decision |

### Keep the concurrency test honest

Run two checkout admissions with the same key before either can complete. Pause the first at a controlled database boundary and release both to observe the real uniqueness outcome. One should create the durable operation. The other should learn the resulting identity or receive its documented in-progress outcome. Repeat with two different cart revisions and verify that only the winning fingerprint appears. Execute the test with two application processes if the product uses multiple replicas. Otherwise a process-level lock can make a race appear solved while the production boundary still admits duplicates.

Then have a worker query the payment provider while the browser retries the admission. The worker should change the result without creating a second customer-facing operation. Verify that any audit marker is written in the same transaction as the state it describes where possible. A 2026 HN point about concurrent idempotency highlights this exact test gap. Avoid calling provider mocks only after the local operation returns success. The interesting failure is the boundary that has different facts on each side. [HN on idempotency under concurrent arrivals](https://news.ycombinator.com/item?id=48086354)

At the end, ask the operator to explain whether the store owes a charge, a shipment, a refund, or nothing. The answer should come from named records and provider facts rather than how many HTTP attempts appear in a log. Any unresolved state should have a next check timestamp and a responsible owner. Measure how long it takes to find the evidence from a support case containing only the account and order reference.

## Case 2. A webhook schema change creates an ordered backlog

A logistics system ingests delivery updates through a broker. Version 2 accepts a new optional field. A version 2 client begins publishing the field as a new enum case in an existing required property before every worker is ready. Older workers parse the payload, then fail on the new case. The transport marks the message eligible for immediate retry. Some records have already exceeded maximum attempts and moved to dead letter. The operational dashboard reports steady intake and a rising oldest eligible age. One high-volume tenant’s updates stall while others still arrive.

The operation lead freezes promotion before reconfiguring the whole broker. Determine which producer sent the affected version, which worker revisions are active, and how tenants and ordering lanes are assigned. The key question is whether failure for one version prevents later changes for the same shipment, the same tenant, or the whole destination. A team that never tested poison records in ordered paths can know the aggregate error count while being unable to identify which shipment state the consumer trusts. Consult the actual transport and settlement behavior. [HN on durability, replay, and business-side idempotence](https://news.ycombinator.com/item?id=46838704) · [Microsoft on ordering through Service Bus sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions)

### Determine how much order the domain needs

Each shipment event carries a shipment ID and a monotonically increasing version assigned by the authoritative source. Events that express absolute snapshots can sometimes skip a missing earlier version. An event carrying an incremental change can depend on every prior change. Ask which fields must reconcile and whether the authoritative service can regenerate the current snapshot. If it can, load that snapshot under a known version, reapply any necessary updates, and confirm the remaining events can advance the projection. If it cannot, hold the affected shipment’s progression until missing increments are verified. Do not let the operational replay policy invent a new order that the business data cannot tolerate.

One way to express the projection’s decision is to keep a simple classifier close to the transaction that applies the update. The storage operation still needs to enforce the expected version atomically. Avoid calling `Decide` before acquiring ownership and treating the result as valid after another worker can update the shipment.

```csharp
public enum ProjectionAction
{
    ApplyIncrement,
    ApplySnapshot,
    IgnoreOlderVersion,
    RequestReconciliation
}

public static class ShipmentProjection
{
    public static ProjectionAction Decide(
        long appliedVersion, long incomingVersion, bool isSnapshot)
    {
        if (incomingVersion <= appliedVersion)
        {
            return ProjectionAction.IgnoreOlderVersion;
        }

        if (isSnapshot)
        {
            return ProjectionAction.ApplySnapshot;
        }

        return incomingVersion - appliedVersion == 1
            ? ProjectionAction.ApplyIncrement
            : ProjectionAction.RequestReconciliation;
    }
}
```

The sketch assumes validated nonnegative versions and that a snapshot completely represents the projection. A duplicate message ID with conflicting content requires separate handling before deciding by version. For a delta whose base is missing, preserve enough identity to replay or request authoritative state. Avoid a loop in which that record is repeatedly abandoned and immediately reclaimed while later work grows old. A quarantine or per-key deferral procedure can preserve order and allow unrelated keys to continue.

### Redrive a narrow set first

Pause only the affected producer or consumer group when the platform allows it. Deploy compatibility for all active consumer versions or route the incompatible type intentionally. Pick a few dead letters with known authoritative states and validate the repaired consumer’s output. Preserve original message and entity identity even if the redrive mechanism assigns a new transport envelope ID. Rate-limit replay according to downstream database and provider capacity, and separate routine retry traffic from intentional operator replay in telemetry. Observe duplicate effects, rejected versions, null payload members, and worker memory on the sample before widening.

Keep an inventory of where earlier affected events can still exist. There may be active delivery locks, broker redelivery, omitted dead-letter topics, archived payloads, outboxes from the producer, and a long retention period covering prior releases. If a dead-lettering rule drops context, reconstruct from the authoritative source and record why. Consider what happens when the replay is attempted twice. An operator who accidentally repeats a redrive should not generate a second customer notification or replace a newer shipment with an older state.

The team’s closure criteria are observable. All affected shipment lanes have advanced to an authoritative consistent state or are marked for manual resolution. Oldest eligible age for normal traffic has returned to bounds. The source version and consumer policy have a compatibility test. A new sample replay produces no further business effects. Publishing new variants remains gated until old consumers are out of the relevant traffic or can tolerate the representation.

## Case 3. A deployment converts spare workers into downstream overload

A service runs 12 API replicas and four workers. Their common database is sized for 320 simultaneous connections with enough reserve for maintenance. The API allows 18 database connections per replica and workers allow 18 each. During ordinary peak load, actual use is below the theoretical 288. A rollout permits four surge API replicas and one surge worker replica. New processes all validate the database and load a large lookup table while terminating processes continue answering requests during the drain. At 13:05 acquisition time grows, and readiness begins failing. Replacement instances queue more connection attempts.

The incident description resembles a hypothesis in a November 2026 HN thread about reconnections, saturated providers, and health checks reinforcing an outage. That thread was speculation about its particular event. Use the causal shape here as a testable failure model. Immediate replacement and readiness should preserve service only while the dependencies can accept the combined overlap. A separate practitioner described specifically testing cascades from retry and connection pressure. The value in the example is to track resource limits across layers, not to infer one root cause from a chart. [HN on reconnect and probe amplification](https://news.ycombinator.com/item?id=50478652) · [HN on modeling cascading connection pressure](https://news.ycombinator.com/item?id=47277774)

### Calculate the envelope from repository and platform settings

The ordinary maximum at those settings is `12 × 18 + 4 × 18 = 288`. The theoretical overlap is `16 × 18 + 5 × 18 = 378` before maintenance and other traffic. Some offboarding instances can retain pools as they drain, making instantaneous use differ from scheduler ready counts. The additional replicas also compete for locks on initialization, so acquisition time and query duration need separate plots. Compare actual count with the resource allocation target. Use aggregate pool sizes as an upper bound, and inspect the age and role of active connections instead of assuming every allowed connection was used.

Suppose the requirement is to reserve 40 connections for administration and time-variable downstream consumers, leaving 280 for this application. With five surge-capable workers at 12 connections each, 220 remain for API instances. At 16 API replicas, setting 13 per instance reserves `16 × 13 = 208` and leaves 12 unallocated. This estimate becomes an application admission constraint and needs testing against the throughput target. Multiplying limits may require additional coordination when several deployments or regions share the same provider.

Do not confuse admission with scheduling. A worker whose connection is scheduled by its process can still hold open an unused loan from the pool, depending on provider and activity. Queue work may also wait for connection, increasing job age while CPU remains low. Set a wait budget and record when it is exceeded. Reduce optional work early, so rejected work is visible and scarce slots remain available for accepted customer operations. If a read-only warmup needs several expensive queries per replica, stagger it or use a precomputed small snapshot with a known deadline.

### Restore without causing a second wave

Stop widening the rollout. Locate the deployed revisions and drain criteria that currently cause readiness churn. If safe, lower admission or temporarily pause a job class before bringing replacements up. Restore the intended traffic share with a measured ramp, checking active database use, wait time, normal throughput, and overdue jobs. A higher restart count with improving liveness gives weak reassurance if the work queue is still aging. Keep the old configuration available where it remains compatible, and verify that reversing the rollout will not initiate another synchronized startup storm.

After recovery, reproduce the peak with controlled abrupt process retirement and a separate normal deployment. Observe whether database limits hold when some replicas are unavailable and whether load shedding preserves the intended high-priority workload. Test a planned rollout while the worker is already catching up on deferred work. During capacity review, inspect the published worker’s memory, connection settings, and start budget under the same container limits used in the rehearsal. If the scheduling system dynamically changes replica ceilings, include that configuration in the capacity test.

The release prevention is specific. A test or deployment guard checks incompatible surge and database allocations. A new smoke test exercises the seeded lookup path under representative load. The readiness check does not worsen a shared dependency failure. There is a documented policy for orderly worker drain and forced takeover. The operator can distinguish release rollback from changes to queue intake without relying on adoption of one platform.

## Case 4. A regional restore has ten times normal retry load

A region is isolated for twenty minutes. New customer requests were curtailed, but other regions retained events that would usually be forwarded. API clients and background jobs are prepared to retry. At the planned reintroduction time, several databases and caches are cold. The team estimates 12,000 eligible operations in its local backlog, normal new intake of 120 operations per minute, and sustainable controlled throughput of 240 under current capacity. Some providers have lower burst limits and some old jobs are already beyond their deadlines.

A 2026 HN responder warned that rehearsing full service revival is hard because test load poorly represents production and failed services are rarely practiced. Another comment argued that graceful shutdown and crash recovery matter in different situations. Rehearse the order of dependencies and controlled throughput with synthetic load, then identify which conclusions require a supervised larger-scale exercise. The purpose is to make the restore sequence and capacity assumptions inspectable. [HN on restoration practice](https://news.ycombinator.com/item?id=50525389) · [HN on orderly and abnormal termination](https://news.ycombinator.com/item?id=50633258)

### Decide what to warm before accepting work

Start with the components that own authoritative state, including configuration, credentials, necessary partitions, and evidence of data integrity. Bring up observation and dependency checks that can establish readiness without bombarding upstream services. Progress the worker or API cohort gradually. A cold cache with thousands of misses per second can trigger downstream errors even if the service is behaving as designed in warm operation. Warm a bounded set of high-value keys if the business allows the chosen freshness. Leave dangerous, obsolete, or already expired work paused while you establish what should still execute.

Verify that peer regions remain protected while the returning region recovers. Dependencies can overlap globally even when routing labels differ. Watch cross-region supplier quota, broker transfer capacity, and connection setup rate. Include expected traffic that retries because it saw a timeout. If load is capacity-limited, make a decision about how to prioritize accepted durable work versus new incoming operations. Dedicated reserves or queues can protect operations with deadlines. Document public behavior for requests not admitted while backlog recovery is active.

### Calculate recovery time using net drain

At 240 completed operations per minute and 120 incoming operations, net drain is 120 per minute and the 12,000-operation queue needs roughly 100 minutes at unchanged demand. If 70 operations per minute go into repeated later attempts that consume equivalent capacity while generating no completions, effective successful throughput falls to 170. Net drain then becomes 50 per minute and estimated recovery stretches to four hours. Confirm that you are measuring attempts and completed operations independently. Throughput observed after a measurement window with light incoming traffic cannot justify a promise for the rest of the incident.

If the queue falls quickly in aggregate but the oldest items do not advance, inspect ordering lanes, retry eligibility, and provider-specific quotas. Remove expired operations only according to the business disposition and record who still needs a result. Consider intentional sampling of the affected queue to detect permanent error classes before reintroducing all traffic. Add holds between ramp steps that are longer than the time required for queued attempts to appear in dependency metrics. A short gap after an increase can look stable until the first retries become eligible.

### Prove the restore rather than celebrating a green route

Maintain an inventory of pending work to reconcile. Restore records from the last known consistent point. Inspect provider outcomes for the window spanning backup and incident. Redrive outbox work with original operation identities. Watch customer completion rather than only health and API acceptance. Confirm the latest client-visible message includes remaining delay and the next expected update. If restoration needs human handling for a fraction of cases, name who owns them and provide the evidence needed, rather than letting a status dashboard silently return to green.

A completed rehearsal leaves an ordered note about dependencies, the input backlog and effective drain rates, the chosen admission boundaries, and the open uncertainty. Write down which numbers were achieved in the test and which are assumptions. As the service and peak load change, repeat the part of the exercise that depended on outdated figures.

## Case 5. An async workflow could stay in the monolith

A product team proposes a separate .NET service, workflow engine, broker, and repair dashboard for a new flow: validate invoice input, render a PDF, store it, and notify an external partner. The first implementation has two deployment units that share one database and a small team maintaining them. The new provider has its own idempotency window and may retain delivery evidence for longer than the application does. The cost of adding tooling is understandable if the workflow needs persistent waits and many simultaneous external dependencies. The design can also start with a local operation table and a focused worker if the intermediate facts remain simple.

An HN contributor in late 2026 described separating services when their needs diverged fundamentally, for example CPU-heavy video work and low-latency auth. Another distinguished a long-lived entity from a workflow with a beginning and end. Use these comments to ask what the new boundary buys. A worker consuming an intentionally defined work record can isolate CPU and deployment concerns without creating a separate owner for the underlying invoice invariant. A workflow engine is a different value proposition when the path has many checkpoints, providers, waits, and overlapping repairs. [HN on isolation by operational need](https://news.ycombinator.com/item?id=50642228) · [HN on entities versus workflows](https://news.ycombinator.com/item?id=49206181)

### Stress each alternative before choosing it

For the local worker approach, simulate a failure after object publication. Confirm that the invoice can find the already created version and that the partner notification sends with one stable operation identity. Then release an updated worker while a batch is under way. Confirm that old and new code can interpret the same recorded states. The case becomes uncomfortable for a small ad hoc state machine when the workflow needs parallel partner callbacks, user approvals, frequent compensations, or deadlines that extend through monthly deployments. Those requirements add operational work to the local approach even if no new dependencies appear in the architecture diagram.

For a workflow engine, pick a real .NET SDK and a supported deployable combination. Replay a workflow started by an older worker code version. Stop a running activity mid-effect and verify the provider outcome can be reconciled. Measure the storage and query costs of history under normal and stalled load. Confirm that a still-running process can be upgraded and paused without losing audit evidence. A 2026 HN Show HN about a .NET SQL-backed execution system illustrates that durable scheduling and checkpointing can be offered by several classes of infrastructure. It does not prove any candidate is a fit for the product without this exercise. [HN on a .NET implementation of durable SQL workflows](https://news.ycombinator.com/item?id=50556326)

Decide independently whether workers share a deployable or database. Resource isolation, data ownership, deployment tempo, and operator responsibilities can move separately. A separate process does not need a separate public service when it simply executes work accepted by the module that owns the invoice. A team can move the CPU-heavy renderer to a distinct role without moving the authoritative operation record. Conversely, when an independent team takes responsibility for an operation, define what event or API contract transfers ownership and how conflicting states are repaired. Choose the boundary that simplifies the obligations you can demonstrate.

## Run a cross-case review

Start with one real workload and replace the fictional names, limits, and failure windows. Ask whoever is on call to nominate the three decisions they would want the application developer to make explicit. Pick a staged interruption and document the expected outcome before running it. Compare what actually occurred with the documented contract, find where the facts differed across subsystems, and turn the gap into a regression test or dashboard query.

Retain only the artefacts that help the next decision: a concise event timeline, operation IDs suitable for the test environment, evidence of limits and outcomes, and a named corrective action. You should be able to rerun the exercise after a code, provider, topology, or framework change and show which guarantee still holds.
