# Real-time delivery, SignalR, and connection lifecycle

[Back to the handbook](index.md)

## Choose the communication model by the change the user needs to see

A 2026 programmer described using ordinary HTTP calls for turn-based games and SignalR for one live-action game. A 2025 discussion distinguished server-side rendering from interactive server components that depend on a connection. Both comments suggest evaluating the interaction before committing to a transport. A progress indicator that tolerates a few seconds' delay might use polling. A server-only change stream over an HTTP response can fit server-sent events. A collaborative session with frequent bidirectional updates can warrant SignalR. Each brings a different connection budget, delivery contract, and deployment behavior. [HN on mixing HTTP and SignalR by interaction type](https://news.ycombinator.com/item?id=47929699) · [HN on server rendering and server interaction](https://news.ycombinator.com/item?id=44735812)

Write down the user action that requires live data, the acceptable delay, and what a connected and disconnected client can do. A display that shows stock availability can tolerate a short-lived estimate while the purchase endpoint enforces actual inventory. A dispatcher moving a task to a different driver needs a reliable acknowledgment from the system of record. A progress bar can coalesce a stream of minor changes. A collaborative editor needs a conflict model for committed edits. The messaging layer cannot make those use cases interchangeable. Put authoritative mutations through a use case that validates authorization, concurrency, and identity regardless of how the request arrived.

Start small with a measured pilot. Poll a versioned status endpoint on a bounded schedule to establish the real update rate, concurrency, and acceptable staleness. If polling becomes wasteful at idle or too slow for active users, compare a streaming approach with measured changes and target network restrictions. A managed connection service or a backplane adds deployment dependencies and observability needs. It can earn that complexity when your connection count or fan-out actually demands it.

## Treat a notification as a hint or a durable event by contract

For an order dashboard, a notification can carry just the record ID and aggregate revision. The client can fetch the current projection and ignore signals superseded by what it already sees. This strategy handles ordinary reconnect gaps, and missing or duplicate notification signals affect refresh timing without changing business state. A legal approval workflow that must show each historical decision needs a durable stream or history query with cursor semantics. Choose the approach at the workflow boundary and document it in the client contract.

One concrete protocol uses events shaped like `{ orderId, revision, changeKind }` for visible notifications. A status endpoint returns the latest visible document and its revision. The initial connection loads a snapshot, subscriptions use authorized groups, and the client refreshes when a notification arrives for a newer revision. If a gap matters to the UI, request a snapshot or query a durable change stream from the last confirmed cursor. If many notifications arrive together for the same item, refresh once for the newest revision. The browser keeps its own last rendered state and does not infer a new business balance by applying an untrusted progress counter.

Be explicit about order. Transport send order, interleaving across producers, durable commit order, and event sequence in an aggregate are separate observations. For multiple server instances, determine whether an individual client sees all publications and whether interleavings are acceptable. Use an aggregate-specific monotone revision or an explicit operation identity when application correctness depends on order. A timestamp can help diagnostics without being a reliable total ordering across independent clocks. Test duplicate, missing, and out-of-order deliveries deliberately. Use the [consistency chapter](21-consistency-and-recovery.md) for durable event mechanics.

## Put authorization at subscription and operation boundaries

Authenticate the connection and require actual access when a client requests to join a resource group. A group name is a routing label. Group membership alone is an insufficient authority to read or modify the underlying resource. Match the authenticated user's tenant and target resource before adding the connection to a group. Do not derive access solely from a caller-supplied group label. If an employee loses access while connected, define how to remove subscriptions, revalidate on the next sensitive operation, and prevent future disclosures. Keep groups scoped to the data they carry. [Microsoft on SignalR users and groups](https://learn.microsoft.com/en-us/aspnet/core/signalr/groups) · [HN on separating identity from authorization](https://news.ycombinator.com/item?id=47337768)

A notification-only hub can remain thin. This simplified example relies on an application-level `access` service to read current privileges for the principal and uses an authorized organization to build the routing label. The event payload policy determines which details leave the hub. `JoinOrganizationAsync` is an explicit client call and can be repeated after reconnect.

```csharp
[Authorize]
public sealed class OrderUpdatesHub(IOrganizationAccess access) : Hub
{
    public async Task JoinOrganizationAsync(Guid organizationId)
    {
        bool permitted = await access.CanReadOrdersAsync(
            Context.User, organizationId, Context.ConnectionAborted);
        if (!permitted)
            throw new HubException("Order updates are unavailable.");

        string group = $"orders:{organizationId:N}";
        await Groups.AddToGroupAsync(
            Context.ConnectionId, group, Context.ConnectionAborted);
    }
}
```

Keep important work that outlives the invocation in services with the correct lifetime. Hub instances are transient. Use the host's external hub context or another notifier for messages produced by a background worker, and keep business state in the application or durable stores. A connection identifier is useful for routing and diagnostic correlation. It should not be treated as a stable user account or permission source. Users may have multiple browser tabs and devices at the same time. Validate identity mapping where multiple organizations or providers can issue overlapping identifiers.

Avoid sending restricted state to broad groups and relying on the browser to hide it. For a tenant-wide notification that anyone in the group may see, send the minimum identifying data appropriate to that scope. Where visibility varies record by record, authorize and deliver through a more restrictive channel or ask clients to fetch authorized state. Test subscriptions with two tenants and with revocation during an active connection. Review telemetry and transport logs for query parameters and other information that can carry credentials in some browser setups.

## Make reconnect a first-class workflow

Clients disconnect during deploys, mobile network changes, laptop sleep, and load balancer timeouts. Set a retry policy that avoids synchronization across all clients. Test initial connection failure as well as a previously connected client losing transport. Depending on the client and its configuration, reconnect after an established session and retrying the initial start can be different code paths. On a new logical connection, re-establish subscriptions and verify the current revision. Use a bounded number of attempts or a visible degraded mode. A UI that looks connected while frozen creates a difficult support problem.

Stateful reconnect can reduce interruption for supported targets and configurations. Design correctness independently of that optimization when unavailable buffers, timeouts, longer outages, and deployment restarts can interrupt delivery. A reconnect remains successful only if the relevant application state is synchronized again. If the product can continue with periodic refresh or a manual reload, communicate it in the interface. Time to restore fresh data after a disruption is often a better measure than time until a socket opens. [Microsoft SignalR client and server configuration](https://learn.microsoft.com/en-us/aspnet/core/signalr/configuration)

For a read-only order dashboard, a useful reconnect sequence marks the view as possibly stale, connects, subscribes with validated current permissions, and fetches a recent snapshot. Buffer hints during the snapshot fetch if losing one would hold the view at an obsolete revision. Alternatively, subscribe first and schedule another refresh if a newer revision arrives. Apply a refresh result only if its version is at least the currently rendered version, so a delayed response cannot overwrite newer state. Record how age and rate change during reconnect storms, when many clients may request the same snapshot simultaneously.

For collaboration with unsaved input, preserve the user's local draft, distinguish pending commands from committed commands, and give each durable edit an operation identity. An unexpectedly disconnected client can retry the same logical edit if the server supports deduplication. If changes conflict with a newer revision, follow the domain's merge or conflict policy. Use read-repair on reconnect to determine which edits were accepted before trying them again. Decide whether client offline storage is appropriate for the data's sensitivity and device model.

## Budget the fan-out and deployment shape

A users-by-messages throughput estimate alone misses the needed capacity. For example, 200 updates per second fanned out to 400 receivers could become 80,000 delivery attempts per second before accounting for serialization size, connectivity, and grouping. Choosing to coalesce changes per entity or subscribe only to active partitions can significantly lower that rate. Estimate socket counts, per-connection memory, buffer bounds, message size, TLS and network overhead, and backplane throughput. Track how many tabs and reconnecting attempts the typical user creates. A single-active-connection assumption can undercount real traffic.

If critical delivery depends on widespread fan-out, test replica distribution and deployment configuration. ASP.NET Core SignalR's affinity requirements depend on whether a single app server or a managed SignalR service is used and on client transport setup. Verify the actual matching conditions before disabling affinity. A backplane can distribute messages across replicas and does not automatically make connection-local state durable or eliminate affinity requirements. Test behind the real proxy with upgrade behavior, buffering rules, idle timeouts, available transport fallbacks, and drain behavior. [Microsoft SignalR hosting and scaling guidance](https://learn.microsoft.com/en-us/aspnet/core/signalr/scale)

Consider how older deployed clients behave during a server upgrade. Use additive message changes where you can and explicit versions when semantics shift. Keep negotiated capabilities or endpoint behavior documented so mixed versions can coexist. A rolling restart can close many connections and temporarily elevate CPU and database traffic through reconnection and state refresh. Test staggered termination and gradual recovery. A 2026 HN anecdote about a Blazor page that loaded without working interactions shows why asset loading and interactive success should both be exercised on the actual published deployment. [HN on a published UI's failed interactivity](https://news.ycombinator.com/item?id=47993978)

## Verify availability from the user's view

Collect connection attempts, established connections, active subscribers, sent hints, refresh errors, and reconnect frequency. Attach bounded labels for outcome and app route. Track the time until a client has fresh usable state as well as transport latency. Observe outbound bytes and buffer-limit rejections. Let logs or traces represent selected connection IDs rather than using connection IDs as metric labels. An increasing attempted-message count with flat receiving traffic can be a warning about subscription or backplane behavior.

Run a table-driven deployment exercise with initial connection failure, one slow reader, a client sleeping through two updates, a rolling restart, temporary backplane delay, and permission removed mid-session. Verify both eventual data and what the interface showed during the gap. Drive one load run by actual connections, not only direct invocations of a hub method, and verify that the proxy or load generator is not the bottleneck. If the connection layer is optional for a workflow, exercise the fallback in the same run. The final check should prove that users can recover to the correct state in the application's actual operating model.
