# Unreal C++ idioms and tooling

[Back to the guide](index.md)

An experienced C++ programmer opens an Unreal project and finds a language that looks familiar and behaves differently. The containers are `TArray` and `TMap`. The strings come in three types. Exceptions are off. A header tool reads your code before the compiler does. The IDE struggles to keep up. This chapter covers the daily idioms and the tools around them: the coding standard, containers, strings, delegates, smart pointers, assertions, logging, IDE choice, Live Coding and build times. The evidence comes from Hacker News threads between 2014 and 2026, plus Epic's documentation. The object model behind `UObject` pointers is in [UObject, reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md).

## Unreal C++ is not standard C++

Commenters describe the gap in strong terms. A 2023 commenter said Unreal C++ is so heavily modified that it often does not feel like C++. The same commenter felt odd on the rare occasions they used anything from `std::`. A 2025 commenter warned that "stick to the STL" advice does not survive contact with Unreal. The engine does not use the STL at all. Matching the house style of a large existing codebase is the real constraint. A 2026 commenter went further. That commenter thought deep C++ expertise could even hurt at first. The macro-heavy style surprises people who know the standard well. A 2025 commenter took a milder view. The language felt modern enough with smart pointers. The engine's standard library replacement was solid. Only the macros still felt hacky. [HN on Unreal C++ not feeling like C++](https://news.ycombinator.com/item?id=37481890) · [HN on why STL advice does not apply](https://news.ycombinator.com/item?id=45268868) · [HN on macro-heavy legacy code](https://news.ycombinator.com/item?id=47705446) · [HN on a solid standard library replacement](https://news.ycombinator.com/item?id=45276138)

The reasons are historical. A 2015 commenter listed the usual ones. STL implementations once varied widely in quality between platforms. Engine teams wanted control over every instruction and every allocation. Heavy template code compiled slowly and produced unreadable errors. A 2014 commenter reviewing the UE4 source noted that everything from pairs to maps is reimplemented. That commenter linked an Epic employee's answer on the question. A 2019 commenter added that the built-in garbage collection in the macro system would upset developers who rely on `shared_ptr` and `unique_ptr`. [HN on why game engines avoided the STL](https://news.ycombinator.com/item?id=8942353) · [HN on reimplemented containers](https://news.ycombinator.com/item?id=8697212) · [HN on containers far from modern C++](https://news.ycombinator.com/item?id=18881366)

Epic's own position has moved. The current coding standard lists the historical reasons for avoiding the C and C++ standard libraries. The standard then says the standard library has matured. Where a standard feature gives better results, the standard prefers it. The page names `<atomic>` and `<type_traits>` as idioms for new code. The page also asks developers not to mix engine idioms and standard idioms in the same API. Read the section before you argue about `std::` in a code review. [Unreal Engine docs on the Epic C++ coding standard](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)

Exceptions and RTTI are the other big difference. A 2025 commenter noted that Unreal, like many games, compiles without exceptions. A 2018 commenter learning Unreal for a plugin job found exceptions disabled by default. A 2015 commenter reported that the build tool disabled both RTTI and exceptions. That commenter found third-party library integration harder as a result. A 2020 commenter cited Tim Sweeney on the cost. Turning off the possibility of exceptions in one codebase made the generated code about 15 percent faster. No exception was ever thrown. [HN on compiling without exceptions](https://news.ycombinator.com/item?id=46184593) · [HN on exceptions disabled by default](https://news.ycombinator.com/item?id=18753180) · [HN on RTTI and exceptions in the build tool](https://news.ycombinator.com/item?id=9696536) · [HN on the cost of enabled exceptions](https://news.ycombinator.com/item?id=22302970)

A third-party library that throws needs a boundary. Put the library in its own module. Turn exceptions on for that module only. Catch every exception inside the module. Return error codes or `TOptional` and `TValueOrError` results to the rest of the game.

```csharp
// ThirdPartyWrapper.Build.cs (sketch)
public class ThirdPartyWrapper : ModuleRules
{
    public ThirdPartyWrapper(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        bEnableExceptions = true;   // this module only; nothing may escape it
        bUseRTTI = false;           // keep off unless the library truly needs dynamic_cast
        PublicDependencyModuleNames.AddRange(new[] { "Core" });
    }
}
```

Module rules are covered in [UBT, UHT, modules and plugins](14-ubt-uht-modules-and-plugins.md).

When you port a standard C++ helper into game code, translate the vocabulary first. The table below lists the usual pairs. The engine type is the default in game modules. The standard type stays acceptable inside a self-contained library module.

| Standard C++ | Engine equivalent | Note |
|---|---|---|
| `std::vector<T>` | `TArray<T>` | `TArray` can be a `UPROPERTY`. |
| `std::unordered_map<K, V>` | `TMap<K, V>` | Keys need `GetTypeHash`. |
| `std::unordered_set<T>` | `TSet<T>` | Same hashing rule. |
| `std::string` | `FString` | Use `FText` for player-facing text. |
| `std::function<R(Args...)>` | `TFunction<R(Args...)>` or a delegate | Delegates support weak binding. |
| `std::optional<T>` | `TOptional<T>` | Check reflection support in your version. |
| `std::unique_ptr<T>` | `TUniquePtr<T>` | Never for `UObject` types. |
| `std::shared_ptr<T>` | `TSharedPtr<T>` | Not thread safe by default. |
| `dynamic_cast<T*>` | `Cast<T>` | Works for `UObject` types without RTTI. |

Port the vocabulary before you port the logic. A mechanical type swap is easy to review. A swap mixed with behavior changes is not.

## The coding standard in practice

The Epic coding standard is long. A team gets most of the value from a short subset. The type prefixes come first. `U` marks a `UObject` subclass. `A` marks an actor. `F` marks a plain struct or class. `T` marks a template. `E` marks an enum. `I` marks an interface. `S` marks a Slate widget. UHT relies on some prefixes. A `UObject` subclass without the `U` prefix fails to compile. Booleans start with `b`, such as `bIsDead`. Out parameters start with `Out`. [Unreal Engine docs on the Epic C++ coding standard](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)

The standard also takes positions on modern C++ features. Use `nullptr`. Use `override` and `final`. Use range-based `for`. Restrict `auto` to lambdas, verbose iterator types and a few similar cases. Use explicit lambda captures instead of `[&]` or `[=]`. The explicit capture rule matters more in Unreal than elsewhere. A default capture can quietly copy a raw `UObject` pointer into a callback that outlives the object.

Adopt the engine's formatting and naming in game code. Engine code and game code then read the same. New hires who know Unreal can read your code on day one. Put project-specific rules in a short document next to the standard. Typical project rules cover module boundaries and the policy on `std::` in game modules. Another common rule names the systems allowed to use `TSharedPtr`.

## Containers

`TArray`, `TMap` and `TSet` are the workhorses. All three can be `UPROPERTY` members. All three are understood by the garbage collector, the serializer and Blueprint when the element type is reflected. `std::vector` and `std::unordered_map` have none of those integrations. [Unreal Engine docs on containers](https://dev.epicgames.com/documentation/en-us/unreal-engine/containers-in-unreal-engine)

The classic `std::vector` pitfalls still apply. A 2022 commenter gave the canonical example. Take a pointer to an element. Add an element. The array may reallocate. Writing through the old pointer then corrupts memory or crashes. The commenter suggested code style policies as the defense. A 2024 commenter added a safety note. The engine's containers run bounds checks in most game builds. The commenter judged the cost well worth the bugs it catches. [HN on pointer invalidation in TArray](https://news.ycombinator.com/item?id=31066876) · [HN on bounds-checked containers](https://news.ycombinator.com/item?id=42155365)

Learn a handful of idioms that differ from the standard library:

```cpp
TArray<FHitResult> Hits;
Hits.Reserve(16);                               // avoid repeated growth in hot paths

// Order does not matter: O(1) removal by swapping with the last element.
Enemies.RemoveAtSwap(Index);

// Find by predicate instead of hand-written loops.
const FInventorySlot* Slot = Slots.FindByPredicate(
    [&ItemId](const FInventorySlot& S) { return S.ItemId == ItemId; });

// Stack storage for small, short-lived arrays.
TArray<AActor*, TInlineAllocator<8>> Nearby;

// Maps: Find returns a pointer or nullptr. FindOrAdd inserts a default.
if (int32* Count = KillsByWeapon.Find(WeaponId)) { ++*Count; }
KillsByWeapon.FindOrAdd(WeaponId) += 1;
```

Three rules prevent most container bugs. Never keep a pointer or reference into a `TArray` across a call that may add or remove elements. Never modify a container while iterating it with a range-based `for`. Give every custom key type for `TMap` or `TSet` an equality operator and a `GetTypeHash` overload.

## FString, FName and FText

Unreal has three string types. Each has one job. [Unreal Engine docs on string handling](https://dev.epicgames.com/documentation/en-us/unreal-engine/string-handling-in-unreal-engine)

| Type | Use for | Avoid for |
|---|---|---|
| `FString` | Mutable text. Building paths. Debug output. File contents. | Identifiers compared often. Anything a player reads. |
| `FName` | Identifiers. Asset names. Socket names. Gameplay tags under the hood. Map keys. | Arbitrary or unbounded strings. |
| `FText` | Anything a player reads. Localized and culture-aware. | Keys and identifiers. |

`FName` deserves extra care. An `FName` stores an index into a global name table. Comparison is cheap. Creation is not free. The name table keeps every unique name for the life of the process. A 2024 engineer who fixed bugs on several UE4 and UE5 projects listed "keeping an eye on FName creation" among the issues that engineer had to fix. The usual mistake builds `FName` values from runtime data such as player names, chat text or generated identifiers. Each unique value grows the table permanently. Use `FName` for a bounded vocabulary. Use `FString` for open-ended data. [HN on watching FName creation](https://news.ycombinator.com/item?id=41340615)

`FText` carries localization data. Build player-facing text with `LOCTEXT` or `NSLOCTEXT` and with `FText::Format`. Do not concatenate `FString` values for a UI label. Concatenated strings cannot be translated properly. The `TEXT()` macro wraps string literals to the engine's character type. Use `TEXT()` on every literal passed to an engine API.

## Delegates

Delegates are Unreal's callbacks. Delegates come in a few kinds. [Unreal Engine docs on delegates and lambda functions](https://dev.epicgames.com/documentation/en-us/unreal-engine/delegates-and-lambda-functions-in-unreal-engine)

- **Single-cast delegates** call one function. Use them for a callback with one owner, such as "call me when this load finishes."
- **Multicast delegates** call many functions. Use them for events such as "health changed."
- **Dynamic delegates** go through reflection. Blueprint can bind to dynamic delegates. The binding is slower and can be serialized. A dynamic multicast delegate marked `BlueprintAssignable` becomes an event a designer can bind in Blueprint.
- **Events** are multicast delegates that only the declaring class may broadcast. Newer code often uses a plain multicast delegate with a clear owner instead.

Binding style decides safety. Bind to a `UObject` with `BindUObject` or `AddUObject`. Those bindings hold a weak reference. The engine skips the call after the object dies. Bind a lambda with `CreateWeakLambda` or `AddWeakLambda` when the lambda touches a `UObject`. A raw lambda that captures `this` is the bug from the previous chapter in a new form. The coding standard mentions `BindWeakLambda` for the same reason.

```cpp
// Native multicast for C++ listeners.
DECLARE_MULTICAST_DELEGATE_OneParam(FOnWaveStarted, int32 /*WaveIndex*/);

// Dynamic multicast for Blueprint listeners.
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnWaveStartedBP, int32, WaveIndex);

// Safe bindings.
WaveSubsystem->OnWaveStarted.AddUObject(this, &UMusicDirector::HandleWaveStarted);
WaveSubsystem->OnWaveStarted.AddWeakLambda(this, [this](int32 Wave)
{
    CurrentIntensity = FMath::Min(1.f, Wave * 0.1f);
});

// Always unbind in EndPlay or Deinitialize when the source outlives the listener.
WaveSubsystem->OnWaveStarted.RemoveAll(this);
```

Delegates are cheap to add and hard to trace. Keep each multicast delegate on the object that owns the event. Name delegates `On` plus a past-tense verb. Document who broadcasts and on which thread.

## Engine smart pointers versus UObject pointers

Unreal has two memory systems. `UObject` instances belong to the garbage collector. Everything else follows normal C++ ownership. The engine provides `TSharedPtr`, `TSharedRef`, `TWeakPtr` and `TUniquePtr` for the second system. Slate, the editor's UI framework, uses `TSharedRef` heavily. [Unreal Engine docs on smart pointers](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-pointers-in-unreal-engine)

Never mix the two systems on one object. A `TSharedPtr<UObject>` is a bug. The garbage collector does not know about the shared pointer. The shared pointer will try to delete memory the collector owns. Use `TObjectPtr`, `TWeakObjectPtr` and `TStrongObjectPtr` for `UObject` types. Use the engine smart pointers for plain C++ types.

A 2024 commenter described two more traps with the engine smart pointers. `TSharedPtr` uses reference counting. A cycle of shared pointers leaks. Nothing in the engine detects the leak. The second trap hit that commenter's teams on two projects. The default `TSharedPtr` mode is not thread safe. `std::shared_ptr` uses atomic counts by default. A developer who assumes the same behavior shares a `TSharedPtr` between the game thread and a worker. The counts then corrupt under load. Epic's documentation confirms that the default mode is single-threaded. The documentation lists `ESPMode::ThreadSafe` variants for cross-thread use. [HN on shared pointer cycles and thread modes](https://news.ycombinator.com/item?id=41350374)

```cpp
// Data shared between the game thread and a background task.
using FNavQueryResultPtr = TSharedPtr<FNavQueryResult, ESPMode::ThreadSafe>;

// Break cycles with a weak back-reference.
class FQuestNode : public TSharedFromThis<FQuestNode>
{
    TArray<TSharedPtr<FQuestNode>> Children;
    TWeakPtr<FQuestNode> Parent;     // weak: a parent owns children, not the reverse
};
```

Check whether your engine version changed the default thread mode before relying on either behavior.

## check, verify and ensure

Unreal replaces `assert` with three families of macros. Epic's assertion page describes them. `check` halts when the expression is false. `check` compiles out of shipping builds by default. The expression inside `check` does not run in builds where checks are disabled. `verify` behaves like `check` but always evaluates its expression. `ensure` reports the failure, logs a call stack and lets execution continue. [Unreal Engine docs on asserts](https://dev.epicgames.com/documentation/en-us/unreal-engine/asserts-in-unreal-engine)

Pick by consequence:

- Use `check` for a programmer error that leaves the program in an invalid state. A null subsystem that the module guarantees is an example.
- Use `verify` when the expression has a side effect you need in every build.
- Use `ensure` for a recoverable surprise. A missing optional asset reference is an example. Return early after an `ensure` fails.
- Use plain `if` checks with logging for anything that data or players can trigger. A designer typo should never crash a build.

```cpp
if (!ensureMsgf(WaveSet, TEXT("%s has no WaveSet assigned"), *GetName()))
{
    return;   // keep running; the ensure has already reported once
}
check(IsInGameThread());   // a programmer error if this ever fails
```

Never put required work inside `check`. The work disappears in builds where checks compile out. The bug then appears only in shipping.

## Logging categories

Give every module its own log category. A category lets you filter output and raise verbosity for one system at a time. [Unreal Engine docs on logging](https://dev.epicgames.com/documentation/en-us/unreal-engine/logging-in-unreal-engine)

```cpp
// MyGameLog.h
DECLARE_LOG_CATEGORY_EXTERN(LogBeaconWaves, Log, All);

// MyGameLog.cpp
DEFINE_LOG_CATEGORY(LogBeaconWaves);

// Usage
UE_LOG(LogBeaconWaves, Verbose, TEXT("Spawning wave %d with %d enemies"), WaveIndex, Count);
UE_LOG(LogBeaconWaves, Warning, TEXT("Spawn point %s is blocked"), *Point->GetName());
```

Raise verbosity at runtime from the console with a command such as `Log LogBeaconWaves Verbose`. Use the `-LogCmds` command-line argument for a test run. Keep `Verbose` and `VeryVerbose` messages out of hot loops even when compiled in. String formatting still costs time when the category is enabled. Newer engine versions add structured logging macros. Check the logging page for your version before adopting them. Logs feed crash analysis in [debugging and crash analysis](23-debugging-and-crash-analysis.md).

## Debugging optimized code

Unreal game code usually runs in the `Development` configuration. That configuration optimizes the code. A 2024 engineer described the result plainly. Variables vanish in the debugger. Single stepping jumps around. Inlined functions cannot take breakpoints. Some sessions end in the disassembly view. [HN on debugging optimized Unreal builds](https://news.ycombinator.com/item?id=41340615)

Three tools reduce the pain. First, build the `DebugGame` configuration. `DebugGame` leaves the engine optimized and builds your game modules without optimization. The editor stays fast. Your code becomes steppable. Second, turn optimization off for one file while you chase a bug. The engine provides macros for that purpose. The macro names changed during UE5. Recent versions use `UE_DISABLE_OPTIMIZATION` and `UE_ENABLE_OPTIMIZATION`. Older versions used `PRAGMA_DISABLE_OPTIMIZATION`. Check your version and never commit the macros. Third, make sure the debugger uses the engine's type visualizers. The engine source includes visualizer files for Visual Studio. The visualizers display `FString`, `FName` and `TArray` values in readable form. Rider ships its own support. [Unreal Engine docs on build configurations](https://dev.epicgames.com/documentation/en-us/unreal-engine/build-configurations-reference-for-unreal-engine)

## Choosing an IDE

Visual Studio is the default on Windows. Epic documents its setup for Unreal. The other options have strong followers. [Unreal Engine docs on Visual Studio setup](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)

Rider has the most enthusiastic reports on HN. A 2022 commenter found code inspection and refactoring fast in Rider where Visual Studio was slow. The same commenter valued seeing which Blueprints override a `UPROPERTY` or implement an event. A 2023 commenter said Rider was the only IDE where their team got Unreal code completion working properly. That commenter noted that CLion focuses on CMake. Unreal does not use CMake. A 2025 commenter still found Rider much faster than Visual Studio on the engine codebase. [HN on Rider's Unreal integration](https://news.ycombinator.com/item?id=31066411) · [HN on code completion that works](https://news.ycombinator.com/item?id=37415561) · [HN on Rider speed in 2025](https://news.ycombinator.com/item?id=45984551)

Visual Studio keeps two strengths. A 2023 commenter who liked a faster editor stayed tied to Visual Studio for its debugger. Memory breakpoints were the deciding feature. A 2025 commenter working in console development described the platform tools. Console SDK tooling targets Visual Studio. JetBrains tools had only rudimentary console support with no debugging at the time. Visual Assist adds faster navigation on top of Visual Studio. A Visual Assist developer recommended it in a 2023 thread. Plan on Visual Studio for console debugging even if most code is written elsewhere. [HN on the Visual Studio debugger](https://news.ycombinator.com/item?id=34239513) · [HN on console tooling and Visual Studio](https://news.ycombinator.com/item?id=42641249) · [HN on Visual Assist](https://news.ycombinator.com/item?id=37512066)

VS Code and clangd work with effort. Unreal added VS Code project generation back in 4.18 according to a 2017 commenter quoting the release notes. A 2026 commenter reported that clangd can index the whole engine. The commenter needed a fixed `compile_commands.json` and about 32 GB of RAM. A 2023 thread praised the 10x editor for speed on large Unreal codebases. One user called 10x faster than Visual Studio or Rider. [HN on VS Code project generation](https://news.ycombinator.com/item?id=15563106) · [HN on clangd indexing the engine](https://news.ycombinator.com/item?id=50515919) · [HN on the 10x editor](https://news.ycombinator.com/item?id=34235200)

IntelliSense pain has three causes. The reflection macros confuse parsers. The engine is millions of lines. Unity builds change what each file sees. A 2024 commenter said IntelliSense and clang-based tools are broken with Unreal in practice. The broken tooling made missing includes harder to detect automatically. Expect red squiggles that the compiler disagrees with. Trust the build output over the editor's error list. [HN on broken tooling with unity builds](https://news.ycombinator.com/item?id=40401238)

A reasonable default for a new team follows from these reports. Use Rider or Visual Studio with Visual Assist for daily editing. Keep Visual Studio installed for debugging and console work. Let individuals choose. Standardize the build commands and the debugger setup instead of the editor.

## Live Coding versus Hot Reload

Unreal has had two ways to recompile code while the editor runs. Hot Reload came first. Hot Reload loaded a new module DLL beside the old one. Live Coding replaced Hot Reload as the default in UE5. Live Coding patches functions in place through Live++. Epic's page describes Live Coding as much faster and more flexible. The page explains object reinstancing for structural changes. [Unreal Engine docs on Live Coding](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime)

Practitioners rate Live Coding well for small edits. A 2024 developer working on a UE5 game described the loop. Check out from Perforce. Press F5. Press Ctrl+Alt+F11 to patch. The commenter said the loop works for 98 percent of daily changes. Another 2024 commenter said Live Coding was more stable than the old reload. A third 2024 commenter strongly advised never using the old Hot Reload. That commenter warned that Hot Reload can corrupt in-memory and serialized `UObject` data. [HN on a daily Live Coding loop](https://news.ycombinator.com/item?id=38860726) · [HN on Live Coding replacing Hot Reload](https://news.ycombinator.com/item?id=38858804) · [HN on avoiding Hot Reload](https://news.ycombinator.com/item?id=38860572)

The limits are real. A 2026 commenter listed changes that still need an editor restart. Exposing a C++ property to Blueprint needs one. So does modifying a constructor. Changing function parameters or return types needs one. Adding or removing `UFUNCTION` or `UPROPERTY` macros needs one. A 2022 commenter with years of Unity experience restarted the UE5 editor more often in one week than in years of Unity work. [HN on changes that need a restart](https://news.ycombinator.com/item?id=49927023) · [HN on editor restarts compared with Unity](https://news.ycombinator.com/item?id=31068168)

Write a team rule that matches those limits. Use Live Coding for function bodies and constant tweaks. Close the editor for header changes that touch reflection. Build from the IDE with the editor closed. Reopen the editor. Never save assets after a reload that touched a reflected type. The saved data can carry damage from the reload. Default values on the class default object also behave differently under Live Coding. Epic's page covers the details.

## Compile times and unity builds

Build times shape the whole workflow. Reported numbers vary with hardware and project. A 2023 commenter built UE5 in about 12 minutes on a 32-core Threadripper. Single-file changes in that team's game usually took under 10 seconds. A 2025 commenter reported about 20 minutes for a clean editor build. That build used precompiled headers and adaptive unity builds with optimizations off. Incremental game changes took under 5 seconds. A 2024 commenter called the compile times horrible even at 10 to 15 seconds for a cached build. The wait felt long while chasing one specific issue. [HN on a 12-minute engine build](https://news.ycombinator.com/item?id=37275612) · [HN on clean and incremental build times](https://news.ycombinator.com/item?id=44405559) · [HN on cached builds still feeling slow](https://news.ycombinator.com/item?id=40829669)

Unity builds explain both numbers. UBT merges groups of source files into larger translation units. A 2024 commenter observed groups of roughly 10 to 20 files. UBT also removes recently edited files from the merged units. A 2023 commenter added that UBT treats files checked out in Perforce the same way. Edited files then compile alone for fast iteration. A 2022 commenter warned against turning unity builds off for anything bigger than a toy project. A 2025 commenter measured one engine program. The default hybrid unity build took 148 seconds. A non-unity build with more parallelism took 182 seconds. A single-file change took 10 seconds under unity and 2 seconds without. [HN on how UBT groups files](https://news.ycombinator.com/item?id=40400971) · [HN on checked-out files compiled alone](https://news.ycombinator.com/item?id=37016683) · [HN on keeping unity builds on](https://news.ycombinator.com/item?id=31068620) · [HN on measured unity build trade-offs](https://news.ycombinator.com/item?id=44397303)

Unity builds hide missing includes. A file compiles inside a merged unit because a neighbor included the header it needs. The same file fails alone. A 2024 commenter found this very annoying beyond a handful of developers. Builds passed on one machine and failed on another depending on file grouping. Platform differences made it worse. That team added a mandatory non-unity build before merge. The commenter reported about 20 minutes on a Linux runner. A reply disagreed about the size of the problem. The reply suggested building only the changed files without unity. The same reply said the engine itself builds without unity again after a period when it did not. A 2025 commenter ran a weekly non-unity CI build for the same reason. [HN on unity build breakage in teams](https://news.ycombinator.com/item?id=40401238) · [HN on a lighter non-unity check](https://news.ycombinator.com/item?id=40409105) · [HN on a weekly non-unity build](https://news.ycombinator.com/item?id=44405559)

Choose the policy by team size. A solo developer can live with an occasional include fix. A team of ten should run a non-unity build of changed modules on every merge request. A large team should run a full non-unity build at least nightly. The non-unity switch lives in `BuildConfiguration.xml` or on the UBT command line. Confirm the setting names for your engine version on Epic's build configuration page. [Unreal Engine docs on build configuration](https://dev.epicgames.com/documentation/en-us/unreal-engine/build-configuration-for-unreal-engine)

```xml
<!-- Saved/UnrealBuildTool/BuildConfiguration.xml on a CI agent (sketch) -->
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
  <BuildConfiguration>
    <bUseUnityBuild>false</bUseUnityBuild>
    <bUsePCHFiles>false</bUsePCHFiles>   <!-- also catches includes satisfied only by the PCH -->
  </BuildConfiguration>
</Configuration>
```

Other levers help more than hardware. Keep headers small. Forward-declare classes in headers. Include what you use in source files. Split large modules so a change in one system does not rebuild everything. Distributed compilation and caching belong to [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md).

## AI assistants and the dialect

Code assistants now meet the Unreal dialect daily. A 2021 commenter found GitHub Copilot surprisingly good at producing valid `UPROPERTY` and `UFUNCTION` blocks. That commenter noted Copilot was otherwise weak at C++ syntax. In 2026 a developer who built a UE5 shooter with an agent was asked about the custom dialect. The developer said the agent already understood the UE5 way. Only features newer than the model's training needed a pointer to Epic's documentation. Compiler errors pasted back into the agent were usually fixed at once. Review assistant output against the rules in this chapter and the previous one. Assistants reproduce common patterns. Raw lambda captures of `this` are a common pattern. [HN on Copilot and Unreal macros](https://news.ycombinator.com/item?id=29021656) · [HN on an agent that understood UE5](https://news.ycombinator.com/item?id=46704961)

## Review checklist

- Engine containers, strings and smart pointers are used in game code. Any `std::` use follows the coding standard's guidance.
- No pointer or reference into a `TArray` survives a call that may resize the array.
- `FName` is created only from a bounded vocabulary. Player-facing text uses `FText`.
- Delegates bind weakly to `UObject` listeners. Every listener unbinds in `EndPlay` or `Deinitialize`.
- No `TSharedPtr` holds a `UObject`. Cross-thread shared pointers use `ESPMode::ThreadSafe`.
- `check` holds no required work. Data-driven failures use `ensure` or logging.
- Each module has its own log category.
- Header changes that touch reflection go through a full editor restart.
- CI runs a non-unity build often enough to catch missing includes.
