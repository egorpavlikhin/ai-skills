# Runtime operations for .NET services

[Back to the guide](index.md)

A running service is a process with obligations. It has to accept work when dependencies are ready, stop predictably, expose the difference between resource exhaustion and application failure, and preserve the state that operators need to recover it. This chapter follows those obligations at the process boundary. [Service objectives and incidents](23-slos-observability-and-incidents.md) covers what to observe across the fleet. [Rollouts and capacity](24-deployment-rollouts-and-capacity.md) covers changes that replace or resize the fleet.

## Specify the service’s startup contract

Use startup for checks and preparation that genuinely precede the core operation. Validate required configuration once it is assembled. Load keys and credential metadata through an appropriate provider, confirm that essential local resources exist, and check that required settings have the right ranges. Label failures with a stable reason that a deployment system can surface. A service that starts accepting requests with an empty connection string produces many identical failures and leaves the operator examining application traffic for a deployment problem.

Prefer typed options backed by configuration sources installed once at the application entry point. An SRE in the 2026 .NET 11 discussion credited .NET’s conventions with making application configuration more predictable across teams. Conventions help when the published service also says what the values mean. Include the source precedence, units, allowable ranges, and which changes require a fresh deployment or deliberately support reload. Use a safe value such as the downstream concurrency limit rather than a credential when testing precedence. A comment about startup troubleshooting lists missing environment variables, occupied ports, and memory failures as common symptoms with different remedies. Establish what your primary logs look like for each. [HN on .NET configuration consistency](https://news.ycombinator.com/item?id=50446142) · [HN on distinguishing startup failure conditions](https://news.ycombinator.com/item?id=47375618)

```csharp
public sealed class ExportRuntimeOptions
{
    public int ConcurrentJobs { get; init; } = 4;
    public int AttemptTimeoutSeconds { get; init; } = 45;
}

builder.Services.AddOptions<ExportRuntimeOptions>()
    .BindConfiguration("ExportRuntime")
    .Validate(o => o.ConcurrentJobs is >= 1 and <= 32,
        "ConcurrentJobs must be in the range 1 through 32.")
    .Validate(o => o.AttemptTimeoutSeconds is >= 5 and <= 120,
        "AttemptTimeoutSeconds must be in the range 5 through 120.")
    .ValidateOnStart();

builder.Services.Configure<HostOptions>(
    options => options.ShutdownTimeout = TimeSpan.FromSeconds(30));
```

The numbers are teaching defaults. A real limit needs to fit the container’s memory allowance, dependency capacity, and lease policy. Group settings that configure one worker in the same options object. Give unrelated endpoint and analytics settings their own lifetimes. Document the time allowed by the deployment platform independently of the `HostOptions` timeout. A local timeout that exceeds the orchestrator’s kill deadline leaves less time than the host expects. Use runtime configuration reviews to detect combinations that are syntactically valid and operationally incompatible. [Microsoft on typed options and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/options)

Consider what a reload does to existing work. Reducing a permit limit should prevent excessive future admission while already admitted workers finish naturally. An in-flight HTTP request should use its initial settings rather than read new endpoint credentials midway through a batch. Application code can capture an immutable options snapshot for each operation and let later operations see the updated configuration. Credential rotation deserves a separate exercise in which old and new credentials overlap long enough for existing connections to drain. Log a configuration revision or safe setting fingerprint rather than a copy of all values.

## Decide what each probe proves

A useful liveness signal answers whether restarting this process has a reasonable chance of restoring it. Readiness identifies whether traffic should route here at this moment. A startup gate allows an intentionally slow initialization to complete before the other checks begin judging the process. Consistent naming helps brokers, HTTP ingress, and schedulers act on the correct result. A readiness outage can remove a node from rotation even while the liveness endpoint says the process is running. If the platform ties a failure to a restart, evaluate the cost of triggering all replicas together.

A 2026 HN debate about upstream dependencies produced a useful challenge to oversimple probe rules. Sometimes a failed dependency check has an actionable local remedy, such as refreshing a stale connection set. Sometimes the outage affects every replica, and restarting every process simultaneously raises the load on that same dependency. Define actions before selecting signals. A cohort outlier with functioning peers is a stronger candidate for automatic recycling than a globally unavailable database that a new process would immediately try to reconnect to. [HN on upstream dependency checks](https://news.ycombinator.com/item?id=49365590) · [HN on a health-check feedback loop hypothesis](https://news.ycombinator.com/item?id=50478652)

```csharp
builder.Services.AddHealthChecks()
    .AddCheck<InitializedCheck>("initialized", tags: new[] { "ready" });

app.MapHealthChecks("/health/live",
    new HealthCheckOptions { Predicate = _ => false });

app.MapHealthChecks("/health/ready",
    new HealthCheckOptions
    {
        Predicate = registration => registration.Tags.Contains("ready")
    });
```

This code assumes `InitializedCheck` implements `IHealthCheck` by reading inexpensive local readiness state, and it uses types in `Microsoft.AspNetCore.Diagnostics.HealthChecks` and `Microsoft.Extensions.Diagnostics.HealthChecks`. A shallow liveness endpoint establishes that the HTTP process can answer a minimal route. It does not establish that a background processor makes progress. Use a separate operator signal for stalled workers, based on overdue eligible jobs, lack of completion, or a genuine worker heartbeat with a known deadline. A process that intentionally has no web listener can expose a platform-specific health signal instead. [Microsoft on ASP.NET Core health checks](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)

Probe endpoints should be cheap while the service is under load. Avoid a check that opens a new database connection for every probe from several nodes or load balancers, especially when a provider is already limiting connections. Where readiness does rely on a provider, use bounded probes with jitter, cache their recent results for a short documented TTL, and check what happens when the dependency hangs. Serve only necessary status information to the platform. Put detailed dependency identities and failures behind authorized telemetry. Configure probe timeout, failure threshold, and interval together. An unusually low limit may turn routine pauses or scheduled node events into simultaneous instance removals.

## Treat graceful shutdown and crashes as distinct test cases

During normal retirement, stop taking new jobs first. Let current work finish within a bound and leave persistent work eligible for recovery when the bound ends. For HTTP, coordinate with readiness changes and load-balancer drain behavior. Removing an instance from the ready pool can take time, and connections already established may still deliver requests. For brokers, stopping receive and settling messages that completed are separate operations. Close subscriptions and connections after work that is allowed to finish. Document whether requests or jobs still running at the end are interrupted, abandoned for redelivery, or captured in durable state.

The November 2026 HN discussion about Kubernetes shutdown distinguishes the need for crash recovery from the benefit of ordinary graceful retirement. A crash can happen at any instruction. An orderly shutdown reduces preventable disruption during releases, especially for long-lived connections, but it cannot carry correctness by itself. Give the process a durable state model that survives losing all finalizers and cleanup callbacks. Preserve work in the store or broker before promising acceptance. Make a job’s commit and settlement order safe when cancellation arrives anywhere in between. Exercise both normal and immediate termination in a controlled environment. [HN on recovery and normal termination](https://news.ycombinator.com/item?id=50633258) · [HN on crash-only thinking](https://news.ycombinator.com/item?id=50634040)

A worker should distinguish admission cancellation, in-flight cancellation, and forced termination. Admission should stop as soon as shutdown is chosen. An admitted operation can use a linked token for its own work deadline and later drain deadline. Using one token for every action can immediately cancel work that the team intended to finish. Waiting indefinitely for a bespoke drain can exceed both host and orchestrator time budgets. `BackgroundService` gives a stopping token to `ExecuteAsync` and the host controls how it waits for services. If the team overrides `StopAsync`, exercise it with simultaneous worker completion, timeouts, and dependencies that ignore cancellation. Coordinate the default host settings with the orchestrator rather than relying on deletion events being delivered immediately. [Microsoft on ASP.NET Core hosted services](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services)

In the export service, give an active operation three safe checkpoints. It can persist an incomplete status before starting when the job is claimed, record the artifact’s publication when that fact becomes durable, and settle the transport after the published result is recoverable. If normal shutdown happens during generation, the worker can cancel that generation and recover the later retry. If it happens after publication, the next process can inspect durable state rather than generating a conflicting second result. Force-stop the process at each checkpoint. Include the runtime exit code, termination reason, and observed queue age in the rehearsal.

## Learn the shape of routine resource failures

During a saturation event, distinguish application demand from the limit that actually blocks progress. A ThreadPool queue can grow because synchronous waits occupy workers. A database connection pool can be exhausted when operations hold connections while waiting for other operations that require the same pool. CPU quota throttling can leave runnable work behind a scheduler constraint even when the node looks mostly idle. Memory pressure can cause long collections, recurring container terminations, or both. Similar application symptoms justify different interventions.

An HN participant investigating a November 2026 outage speculated about a connection leak because restarts temporarily helped while health checks failed. Cite it as a diagnostic hypothesis and avoid treating a public guess as evidence of that incident’s root cause. Another HN participant pointed out a program structure that can cause a pool shortage: operations each hold one transaction and request a further connection while no permits remain. The transferable point is that restarts can erase the evidence without replacing the flawed ownership. Observe the pool under the actual failure, separate connection acquisition from query duration, and inspect how the handles are scoped. [HN on connection pool exhaustion as a hypothesis](https://news.ycombinator.com/item?id=50490995) · [HN on nested connection acquisition](https://news.ycombinator.com/item?id=47761405)

| Symptom | Evidence to isolate | Containment | Follow-through |
| --- | --- | --- | --- |
| Request latency grows while CPU is low | ThreadPool queue length, thread count, blocking stacks | Reduce admission or move overflow elsewhere | Remove synchronous waits or isolate genuinely blocking calls |
| Queries run promptly after acquiring a connection, which takes seconds | Pool wait time, active connections, transaction duration, leaks | Lower worker concurrency or shed surplus operations | Shorten ownership, find missing disposal, examine nested connection use |
| Latency rises around high allocation or memory pressure | GC pauses, heap, working set, container memory and exits | Limit large work and reduce concurrency | Profile allocation and retained objects under the target limits |
| Many replicas restart on boot | Previous instance logs, exit reason, version, restart count | Stop widening the deployment | Fix startup configuration or memory budget and re-test published fit |
| Worker reports healthy but jobs grow older | Per-queue age, eligible count, completions, retry classes | Throttle intake, isolate failures, consider more safe permits | Recover the stalled stage and set a user-facing age signal |

Bring three data views into an incident if access and operational policies allow. `dotnet-counters` provides a quick picture of runtime behavior. A stack snapshot or a short trace can explain where threads or activities wait. External metrics show whether the failure aligns with database, network, or host limits. Record the runtime version, artifact revision, and resource limits alongside tool output. Choose a narrow diagnostic window and a safe collection target. A memory dump can contain request bodies, secrets, and personal data, and requires appropriate storage and access controls. Treat runtime artifacts as production data until you can establish a narrower classification. [Microsoft on diagnostic tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/) · [Microsoft on investigating ThreadPool starvation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation)

## Walk a pool exhaustion incident from symptom to fix

Suppose an export API usually completes admission in 60 milliseconds. At 09:12, acceptance becomes slow while the worker remains busy. Some requests complete, others wait for five seconds and return an error. The database dashboards show normal query latency and modest CPU. A restart of one web replica produces a brief recovery. Instead of repeatedly recycling healthy instances, compare connection acquisition time with command execution time, and compare the release’s endpoint path with the previous build.

One plausible discovery is that the new workflow opens a transaction, then calls a service that loads permissions through a different context before releasing the first connection. A quiet local environment always has a second connection available. Under load, every request can hold one and wait for a second. If the permission check can occur outside that transaction, move it and verify the business consistency model. If the check and write have to share one protected snapshot, pass the appropriate unit of work or enforce the invariant in the database. The fix should express the ownership and correctness boundary, not merely raise the pool limit. Size the new pool only after calculating total connections across worker and API replicas.

Capture a reproduction against the same provider with deliberately few connections and concurrent requests. Use tracing to observe the wait. Confirm cancellation releases resources and leaves the committed outcome clear. After deploying the change, verify acquisition latency and work backlog against the previous baseline. Look for load displaced onto authorization or the database rather than concluding success from a single improved chart. Increase load in realistic steps, keeping the mix of legitimate traffic and retries. Faster endpoint latency after lowering intake may be appropriate containment, but it tells you little about sustainable capacity until restores and replays finish.

## Make logs useful when the process disappears

Emit structured startup and shutdown events with the service identity, activity or job correlation where relevant, artifact revision, and process role. If roles share the same binary, distinguish API, worker, and one-time migration tasks in the emitted metadata. Startup should log before a dependency prevents the service from reaching full readiness. A fatal crash can prevent pending logs from flushing, which makes container exit reasons, last-known metrics, and diagnostic sink buffering useful companion evidence. Logs held only inside a disposable container are difficult to use after eviction.

An HN discussion about OpenTelemetry included a .NET developer who needed custom work for a file-based setup. That is a reminder to exercise the real export path before an outage. A developer’s collector might succeed while production certificate or DNS settings silently prevent delivery. Collector queues need limits and behavior under failure, and audit records with durability obligations need a storage path that actually meets them. Telemetry can tolerate selective loss according to explicit policy. A service should not block critical customer operations while the metrics backend is unavailable unless the particular record really is a prerequisite for accepting the operation. [HN on .NET OpenTelemetry export experience](https://news.ycombinator.com/item?id=47372275)

## Define alarms around the next safe action

A 2026 HN commenter drew a line between paging on persistent critical failures and allowing routine issues to wait until business hours. Convert that into a response table. If one canary fails readiness, freeze the rollout and inspect its startup reason. If a shared downstream fails across all environments, containment may mean rejecting optional work and communicating impact. If a dead-letter count grows but jobs remain within commitments, assign review at the next staffed window. Correlate symptoms from the same failure domain so one loss of service does not generate many pages that all call for the same action. [HN on paging versus routine follow-up](https://news.ycombinator.com/item?id=48280000)

Make the runbook start with a decision. What conditions justify removing a replica, reverting a deployment, pausing a queue, or stopping intake? Tie each intervention to the person or service that owns it and include how to undo it. Minimize ambiguous actions such as restarting all workers before anyone records which ones held jobs. When recovery is deterministic, automate the narrow intervention and count how often it occurs. Frequent automated recovery from the same failure is a signal to fix the responsible mechanism. A temporary mitigation deserves an expiry or a follow-up so it does not become an invisible permanent limit.

## Practice a replacement from the published artifact

Use representative production-style configuration and the same image or binary that the rollout system will promote. Start with an expected startup, then remove a required setting and verify a clear failure without printing its secret value. Simulate upstream unavailability and observe the correct distinction between readiness and liveness for this role. Exercise a normal deployment while requests and jobs are active, and test immediate termination separately. Restore the workload from durable state, inspect the backlog, and confirm that the replacement uses compatible configuration and message contracts.

Complete the exercise by asking the on-call engineer to find one request with a lost response. They should be able to identify the deployed revision, the final operation state, how many attempts occurred, and whether the client can safely retry. The answer can come from several sources, provided they join on an intentionally propagated identifier. This checks business recovery as well as the surfaces the platform exposes.

## Lab. Compare a healthy replica with a sick one

Create a staging service with two indistinguishable application replicas at the build level. Give the first a safe representative configuration, and introduce one controlled difference in the second. For a CPU exercise, lower its CPU limit without changing replica count. For a worker exercise, shorten one database pool’s acquisition budget or reduce the pool size. For a startup exercise, allow the app to load an intentionally slow test dependency before publishing readiness. Run the same authenticated operation against each replica and compare the observed resource bottleneck under the same input and concurrency. Keeping the build identical removes a category of explanations and makes this an exercise in operational evidence.

Set up the evidence in layers. A request record identifies the endpoint class, revision, replica, and return outcome. A dependency span shows acquisition time separately from useful work where you have instrumentation for both. Runtime metrics describe CPU, ThreadPool work, allocation, and GC. Container or process events reveal quota throttling, memory termination, or platform retirement. For a slow HTTP provider, add client connection establishment and time to first response byte if the available telemetry can reliably distinguish them. Avoid putting every record into one index with no correlation structure. One well-correlated operation an engineer can trace end to end is better evidence than many detailed but disconnected charts.

When the sick replica suffers low CPU limits, node-level CPU can remain ordinary while the process accumulates scheduled work. Check the resource limit and process CPU view before increasing ThreadPool settings. At reduced database capacity, connection acquisition can dominate while the database’s own statement durations stay close to baseline. Check concurrency interacting with the configured pool before changing the server. In the slow-start experiment, distinguish pre-readiness work from application failure after readiness. A shortened probe period may increase churn and hide the duration that the launch would have needed to succeed.

Use numbered phases with observable transitions. Start in warm steady state, introduce the one controlled constraint, increase demand gradually, let the controller acknowledge the fault if applicable, and revert the difference. Record when the first user-visible errors appeared relative to metrics. An operator should be able to say whether the mitigation worked by reducing pressure, adding effective capacity, or bypassing a provider. If the workaround simply sends more requests to the healthy replica while it is near saturation, the failure can broaden after the initial positive result. Evaluate both replicas and the shared dependency before calling the intervention safe.

During runtime data collection, choose a target intentionally. If the container image omits tooling, install diagnostics only in an appropriate temporary diagnostic environment, or expose a supervised mechanism the platform already supports. Keep evidence about runtime build, architecture, artifact identity, timestamps, and memory limits. Run a short trace scoped to the hypothesis. A broad or long collection can produce bulky artifacts without increasing certainty. Use more sensitive captures such as heap dumps only when the application’s handling rules and access controls allow it. Shut off temporary diagnostic access after the evidence is captured.

A practical exercise asks the on-call engineer to explain one difference. They may choose “connection acquisition took seven seconds in the constrained worker while identical SQL completed in 140 milliseconds” or “one instance was being removed repeatedly before its normal initialization would have completed.” Tie the next change to that explanation. Move remote warmup out of the readiness-critical path if appropriate, lower and coordinate competing job permits, or change resource allocation before tuning application pools. Keep this measured comparison in the incident record so a superficially similar alert can be recognized and still tested in the future.

## Design for environments without local disk persistence

Runtime hosts vary in whether a writeable path is available and what survives replacement. A process can have temporary storage for working files while its root filesystem is read-only. A worker that renders PDF output should know the size and lifecycle of those files, whether concurrent jobs share directories, and how output is moved to the authoritative store. A local write finishing does not establish that the output will survive a host’s retirement. Record the durable completion only after the object or equivalent durable result is available under the expected identity.

Exercise disk pressure and abnormal deletion without touching real files. Use a dedicated staging temporary volume with an explicit quota. Generate synthetic documents within and above the configured expected range. If a worker cleans up after success, verify cleanup after exceptions and cancellation too. A process crash skips cleanup and can leave files behind for the platform or a safe age-based janitor. Give ephemeral paths a per-operation identity and validate that a janitor can distinguish an old incomplete operation from work still in progress. Consider storage encryption and access when the files represent customer data, including when the processing environment is short-lived.

Validate fallback paths for missing write permission and unexpected architecture dependencies. An app that builds on a developer’s Windows machine can publish for Linux and still rely on a native renderer, system font, certificate store, or shell command that does not exist in the target image. The actual exported content can differ even after HTTP readiness goes green. Smoke-test a representative document against the published image and compare the properties the consumer requires, such as encoding or readable glyphs. Include relevant external dependencies in the artifact manifest, and keep the check in the release path that the real worker takes.
