# Debugging and crash analysis

[Back to the guide](index.md)

Unreal crashes often during development. Practitioners say so without much embarrassment. A 2023 team that evaluated several engines summed up Unreal as pain and suffering for great results. They added that it crashed a lot but always gave them a stack trace. A 2026 commenter said you stub your toe on the engine a thousand times in the first months. Eventually you learn which buttons not to press. This chapter is about shortening that learning curve. It covers the debugger setup, assertions, logs, in-game debugging tools, crash reports from players and GPU crashes. It ends with the lessons of a well-known essay by an Unreal "firefighter". [HN on crashes with stack traces](https://news.ycombinator.com/item?id=37163973) · [HN on learning which buttons crash the editor](https://news.ycombinator.com/item?id=49495218)

## Set up the debugger before you need it

Most Unreal C++ debugging happens in Visual Studio or JetBrains Rider on Windows. A 2022 commenter advised new users to launch the editor from the IDE instead of from the launcher. That commenter's project took a map id from the command line. The commenter set the debug arguments to open a specific map on F5. The commenter also said Unreal has a lot of hidden magic that people only learn from colleagues. Write that magic down for your team. [HN on launching the editor from Visual Studio](https://news.ycombinator.com/item?id=31068464) · [Unreal Engine docs on setting up Visual Studio](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)

Pick the build configuration on purpose.

| Configuration | Use it for | Trade-off |
|---|---|---|
| DebugGame Editor | Stepping through your game module | Engine code stays optimized. Engine locals often show as unavailable. |
| Development Editor | Daily work | Your code is optimized too. Stepping jumps around. |
| Debug Editor | Stepping into engine code | Requires a source build. The editor runs very slowly. |
| Development or Test game | Reproducing cooked-build bugs | Closer to shipping behavior. Fewer debug aids. |

DebugGame Editor is the right default for gameplay programmers. Switch to Debug only when the bug is inside the engine. When you need one engine file unoptimized, disable optimization for that file temporarily. Use `UE_DISABLE_OPTIMIZATION` and `UE_ENABLE_OPTIMIZATION` around the code in recent versions. Older versions used `PRAGMA_DISABLE_OPTIMIZATION`. Never submit either macro. Add a CI check that fails when one appears in a change.

The choice of IDE splits teams. Several commenters between 2022 and 2025 said Rider handles the Unreal codebase faster than Visual Studio. One said Rider was the only IDE where that commenter's team got Unreal code completion working well. Another said navigation and refactoring were fast in Rider and slow in Visual Studio. A developer who tried a newer editor in 2023 stayed tied to Visual Studio for its debugger. That developer named memory breakpoints as the feature the developer could not give up. A 2026 commenter called the Visual Studio debugger and WinDbg far ahead of the Linux tools for game work. Use whichever editor your team prefers for navigation. Keep Visual Studio installed for hard debugging sessions. [HN on Rider and Unreal code completion](https://news.ycombinator.com/item?id=37415561) · [HN on Rider speed with Unreal](https://news.ycombinator.com/item?id=31066411) · [HN on Rider in 2025](https://news.ycombinator.com/item?id=45984551) · [HN on staying with the Visual Studio debugger](https://news.ycombinator.com/item?id=34239513) · [HN on Windows debugging tools for games](https://news.ycombinator.com/item?id=47994319)

Searching the engine source is part of debugging. One developer wrote a Visual Studio extension around a fast grep tool. The built-in search was too slow across the UE4 codebase. Rider's index and command line tools like `ripgrep` solve the same problem today. [HN on searching the UE4 codebase](https://news.ycombinator.com/item?id=30297680)

### Natvis and watch windows

Unreal containers and strings look like raw memory in a debugger without help. Epic ships natvis visualizers in the engine's `Extras` folder. Generated project files usually reference them. On older setups you copy the file into Visual Studio's visualizer folder by hand. Rider ships its own support. Check that `TArray`, `TMap`, `FString` and `FName` display correctly on day one. If they do not, the natvis file is not loaded. Fix the setup before you debug anything else.

Write natvis entries for your own core types. A visualizer for a handle type or an inventory slot saves minutes in every session. A small example follows.

```xml
<AutoVisualizer xmlns="http://schemas.microsoft.com/vstudio/debugger/natvis/2010">
  <Type Name="FInventorySlot">
    <DisplayString>{{ Item={ItemId} Count={Count} }}</DisplayString>
    <Expand>
      <Item Name="ItemId">ItemId</Item>
      <Item Name="Count">Count</Item>
      <Item Name="Durability">Durability</Item>
    </Expand>
  </Type>
</AutoVisualizer>
```

Add the file to your project so the debugger finds it. Keep it under version control next to the types it describes.

### A debugger quirk worth knowing

A 2024 commenter quoted an engine comment about `__debugbreak()`. Epic places a `__nop()` before it on Windows. The comment says Visual Studio's debug engine can silently swallow an explicit breakpoint while you single-step. An assertion can then look as though it never fired. The commenter did not know whether newer Visual Studio versions still have the bug. The practical lesson stands. When an assertion seems to vanish during stepping, run to it instead of stepping onto it. [HN on the nop before debugbreak](https://news.ycombinator.com/item?id=39183867)

## check, verify and ensure

Unreal's assertion macros are the first line of defense against bad state. A 2020 commenter argued that Unreal relies on heavy assertions more than on unit tests. A 2022 commenter called `check` a favorite low-key feature. With a debugger attached, it breaks at the failing line and lets you continue. Without a debugger, it goes through the engine's error handling. The crash then reaches your error monitoring tools. [HN on assertions in Unreal](https://news.ycombinator.com/item?id=25562343) · [HN on check breaking into the debugger](https://news.ycombinator.com/item?id=31906083) · [Unreal Engine docs on asserts](https://dev.epicgames.com/documentation/en-us/unreal-engine/asserts-in-unreal-engine)

Choose the macro by what should happen in a player's build.

- **`check(expr)` and `checkf(expr, fmt, ...)`** halt the program when the condition fails. Shipping builds compile them out by default. Use them for invariants whose failure means memory is already wrong.
- **`verify(expr)`** always evaluates the expression. It only halts in builds where checks are enabled. Use it when the expression has a side effect you need in every build.
- **`ensure(expr)` and `ensureMsgf(expr, fmt, ...)`** report a failure and continue. The engine records a call stack the first time each `ensure` fails. Later failures at the same site stay quiet. Use them for states the game can survive.
- **`ensureAlways`** reports every failure. Use it sparingly. A hot path can flood the log.
- **`checkSlow`** runs only in debug builds. Use it for expensive checks inside tight loops.

`ensure` returns the value of its condition. That return value lets you recover in the same line.

```cpp
void UInventoryComponent::RemoveItem(const FItemHandle Handle, int32 Count)
{
    FInventorySlot* Slot = FindSlot(Handle);
    if (!ensureMsgf(Slot, TEXT("RemoveItem on unknown handle %s"), *Handle.ToString()))
    {
        return; // Survive in the field. The ensure still reports the bug.
    }
    check(Count > 0); // A negative count means a caller bug we must not mask.
    Slot->Count = FMath::Max(0, Slot->Count - Count);
}
```

The editor pays for fatal assertions. A 2022 commenter quoted the author of an experimental Rust binding for Unreal. That author said a failed assert or a null pointer in C++ can crash the whole editor. The author's binding caught panics and exited play mode instead. You cannot get that guarantee from C++. You can reduce the damage. Prefer `ensure` in editor-only tool code. A tool bug should not cost a designer an hour of unsaved work. [HN on asserts and nullptr crashing the editor](https://news.ycombinator.com/item?id=32719105)

Some crashes come from C++ itself. A 2022 commenter showed a classic one. Code takes a pointer to a `TArray` element and then adds to the array. The array reallocates. The pointer now points into freed memory. The result is an access violation or a silent memory stomp. Store indices or handles instead of element pointers across any call that can grow the container. [HN on TArray reallocation bugs](https://news.ycombinator.com/item?id=31066876) · [Unreal C++ idioms](05-unreal-cpp-idioms-and-tooling.md)

Hot reload causes another class of strange crashes. A 2024 commenter said the old Hot Reload system could corrupt in-memory and even saved `UObject` data. The commenter said Live Coding can cause the same problems with object reinstancing turned on. When a crash makes no sense after a live patch, restart the editor and reproduce it from a clean start. [HN on hot reload corrupting UObjects](https://news.ycombinator.com/item?id=38860572)

## Logs and verbosity

Logs are the cheapest debugging tool that works on a player's machine. Give each system its own log category. A category lets you raise verbosity for one system without drowning in the rest. [Unreal Engine docs on logging](https://dev.epicgames.com/documentation/en-us/unreal-engine/logging-in-unreal-engine)

```cpp
// MyGameLog.h
DECLARE_LOG_CATEGORY_EXTERN(LogMyInventory, Log, All);

// MyGameLog.cpp
DEFINE_LOG_CATEGORY(LogMyInventory);

// Usage
UE_LOG(LogMyInventory, Verbose, TEXT("Split stack %d into %d and %d"), Total, First, Second);
UE_LOG(LogMyInventory, Warning, TEXT("Slot %d overflowed by %d"), SlotIndex, Overflow);
```

The second argument of the declaration is the default verbosity. The third is the compile-time maximum. Raise a category at runtime with the console command `Log LogMyInventory Verbose`. Raise it at startup with `-LogCmds="LogMyInventory Verbose"`. Set a default for a build in the `[Core.Log]` section of an ini file. Recent engine versions also offer structured logging with `UE_LOGFMT`. Check your version before you adopt it.

Follow four rules.

1. Log decisions, not frames. "Picked target X because Y" helps. A line every tick does not.
2. Put an id in every line. A net GUID, an item handle or a player id lets you filter a long log.
3. Use `Warning` and `Error` only for states someone should fix. Teams learn to ignore noisy warnings.
4. Ship the log with every crash report. The last hundred lines usually explain the crash better than the stack.

Logs can also prove that two runs diverged. A Path of Exile developer described how that developer's team debugged lockstep networking. Client and server logged every gameplay decision. Each line updated a running hash. The two sides compared hashes and stopped at the first difference. The team added log lines until the runs matched. Use the same trick for replication or replay bugs in Unreal. [HN on hashing logs to find divergence](https://news.ycombinator.com/item?id=14808029)

## Visual Logger and Gameplay Debugger

Text logs lose spatial context. The Visual Logger records shapes, locations and text per actor per frame. You scrub through the recording in the editor afterwards. AI and movement bugs become much easier to read. Use `UE_VLOG` for text and `UE_VLOG_LOCATION` or the shape macros for geometry. Record a session with the `VisLog` console command or from the Visual Logger window. [Unreal Engine docs on the Visual Logger](https://dev.epicgames.com/documentation/en-us/unreal-engine/visual-logger-in-unreal-engine)

```cpp
void AEnemyController::ChooseTarget()
{
    AActor* Best = EvaluateTargets();
    UE_VLOG(this, LogMyAI, Log, TEXT("Chose %s"), *GetNameSafe(Best));
    if (Best)
    {
        UE_VLOG_LOCATION(this, LogMyAI, Log, Best->GetActorLocation(), 30.f, FColor::Red, TEXT("target"));
    }
}
```

The Gameplay Debugger shows live state over the game view. It has categories for AI, behavior trees, perception, navmesh and abilities. The default key opens it in a running session. You can add your own categories for your systems. Use the Gameplay Debugger to look at state now. Use the Visual Logger to look at state over time. [Unreal Engine docs on the Gameplay Debugger](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-gameplay-debugger-in-unreal-engine)

## Console commands, variables and cheats

Every debug switch your team needs should be a console variable or a console command. QA can then toggle it in any non-shipping build without a recompile.

```cpp
static TAutoConsoleVariable<int32> CVarInventoryDebug(
    TEXT("mygame.Inventory.Debug"),
    0,
    TEXT("1 draws slot contents above pickups. 2 also logs every transfer."),
    ECVF_Cheat);

static FAutoConsoleCommandWithWorldAndArgs CmdGiveItem(
    TEXT("mygame.GiveItem"),
    TEXT("mygame.GiveItem <ItemId> <Count>"),
    FConsoleCommandWithWorldAndArgsDelegate::CreateStatic(
        [](const TArray<FString>& Args, UWorld* World)
        {
            // Parse the arguments and grant the item to the first local player.
        }));
```

The `ECVF_Cheat` flag keeps a variable out of shipping builds. Gameplay cheats belong in a `UCheatManager` subclass. Mark each cheat function with `UFUNCTION(Exec)`. Set the cheat class on your player controller. Cheats then run only where the engine allows them. Write cheats that set up hard-to-reach states. "Give all keys", "skip to boss phase two" and "set network lag to 200 ms" each save QA hours. The built-in `stat unit`, `stat fps` and `stat game` commands answer the first performance question before you open a profiler. See [profiling with Unreal Insights](11-profiling-with-unreal-insights.md) for deeper work.

## Debugging Blueprints

Blueprints have their own debugger. Set a breakpoint on a node with F9. Execution pauses when the node runs. Hover pins to see values. The Blueprint Debugger window shows watched values and the Blueprint call stack. A 2019 commenter praised the way Blueprints let you watch the flow of execution light up in the graph. [HN on watching Blueprint execution](https://news.ycombinator.com/item?id=18876970) · [Unreal Engine docs on the Blueprint Debugger](https://dev.epicgames.com/documentation/en-us/unreal-engine/blueprint-debugger-in-unreal-engine)

Blueprints have gaps too. A 2020 commenter believed UE4 did not let you modify Blueprints inside a running game. Compiling a Blueprint during play in the editor changes behavior in ways that are easy to misread. Stop the session, compile and restart when a fix seems not to apply. [HN on editing Blueprints during play](https://news.ycombinator.com/item?id=23257048)

Use the Blueprint diff tool when a bug appeared between two revisions. A 2022 commenter called it frequently overlooked. It compares two versions of a Blueprint graph from source control inside the editor. Merging Blueprints is still mostly manual. Exclusive checkout avoids most of the need. [HN on the Blueprint diff tool](https://news.ycombinator.com/item?id=30962469) · [version control](16-version-control-for-large-assets.md)

When a crash happens inside Blueprint code, the native stack shows the virtual machine frames. Those frames tell you little. Unreal usually writes the Blueprint script call stack to the log in development builds. Look for the Blueprint function names in the log. Then open the graph and set a breakpoint upstream.

## Debug the cooked build too

Some bugs only exist in a cooked build. Assets load from pak files instead of loose packages. Editor-only data is gone. Initialization order changes. A bug that never appears in the editor can crash a packaged build on its first frame. Keep a Development cooked build of the current main stream available to every programmer.

Attach the debugger to a packaged build the same way you attach to any process. Use the symbols the build farm archived for that build. When the crash happens during startup, attach before the engine starts. Unreal supports a command line switch that makes the process wait for a debugger. The switch name has varied across versions. Search the core module for "WaitForDebugger" to confirm it in your engine. Visual Studio's child process debugging tools are another option.

Reproduce QA bugs with the build QA used. A fresh local build from a newer changelist hides as many bugs as it reveals. Record the changelist and build id in the window title or the in-game version string. Ask QA to include a screenshot of that string with every report.

Test builds sit between Development and Shipping. They keep some logging and console access with shipping-level optimizations. Use them to chase bugs that only appear with full optimization. A timing bug or an uninitialized variable often hides in Development and surfaces in Shipping.

## Debug symbols for every build

A crash report is only useful when you can turn addresses into function names and line numbers. That requires the exact symbol files for the exact build. Archive the PDB files for every build that leaves the build farm. That includes internal QA builds. Store them on a symbol server or in an object store keyed by build id. Keep them for as long as that build can crash on a player's machine.

Unreal's packaging settings include an option to include debug files with the build. Do not ship PDBs to players. They make reverse engineering easier and add size. Keep them private. Upload them to your crash reporting service instead.

A 2024 commenter explained why games need a different approach from server software. You cannot ship symbols to players' computers. Unreal's crash reporter can send a compact format with module offsets per stack frame. You can recover a function and line for each frame from it. The commenter said a minidump is still preferred. The stack variables in a minidump give extra hints about the cause. [HN on the Unreal crash reporter format](https://news.ycombinator.com/item?id=40174816)

## CrashReportClient and minidumps

Unreal includes a crash reporter called CrashReportClient. It starts after a crash. It collects the minidump, the log and a context file. It then asks the player whether to send them. Enable it in the project's packaging settings. Point it at your own endpoint with the `DataRouterUrl` setting in the `[CrashReportClient]` section of the engine ini. [Unreal Engine docs on crash reporting](https://dev.epicgames.com/documentation/en-us/unreal-engine/crash-reporting-in-unreal-engine)

```ini
; Config/DefaultEngine.ini
[CrashReportClient]
DataRouterUrl="https://crashes.example.com/api/unreal/upload"
```

Writing your own uploader is an old habit. A 2025 commenter said games commonly installed their own unhandled exception filter and uploaded minidumps themselves. The commenter thought Unreal might still work that way. Unreal's crash handling does run inside the process. The upload happens in the separate client. [HN on minidump uploaders in games](https://news.ycombinator.com/item?id=44082526)

Several commercial services accept Unreal crash uploads. BugSplat, Sentry and Backtrace each document an Unreal integration. Most use the `DataRouterUrl` route or their own plugin. Pick one by three tests. Does it symbolicate Windows minidumps on the server with your PDBs? Does it group crashes by a stable signature? Does it keep the log and the context file next to the dump? Read the vendor's current Unreal guide before you commit. Their setup steps change with engine versions.

Reading a raw minidump is slow work. A developer building a Windows crash tool described the problem in 2026. WinDbg shows exception codes, hex offsets and a wall of system frames. Finding the first frame from your own code takes a long time. That developer's tool parsed Unreal crash folders including the `CrashContext.runtime-xml` file. It dimmed engine frames and showed whether each PDB matched. You can apply the same triage by hand. Check the PDB match first. Then find the first frame in your module. Then read the log. [HN on minidump triage for Unreal](https://news.ycombinator.com/item?id=47218571)

### A crash triage routine

1. Group crashes by signature. Work on the largest group first.
2. Check the build id and the symbol match. An unsymbolicated stack is not evidence.
3. Read the last part of the log. Look for an `ensure`, a load failure or a warning just before the crash.
4. Find the first frame in your own code. Read the code around it with the crash locals open.
5. Look at hardware and driver data across the group. A crash that only hits one CPU or GPU family is a different problem.
6. Write a test or a cheat that reproduces the state. Then fix the bug.

### When the hardware is the bug

Step five matters more than it seems. In 2024 a RAD Game Tools engineer described the Oodle decompression failures on Intel 13th and 14th generation desktop CPUs. For months the team suspected a rare decoder bug. Statistics from Epic's Fortnite crash reports showed the failures clustered on specific CPUs. The engineer also linked a second mystery. Unreal games on the same machines reported spurious "out of video memory" errors from the graphics driver. The same workaround fixed both. A 2022 commenter had a related story. The editor crashed on every launch on the commenter's new machine until the commenter lowered the machine's DDR5 memory speed. [HN on Epic crash statistics and Intel CPUs](https://news.ycombinator.com/item?id=44243422) · [HN on spurious out-of-memory errors on the same machines](https://news.ycombinator.com/item?id=39485031) · [HN on DDR5 memory speed and editor crashes](https://news.ycombinator.com/item?id=33763753)

Collect CPU model, GPU model, driver version and memory configuration with every report. Without that data you cannot see a hardware cluster. You will chase a bug that is not in your code.

## GPU crashes and device removed errors

A GPU crash usually appears as a device removed or device hung error on Direct3D 12. The CPU stack points at the place where the engine noticed the failure. That place is rarely the cause. The GPU may have faulted many commands earlier.

Use breadcrumbs to find the real command. Direct3D 12 offers Device Removed Extended Data, known as DRED. DRED records which commands the GPU finished and which page fault address it hit. NVIDIA's Aftermath library records similar markers on NVIDIA hardware. Unreal can enable GPU crash breadcrumbs and these vendor tools through command line switches and console variables. The switch names have changed between UE 5.x releases. Search the RHI module for "GPUCrash" and "DRED" in your engine version. Do not rely on a name from an old forum post.

Run this routine when GPU crash reports arrive.

1. Split the reports by GPU vendor and driver version. A cluster on one driver is often a driver bug. Test the newest driver first.
2. Enable breadcrumbs in a QA build. Reproduce the crash. Read the last completed pass in the breadcrumb output.
3. Check the pass for resource lifetimes. A texture freed while a pass still reads it causes many faults.
4. Disable the suspect feature with its console variable. A crash that stops when a feature is off has a narrow search space.
5. Watch for timeouts. A very long shader on a weak GPU can trigger the operating system's GPU timeout. That looks like a crash. The fix is a cheaper shader or a smaller dispatch.

Some players report crashes that trace back to unstable hardware. A 2025 commenter said friends with certain AMD CPUs saw constant crashes in Unreal games for two years. Treat such reports as data. Look at the hardware breakdown before you assume an engine or game bug. [HN on Unreal game crashes clustered by CPU](https://news.ycombinator.com/item?id=45936389) · [rendering, Nanite and Lumen](10-rendering-materials-nanite-and-lumen.md)

## Lessons from an engineering firefighter

In 2018 an engineer with nine years of professional Unreal experience published "Confessions of an Unreal Engine 4 Engineering Firefighter". The engineer described being the person Los Angeles studios called when nobody could solve an Unreal problem. The essay reached the Hacker News front page in 2018 and again in 2021. A commenter quoted the essay's opening lines and summarized the author's role as "that guy you call". [HN on the author's role](https://news.ycombinator.com/item?id=16778423) · [HN on the 2018 discussion](https://news.ycombinator.com/item?id=26774253)

The most technical story in the thread came from a reader who quoted it. A studio had a months-long audio problem. The author arrived a few weeks before release. The author cleaned unneeded cache files out of the source control server. The audio issue went away. A reply from the author said engineers had not been assigned to the project at all. The author estimated that 20% of their work was novel technical problems. The other 80% was culture and professionalism. [HN on the source control cleanup that fixed audio](https://news.ycombinator.com/item?id=16780324) · [HN from the author on the 80% that is culture](https://news.ycombinator.com/item?id=16780399)

Other readers took practical lessons from the essay. One said the most common failure that reader saw was underpowered hardware. Accountants could total the hardware cost easily. Lost engineering time was invisible. Another reader in 2021 listed the essay's advice on source control, smaller commits with real descriptions and listening to the lead engineer about hardware. A games engineer in the same thread explained why Unreal source control is hard. The engine produces many intermediate files. Teams also check in compiled editor binaries for artists. Deciding what belongs in the depot takes discipline. [HN on underpowered hardware](https://news.ycombinator.com/item?id=16779471) · [HN listing the essay's advice](https://news.ycombinator.com/item?id=26772735) · [HN on intermediate files and checked-in binaries](https://news.ycombinator.com/item?id=26773932)

The debugging lesson is simple. Many "engine bugs" are environment bugs. Before you step through engine code, check the boring things. Are generated files in source control? Is the derived data cache shared and healthy? Are all machines on the same engine build? Is the hardware adequate for the content? The firefighter's audio fix took no debugger at all. See [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md) and [team workflow and production](27-team-workflow-and-production.md) for the process side.

## Review checklist

- Does every programmer launch the editor from the IDE with DebugGame Editor?
- Do Unreal containers display correctly in the debugger?
- Does CI reject submitted optimization-disable macros?
- Do invariants use `check`? Do survivable states use `ensure`?
- Does every system have its own log category?
- Do QA builds expose console variables and cheats for hard-to-reach states?
- Are PDBs archived for every build that leaves the farm?
- Does every crash report include the log, the build id and hardware data?
- Can a QA build enable GPU breadcrumbs without a recompile?
- Has someone checked the environment before anyone blames the engine?
