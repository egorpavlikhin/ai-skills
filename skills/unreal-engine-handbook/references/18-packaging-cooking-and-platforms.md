# Packaging, cooking and platforms

[Back to the guide](index.md)

A game that runs in the editor is not a game a player can install. Between the two sits a pipeline of compiling, cooking, staging, packaging and archiving. Each platform adds its own SDK, its own rules and its own failure modes. This chapter explains what each stage does and how to choose build configurations. It covers containers, chunks and compression. It then walks through the desktop, console and mobile targets. It ends with a debugging walkthrough for failed cooks. The Hacker News evidence on this topic is thinner than on rendering or networking. Much of it comes from people who run cook farms, ship console ports or investigated crash reports at Epic. Where the chapter gives a recommendation without a cited report, treat it as the handbook's own synthesis.

## The stages of a packaged build

Unreal calls the whole pipeline BuildCookRun. The Unreal Automation Tool (UAT) drives it. The stages run in a fixed order.

1. **Build** compiles the game target and any programs it needs with UnrealBuildTool. The output is an executable for one platform and one configuration.
2. **Cook** converts editor assets into the runtime format for one target platform. The cooker strips editor-only data. It compiles shaders for that platform's shader formats. It converts textures and audio into platform formats.
3. **Stage** copies the executable, the cooked content and the non-asset files into a staging directory that mirrors the install layout.
4. **Package** writes the staged content into container files. It then produces the platform's install format, such as an APK, an app bundle or a console package.
5. **Archive** copies the final output to a location you choose. Your release process should treat that location as immutable.

The [Unreal Engine docs on build operations](https://dev.epicgames.com/documentation/en-us/unreal-engine/build-operations-cooking-packaging-deploying-and-running-projects-in-unreal-engine) describe the stages and the editor's Project Launcher. In practice teams run the stages from the command line on a build machine. A typical invocation looks like the following. Flag names drift between engine versions. Check `RunUAT BuildCookRun -help` on your version before you copy the line.

```bat
RunUAT.bat BuildCookRun ^
  -project="%PROJECT_DIR%\MyGame.uproject" ^
  -platform=Win64 -clientconfig=Shipping ^
  -build -cook -stage -pak -iostore -compressed ^
  -prereqs -archive -archivedirectory="%ARCHIVE_DIR%" ^
  -nop4 -utf8output
```

Keep the stages separate in your head even when one command runs them all. A failure in Build is a C++ or module problem. A failure in Cook is almost always a content problem. A failure in Package is usually a platform SDK or signing problem. Knowing which stage failed halves the search.

## Cooking is a data pipeline with real hardware costs

Cooking is expensive. One commenter reported in 2019 that a full asset cook of their large UE4 project could use around 150 GB of RAM. A studio engineer pricing build hardware in 2023 called out memory as the limiting factor for nightly cooking and packaging. Small, cheap machines looked attractive for a CI farm until the soldered memory capped them. Another commenter summarized the developer experience as a long download, a long build and then another eternity to cook the assets. [HN on cook memory use](https://news.ycombinator.com/item?id=19435873) · [HN on memory for nightly cook machines](https://news.ycombinator.com/item?id=35853754) · [HN on cook times](https://news.ycombinator.com/item?id=27293800)

The cost has a structural cause. Cooked data is serialized against the exact layout of your C++ types. A change to a widely used struct can invalidate a large share of cooked packages. One commenter put it bluntly: change the size of some field and hundreds of gigabytes need to be re-cooked. Iterative cooking and shared derived data reduce the pain. They do not remove it. [HN on recook after a type change](https://news.ycombinator.com/item?id=27293731)

Epic has kept investing in the storage behind the cooker. The [Unreal Engine docs on the Zen storage server](https://dev.epicgames.com/documentation/en-us/unreal-engine/zen-storage-server-for-unreal-engine) describe a local and shared store for derived data and cooked output. In 2026 Epic open sourced Lore, its version control system from Unreal Editor for Fortnite. A commenter quoted Epic's FAQ. The FAQ said Lore was becoming the backing store for the UEFN cook pipeline. The goal was to cut redundant file transfers between publishing a change and playing it. Treat the cooked output as a cache problem as much as a build problem. [HN on Lore and the UEFN cook pipeline](https://news.ycombinator.com/item?id=48573083)

Size your cook machines from measurements. Run a full cook of your largest platform with Unreal Insights or a simple memory logger attached. Record peak working set. Buy machines with at least half again that amount. Then cap the number of parallel cook workers per machine at whatever fits in memory. A cook that swaps is slower than a cook with fewer workers. The [derived data chapter](17-build-farms-ci-and-derived-data.md) covers shared caches. The [shader chapter](12-shader-compilation-and-pso-stutter.md) covers the shader half of the cook.

## Containers: pak files and IoStore

A cooked game is not shipped as loose files. Unreal writes cooked packages into container files. For most of UE4's life that container was the `.pak` file. UE5 adds IoStore. IoStore writes a `.utoc` table of contents and a `.ucas` container of chunk data. A small `.pak` still travels with them for files that are not packages. The [Unreal Engine docs on Zen Loader](https://dev.epicgames.com/documentation/en-us/unreal-engine/zen-loader-in-unreal-engine) describe the IoStore format and the loader that reads it.

Containers exist for load speed first. A developer of an Unreal game made the point in 2024. Consoles prefer packed archives for loading. The common pak format also changes how mods interact, a topic for the [patching and mods chapter](19-patching-dlc-and-mod-support.md). [HN on why Unreal games ship paks](https://news.ycombinator.com/item?id=40048159)

The container layout matters for patch size as well. Riot Games built tooling to repack Unreal pak files so assets keep a consistent layout across versions. The author reported that the change cut the disk I/O of VALORANT updates by more than 90 percent. Update times halved. Decide on container layout with patching in mind from the first release. [HN from Riot on repacking pak files](https://news.ycombinator.com/item?id=35336121)

Packaging settings also control signing and encryption of containers. Encryption keeps casual extraction out. It does not stop a determined reverse engineer. The key ships inside the executable. Use encryption to raise the cost of data mining before a reveal. Do not rely on it as a security boundary. The [online services and anti-cheat chapter](21-online-services-security-and-anti-cheat.md) covers what actually protects a multiplayer game.

## Chunking: deciding which content goes in which container

By default the cooker writes everything into one set of containers. Chunking splits cooked content into numbered chunks. Each chunk becomes its own container. You assign content to chunks with Primary Asset Labels or with the Asset Manager's rules. The [Unreal Engine docs on preparing assets for chunking](https://dev.epicgames.com/documentation/en-us/unreal-engine/preparing-assets-for-chunking-in-unreal-engine) show the workflow.

Chunks serve four goals.

- **Install on demand.** A mobile game ships a small first chunk. It downloads the rest after the first launch.
- **Platform install rules.** Some platforms let the player start before the install completes. The first chunk must contain everything the opening minutes need.
- **DLC and optional content.** A chunk per expansion keeps the base install small. The [patching and DLC chapter](19-patching-dlc-and-mod-support.md) covers the details.
- **Patch locality.** Content that changes often can live in its own chunk. A change then rewrites a smaller file.

Chunk assignment has one sharp edge. A label claims its assets and their dependencies. A package referenced from several chunks can land in a chunk you did not expect. The exact rule depends on label priorities and Asset Manager settings in your version. A careless hard reference from chunk 0 can pull a whole expansion into the base install. Run the Asset Audit and the chunk reports after every change to chunk rules. Compare the per-chunk sizes against the previous build. The [assets chapter](07-assets-references-and-loading.md) explains hard and soft references.

## Build configurations

Unreal compiles each target in one of five configurations. The [Unreal Engine docs on build configurations](https://dev.epicgames.com/documentation/en-us/unreal-engine/build-configurations-reference-for-unreal-engine) list them as Debug, DebugGame, Development, Test and Shipping.

- **Debug** builds engine and game code without optimization. It is slow. Use it only to step through engine code you cannot otherwise follow.
- **DebugGame** optimizes the engine and leaves game modules unoptimized. It is the right default for stepping through your own gameplay code.
- **Development** optimizes everything. It keeps logging, console commands, stats and most checks. The editor and daily playtests use it.
- **Test** is Shipping with a few tools left in. Logging and some profiling remain available. Use it for performance sign-off and for certification rehearsals.
- **Shipping** is the release build. It strips logging, console commands, most `check` assertions and profiling hooks.

The gap between Development and Shipping is where release bugs hide. A commenter described the joy of a garbage collection crash on a stale pointer. The crash reproduced only in a Shipping build on a single platform. The commenter defined Shipping as full optimization with most logging and profiling stripped out. That is exactly why the bug hid. Code inside `check()` does not run in Shipping. Timing changes. Uninitialized memory takes different values. [HN on a Shipping-only crash](https://news.ycombinator.com/item?id=23176701)

Three practices keep the gap small.

First, build and smoke test Shipping every night. Do not wait for a release candidate. A nightly Shipping build that boots, loads every map and runs an automated playthrough catches most configuration-only bugs early. The [automated testing chapter](22-automated-testing.md) shows how to drive that run.

Second, ship a Test build to internal QA alongside Shipping. Test keeps enough logging to diagnose what Shipping hides. Testers can reproduce a Shipping crash in Test with logs turned on.

Third, keep symbols for every Shipping build you archive. Store the PDB or dSYM files next to the archive with the same build identifier. A crash report from a player is useless without them. The [debugging chapter](23-debugging-and-crash-analysis.md) covers symbol servers and crash triage.

You can keep selected logging in Shipping with target rules. Do this only for the categories you need in the field.

```csharp
// MyGame.Target.cs
public class MyGameTarget : TargetRules
{
    public MyGameTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Game;
        DefaultBuildSettings = BuildSettingsVersion.Latest;
        ExtraModuleNames.Add("MyGame");

        if (Configuration == UnrealTargetConfiguration.Shipping)
        {
            // Keep warnings and errors in the field log. Requires a unique build environment.
            bUseLoggingInShipping = true;
            BuildEnvironment = TargetBuildEnvironment.Unique;
        }
    }
}
```

A unique build environment forces a full engine compile for that target. Budget the extra build time before you turn the option on.

## Compression and Oodle

Unreal compresses container data per block. Oodle is the default compressor family in recent UE5 versions. Epic acquired RAD Game Tools and with it Oodle. The [Unreal Engine docs on Oodle Data](https://dev.epicgames.com/documentation/en-us/unreal-engine/oodle-data) describe the codecs. Kraken is the common default. Mermaid and Selkie trade ratio for decode speed. Leviathan trades decode speed for ratio.

Commenters raised two practical points. A 2023 commenter noted that the Kraken license costs nothing for Unreal developers. The same commenter noted that Sony licensed Kraken for all PS5 games. Another commenter pointed out that the PS5 decodes Kraken in hardware. Streaming data from SSD through that decoder to the GPU is the intended path. Oodle Texture adds rate-distortion optimization to block-compressed textures. The optimized textures then compress further. The first commenter estimated that an 8K BC7 texture with mipmaps drops from about 100 MB to 30 or 40 MB with Kraken and Oodle Texture. [HN on Kraken licensing and texture sizes](https://news.ycombinator.com/item?id=35661729) · [HN on Oodle Texture and PS5 hardware decode](https://news.ycombinator.com/item?id=36852678)

Pick the codec per platform. Measure load time and package size for two or three settings on your slowest target device. A higher Kraken compression level mostly costs cook time. Decode speed changes little. A switch to Leviathan costs runtime decode time. That cost shows up on handhelds and older consoles first.

Compression also produced one of the best debugging stories in the corpus. From 2023 into 2024 many Unreal games crashed with Oodle decompression errors on some PCs. The engineer who led the investigation explained the outcome on HN. The failures came from instability in some Intel 13th and 14th generation desktop CPUs. The same machines also produced spurious out-of-video-memory errors from the graphics driver. Retrying the decompression was not a fix. The machine could not be trusted to run the retry check either. The engineer also explained the error message. Unreal shows it when compressed shader data on disk is corrupt in a way package validation missed. That cause is genuinely rare. Epic's Fortnite crash statistics and data from other Oodle licensees made the CPU pattern visible. [HN from the Oodle investigator on CPU instability](https://news.ycombinator.com/item?id=39485031) · [HN on where the error message comes from](https://news.ycombinator.com/item?id=39487393) · [HN on the Oodle 2.9.14 notes](https://news.ycombinator.com/item?id=44243422)

The lesson generalizes. Collect crash reports with hardware data from the first public build. Group them by CPU model, GPU, driver and storage device. A bug that clusters on one hardware family is often not your bug. Your telemetry is the only thing that proves it.

## Install size

Players notice install size. A 2021 commenter complained that new games had reached 300 GB with endless enormous patches. Nanite makes dense geometry cheap to render. It does not make it cheap to store. [HN on 300 GB installs](https://news.ycombinator.com/item?id=27292345)

The largest lever is often deliberate duplication. Games have long copied shared assets into each level's archive. A level then loads with one long sequential read instead of many seeks. A December 2025 thread about Helldivers 2 explained the technique. That game does not use Unreal. The lesson applies to any engine with packed archives. The studio removed the duplication and cut the install from 154 GB to 23 GB. Load times changed by seconds at most. Commenters explained the tradeoff. Duplication helps hard drives and optical media. A smaller install that fits better in the OS file cache can be faster on its own. [HN on why games duplicate data](https://news.ycombinator.com/item?id=46134556) · [HN on cache effects of a smaller install](https://news.ycombinator.com/item?id=46135981)

Apply that to Unreal with a measurement plan, not a rule.

1. Generate the cook's size reports for each chunk and each container.
2. Use the Size Map and Asset Audit windows to find the largest assets and the references that pull them in.
3. Check texture LOD groups and platform max sizes. A 4K texture on a phone is a waste of space.
4. Check audio compression settings per platform.
5. Measure load times on the slowest storage you support. Only then decide whether duplication earns its space.

## Platform SDKs and console constraints

Every console SDK sits behind a nondisclosure agreement. Epic's public source on GitHub reflects that split. A commenter noted in 2025 that anyone can get the PC source by linking a GitHub account. The NDA'd console code is hidden. Console support arrives as separate platform extensions after you sign with the platform holder. A 2020 commenter described the same model. [HN on what the public source omits](https://news.ycombinator.com/item?id=43095606) · [HN on how Epic separates console code](https://news.ycombinator.com/item?id=23130016)

The NDA has an operational consequence. Never fork the Unreal repository on GitHub into a place that can become public. A commenter warned that people keep forking the engine repository. Someone once pushed a batch of console SDK material into such a fork. Make a private copy in your own version control instead. The [source builds chapter](15-source-builds-and-engine-forks.md) covers the mechanics. [HN on why not to fork the engine on GitHub](https://news.ycombinator.com/item?id=41066733)

Console tooling is also Windows-centric. A game developer noted in 2025 that Unreal and Perforce support Linux and macOS. Unreal Game Sync and the PlayStation and Xbox tools do not. Plan your build farm around Windows machines for console targets. [HN on Windows-only console tooling](https://news.ycombinator.com/item?id=42641249)

Do not budget a console port as a checkbox. A developer with eleven years in Unreal disputed the claim that console porting is not an outsource job. Shipping Chivalry 2 on console and the Windows GDK took months of several programmers and technical artists. Publishers know this. A commenter noted that big publishers run in-house porting, QA and certification pipelines built around Unreal and Unity. Choosing either engine fits that pipeline. [HN on the Chivalry 2 console port](https://news.ycombinator.com/item?id=37512877) · [HN on publisher porting pipelines](https://news.ycombinator.com/item?id=32084555)

Cross-play adds a constraint that hardware alone does not explain. A commenter observed that a Switch version often struggles because cross-play requires the same maps and resources as the high-end versions. You cannot cut the content that would make the port comfortable. Decide early whether the lowest platform shares content with the highest. [HN on cross-play limiting a Switch port](https://news.ycombinator.com/item?id=38780903)

Certification requirements are under NDA. This handbook cannot list them. Treat certification as a testing phase with its own schedule. Read the platform holder's checklist at the start of production. Automate the checks you can, such as suspend and resume, account switching and storage-full handling.

## Linux, Steam Deck and Proton

Unreal can package for Linux. The [Unreal Engine docs on Linux development requirements](https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine) describe a cross-compile toolchain. The toolchain lets a Windows machine build Linux targets. At the time of writing, the page says cross-compilation is supported only from Windows.

Most Unreal games on Linux still run the Windows build through Proton. A commenter observed in 2025 that games rarely use Unreal's Linux target. A developer explained why. Unreal targets Linux. Your third-party plugins may not. Epic's first-party tools such as UGS and Horde did not run on Linux. That developer's conclusion was to treat Linux like a console. The market share did not justify the cost. Another commenter observed in 2024 that some studios had dropped native Linux builds because Proton made them unnecessary. Small teams were still shipping native UE5 Linux builds. [HN on Proton versus native builds](https://news.ycombinator.com/item?id=43503046) · [HN on treating Linux as a console](https://news.ycombinator.com/item?id=43504225) · [HN on studios dropping native Linux](https://news.ycombinator.com/item?id=41318476)

Anti-cheat is often the deciding factor for multiplayer games. A commenter noted in 2025 that Easy Anti-Cheat and Unreal both support Linux natively. Epic still chose not to allow it for Fortnite at that time. The engine was not the blocker. A publisher's anti-cheat policy was. [HN on anti-cheat and Linux](https://news.ycombinator.com/item?id=44033733)

Use this decision test for a PC game.

- If the game is single-player or uses an anti-cheat that supports Proton, target Proton first. Test the Windows build on a Steam Deck every sprint. Fix what Proton reports.
- If your audience is heavily Linux or you need a native Vulkan path, ship a native build. Budget it like a console port. Run it in CI.
- If your anti-cheat vendor or publisher forbids Linux, write that down. Tell players early.

The Steam Deck also exposes shader compilation stutter sharply. A commenter noted that Steam can precompile shaders before launch if the user enables it. Most players leave it off. Shader-heavy Unreal games then stutter. Ship a good PSO cache and test with Steam's shader pre-caching turned off. The [shader chapter](12-shader-compilation-and-pso-stutter.md) covers the PSO workflow. [HN on Steam shader precompilation](https://news.ycombinator.com/item?id=40400681)

## macOS and Apple Silicon

UE 5.2 brought native Apple Silicon support to the editor. A commenter quoted Epic's release notes at the time. The editor ran on Apple Silicon and Intel Macs without Rosetta. Before that, a 2022 commenter reported that 5.0.2 carried many macOS fixes. The editor then ran acceptably under Rosetta. Hardware ray-traced Lumen was not available on Mac at the time. Check the [Unreal Engine docs on macOS development requirements](https://dev.epicgames.com/documentation/en-us/unreal-engine/macos-development-requirements-for-unreal-engine) for your version. [HN on native Apple Silicon in 5.2](https://news.ycombinator.com/item?id=35918101) · [HN on Mac support in 5.0.2](https://news.ycombinator.com/item?id=32089611)

Supporting macOS is not a single checkbox. A commenter conceded in 2024 that you do click a button to enable macOS in UE5. Each graphics backend still behaves differently. Studios often run modified engines. Developers release fixes that improve only one backend. The commenter argued that if the button were enough, every Unreal game would be on Mac. Another commenter noted that a GPU-heavy engine must implement its rendering on Metal. [HN on what the Mac checkbox does not cover](https://news.ycombinator.com/item?id=40589546) · [HN on Metal porting effort](https://news.ycombinator.com/item?id=35919408)

The business case is the usual blocker. A commenter argued that bring-up is the first 90 percent of a port. Stability is the next 90 percent. Many Unity and Unreal games skip macOS and Linux for that reason. Another commenter made the same point about macOS in 2022. The user base did not cover the overhead. [HN on porting stability work](https://news.ycombinator.com/item?id=36225388) · [HN on the Mac user base](https://news.ycombinator.com/item?id=30605338)

There is one cheap path if you already ship on iOS. A 2026 commenter noted that players ran Fortnite on Apple Silicon Macs by repackaging the iPhone build. The Mac and iOS APIs that Unreal needs were close enough. An iOS build may be most of a Mac build. Test that path before you plan a separate port. [HN on running an iOS build on Mac](https://news.ycombinator.com/item?id=46804531)

You need a Mac to build for Apple platforms. One developer bought a Mac mini solely to compile UE5 for iOS while working on Windows. Put at least one Mac in the build farm from the start. Give it its own derived data cache. Shader compilation for Metal runs on that machine. [HN on a Mac mini for iOS builds](https://news.ycombinator.com/item?id=46751996)

## Mobile: Android and iOS

Unreal's mobile reputation started badly. In 2015 commenters complained about outrageous download sizes. They reported heavy battery drain. A trivial sample game made phones hot. In 2026 a commenter pointed out that Fortnite runs well on phones in UE5. Both reports are true. The engine can scale down. The defaults do not. [HN on early mobile download sizes](https://news.ycombinator.com/item?id=9695328) · [HN on battery and heat in 2015](https://news.ycombinator.com/item?id=10548775) · [HN on Fortnite on phones](https://news.ycombinator.com/item?id=48820259)

Mobile GPUs are also less predictable than desktop GPUs. A graphics developer described debugging a different Vulkan driver bug every two weeks. Mobile drivers were the worst. They found shader miscompilations and performance traps. One Arm driver implemented a newer barrier call by looping over the older call. That made it almost ten times slower. The advice was to test on every device family. [HN on mobile Vulkan drivers](https://news.ycombinator.com/item?id=40592713)

A workable mobile packaging plan has five parts.

1. **A device matrix.** Pick devices by GPU family as well as by price tier. Run the packaged build on each family in CI or in a device lab.
2. **Device profiles.** Use Unreal's device profiles to set scalability, texture LOD bias and feature levels per device family.
3. **A small first download.** Store limits change. Read the current store rules. Use chunking to keep the initial download small. Fetch the rest after first launch.
4. **Packaging per store format.** The [Unreal Engine docs on packaging Android projects](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-android-projects-in-unreal-engine) and the [docs on packaging iOS projects](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-ios-projects-in-unreal-engine) cover signing and store formats.
5. **Thermal testing.** Run a thirty-minute session on a mid-range phone. Record frame time and device temperature. A build that holds frame rate for five minutes may throttle at fifteen.

## Diagnosing a failed cook

Cook failures follow a small number of patterns. The walkthrough below is the handbook's synthesis of common practice. It is not a reported case.

**Step 1. Find the first error.** Open the UAT log and the cook log. Search for the first line containing `Error:`. Ignore the summary at the end. A single bad asset can produce hundreds of follow-on warnings. Fix the first error and rerun.

**Step 2. Classify the failure by stage.** A link error or "unable to find module" is a Build failure. A message from `LogCook` or the asset registry is a Cook failure. A message about signing, provisioning or a missing SDK is a Package failure.

**Step 3. Reproduce the cook alone.** Run the cook commandlet directly against one platform. This is faster than the full pipeline.

```bat
UnrealEditor-Cmd.exe "%PROJECT_DIR%\MyGame.uproject" -run=cook ^
  -targetplatform=Windows -iterate -unversioned -stdout -unattended ^
  -abslog="%LOG_DIR%\cook.log"
```

**Step 4. Match the pattern.**

- *An editor module is referenced by a runtime module.* The game target links a module that depends on `UnrealEd`. Move the editor code into an editor-only module. Set the module type to `Editor` in the `.uproject` or `.uplugin`. The [modules chapter](14-ubt-uht-modules-and-plugins.md) shows the layout.
- *A missing or renamed asset.* A package references an asset that moved. Redirectors in the editor hid the problem. Run "Fix Up Redirectors" on the affected folders. Resave the referencing packages. Rerun the cook.
- *Content that exists in the editor but not in the build.* The cooker includes only what the maps and Primary Assets reference. Assets loaded only by string path at runtime are missing. Register them with the Asset Manager or a Primary Asset Label. Do not paper over the gap with "cook everything in this directory".
- *A shader that compiles on one platform only.* A material uses a feature the target platform lacks. Read the shader compiler error in the log. It names the material. Add a platform switch or a quality switch in the material.
- *The cook runs out of memory or crashes randomly.* Check peak memory against the machine. Reduce cook workers. Look for a single huge asset. If the crash moves between runs, test the machine's memory and CPU stability. The Oodle story above shows why.
- *An SDK version mismatch.* The packaging step refuses to run. In UE5 the Turnkey tool can verify installed SDKs. `RunUAT Turnkey -command=VerifySdk -platform=Android` is a starting point. Check the exact syntax for your version.

**Step 5. Prevent the recurrence.** Add the failing case to the nightly cook. Make warnings from `LogCook` visible on the build dashboard. A cook that is clean every night is cheap to keep clean. A cook that has carried two hundred warnings for months hides the one that matters.

## Release packaging checklist

- The release build uses the Shipping configuration. A matching Test build exists for diagnosis.
- Symbols for every archived build are stored under the same build identifier.
- Container layout and chunk rules are documented. A size report per chunk is stored with each build.
- Compression codec and level were chosen by measurement on the slowest target device.
- Crash reports include CPU, GPU, driver and storage data. They are grouped by hardware family.
- Every console target builds on a Windows machine with the SDK version the platform holder requires.
- Linux support has an explicit decision: Proton-first, native or unsupported. Anti-cheat policy is recorded.
- Mac and iOS builds run on a farm Mac with its own derived data cache.
- The mobile device matrix covers each GPU family. Device profiles exist for each tier.
- The nightly pipeline cooks and boots every shipping platform. Cook warnings show on the build dashboard.
- The first patch was considered before the first release. The [patching chapter](19-patching-dlc-and-mod-support.md) explains why.
