# Profiling and benchmarking .NET workloads

[Back to the handbook](index.md)

## Write the experiment before opening a profiler

The archive contains a September 2025 discussion where a .NET contributor notes how hard it is to predict when an allocation will disappear, and a September 2026 discussion where commenters distinguish compiler improvements shared by the JIT and AOT compiler from optimizations that use information from a running process. Those observations matter when a benchmark is used to make a deployment or source-code decision. The claim should name the exact workload it applies to, the conditions under which it was measured, and the outcome that would change the team's decision. [HN on the uncertainty of source-level predictions](https://news.ycombinator.com/item?id=45199782) · [HN on profile-guided runtime decisions](https://news.ycombinator.com/item?id=49739442)

For a service, write a short experiment description with the endpoint, traffic rate, mix of calls, request and response distributions, data shape, concurrency limits, and deployment target. For a library, describe the caller and frequency distribution of input sizes. Include a reason for each shape. A data importer that handles eight million 200-byte records and one that handles sparse documents up to a megabyte may run the same loop but need different limits and fixtures. If the actual production mix is unknown, obtain a distribution from safe aggregates or declare the assumptions so readers know how far to generalize.

Separate the question of user latency from service capacity. Latency at ten requests per second asks how long it takes under light load. Maximum sustainable request rate asks how much incoming work a deployment can accept before queues grow, errors rise, or a resource limit is reached. A small gain at light load may barely affect capacity. Conversely, reducing database queries could leave the median similar and substantially improve availability when demand spikes. A benchmark report should show accepted and attempted traffic, success and error counts, and resource use at the same time as latency. Otherwise a variant that drops requests or times them out early can appear faster.

Record a stable definition of the interval being measured. For a CLI, consider measuring from process launch to first useful output, plus time through normal exit. For a worker, measure from durable admission to committed work, including time spent queued. For a client-facing API, choose a boundary that includes work the caller waits for, such as body transfer under the normal response model. An internal timer around an endpoint method can be useful in a trace but omits queueing and serialization if those happen outside the measurement.

State the acceptance criterion before you run variants. An example might be reducing request p99 by at least 20 percent at a fixed load while preserving success rate and limiting extra memory to 50 MiB per instance. Another might be reducing a worker's required CPU by a quarter at the same output rate. Use an equivalently clear stopping criterion. If several runs vary more than the proposed improvement, the next task is to understand the measurement environment. A practitioner in the comments described using a repeatable BenchmarkDotNet comparison while switching between revisions. The value comes from closing the feedback loop and holding conditions constant. [HN on repeatable benchmark feedback](https://news.ycombinator.com/item?id=48196325)

## Collect evidence in a progressive sequence

Start with telemetry that is already running. Identify the time window and note the application revision, runtime, and host limits. Determine whether high latency coincides with a return of errors, scale changes, database load, an incoming burst, or a specific input family. Break the request histogram down by endpoint and outcome where dimensions remain bounded. Compute percentiles from merged histogram distributions in your telemetry system when combining replicas. Averaging reported per-replica p99 values gives a statistic with different meaning.

Then collect runtime counters while the symptom is happening. For a process that you operate and have access to, these commands illustrate the distinction between watching counters, looking at current stacks, and recording a trace. Verify the diagnostic tool versions against the target environment. The process identifier is a placeholder for the actual process.

```text
dotnet-counters monitor --process-id <PID> --counters System.Runtime
dotnet-stack report --process-id <PID>
dotnet-trace collect --process-id <PID> --duration 00:00:30
```

The instantaneous stack tool can help with a persistent symptom. A trace helps when the problem appears and disappears during a sampling interval. A CPU profile shows where scheduled code uses processor time. Waiting on a network call, semaphore, or monitor can dominate wall time even if the CPU samples show little activity in the wait. Pair a CPU capture with wait and contention data or request spans before choosing an optimization. Runtime tools and event availability vary by version and deployment. [HN on .NET diagnostic tooling](https://news.ycombinator.com/item?id=42899276) · [Microsoft diagnostics guide](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/) · [Microsoft ThreadPool troubleshooting walkthrough](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation)

Build a capture procedure that minimizes impact. Confirm disk space and keep the interval short enough that tracing can finish under load. Decide which instance can be observed, what permission attaches diagnostics, and where the dump or trace can be safely stored. Full dumps can contain credentials, inputs, and private data resident in memory. Scope access and retention like the data they may contain. Measure with and without expensive profiling instrumentation when publishing final numbers, because allocation and method tracing can perturb the process.

## Follow the first bottleneck you can falsify

Imagine an order API that becomes slow after traffic rises from 150 to 240 requests per second. CPU stays under its budget, p50 looks normal, and p99 climbs as the thread-pool queue and thread count rise. That combination is consistent with starvation. It also admits alternatives, including a slow upstream dependency or an artificial constraint on the load generator. Look at successful arrival rate, concurrent work, and downstream spans. If current stacks repeatedly show synchronous waits on incomplete tasks in the request path, trace that path to the first blocking wrapper and verify that its dependency has a usable asynchronous method. [HN on mixing synchronous and asynchronous execution](https://news.ycombinator.com/item?id=50442730) · [HN on cooperative cancellation](https://news.ycombinator.com/item?id=47676004)

A code change that removes the wrapper may shift the bottleneck. The server can now serve more concurrent requests, but that exposes a saturated connection pool. Compare connection waits and the offered rate across both variants. Consider whether the system needs bounded application concurrency, a database query change, or a different capacity allocation. Keep the fixes separate enough to attribute results. Record multiple runs under the same traffic. Any benchmark reset procedure should restore the relevant caches, connection state, and test data, or explicitly keep the state between comparable runs.

If the queue grows without CPU or network activity, look at contention and runtime scheduling. A lock around refresh work may serialize requests at a precise clock boundary. A cache may stampede when an entry expires. Add timings around access and refresh, count refreshes per key in a limited test, and inspect stacks for lock owners. Candidate fixes have distinct consequences. Duplicate suppression can decrease refresh pressure while coupling callers to the slow owner. Serving stale data temporarily can preserve availability where product requirements permit staleness. Expiration jitter can spread work while changing when updates appear. Measure the expected failure as well as the steady path.

If CPU rises and app metrics show no increase in useful work, inspect the hottest stacks by inclusive and exclusive time. A serialization stack can represent large payloads, repeated conversions, or merely the central wrapper around a smaller hotspot. Validate with an input-size histogram and payload count. A large amount of allocation attributed to a compiler-generated closure may be better addressed by changing how often the loop runs. The visual complexity of a call stack and the amount of CPU it consumes are separate observations. [HN on allocation intuition and repeated operations](https://news.ycombinator.com/item?id=48785424)

## Distinguish allocation pressure from retention

A comment in the .NET 10 performance discussion points out that managed-runtime performance work still involves deciding when allocations matter. Measure allocated bytes per unit of work and the live heap after comparable periods. Measure working set and the container's memory limit independently. A high allocation rate with a stable heap can cause collection overhead and tail spikes. A rising post-collection heap suggests retention. A rising process working set alongside stable managed heap size can have native, pooled, mapped, or runtime contributors. They need different fixes. [HN on collection and allocation trade-offs](https://news.ycombinator.com/item?id=45206337) · [HN on differences among tracing collectors](https://news.ycombinator.com/item?id=48686952)

For a retention investigation, reproduce a cycle that should return the system to a similar state. An import worker can process the same bounded batch repeatedly, with time to complete and drain between batches. Capture comparable heap observations after warmup and after several cycles. If `byte[]` instances dominate growth, inspect roots and size distribution. Large arrays rooted by a shared pool can indicate expected reuse at a high-water mark, while arrays rooted by a pending-task list or a dictionary of finished jobs suggest a lifecycle issue. Identify retaining owners and then ask whether their retention policy matches the business requirement. Before forcing a GC for diagnostic comparability, consider the disruption it can cause and use a representative controlled environment.

For fixed memory budgets, judge both steady state and transitions. A rolling deployment can temporarily have more pods, new caches filling, and old pods draining queued work. A burst can raise several independent buffers at once. Include the memory charged to the actual deployment unit and any helper containers. An average from a quiet interval will miss the situation you need to survive. An increase in RSS that eventually stabilizes is still relevant if it leaves the deployment too close to its memory limit.

## Build a useful BenchmarkDotNet comparison

For a hot parser, compare the current algorithm with a candidate using the same memory-backed input and the same return value. Choose cases from production distributions and semantic edge conditions. A small parameter set in a benchmark project might look like this. `ExistingParser` and `CandidateParser` stand for app-specific implementations. Put correctness tests in the application test suite and use the harness to measure the selected operations.

```csharp
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]
public class ParseEventBenchmark
{
    private byte[] payload = Array.Empty<byte>();

    [Params(96, 1024, 32768)]
    public int PayloadBytes { get; set; }

    [GlobalSetup]
    public void SetUp() => payload = EventFixtures.ValidPayload(PayloadBytes);

    [Benchmark(Baseline = true)]
    public int Existing() => ExistingParser.CountFields(payload);

    [Benchmark]
    public int Candidate() => CandidateParser.CountFields(payload);
}
```

Verify setup against the actual question. If a client constructs a parser once per batch, startup construction and per-item parsing have separate useful benchmarks. If the implementation fills a cache on the first invocation, describe whether the benchmark measures a cache hit or resets the cache according to the intended workload. Ensure the benchmark consumes a result and exercises the inputs it claims to exercise. If an operation mutates the input, restore or recreate it outside the relevant timing carefully and document where the cost is charged. A harness makes it easier to compare runs, and input representation can still make results misleading. [HN on established benchmark tooling](https://news.ycombinator.com/item?id=49983230) · [HN on limitations of an ad hoc stopwatch run](https://news.ycombinator.com/item?id=46842743) · [BenchmarkDotNet docs](https://benchmarkdotnet.org/)

If a result matters for both desktop x64 and a server ARM64 target, run both. CPU instruction sets, available cores, and cache sizes can change relative results. Record runtime versions, build configuration, and any specialized diagnostics. Include variation, not just the best number. Run the old and new versions in an order that avoids assigning all cold, throttled, or contended runs to one variant. Consider separate isolated jobs for noisy environment-sensitive measurements. Put strict gates only on repeatable signals with enough margin to distinguish real regressions from host variance.

## Test cold start, warm throughput, and steady resource use separately

Measure cold process startup in fresh invocations. Consider whether file system caches, device boot, or an image pull are in scope. For a command that runs for under a second, a typical request benchmark on a warmed server leaves out the most important cost. Record time to first useful output and process completion for several representative commands. Measure deployment-specific cold activation separately if requests sit behind a platform staging or routing delay.

For sustained services, choose the point at which warmup ends. A runtime may tier compiled code as paths become hot, while the application may populate its caches and connection pools. A result that measures the first few hundred calls blends startup with steady execution. That blend is meaningful for a short-lived function and can distort a comparison for a service that runs for weeks. In an A/B comparison collect both phases and note what proportion a typical process spends in each. [HN on deployment mode and workload](https://news.ycombinator.com/item?id=46544361) · [HN on effects of runtime changes on a real file-processing workload](https://news.ycombinator.com/item?id=46415619)

Measure latency across a progression of rates, rather than only at the largest rate the generator can emit. An open-loop generator that schedules a defined arrival pattern can expose queue growth even when responses slow. A closed-loop generator that waits for each response can model a fixed population of concurrent clients. Those two models answer different questions. If intended arrival times matter, verify when the generator actually scheduled and sent the requests. Check its own CPU, connections, and network limits. A target that looks underutilized can simply be underfed.

Use representative failure conditions during load runs. Slow one dependency in a controlled environment and see whether retries amplify traffic. Stall a consumer to observe queue backpressure and cancellation. Introduce a deployment restart to see how much cold initialization and backlog combine. Pair results with application-specific correctness checks. An exporter that becomes faster after losing records or a writer that becomes faster by dropping duplicate checks has changed the contract, even if the benchmark appears to improve.

## Publish a decision another engineer can reproduce

Useful performance notes contain the versions compared, the observed bottleneck, the hypothesis, the result, the caveats, and the rollback strategy. Include input sizes, target host, load profile, runtime configuration, and enough commands or references to repeat the work. Record important negative findings. If a serialization change saved allocations but did not improve user latency, that distinction can prevent a second team from re-running the same experiment without new evidence. Keep raw traces and environment details according to the agreed data retention policy.

A good review also asks whether a fixed threshold survives changes in product mix. If a cache pays off only because one key dominates the benchmark, run a distribution with more keys and a churn scenario. If a parser's gain depends on small ASCII tokens, sample long Unicode and malformed input first. If a runtime upgrade changes the baseline, re-run the smallest reproducer and one end-to-end test. The optimization should remain legible to future maintainers even if subsequent runtime changes narrow its advantage.

### Example decision record

| Item | Example entry |
| --- | --- |
| Target | Order-list p99 at fixed offered load, with the same success and completeness requirements |
| Initial evidence | Stacks show blocking on asynchronous I/O and runtime counters show increased ThreadPool queueing |
| Variant A | Await the dependency and propagate the request budget |
| Variant B | As A, with a measured cap on concurrent work for the constrained dependency |
| Required comparison | Baseline, A and B, same input mix, several warm runs and one restart scenario |
| Additional check | Connection wait time, backend writes, endpoint errors and recorded cancellations |
| Decision | Adopt the smallest variant meeting the target and document any limiting downstream resource |

## Review the evidence before merging

- Ask which user or operator outcome the measured result is supposed to change.
- Match test data, deployment target, versions, and the work each variant performs.
- Distinguish attempted work, useful work, queued work, and failed work.
- Verify the expected mechanism in traces, counters, or plans and test the primary competing explanation.
- Check both a normal and a boundary workload for correctness and resource use.
- Leave reproducing instructions and a clear point at which the team should repeat the decision.
