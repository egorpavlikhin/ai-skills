# Library API evolution and NuGet packaging

[Back to the handbook](index.md)

A package release changes an artifact that consumers independently restore, compile against, and deploy. Each of those stages can fail differently. This chapter follows an illustrative document parser whose current version supports both an older consumer and a newer service. It includes a public interface used by another team, a native package asset used by an optional codec, and sample clients that are deployed outside the repository. The sequence works for an internal feed or a public package whose consumers cannot upgrade in lockstep.

## See the library through a consumer's release process

A March 2026 commenter wanted to know maintenance state and transitive dependency costs before adopting a package. Another November 2026 discussion raised concerns about licensing changes to widely used .NET dependencies. The corresponding obligation for publishers is to expose the maintenance, dependency, and support implications of a release where adopters can see them. Publish a target and support matrix, exact licenses, a changelog linked to changes, and a dependency explanation for significant new requirements. Record what a consumer must install, what libraries execute in their process, and what version of your API the examples cover. [HN on evaluating NuGet packages](https://news.ycombinator.com/item?id=47198029) · [HN on ecosystem dependency changes](https://news.ycombinator.com/item?id=50451843)

Decide who considers the package a low-level dependency. The document parser may be convenient to drop into one service, yet its role becomes different when several third-party libraries pin or constrain compatible versions. Those libraries and the service share a dependency resolution graph. A package update that forces all those authors to release a new version imposes coordination costs well beyond its size. Give optional codecs, host integration, templates and analyzers their own package when that reliably keeps dependencies and support obligations independent. The separation is worth maintaining when consumers use different subsets and the public seam is stable.

Use one deliberate language for requirements. A target framework tells consumers what API surface an asset is built against. A runtime identifier selects platform and architecture assets, where applicable. Native AOT, single-file publishing and trimming are distinct deployment modes that each add compatibility requirements. A package can support `net10.0` while a dynamic plugin still requires JIT execution. A Windows-targeted project can use native dependencies that require x64 regardless of the breadth of the managed target. Describe such distinctions in a small support table and test every row you claim to cover. [Microsoft cross-platform targeting](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting)

## Maintain contracts at source, binary, and behavior levels

A 2026 commenter who had to diagnose an internal runtime-only break provides a reason to test all three levels. Source compatibility asks whether consumer code recompiles and keeps selecting the intended overload. Binary compatibility asks whether an existing assembly can still find all the types and member signatures it was compiled against. Behavioral compatibility asks whether successful calls return the same meaningful results and whether failures, retry decisions, output format, and side effects still follow the documented contract. A test of only one level leaves two families of failures undetected. [HN on a runtime failure despite a build](https://news.ycombinator.com/item?id=50451890) · [Microsoft on library breaking changes](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes)

Suppose the parser evolves from `Parse(string path)` to `Parse(string path, bool preserveComments = false)`. Existing source can usually compile without supplying the optional argument. The old consumer assembly still calls a one-parameter method. Keep the original overload and forward it to the new implementation with the behavior the old method promised. If you later change the optional default, existing client assemblies may still pass the old default because the compiler embeds it at the call site. Prefer overloads that forward stable defaults when support for already compiled consumers matters.

Named arguments affect source compatibility. A parameter named `path` can appear in a consumer's invocation even though its name is separate from typical binary signature matching. Changing that parameter to `fileName` can break recompilation. Adding an overload that introduces a more specific choice or an ambiguity for `null`, an untyped lambda, or a method group can change calls without removing anything. Extend the API with a clearly named method or options type when common existing invocations would otherwise shift meaning. Compile consumer samples that deliberately exercise named calls, type inference, optional parameters, and overloads.

Fake package upgrades fail in subtle ways when the public surface encodes data. Public constants can be inlined into compiled consumers. A record primary constructor may influence deconstruction, equality, and serialization. A refactor that changes only the underlying representation might alter equality or relative order that callers use in a cache or message. Assembly metadata checks cannot prove a comparer remains ordinal or that parsing still rejects an unsupported time format. Retain contract fixtures and compare their outputs across the actual versions. [Microsoft rules for compatibility](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

## Choose a compatible path for a new requirement

When adding a parsing option, start with a transition shape that retains old behavior.

```csharp
public sealed class DocumentParser
{
    public Document Parse(string path) =>
        Parse(path, new ParserOptions());

    public Document Parse(string path, ParserOptions options)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(path);
        ArgumentNullException.ThrowIfNull(options);
        // Delegate to the implementation with its documented defaults.
        return ReadDocument(path, options);
    }
}

public sealed class ParserOptions
{
    public bool PreserveComments { get; init; }
}
```

Here the existing one-argument method survives and opts into a fresh options instance with preserved defaults. The example assumes the sample target exposes the guards used. For an older target, keep equivalent validation in a private compatibility helper. If future settings depend on one another, validate them together before I/O. As sets of options grow, group those with a common purpose. A generic dictionary can defer design and turn unknown keys into silent behavioral errors. An immutable options value can be processed by the library and reused safely. Bind to configuration when appropriate at the application boundary and pass a validated snapshot into the package.

When changing an interface that a consumer implements, retaining old call overloads alone is insufficient. Consider a new capability interface for consumers who can expose it. The original package can check for the optional capability and follow a documented path if it is missing. Default interface implementations can help where the supported runtimes and consumer languages allow them. They still need careful behavioral review and may not cover older targets. Add a separate sample consumer that implements the old interface and run it against the new package without rebuilding. Use a distinct adapter when the two contracts represent meaningfully different operations rather than two ways to supply an optional value.

Consider a parser that used to accept repeated section headers and takes the last value. A new spec calls for rejecting repeats. A single SDK update that throws in thousands of pre-existing inputs can cause outages, including for consumers who viewed older permissive behavior as a feature. Add opt-in strict validation and provide diagnostics that let maintainers inventory affected inputs. If a future major release makes strict validation the default, document the replacement option and why the default changed. For a serious correctness fix that requires immediate behavior changes, describe impact and the exact affected cases. The action should follow a clear contract and measured rollback needs.

## Build validation around an immutable baseline

An effective release gate compares the current package to the published version it claims to replace. Enable package validation for SDK-style projects where it suits the release process. Configure the baseline published version and make it reachable in CI from a known feed or package cache. API compatibility tooling can check member shapes between compatible target assets and an older release. A baseline suppresses intentional differences when required. Keep each exemption attributable to a reviewed decision with public migration guidance where appropriate. [Microsoft API compatibility tooling](https://learn.microsoft.com/en-us/dotnet/fundamentals/apicompat/overview) · [Microsoft package validation](https://learn.microsoft.com/en-us/dotnet/fundamentals/apicompat/package-validation/overview)

```xml
<PropertyGroup>
  <EnablePackageValidation>true</EnablePackageValidation>
  <PackageValidationBaselineVersion>2.7.3</PackageValidationBaselineVersion>
</PropertyGroup>
```

Preserve an independently built binary consumer and source consumer in the test plan. The binary consumer should actually use the previous API, including extension methods, optional arguments, and a consumer implementation of an extension contract. Run it in an environment that resolves the candidate assembly in the same way the product would. A runtime dependency manifest can continue resolving the old package if the harness is set up loosely. Validate the loaded library version in the harness. The source consumer restores the new package and recompiles, including nullable diagnostics and relevant analyzer settings where they are part of the supported experience.

Give behavioral compatibility its own test fixtures. Take the same malformed inputs, files, culture configuration and time formats to both versions. Compare interpreted values, classes of expected exceptions, serialized results and resource lifetimes. Stabilize incidental volatile fields such as timestamps and path roots in golden files. Keep independent fixtures for documented technical distinctions. For example, a native-enabled consumer may enter a different code path even though its public method returns the same DTO.

When multiple target assets are included, inspect the exact package contents. Similar type names across targets can become different APIs under conditional compilation. Compare public surface, feature gating and documented exceptions. Maybe the modern target uses a source generator and the older target reflection. Either path should produce a documented result for a known input, or the difference should be an explicit capability and test. If unused target support leads to patches nobody exercises, retire it through a visible release decision. A single maintained target can be more credible than a wide nominal matrix with no smoke tests.

## Test restore, load, and deployment as separate operations

The HN discussion of a native-compatible document store described a dependency that blocked the author's intended deployment mode. Elsewhere, a builder of an HTML-to-PDF library described avoiding a large headless browser and native dependency set because of serverless footprint. These are valuable examples of evaluating the package in its real host. A development process may have files and runtimes installed that the application artifact will not contain. Use a clean consumer build and a minimal deployment target. Publish and execute the path that exercises each important asset. [HN on a library whose dependency blocked AOT](https://news.ycombinator.com/item?id=47076325) · [HN on deployment constraints shaping a PDF library](https://news.ycombinator.com/item?id=49465380)

During restore, assert the selected version and the target asset group. Review dependency versions and conditional references, such as a separate adapter needed only for the older framework. During compilation, exercise resource discovery, generated types, language-version requirements, and custom restores with the same package sources used by a downstream team. During execution, check the loaded assembly location and native codec availability on supported architectures. For publish modes that trim code, exercise reflection-driven registrations and serialized types explicitly. Package declarations can enable diagnostics, and only running the published application proves all reachable behavior is present.

An independently restored smoke app can target the newest supported framework and the oldest one still in use. Build it with a temporary local package feed containing the exact release candidate. Use a clean package cache or unique version so a test cannot accidentally restore an old artifact of the same name. Confirm the artifact's identity and hash. Run a real parse with a sample containing a commented section, an alternate encoding the package explicitly supports, a malformed line, and a compressed payload for the platform-specific codec. Use at least one artifact that was assembled outside the package's own test project to catch missing runtime assets.

Inspect the package by opening the archive. Managed libraries, reference assemblies, native binaries, build targets, analyzer assets, resources and package metadata occupy different roles. Consumers can accidentally inherit analyzer or build assets that were only needed to compile the library. Scope dependencies and asset flow intentionally. A package that imports a .targets file participates in consumer builds and can affect CI even if application code never calls its API. Use it only when the integration requires build action and validate interactions with common toolchain settings. In the release notes, tell maintainers how they can opt out of optional behavior.

## Design plugin boundaries for actual loading behavior

A June 2026 HN discussion described surprise at the assembly resolution machinery needed by a tool reading metadata. The author's particular suggestions need independent verification, but the general lesson is sound. A plugin API can appear simple at source and still involve path, version, host, and type-identity issues when loaded. If plugins are required, put their stable contracts into a small shared assembly, define supported load behavior and version negotiation, and test representative plugins in the actual application. Distinguish inspecting an assembly's metadata from executing its code. [HN on assembly resolution complexity](https://news.ycombinator.com/item?id=48371106) · [Microsoft tutorial on plugin support](https://learn.microsoft.com/en-us/dotnet/core/tutorials/creating-app-with-plugin-support)

If a plugin needs private package versions, consider a dedicated `AssemblyLoadContext` with explicit resolution. Keep the contract shared so the plugin and host identify the same interface type. Loading two copies of the interface assembly into different contexts can leave nominally identical names that cannot be cast to one another. For unloading, ensure the host releases references, delegates, event subscriptions and active threads that can keep the context alive. Test unload with an actual plugin lifecycle path and inspect lingering references when it fails. For trust isolation or crash containment, use a separately controlled process. Assembly load contexts organize dependencies. They do not create a security boundary for untrusted code. [Microsoft on AssemblyLoadContext](https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/understanding-assemblyloadcontext)

Avoid introducing a plugin system for an extension that one app can select through configuration and ordinary dependency injection. If applications genuinely need external plugins, publish a versioned manifest with the plugin contract version, entry point, required environment, and health behavior. Let the host diagnose incompatible versions before it invokes arbitrary plugin methods. Provide a sample plugin built against the package, show a known validation failure, and document how operators disable a failed optional component. Consider compatibility for plugin dependencies independently of the host's managed library.

## Publish artifacts that support incident response

Use a consistent policy for package, assembly and informational versions. NuGet version tells package consumers what they are installing. Informational version can carry source revision information useful in crash reports and telemetry. The assembly version participates in assembly identity scenarios and requires particular care for callers compiled against earlier versions. Document which value a support engineer should obtain first. Keep artifact identity immutable once distributed. If a candidate is wrong, publish a new corrected version and mark the affected version as appropriate. Reusing a version with changed contents makes dependable diagnosis and caching impractical. [Microsoft NuGet versioning](https://learn.microsoft.com/en-us/nuget/concepts/package-versioning) · [Microsoft versioning guidance for libraries](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/versioning)

Produce symbols and source revision metadata where your package support model permits it. Source Link allows a compatible debugger to identify matching source for released binaries when the content is accessible. For private packages, verify that the intended organizational identities can fetch the source and symbols. For public packages, inspect archive contents for paths and generated artifacts the publisher did not intend to expose. Sample stack-trace resolution against a release candidate. A working local debug experience can hide publication errors because source files already exist on the developer's machine. [Microsoft Source Link guidance](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/sourcelink) · [NuGet symbol packages](https://learn.microsoft.com/en-us/nuget/create-packages/symbol-packages-snupkg)

Track changelog quality by actions a consumer can take. Report changed defaults and affected inputs, introduced dependencies and runtimes, changes to licensing or support, and any new host configuration. Give one copyable example for adopting a new contract. Document where a consumer can report a compatibility problem with a minimal fixture and the actual package version. Select a prerelease label when ecosystem validation is needed before a formal compatibility promise. Acknowledge the source and baseline version for test results.

## Example release rehearsal for the parser

First publish a prerelease with the new parsing option and fallback. Restore a consumer that uses named arguments on the old invocation and confirm it recompiles against the candidate. Run a second consumer already compiled against the published release and check that its calls reach the expected assembly. Replay old files. Compare parsed content, the state of the input stream after disposal, and any warnings the product uses to classify unsupported inputs. Exercise the feature in a fresh consumer where `PreserveComments` is deliberately enabled.

Inspect target-specific assets from the packed candidate and run the codec on the actual supported environments. Update the changelog with the tested hosting matrix and sample usage. Confirm that the package's asset, dependencies, license and source link match what the release record states. If the pre-release must be withdrawn, record which exact version is affected and whether existing stable releases are impacted. Before shipping, gather one producer-facing package hash and one independent restore report from a consumer repository. They make it practical to distinguish package publication problems from application-level incompatibilities.

## Verify transitive upgrade scenarios before assigning blame

A common production report says the package works by itself and breaks when combined with another integration. Look at the resolved graph from the consumer project. Restore can select an asset or version different from the maintainer's isolated project. A group of compatible ranges can choose a version that compiles against one assembly while another dependency looser in its declaration was tested against an older version. A Native AOT deployment may take a different path again if an optional package uses runtime code generation. Solve the actual graph issue instead of relying on an unrelated direct package pin in the library itself.

Make a tiny host that references the exact versions a downstream project uses. Record the runtime identifier, package sources, resolved compile and runtime asset groups, and whether lock files or centrally managed versions influence the selection. Execute the operation that crosses libraries. A compile error can identify a missing type or package. A load error requires checking where the runtime actually finds the assembly and native assets. A semantic mismatch can require running both expected behaviors with the same input. Keeping the reproducer small enough to share internally lets maintainers compare results across platforms. [HN on what a consumer wants to know about transitive dependencies](https://news.ycombinator.com/item?id=47198029)

For example, two libraries each accept a particular parser version range. The application directly upgrades the parser to resolve a documented issue. One library uses an old opt-in converter that still exists but now receives a default policy which changes its output. It needs a targeted behavioral test and a documented compatibility fix, rather than an unexplained pin in the application. The app should temporarily use the supported version range or update the adapter, depending on whether that version still meets its support and patch obligations. Record which team owns the compatibility gap and which version is verified to resolve it.

When both dependency chains truly require incompatible versions, assess whether one can update or remove the problematic edge, whether the package offers a compatible adapter, or whether a separate process is justified. Isolated assembly loading can help some plugin designs, but passing a type across those contexts can reintroduce a shared-identity conflict. Prefer one obvious compatibility path before adding multiple load contexts. Document why the chosen path works with both dependencies and rerun the combined reproduction after publication. The package release is complete when the desired consumer can restore, execute, and diagnose the application under the agreed versions.

## Release review worksheet

- State the consumer's supported compilation, runtime, architecture and deployment matrix.
- Check source changes to overload resolution, nullable annotations, optional parameters and named arguments.
- Compare public shapes against the published package and run an already compiled consumer.
- Restore the candidate in fresh consumers, inspect resolved assets and run the published payload.
- Exercise old formats, error behavior and resource lifetime as behavioral contracts.
- Attach versioned release notes, diagnostics and an escape path for high-impact behavior changes.
