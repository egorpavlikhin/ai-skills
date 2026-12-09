# Reproducible builds and NuGet dependencies

[Back to the handbook](index.md)

## Trace a build from source to a published artifact

Two HN comments in 2026 capture a useful distinction in .NET build work. One commenter found it unclear when to use the `dotnet`, MSBuild, and older NuGet command-line entry points. Another pointed to `global.json` for aligning SDK selection. The team can resolve much of that ambiguity by publishing one supported path from a clean checkout and naming the exceptional projects that really do need a different toolchain. Modern SDK-style builds can normally use `dotnet build`, `dotnet test`, and `dotnet publish`. Underneath, the SDK uses MSBuild. Legacy projects can have explicit requirements for Windows tooling or older project formats. [HN on conflicting build entry points](https://news.ycombinator.com/item?id=46937759) · [HN on toolchain selection](https://news.ycombinator.com/item?id=47024006)

Document the inputs that change a deployable result. Those commonly include project and shared props files, the SDK and workloads, target frameworks, runtime identifiers, package content and sources, configuration, source generators, native libraries, and files copied at publish time. Document the exact source revision that was built and what the pipeline produced. If a generated file is essential to a deployable artifact, make generation a real build dependency or explicitly commit and verify the generated file. A file invisible to both source control and the build graph is a reproducibility problem.

Separate these ideas during an audit. Pinning package resolution makes restores repeatable. Recording all build inputs makes it easier to re-create a build. Producing byte-for-byte identical images is a higher requirement that needs a controlled SDK and environment, stable build metadata, and an artifact comparison. Promoting the same published artifact through environments by digest is valuable even when a separately repeated build would include different metadata. State which of those guarantees your release process provides and test that claim.

Use matching inputs throughout restore, test, and publish. If the intended deployment targets Linux ARM64 with self-contained publishing, the restore for that publish needs the relevant platform and properties. A solution restore for unit tests on a Windows developer machine is useful and serves a different target. For native libraries and app hosts, record the relevant platform and architecture at build and at runtime. Check native ownership, library load behavior, and the exact content of the published directory before declaring compatibility. Use the support and patch policy described in the [delivery chapter](06-delivery-and-operations.md) to keep the pinned SDK current.

## Put repository policy where the build can see it

A 2025 discussion on enforcing .NET standards identified MSBuild configuration as powerful and easy to underestimate. Shared `Directory.Build.props` can make common defaults visible, including nullable annotations, analyzer settings, and package restore options. A narrowly scoped `Directory.Build.targets` can enforce a build check or attach a common operation at the appropriate stage. Understand the import order and conditions before adding a property. Verify whether it is evaluated early in the project or later after the SDK has added its defaults. [HN on centralizing build settings](https://news.ycombinator.com/item?id=44801187) · [Microsoft on repository-wide MSBuild settings](https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-by-directory)

When a developer says a project behaves differently in a branch or nested directory, inspect the effective project rather than immediately adding a compensating property. Search for nested `Directory.Build.props`, target-specific conditions, and environment-supplied values. Use a diagnostic build log or preprocessed project when needed. Preserve build log privacy. Logs can contain command arguments, filesystem paths, and property values. Publish only the necessary extracts to issue reports. If a condition reflects a real requirement, name it in a property or a comment close to the declaration and cover it in a concrete example.

For library multi-targeting, specify why each target exists. A package exposing the same API to two platform versions may compile different implementation files under conditions. Verify metadata, compile assets, runtime assets, and source compatibility on representative consumer projects. A package can build and still ship the wrong asset for one target. Use a fresh consumer that installs the actual packed artifact to catch accidental dependencies on sibling source projects. Build and pack from a clean tree to find paths where a previously generated file masked a missing dependency.

Avoid coupling core product work to an unnecessary global build dependency. A package that injects analyzers or MSBuild targets can be appropriate if it centralizes concrete policy across repositories. Understand when its targets run, whether they touch the network, and whether they execute during design-time builds. A standard check that blocks every developer build on intermittent remote state carries a different operational cost than a centrally curated analyzer distribution. Relate any custom complexity to a repeated failure you can point to.

## Make package ownership and source selection explicit

The November 2026 package-ecosystem discussion describes the effect of commercial transitions on previously routine upgrades. An August 2026 project author weighed library size, native dependencies, startup, and license while choosing a deployment path for PDF generation. These experiences show why a dependency evaluation should track more than the package's API ergonomics. Review compatibility, upstream maintenance, license for the specific version and use case, transitive dependencies, platform dependencies, and the migration cost if the next major version is unsuitable. [HN on license and support changes](https://news.ycombinator.com/item?id=50451843) · [HN on dependency constraints for deployment](https://news.ycombinator.com/item?id=49465380)

Use a repository `NuGet.Config` when a solution depends on a known combination of sources. Clear inherited entries where necessary and list the repositories you intend to use. Public and private feeds can contain similarly named packages. Source mapping allows the team to state where each approved package family resolves. Apply mapping to transitive dependencies as well and test with a clean package cache, because already restored content can hide configuration mistakes. Authenticate through the supported noninteractive mechanism for the pipeline. Keep credentials out of the repository, process arguments where possible, and logs. [Microsoft on source mapping and package security](https://learn.microsoft.com/en-us/nuget/concepts/security-best-practices)

The following fragment illustrates source mapping in a repository that has deliberately chosen its internal prefix and allows public fallback for other packages. Use your own approved endpoints and naming policy. For sensitive proprietary package names or installations with stricter requirements, prefer explicit mapping within the repository's approved policy. Test the configuration before replacing a working feed setup.

```xml
<configuration>
  <packageSources>
    <clear />
    <add key="company" value="https://packages.example.com/v3/index.json" />
    <add key="public" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="company">
      <package pattern="ExampleCompany.*" />
    </packageSource>
    <packageSource key="public">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

Audit tooling and downloading packages are distinct functions. A company can restore from an approved repository and separately retrieve vulnerability advisory metadata through an approved audit source. Know the audit default for your target framework. Projects that target .NET 10 or later audit transitive packages by default, because `NuGetAuditMode` defaults to `all`. Projects that target .NET 9 or earlier audit only direct packages unless you set the mode. The real decision is whether NU1901 to NU1904 warnings fail the build. [Microsoft on the .NET 10 audit default](https://learn.microsoft.com/en-us/dotnet/core/compatibility/sdk/10.0/nugetaudit-transitive-packages) Decide what happens when the advisory feed times out or cannot be reached. Different environments may need a scheduled report, an approved mirror, or a release gate. A green check that silently omitted advisory data leaves a gap in understanding. A blocking policy that fires on knowledge it cannot obtain can stall unrelated work. Make the chosen policy visible and regularly confirm its telemetry. [Microsoft on configuring NuGet Audit](https://learn.microsoft.com/en-us/nuget/concepts/auditing-packages)

Keep signing and transport validation intact. A 2026 developer reported certificate revocation checks that hung in one Linux build environment. Treat the report as a diagnostic lead about egress, trusted roots, clock, and endpoint availability. Use approved build network routes, trust policy, and documented troubleshooting. If infrastructure separates networked verification from hermetic builds, design the boundary so cached artifacts keep independently verified provenance. An unreviewed weakening of safety checks can hide the same failures the release process is meant to catch. [HN on certificate checks in a Linux build](https://news.ycombinator.com/item?id=47883579)

## Know what the lock file guarantees

Use central version declarations when a set of projects intentionally share versions. Use a lock file for the closure you intend to restore for a deployable application. They solve different change-management needs. Central version declarations reduce repetitive decisions and make upgrades reviewable. A lock file records what dependency resolution actually selected, including transitive packages and content hashes. A transitive package can change because a top-level package changed its constraints even when no project directly names the transitive package. Include the resulting graph change in the review. [Microsoft on PackageReference lock files](https://learn.microsoft.com/en-us/nuget/consume-packages/package-references-in-project-files) · [Microsoft on dependency resolution rules](https://learn.microsoft.com/en-us/nuget/concepts/dependency-resolution)

Verify locked restore in CI from a fresh workspace with the expected SDK, architecture, properties, target frameworks, and runtime identifier. If locking fails, decide whether the project inputs changed on purpose. An intended package update should produce a reviewed lock-file diff. A mismatch that appears only in CI can point to a changed SDK, target framework, runtime-specific restore property, or feed configuration. Compare the effective inputs and lock-file target groups before regenerating it. Package parsing and resolution are reproducible only for inputs actually governed by the contract. [Microsoft on lock file inconsistencies](https://learn.microsoft.com/en-us/nuget/reference/errors-and-warnings/nu1004)

An application lock file governs that application's restore. A reusable package consumer will resolve a graph for its own projects. Testing a library with a locked development setup is useful. Compatibility claims still require checks against the package graph and frameworks actual consumers use. When triaging a version issue, obtain the app's graph instead of relying on the package author's restore. Inspect asset selection where one runtime behaves differently. A native dependency can come from a runtime-specific group even when the managed assembly version is the same.

## Review an update by blast radius

A practical review begins with why the package is changing. A runtime compatibility fix, a security advisory, a license shift, a new feature, and routine maintenance deserve different scoping and tests. Find the top-level dependency that brought in the altered package. If a transitive component is impacted, decide whether updating the owning direct dependency preserves supported version relationships. Keep emergency pins documented with an expiry or removal condition. If the fix lands in the owning package later, re-evaluate whether the temporary direct reference still belongs in the project.

Look for build assets, analyzers, and generators as well as runtime APIs. Dependencies can affect code generated at compile time, content emitted at publish time, or build performance without changing the application call sites. Compare generated contracts or artifacts when those are the features being updated. A 2026 tool author described loading solutions through MSBuild to understand C# projects semantically. That experience highlights how much behavior can reside outside the individual source file and why a dependency update can change the evaluated project. [HN on semantic project inspection through MSBuild](https://news.ycombinator.com/item?id=48928000)

Run the minimal suite that demonstrates the upgraded behavior plus the relevant deployment smoke test. An HTTP client library update may affect redirects, proxy, token refresh, or resilience behavior. A serialization package update can change public wire contracts. An ORM provider update can change SQL translation or migration output. A mocking framework change belongs in test tooling verification, and an analyzer version can change diagnostics across many projects. Expanding changes based on blast radius keeps review manageable when an urgent fix intersects ongoing feature work.

## Work through a broken restore systematically

Start from the earliest definitive error. Distinguish failure to locate a package version, a locked graph mismatch, a feed authentication failure, an advisory warning, a TLS problem, and an unexpected platform dependency. Record the SDK selected and the path from which the restore ran. Check effective source mapping, the configured package path, and whether cache use differs between the machine with the failure and one where it succeeds. Quote the exact package name, version, and target group in the incident notes. Do not add another source simply because its result appears first in a browser search.

Suppose a new `linux-arm64` publish fails a locked restore while the existing Linux x64 build and Windows tests pass. Compare the project and publish properties with the committed lock groups. Check the provider documentation for the expected native assets. If enabling the new platform was deliberate, restore for the supported target under the chosen settings, review the new lock content, and run at least a minimal published smoke test on ARM64. If the platform came from an accidental runner change, fix that decision directly. Adding a platform to the lock file without acknowledging it can create a support promise no one intended.

Suppose a security advisory names a transitive package but the package's use is through a format reader used only in offline import. Find the exact version and where the reader runs. Determine what real inputs and privileges reach it, follow the supported upgrade path, and document any interim boundary controls and review date. Produce a fresh artifact and verify the deployment supplies that exact artifact. Validate the result from the deployed inventory. Updating a source declaration without deploying its derived artifact does not complete the remediation.

## Make release evidence usable later

A release record helps answer four distinct questions quickly. Which source produced this deployment? Which dependency versions does the artifact contain? Which configuration and runtime are active? What did verification exercise? Capture the commit and artifact digest, package and OS component inventory if produced, SDK and publish target, and the test stage result. Retain release metadata in a place on-call engineers can query without downloading the entire repository. Keep sensitive variables out of the evidence. Record the deployment that first carried a serious dependency fix so later investigations can bound affected environments.

If you expect reproducible builds, occasionally run two clean builds against the same approved inputs and compare outputs. Start with the relevant artifacts, then identify mismatches such as debug paths, file timestamps, generated version metadata, compression ordering, or base image selection. Choose whether such differences matter to governance or debugging. A repository that makes its claims explicit can handle legitimate sources of nondeterminism without implying guarantees it never tested.

### Release verification walkthrough

| Check | What to inspect | Failure response |
| --- | --- | --- |
| Approach to restore | SDK selection, configuration, package-source mapping, and target-aware lock | Reproduce from a clean cache before changing resolution settings |
| Package update | Direct and transitive diff, reason for transition, licensing and runtime assets | Narrow the change or record a deliberate migration plan |
| Published output | File contents, executable dependencies, native target and image identity | Smoke-test on the intended architecture and restore matching inputs |
| Deployment | Exact artifact identity, startup verification and active runtime | Roll back or promote the verified build under the runtime's actual patch model |
| Audit record | Dependency inventory, reviewed exceptions and advisory data availability | Fix the audit input or commit a scoped, time-bounded remediation plan |

## Review a build change

- Trace the change from evaluated project and restored graph to actual published files.
- Validate relevant targets from a fresh checkout and clean package cache.
- Confirm private package source mapping and credential ownership.
- Check transitive dependencies, build tasks, generators, and native assets in the release diff.
- Preserve the dependency inventory and artifact identity through deployment.
