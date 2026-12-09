# Caching and read models for .NET services

[Back to the handbook](index.md)

## Specify what can become stale

A 2026 HN commenter described invalidating an edge cache during deployments and user publication, while observing that some races still occurred. A 2025 discussion about span optimization in a content system pointed to databases and caching as more important in many workloads. Both insights are relevant to ASP.NET Core. A cache is a copy with an intended freshness contract. It adds a concurrency system as well as improving some requests. State explicitly which data can be stale, by how much, under what conditions, and how users can recover an authoritative answer. [HN on cache invalidation around publication](https://news.ycombinator.com/item?id=47678182) · [HN on where caching may dominate](https://news.ycombinator.com/item?id=45423926)

A public catalog can often tolerate several minutes of stale descriptive text. An access revocation, final purchase price, or inventory decrement may require the primary decision path. A personalized estimate might be safe to display with a clear freshness indicator and require a fresh validation before the system accepts a write. Select policy per representation. When a cache reuses a generic result for two different purposes, a permissive display policy can accidentally move into a workflow that requires authoritative state.

Name the source of truth for the cache entry and the entry's audience. A cached view may represent a public resource, an organization, a permission group, or a particular user. Use a large enough key to include any dimension that changes authorized data. Tie an output-cache policy to the HTTP contract rather than caching an entire endpoint because it has high traffic. ASP.NET Core output caching, client and shared HTTP cache headers, and application-data caching run at different boundaries and have different risks and operational benefits. [Microsoft ASP.NET Core caching overview](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/overview)

## Choose the cheapest coherent layer

An in-process cache can serve object graphs quickly and avoid a network call. Each app process warms its own copy and can observe different values. A distributed cache can share serialized responses across replicas, but introduces bandwidth, ownership, latency and availability requirements. A combined tier such as .NET's `HybridCache` can avoid common repeated loads by serving a local value first and consult a secondary cache when configured. Its helpers can reduce duplicate computation within the mechanism's documented scope. Review cross-replica behavior before depending on a single global refresh. [Microsoft HybridCache documentation](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)

Use the cheapest layer that satisfies coherence and availability. A small reference catalog loaded into memory under a scheduled refresh can be a good baseline. Redis or another external dependency may be justified for expensive reads shared by many short-lived instances. If the cache becomes required for a session lookup or a core product function, treat it as a state dependency with reliability and durability goals specific to that use. One HN exchange about Redis-based sessions illustrates how much the design changes when the store participates in authentication. That choice belongs to the session architecture and recovery plan, aside from performance caching. [HN on central sessions and Redis](https://news.ycombinator.com/item?id=47314106)

For HTTP content, document where `Cache-Control` and validators act. A browser, a reverse proxy, and an app's output cache can each make reuse decisions. Use validated content versions for resources that update infrequently and compute response semantics consistently with content representation. A `304` response is meaningful only if the resulting representation is the one the client is entitled to see. Map language, encoding, format, and access considerations to the endpoint's caching rules. Test a normal response and a conditional response through the actual hosting topology. [Microsoft Output Caching middleware](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output)

## Select keys as a public correctness boundary

An application data key should carry the query version, a stable tenant or audience identity, the resource ID, and any meaningful representation arguments. Normalize accepted arguments consistently and limit untrusted key cardinality. For example, an application can cache supported locale variants and refuse unsupported locale inputs before caching. A request with hundreds of distinct, unused query-field combinations should not be able to allocate the same number of large objects cheaply. Plan capacity and expiration around how many valid key combinations exist rather than the number of distinct endpoints.

Use a versioned key format when a rolling deployment can use explicitly different cache payloads. For example, `catalog:v3:{organization}:{locale}:{category}` tells an on-call engineer that v2 and v3 might coexist for a period. It also lets the team roll back to the old artifact without asking it to deserialize a new contract. Be aware of temporary memory and rebuild pressure when a new key version starts cold. Apply the approach to cache entries that survive across process starts or application versions, and record the expected retirement behavior for old keys.

This illustrative data path reads a public localized catalog item by its canonical identifiers. It assumes `canonicalLocale` has already been validated against supported values, that the item is genuinely scoped to the provided tenant, and that `LoadPublicItemAsync` returns a small immutable projection. Authorization decisions live at the calling boundary as appropriate to the application.

```csharp
using Microsoft.Extensions.Caching.Hybrid;

public sealed class CatalogReadCache(HybridCache cache, CatalogStore store)
{
    public ValueTask<CatalogCard> GetAsync(
        Guid tenantId, Guid publicId, string canonicalLocale, CancellationToken token)
    {
        string key = $"catalog:v3:{tenantId:N}:{publicId:N}:{canonicalLocale}";
        return cache.GetOrCreateAsync(
            key,
            async ct => await store.LoadPublicItemAsync(
                tenantId, publicId, canonicalLocale, ct),
            cancellationToken: token);
    }
}
```

Treat the factory as real work, including its scope and cancellation policy. A factory can be called after a cache miss or expiry, and cancellation semantics can combine callers according to the library's contract. Keep the factory's work bounded and safe to repeat. Use scoped dependencies only in a way consistent with the service's lifetime and the library's invocation behavior. A cache protecting ordinary reads should be able to fail in a controlled way without turning every read into a wave of expensive simultaneous work.

## Design invalidation to tolerate races

Cache-aside commonly reads from the cache first, fills on miss from the database, and invalidates after a successful write. A race can still refill a cache with data read before the write was visible. The write's invalidation can arrive before the old read finishes and fills the entry. The correct response depends on the bounded staleness contract. Use a short enough TTL if the resulting stale window is acceptable, a versioned read and fill strategy if needed, or an outbox to carry invalidations reliably across replicas and restarts. A message that says “invalidate category” should not overwrite a newer read model revision with older content.

For a catalog item edited by an operator, consider a synchronous source read on the confirmation view if users expect read-your-writes. The public page can use an explicitly bounded stale view. If the editing workflow sends invalidation, record the key, generation, and public revision involved. An acknowledged update without the invalidation may still be within the public read policy. If not, change the requirement's implementation rather than relying on a best-effort cache purge. The UI can expose data age or refresh where that helps users interpret delay. [HN on edge invalidation races](https://news.ycombinator.com/item?id=47678182)

Avoid relying on a single massive delete or a simultaneous TTL as the normal refresh mechanism. Clustered expiry can produce a burst of calls to the backing service. Add bounded expiry jitter when temporal precision is flexible. Coalesce refreshes within the appropriate scope and limit concurrency across many keys. When refresh after failure is expensive, consider serving a previously valid representation for a bounded extra interval if the product permits it. Record refresh failures and age so serving stale data cannot silently persist indefinitely. If older data is unsafe for that view, use a fail-closed response or a documented degraded route.

Handle negative results separately. Briefly caching a well-defined “does not exist” response can suppress repeated reads while a resource remains absent. Do not turn a temporary database failure into a durable-looking not-found result. If users create resources and expect immediate discoverability, invalidate negative entries or choose their duration accordingly. If results depend on permissions, pay particular attention to negative cache scope. A negative entry generated for an unprivileged user should not hide a resource from an authorized user.

## Use a read model when the query itself needs a durable contract

If a dashboard needs an expensive and highly reused projection, a materialized read model may be more suitable than lazy caching. It can make the projection's update lag, reconstruction, indexing, and query shapes first-class. Give it a known version, document its update source, and store progress with durable cursor or event identifiers where appropriate. Build a recovery path that reconstructs the projection from authoritative state and verifies row counts or selected aggregates before switching. This is a different operational commitment from a read-through cache that can be cleared whenever needed.

A report might join order, invoice and payment entities with different lifecycles. First inspect whether a simpler SQL query with the right projection and indexes is adequate. A 2025 HN practitioner described a blend of direct SQL reads and tracked writes. If the data needs periodic reconciliation from other services, choose a read-model contract with documented lag and missing-data semantics. A report can show an evaluated snapshot time, stale sections, and reconciliation totals instead of claiming synchronous completeness. Let reporting errors be investigated independently from the operational write model. [HN on separating projected and tracked work](https://news.ycombinator.com/item?id=46054829)

## Measure usefulness and behavior when cold

A high cache hit rate can be misleading if most hits were already cheap while a few misses consume all database capacity. Record hit rates, miss rates, load durations, serving age, entry sizes and evictions within a bounded set of cache categories. Connect them to user latency, backing-store load and correctness. Compare variants after warming through realistic traffic and also from a cold process or cold cache. A deployment with several new replicas can shift the workload at once. Include clock changes or load spikes where expiration behavior matters.

For a planning calculation, if 70% of requests ask for an item from a very small stable set, that set is a likely candidate. If each request combines unique filters and permissions, caching the final response may have low reuse and high memory cost. Cache a smaller shared component only if its output remains safe for the final authorization path. Measure storage residency and serialization costs when choosing to cache a large response rather than the ingredients. Application-level caching that returns mutable objects can introduce surprising data coupling. Prefer immutable representations or deliberate copies when callers modify their local view.

## Rehearse a cache failure as an availability event

In staging, flush a representative cache namespace while load is running, make the cache service slow, and expire the hottest keys together. Confirm downstream concurrency stays within an agreed limit, clients recover, and only approved stale data is served. Roll out a schema change with old and new cache formats simultaneously. Include an explicit public content change and an authorization revocation, whose policies may differ. Test a single scoped invalidation before attempting broad recovery. An operator should know whether a purge will be harmless, temporarily slow, or hazardous without guessing during an incident.

### Review a proposed cache

- Name the authoritative source, the key's audience, and the accepted stale interval.
- Verify invalidation after commit, duplicate refresh handling, and response under a cold cache.
- Test per-user and per-tenant boundaries with the real ASP.NET Core and proxy policies.
- Distinguish legitimate absence, transient failure, authorized stale data, and authoritative data in the contract.
- Ensure the cache can be drained, rolled forward and rebuilt without exhausting the source it protects.
