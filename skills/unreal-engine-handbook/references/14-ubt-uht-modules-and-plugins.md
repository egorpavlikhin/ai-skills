# UnrealBuildTool, UnrealHeaderTool, modules and plugins

[Back to the guide](index.md)

Unreal does not use CMake, MSBuild projects or Bazel as its source of truth. It uses its own build system. UnrealBuildTool (UBT) is a C# program that reads rule files written in C#. UBT discovers modules, runs code generation, decides what to compile and calls the platform compilers and linkers. UnrealHeaderTool (UHT) is the code generator behind the reflection system. A team that understands these two tools can keep iteration times short and module boundaries clean. A team that treats them as a black box tends to fight mysterious link errors and twenty-minute rebuilds. This chapter covers how the tools fit together, how to lay out modules and plugins, how to bring in third-party code and how unity builds and precompiled headers shape build times. It ends with a worked example of splitting a monolithic game module.

## What UBT and UHT actually do

A commenter in a 2023 thread on C++ compile times described UBT as Epic's own equivalent of CMake. Every target goes through UBT. UBT generates headers, calls compilers and linkers for each platform and turns on unity builds per file. Another engineer had contributed to UBT and called it both a blessing and a curse. That engineer listed concrete problems. Change detection takes a few seconds even on fast hardware. UBT can get stuck. Only one instance may run at a time. Modern IDEs call the build tool in the background and collide with that single instance. The same engineer still rated adaptive unity builds as one of the best features the engineer had seen in any build system. [HN on UBT as Epic's CMake](https://news.ycombinator.com/item?id=37016683) · [HN from a UBT contributor](https://news.ycombinator.com/item?id=37017487) · [Unreal Engine docs on UnrealBuildTool](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-build-tool-in-unreal-engine)

UBT is specific to Unreal. A games engineer who used it with Plastic SCM put the point plainly. UBT is not a general purpose build system. It is slow to start. Parts of the implementation are shaky. Some of its features are still excellent. Expect to read UBT's source when it misbehaves. One engineer found it empowering to set UBT as the startup project in the IDE and pass the target arguments directly. The debugger then shows exactly what UBT decides. Another commenter said that adapting UBT to a new Xcode version meant spelunking through layers of historic cruft. [HN on UBT as tailored to Unreal](https://news.ycombinator.com/item?id=31012744) · [HN on debugging UBT in the IDE](https://news.ycombinator.com/item?id=35852256) · [HN on how hard UBT is to adapt](https://news.ycombinator.com/item?id=35852093)

UHT runs before the C++ compiler. It parses headers that contain `UCLASS`, `USTRUCT`, `UENUM`, `UPROPERTY` and `UFUNCTION`. It writes the `.generated.h` and `.gen.cpp` files that register types with the reflection system described in [UObject reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md). UHT output depends on the shape of each reflected type. Any change to that shape forces regeneration and a wider rebuild. A former contributor to compile time work noted that changes to how UHT handles forward declarations would make a significant difference to build times. [HN on UHT and compile time work](https://news.ycombinator.com/item?id=35845798) · [Unreal Engine docs on UnrealHeaderTool](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-header-tool-for-unreal-engine)

## Targets and the `.Target.cs` file

A target is something UBT can build into an executable. Each project has at least a game target and an editor target. Client and server targets are common for multiplayer games. Program targets build standalone tools. Each target lives in a `.Target.cs` file in the project's `Source` folder.

```csharp
// Source/MyGameEditor.Target.cs
using UnrealBuildTool;

public class MyGameEditorTarget : TargetRules
{
    public MyGameEditorTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Editor;
        DefaultBuildSettings = BuildSettingsVersion.Latest;
        IncludeOrderVersion = EngineIncludeOrderVersion.Latest;
        ExtraModuleNames.AddRange(new string[] { "MyGame", "MyGameEditor" });
    }
}
```

`DefaultBuildSettings` and `IncludeOrderVersion` pin behavior that Epic changes between engine versions. Setting them to `Latest` opts into new defaults on every upgrade. Setting them to a named version keeps old behavior until the team is ready. Pick one policy and write it down. A named version is safer for a team that upgrades rarely. `Latest` is easier for a team that tracks releases closely. Check the target reference for the exact enum values your version offers. [Unreal Engine docs on target rules](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-build-tool-target-reference)

A target also chooses a build environment. A launcher engine shares compiled engine binaries between projects. A target that needs to change engine-wide settings needs a unique build environment. A unique environment compiles the engine for that project alone. Some settings only work with a source engine for this reason. [Source builds and engine forks](15-source-builds-and-engine-forks.md) covers when that cost is worth paying.

## Modules and the `.Build.cs` file

A module is the unit of compilation and linking. Each module has a folder, a `.Build.cs` rules file and usually `Public` and `Private` subfolders. Headers in `Public` form the module's interface. Headers in `Private` are visible only inside the module. In editor builds each module becomes its own DLL. In a monolithic shipping build all modules link into one executable.

```csharp
// Source/MyGameCore/MyGameCore.Build.cs
using UnrealBuildTool;

public class MyGameCore : ModuleRules
{
    public MyGameCore(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core", "CoreUObject", "Engine", "GameplayTags"
        });

        PrivateDependencyModuleNames.AddRange(new string[]
        {
            "NetCore", "DeveloperSettings"
        });
    }
}
```

The dependency rule is simple to state. Add a module to `PublicDependencyModuleNames` only when one of your public headers includes one of its headers. Add everything else to `PrivateDependencyModuleNames`. A public dependency leaks to every module that depends on yours. A private dependency stays inside. Leaky public dependencies make the include graph wider. Wider graphs mean longer builds and more modules rebuilt after a header change. [Unreal Engine docs on module properties](https://dev.epicgames.com/documentation/en-us/unreal-engine/module-properties-in-unreal-engine) · [Unreal Engine docs on modules](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-modules)

Hidden dependencies are the common failure. An engineer who had worked on engine modules described the pattern in UE4. Header `a.h` includes `b.h` from module B but uses nothing from B. Header `b.h` happens to include a fundamental header that `a.h` does need. Module A now carries a false dependency on B. Fixing the false dependency breaks any user code that relied on the accidental include. The commenter had cleaned up a few new modules that were off by default. The commenter did not expect anyone to clean up widely used ones. Apply the lesson to your own modules from the first day. Removing a false public dependency later is a breaking change for every downstream module. [HN on hidden module dependencies](https://news.ycombinator.com/item?id=29920377)

A module also declares its type and loading phase in the project or plugin descriptor. Runtime modules load in every target. Editor modules load only in the editor. Developer modules load in the editor and in development builds. A module of the wrong type either bloats the shipping build or fails to link there. A common case is an editor-only include such as `UnrealEd` inside a runtime module. The editor build passes. The shipping build fails on the build farm hours later.

## Live Coding, Hot Reload and what needs a restart

Iteration speed depends on UHT. Live Coding patches function bodies into a running editor. Changes that alter reflected layout need a full rebuild and editor restart. A 2026 commenter listed the common triggers. Exposing a property to Blueprint needs a restart. So does changing a constructor. So do changes to parameters or return types of reflected functions. Adding or removing `UFUNCTION` or `UPROPERTY` macros needs one too. A developer moving from Unity found that drawing a few debug lines in the editor required a new editor module and build script changes. Plan code layout around these limits. Keep logic that changes often in plain function bodies. Keep reflected declarations stable. [HN on what forces an editor rebuild](https://news.ycombinator.com/item?id=49927023) · [HN on adding an editor module for a visualizer](https://news.ycombinator.com/item?id=41340549)

Do not use the old Hot Reload system. A 2024 commenter said Unreal developers despise it. Hot Reload can corrupt UObjects in memory. Those UObjects can then be saved into assets. The corruption becomes persistent. The same commenter warned that Live Coding can cause similar damage with the reinstancing option turned on. Another commenter said Live Coding replaced the older system because it was more stable. A third described a daily loop in UE5 of syncing from Perforce, launching from the IDE and patching with Live Coding. That loop worked for nearly everything the third commenter did. Treat Live Coding as a fast path for function bodies. Close the editor and rebuild for anything that touches reflection. [HN on Hot Reload corrupting UObjects](https://news.ycombinator.com/item?id=38860572) · [HN on Live Coding replacing Hot Reload](https://news.ycombinator.com/item?id=38858804) · [HN on a daily Live Coding loop](https://news.ycombinator.com/item?id=38860726) · [Unreal Engine docs on Live Coding](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime)

## Unity builds and adaptive unity builds

A unity build concatenates several `.cpp` files into one translation unit. The compiler parses shared headers once per group instead of once per file. UBT groups files within a module into several unity blobs. It then compiles the blobs in parallel. One commenter described the result as a middle ground. UBT merges groups of roughly ten to twenty source files. It excludes files that changed recently. The edited file compiles alone. The rest stay in their blobs. [HN on how UBT groups unity blobs](https://news.ycombinator.com/item?id=40400971) · [HN on unity blobs compiled in parallel](https://news.ycombinator.com/item?id=31068620)

The exclusion step is adaptive unity. UBT asks source control which files are being edited. With Perforce, a checked out file is writable and an untouched file is read-only. UBT treats writable files as the working set. A 2026 commenter pointed out the catch for Git users. Git leaves every file writable. Adaptive unity relies on the read-only flag. The working set detection therefore does not behave the same way under Git. [HN on adaptive unity and Perforce checkouts](https://news.ycombinator.com/item?id=37016683) · [HN on the read-only flag and Git](https://news.ycombinator.com/item?id=48581177)

One commenter measured the trade on UnrealFrontend in 2025. The default hybrid unity build took 148 seconds. The build used only half the cores because of memory pressure. A non-unity build with higher parallelism took 182 seconds. A tuned unity build took 108 seconds. A single file change took 10 seconds under unity and 2 seconds without it. A tech director replied that the director's studio sizes machines to avoid the memory limit. The director saw roughly a twofold gain from unity builds. [HN measuring unity and non-unity builds](https://news.ycombinator.com/item?id=44397303) · [HN from a tech director on unity builds](https://news.ycombinator.com/item?id=44403925)

Unity builds hide missing includes. A file can compile only because an earlier file in the same blob included the header it needs. One commenter on a team of more than a hundred developers across three platforms described the pain. Code built on one machine and failed on another. The result depended on the grouping UBT chose. That commenter's team added a mandatory non-unity build before merge. That job took about twenty minutes on a Linux runner and longer on Windows. Another engineer disagreed about the size of the problem. That engineer said the impact was minimal on large projects. The same engineer also said the engine itself builds in non-unity mode again. The first commenter replied that UE 5.1 still refused to build non-unity on Linux for their team. A tech director described a cheaper compromise. The director's studio runs a non-unity build once a week. [HN on unity build breakage across platforms](https://news.ycombinator.com/item?id=40401238) · [HN arguing the impact is minimal](https://news.ycombinator.com/item?id=40409105) · [HN on non-unity failures in UE 5.1](https://news.ycombinator.com/item?id=40413788) · [HN on a weekly non-unity build](https://news.ycombinator.com/item?id=44405559)

The right frequency depends on team size and platform spread. A small team on one platform can run the non-unity job nightly or weekly. A team with many contributors across Windows, Linux and macOS should gate merges on it or run it on every changelist. Keep unity builds on for developers in every case. A commenter warned against turning them off for anything larger than a toy project. Another added that disabling unity mode can increase parallelism. The linker then often becomes the bottleneck and erases the gain. [HN against disabling unity builds](https://news.ycombinator.com/item?id=31068620) · [HN on the linker bottleneck](https://news.ycombinator.com/item?id=31066031)

A CI agent can turn unity builds off through its own `BuildConfiguration.xml`. Put the file in the agent's user profile or pass it explicitly. Do not commit the override to the shared project.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
  <BuildConfiguration>
    <bUseUnityBuild>false</bUseUnityBuild>
    <bUsePCHFiles>false</bUsePCHFiles>
  </BuildConfiguration>
</Configuration>
```

Disabling precompiled headers in the same job catches a second class of missing includes. The target reference lists `bUseUnityBuild`, `bUseAdaptiveUnityBuild`, `bAdaptiveUnityDisablesPCH` and `bUsePCHFiles`. Check the reference for your version before relying on a specific flag. [Unreal Engine docs on target rules](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-build-tool-target-reference)

## Precompiled headers and include what you use

Unreal's include discipline is called include what you use (IWYU). Every header includes what it needs and nothing more. Every `.cpp` file includes its own header first. Module rules set `PCHUsage` to control precompiled headers. `UseExplicitOrSharedPCHs` lets a module use a shared PCH from the engine or an explicit PCH it declares itself. Engine headers no longer pull in the whole engine through monolithic includes such as `Engine.h`. Code that still includes `Engine.h` or `EngineMinimal.h` compiles slowly. [Unreal Engine docs on IWYU](https://dev.epicgames.com/documentation/en-us/unreal-engine/include-what-you-use-iwyu-for-unreal-engine-programming)

Practitioners reported fast incremental builds when IWYU and PCHs are in good shape. One engineer saw single file changes in a game module finish in under ten seconds on a 32-core machine. That engineer credited unity builds and a good precompiled header. A tech director reported a clean UE5 editor build of about twenty minutes. That build used precompiled headers and adaptive unity with optimizations disabled. Incremental game changes finished in under five seconds. A 2022 commenter recommended launching the editor from the IDE. The commenter combined a strong CPU with tuned IWYU header usage to keep iteration short. [HN on sub-ten-second incremental builds](https://news.ycombinator.com/item?id=37275612) · [HN on a twenty-minute clean build](https://news.ycombinator.com/item?id=44405559) · [HN on IWYU and launching from the IDE](https://news.ycombinator.com/item?id=31068464)

The rules for game code follow from this. Include the specific header for each type you use. Forward declare types in headers when you only hold pointers or references. Move includes into `.cpp` files whenever the header does not need them. Avoid a project-wide "everything" header. Such a header feels convenient. The header then turns every edit into a rebuild of the whole module.

## Build times and hardware

Clean build numbers vary with hardware and scope. In 2023 one engineer built UE5 in twelve minutes on a 32-core Threadripper. Another reported fifteen minutes for a clean engine build on similar hardware. A third said a new 64-core Epyc machine took over an hour for that commenter's project. A 2022 commenter took about thirty minutes on a 16-core desktop. That commenter's typical incremental build took fifteen seconds. Touching a popular header took about a minute. [HN on a twelve-minute UE5 build](https://news.ycombinator.com/item?id=37275612) · [HN on a fifteen-minute clean build](https://news.ycombinator.com/item?id=37275072) · [HN on an hour on 64 cores](https://news.ycombinator.com/item?id=35842664) · [HN on thirty minutes on 16 cores](https://news.ycombinator.com/item?id=33347744)

Memory limits parallelism before core count does. The tech director quoted earlier specs workstations at 2.5 GB of RAM per core, rounded up. At the time the director's studio used Core i9 14900K machines with 128 GB. They had used Ryzen 5950X machines with 64 GB before. Without enough memory UBT runs fewer parallel actions than the CPU could handle. The measurement on UnrealFrontend used only half its cores for that reason. Buy memory before buying more cores. [HN on 2.5 GB per core](https://news.ycombinator.com/item?id=44403925) · [HN on memory-limited parallelism](https://news.ycombinator.com/item?id=44397303)

Distributed compilation and build farms are covered in [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md).

## Plugins and the `.uplugin` descriptor

A plugin is a folder with a `.uplugin` descriptor, one or more modules and optional content. Plugins can live in the project's `Plugins` folder or in the engine. A project can enable or disable a plugin without code changes. Plugins are the main tool for keeping features separate.

```json
{
  "FileVersion": 3,
  "Version": 1,
  "VersionName": "1.0",
  "FriendlyName": "Inventory",
  "Category": "Gameplay",
  "CanContainContent": true,
  "Modules": [
    { "Name": "Inventory", "Type": "Runtime", "LoadingPhase": "Default" },
    { "Name": "InventoryEditor", "Type": "Editor", "LoadingPhase": "PostEngineInit" }
  ],
  "Plugins": [
    { "Name": "GameplayAbilities", "Enabled": true }
  ]
}
```

The `Plugins` array declares plugin dependencies. The `.Build.cs` dependency lists declare module dependencies. Both must agree. A module that depends on a module from another plugin needs that plugin enabled. Otherwise the build may succeed in one project and fail in another. [Unreal Engine docs on plugins](https://dev.epicgames.com/documentation/en-us/unreal-engine/plugins-in-unreal-engine)

Plugins also reduce the need to modify the engine. A former Epic developer said in 2022 that most changes that once required engine edits can now live in plugins or game code. One company that ported the engine to WebAssembly said it wanted to upstream the work to Epic. Failing that, it wanted a plugin that does not require custom engine source. Preferring a plugin is sound. A plugin moves with the project across engine upgrades. An engine patch has to be merged again on every upgrade. [HN from a former Epic developer on plugins](https://news.ycombinator.com/item?id=30371278) · [HN on a plugin instead of custom source](https://news.ycombinator.com/item?id=39387655)

Plugins carry a portability cost. A 2025 commenter warned that not every plugin supports Linux. Your own plugins may not support it either. Set `PlatformAllowList` on each module in the descriptor so a missing platform fails early with a clear message. Do not let the failure surface as a link error on the farm. [HN on plugins and Linux support](https://news.ycombinator.com/item?id=43504225)

## Third-party libraries

Wrap each third-party library in its own module of type `External`. An external module has no source to compile. It only adds include paths, libraries and runtime files.

```csharp
// Source/ThirdParty/FastNoise/FastNoise.Build.cs
using System.IO;
using UnrealBuildTool;

public class FastNoise : ModuleRules
{
    public FastNoise(ReadOnlyTargetRules Target) : base(Target)
    {
        Type = ModuleType.External;
        PublicSystemIncludePaths.Add(Path.Combine(ModuleDirectory, "include"));

        if (Target.Platform == UnrealTargetPlatform.Win64)
        {
            string LibDir = Path.Combine(ModuleDirectory, "lib", "Win64");
            PublicAdditionalLibraries.Add(Path.Combine(LibDir, "FastNoise.lib"));
            PublicDelayLoadDLLs.Add("FastNoise.dll");
            RuntimeDependencies.Add("$(TargetOutputDir)/FastNoise.dll",
                Path.Combine(LibDir, "FastNoise.dll"));
        }
    }
}
```

`RuntimeDependencies` makes UBT stage the DLL next to the executable. Without that line the editor works on the developer's machine and the packaged game fails to start. Include the library's headers between `THIRD_PARTY_INCLUDES_START` and `THIRD_PARTY_INCLUDES_END`. Those macros suppress warnings that Unreal treats as errors. [Unreal Engine docs on third-party libraries](https://dev.epicgames.com/documentation/en-us/unreal-engine/integrating-third-party-libraries-into-unreal-engine)

Expect friction at the language level. A developer who wrote an Unreal plugin in 2018 noted that Unreal disables C++ exceptions by default. A library that reports errors by throwing needs a wrapper. Turn on exceptions only for the wrapper module if the library requires them. Keep the throwing calls behind a narrow interface. A 2020 commenter found most third-party code for Unreal and Unity unusable because of bugs, performance or limitations. Budget integration time for every dependency. [HN on exceptions disabled by default](https://news.ycombinator.com/item?id=18753180) · [HN on the cost of third-party code](https://news.ycombinator.com/item?id=25400260)

Third-party code also affects licensing and distribution. Epic itself said older engine source could not be released because of the many integrated third-party libraries. UE4 became releasable only after a long cleanup of external dependencies. Keep a manifest of every external module with its license and version. Release managers and lawyers will ask for that manifest. [HN quoting Epic on third-party libraries in UE2 and UE3](https://news.ycombinator.com/item?id=11317852)

## Worked example: splitting a monolithic game module

Most projects start with one module named after the game. After a year that module holds the character, combat, inventory, UI, save system and editor helpers. Every header change recompiles thousands of lines. Editor-only code hides behind `#if WITH_EDITOR` blocks. The following plan splits such a module. It is a design, not a tested recipe.

**Step one: map the graph.** List the folders inside the module. For each folder, note which other folders its headers include. Use the include lists in the files themselves. Look for cycles. A cycle between combat and inventory has to be broken before the split.

**Step two: choose the target layout.** A reasonable split for a mid-sized action game looks like this:

```text
Source/
  MyGameCore/      // shared types, gameplay tags, settings, interfaces
  MyGameCombat/    // abilities, damage, hit reactions
  MyGameInventory/ // items, equipment, persistence of items
  MyGameUI/        // widgets and view models
  MyGame/          // game mode, player controller, glue
  MyGameEditor/    // details customizations, visualizers, validators
```

Dependencies point downward. `MyGame` depends on every feature module. Feature modules depend on `MyGameCore`. Feature modules do not depend on each other. Where combat needs inventory data, define an interface in `MyGameCore` and implement it in `MyGameInventory`. `MyGameEditor` depends on whatever it customizes and has type `Editor`.

**Step three: break the cycles.** Move shared enums, structs and interfaces into `MyGameCore`. Replace direct calls between features with interfaces, delegates or gameplay messages. Most of the effort in a split goes into this step. [Gameplay architecture](06-gameplay-architecture.md) covers the patterns.

**Step four: move one module at a time.** Create the folder, the `Public` and `Private` subfolders and the `.Build.cs` file. Move the files. Add the module to the `Modules` list in the `.uproject` file. Add it to `ExtraModuleNames` in the targets if the targets list modules explicitly. Regenerate project files and build both the editor and game targets.

**Step five: keep assets loading.** Moving a `UCLASS` to a new module changes its script path from `/Script/MyGame.ClassName` to `/Script/MyGameCombat.ClassName`. Existing assets reference the old path. Add redirects in `DefaultEngine.ini` before anyone opens those assets.

```ini
[CoreRedirects]
+ClassRedirects=(OldName="/Script/MyGame.DamageComponent",NewName="/Script/MyGameCombat.DamageComponent")
+StructRedirects=(OldName="/Script/MyGame.HitInfo",NewName="/Script/MyGameCombat.HitInfo")
+EnumRedirects=(OldName="/Script/MyGame.EDamageType",NewName="/Script/MyGameCombat.EDamageType")
```

Then resave the affected assets in a dedicated changelist. Keep the redirects until every branch has picked up the resave. [Assets, references and loading](07-assets-references-and-loading.md) covers redirects in more depth.

**Step six: tighten dependencies.** For each new module, start with an empty private dependency list. Add only what the compiler and linker demand. Promote a dependency to public only when a public header includes that module. Export only the classes other modules need with the module's API macro, such as `MYGAMECOMBAT_API`.

**Step seven: verify.** Build the editor target, the game target and a dedicated server target if the game has one. Run the non-unity job described above. Package a development build and play a level that uses each moved class. A class that loads only through a soft reference will not fail until the game tries to load it.

The payoff is measurable. A change inside `MyGameCombat` no longer recompiles UI code. Editor code stops leaking into shipping builds. Feature modules can later move into plugins with little extra work.

## Review checklist

- Every `.Build.cs` lists public dependencies only for modules that public headers include.
- No runtime module depends on `UnrealEd` or another editor-only module.
- Every third-party library sits in its own external module with a license entry in a manifest.
- Runtime DLLs are declared through `RuntimeDependencies` and appear in a packaged build.
- A non-unity build runs in CI at a frequency that matches the team's size and platform spread.
- No source file includes `Engine.h`.
- Plugin descriptors declare plugin dependencies and platform allow lists.
- Developers use Live Coding for function bodies and restart the editor after reflection changes. Hot Reload is off.
- Workstations have at least 2 GB to 2.5 GB of RAM per core. This figure is one studio's rule of thumb. Measure your own build before buying.
- Class moves between modules ship with core redirects and a resave changelist.
