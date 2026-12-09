# Service objectives, observability, and incident response

[Back to the guide](index.md)

Good telemetry answers what happened to real work, including the work the service intended to finish after returning an HTTP response. The application developer owns some of that instrumentation. The operator owns decisions that need it. This chapter defines the contract between them and works through a failure where the API continues returning success while users stop receiving completed exports.

## Pick measures that represent actual progress

Begin with user actions and their milestones. An export user sends a request, receives an operation ID, waits for completion, and retrieves an artifact. An acceptance request that returns in 80 milliseconds shows a responsive API. It may say nothing about whether the user receives an export in five minutes. Use two objectives when the work has two different customer promises. An availability objective for acceptance can track the proportion of eligible requests with a valid operation outcome. A completion objective can track the proportion of accepted jobs whose artifacts become available within the relevant business deadline.

Write the denominator before the target. For an availability objective, decide how to treat malformed, unauthorized, canceled, intentionally rejected, and overloaded requests. An authorization rejection can be the correct product behavior. Denying an otherwise valid request because dependencies are saturated is often a service failure the customer experiences. For completion, define how canceled and duplicate jobs count, whether eligible demand during maintenance is included, and how a job whose deadline has not arrived enters the calculation. Count accepted job cohorts once they mature to their deadline. Counting only finished jobs can produce apparently perfect completion when all remaining work is stuck in the queue.

In 2026, an HN engineer described applying different SLO windows to backend services and using a short window for urgent action. Another practitioner distinguished routine 500 responses from persistent critical conditions worth a nighttime page. Put those observations together by stating the condition for invoking a person, including duration and user impact. A one-off dependency error for a health-only probe has a different action from widespread failures to accept real orders. [HN on time windows and backend SLOs](https://news.ycombinator.com/item?id=48003806) · [HN on page-worthy failures versus routine review](https://news.ycombinator.com/item?id=48280000) · [Google SRE on implementing SLOs](https://sre.google/workbook/implementing-slos/)

| User promise | Good event | Total events | Separate diagnostic data |
| --- | --- | --- | --- |
| Submit an export | The service returns a valid receipt within the acceptance limit | All eligible submissions | Endpoint latency, response codes, DB acquire time |
| Receive an export | Accepted job has a retrievable artifact before the deadline | Matured, eligible accepted jobs | Oldest eligible job, stage transitions, work and retry counts |
| Retrieve a known artifact | Requested artifact succeeds under the access and freshness policy | Eligible retrieval requests | Storage status and latency, cache mode, body duration |

Write the observation point. An ingress log can detect failure before the app receives traffic. Application metrics can recognize domain status. A storage metric can show a timeout that occurred after an API returned a signed URL. Compare these signals rather than summing them blindly. Deduplicate client retries when they represent a single operation where the business objective counts operations. Keep attempt-level measures separately because repeated transport calls matter to capacity and provider billing.

## Turn an error budget into decisions

A 99.9% target across a rolling 30-day period permits at most 0.1% bad events. With 1,000,000 eligible requests over the interval, the arithmetic allowance is 1,000 bad requests. A measured 1% bad-event rate in a window is ten times the allowed rate. At constant traffic and rate, that pace consumes an entire thirty-day budget in approximately three days. With one brief peak or a burst outside business hours the actual fraction depends on eligible volume and time. Keep the real event count available alongside normalized burn rather than assuming the future request rate equals the present one.

A fast and slow alert can express different decisions. The faster condition pages when the service is burning through the budget rapidly and recent error rates confirm it is still active. The slower condition can create a staffed-hours follow-up for persistent low-level decay. Use paired long and short windows to reduce the chance of paging based on old errors after recovery. For illustration, a burn rate of 14.4 sustained for one hour consumes 2% of a 30-day budget at constant traffic. The number comes from the chosen window and budget fraction. A team with sparse traffic, seasonality, or many tenants needs to check alert behavior against recorded workloads and business impact. [Google SRE on multiwindow burn-rate alerts](https://sre.google/workbook/alerting-on-slos/)

Use a low-volume strategy that makes failure visible without claiming unwarranted precision. A new service that sees ten critical payments per hour may need a synthetic journey and a rule tied to any unresolved high-value case. One failure is a 10% ratio yet also carries real significance. A single dashboard shared by a high-volume and low-volume tenant can hide an incident affecting every request from the smaller customer. Segment by a small stable population when it changes decisions, such as public versus internal clients or separately contracted regions. Keep raw customer detail in queryable traces or appropriate event records rather than making it a metrics label.

Agree what the error budget changes. When recent releases correlate with an exhausted budget, pause optional risky changes and protect the next release window for reliability work. When the same objective is missed without a release, use incident follow-through to identify necessary service changes. The policy can create thresholds for a review, an automatic rollback rule, or an explicit approval exception for a repair. Make scope and owner clear. The objective aims to guide operations and prioritization, while individual alerts are evidence for specific actions.

## Build telemetry around stages and questions

Instrument an operation’s milestones with a stable vocabulary. For a worker, record admission, claim, provider request, durable completion, and settlement. Use counters for outcomes, histograms for durations under meaningful units, and observable gauges for current state whose collection cost is safe. Keep labels bounded and documented. Stable labels such as `success`, `invalid_contract`, and `dependency_timeout` support aggregation. Customer IDs, arbitrary exception messages, and dynamically created URLs belong in separately governed trace or log data. A cardinality problem can increase backend cost, silently drop useful dimensions, or slow the monitoring path precisely when incident traffic grows.

A 2026 HN explanation of distributed tracing used the example of following a user action from a button to the gateway and the database. Another comment described standardized instrumentation as beneficial across the language ecosystem. The equivalent .NET task is to join ASP.NET requests, HTTP dependencies, database activity, and background consumption under the correct trace context so an operator can see where time was spent. Avoid duplicate spans from manually tracing a call already instrumented by the platform unless the additional span describes distinct business work. Give a span a name that survives schema versions, redrives, and code refactors. [HN on following the request path](https://news.ycombinator.com/item?id=46844720) · [HN on standardizing telemetry across runtimes](https://news.ycombinator.com/item?id=47371826) · [Microsoft .NET OpenTelemetry overview](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel)

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

public static class ExportSignals
{
    public const string Name = "Example.Exports";
    public static readonly ActivitySource Activities = new(Name);
    private static readonly Meter Meter = new(Name);
    private static readonly Counter<long> Finished =
        Meter.CreateCounter<long>("exports.finished", unit: "{job}");
    private static readonly Histogram<double> Duration =
        Meter.CreateHistogram<double>("exports.duration", unit: "s");

    public static void RecordFinished(string outcome, TimeSpan elapsed)
    {
        var tags = new TagList { { "export.outcome", outcome } };
        Finished.Add(1, tags);
        Duration.Record(elapsed.TotalSeconds, tags);
    }
}
```

Register the named meter and activity source with the chosen OpenTelemetry provider and verify that the pipeline exports these signals. Call sites should supply only the bounded set of supported outcomes. Capture retries and mutable outcomes at the proper stage. `RecordFinished` illustrates terminal observations and should be called once for the business accounting boundary being measured, while broker redelivery attempts have their own counter. For a definitive completion SLO, reconcile measurements against persisted decisions when crashes can occur after a durable commit and before an in-process metric increments. Operational metrics remain useful for fast diagnosis even when the durable accounting pipeline settles the objective.

Connect telemetry across queues with context propagation that fits your transport. Store accepted tracing context in message metadata, subject to data and trust policy. When a worker consumes a single message, the consumer span can relate to that message’s producer context. For batches or retries separated by a long wait, use the instrumenting library’s supported span-link model when a strict parent-child tree would misrepresent the causality. Validate that parent context crossing the asynchronous boundary keeps its sampling implications and that failure records still have an operation ID when a trace has been dropped. Keep customer IDs or private data out of automatically propagated baggage.

## Decide where telemetry can be sampled or lost

Metrics used for rates and budgets need reliable denominators. Sampling traces to save cost can be appropriate if you never use raw sampled trace counts as complete event counts. Head sampling decides early and protects pipeline volume at the cost of missing some rare outcomes. Tail sampling can retain interesting traces after seeing more of their outcomes, but it requires enough complete data at the collector to decide. It increases buffering and can complicate routing, especially when related spans reach different collectors. Provide traces that diagnose outliers, and metrics whose interpretation remains correct even when traces are absent.

At the log layer, include operation ID, dependency name, attempt number, duration, status, and trace ID when available. Use stable event IDs for common outcomes and log exceptions once at a boundary that can classify them. Logging a full exception at every rethrow creates an apparent incident many times larger than the actual count. Log redaction must happen early enough that an exporter, collector, and diagnostic capture all respect the rule. Separate telemetry retention from audit retention because they can have different requirements. Use sampling on repetitive diagnostic events so an outage’s own log volume does not saturate the process or its provider.

Check how telemetry loss is exposed. A 2026 .NET developer noted needing a custom export path for a local project, while other commenters described the benefits of interoperability. A compatible protocol is helpful only when the deployed configuration has a reachable sink, the correct endpoint and encoding, working credentials, and bounded queues. A production collector that drops logs after memory pressure should produce a monitored signal. Probe the complete path by emitting a known operation and confirming that it becomes queryable within a documented freshness interval. The service should have enough local and platform-level evidence to diagnose exporter failure without relying solely on that exporter. [HN on real exporter setup work](https://news.ycombinator.com/item?id=47372275) · [HN on interoperability and collector use](https://news.ycombinator.com/item?id=50151325)

## Triage the failure that the API chart misses

Consider an export service reporting 99.97% HTTP acceptance over the last hour. The worker’s success counter appears flat, but the team rarely pages on a flat counter at night because normal traffic sometimes falls to zero. The eligible backlog grows, the oldest eligible job crosses the five-minute deadline, and retrieval traffic drops after a successful morning launch. A completion-objective alert spots the user-impacting gap. A dashboard ordered by customer stages makes the first investigation clear: acceptance is good, work is progressing slowly or not at all, and results are missing.

Look at job age and attempts. If the oldest work is stuck while most completions remain quick, check whether one partition or poison message is blocking a lane. If age rises across partitions and retries surge, look for a shared dependency issue. If attempt counts fall with the same intake level, look at staffing, leases, receive credits, or readiness. Compare the deployment timeline and dependency behavior before assigning root cause. Changes can coincide without causing the observed failure. A conditional recovery action, such as slowing optional tasks or temporarily reducing intake, can protect the dependency while keeping important traffic active.

Set a coordinator, an incident timeline, and explicit next observations. One responder checks scheduled and eligible work. One checks recent worker release and provider traces. One prepares an outbound status update with the verified impact and next update window. When a proposed mitigation comes up, ask how it is expected to move a visible metric and whether it will change the backlog, duplicate risk, or support load. Record when that change happens and the result seen. Restarting all workers “to rule things out” overlaps several changes at once and can erase evidence from the active process.

A 2026 HN developer described good debugging and postmortem experiences in a .NET environment with available signals, compared with highly optimized deployments that lacked debugging material. Simplify the path from a log line to a symbolized artifact, service owner, and runbook. Ensure that diagnostics correlate to the actual published build. For production review, ask that a developer trace a failed request through the real deployment, rather than demonstrate logs only from the local launch profile. [HN on debugging and production diagnostics](https://news.ycombinator.com/item?id=49531807)

## Separate mitigation, recovery, and explanation

Mitigation lowers customer impact. Recovery restores intended behavior and reconciles pending work. Explanation establishes what happened and what would prevent it. These events frequently have different timestamps. Record time, source, and confidence for each event in UTC or another explicitly identified reference zone. A canary rollback at 10:20 can reduce errors immediately while a backlog remains until 11:45. The incident is still operationally active for affected customers during the drain.

In a 2026 HN thread, a responder described sending a short verified mitigation update before writing a detailed postmortem. This distinction prevents an attractive early hypothesis from becoming public root cause without evidence. State what you observed, who was affected, current behavior, and the next scheduled update. Capture questions and hypotheses separately, together with the observations that could support or disprove them. Assign investigation owners for evidence that decays, such as short-retention traces, deployment records, and ephemeral worker diagnostics. [HN on post-mitigation communication](https://news.ycombinator.com/item?id=50493176)

A written incident review should identify the trigger, conditions that allowed it to worsen, detection, mitigation, and prevention opportunities. If monitoring behaved as configured and still missed the issue, write down the wrong assumption that the signal encoded. If a timeout was too short, identify what made the dependency slower and whether admission, backoff, or a separate throttle should have contained the error. Preserve alternative hypotheses and why they were ruled out where that helps future responders avoid repeating the same work. A 2026 HN contributor lamented action items that were forgotten once the review was filed. Give each selected corrective action an owner and evidence of completion, and reproduce the failure to verify the most important fix. [HN on action items disappearing after reviews](https://news.ycombinator.com/item?id=47209953)

## Run a reliability exercise with measurable outcomes

Record baseline acceptance, completion, and retrieval coverage. Degrade a dependency gradually to avoid a misleading instantaneous failover result. Watch one fast alert and one slower diagnostic threshold, then confirm first impact against actual attempted operations. Introduce loss of the telemetry exporter and determine which independent checks still describe service behavior. Record the time from objective breach to operator action, and the time from mitigation to normal job age. Restore the dependency under controlled load so recovery does not create a new retry storm.

Choose an instrumentation change and one workflow change from the exercise. An instrumentation fix might add a count of matured jobs whose deadline passed without a result. A workflow fix might prevent retries for invalid templates from occupying the same queue as healthy exports. Re-run with the same load and outcome accounting, and compare end-to-end recovery. If treatment improves the visible dashboard while users still wait, refine the objective or the instrumentation until it represents the real obligation.

## A starting worksheet for the next service

| Decision | Fill in before launch |
| --- | --- |
| User-visible stages | Who can observe each stage, and how does a caller know it has advanced? |
| Good and eligible events | How do retries, cancellations, overload, low traffic, and protection decisions count? |
| Paging and escalation | Which measured condition needs immediate response, by whom, and with what first action? |
| Data treatment | Which fields can enter metrics, traces, logs, and durable audit records? |
| Independent evidence | Which signal survives a crash, a collector fault, and a partial deployment? |
| Successful recovery | What pending work, external effects, and customer-visible states must be reconciled? |

Review the worksheet after every meaningful operational change. New workers, deliberate concurrency reduction, and a move to a different datastore can change both the real service promise and the evidence you use to judge it.
