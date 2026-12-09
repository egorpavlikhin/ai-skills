# Testing .NET applications at the right boundary

[Back to the guide](index.md)

## Choose tests by the failure they need to catch

A 2025 commenter described spending more effort updating low-level tests than changing the application behavior they purported to protect. A 2024 Testcontainers discussion distinguished application behavior from implementation details while defending a role for unit tests. The useful question for a test is which failure it would detect. A pure discount calculation with twenty combinations belongs in a fast table-driven test. A duplicate order that depends on a unique index belongs in a relational integration test. A privilege check that depends on endpoint routing and claims belongs in a test of the real ASP.NET Core pipeline. Choose the cheapest boundary that includes the component responsible for the behavior. [HN on brittle low-level suites](https://news.ycombinator.com/item?id=43600169) · [HN on behaviors and implementation details](https://news.ycombinator.com/item?id=39535330)

For each bug fix, write or identify a test that would fail for the original bug. Prefer naming the outcome and condition, such as `DuplicateRequestReturnsExistingOrder`. Arrange only the domain facts the case needs. Assert a public return value, a state transition, or an externally meaningful effect. Interactions are appropriate where they constitute the contract, such as sending one fulfillment message or withholding a write from an unauthorized caller. If a test fails after moving identical logic to a different method, determine whether it protected an actual interaction contract or captured the previous implementation.

## Use controllable clocks and deterministic inputs

An April 2026 comment points to .NET's `TimeProvider` as a small seam that lets tests control time, including compatible asynchronous APIs. Inject it for code whose behavior depends on clocks. A test for a token expiry should be able to set and advance time, including at the exact boundary. Use `FakeTimeProvider` where supported and advance only after any timer or delay has been registered, so the event order remains deterministic. Use a named time zone for business dates with local cutoff rules. Use an explicit instant when measuring elapsed expiry. Keep the system clock as the production default in the composition root. [HN on TimeProvider](https://news.ycombinator.com/item?id=47836682) · [Microsoft TimeProvider overview](https://learn.microsoft.com/en-us/dotnet/standard/datetime/timeprovider-overview)

Use completion signals, explicit cancellation, or events to control ordering in asynchronous tests. Real sleeps can make a test pass on a quiet laptop and fail on a busy runner. A wall-clock deadline still makes sense as a bound on a hung test, and a useful failure message includes the state reached before it timed out. When testing retries, use a controlled dependency that fails the first allowed attempt and returns a distinguishable result on the next one. Verify both the output and the number of durable operations.

## Test relational behavior on the engine that owns it

Testcontainers, Compose, CI service containers, and centrally provisioned test databases are all ways to get access to the real database engine. The 2024 Testcontainers discussion captured meaningful disagreement over who should own the environment. Some teams want the fixture to start and stop the dependency, and others prefer an explicit shared infrastructure command. Choose whatever makes setup reproducible from a clean checkout and gives developers access to diagnostics when startup fails. A 2026 .NET discussion describes programmable orchestration for much the same developer-feedback goal. [HN on standardizing test dependencies](https://news.ycombinator.com/item?id=39533304) · [HN on external environment ownership](https://news.ycombinator.com/item?id=39534781) · [HN on programmable .NET orchestration](https://news.ycombinator.com/item?id=49332693)

For EF Core queries and writes, run important tests against the same database engine as production. An in-memory fake, SQLite, and PostgreSQL can apply different translation, constraints, comparison rules, SQL dialects, and transaction behavior. An EF test double can still be useful above persistence when you are testing an application decision such as refusing an over-limit order. Give the fake that narrow role. Run tests on the real engine for parameter mapping, collations, generated queries, concurrency, and migrations. Seed only the necessary data and prefer a real migration path for tests that promise schema fidelity. [Microsoft on choosing an EF Core testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy)

Balance isolation and startup time. A container shared by a test collection can start once and host separate databases or schemas. Reset state in a way that matches the behavior under test. Transaction rollback can be convenient when operations share its connection and scope. Multiple connections, independent commits, and outbox workers can require independent logical databases or an explicit state reset. Use image tags or digests the team can reproduce, wait on meaningful readiness, and capture container logs before cleanup. Avoid reusing a database state that another parallel test can mutate.

## Exercise the ASP.NET Core request pipeline

Use `WebApplicationFactory<TEntryPoint>` to start the real app with test configuration and send requests with its client. Replace genuine external boundaries that the test does not own, such as a third-party billing gateway. Keep routing, model binding, serialization, authorization policy, and error formatting real when those are the behaviors under test. Use a test authentication handler for most claim variations and a small separate suite for integration with the chosen identity setup if its particular behavior matters. In-memory hosting is a good fit for application behavior. Add a small published-artifact smoke test over a real socket for host binding, TLS or proxy behavior, static assets, and configuration shaping. [Microsoft on ASP.NET Core integration tests](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)

For a `POST /orders` endpoint, a focused suite can cover invalid input and an authenticated success path, then send an unauthorized request and verify that no order is written. Test a client with permission to create orders in one account attempting a different account. A concurrent duplicate test can assert that both calls refer to a single durable result and single outbox entry, according to the API's advertised semantics. A test for losing the response can issue a repeat using the same idempotency key and verify that recovery succeeds. This exercises why the mechanism exists.

## Build a suite people can run often

Keep fast unit and focused integration cases in normal CI. Put longer compatibility and system checks on a predictable cadence or deployment gate appropriate to their relevance. Measure suite time and intermittent failures. Keep fixture setup visible enough that developers can rerun a single case without reverse-engineering a shared base class. For snapshot tests, keep outputs small and stable, normalize nondeterministic fields, and review snapshot changes as contract changes. For generated tests, read the assertions as you would handwritten assertions. A test that calls the same production method to compute its expected result can pass through the defect it is meant to catch. [HN on generated test quality](https://news.ycombinator.com/item?id=47278770)

During review, try changing one condition or removing the critical behavior temporarily and see whether the test fails for the intended reason. A negative control is particularly useful for authorization, deduplication, and error recovery. For example, remove a claim from the request and expect denial, then restore it and expect success. The combined cases help distinguish policy enforcement from a broken route that always returns an error.

## Review a proposed test

- Identify the component that owns the behavior and include it in the test.
- Check that the test fails with the old behavior or a deliberately removed guarantee.
- Use controlled time and isolated state where order and retries matter.
- Verify that CI failures include useful dependency logs or commands to reproduce them.
- Keep the small set of system tests that exercise differences visible only after publishing and deployment.
