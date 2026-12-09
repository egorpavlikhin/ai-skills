# Runtime artifacts, Native AOT, and containers

[Back to the handbook](index.md)

## Start with the application contract and target environment

A November 2026 discussion shows developers disagreeing about .NET for cold-start-sensitive command-line and serverless workloads. A July 2026 commenter offered a concrete example of a small telemetry utility distributed as a native binary. A February 2026 project author described an embedded database dependency that impeded an AOT target. The three experiences point to a practical selection procedure. Write down startup needs, platform coverage, memory budgets, the compatibility surface, and who owns patches, then publish the variants you can realistically support. [HN on cold start and ecosystem fit](https://news.ycombinator.com/item?id=50445102) · [HN on a Native AOT telemetry utility](https://news.ycombinator.com/item?id=48930341) · [HN on a provider dependency and AOT](https://news.ycombinator.com/item?id=47076325)

The decision includes four independent dimensions. Which compilation approach does the artifact use? Which runtime is required at the destination? How many and what kinds of files does the application ship? What installation or orchestration environment launches it? Single-file, self-contained, Native AOT, and container are terms from different dimensions. The useful description of a release names all the decisions relevant to operating it. For example, a Linux ARM64, framework-dependent JIT service in a runtime image has a different patch path from a Linux ARM64, Native AOT CLI delivered in a tarball.

For a service expected to run for months, give weight to warm throughput, runtime diagnostics, compatibility, memory at changing load levels, and the ability to refresh runtime and operating system packages. For a CLI invoked thousands of times in pipelines, time to first output and installability can dominate. A serverless activation may include fetching a deployment image, scheduling, loading configuration, and establishing downstream connections. Separate those contributions before spending effort on code generation. A native compile can help only the phases it affects. For a desktop app, updater design, OS support, native dependencies, first launch, and user data durability deserve their own tests.

## Establish a baseline across publish modes

For a standard app, framework-dependent publishing can be a simple baseline. It uses an appropriate installed shared runtime. Self-contained JIT publishing bundles the runtime with the app. The runtime then ships on the application's rebuild schedule. Single-file publishing reduces the visible file set and can coexist with either framework-dependent or self-contained modes, with behavior governed by the target and bundle settings. ReadyToRun includes ahead-of-time generated portions while retaining the runtime's ability to JIT where needed. Native AOT produces an executable compiled to native code and has a stricter dynamically reachable-code model. [HN on self-contained publishing in practice](https://news.ycombinator.com/item?id=50457459) · [HN on differences in runtime bundling](https://news.ycombinator.com/item?id=47723617) · [Microsoft publishing overview](https://learn.microsoft.com/en-us/dotnet/core/deploying/)

These commands illustrate producing separate output directories on a supported Linux x64 build target. They assume the installed toolchain for the applicable publish variants. Keep the configuration isolated between publish runs and inspect the resulting outputs to confirm what the installed SDK produced. If the repository uses target-aware locked restore, align the corresponding restore settings with each chosen variant.

```text
dotnet publish src/ImportTool -c Release -r linux-x64 --self-contained false -o artifacts/fdd
dotnet publish src/ImportTool -c Release -r linux-x64 --self-contained true -o artifacts/scd
dotnet publish src/ImportTool -c Release -r linux-x64 --self-contained true -p:PublishReadyToRun=true -o artifacts/r2r
dotnet publish src/ImportTool -c Release -r linux-x64 -p:PublishAot=true -o artifacts/aot
```

Make a comparison grid from the actual outputs. Record compressed download size, uncompressed files or image size, native prerequisites, time to first result, second and subsequent calls, peak working set, and how to collect evidence from a crash. Verify startup on each supported target distribution and architecture. Determine whether the file interfaces used by the app behave as expected from a read-only installation path. The source project itself can have files and metadata that become inaccessible or take different forms after bundling, and the application must get resource paths through APIs whose publication semantics you understand. [Microsoft single-file publish considerations](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview)

## Treat AOT as a compatibility project

Native AOT is usually easiest where the app's reachable code and types are known at build time. Inventory methods that use reflection, runtime code generation, runtime-selected plugins, dynamically loaded assemblies, rich dependency injection conventions, and serialization that infers arbitrary runtime types. Evaluate the actual libraries, provider versions, and endpoints you ship. A simple Hello World publish says little about an app's bulk-import, authentication, hosted services, or rare error serialization. A December 2025 comment specifically names dynamic code and the trimmer as constraints. [HN on AOT and trimming constraints](https://news.ycombinator.com/item?id=46385042) · [Microsoft Native AOT limitations](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)

Use source-generated metadata or explicit registrations where suitable. Keep those registrations inspectable. A simple way to check them is to build contract tests that serialize and deserialize each public payload and each supported error and variant through the published app. Add at least one test for a path activated only by configuration, because default startup can leave dependencies untouched. Watch publish warnings and trace each significant warning to the dependency or call site that needs it. A suppression must document why the relevant runtime behavior remains safe with the selected artifact. If a library is owned by another team, coordinate the fix or choose a supported alternative mode.

The scope of a trim experiment differs from a compile experiment. A library compatible with trimming may still require dynamic code unavailable for an AOT target. A library with AOT-friendly core methods may have optional features that activate dynamically. Feature evaluation belongs at the application level as well as in reusable library analyzers. Introduce strategies in stages if they address different needs. For example, explicitly document JSON paths and trim requirements before evaluating the AOT compile, then test each variant separately. This makes failures easier to trace than switching compilation, container base, serializer, and provider in one release.

Keep legitimate extensibility where the product calls for it. A tool that customers extend with third-party binary plugins may need a dynamic runtime. A bounded function that supports a closed set of operations can often use explicit registration. A third design can isolate dynamic extensions in a separate process with a versioned interface, which comes with operations and compatibility costs. Choose based on customer workflows and a profile of the running artifact. Avoid losing a supported product behavior solely to obtain a benchmark improvement.

## Investigate container images as files and processes

A .NET 10 thread mentions publishing OCI images directly through the SDK. That route can be convenient where it expresses the intended image clearly. A Dockerfile or another build recipe can fit when the app needs additional OS packages, customized layering, a nonstandard build stage, or operating system integration. Inspect the final image rather than relying on how the configuration appears. Verify runtime user, writable paths, entrypoint, effective working directory, architecture, and installed support files. [HN on SDK OCI publishing](https://news.ycombinator.com/item?id=45903133) · [Microsoft SDK container publishing](https://learn.microsoft.com/en-us/dotnet/core/containers/sdk-publish)

For framework-dependent ASP.NET Core deployments, choose a compatible runtime image with the shared framework. Self-contained and AOT apps may need a smaller base that still includes native requirements appropriate to your target. Check availability of time zone data, certificates, globalization support, and native codecs or libraries the app uses. Distinguish glibc and musl when selecting Linux targets. Verify culture-sensitive operations with a representative locale and time zone, especially if opting into invariant globalization or a minimal image. Confirm date parsing and regional comparisons in the actual artifact, not solely on the developer system. [Microsoft .NET container image guidance](https://learn.microsoft.com/en-us/dotnet/core/docker/container-images)

Set the app's environment contract explicitly. Verify listen addresses and the container port, proxy assumptions, temporary storage, certificate access, and secrets mounting with the orchestrator settings. Test signal delivery and timeout behavior using the real entrypoint. A wrapper that starts the app should deliver the shutdown signal in a way that allows the host to finish draining. Confirm the container launches using the same user and root filesystem mode in both smoke tests and production. Build-time privilege and runtime privilege can have separate legitimate needs.

Make a concrete base image refresh process. Digests allow a build or deployment to refer to exactly what was verified. Versioned tags can be used to discover updates, then resolve a target digest and test the resulting image. A periodic rebuild that refreshes base layers is valuable even with no source changes. For self-contained and Native AOT outputs, also rebuild against the patched SDK or runtime pack because updating the base image alone does not change the runtime bundled with the application. [HN on who ships a runtime patch](https://news.ycombinator.com/item?id=43645866)

## Run compatibility experiments across the actual matrix

For an international invoice tool, run a harness on sample organizations whose formatting and business dates differ from the host settings. Include sensitive behaviors such as decimal rendering, line breaks, daylight-saving transitions, and file names with non-ASCII characters. Use a deterministic fixture and compare content semantically when generated PDFs or images include variation from font rasterization or metadata. A 2026 HN author described how headless browser size, cold start, and deployment platform shaped the PDF library choice. On the target platform, inspect the actual font availability and output, and determine whether missing fonts or reduced locale data introduce bad results. [HN on packaging a document renderer](https://news.ycombinator.com/item?id=49465380)

For an API, compare normal startup, malformed requests, common authenticated writes, a serialization failure, health probes, and shutdown under one in-flight operation. Run all of these against the published variant, on the actual distribution and CPU that will handle traffic. Where multiple endpoints share an error contract, one deliberately failed operation can surface missing generated metadata. Confirm error logs and traces preserve the information operators need. Review size and CPU numbers only after the tests have established that each variant runs the same contract.

For a CLI, test the normal output, empty input, piping large input, no writable working directory, noninteractive behavior, and termination during a file write. Installation may deliver just an executable or a small package with associated files. Use a clean filesystem to reproduce how users install it. Define what error and exit status indicate that the environment is incompatible. If a single file needs extraction or native resources, test where that happens with the user privileges granted in production and see what is left behind after abnormal termination.

For a worker designed to never run on unapproved architectures, validate architecture selection in the publishing pipeline. For a multi-platform image, inspect the manifest and deploy representative target images. The application can be architecture-independent while a native transitive dependency is only available for one CPU. Include that native module in a meaningful smoke test. A service that starts but cannot invoke the module may pass its startup probe and fail every one of the calls that justified the image.

## Investigate a packaging regression without mixing hypotheses

Suppose a trimmed self-contained Linux artifact fails when a scheduled job decodes a particular payload. The same fixture works when run from the SDK workspace. Capture the actual artifact and configuration, then reproduce with that artifact outside the delivery pipeline. Compare framework-dependent and self-contained JIT with trimming disabled, and a trimmed variant with all other inputs fixed. Check whether the failure correlates with a skipped assembly, reflection lookup, serializer contract, native dependency, or changed environment path. Use the smallest variant that reproduces the behavior to inspect warnings and runtime evidence.

The solution may be a dependency upgrade, explicit metadata, a compatibility configuration, or a decision to retain an alternate publish mode. Verify whether one changed dependency both raises the warning and supplies the feature the fault involves, using a test of the published artifact and the real call path. Keep the compatibility case in CI if it represents a supported product path. Publish the exact output that passed it. A source-level unit test is useful for algorithm behavior, while an artifact-level regression test exercises the loader and deployment model involved in this incident.

## Select a mode with an explicit rationale

| Situation | Baseline worth testing | Evidence for moving further |
| --- | --- | --- |
| Long-running ASP.NET Core service with managed images | Framework-dependent publish, supported runtime image | Memory or startup benefit measured under real service conditions, with compatible libraries |
| Utility for hosts without shared runtime management | Self-contained JIT | User suffers from install size or cold latency, and the AOT build passes consumer scenarios |
| Small command run thousands of times per pipeline | Self-contained or Native AOT comparison | Time to useful output and successful exits improve at actual invocation mix |
| Dynamic or customer extension host | JIT variant with explicit plugin versioning and isolation | Requirement changes enough to use a closed model or an external extension process |
| Image sensitive to network transfer or cold platform activation | Compare image sizes, startup, and operating system prerequisites | End-to-end improvement survives the same scheduling and network conditions |

## Review the artifact with the people who operate it

- Record target runtime, architecture, native requirements, and patch ownership.
- Capture startup, warm behavior, memory, and actual file or image size for each relevant mode.
- Verify rare compatibility cases, active error contracts, and runtime permissions on the published artifact.
- Rehearse a runtime patch and an operating system patch and verify the resulting artifact identifies both.
- Keep a known working alternative publish mode until the team can operate and diagnose the replacement.
