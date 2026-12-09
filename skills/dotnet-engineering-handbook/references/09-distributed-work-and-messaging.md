# Distributed work and messaging in .NET

[Back to the guide](index.md)

Use this chapter to choose an execution model for work that outlives a caller and to define how a worker behaves under duplicate delivery, concurrency, and shutdown. The examples follow a document export service. An API accepts a request and a worker builds an artifact, then records its availability. The same boundaries apply to imports, webhook processing, indexing, recurring jobs, and most business-event consumers. [Consistency and recovery](21-consistency-and-recovery.md) examines the persisted decisions behind those boundaries.

## Record the delivery promise before choosing a library

Start by writing down what an acknowledgement means. A caller who sees `202 Accepted` may reasonably expect the system to remember a paid export and eventually report whether it succeeded. A metrics publisher pushing a best-effort sample has a different contract. Losing a sample during a process restart is acceptable when the data product already tolerates gaps. Keeping a response open while generating a quick preview is also a valid decision when the caller owns the wait and a disconnected caller has no further interest in the result. Once a request needs a progress URL, multi-minute waiting, recovery after failover, or independent load control, giving the work a durable identity becomes valuable.

The December 2025 and August 2025 HN conversations about lightweight ASP.NET Core queues describe concrete appeal. A `BackgroundService` and a bounded channel fit work that does not need external coordination. That narrow property is useful exactly when the semantics allow it. Give a queue record enough data to run independently of the request scope, and keep the accepted-work contract aligned with the protection it actually receives. The design review should be able to answer how work survives loss of a process, a database, a region, a worker release, and a downstream owner. Most answers need only cover one or two of these boundaries. [HN on a lightweight ASP.NET Core queue](https://news.ycombinator.com/item?id=46436623) · [HN on reusable channel-based job infrastructure](https://news.ycombinator.com/item?id=44961974)

| Execution model | Good fit | Observable contract | Main ownership cost |
| --- | --- | --- | --- |
| Awaited operation | A bounded action with a useful immediate response | Caller receives a result, cancellation, or a documented timeout | Tail latency and request resources |
| Bounded in-process channel | Refresh hints and other disposable, repeatable work | Acceptance means admission to this process | Capacity, lost buffers, host lifecycle |
| Database-backed job runner | Durable commands and scheduled work inside one product | An accepted durable record can be recovered | Database polling, schema, claim semantics, job tooling |
| Durable broker with consumers | Independent deployables, routing, or independently scaled consumers | Confirmed send and a consumer settlement policy | Queue topology, delivery rules, schema evolution, handoff |
| Durable workflow engine | Long-lived, multi-party processing with waits and compensations | A persisted execution history drives progress | Activity determinism boundaries, versioning, execution operations |

An August 2025 HN reply highlights why a persisted job system with a dashboard can be worth more than a new queue abstraction. A November 2025 developer described using Hangfire because it fit straightforward work in practice. Compare the same export failure in the available tools. Can you find the job by ID, see why it stopped, recover it within an operating procedure, and establish whether it already sent an email? The tool must also support the database, hosting, license, and throughput you actually plan to use. An admin dashboard that can retry paying-customer operations deserves authorization and an audit trail of its own. [HN on Hangfire’s operator experience](https://news.ycombinator.com/item?id=44963804) · [HN on using a job server in production](https://news.ycombinator.com/item?id=45908388)

## Bound work at the point of admission

A queue changes where waiting happens. If work arrives at 50 jobs per second and the workers sustain 30, a queue grows by 20 jobs per second. After five minutes there are roughly 6,000 jobs waiting. Moving the queue off the web request protects web threads, but the work still needs either more effective throughput or lower admission. Queue length is one signal. Oldest eligible job age, successful completions per minute, retry volume, and provider rejection rates say whether customers are receiving results. A queue of 6,000 fresh items during a planned import poses a different problem from a queue of 200 items that includes one document stalled for six hours.

For disposable work, use a bounded `Channel<T>` and make the full-buffer policy part of the calling code. For example, a web request that hints a cache refresh can retain the stale value and count a declined hint. A caller explicitly asking for best-effort processing might receive a documented overload response. These two call paths can share a worker implementation and maintain different contracts. Place a time budget on admission if callers may wait for room. Treat total memory as the sum of queued records, active work, response buffers, native libraries, and the process itself.

```csharp
using System.Threading.Channels;

public sealed record RefreshHint(string CacheKey);

public sealed class RefreshQueue
{
    private readonly Channel<RefreshHint> _channel =
        Channel.CreateBounded<RefreshHint>(new BoundedChannelOptions(128)
        {
            FullMode = BoundedChannelFullMode.Wait,
            SingleReader = true,
            SingleWriter = false
        });

    public ChannelReader<RefreshHint> Reader => _channel.Reader;

    public bool TrySchedule(RefreshHint hint) =>
        _channel.Writer.TryWrite(hint);

    public void EndAdmission() => _channel.Writer.TryComplete();
}
```

This queue uses `Wait` so `TryWrite` returns false on a full buffer instead of waiting. A caller that receives false should update a counter or expose overload, depending on the contract. Start with a single consumer, then measure realistic I/O and CPU contention before raising concurrency. If several consumers read this specific channel, update its `SingleReader` option. Use loss-oriented channel modes only when you can define the item that may disappear and how you count it. A drop policy can make successful admission invisible to a producer even when a record was displaced. [HN on background processors around native channels](https://news.ycombinator.com/item?id=44962551) · [Microsoft on channels](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels)

Queue records should generally contain stable data and identifiers that can be validated later. Avoid capturing a request delegate with a scoped EF context, an open stream, or a token tied to the browser connection. A worker creates its own service scope and resolves the dependencies it uses for that job. Put a maximum size on each record as well as a maximum count. A queue of 128 identifiers and a queue of 128 uploaded documents have different failure modes. Store large bodies in a durable blob store when the execution model calls for recoverable references, and record the version or checksum needed to identify the intended data.

## Follow one export through a durable lifecycle

For the export service, make the job ID visible in the acceptance response and use it as a business identifier for subsequent work. Persist `Pending`, `Running`, `Succeeded`, and `Failed` outcomes as appropriate for the UI. Internal lease fields and retry delays need not become public stages. A useful public status model distinguishes a completed result from a known permanent failure and from an operation whose outcome is uncertain. A cancellation request can become a separate persisted intent, because a running job may be at a point where it can safely stop or may already have published its result.

Assign an operator-visible reason to any terminal failure. A PDF template was removed, a worker exceeded its execution budget three times, and the customer no longer has access are different states even if they all map to a generic public failure. Store enough information to identify the failed step without embedding a user’s document text or provider credentials in failure metadata. Update outcomes through guarded transitions. A stale worker should be unable to change a finished or superseded job back to `Running` or update its final artifact URL.

For a database-backed queue, claim work in a brief transaction. Keep network I/O and artifact generation outside the claim transaction. One design uses a lease expiry together with an incrementing lease version. The worker includes the claimed version when storing a result. If another worker has already taken over the expired job, the original worker’s update affects zero rows, which tells it that it no longer owns the outcome. Use the authoritative store’s clock or a documented time source for lease decisions. Set the lease duration using observed operation time, and give long work an explicit renewal mechanism and an absolute limit. A lease transfers responsibility for the record. It cannot undo an external request the stale worker sent before expiry.

Choose a stable artifact key, such as `exports/{jobId}/{formatVersion}`, so a second worker does not invent another output path for the same logical result. Design storage writes around the guarantees the object store offers. Conditional creation and persistently recorded checksums make it easier to distinguish a retry from contradictory content. If the worker generates the same result twice, storage and compute costs may rise while the user still sees one canonical result. If generation depends on mutable input, snapshot the relevant input version or formally define which version counts as the requested export.

## Settle broker messages after the effect

A 2026 HN comment on delivery guarantees illustrates a useful distinction between the delivery of a message and the visible effect of processing it. A receiver that removes a message before running can lose the job on process death. A receiver that claims a message, applies its effect, and then settles it can receive the same message again if the settlement fails or never reaches the broker. The intended sequence is to admit the possibility of redelivery and make the state change repeatable. Confirmation semantics depend on the broker and the publishing mode. An acknowledgement from one part of the transport generally says nothing about the eventual business result. [HN on delivery and ordering guarantees](https://news.ycombinator.com/item?id=50799144) · [Microsoft on Service Bus delivery and settlement](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-message-loss-and-duplicates)

The sketch below shows the ordering for a message consumer that expects redelivery. The repository contract performs deduplication and mutation together. It returns normally when it applies the intended change or confirms it already happened. The adapter that owns the message lock supplies the delivery implementation and translates transient errors according to the broker’s configured retry policy.

```csharp
public interface IDelivery<T>
{
    T Body { get; }
    Task CompleteAsync(CancellationToken cancellationToken);
}

public interface IExportProjection
{
    Task ApplyOnceAsync(
        ExportReady body,
        CancellationToken cancellationToken);
}

public sealed record ExportReady(
    Guid MessageId,
    Guid JobId,
    string ObjectKey,
    long ExportVersion);

public sealed class ExportReadyConsumer(IExportProjection projection)
{
    public async Task HandleAsync(
        IDelivery<ExportReady> delivery,
        CancellationToken cancellationToken)
    {
        await projection.ApplyOnceAsync(delivery.Body, cancellationToken);
        await delivery.CompleteAsync(cancellationToken);
    }
}
```

If `ApplyOnceAsync` fails, the handler leaves completion to the selected failure and settlement policy. If its transaction succeeds but `CompleteAsync` fails, another delivery can confirm the same message ID before settling. Keep the deduplication marker in the same store and transaction as the mutation whenever that store owns both. A broker’s duplicate-send window can reduce the number of copies arriving. It neither verifies that your application applied the business effect nor guards against every re-delivery at the consumer. Test broker transport, retry library, and application idempotency as distinct responsibilities. [Microsoft on Service Bus duplicate detection](https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection)

An in-memory set of previously seen IDs helps deduplicate refresh hints inside one process. It cannot defend a durable mutation from redeliveries across hosts, redeployments, or restarts. Set deduplication retention against the maximum delay or replay horizon operators can exercise, and write down what happens beyond it. The same principle applies to known message identities. A relay must reuse the original message identity on a resend. For intentionally initiating a new operation, use a new identity with a recorded relationship to the old one so incident investigators can separate replay from user intent.

## Preserve the ordering the domain requires

Ask what order would change the result. Exports for different customers usually can complete independently. A workflow that consumes two versions of the same search projection needs to reject stale updates or wait for an expected predecessor. Ordering an entire queue to protect that one projection would convert unrelated work into a shared bottleneck. Partition by an aggregate identifier that defines the invariant. Include a version if the consumer needs to recognize gaps or replay, and avoid promising total ordering across partitions.

One approach is last-version-wins for absolute snapshots. A version-seven snapshot includes everything necessary to supersede a version-six snapshot. If the stored projection is version seven, applying version six is an identified no-op. That policy fails for incremental events. If version six subtracts three items and version seven adds two, a projection that misses version six cannot recover by applying only version seven. In the incremental case, pause only that key, fetch its missing range or rebuild from the authoritative state, and resume when the expected version becomes available. Preserve enough history to explain how an out-of-order update was processed.

A broker session can provide ordered handling for related messages, subject to the selected lock, concurrency, failure, and redrive semantics. A poison message may move out of the active sequence and make later messages available. Redriving it generally involves a new delivery, which can arrive after already applied changes. Ask the adapter to enforce the intended degree of concurrency per key, and use a business rule for handling gaps independently of the broker’s ordering. Hot keys matter even when partitioning works. If one tenant generates half the traffic, a single ordered lane for that tenant needs enough capacity or a smaller key within which ordering remains valid. [Microsoft on Azure Service Bus sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions)

## Make failure a controlled outcome

Classify errors at a point that has enough domain context. A transient connection failure can merit a bounded retry. An unrecognized contract version can be preserved for an updated consumer, flagged for triage, and prevented from repeatedly occupying a worker. A harmful or invalid business request may be terminal on its first attempt. An ambiguous irreversible side effect calls for lookup or reconciliation. A queue handler that retries all exceptions indefinitely eventually drives up traffic for permanent failures. Specify the number and age of retryable attempts, backoff, and the team that receives the final disposition.

Avoid holding a worker slot asleep for every long retry delay. Prefer recording an eligibility time or using durable scheduled redelivery so unrelated work can proceed. A wall-clock delay that spans deployments belongs in durable state. Coordinate the retry budgets across the caller, queue library, transport SDK, and external service. For example, five message attempts with three HTTP attempts per delivery can mean up to 15 outbound attempts before an operator action. Jitter spreads recovery load across the fleet. A shared capacity limit can keep simultaneous eligible jobs within a downstream contract.

For dead letters, keep an inventory of where each class of failure can land and who can read the necessary metadata. Record a sanitized reason, timestamp, contract version, source sequence if available, and enough identity to correlate the failure to job state. Pay particular attention to queues that retain the raw body, as they inherit the data-handling obligations of the source. Limit permissions for inspection and redrive. Use a bounded replay rate, a canary sample, and existing operation identities, and observe error and duplicate rates before widening recovery. Preserve unresolved cases in a quarantine flow that assigns a next human action.

## Choose .NET tooling by recovery semantics

A November 2025 HN practitioner noticed missing conveniences after replacing one messaging framework with another. An October 2025 HN participant preferred working directly with the native transport when abstractions seemed unnecessary. These are compatible inputs to a selection process. A native SDK offers direct access to broker capabilities, while an application framework can standardize retries, discovery, test harnesses, and operator procedures. Write the expected contract in your own code and verification so a framework migration can be compared on behavior. Pick one important workload and rehearse lost-ack redelivery, deferred retry, DLQ inspection, and rolling upgrade. Cite the release and transport when describing the observed result, because feature support can differ across both. [HN on framework migration experience](https://news.ycombinator.com/item?id=45921269) · [HN on using transport clients directly](https://news.ycombinator.com/item?id=45719151)

An actor model fits when application state naturally belongs to an addressable entity and control needs to be serialized or coordinated around that entity. A dataflow model fits staged processing with bounded work between stages. A durable workflow engine makes sense when several operations, timers, and responses form a long-lived process you need to resume and inspect. A 2025 C# practitioner cited Orleans and TPL Dataflow as different tools for related coordination problems. Do the same comparison by identifying which serialized resource, durable history, or capacity limit the design really needs. A library that manages local coordination can still require your application to own the durable facts and external reconciliation. [HN on Orleans and TPL Dataflow](https://news.ycombinator.com/item?id=42899536)

## Rehearse the handoff with an export test

1. Send one request, confirm the returned job ID survives API restart, and verify that a repeated submission consults the existing job when appropriate.
2. Pause the worker after the claim, stop the process, and start another worker after lease expiry. The replacement should claim and finish the job.
3. Pause after the effect commits and before settlement, then terminate the consumer. A second delivery should preserve one logical artifact and one public completion.
4. Hold an old lease beyond expiry while its replacement completes. Release the original worker and verify that it cannot replace the authoritative result.
5. Saturate the queue with realistic payloads. Verify that the producer observes its configured admission outcome before web latency exhausts its deadline.
6. Introduce a poison message and confirm that unrelated keys continue, the failure remains inspectable, and a redrive uses a bounded rate.
7. Interrupt a deployment while old and new workers are active. Verify that both can read the message version they may encounter and that replay covers the failure window.

Capture a job-state timeline for each exercise. Record the lock or lease holder, attempt number, durable outcome, and the point where settlement was sent. A replay that succeeds once under ideal conditions proves much less than a recovery path that behaves the same way after worker loss, duplicate delivery, and a concurrent production rollout.

## Lab. Prevent one busy customer from starving the queue

Suppose ten customers share an export cluster. Nine submit an occasional small document. One uploads a nightly batch of 20,000 reports, some with substantially larger attachments. All jobs currently share one FIFO destination and one concurrency limit. When the nightly burst starts, a five-second document from another customer can wait thirty minutes even though the cluster has enough total compute before morning. Increasing worker count can reduce total drain time and still produce wide differences in interactive delivery. Establish fairness at the boundary where work is admitted and scheduled.

First identify classes the product recognizes. Interactive jobs might carry a five-minute completion objective. Nightly batch jobs might be due before a reporting deadline six hours later. Limit how many batch jobs one tenant can introduce per time interval and how many it can hold in flight. Reserve a share of worker permits for interactive demand. A static reserve is predictable and simple to explain. Letting background work borrow unused permits can improve utilization, provided you can restore future capacity promptly when interactive traffic returns. That does not generally mean killing already-running durable operations. Choose a maximum batch job duration and bounded work units so the reserve recovers quickly enough when all workers are busy.

Second separate claims from execution pressure. A broker prefetch of 200 messages can put many jobs in one process’s local buffer and own their locks long before they obtain CPU or database permits. Another worker with spare slots may see no available deliveries. Bind prefetch and local buffers to the intended number of workers and to the safe lock duration. Test a full prefetch buffer with half the worker processes recycled. Verify how long messages remain unavailable, whether any lock expires while waiting locally, and whether an interactive request ever ends up behind the same idle set. Worker replicas that maintain warm in-memory state can hold that state for reuse while still borrowing only the amount of work they can process.

Third verify how the selected key interacts with isolation. Partitioning by tenant preserves fairness only if there is a scheduling mechanism across queues or tenants. If the broker assigns a small number of partitions and several tenants hash to the same one, they can still compete in a single lane. Partitioning by tenant and export group can spread independent work, while workflow steps that truly depend on earlier events remain ordered at the appropriate scope. Write down which category a report belongs to before choosing queue identity or a priority. Priority is useful when producers cannot promote normal jobs arbitrarily and when the lower class still has a realistic completion commitment.

Work through the arithmetic. If an interactive job needs 2 seconds of active worker time and a batch job needs 12, eight worker slots can roughly process 240 interactive jobs per minute in ideal isolation or 40 batch jobs per minute. Dedicating two slots to interactive work leaves nominal ceilings of 60 interactive and 30 batch per minute, before downstream waits and failures. If the documented nightly inflow is 20,000 and the processing window is six hours, the required average rate is about 56 per minute across that entire window. The proposed six batch slots are insufficient even when idle traffic rarely arrives. The choices include measuring a more accurate service-time distribution, widening the allowed processing window, increasing safe worker capacity, splitting heavy jobs into bounded parts, or negotiating an admission limit. A queue can reveal a capacity mismatch rather than resolve it.

Instrument by workload class. Track intake, eligibility, active jobs, age percentiles, and rates of abandoned or expired work. A high worker-utilization graph is not a success criterion if the small-job objective regularly fails. Test the model using at least one tenant with periodic bursts, a few slow outliers, and a transient downstream fault. Inject retries into the high-volume group and confirm that eligible interactive work still starts within its wait budget. A fair schedule should also give the batch eventually enough capacity according to the contract rather than letting a constant stream of higher-priority small work starve it forever.

Implement the policy where you can test it reproducibly. A simple model can separate queues and worker limits by workload class. A more flexible scheduler can select the next eligible item when a permit becomes available and use explicit debt or weighted turns across tenant classes. Avoid a hidden local list that has already claimed many messages before scheduling. If the broker client does not expose the needed behavior, a persisted eligibility boundary in your own store may give clearer control. Use that extra layer only when you can preserve settlement, recover claims, and keep operational visibility.

Finally make the limits operationally understandable. If a nightly producer submits 20,000 operations through one durable bulk request, the public status can report admitted, eligible, running, succeeded, and failed counts. Internally restrict how many child jobs it places in the ready destination at once. That model avoids a burst that leaves unrelated work behind thousands of pre-enqueued entries. It also gives the batch an authoritative identity so an operator can pause or resume it without touching other tenant work. A review should be able to follow the batch budget all the way from admission to broker claims, worker permits, and the cited provider quota.
