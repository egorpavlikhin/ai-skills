# C++ and Blueprints

[Back to the guide](index.md)

Every Unreal project splits its logic between native C++ and Blueprint graphs. The split decides your iteration speed, your frame budget, how merges go and who on the team can change behavior without a programmer. This chapter covers where each layer belongs and what the Blueprint VM costs. It also covers the binary asset problem, how to expose C++ to designers and the scripting alternatives practitioners have tried. It ends with a worked refactor of a Blueprint feature into C++. The evidence comes from Hacker News threads between 2014 and 2026. Practitioners in those threads disagree sharply. The chapter explains the conditions under which each position holds. Where a recommendation is the handbook's own synthesis, the text says so.

## What the two layers are

A Blueprint is a UObject class authored as a node graph. The Blueprint compiler turns the graph into bytecode. A virtual machine inside the engine runs that bytecode. Blueprint classes can inherit from C++ classes and from other Blueprint classes. The C++ side gives fine control but a slow compile and reload cycle. The Blueprint side gives a tight feedback loop with results on screen. [HN on Blueprints running in a VM](https://news.ycombinator.com/item?id=31065979) · [HN on the Blueprint intermediate representation](https://news.ycombinator.com/item?id=32070392) · [HN on Blueprint classes inheriting from C++](https://news.ycombinator.com/item?id=22380934) · [Unreal Engine docs on Blueprints](https://dev.epicgames.com/documentation/en-us/unreal-engine/blueprints-visual-scripting-in-unreal-engine)

Nearly every engine node is a thin wrapper over a C++ function. Several practitioners call this one of the best features for learning the engine. You find a node such as a movement helper. You open its source from the editor. You read exactly how Epic implemented it. One commenter recommended Blueprints to programmers for discovery alone. The graph context menu shows what the engine already provides. Without that menu a programmer tends to reimplement a concept the engine already handles better. [HN on stepping into the C++ behind a node](https://news.ycombinator.com/item?id=31065917) · [HN on opening a node's C++ from the editor](https://news.ycombinator.com/item?id=45149063) · [HN on Blueprints for API discovery](https://news.ycombinator.com/item?id=30363859)

Blueprint replaced Kismet, the level-bound visual scripting of Unreal Engine 3. A long-time Kismet user explained the difference. Every Kismet graph belonged to one level. Shared mechanics had to be copied into every level by hand. Blueprint supports classes, components, enums and per-instance parameters in the Details panel. The Level Blueprint still exists for one-off level scripting. That user rarely found the Level Blueprint necessary. [HN on Kismet versus Blueprint](https://news.ycombinator.com/item?id=31070925)

## The 2014 decision that shaped the split

The split dates from the UE4 source release. Tim Sweeney's 2014 post "Why C++ for Unreal 4" announced that C++ would replace UnrealScript for gameplay code. The HN thread on that post is still the best record of the reasons. A developer who shipped two titles on UnrealScript described the worst problem. C++ depended on script and script depended on C++. A careless change could leave the project unable to build. The script IDE always trailed Visual Studio. Remote debugging of script on a target device was missing. [HN on UnrealScript's circular build dependency](https://news.ycombinator.com/item?id=7585490)

Other commenters added detail. UnrealScript had first-class time and state constructs. Script files also recompiled without a full C++ rebuild. UE4 answered the rebuild problem with C++ hot reload. One reader argued that UnrealScript started too simple for its uses. Epic then exposed more and more of the engine through the interop layer. Another noted that C# in place of UnrealScript would still need an interop layer. That interop layer was one of the main reasons Epic dropped UnrealScript. [HN on time and state in UnrealScript](https://news.ycombinator.com/item?id=7585735) · [HN on UnrealScript growing its interop layer](https://news.ycombinator.com/item?id=7591002) · [HN on why C# would not remove the interop cost](https://news.ycombinator.com/item?id=7586081)

The same thread anticipated the current pattern. Epic dropped the general purpose high-level language. Epic kept a strict visual DSL. C++ macros declare what the DSL can reach. A designer who had built scripting systems warned about the other side. A script layer with access to the whole engine drifts into unintentional spaghetti. In that designer's projects, engineering controlled what script could touch. Design requests for new access then surfaced as explicit engineering work. [HN on Blueprint as a strict DSL](https://news.ycombinator.com/item?id=7586624) · [HN on controlling what scripts can reach](https://news.ycombinator.com/item?id=7593618)

## Where each layer belongs

The most common professional answer is a division of labor. Programmers write systems in C++. Designers tune and configure those systems in Blueprint. A commenter from a team using this model described it in exactly those terms. Another said Unreal needs a clear cut between programmers and designers. Programmers build Blueprint components. Designers wire them up. Heavy logic stays in C++. A 2014 reader described the ideal block size. Blocks should be low-level enough to recombine. Blocks should be high-level enough to stay controllable. [HN on programmers writing systems and designers tuning](https://news.ycombinator.com/item?id=37415974) · [HN on a clear cut between designers and programmers](https://news.ycombinator.com/item?id=45149558) · [HN on recombinable building blocks](https://news.ycombinator.com/item?id=7588608) · [HN on gameplay programmers building blocks for designers](https://news.ycombinator.com/item?id=30939537)

A solo developer of an action RPG described a concrete version in 2018. All base classes live in C++. The final implementation of each class is a data-only Blueprint. A fireball actor keeps its logic in C++. The visuals, sounds, base damage and explosion radius are set in the Blueprint defaults. The ability that casts the fireball lives in Blueprint. The ability code is heavy on delegates. That developer found visual scripting a good fit for delegate-heavy code. [HN on C++ bases with data-only Blueprint children](https://news.ycombinator.com/item?id=16590086)

Practitioners disagree about how far the Blueprint share should go. One developer started UE4 in C++ in 2014. Ten years later that developer works almost entirely in Blueprint. The developer drops to C++ only for the few hot paths that need speed. The developer's reason is iteration time. Another team did the opposite. A large refactor took them almost completely off Blueprint. They kept Blueprint only for small bits of UI presentation logic. Their problems were version control, several people on one asset, code reuse and refactoring. That team admitted part of the fault. They had not kept heavy code out of Blueprint. [HN on moving to 99 percent Blueprint](https://news.ycombinator.com/item?id=37483194) · [HN on a refactor almost fully off Blueprint](https://news.ycombinator.com/item?id=37512438)

Both positions are reasonable under different conditions. The Blueprint-heavy approach suits a small team with one owner per asset. The game logic is event-driven and light per frame. Iteration speed dominates. The C++-heavy approach suits a team with several programmers touching the same features. Code review, merges and refactoring matter more than single-person iteration. Commercial evidence exists on the Blueprint side. Commenters in 2026 cited Clair Obscur: Expedition 33 as a celebrated game built mostly in visual scripting. One commenter hedged the claim with "IIRC". Treat the exact ratio as unverified. [HN on Expedition 33 and visual scripting](https://news.ycombinator.com/item?id=49896098) · [HN on Expedition 33's Blueprint share](https://news.ycombinator.com/item?id=50787389)

Some work fits Blueprint better on its own terms. Latent actions such as a delay between two calls take one node. In C++ the same flow needs timers. Timelines and curve-driven motion are easier to author visually. Wiring triggers in a level is quicker in a graph. One engineer who dislikes visual languages still found these cases good. Engineers who write a great deal of logic often find Blueprint slow. One engineer wrote that ten lines of C++ take far longer to express as a graph. The graph also needs routing, tidying and extra functions to stay readable. [HN on latent actions and curves in Blueprint](https://news.ycombinator.com/item?id=15311483) · [HN on where Blueprints are the right tool](https://news.ycombinator.com/item?id=28400674) · [HN on the cost of wiring ten lines as a graph](https://news.ycombinator.com/item?id=37483814)

The handbook's own decision test follows from these reports. Put a piece of logic in C++ when any of these holds:

- The logic runs every frame or loops over many items.
- More than one programmer will change the logic in the same month.
- The logic defines data layout, replication or save format that other systems depend on.
- The logic needs unit tests (see [automated testing](22-automated-testing.md)).

Put the logic in Blueprint when all of these hold:

- The logic reacts to events and runs rarely.
- One owner edits the asset at a time.
- A designer or artist needs to tune or restyle the behavior.
- The logic glues existing C++ nodes together rather than computing.

## What the Blueprint VM costs

Performance claims vary by two orders of magnitude. A 2017 commenter cited an Epic estimate of about ten times slower than native code. Another commenter claimed 100 to 1000 times slower. A gameplay programmer replied with experience from a AAA project. The 1000x figure only appears for literal math done in Blueprint. That project did exactly that and missed 60 frames per second. In ordinary use the overhead was about ten times. The overhead shrinks further when designer code calls into C++ for the heavy work. [HN citing Epic's tenfold estimate](https://news.ycombinator.com/item?id=14488187) · [HN claiming a hundredfold cost](https://news.ycombinator.com/item?id=37512873) · [HN from a AAA programmer on realistic overhead](https://news.ycombinator.com/item?id=37513903)

Another developer explained the pattern. Pure number crunching in Blueprint is extremely slow. You can confirm the cost with a looping math benchmark. Gluing C++ classes together is usually fine. Most gameplay code does exactly that gluing. [HN on number crunching versus glue code](https://news.ycombinator.com/item?id=37513912) · [HN on benchmarking a Blueprint math loop](https://news.ycombinator.com/item?id=37572979)

The practical consequence is a budget rule, not a language rule. Each node dispatch has a fixed cost. A graph that runs once on overlap costs nothing measurable. A graph on Event Tick across two hundred actors costs real milliseconds. A 2020 commenter summarized Epic's advice the same way. Avoid running Blueprints every tick. Prefer events. Disable ticking for anything that does not need per-frame updates. Epic's Blueprint best practices page gives the same advice. Move tick-heavy math into C++. Keep Blueprint for event-driven work. [HN on avoiding Blueprint tick](https://news.ycombinator.com/item?id=23278160) · [Unreal Engine docs on Blueprint best practices](https://dev.epicgames.com/documentation/en-us/unreal-engine/blueprint-best-practices-in-unreal-engine)

Teams usually convert a hot path to C++ after profiling. A 2025 commenter noted the usual order. Prototype in Blueprint. Find the hot path. Convert the hot path to code. Add pooling during the conversion. Blueprint has no standard pooling mechanism. Use the Blueprint script profiling in [Unreal Insights](11-profiling-with-unreal-insights.md) before you convert anything. Conversion without a profile often moves the wrong graph. [HN on converting hot paths to code](https://news.ycombinator.com/item?id=43619995) · [HN on pooling and Blueprint](https://news.ycombinator.com/item?id=43619650)

## Nativization is gone

UE4 offered Blueprint nativization. The cook step translated Blueprint classes into generated C++. The feature was opt-in. Commenters described the generated code as strange. Blueprint semantics allow several flows to proceed at once. The translator had to emulate those semantics in C++. A developer who modified the VM and code generator found nativized output far slower than hand-written C++. Epic removed nativization in UE 5.0. One commenter attributed the removal to brittleness. [HN on nativization being removed in 5.0](https://news.ycombinator.com/item?id=31066323) · [HN on the odd generated code](https://news.ycombinator.com/item?id=32070392) · [HN on nativized Blueprints versus real C++](https://news.ycombinator.com/item?id=37714447)

Treat any UE4 project that relied on nativization as a migration item. The project's Blueprints now run in the VM in shipping builds. Profile the shipping configuration after you upgrade. Expect the hot graphs that nativization used to hide to appear. Plan manual C++ conversions for those graphs. The [UE4 to UE5 migration chapter](25-ue4-to-ue5-migration-and-engine-upgrades.md) covers the wider upgrade. One older report deserves a mention here. A pre-Fortnite era team found its data assets and Blueprint scripts less stable after each engine upgrade. They saw rare crashes inside the script interpreter. Run your Blueprint-heavy levels through automated smoke tests after every engine upgrade. [HN on interpreter crashes after upgrades](https://news.ycombinator.com/item?id=23296649)

## Exposing C++ to Blueprints

The reflection specifiers on `UFUNCTION` decide how a function meets the graph. A 2022 commenter gave the clearest summary. `BlueprintCallable` exposes a C++ function as a node. `BlueprintImplementableEvent` declares a function in C++ that only Blueprint implements. C++ can still call that function. `BlueprintNativeEvent` has a C++ default implementation. A Blueprint may override the function. The override can call the parent to run the C++ version first. [HN on the three function specifiers](https://news.ycombinator.com/item?id=32719971) · [Unreal Engine docs on exposing gameplay elements to Blueprints](https://dev.epicgames.com/documentation/en-us/unreal-engine/exposing-gameplay-elements-to-blueprints-visual-scripting-in-unreal-engine) · [Unreal Engine docs on UFunctions](https://dev.epicgames.com/documentation/en-us/unreal-engine/ufunctions-in-unreal-engine)

A typical exposed class looks like the sketch below. The code is illustrative and has not been compiled.

```cpp
// InteractableDoor.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "InteractableDoor.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnDoorStateChanged, bool, bIsOpen);

UCLASS(Abstract, Blueprintable)
class MYGAME_API AInteractableDoor : public AActor
{
    GENERATED_BODY()

public:
    AInteractableDoor();

    // Called by player interaction code and by level scripting.
    UFUNCTION(BlueprintCallable, Category = "Door")
    bool TryOpen(AActor* Requester);

    UFUNCTION(BlueprintPure, Category = "Door")
    bool IsOpen() const { return bIsOpen; }

    // Cosmetic hook. Only the child Blueprint implements it.
    UFUNCTION(BlueprintImplementableEvent, Category = "Door")
    void OnOpenStarted(AActor* Requester);

    // Rule hook. C++ supplies a default; designers may override.
    UFUNCTION(BlueprintNativeEvent, Category = "Door")
    bool CanOpen(AActor* Requester) const;

    UPROPERTY(BlueprintAssignable, Category = "Door")
    FOnDoorStateChanged OnStateChanged;

protected:
    virtual void Tick(float DeltaSeconds) override;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Door",
        meta = (ClampMin = "0.05", Units = "s"))
    float OpenDuration = 0.6f;

    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Door")
    FGameplayTag RequiredKeyTag;

private:
    bool bIsOpen = false;
    float OpenAlpha = 0.f;
};
```

```cpp
// InteractableDoor.cpp (excerpt)
bool AInteractableDoor::CanOpen_Implementation(AActor* Requester) const
{
    // Default rule: no key required, or the requester carries the key tag.
    return !RequiredKeyTag.IsValid() || RequesterHasTag(Requester, RequiredKeyTag);
}
```

Note the `_Implementation` suffix. Callers always call `CanOpen`. The generated thunk dispatches to the Blueprint override when one exists. The thunk falls back to `CanOpen_Implementation` otherwise. `RequesterHasTag` stands for whatever tag lookup your project uses. The [gameplay architecture chapter](06-gameplay-architecture.md) covers Gameplay Tags.

Design the exposed surface the way you design a public API. The handbook recommends these rules as synthesis:

- Expose verbs at the level a designer thinks in. `TryOpen` beats `SetRotationAlpha`.
- Prefer `BlueprintNativeEvent` for rules with a sensible default. Prefer `BlueprintImplementableEvent` for cosmetic reactions.
- Mark tuning values `EditDefaultsOnly` unless designers need per-instance overrides in levels.
- Add `meta` clamps and units. Designers will type any number the field accepts.
- Keep state private in C++. Expose read-only getters with `BlueprintPure`.
- Broadcast changes through a `BlueprintAssignable` delegate. Listeners then do not poll.

A 2021 commenter described where visual programming shines. Modules are written as text. The visual layer wires those modules together. Each node then represents meaningful work rather than a single operator. [HN on nodes as modules](https://news.ycombinator.com/item?id=26375803)

The exposed surface has a compile cost. A 2026 commenter listed the changes that force an editor rebuild. Exposing a property to Blueprint forces one. So does changing a constructor. So does adding or removing a `UFUNCTION` or `UPROPERTY`. Live Coding handles function body edits. Data layout changes need an editor restart. A 2024 warning is worth repeating. The old Hot Reload could corrupt in-memory and serialized UObjects. Live Coding can cause similar damage when object reinstancing is enabled. Another developer reported that Live Coding covered about 98 percent of that developer's daily edits. Batch header changes together. Restart the editor deliberately after a batch. [HN on changes that force a recompile](https://news.ycombinator.com/item?id=49927023) · [HN on data layout changes and hot reload](https://news.ycombinator.com/item?id=32363851) · [HN warning about Hot Reload and reinstancing](https://news.ycombinator.com/item?id=38860572) · [HN on Live Coding in daily use](https://news.ycombinator.com/item?id=38860726) · [Unreal Engine docs on Live Coding](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime)

## Blueprint spaghetti and readability

Every thread on Blueprint mentions the "Blueprints from Hell" collection. One commenter called that kind of spaghetti normal in shipped games. Another called Blueprint a write-only language. Following wires through visual noise is harder than reading code. Reading a graph also requires a compiled project and a running editor with the assets loaded. [HN on Blueprints from Hell](https://news.ycombinator.com/item?id=49108683) · [HN on spaghetti in shipped games](https://news.ycombinator.com/item?id=32886780) · [HN on Blueprint as write-only](https://news.ycombinator.com/item?id=37513912)

Other practitioners blame the authors, not the medium. One enthusiast collapses node groups into single nodes with full-sentence names. The enthusiast's top-level graph then reads like pseudocode. The enthusiast conceded that most authors do not work this way. Another pointed to Epic's Lyra sample for good Blueprint hygiene. Lyra groups variables underneath function calls. That commenter said Blueprint fluency takes serious experience. A third observed that large graphs push authors back to typing. They search for node names instead of browsing a tree of thousands. [HN on collapsing nodes into readable pseudocode](https://news.ycombinator.com/item?id=25805855) · [HN on Lyra's Blueprint hygiene](https://news.ycombinator.com/item?id=37487685) · [HN on typing node names in large graphs](https://news.ycombinator.com/item?id=42587715)

Turn those reports into review rules for Blueprint assets:

- One graph does one job. Split event handling from logic with functions.
- Collapse repeated node groups into functions or macros in a function library.
- No casts to concrete Blueprint classes for cross-actor calls. Use an interface or a C++ base class.
- No Event Tick without a comment that names the per-frame need.
- Comment boxes state intent in a sentence.
- A graph that no longer fits on two screens is a candidate for C++.

## Diffing and merging binary assets

Blueprints are stored inside `.uasset` packages. Text tools cannot read them. A 2018 commenter described the effect. Changing a single default rewrites the whole file. Version control logs then show nothing useful about the change. The editor includes a Blueprint diff tool. One commenter called the diff tool frequently overlooked. The diff tool works only inside the editor. A 2024 commenter confirmed the limit. You can diff Blueprints through editor source control. You cannot merge them. [HN on Blueprint files and version control](https://news.ycombinator.com/item?id=16588204) · [HN on the editor diff tool](https://news.ycombinator.com/item?id=30962469) · [HN on diff without merge](https://news.ycombinator.com/item?id=40969302)

A small-team developer described the standard defense in 2023. Merging is banned as far as possible. All `.uasset` files use exclusive checkout in Perforce. Epic recommends this setup. When a merge is unavoidable, someone opens the editor on both branches. That person repeats every change by hand. Renames across many assets use Core Redirects followed by a bulk resave. "Find all references" means the editor's Search All. That search matches a string anywhere, comments included. [HN on exclusive checkout and manual merges](https://news.ycombinator.com/item?id=37512356) · [Unreal Engine docs on Core Redirects](https://dev.epicgames.com/documentation/en-us/unreal-engine/core-redirects-in-unreal-engine)

Core Redirects live in `DefaultEngine.ini`. A rename of a C++ class and a property used by Blueprints looks like this sketch:

```ini
[CoreRedirects]
+ClassRedirects=(OldName="/Script/MyGame.DoorBase",NewName="/Script/MyGame.InteractableDoor")
+PropertyRedirects=(OldName="/Script/MyGame.InteractableDoor.OpenTime",NewName="OpenDuration")
+FunctionRedirects=(OldName="/Script/MyGame.InteractableDoor.Open",NewName="TryOpen")
```

Load and resave the affected packages after you add redirects. Keep the redirects until every branch has resaved. Delete the redirects only after that point. Removing them early orphans data on branches that have not resaved.

Git users report more pain. One called Git LFS with Unreal a mess. Blueprints are hard to diff in Git. That user made commits from the editor tools. The team that left Blueprint remembered a symptom. One change could leave a hundred files showing as modified in Git. The [version control chapter](16-version-control-for-large-assets.md) covers locking and repository layout in depth. [HN on Git LFS with Blueprints](https://news.ycombinator.com/item?id=25292108) · [HN on a hundred modified files](https://news.ycombinator.com/item?id=37512438)

The binary format now hurts AI tooling as well. Several 2026 commenters said coding agents cannot work with Blueprint. One suspected the binary storage makes Blueprint hard to train on. Two teams described the same workaround. An editor export step writes a plain-text version of every Blueprint. Agents read and search that text. Writes go through the editor's Python scripting. Another developer favors C++ over Blueprint for the same reason. That developer also built tools to decompile and recompile Blueprints. [HN on agents failing with Blueprint](https://news.ycombinator.com/item?id=48897684) · [HN on text export plus Python writes](https://news.ycombinator.com/item?id=49807897) · [HN on the same pattern in a second team](https://news.ycombinator.com/item?id=50576105) · [HN on preferring C++ for automation](https://news.ycombinator.com/item?id=47229177)

## Scripting alternatives

Many teams want a text scripting language with fast iteration. The history of attempts is long. A 2022 commenter listed the C# projects. MonoUE was abandoned. USharp was abandoned. UnrealCLR looked abandoned at the time. SkookumScript did not support UE5. Haxe support was abandoned too. That developer prototyped in Blueprint and rewrote in C++. The developer wanted a fast-compiling language stored as text. In 2024 another commenter pointed to UnrealSharp as the active C# plugin. Most community attempts fail when maintainers move on. [HN on abandoned C# integrations](https://news.ycombinator.com/item?id=32723330) · [HN on UnrealSharp](https://news.ycombinator.com/item?id=39387376)

AngelScript has the strongest production record. Hazelight maintains an Unreal fork with AngelScript support. Embark used AngelScript in UE5 for The Finals and ARC Raiders, according to a 2026 commenter. Developers who switched were enthusiastic. One said the fork brings iteration speed to Unity levels. The fork includes a VS Code extension. Another called the fork as close to engine perfection as that commenter could imagine. A third noted one practical issue. AngelScript is niche. Language models write defensive null checks in it. The models copy habits from Unreal C++, where a null access crashes to desktop. The cost of the fork is real. You take an engine fork with its own upgrade schedule. The [engine forks chapter](15-source-builds-and-engine-forks.md) covers that cost. [HN on Embark and AngelScript](https://news.ycombinator.com/item?id=48842250) · [HN on the AngelScript fork's iteration speed](https://news.ycombinator.com/item?id=45148160) · [HN seconding the AngelScript fork](https://news.ycombinator.com/item?id=45153200) · [HN on models writing AngelScript](https://news.ycombinator.com/item?id=45975298)

Other languages appear in smaller roles. Unreal.js embeds V8 for JavaScript. A community plugin provides runtime Python. Epic's own Python support targets editor scripting. A 2022 Rust experiment caught panics and left play mode instead of crashing the editor. The C++ editor crashes on an assert or a null access. One commenter used the Rust thread to argue for a different split. Write the simulation outside the Actor framework. Use Unreal as the renderer. [HN on Unreal.js](https://news.ycombinator.com/item?id=32720524) · [HN on runtime Python](https://news.ycombinator.com/item?id=32719996) · [HN on Rust panics not crashing the editor](https://news.ycombinator.com/item?id=32719105) · [HN on using Unreal as a renderer](https://news.ycombinator.com/item?id=32718285)

Verse is Epic's own answer. Epic acquired the company behind SkookumScript. Simon Peyton Jones joined Epic to work on Verse. Through 2025 Verse shipped only in Unreal Editor for Fortnite. A 2026 commenter stressed the coupling. No standalone Verse compiler or REPL existed. [HN on Epic acquiring SkookumScript](https://news.ycombinator.com/item?id=29156112) · [HN on Verse being Fortnite only](https://news.ycombinator.com/item?id=44086926) · [HN on Verse being tied to UEFN](https://news.ycombinator.com/item?id=48574866)

In 2026 Epic announced plans for Unreal Engine 6. This handbook could not fetch Epic's posts directly. The following comes from HN commenters who quoted them. Epic's June 2026 "Road to UE6" post said Actors and Blueprints will remain in early UE6 versions. Epic plans to deprecate both once a new framework matures. Epic promised conversion tools. A later Epic post linked from HN described an update on Blueprints and the path to UE6. Epic said it believes Verse will become a more capable way to write game logic. Reaction was mixed. Some users disliked Verse syntax. Others worried about writing C++ wrapper libraries for the Verse scene graph. Two debuggers would then be needed when a bug crosses the boundary. One skeptic noted that no studio shipped a UE game in Verse at that point. [HN quoting Epic's UE6 roadmap](https://news.ycombinator.com/item?id=48600137) · [HN quoting Epic on Verse for game logic](https://news.ycombinator.com/item?id=48597275) · [HN linking Epic's Blueprint update](https://news.ycombinator.com/item?id=50583212) · [HN on frustration with Verse syntax](https://news.ycombinator.com/item?id=48957400) · [HN on C++ wrappers for the Verse scene graph](https://news.ycombinator.com/item?id=50727193) · [HN noting no UE games in Verse yet](https://news.ycombinator.com/item?id=49927023)

The handbook's advice for a UE5 project today is conservative. Do not rewrite working Blueprints because of the UE6 announcement. Do push heavy logic into C++ now. C++ code has the clearest path through any engine transition. Keep Blueprint graphs thin and data-driven. A thin graph converts more easily with any future tool. Read the official UE6 release notes before you plan a migration. Do not rely on secondhand summaries such as this one.

## Worked refactor: moving a door feature from Blueprint to C++

Consider a common inherited asset. `BP_Door` began as a prototype. The graph has grown over a year. Event Tick lerps the door's rotation every frame on every door. A branch casts the overlapping actor to `BP_PlayerCharacter`. The graph then reads a `HasKey` boolean on that character. A Timeline drives the creak sound. Two designers edit the asset often. Merge conflicts on `BP_Door` happen every sprint. Profiling with Unreal Insights shows the door Tick in the top ten Blueprint costs in a level with 300 doors.

The goal is a C++ base class that owns state and rules. A thin Blueprint child keeps the look and sound. Work through these steps.

1. **Inventory the graph.** List every variable, event and external call in `BP_Door`. Mark each item as state, rule, cosmetic or tuning. The cast to `BP_PlayerCharacter` is a rule with a hidden dependency. The Timeline sound is cosmetic.
2. **Write the C++ base.** Use the `AInteractableDoor` sketch above. Replace the `HasKey` cast with a Gameplay Tag check. Any actor that carries the key tag can then open the door. The door no longer depends on one character class.
3. **Tick only while moving.** Set `PrimaryActorTick.bStartWithTickEnabled = false` in the constructor. Enable ticking in `TryOpen`. Disable ticking when `OpenAlpha` reaches its target. Three hundred idle doors then cost nothing per frame.

```cpp
void AInteractableDoor::Tick(float DeltaSeconds)
{
    Super::Tick(DeltaSeconds);
    const float Target = bIsOpen ? 1.f : 0.f;
    OpenAlpha = FMath::FInterpConstantTo(OpenAlpha, Target, DeltaSeconds, 1.f / OpenDuration);
    ApplyOpenAlpha(OpenAlpha); // sets the hinge component's relative rotation
    if (FMath::IsNearlyEqual(OpenAlpha, Target))
    {
        SetActorTickEnabled(false);
        OnStateChanged.Broadcast(bIsOpen);
    }
}
```

4. **Prepare the Blueprint.** Rename any Blueprint variable whose name matches a new C++ property. Do the rename before you reparent. Name clashes cause compile errors. Instance values stored under the old variable do not move to the new property on their own. Record instance overrides in levels first. The handbook could not confirm a general automatic migration for those values. Check your own levels.
5. **Reparent.** Open `BP_Door`. Open Class Settings. Set the parent class to `InteractableDoor`. Delete the Tick graph, the cast and the `HasKey` logic. Implement `OnOpenStarted` with the Timeline and the creak sound.
6. **Verify.** Play the levels that contain doors. Compare behavior against a recording made before the refactor. Run the door's automated test if you have one. Capture an Insights trace in the 300-door level. The door Tick should disappear from idle frames.
7. **Lock in the boundary.** Add a comment box at the top of `BP_Door`. State that rules live in C++ and that the graph is cosmetic only. Reviewers can then reject new rule logic in the graph.

The result splits ownership along the lines practitioners recommend. Programmers own the rules and the per-frame cost in text that merges. Designers own the feel in an asset that rarely conflicts. Two designers can now change the sound without touching rules. Merge conflicts on the door rules disappear. The programmer's C++ file merges like any other code.

## Review checklist

Use this list when you review a feature that spans C++ and Blueprint.

- Per-frame or looping logic lives in C++. Any Blueprint Tick has a stated reason.
- Blueprint graphs glue C++ nodes together. Graphs do not compute.
- The exposed C++ API uses designer-level verbs with clamped tuning values.
- Rules with defaults use `BlueprintNativeEvent`. Cosmetic hooks use `BlueprintImplementableEvent`.
- Cross-actor calls go through interfaces or C++ bases. Graphs do not cast to concrete Blueprint classes.
- Binary assets use exclusive checkout. The team knows the manual merge procedure.
- Renames of exposed C++ members ship with Core Redirects and a resave plan.
- A text export exists if agents or scripts must read Blueprint logic.
- The project records which scripting layer each system uses. The record includes any plugin or fork.
- No plan depends on nativization. Shipping builds were profiled with Blueprints in the VM.

For reflection and the UObject model behind these specifiers, see [UObject reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md). For the classes you typically extend, see [actors, components and the gameplay framework](03-actors-components-and-the-gameplay-framework.md). For idioms and IDE tooling, see [Unreal C++ idioms and tooling](05-unreal-cpp-idioms-and-tooling.md).
