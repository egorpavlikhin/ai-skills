# Asynchronous work and ASP.NET Core

[Back to the guide](index.md)

## Keep I/O asynchronous along the request path

The .NET 11 discussion contains two different experiences of `async` in C#. A backend developer described operating without a synchronization context in ASP.NET Core. Another developer recalled code with thread-affinity assumptions becoming surprising when execution moved across threads. The practical takeaway is to make the execution environment explicit. In current ASP.NET Core application code, await the database, remote HTTP, and file APIs directly and keep request data with the logical operation. Desktop UI code can have thread affinity, and reusable libraries may have their own context policy. A blanket `ConfigureAwait(false)` rule can obscure those differences. [HN on ASP.NET Core task continuations](https://news.ycombinator.com/item?id=50442521) · [HN on thread-affinity assumptions](https://news.ycombinator.com/item?id=50442730) · [ConfigureAwait FAQ](https://devblogs.microsoft.com/dotnet/configureawait-faq/)

Avoid `.Result`, `.Wait()`, and synchronous adapters around asynchronous I/O in request paths. Blocking occupies a ThreadPool worker while a dependency is idle. At low concurrency that can look harmless. During bursts it can leave queued work waiting for threads, inflating tail latency even if the underlying dependency is healthy. Wrapping a blocking call in `Task.Run` moves the blockage to another worker. If a dependency exposes only synchronous I/O, budget the concurrency it can occupy and isolate it behind a bounded queue or separate worker when the load justifies that complexity. CPU-bound work also needs a budget. A routine endpoint can execute short computations directly, while sustained work can use a bounded worker or separate compute service. [Microsoft on blocking calls](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices?view=aspnetcore-10.0)

## Decide who owns cancellation and timeouts

The April 2026 cancellation discussion makes the API's ownership visible. The caller owns the cancellation source and passes a token to collaborators that can observe it. At an HTTP boundary, use the request-abort token for request-owned work and forward it into the database provider and outbound requests. A service can link that token to a narrower dependency or request budget. Dispose a linked source when its operation is complete. Keep cancellation, elapsed deadlines, and failures distinguishable in telemetry so a client navigating away and a database becoming slow produce different signals. [HN on cancellation tokens](https://news.ycombinator.com/item?id=47676004) · [HN on token and source ownership](https://news.ycombinator.com/item?id=47919745)

Here is the shape for a read request with a three-second server-side budget. Choose the duration from measurements and service expectations. The token is cooperative, so each dependency must accept and correctly observe it.

```csharp
using var budget = CancellationTokenSource.CreateLinkedTokenSource(requestAborted);
budget.CancelAfter(TimeSpan.FromSeconds(3));

OrderSummary? order = await orders.FindAsync(orderId, budget.Token);
return order is null ? Results.NotFound() : Results.Ok(order);
```

For writes, draw a clear line around the durable change. A timeout during commit can leave the caller uncertain whether the database committed. Durable facts and side effects must remain recoverable after the HTTP caller disappears. Store operation identity and state in the database, arrange idempotent retries, and use host-owned cancellation for background processing. A cancelled request with ambiguous outcome is a case to test explicitly. See the [data chapter](03-data-access.md) for the transaction and outbox pattern.

## Overlap independent work and cap fan-out

Sequential awaits are a sensible default when operations depend on one another. If an endpoint needs a catalog response and a shipping quote and neither depends on the other, start both and await `Task.WhenAll`. Consider the aggregate pressure downstream. At 100 concurrent requests, six outbound operations per request can produce 600 active operations. The number needs to fit connection pools, downstream capacity, tenant limits, and the endpoint's budget. `Task.WhenAll` awaits the supplied tasks and does not cancel siblings on the first failure. Decide whether partial results are useful and give the group an explicit cancellation policy when appropriate. [HN on overlapping external calls](https://news.ycombinator.com/item?id=47800975) · [HN on task coordination tools](https://news.ycombinator.com/item?id=46052735)

For a batch, use `Parallel.ForEachAsync` with an explicit degree of parallelism or feed a bounded `Channel<T>` when you need queueing and backpressure. Tune from measurements. Ask what happens when the queue fills, whether operations should wait or be rejected, and how queue depth is exposed. For EF Core, a single `DbContext` supports one active operation at a time. Keep queries sequential on that context, combine them into a single query, or use separate contexts where genuinely independent operations justify it. [Microsoft on avoiding DbContext threading issues](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/#avoiding-dbcontext-threading-issues)

## Make background work's lifetime explicit

A request that starts fire-and-forget work can return while the work still holds a scoped context, a request stream, or a cancellation token. Instead, validate and copy the data required for the job and queue it to a hosted worker. Open the worker's dependency scope per work item or bounded batch. For work that must survive a process restart, use a durable queue or an outbox and return an acceptance response only after recording the job. Define how retries, duplicate delivery, shutdown, and poison messages behave. A best-effort cache warmup can have a simpler policy because losing the work has a known effect. [Microsoft on background work in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices?view=aspnetcore-10.0)

## Put HTTP semantics at the boundary

A small minimal API endpoint can expose the route, bind inputs, authorize a policy, and map a use-case result. Controllers can help when a team already relies on MVC conventions and filters. Keep the actual order, subscription, or access rules reachable without setting up an HTTP context. Apply validation, authentication, authorization, and consistent error serialization at the boundary. Test authorization on the exact registered endpoint, including per-record access where a broad role is insufficient. For public APIs, use a predictable error format such as Problem Details and keep sensitive dependency details in internal telemetry. A March 2026 comment described using a feature-oriented API with few layers, a useful example of choosing endpoint structure for how the team works. [HN on feature-oriented endpoints](https://news.ycombinator.com/item?id=47577322) · [Microsoft on ASP.NET Core error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling)

Use factory-created clients with pooled handlers or a long-lived `HttpClient` with an appropriate `PooledConnectionLifetime`. Make the dependency name, timeout, response handling, and retry rules visible. Retry transient failures within the caller's budget. For operations with side effects, require demonstrated idempotency before retrying. Stream or limit large response bodies, dispose responses when ownership passes to you, and distinguish connection failures from a valid response that signals a business error. [Microsoft HttpClient guidelines](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines)

For HTML applications, choose the interaction and deployment model deliberately. Razor Pages or MVC with local client enhancements can cover forms and data-heavy screens. For interactive server rendering, exercise reconnect behavior, session affinity requirements for the chosen setup, and per-circuit memory under load. For client-side WebAssembly, benchmark initial load and behavior on the devices you support. An HN report about an inert Blazor page turned out to involve a missing script. Make a browser smoke test cover both static assets and the first real interaction on the published artifact. [HN on low-JavaScript ASP.NET Core UI](https://news.ycombinator.com/item?id=48586682) · [HN on a Blazor asset failure](https://news.ycombinator.com/item?id=47993978)

## Review a request under load

- Follow its cancellation token into the longest dependency call.
- Find the concurrency limit and observe what happens at that limit.
- Identify the ownership of every task that can live beyond the response.
- Reproduce a client disconnect before a durable write and during a write with ambiguous outcome.
- Verify the endpoint's HTTP contract and authorization with the actual registered pipeline.
