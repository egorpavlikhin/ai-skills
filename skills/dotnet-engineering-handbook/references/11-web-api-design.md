# Design ASP.NET Core APIs around their public contracts

[Back to the handbook](index.md)

This chapter follows an order service whose callers include a browser, an integration partner and an internal operations console. They share a business operation but cannot be assumed to upgrade together. Treat method, URI, headers, status, body, durable effects and retry behavior as one public contract. The most consequential bugs in this service often compile, pass unit tests and appear only when a real client uses a different representation, a stale version or an unauthorized identifier.

## Choose the endpoint model for the existing application

Minimal APIs suit handlers with a small number of explicit inputs and visible choices about authorization and responses. Put related routes in a group and register the group in one place. Keep `Program.cs` readable as a composition root. A feature file can map endpoints and supply their metadata without owning the application workflow. Keep actions on controllers when your organization has valuable MVC conventions, filters or established review and testing practices. A conversion is worthwhile when it removes identifiable complexity and preserves response bytes, content types, error details and auth behavior. Both endpoint models can call the same application service. [HN on keeping the ASP.NET Core surface narrow](https://news.ycombinator.com/item?id=45200757) · [HN on lightweight endpoint grouping](https://news.ycombinator.com/item?id=44742522) · [HN on feature-oriented endpoints](https://news.ycombinator.com/item?id=47577322)

Use a bounded convention for where each decision lives. Middleware can handle a request-wide concern such as global exception responses. An endpoint filter can normalize the outcome of validating bound input for a defined set of routes. Policy authorization can reject an unauthenticated identity before the handler. A resource-specific decision can occur after a scoped lookup, or be expressed directly in a predicate tied to the caller. The use case owns order transition rules. Move a rule into shared infrastructure when several endpoints actually need the same rule with the same semantics. If moving it makes route-dependent exceptions hard to see, leave it near the route. Decide explicitly whether a hook runs before binding, after binding, before your database access or after the response has started. Those locations have different error and data visibility.

As a migration exercise, write a characterization test for one existing controller before mapping a minimal handler. Capture an unauthenticated request, malformed JSON, omitted optional input, a mismatched `Accept` header, a validation failure and a successful response. Run the same cases against the candidate. Fix behavior that is part of the documented contract and agree on deviations separately. The 2025 discussion about Minimal API validation shows why this matters. A developer who can install or call a validator still has to deliver the correct property names and response details to a client that displays errors. Built-in validation support and customization vary by framework version and endpoint model. [HN on explicit Minimal API validation](https://news.ycombinator.com/item?id=45924568) · [HN on JSON validation field names](https://news.ycombinator.com/item?id=45950315) · [Microsoft on Minimal API responses](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/responses?view=aspnetcore-10.0)

## Give each operation an honest HTTP contract

For creating an order synchronously, return `201 Created` after the authoritative write succeeds. Include a `Location` that the same caller can resolve and read. If the request merely schedules work, make durable acceptance and completion distinguishable. A `202 Accepted` response can carry an operation identifier and status URL. Record the operation before accepting it if you promise that it survives host failure. Return `204 No Content` only when the response has no representation. Test the actual response and headers because incidental framework behavior, middleware and client adapters can matter more than the return statement's apparent intent. [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

Choose resource identifiers that remain stable across model changes. A display number that a customer can edit may make a poor key for deep links. Separate alternate lookups from the canonical ID. For filters, document inclusive versus exclusive dates, empty-filter behavior and the meaning of multiple values. A request for `status=paid&status=packed` could mean the union or an invalid duplicate. If your binding layer chooses one value silently, explicitly validate the boundary before the database ever sees it. Name filters in domain terms so users can reason about them without seeing internal column names.

Here is the boundary for a status update. This fragment assumes a policy called `orders:write`, an application handler `ChangeOrderStatus` that accepts the principal, and a helper that implements your chosen strong entity-tag syntax. The named GET endpoint uses the same route parameter, read policy and tenant context. Registration for authentication, application exceptions and the named route is outside the example.

```csharp
var orders = app.MapGroup("/orders");

orders.MapPatch("/{id:guid}/status", async (
    Guid id,
    ChangeStatusRequest request,
    HttpContext http,
    ChangeOrderStatus useCase,
    CancellationToken cancellationToken) =>
{
    if (string.IsNullOrWhiteSpace(request.Status))
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["status"] = ["Choose a status."]
        });

    var precondition = OrderVersion.ParseIfMatch(http.Request.Headers.IfMatch);
    if (precondition.IsMissing)
        return Results.Problem(statusCode: 428, title: "A current version is required.");

    if (!precondition.IsValid)
        return Results.Problem(statusCode: 400, title: "If-Match is invalid.");

    var outcome = await useCase.ExecuteAsync(
        id, request.Status, precondition.Version, http.User, cancellationToken);

    if (outcome is StatusChanged changed)
    {
        http.Response.Headers.ETag = changed.Version.ToStrongETag();
        return Results.Ok(changed.Order);
    }

    return outcome switch
    {
        StatusOrderNotVisible => Results.NotFound(),
        StatusVersionMismatch => Results.Problem(statusCode: 412,
            title: "The order has changed. Reload it before trying again."),
        StatusTransitionRejected => Results.Problem(statusCode: 409,
            title: "The order cannot move to that status."),
        _ => throw new InvalidOperationException("Unexpected order status outcome.")
    };
}).RequireAuthorization("orders:write");
```

Decide how you handle valid HTTP forms your application chooses not to support, such as an `If-Match` list or `*`. Teach the helper to distinguish unsupported forms from a stale version. A strong ETag's value must reflect the selected representation. When customer-facing JSON includes fields that change outside the underlying order version, consider a tag derived from the complete representation or a separate explicit concurrency field. If representations vary by encoding, field selection or customer, check where the validators are computed and cached. For the example, the authoritative update compares both the order identifier and original row version in the database. A check followed by an unguarded update leaves a race even if a controller returned the right code in a simple test. [HTTP conditional requests](https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests)

## Separate transport validation from business outcomes

Classify a request before treating every bad outcome as a generic error. Invalid JSON, an unsupported representation and excessive size are transport concerns. Malformed identifiers, omitted required input and unknown enum values are input concerns. Authorization answers which principal may act on which resource. Business constraints apply to a well-formed, authorized request and can depend on committed data. A stale expected version differs from a transition that is illegal even after reload. Make these distinctions visible in both client behavior and testing. If two failures intentionally share a status, give them stable machine-readable categories when a caller has to react differently.

Use Problem Details for a consistent error envelope when appropriate. Treat its stable `type` URI or other documented code as the programmatic key. The human title and detail can change as wording improves or translations are added. Decide whether validation locations use JSON names, JSON pointers, or a documented field key format. If clients submit arrays, test whether a line-item error can identify a specific element without ambiguity. Add a correlation value suitable for reporting a problem to operations without exposing exception text, service names, access tokens or customer data. In ASP.NET Core 8 and later, register `AddProblemDetails()` and an `IExceptionHandler`. Write every error through `IProblemDetailsService`. One path then shapes exceptions, status code pages and validation failures the same way. Hand-built `Results.Problem` calls spread across endpoints drift apart over time. If multiple causes could be returned, decide whether order matters and write client tests accordingly. [Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) · [Microsoft on API error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling-api?view=aspnetcore-10.0)

A client contract example makes the distinction concrete. A browser submitting a new shipping address can highlight `postalCode` on a validation response. An order that moved to fulfillment while the edit form was open can trigger a reload prompt. An operations console requesting a row the operator cannot access should see the service's chosen missing or forbidden behavior, with a privileged audit trail if required. Unexpected persistence failures can present one generic response. These are four distinct next steps even if the body uses the same general problem format. Preserve them when changing endpoint frameworks, validators or the serializer.

## Apply authorization to the resource on every path

An endpoint policy answers whether the caller is authorized to attempt a class of operation. Authorization still needs to bind the requested order to the correct tenant or ownership relation. Query by authorized scope with the order ID. Use the server-established principal and reject a body-supplied tenant that disagrees with it, or omit the field from client input. An administrative job that legitimately acts for another tenant needs an explicit policy, identity and audit distinction. Verify effect as well as HTTP status in tests. For denied requests, assert that the order, audit events visible to tenants, queued work and exports are unchanged.

Apply the same boundary to aggregate stats, relationship expansion, cursor pagination and cache keys. A list may restrict the orders while a relationship load inadvertently reveals an associated user's details. A cache keyed solely on an order ID can share a response across credentials. One workable pattern caches only tenant-neutral data and reruns the authorization and projection per request. If caching authorized representations is necessary, include the relevant tenant, permission version and representation dimensions, and plan what happens on revocation. A public immutable file has different caching requirements from a personalized account response.

For authentication changes, test the actual request contract. ASP.NET Core authentication behavior for recognized API endpoints and pages can differ by target framework and auth handler configuration. A typed JSON API should get the documented `401` or `403` handling. A browser navigation to a protected page may need a login redirect. A test client can follow redirects and assert a final `200` while missing that an unauthenticated operation displayed a login page. Disable automatic redirects in the authentication contract test and inspect status, headers and response media type. [Microsoft on API endpoint authentication behavior](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/api-endpoint-auth?view=aspnetcore-10.0)

## Make retry, versioning and navigation predictable

An operation can commit without the client receiving the response. For a create or payment-related operation that callers will repeat, define whether they can supply an idempotency key. At minimum, scope the key to the actor or tenant and operation, associate it with the original request, and return the prior outcome for equivalent repeats. Pick a policy for different payloads under the same key and for keys whose retention interval has passed. Protect the effect and key with an atomic write. A volatile cache entry can help with repeated reads but cannot be the sole record of the effect. If the initial request is still running, define the waiting and status behavior. [Read the deeper consistency chapter in the handbook index](index.md)

Additive changes should be evaluated in the context of actual consumers. A new optional response field is often safe unless a consumer rejects unknown fields. A new enum member may break exhaustive clients. Widening a string can break storage fields or UI layout. An earlier nullable field becoming absent instead of `null` can break consumers that use the distinction. Renaming a property and changing request meaning under the same route are usually more disruptive than introducing a transitional field or endpoint. Decide how long old behavior stays, communicate the deprecation and verify active client adoption before retirement.

Use named routes and link-generation functions when a client needs the next step. Separate operation IDs used by a generator from display titles editors can improve. For list navigation, give the caller an opaque cursor tied to the sort and filters. Two orders can share a timestamp, so use a unique tie breaker in both the cursor and ordering. Clients should treat the next link as a server-generated tokenized operation. If the caller switches filters, start a new traversal. Document whether results are read as of a snapshot time or can reflect concurrent writes between pages. Link the cursor's public behavior to actual database ordering and authorization tests. [EF Core pagination guidance](https://learn.microsoft.com/en-us/ef/core/querying/pagination)

## Place OpenAPI in the release process

The archive contains a 2026 complaint about uneven OpenAPI support and another comment showing that OpenAPI can generate a client and validators from a .NET service. Together they suggest a productive verification loop. Generate the spec from the same app that deploys, then exercise generated code against that app. Treat schema generation as a contract-producing build step. Since .NET 9 the web templates use the first-party `Microsoft.AspNetCore.OpenApi` package and no longer include Swashbuckle. Start from the first-party generator. Keep a third-party generator only when it covers a dialect or filter you need. Run one consumer smoke build and a release comparison when updating it. A migration comment described encountering friction when upgrading a Swagger dependency. That is a reason to measure the committed spec and generated consumer before and after the upgrade. [HN on differing OpenAPI tool coverage](https://news.ycombinator.com/item?id=48256531) · [HN on generated validation from a .NET spec](https://news.ycombinator.com/item?id=46855017) · [HN on Swagger upgrade notes](https://news.ycombinator.com/item?id=42907454)

Check required, nullable, read-only and write-only schema fields. Some clients interpret missing and nullable separately. Check JSON name casing and enum encodings. Decide what operation IDs and request discriminator values are public. Describe success responses and expected error types, authentication schemes, conditional headers and pagination details. Keep sample values fictitious. If a schema snapshot is large, produce a semantic rather than text-only change report. A route reorder should be cheap to review. A changed required property, content type or status code should require someone to reason about active consumers.

For a realistic acceptance test, generate the partner SDK from the candidate, deserialize a realistic prior success response, make a current authenticated call, trigger one stable problem category and walk a next-page link. Run at least one test directly over the wire so both the generated client and server cannot silently agree on a mistaken convention. Keep a fixture of a past response where a particular representation matters. This gives maintainers evidence that implementation, spec and consumer meet at the same behavior. An HN discussion about TypeScript schemas describes why small teams prize a shared validation loop. Generating validators from OpenAPI can provide part of that experience for a C# backend, with server-side rules and integration testing covering facts a schema cannot express. [HN on shared types and validation](https://news.ycombinator.com/item?id=46854533)

## Handle requests that exceed the common happy path

Small buffered JSON responses simplify error handling. Streaming a large export has distinct trade-offs. After the first bytes leave the server, many errors can no longer become a semantic problem response. Test truncated content and decide how a client verifies completeness. Use bounded pages or an asynchronous export when clients require resumability, or when streaming ties up database snapshots and connections for too long. Hold resources for the documented lifetime of the operation and propagate cancellation. Distinguish a client disconnect from a failure to generate the export, and keep progress or artifact availability visible via the status resource when required.

Apply limits close to where resource use begins. Check body size, allowed media types, number of collection elements, page sizes and field lengths. Coordinate gateway and app limits so clients get useful feedback. A file-size check after full buffering cannot protect memory from oversized uploads. For HTML and files, explicitly choose download or inline disposition when client behavior matters. Apply content negotiation to the response media types you can actually produce. Add a test that sends a valid payload with the wrong `Content-Type` and a test with a supported request but unacceptable response preference. Decide and document rejection behavior before custom middleware silently normalizes it.

Here is a test matrix for the order change route. Make each line in the eventual suite check the externally visible outcome and any relevant effect.

| Condition | Expected interface behavior | Evidence beyond status |
|---|---|---|
| No identity | Challenge per API scheme | No durable write or queued work |
| Identity lacks write policy | Forbidden | Audit matches chosen confidentiality policy |
| Another tenant owns this order | The chosen missing or forbidden response | Body and effect expose no cross-tenant fields |
| Body contains invalid `status` | Stable validation problem | Error points at the serialized field name |
| Valid update without a required version | Precondition required | Client can fetch the version via GET |
| Two updates use the same original version | One commits and one sees a stale precondition | Store version changes once |
| Reloaded order cannot transition | Stable conflict | Client can render domain-specific resolution |
| Database fails before the transaction completes | Generic failure per API policy | Observability has correlation and application state is recoverable |

When an endpoint changes, review by following a caller in each of these failure modes. Ask which route and identity the client uses, whether caching or redirects can hide the behavior, what effect commits and what an older client understands. Prefer contract assertions where clients actually depend on fields, headers or durable outcomes. Decorate code only to the extent it communicates or generates the documented contract. The compiled endpoint is the starting point. The wire response, generated artifact and observed state give the evidence that it works.

## Work through an import and export as separate interfaces

Imagine adding a CSV import to an account administration service. The upload is an input source, while the follow-on import is a separate user-visible operation. Decide whether supported inputs are small enough to validate inline or whether the service should accept a bounded file, store it under an authorized operation and start import asynchronously. A file can be syntactically well formed yet contain business errors discovered only after looking up current account state. Give each stage a meaningful outcome. An unsuccessful upload need never create an import. An accepted import can fail localized validation and still retain the operation ID and representative row errors.

Define the encoding, expected delimiters, header names, supported variation and limits in terms the client can act on. A CSV parser needs to handle quoted newlines and escapes, so a simplistic split by commas or lines can accept a sample and corrupt a genuine input. Decide whether duplicate row keys are allowed, whether one bad row rejects the entire import and whether the customer can submit a corrected file under the same logical operation. Preserve an explicit ordering rule if sequential duplicate operations are meaningful. A server-side import should count actual rows, validated rows, written rows and rejected rows separately. Benchmark against a file large enough to exercise buffering, and test a rejected file where the relevant failure occurs close to the configured size limit.

If durable staging is required, link the uploaded data to account, operation and retention boundaries. Use generated storage identifiers rather than trusting filenames. Keep accurate content disposition for downloads, and apply authorization when the resulting status or file is fetched. A user who loses permissions after starting an import might have chosen rights to view progress but lose authorization for subsequent mutation, according to the product's explicit policy. Include that scenario in the integration suite. Job credentials should access only the operation data they need. Background execution cannot assume a request scope or live upload stream remains available.

For a result available to users, return a progress resource whose behavior is stable even when a worker restarts. Possible states include waiting for input validation, running, completed with warnings and failed. Name stages only when they tell a caller what to do. Use `Retry-After` or other documented pacing when clients poll. An asynchronous export is a useful sibling pattern for data that takes time to gather or whose byte stream must be resumable. Give the export record an expiry, content length or digest if promised, and a query snapshot policy. If an export displays current access classifications, determine whether authorization at generation time remains sufficient when the file is retrieved later. For sensitive exports, a new permission check at retrieval may be required even when the signed artifact itself remains valid for its configured lifetime.

Test clear edge cases. Send a valid small file, a structurally invalid file, repeated submissions with a stable operation key, a cancellation or timeout after durable staging and one input whose last rows surpass limits. Read resulting storage and check that neither an unchecked extension nor a client media type is treated as proof of correctness. For output, use a fixture with delimiter and newline characters and verify correct round-trip values. If exported text will be opened in spreadsheet software, follow an agreed policy for potential spreadsheet interpretation and provide a separate lossless data format where necessary. Avoid asking arbitrary clients to reverse-engineer undocumented transformations.

An import also exposes the limits of generated OpenAPI schemas. The schema can say which multipart fields, response codes and operation representations appear on the interface. It cannot by itself communicate row-by-row interpretation, compatibility of older column sets, idempotency or whether partial outcomes commit. Test a reference client against realistic samples and publish the specific data rules as part of the same contract review. Use the version distinction to your advantage. A file with a deliberately versioned template can remain valid across API changes, and a newer channel can add an explicit template revision without inferring one from the upload date. [Microsoft on ASP.NET Core file uploads](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads) · [HN on generated client and validation coverage](https://news.ycombinator.com/item?id=46855017)
