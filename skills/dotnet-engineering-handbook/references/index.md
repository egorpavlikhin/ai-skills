# The .NET and C# engineering handbook

This handbook turns practitioner discussions into worked designs, failure analyses, test cases, and operating procedures. It covers C# libraries, ASP.NET Core applications, desktop and command-line software, relational data, distributed work, performance, build and delivery, and modernization. Start with the volume that matches the decision you face. The six foundation chapters give a shorter route through the main ideas. The casebooks show how several decisions interact during a real change or failure.

Examples are illustrative. Their sample SLOs, limits, and datasets are starting points for experiments, and supporting types are sometimes omitted to keep the contract under discussion visible. Claims about specific .NET behavior have documentation references where useful. For choices that depend on a database provider, SDK version, hosting mode, or identity service, verify behavior against the deployed version.

## Volume I | Foundations

- [@01-csharp-and-design.md](01-csharp-and-design.md) — Nullability, domain contracts, readable C#, dependency lifetimes, and feature boundaries.
- [@02-async-and-web.md](02-async-and-web.md) — Asynchronous I/O, cancellation, bounded concurrency, background work, and HTTP APIs.
- [@03-data-access.md](03-data-access.md) — EF Core and SQL, query shape, transactions, pagination, and migrations.
- [@04-testing.md](04-testing.md) — Test selection, real database providers, endpoint integration, and failure scenarios.
- [@05-performance.md](05-performance.md) — Profiling, allocation costs, benchmarks, JIT behavior, and Native AOT decisions.
- [@06-delivery-and-operations.md](06-delivery-and-operations.md) — SDKs, packages, deployment artifacts, telemetry, probes, and upgrades.

## Volume II | C#, libraries, and application evolution

- [@07-csharp-contracts-and-libraries.md](07-csharp-contracts-and-libraries.md) — Public contracts, input validity, error models, compatibility, and ownership.
- [@17-csharp-data-types-and-text.md](17-csharp-data-types-and-text.md) — Text, numerics, comparison, money, time, and representation boundaries.
- [@18-library-api-evolution-and-packaging.md](18-library-api-evolution-and-packaging.md) — Versioning, NuGet assets, target frameworks, and consumer verification.
- [@19-desktop-ui-and-interop.md](19-desktop-ui-and-interop.md) — UI threading, desktop migration, platform APIs, and native resource ownership.
- [@20-maintainable-code-and-tooling.md](20-maintainable-code-and-tooling.md) — Refactoring, code review, static analysis, and maintainable conventions.
- [@33-command-line-tools-and-automation.md](33-command-line-tools-and-automation.md) — Process contracts, machine-readable output, cancellation, and operational command design.
- [@08-modernizing-existing-dotnet.md](08-modernizing-existing-dotnet.md) — Staged migrations from older .NET applications with compatibility and rollout checks.
- [@35-architecture-evolution.md](35-architecture-evolution.md) — Deployment and code boundaries, modular monoliths, independent change, and decision records.
- [@38-library-and-migration-casebook.md](38-library-and-migration-casebook.md) — Worked library, desktop, tooling, and modernization cases.

## Volume III | Web, application data, and testing

- [@11-web-api-design.md](11-web-api-design.md) — API semantics, conditional requests, permission boundaries, and compatibility.
- [@25-web-ui-and-client-contracts.md](25-web-ui-and-client-contracts.md) — Rendering and browser interactions, usable validation, and client contracts.
- [@29-application-security.md](29-application-security.md) — Principal and resource authorization, browser sessions, identity provider integration, and secrets.
- [@32-realtime-notifications-and-collaboration.md](32-realtime-notifications-and-collaboration.md) — SignalR, reconnection, subscriptions, visibility, durable state, and fan-out.
- [@12-database-engineering.md](12-database-engineering.md) — Query plans, provider behavior, EF Core reads and writes, and diagnosis.
- [@26-data-modeling-and-migrations.md](26-data-modeling-and-migrations.md) — Storage contracts, schema changes, backfills, and rolling upgrades.
- [@34-caching-and-read-models.md](34-caching-and-read-models.md) — Freshness and authorization, cache keys, invalidation, and durable projections.
- [@31-imports-exports-and-batch-processing.md](31-imports-exports-and-batch-processing.md) — Data snapshots, formats, checkpoints, validation, and resumable jobs.
- [@13-testing-strategy.md](13-testing-strategy.md) — Test seams, invariants, representativeness, and failure cases.
- [@27-test-infrastructure-and-ci.md](27-test-infrastructure-and-ci.md) — Real provider setup, isolation, reproducible fixtures, and CI feedback.
- [@36-application-testing-casebook.md](36-application-testing-casebook.md) — Change reviews and worked application test scenarios.

## Volume IV | Distributed work, reliability, and delivery

- [@09-distributed-work-and-messaging.md](09-distributed-work-and-messaging.md) — Worker topology, brokers, processing semantics, shutdown, and recovery.
- [@21-consistency-and-recovery.md](21-consistency-and-recovery.md) — Idempotency, outbox and inbox patterns, transaction boundaries, and uncertain outcomes.
- [@22-http-integration-and-resilience.md](22-http-integration-and-resilience.md) — HTTP clients, deadlines, retry budgets, fallbacks, and integration failures.
- [@10-running-reliable-services.md](10-running-reliable-services.md) — Runtime operations, configuration, health, and service lifecycle.
- [@23-slos-observability-and-incidents.md](23-slos-observability-and-incidents.md) — Service objectives, traces, metrics, incident evidence, and operational follow-up.
- [@24-deployment-rollouts-and-capacity.md](24-deployment-rollouts-and-capacity.md) — Safe rollout, capacity planning, signals, and rollback decisions.
- [@16-reproducible-builds-and-dependencies.md](16-reproducible-builds-and-dependencies.md) — Toolchain selection, NuGet resolution, audit, restores, and artifact provenance.
- [@37-operations-casebook.md](37-operations-casebook.md) — Incident and recovery exercises for .NET operators and maintainers.

## Volume V | Performance and integration case study

- [@14-profiling-and-benchmarking.md](14-profiling-and-benchmarking.md) — Experiment design, measured bottlenecks, diagnostic tools, and results that can be reproduced.
- [@15-efficient-io-and-memory.md](15-efficient-io-and-memory.md) — Streaming, data ownership, buffer limits, and slow consumers.
- [@28-runtime-artifacts-and-containers.md](28-runtime-artifacts-and-containers.md) — JIT, ReadyToRun, Native AOT, container contents, and compatibility experiments.
- [@30-case-study-order-service.md](30-case-study-order-service.md) — One order service worked from HTTP acceptance through persistence, delivery, tests, and release.
- [@39-csharp-in-unity-and-game-runtimes.md](39-csharp-in-unity-and-game-runtimes.md) — Mono, IL2CPP and Burst in Unity, per-frame allocations, fragmentation, and where Burst pays.

## Reading paths for common decisions

| If you are working on | Begin with | Then check |
| --- | --- | --- |
| A new public endpoint | [API contracts](11-web-api-design.md) and [resource authorization](29-application-security.md) | [Testing strategy](13-testing-strategy.md) and [client contracts](25-web-ui-and-client-contracts.md) |
| A hot query or a slow request | [Database diagnosis](12-database-engineering.md) and [profiling](14-profiling-and-benchmarking.md) | [Caching](34-caching-and-read-models.md) and [I/O](15-efficient-io-and-memory.md) if the measurements point there |
| Retry and recovery semantics | [Consistency](21-consistency-and-recovery.md) and [HTTP resilience](22-http-integration-and-resilience.md) | [Messaging](09-distributed-work-and-messaging.md) and the [operations casebook](37-operations-casebook.md) |
| Releasing a widely used library | [C# contracts](07-csharp-contracts-and-libraries.md) and [package evolution](18-library-api-evolution-and-packaging.md) | [Reproducible builds](16-reproducible-builds-and-dependencies.md) and the [library casebook](38-library-and-migration-casebook.md) |
| Moving an older system to current .NET | [Modernization](08-modernizing-existing-dotnet.md) and [desktop interop](19-desktop-ui-and-interop.md) where applicable | [Schema evolution](26-data-modeling-and-migrations.md), [artifact compatibility](28-runtime-artifacts-and-containers.md), and [rollout](24-deployment-rollouts-and-capacity.md) |
| Adding imports or long-running work | [Batch jobs](31-imports-exports-and-batch-processing.md) and [distributed work](09-distributed-work-and-messaging.md) | [Efficient I/O](15-efficient-io-and-memory.md) and the [application testing casebook](36-application-testing-casebook.md) |
| C# that runs inside a game engine | [Unity and game runtimes](39-csharp-in-unity-and-game-runtimes.md) | [Performance](05-performance.md) and [profiling](14-profiling-and-benchmarking.md) |
| Designing a workflow across the stack | [Order and fulfillment case study](30-case-study-order-service.md) | [Architecture evolution](35-architecture-evolution.md) and [service objectives](23-slos-observability-and-incidents.md) |

For a design review, take one user operation and follow it through the real entry point, policy checks, transaction and message boundaries, and operating evidence. For an existing service, begin with a specific symptom and choose the first boundary where a measurement can distinguish the likely explanations. For a release review, pick one representative failure and rehearse it against the published artifact. The tactics in individual chapters become more valuable when their owners and guarantees are visible together.

## Evidence, dates, and scope

The guide draws on the Hacker News Parquet snapshot at revision `9370e02299cd6246991e68296afff499106468bc`. The complete archive contains 239 monthly Parquet files and two repository files, totaling 7,891,119,146 bytes. I counted 50,602,549 items, including 44,184,479 comment rows. The newest comment in the snapshot is from December 9, 2026 at 9:29 a.m. Sydney time. [Hugging Face dataset](https://huggingface.co/datasets/adhikasp/hackernews) · [Pinned snapshot](https://huggingface.co/datasets/adhikasp/hackernews/commit/9370e02299cd6246991e68296afff499106468bc)

The primary research window contains 11,979,132 items from January 2024 through the partial December 2026 partition. An initial filter identified 66,213 candidate comments using terms in comment text and replies within relevant topic threads. Chapter research then used narrower searches, selected supporting comments and checked technical claims against documentation where useful. Recent discussions from 2026 and 2025 received preference. Older comments appear selectively when they illuminate an issue that still matters. Comment dates describe the source evidence. They do not imply that the current implementation of a framework behaves exactly as described in a historical anecdote.

A second pass looked for topics the first pass missed. It tagged all 66,213 candidates against 59 topics and compared the volume of discussion on each topic with its coverage in the chapters. Reviewers then read the strongest uncited comments on the weakly covered topics. Most of the apparent gaps were noise, such as hiring posts and comments from other language threads. The second pass added short sections to eight chapters and a new chapter on Unity and game runtimes.

The chapters cite 276 distinct comment records verified against the snapshot. Of those, 176 are from 2026, 95 from 2025, and five from 2024. A comment sometimes appears in several chapters when its failure crosses boundaries. For example, a case about an SQL parameter can inform both database diagnosis and regression tests, and a report about a missing browser asset can inform both UI testing and publish-time verification. The citation count counts each comment once.

Hacker News contributions are self-selected reports, technical arguments, and examples. The search is useful for finding pitfalls and competing interpretations. It does not measure industry consensus or the likelihood of any failure. A chapter can draw a decision test from a disagreement or synthesize steps that go beyond what one commenter wrote. Follow each comment link for the original conversation and its context, and use the framework references for behavior that depends on your version. The goal is a guide whose recommendations can be verified on real code and workloads.

## How to verify a practice on your codebase

Start by naming a decision you can reverse or test. For example, determine whether a paginated endpoint needs a new index or a change in query shape. Record two plausible causes, the behavior current callers rely on, and the minimal fixture that can distinguish the causes. Then run the relevant chapter's experiment against your provider, database size, and deployment mode. For the paging example, gather the application command with its parameter types, compare plans with realistic data, and verify stability while records are inserted or updated. A rule of thumb becomes an engineering decision when you can explain which observation favors it and which result would send you back to another design.

When several chapters apply, verify the nearest business boundary first. An order page with incorrect results needs a contract and data test before it needs an allocation benchmark. A slow function after a runtime upgrade needs a comparison between two actual published artifacts before you can say that cold start or the host is responsible. Keep outcomes and test fixtures alongside the affected code or operating procedure so another maintainer can reuse them. The casebooks offer starting scenarios you can adapt for those checks. The specific examples in this handbook illustrate their reasoning and do not constitute a standalone sample application.
