# Application security and identity in ASP.NET Core

[Back to the handbook](index.md)

## Model principals, permissions, and resources separately

A 2025 commenter describes keeping authentication in middleware and using the attached identity later when evaluating application permissions. A 2026 comment makes a related distinction among discovery, identity, and authorization. These are useful divisions of responsibility. Establish who issued and authenticated a principal. Define which operations that principal may perform. Then evaluate the actual resource and its state. A valid employee identity need not imply access to every customer's export, and a user authorized to read an order may still be unable to approve it once the order has crossed a review threshold. [HN on policy location](https://news.ycombinator.com/item?id=43453651) · [HN on identity and authorization boundaries](https://news.ycombinator.com/item?id=47337768)

For each boundary, inventory the principals it can accept. A browser session, a partner service account, an outbox worker, a scheduled administrator, and a database migration job often deserve different identities. Name the authentication mechanisms and how they are configured. Name the application permissions and where they are enforced. For sensitive operations, spell out which resource attributes participate, such as tenant membership, ownership, workflow state, or data classification. A role flag alone often lacks the context a resource policy needs. A general middleware check can still usefully establish prerequisites shared across endpoints.

Organize claims as inputs to authorization. Use the trusted issuer and stable subject identity when mapping an external account to an internal record. If multiple issuers are accepted, evaluate whether subject values can collide and include the issuer where needed. If an application acts for a user, distinguish its service identity from the delegated user identity in audit records. Preserve stable, reviewable mappings from claims and directory groups to internal capabilities. Decide how stale role assignments are handled for critical actions, since tokens can outlive a change in the source of permissions. Default to denial when a required mapping or resource cannot be resolved.

An endpoint can use application policy for visible actions and a constrained query for tenancy. The following sketch assumes `ExportRead` has a registered resource-specific authorization handler, `caller.TryGetTenantId` reads a validated identity mapping, and the query uses the request cancellation token. The only content returned is the public projection. The application deliberately uses a uniform not-found response for inaccessible records in this particular contract. Other APIs may use explicit forbidden responses for resources their users are allowed to know exist.

```csharp
app.MapGet("/exports/{id:guid}", async (
    Guid id,
    HttpContext context,
    CallerIdentity caller,
    ExportStore store,
    IAuthorizationService authorization,
    CancellationToken cancellationToken) =>
{
    if (!caller.TryGetTenantId(context.User, out var tenantId))
        return Results.Forbid();

    var export = await store.FindAsync(tenantId, id, cancellationToken);
    if (export is null)
        return Results.NotFound();

    var permission = await authorization.AuthorizeAsync(
        context.User, export, "ExportRead");
    return permission.Succeeded
        ? Results.Ok(new ExportStatus(export.Id, export.State))
        : Results.NotFound();
}).RequireAuthorization();
```

Verify that each path using the resource has equivalent controls, including background jobs, batch endpoints, supporting counts, and object-storage access. Listing and fetching individual records commonly use different code paths. A cache keyed only by record identifier can discard tenant context that a database query carefully applied. Include authorized scope and purpose in cache keys where data is shared, or keep sensitive responses out of shared caches. Test with users from multiple organizations and with changing permissions. [Microsoft on resource-based authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resourcebased)

## Delegate identity work and verify token intent

A developer discussing an ASP.NET deployment described using an external identity provider. Another considered JWT validation in C# largely in terms of a valid signature. A valid signature is one essential check. The receiving API also needs a trusted issuer, the expected audience and permitted algorithms, acceptable validity times, and the correct token kind and permissions for this endpoint. Configure established framework authentication handlers and approved issuer metadata. Treat signing-key rotation and time synchronization as operational behavior to verify. A token intended for another API, or an identity assertion intended for a client, should fail the receiving API's configuration. [HN on using an external provider with ASP.NET](https://news.ycombinator.com/item?id=42895444) · [HN on JWT expectations](https://news.ycombinator.com/item?id=47577281) · [Microsoft JWT bearer guidance](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication)

Distinguish OAuth authorization, OpenID Connect identity, and sessions issued by the application. If browsers sign in through OIDC and then use an application-issued cookie, test browser redirects, application session behavior, expiry and logout through that stack. For service-to-service APIs, issue a separate app identity and scope it for the called service. Prefer short-lived credentials and managed identities where your deployment supports them. In outsourced identity, define who monitors changes to provider metadata, handles key rotation, and participates in incident recovery. The integration is a product dependency with availability as well as security concerns. [HN discussion on OAuth and OIDC roles](https://news.ycombinator.com/item?id=42862952)

Do not treat bearer tokens as helpful diagnostic strings. HTTP middleware, reverse proxies, build logs, and exception handlers have all the context to leak credentials if configured incautiously. Log auditable event names and internal request references. If the operator needs to identify the client or authorization rule, log only the suitable bounded identifier and the policy result. Restrict access and retention to the resulting data. Test the negative cases using safe fixtures and inspect representative logs. Include signing-key rollover and unavailable issuer metadata in staging exercises to learn whether caches, discovery and expiry work as expected in your deployment.

## Choose browser controls for the actual session design

For cookie-authenticated browser actions, use the framework's antiforgery protection on state-changing operations. Configure cookie `Secure`, `HttpOnly`, and `SameSite` settings in the context of your actual sign-in callback, domains, and proxy. Verify the rules using a browser and HTTPS with representative origins. Server-side authorization remains essential for every action. CORS controls which browser contexts can read or send specified cross-origin requests under the browser's policy. It is not a substitute for authentication, authorization, or antiforgery behavior. Configure the minimal necessary origins and credential policy for legitimate clients. [Microsoft on antiforgery in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)

Use a server-side redirect allowlist or the framework's local redirect helpers for user-controlled return locations. Keep the behavior of logging in from a resource link explicit. Validate requests server-side even when a front end has already performed validation. UI state can simplify interaction and does not establish permissions. Use framework encoding for rendering ordinary text. Give deliberately accepted rich content a clear sanitization and storage policy, and test rendering contexts that embed it. Distinguish HTML, URLs, and attributes, where successful encoding for one context may be incorrect in another.

A multi-replica app needs a durable and appropriately protected Data Protection key ring if the same protected cookies or tokens must be usable across instances and restarts. Configure application isolation deliberately and share keys only among the instances intended to cooperate. Protect the ring's storage and access, including encryption at rest appropriate to the provider. Rehearse restart, rotation, and rolling deployment so a normally valid session continues to function within its contract. Retention and retirement must account for artifacts the system still needs to read. [Microsoft on configuring Data Protection](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/configuration/overview)

## Apply least privilege to operations and deployment

A 2026 HN commenter described avoiding routine use of broad administration roles. Map that idea directly onto the app. The web process generally needs production data access for its work, the migration job needs schema privileges for its short window, and a support-facing tool may need permission to inspect statuses without reading export content. Use separate managed identities or credentials as appropriate to the platform. Grant scopes that match the assigned responsibilities and review privileges on operations that restore backups, update tenant membership, execute schema changes, or change key configuration. [HN on least privilege in daily operations](https://news.ycombinator.com/item?id=47351344)

Store development credentials separately from production credentials. A local user-secret mechanism can prevent committing a developer's secrets to source, with protection suited to local development only. In production use an approved secrets store or managed identity. Keep reproducible configuration in version control and actual secrets in controlled storage. Validate at startup that required settings are present without printing the values. Assign an owner for each credential and test rotation before expiry or incident response forces it. During overlap, verify that new requests use the new version and that old credentials can be retired safely according to the backing system's behavior. [Microsoft on development secret handling](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets)

For file outputs, distinguish an application's capability to write from users' capabilities to retrieve. A job can store an artifact under a server-chosen key, and the download endpoint should authorize the resource before returning or directing access. Short-lived signed download access may be appropriate within the product constraints. Keep scope, expiry, audit, and shared-link rules explicit. A worker should not infer output ownership from a caller-supplied storage key. Ensure normal cleanup respects retention and removes incomplete outputs, and exercise worker retries in a staging environment to verify they cannot publish into another organization's namespace.

## Treat trust boundaries as part of availability

Put size, rate, and time limits where requests enter the system. ASP.NET Core ships rate limiting middleware: `AddRateLimiter` with a policy per endpoint through `RequireRateLimiting`. It offers fixed window, sliding window, token bucket and concurrency limiters with custom partitions. Behind a proxy, a per-IP partition needs `UseForwardedHeaders()` with known proxies. Without it every client shares the proxy's address. Answer a rejected request with 429 and `Retry-After`. Choose limits based on legitimate work and downstream capacity. Heavy exports, webhook processing, authentication, and normal page reads can need different budgets. Rate controls by principal or tenant can prevent a legitimate but high-volume customer from consuming a shared resource. A global concurrency limit protects scarce worker capacity or the database. Log switches and audit event emission also have a capacity story. Excessive per-failure logging can amplify an incident, so choose structured aggregation without losing the evidence needed for important actions.

Never let a payload choose the type to instantiate. Serializers that read a type name from input can run code the attacker selects. `BinaryFormatter` was removed from .NET 9 for this reason. The same risk applies to JSON settings that honor embedded type names, such as `TypeNameHandling` in Newtonsoft.Json. Deserialize into the specific contract type the endpoint expects. [Microsoft BinaryFormatter migration guide](https://learn.microsoft.com/en-us/dotnet/standard/serialization/binaryformatter-migration-guide/)

Validate values according to their semantics before using them in another capability. Parameterize database values. Map known sort or query options to explicit application choices. Treat inbound file names, types, and lengths as metadata supplied by a caller. Decide precisely which hosts and dependency destinations the app is intended to contact. Keep redirects, outbound access, and ingress configuration consistent with that design. These choices protect the service even when integrations accidentally supply malformed or expensive input.

## Test a policy matrix and a rollout together

Use a small policy matrix in integration tests and a deployment smoke test of the authentication boundary. A test authentication handler can provide controlled claims for permission rules. Use a representative identity-provider integration for the cases where actual token handling and issuer behavior matter. Include baseline allowed cases so failures can be attributed to policy rather than a broken route. Add a denial check that verifies the absence of the durable effect, especially for writes and queued jobs. A 2026 discussion of how authentication can be attached to route definitions underlines how easily a route and its expectations can drift. Test the endpoint actually registered in the service. [HN on route-level identity guarantees](https://news.ycombinator.com/item?id=50734122)

| Scenario | Example required observation |
| --- | --- |
| Authenticated owner reads an export | Intended DTO returned with no internal storage key |
| Same organization, missing read capability | Document unavailable under its public error contract |
| Caller from a different organization | No access data, no useful cross-tenant cache hit, no mutation |
| Same actor mistakes one environment's credential for another | Trust configuration rejects it and emits a safe diagnostic |
| MFA or other step-up requirement changes in the provider | Sensitive action succeeds only under the expected verified state |
| Authorization changes while a job waits | Stored job follows the product's explicit decision about rechecking access |
| Artifact requested after signed access expires | Expired access fails and the authorized fresh path works |
| One replica restarts during a rollout | Expected cookie, key, and session behavior persists across the fleet |

For audit logs, record principal, operation, affected resource, outcome, timestamp, and correlation identifier where justified. Ensure that a request which never reaches a business operation has a different audit meaning from an allowed operation that failed internally. Make logs tamper-resistant and access-controlled to the extent required for the system. Establish how an engineer retrieves the small set of events needed for an investigation without searching raw payload data. If a fix changed a policy, mark the deployed revision and validate the same matrix against that revision.

## Read reports as design inputs

Use ecosystem and operational anecdotes to ask what you can reproduce safely in your own environment. Developers in the corpus report integration complexity, provider choice, and differences in how authentication rules are represented. The exact guards depend on the selected ASP.NET Core version, identity provider, and workflow. Verify framework behavior against the official guidance and keep contract tests for the product decisions. When a practice is presented as a team policy, explain which boundary it protects and what evidence an engineer can check during review.

### Review a security boundary

- Name the principal, trusted identity source, resource, requested operation, and policy owner.
- Verify the real route, resource scope, and durable side effects for both allowed and denied requests.
- Document which secrets and encryption keys need persistence, rotation and tenant isolation.
- Run smoke tests using the deployed session and proxy topology, including restart and rollover.
- Limit the data emitted into logs, files, metrics, caches, and exported artifacts by explicit contract.
