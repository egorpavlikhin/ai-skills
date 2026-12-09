# Tabletop exercises: performance and content

[Back to the guide](index.md)

A tabletop exercise is a rehearsal on paper. A facilitator describes a problem. The team talks through what it would check and what it would do. New facts arrive in stages. The facts often contradict the first theory. Nobody touches a keyboard. The value comes from finding gaps in tools, ownership and knowledge before a real milestone exposes them.

This chapter holds six exercises about frame time, memory and content. The companion chapter covers [build, network and delivery](30-tabletop-exercises-build-network-and-delivery.md). Each exercise follows the same format.

- **Scenario.** The starting situation as the team first hears it.
- **Injects.** Facts that the facilitator reveals in stages. Read one stage, pause for discussion, then read the next.
- **Questions.** Prompts for the team. The facilitator should hear answers from the people who would own the work in real life.
- **Model answer.** One reasonable path through the problem. Other paths can be just as good. The model answer is the handbook's synthesis. Practitioner reports that support it are cited.
- **What to change afterward.** Process and tooling changes that would prevent the problem or shorten the next response.

## How to run a session

Book 60 to 90 minutes per exercise. Invite the people who would actually respond. That usually means a gameplay programmer, a rendering or tools programmer, a technical artist and the producer. Appoint one facilitator and one note taker. The facilitator holds the injects and does not reveal them early. The note taker records every "we don't know" and every "I assume someone does that". Those notes are the output. Close each session by assigning an owner and a date to each gap.

Console variables and commands below are given as starting points. Names and defaults move between engine versions. Check them against the documentation for your version before you write them into a runbook.

## Exercise 1: The GPU-bound frame after enabling Lumen

**Scenario.** A rendering programmer turns on Lumen for the outdoor biome in a mid-sized action game. Art direction loves the result. Two days later QA reports that the recommended-spec PC dropped from 60 to 41 frames per second in that biome. The console performance mode sits at 48. The milestone review is in three weeks.

**Inject 1.** `stat unit` shows the game thread at 9 ms and the render thread at 10 ms. The GPU sits at 24 ms. The frame is GPU bound.

**Inject 2.** A `ProfileGPU` capture shows Lumen scene lighting and reflections together cost about 8 ms. Virtual shadow maps cost another 4 ms. The base pass is normal.

**Inject 3.** The art director says the indoor caves are the showpiece. The open fields matter less.

**Questions.**

1. Who decides whether Lumen stays? What evidence will that person need?
2. Which settings can the team scale without an art pass?
3. What does the performance mode give up? What does the quality mode keep?
4. How will the team stop the next feature from landing without a cost check?

**Model answer.** First confirm the bottleneck. `stat unit` and `stat gpu` answer that question in seconds. Unreal Insights with GPU tracing gives the detail across a full play session. The team then has three levers. It can lower Lumen quality through the global illumination and reflection scalability groups. It can render at a lower internal resolution and upscale with TSR or a vendor upscaler. It can replace Lumen with baked lighting in the open fields and keep Lumen where art depends on it. [Unreal Engine docs on Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine)

Practitioners agree that the headline UE5 features cost real frame time. One 2025 commenter said UE5 runs faster than UE4 once Nanite and Lumen are off. The commenter added that those features are not aimed at low-end hardware or at games where frame rate comes first. A 2026 commenter pointed at successful UE5 games that skip Lumen. Another noted that a popular UE5 shooter disabled Nanite, Lumen and virtual shadow maps. That commenter expected the features to become easy choices once engine and hardware improve. A third commenter listed the fallbacks. The forward renderer suits lighter hardware. Baked lighting replaces Lumen. Some teams use third-party real-time GI plugins. [HN on UE5 with Nanite and Lumen off](https://news.ycombinator.com/item?id=45357702) · [HN on games that skip Lumen](https://news.ycombinator.com/item?id=48607822) · [HN on a shooter that disabled VSM, Nanite and Lumen](https://news.ycombinator.com/item?id=46369000) · [HN on renderer fallbacks](https://news.ycombinator.com/item?id=48823755)

```ini
; Starting points for a budget pass. Verify names and ranges for your version.
sg.GlobalIlluminationQuality 2
sg.ReflectionQuality 2
sg.ShadowQuality 2
r.ScreenPercentage 67
r.Lumen.Reflections.Allow 0      ; test the cost of reflections alone
```

A reasonable outcome for this scenario keeps Lumen in caves in the quality mode. The fields get baked lighting. The performance mode lowers internal resolution and Lumen quality. The art director decides with captures of both modes side by side. The rendering programmer provides the millisecond cost of each option.

**What to change afterward.** Add a GPU budget per biome to the performance plan. Run an automated fly-through on the target hardware every night. Record GPU time per area and post the result where the whole team sees it. Require a cost note for any change to project rendering settings. See [rendering, Nanite and Lumen](10-rendering-materials-nanite-and-lumen.md) and [profiling with Unreal Insights](11-profiling-with-unreal-insights.md).

## Exercise 2: PSO stutter reports after launch

**Scenario.** A PC game launched four days ago. Reviews mention "stutter" in a third of the negative comments. Average frame rate looks fine in every benchmark video. The community manager asks engineering for a statement by tomorrow.

**Inject 1.** Players describe hitches the first time they see a new enemy, ability or area. A second visit to the same area is smooth.

**Inject 2.** The shipped build contains a bundled PSO cache. The cache was recorded eight weeks before launch on two levels.

**Inject 3.** A player posts a video from a new GPU with a fresh driver. The hitches are much worse there than on the team's test machines.

**Questions.**

1. Is this shader compilation, asset streaming or both? How do you tell?
2. What can ship in a patch this week? What needs a month?
3. What should the public statement say and not say?
4. Why did internal testing miss the problem?

**Model answer.** The first-visit pattern points at runtime PSO compilation. Streaming hitches also follow first visits. A capture separates the two. Run a test build with `-logPSO` and Insights. Look for PSO compile events on the render thread during the hitch frames. Look for synchronous loads on the game thread in the same frames. Commenters describe both causes in Unreal games. One 2024 commenter named on-demand shader compilation and "traversal stutter" from on-demand loading as the two typical problems. The commenter said both can be fixed with a lot of work and no magic bullet. [HN on shader and traversal stutter](https://news.ycombinator.com/item?id=41818060)

The second inject explains why the cache missed. A bundled cache only holds PSOs seen during recording. A 2026 commenter described the approach as a recorded gameplay loop whose PSO list is precompiled. The commenter said any PSO missing from that loop causes stutter. The commenter added that newer UE5 versions also guess at needed PSOs ahead of time. The third inject explains the worse case. Another commenter noted that console and Steam Deck builds can ship precompiled shaders. The hardware is fixed there. PC drivers compile for each GPU and driver combination. A new driver invalidates the driver's own cache. [HN on recorded PSO caches](https://news.ycombinator.com/item?id=47144896) · [HN on fixed hardware and precached shaders](https://news.ycombinator.com/item?id=48824088) · [HN on UE4 launches without good precompilation](https://news.ycombinator.com/item?id=37558678)

A patch this week can do three things. It can enable or widen PSO precaching if the project ships without it. It can add a shader warm-up step at first launch with a progress bar. It can extend the bundled cache with PSOs recorded from every level and every ability through scripted runs. A month of work can reduce material permutations. That work goes after the root cause. Commenters who cite Epic's own blog post blame the material system for generating very many shader variations at runtime. [HN on the material system as root cause](https://news.ycombinator.com/item?id=48824941) · [HN citing Epic's shader stutter article](https://news.ycombinator.com/item?id=43118184) · [Unreal Engine docs on PSO precaching](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine)

The statement should name the cause in plain terms. It should promise a dated patch and a warm-up step. It should not promise zero stutter. A developer with long Unreal experience said that you will struggle to remove all shader stutter even after doing everything you can. [HN on residual stutter](https://news.ycombinator.com/item?id=48828663)

Internal testing missed the problem for a structural reason. Developer machines keep warm driver caches and a warm derived data cache. Testers replay the same levels every day. Nobody tested a cold machine.

**What to change afterward.** Add a "cold cache" test to the release checklist. That test clears the driver shader cache and runs a first-time play session on a fresh install. Record PSOs from automated runs of every level on every build. Merge the recordings into the bundled cache nightly. Count hitches above 50 ms per minute of play and track the count like a crash rate. See [shader compilation and PSO stutter](12-shader-compilation-and-pso-stutter.md) and [Unreal Engine docs on avoiding runtime shader compilation](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimizing-rendering-with-pso-caches-in-unreal-engine).

## Exercise 3: A memory crash on console from texture streaming

**Scenario.** Two weeks before certification the console build crashes after about 40 minutes of play. The crash is an out-of-memory failure. It happens in the largest level. It never happens on PC.

**Inject 1.** A `memreport -full` taken at minute 35 shows the texture streaming pool at its limit. `stat streaming` shows a large "over budget" figure.

**Inject 2.** `ListTextures` shows 140 textures at 4096 by 4096 that never stream. Most belong to a new set of hero props. The props were imported with the `NeverStream` flag after a pop-in complaint.

**Inject 3.** Memory also rises by about 60 MB every ten minutes outside the texture pool. The growth started when the team added a new ambient VFX system.

**Questions.**

1. Which of the two problems causes the crash? Could both?
2. Who owns texture budgets? Who approved the import settings?
3. How will the team catch slow memory growth before QA does?
4. What is the fastest safe fix for certification?

**Model answer.** Treat the problems as separate until data joins them. Non-streaming textures sit outside the pool's control. They stay at full resolution in memory. 140 textures at 4K with mips and BC7 compression take roughly 3 GB. The pool then has less room for everything else. The streamer starts dropping mips across the level. Players see blur. A pop-in complaint then pushes more textures to `NeverStream`. The cycle feeds itself. A 2025 commenter observed that UE5 games regularly use 6 to 8 GB of video memory at 1080p and above. The commenter blamed both optimization and texture sizes. [HN on video memory use in UE5 games](https://news.ycombinator.com/item?id=45165756)

The fast fix is mechanical. Restore streaming on the hero props. Set a maximum in-game size through texture groups or LOD bias for that set. Fix the pop-in at its source with streaming distance tuning or a priority boost on nearby hero assets. Test the largest level for two hours on a devkit with memory tracking enabled.

```text
; Console commands for the investigation (check availability per version)
stat streaming
stat llm          ; requires -llm on the command line
memreport -full
ListTextures nonvt
r.Streaming.PoolSize      ; query the current pool size; do not raise it blindly
```

The slow growth is a separate leak. Run the build with Low Level Memory tracking and an Insights memory trace. Compare two snapshots ten minutes apart by tag. A steady rise in a VFX or particle tag points at pooled components that never return. Do not raise the pool size to hide the leak. The leak will still crash a longer session. Certification testers play long sessions.

A traversal stutter report usually travels with streaming problems. One commenter tied traversal stutter to on-demand loading when players enter new areas. The same capture that finds the memory problem often shows long synchronous loads. [HN on traversal stutter](https://news.ycombinator.com/item?id=41818060)

**What to change afterward.** Give each texture group a budget in megabytes. Add an editor validator that rejects `NeverStream` on textures above 1K unless a technical artist approves the exception. Run a four-hour soak test on the devkit every week with memory tracking. Fail the soak if any LLM tag grows more than a set amount per hour. See [open worlds, streaming and memory](13-open-worlds-streaming-and-memory.md) and [editor extension and content automation](08-editor-extension-and-content-automation.md).

## Exercise 4: A Blueprint change that loads the whole game

**Scenario.** A designer adds a "quest tracker" widget to the HUD. The widget casts to every enemy Blueprint class to read a display name. The next morning the main menu takes 25 seconds to load on PC. Console memory at the main menu rises by 1.8 GB.

**Inject 1.** The Size Map of the HUD widget shows 2.1 GB of dependencies. The dependencies include every enemy, their animations, their sounds and two boss levels.

**Inject 2.** The designer says the cast nodes were the only way to read the name. The designer did not know casts create hard references.

**Inject 3.** Three other widgets and the game instance Blueprint show similar dependency chains. Those chains are older. Nobody noticed because loading was already slow.

**Questions.**

1. How does a cast in a Blueprint graph load another asset?
2. What is the right way to read a display name without loading the enemy?
3. Which tool would have caught the problem at review time?
4. How should the team clean up the older chains without breaking content?

**Model answer.** A cast node to a Blueprint class makes that class a hard dependency of the graph. Loading the widget loads the class. Loading the class loads its default object. The default object pulls in its meshes, animations, sounds and anything those reference. The chain ends only at assets with no further hard references. The editor's Reference Viewer and Size Map show the chain. Run both on any asset that loads at startup.

HN offers little direct discussion of this failure. The fix below is the handbook's synthesis from standard engine practice. Three patterns break the chain.

- Read data through an interface or a C++ base class. Casting to a native class costs nothing extra. Native classes are already loaded with their module.
- Store display data in a data asset or a data table that holds no references to heavy assets. The widget reads names from that table.
- Use soft references for assets that are needed later. Load them on demand with the Asset Manager or an async load.

```cpp
// A light native base the widget can cast to without loading content.
UCLASS(Abstract, Blueprintable)
class COOPGAME_API ACoopEnemyBase : public ACharacter
{
    GENERATED_BODY()
public:
    UFUNCTION(BlueprintPure, Category = "Enemy")
    FText GetDisplayName() const { return DisplayName; }

protected:
    UPROPERTY(EditDefaultsOnly, Category = "Enemy")
    FText DisplayName;

    // Heavy content stays soft until the enemy actually spawns.
    UPROPERTY(EditDefaultsOnly, Category = "Enemy")
    TSoftObjectPtr<USoundBase> SpawnSound;
};
```

Clean up old chains one asset at a time. Use redirectors and Core Redirects for any class renames. A developer on a medium-sized team described how Blueprint refactoring stays mostly manual. That developer named Core Redirects plus a bulk resave as the tool for renames. The developer also noted that the editor's "search all" finds strings in properties, function calls and comments. The editor offers no true "find references" for Blueprint logic. [HN on manual Blueprint refactoring and Core Redirects](https://news.ycombinator.com/item?id=37512356)

The cost of these chains reaches beyond load time. One commenter said Blueprint made Unreal workable for that commenter but was poor at source control and code review. A dependency added by one cast node never shows up in a text diff. [HN on Blueprint and review](https://news.ycombinator.com/item?id=45147656)

**What to change afterward.** Add an editor validator that measures the dependency size of every widget, game mode and game instance asset. Fail the check above a budget. A UI widget might get 20 MB. Add a review rule that a cast to a Blueprint class in UI code needs a programmer's approval. Teach the Size Map in onboarding for designers. See [assets, references and loading](07-assets-references-and-loading.md) and [C++ and Blueprints](04-cpp-and-blueprints.md).

## Exercise 5: A GC hitch every 60 seconds

**Scenario.** Players in a co-op game report a short freeze about once a minute. The freeze lasts 80 to 150 ms. The freeze is worse late in a session. The team cannot see it in a five-minute test.

**Inject 1.** An Insights trace of a 45-minute session shows a spike on the game thread about every 61 seconds. The spike is labeled as garbage collection.

**Inject 2.** `obj list` late in a session shows 1.4 million UObjects. Early in a session it shows 400,000. The largest growth is in projectile and damage-number objects.

**Inject 3.** A programmer changed projectile spawning three months ago. Projectiles now use `NewObject` for a small payload object on every shot. Nobody reuses the payloads.

**Questions.**

1. Why does the hitch follow a fixed interval?
2. Why does the hitch grow over the session?
3. Which fixes reduce the cost of each collection? Which reduce the number of objects?
4. Should the team tune the GC interval?

**Model answer.** Unreal's garbage collector runs a full reachability pass on a timer. The timer comes from `gc.TimeBetweenPurgingPendingKillObjects`. Its default in recent versions is close to 60 seconds. Verify the value in your engine version. The collector also runs on level transitions and on explicit requests. The cost of a pass grows with the number of live UObjects. The session's late object count is three times the early count. The hitch grows with it.

Practitioners disagree about how much GC matters in Unreal. A 2026 commenter called GC probably the number one cause of long hitches in poorly optimized Unreal games. The commenter also blamed the GC for a class of use-after-free bugs from raw pointers that the collector does not see. Another commenter worked in performance optimization. That commenter said GC issues had not been close to their top ten problems in the engines they had dealt with lately. A 2016 developer had found GC hitches only once in profiling. That case was a bug that created thousands of small allocations every second. An older 2017 comment described a frame drop at a fixed interval in a UE3-era game. That behavior may have changed since. The views fit together. GC rarely hurts a well-behaved project. Object churn makes it hurt badly. [HN on GC as a hitch source](https://news.ycombinator.com/item?id=50591488) · [HN on GC outside the top ten](https://news.ycombinator.com/item?id=49323576) · [HN on a GC hitch caused by an allocation bug](https://news.ycombinator.com/item?id=12317444) · [HN on interval hitches in UE3-era games](https://news.ycombinator.com/item?id=14239582)

This scenario is the churn case. The fix order is clear.

1. Stop creating UObjects per shot. Make the payload a `USTRUCT` passed by value. Pool projectile actors and damage-number widgets.
2. Find what keeps old objects reachable. Late-session growth means something holds references. A common culprit is an array on a long-lived manager that never shrinks.
3. Reduce the reachability cost of content that never dies. GC clustering groups objects that live and die together.
4. Only then consider timing. Incremental and spread-out collection options exist in recent versions. Check whether they are stable in your version before relying on them.

```ini
; Diagnostics and tuning (verify names and defaults for your version)
obj list class=CoopProjectilePayload
log LogGarbage Verbose
gc.TimeBetweenPurgingPendingKillObjects 61.1
gc.CreateGCClusters 1
```

Do not stretch the interval as a fix. A longer interval delays the same work. The pass then has more garbage to process. Players get a rarer but longer freeze. Forcing a collection at natural pauses helps. Wave transitions and menu openings are good moments. Most of UObject land is collected memory. One commenter noted that nearly everything outside rendering and platform code lives as UObjects and actors. Rendering code is written in a different way. [HN on how much of Unreal is collected](https://news.ycombinator.com/item?id=46222357)

**What to change afterward.** Add a long-session soak test with a UObject count chart. Alert when the count grows more than a set percentage per hour. Add a code review rule against `NewObject` in per-frame or per-shot paths. Keep a short page on pooling patterns for projectiles, widgets and effects. See [UObject reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md).

## Exercise 6: Editor startup takes 10 minutes

**Scenario.** A new environment artist joins. Their first editor launch takes 50 minutes. After that, every launch takes about 10 minutes. Other artists report 6 to 12 minutes. Programmers on faster machines report 4. The art lead says the team loses a full person-day each week to waiting.

**Inject 1.** The artist's log shows thousands of shader compile jobs on first launch. Later launches show heavy derived data cache traffic. Most of it misses the shared cache and falls back to local generation.

**Inject 2.** The shared DDC path in the project config points to an old file server. The server moved six weeks ago. Nobody updated the config. Every machine has been filling its local cache alone since then.

**Inject 3.** An Insights trace of a later launch shows three large blocks. The first is the asset registry scan. The second is the startup of 40 enabled plugins. The third is the startup map loading a large showcase level.

**Questions.**

1. How should each block be measured before anyone fixes anything?
2. Which fix helps everyone at once?
3. Which plugins and startup content can go?
4. How would the team have noticed the broken cache path sooner?

**Model answer.** Measure first. Launch the editor with Insights tracing on CPU and load time. Read the startup timeline. Large blocks usually fall into four groups. Shader compilation and DDC misses come first. Asset registry scanning comes next. Then plugin and module initialization. Last is the startup map and the assets it pulls in.

The broken shared cache is the fix that helps everyone. Point the config at the new server. Confirm hits in the log on a second machine. A shared cache means one machine compiles each shader and every other machine downloads the result. One engineer described moving the derived data cache onto the same fast virtual disk as that engineer's project. The engineer measured large savings. [HN on DDC placement and workspace storage](https://news.ycombinator.com/item?id=40781865) · [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md)

```ini
; DefaultEngine.ini (sketch). Key names differ between DDC backends and versions.
[StorageServers]
Shared=(Host="ddc.studio.internal", Namespace="coopgame", EnvHostOverride=UE-SharedDataCachePath)
```

Then trim the rest. Disable plugins the project does not use. Each plugin loads modules and scans content at startup. Set the editor startup map to a small empty level. Artists can open the showcase level on demand. Check that the asset registry cache is written and reused between launches.

Some startup cost sits in the engine itself. A 2025 article on HN found that the editor spawned a full widget for every tooltip at startup. A commenter quoted the article's claim that tooltip text alone took about 1 GB of storage up to version 5.6. A fix landed after that. Check whether your engine version includes the fix before you chase the same cost. [HN on the editor tooltip startup cost](https://news.ycombinator.com/item?id=45147729)

The human cost is real. Commenters on that thread described slow iteration as a reason to pick other engines. One reported about 10 minutes to compile an empty project. Another said UE5 nearly always needs an editor restart after a compile. A 2022 commenter on Apple Silicon reported a first editor launch of one to two hours. That launch ran under translation and used a single core. Native support has changed since. [HN on 10-minute builds](https://news.ycombinator.com/item?id=45151419) · [HN on editor restarts after compiles](https://news.ycombinator.com/item?id=45152189) · [HN on a first launch taking hours](https://news.ycombinator.com/item?id=30942655)

**What to change afterward.** Add a startup timer to the editor and log it to a team dashboard. Alert when the median rises by more than a minute. Add a health check for the shared DDC to the build machine's morning job. Give new hires a prebuilt local cache or a warm machine image. Review enabled plugins once per milestone. See [editor extension and content automation](08-editor-extension-and-content-automation.md) and [team workflow and production](27-team-workflow-and-production.md).

## Patterns across the exercises

Four patterns show up in every exercise. Each problem was visible in data weeks before it hurt. Each problem crossed a boundary between disciplines. A designer added a cast. An artist set an import flag. A programmer changed spawning. No single person owned the result. Each problem grew slowly. Slow growth defeats short tests. Each fix was cheaper than the response.

Turn the patterns into standing checks. Budget frame time, memory and dependency size per area and per asset type. Measure those budgets in automation every night. Assign an owner to each budget. Run long soak tests on target hardware every week. Rehearse one of these exercises each milestone. Choose the exercise closest to the work the team is about to do.
