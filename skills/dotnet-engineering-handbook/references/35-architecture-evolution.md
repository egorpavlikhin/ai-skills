# Evolving the architecture of an existing .NET product

[Back to the handbook](index.md)

## Make architecture answer for specific changes

A March 2026 practitioner described organizing C# code around features, keeping a single project until a worker and a shared library really needed to be separate. A different comment describes the maintenance cost of adding a route, flag, property, or table in several places before it becomes usable. An April discussion connects the cost of coupling to project size and who needs to keep the code in their head. Together these reports support a practical review habit. Walk through a specific upcoming product change and note which responsibilities, systems, and teams have to take part. Use that exercise to decide which boundary should move. [HN on a feature-oriented .NET codebase](https://news.ycombinator.com/item?id=47577322) · [HN on changes scattered across layers](https://news.ycombinator.com/item?id=47848891) · [HN on coupling and team scale](https://news.ycombinator.com/item?id=47702039)

Begin with an inventory you can verify. Record deployable processes, their entry points, shared data stores and queues, and public contracts. Identify the actual authority for writes. Draw lines for calls and data flows that happen in production, including scheduled jobs, partner exports, and administrative utilities. Attribute each ownership boundary to a team or role. A codebase can have one assembly and several useful logical modules, or many assemblies and tangled ownership of the same underlying table. An accurate map includes both units of compilation and the runtime boundaries that affect operation.

Then find decisions that must change independently. A team adding a single shipping rule may need to modify a policy and a validation test. A compliance audit rule may affect multiple entry points because it protects a cross-cutting operational invariant. The same number of changed files can represent different concerns. Count attached responsibilities, repeated mappings, uncertain ownership, and production behavior the author has to reason about. Avoid using class counts or directory shape as substitutes for this evidence. [HN on complexity metrics and unchanged behavioral test scope](https://news.ycombinator.com/item?id=49762153)

## Start an evolution with a vertical slice that proves the new boundary

Suppose a mature order app has a controller that reads a database, formats customer text, updates inventory, writes directly to a shipping API, and catches general exceptions. A team wants to add an order hold that defers forwarding until approval. Moving the controller into a different project can preserve all the coupling. A useful first change is to make a single route call an explicit application operation whose result describes whether an order was held, accepted or rejected. Add a database record for the held state where the workflow needs it and keep sending a message as a later step. Tests can now check the transition and its durable effect.

Make the initial extraction preserve contract. Keep the existing URL and response structure or introduce a documented version if the requested feature changes it. Verify old clients and the operations runbook. Leave the rest of the routes alone until the new approach demonstrates a maintenance gain. Put the code handling a change together, including command models, outcome mapping, and tests. Extract shared policies only when you have real repeated behavior to compare. Several handlers may need a common permission check and still need different success results and transaction semantics. Avoid shared generics that blur that distinction.

If the operation can be invoked outside HTTP, keep it independent of `HttpContext`, current route information, and service lookups. Pass a normalized caller or validated context explicitly, giving the use case the authority information it genuinely needs. Protocol-specific negotiation belongs near the endpoint. A scheduled job or admin CLI can later call the same operation with its own transport adapter. This is an example where a clear boundary pays for itself with genuine additional consumers. [HN on moving dependencies into the composition root](https://news.ycombinator.com/item?id=49134346)

## Use a modular monolith to test ownership cheaply

Before creating a new service, decide whether a module has a suitable interface and independent data ownership. It can start in the same process with a clear module API and internal access modifiers. Keep module rules enforced by dependency direction, composition, or tests that check inappropriate references. Define which module writes which data. If two modules coordinate a single database transaction for an invariant, write that dependency down. Pretending they were already distributed conceals the guarantee that would change if you later separated them.

For a read concern spanning modules, decide whether the product needs a view within a single database, a projection through public interfaces, or a durable external read model. The answer depends on freshness and data ownership. A support report that joins tables can be useful before there are independent processes. Name the data owners and keep the query from performing writes. If one module's data moves to a separate store later, define the read's new consistency contract at that point. A migration that promises unchanged synchronous visibility while cutting a transaction boundary needs a concrete replacement mechanism.

Use explicit in-process interfaces when they express a long-lived boundary or a capability such as a source of truth, external system, or separate team-owned subsystem. Let plain method calls carry ordinary local control flow. HN examples include both a developer who values MediatR for dispatch-heavy workflows and developers whose codebases accumulated many intermediary factories and wrappers. The useful review question is what meaningful behavior an indirect route supplies. It may add observability, policy, or interchangeable transport. Measure whether it helps code changes and failures remain understandable. [HN on MediatR in an event-dispatch design](https://news.ycombinator.com/item?id=43568739) · [HN on excessive dependency indirection](https://news.ycombinator.com/item?id=50451615)

## Split deployables when the operating boundary earns its cost

A separate worker may need distinct scale, shutdown behavior, credentials, and failure budgets. A read model may be expensive enough that it needs different resource limits from command handling. A module owned by another team may have an independent release schedule and a stable external contract. Each of these can justify a separately deployed process. Before splitting, describe how the new endpoint or message is versioned, what happens on timeouts, how latency budgets propagate, who handles failure, and how operations recover if one side deploys earlier than the other.

Do the work in an order that gives observations. First identify and measure the boundary in the existing process. Define operation identity and result semantics. Put policy and business invariants behind the interface. Establish compatibility tests and add a way to route a controlled subset of requests through the new path. If the separation introduces an external state dependency, decide how to compare the same outcomes for a sample or implement a safe shadow path. For writes, a shadow run can validate a proposed state transition and produce diagnostics without applying it. Avoid creating two authoritative writers as a side effect of verification.

Before switching traffic, establish who owns alerting for both sides and how an operator can correlate a failure across them. Exercise a version mismatch, a slow downstream call, a failed delivery, and a rolling restart. Log the deployed version and the logical operation identity at relevant boundaries under the application's privacy rules. If the independent operating boundary fails to deliver meaningful benefit, the interface work can still be retained inside the original process, where it may make product features easier to maintain. [HN on small API projects and separating a worker when justified](https://news.ycombinator.com/item?id=47577322)

## Replace repeated mapping with named views of the same change

Mapping between a public contract, a domain operation, and persistence can be valuable. Each representation has a different validity, visibility, and versioning contract. A business entity may contain data an API must never publish. A request may need to distinguish absent from explicit null while the database entity lacks that distinction. A partner payload can need a versioned compatibility layer. Those translations are worth naming close to the boundary they protect. Repeated transfers of the same fields with no semantic purpose can be consolidated after behavior and compatibility are checked.

Pick an example change such as adding a delivery window. Identify each distinct purpose where it appears. The user DTO carries a range supplied by the customer. The use case must validate it against the time zone and fulfillment policy. Storage needs canonical instants and a version. The operator may need a localized description and a flag for an unserviceable window. The partner event may need a separate schema version. A single automatic mapping cannot decide whether the local time, instant, policy results, or optional partner fields satisfy their purpose. Name those decisions and keep them testable at their actual boundary.

For superficial mapping, decide whether a named factory, projection, or generated convention reduces risk and review volume. If using source generation, read outputs or contract tests where generated behavior matters. For policy-bearing mappings, prefer a straightforward function with explicit choices that someone can review in a change. Be cautious adding a pipeline architecture solely to organize a four-line method. When a repository has conventions, document the small set of cases where the author deliberately chose another shape. A 2026 comment about moving between expressive C# codebases captures how multiple local dialects can increase cognitive load. [HN on the cost of divergent language conventions](https://news.ycombinator.com/item?id=48251926)

## Record a decision with an expiry condition

An architecture record is most useful if it preserves the actual product constraint and options. A record for splitting fulfillment from an order API should say which latency and throughput problem exists, what the proposed failure boundary is, which invariants will move across it, and which measurements would warrant reconsideration. Keep irrelevant history out of the record. Link the affected APIs, data ownership, dashboards, and test results in supporting material. Use the date and current scope to make a future reader aware that the decision may have been reasonable under a different load or organization.

| Question | Example answer |
| --- | --- |
| Which observable problem exists? | Fulfillment bursts consume worker resources and admission for the web app falls behind |
| What did the measured alternatives show? | Separate process and separately tuned quota protect API latency more predictably than increasing the joint limit |
| Which invariant crosses the boundary? | Accepted order and recorded intent are still transactional, while delivery is retriable and observable |
| What remains synchronous? | Database confirmation of accepted order and durable dispatch intent |
| What proves it works? | A load test, a restart after downstream acceptance, and a mixed-version deployment exercise |
| When is this record due for review? | A new broker or fulfillment SLA, a large traffic change, or failure of the current recovery exercise |

Do the same for a decision to keep a module within the application. Record the expected load, the absence of a need for a separate deployable today, and the signals that would prompt change. That preserves a reasonable choice and makes room to evolve. Neither number of projects nor adoption of a popular pattern is an operating metric. Human review should connect design changes to observable maintenance, correctness, and operation outcomes.

## Review architecture by tracing three questions

- Trace the next product change through code and ownership. Identify where one policy is implemented more than once.
- Trace one production failure from the user back to the component that can correct or recover it.
- Trace one deployment change forward and backward across callers, data, and runtime versions.
- Compare the smallest step that relieves the present constraint with the fully separated option.
- Record the decision, what would trigger revisiting it, and how a new maintainer can verify its guarantees.
