---
name: dotnet-engineering-handbook
description: Practical .NET and C# engineering guidance. It cites 276 Hacker News comments from 2024 to 2026, chosen from 66,213 candidates, and checks claims against Microsoft documentation. Use when designing, reviewing or debugging C# libraries, ASP.NET Core APIs, EF Core and SQL data access, background workers and messaging, retries and idempotency, tests and CI, performance and profiling, SIMD, Native AOT and containers, deployment and observability, security and authorization, desktop or CLI apps, C# in Unity, or when modernizing an older .NET system.
---

# .NET engineering handbook

This skill holds a handbook of 39 chapters in `references/`. Each chapter gives decision tests and worked examples. Many chapters end with a review worksheet. Each claim links to the Hacker News comment or the documentation it comes from.

## How to use this skill

1. Find the chapter that matches the task in the table below. Read only that chapter first.
2. Read a second chapter only when the first chapter points to it or the task crosses a boundary.
3. When you review code, use the review section or worksheet of the chapter. Many chapters end with one.
4. Verify version-specific behavior against current Microsoft documentation. The chapters describe behavior at a point in time.
5. Treat a Hacker News comment as one practitioner's report. A comment does not show industry consensus.

For reading paths across several chapters, read `references/index.md`.

## Chapters

| Task | Chapter |
| --- | --- |
| Types, nullability, invariants, DI lifetimes, feature folders | `references/01-csharp-and-design.md` |
| Async I/O, cancellation, bounded concurrency, background work | `references/02-async-and-web.md` |
| EF Core and SQL, transactions, pagination, migrations | `references/03-data-access.md` |
| Test selection, real database providers, endpoint tests | `references/04-testing.md` |
| Profiling, allocations, benchmarks, JIT, Native AOT | `references/05-performance.md` |
| SDKs, packages, artifacts, telemetry, probes, upgrades | `references/06-delivery-and-operations.md` |
| Public C# contracts, error models, compatibility | `references/07-csharp-contracts-and-libraries.md` |
| Staged migration from older .NET | `references/08-modernizing-existing-dotnet.md` |
| Workers, brokers, delivery semantics, shutdown | `references/09-distributed-work-and-messaging.md` |
| Configuration, health, service lifecycle | `references/10-running-reliable-services.md` |
| HTTP API semantics, conditional requests, versioning | `references/11-web-api-design.md` |
| Query plans, provider behavior, EF Core diagnosis | `references/12-database-engineering.md` |
| Test seams, invariants, failure cases | `references/13-testing-strategy.md` |
| Experiment design, diagnostic tools | `references/14-profiling-and-benchmarking.md` |
| Streaming, buffers, slow consumers | `references/15-efficient-io-and-memory.md` |
| Toolchains, NuGet resolution, audit, provenance | `references/16-reproducible-builds-and-dependencies.md` |
| Text, numbers, money, time | `references/17-csharp-data-types-and-text.md` |
| Library versioning, NuGet assets, target frameworks | `references/18-library-api-evolution-and-packaging.md` |
| UI threading, desktop migration, native interop | `references/19-desktop-ui-and-interop.md` |
| Refactoring, code review, analyzers | `references/20-maintainable-code-and-tooling.md` |
| Idempotency, outbox and inbox, uncertain outcomes | `references/21-consistency-and-recovery.md` |
| HTTP clients, deadlines, retry budgets, fallbacks | `references/22-http-integration-and-resilience.md` |
| SLOs, traces, metrics, incidents | `references/23-slos-observability-and-incidents.md` |
| Rollouts, capacity, rollback | `references/24-deployment-rollouts-and-capacity.md` |
| Rendering, browser validation, client contracts | `references/25-web-ui-and-client-contracts.md` |
| Storage contracts, schema changes, backfills | `references/26-data-modeling-and-migrations.md` |
| Test infrastructure, isolation, CI feedback | `references/27-test-infrastructure-and-ci.md` |
| JIT, ReadyToRun, Native AOT, containers | `references/28-runtime-artifacts-and-containers.md` |
| Authorization, browser sessions, identity, secrets | `references/29-application-security.md` |
| One order service from request to release | `references/30-case-study-order-service.md` |
| Imports, exports, resumable batch jobs | `references/31-imports-exports-and-batch-processing.md` |
| SignalR, reconnection, fan-out | `references/32-realtime-notifications-and-collaboration.md` |
| CLI contracts, exit codes, machine-readable output | `references/33-command-line-tools-and-automation.md` |
| Caches, invalidation, read models | `references/34-caching-and-read-models.md` |
| Modular monoliths, boundaries, decision records | `references/35-architecture-evolution.md` |
| Worked application test scenarios | `references/36-application-testing-casebook.md` |
| Incident and recovery exercises | `references/37-operations-casebook.md` |
| Worked library and migration cases | `references/38-library-and-migration-casebook.md` |
| Unity Mono, IL2CPP and Burst, per-frame allocations | `references/39-csharp-in-unity-and-game-runtimes.md` |
