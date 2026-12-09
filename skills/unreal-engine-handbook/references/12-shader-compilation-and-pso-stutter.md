# Shader compilation and PSO stutter

[Back to the guide](index.md)

Shader compilation stutter is the most visible technical complaint about Unreal games on PC. Players see a hitch the first time an effect appears. They see more hitches each time they enter a new area. Reviewers measure the hitches with frame-time graphs. Hacker News threads from 2023 to 2026 return to the topic again and again. The practitioners in those threads disagree about whose fault it is. They largely agree on the mechanism. This chapter explains the mechanism and the tools Unreal provides. It ends with a mitigation plan and the checks that prove the plan worked. Editor-side shader compile times are covered as well. Rendering features that multiply shader counts are in [rendering, materials, Nanite and Lumen](10-rendering-materials-nanite-and-lumen.md). Measurement technique is in [profiling with Unreal Insights](11-profiling-with-unreal-insights.md).

## Why PC stutters: two compile steps and a pipeline object

A shader goes through two compile steps. The engine compiles HLSL into an intermediate bytecode such as DXIL or SPIR-V. That step happens on the developer's machines during the cook. The GPU driver then compiles the bytecode into machine code for the specific GPU. A 2025 commenter explained the second step. The driver compiles for a specific pipeline object. The step is normally fast. Tens of thousands of variants make it slow in total. [HN on the driver's second compile step](https://news.ycombinator.com/item?id=44027602)

Direct3D 12 and Vulkan made the second step more visible. Both APIs bundle shaders with most of the render state into a pipeline state object, or PSO. The driver compiles a PSO as one unit. A 2023 hobbyist described the consequence. The APIs assume a fully specified static list of state for every draw. An engine with three rendering options of three states each must prebuild all 27 combinations. Real feature counts make that list absurd. A 2024 commenter called the PSO model cumbersome. That commenter noted DX11 drivers handled the same combinations at draw time. [HN on PSO combinatorics in Vulkan and DX12](https://news.ycombinator.com/item?id=37845431) · [HN on PSOs as a failed API design](https://news.ycombinator.com/item?id=39406736)

A 2025 commenter said Epic has worked hard on the problem. Monolithic pipelines need the exact state each shader will use. Much of that state comes from user-authored content. Predicting it in advance is hard. The commenter called the monolithic pipeline a fundamental design mistake in D3D12 and Vulkan. The APIs are slowly correcting it. Engines will take longer to catch up. [HN on monolithic pipelines](https://news.ycombinator.com/item?id=45549857)

If a PSO is not ready when the renderer needs it, the render thread waits for the driver. A wait of tens of milliseconds is a visible hitch. The game shows the hitch once per PSO per driver cache. A new driver version can empty that cache. A 2024 commenter noted that new driver versions trigger a recompile. [HN on driver updates and shader caches](https://news.ycombinator.com/item?id=40410760)

## Why Unreal has more PSOs than most engines

Unreal's material system multiplies shaders. A 2026 commenter pointed to Epic's own explanation. The material system and the game logic that reaches into it were designed to create a near-infinite number of shader variations in response to game state. In that commenter's view the design choice separates engines that stutter from engines that do not. A 2025 commenter who had worked on AAA and AA games argued the same point from the other side. Engines with visual material editors let artists generate shaders without seeing the implications. Engines with a small set of fixed shaders, such as current id Tech, rarely have the problem. [HN on Unreal's material system and shader variations](https://news.ycombinator.com/item?id=48824941) · [HN on visual material editors](https://news.ycombinator.com/item?id=45068758)

A 2024 commenter put a number on the scale. Unreal can generate thousands of shaders for a simple scene. A 2026 commenter described the trade Unreal makes. The engine does not know how a shader will be used until it tries to render with that shader on the target hardware. That gives flexibility and rendering performance. It also means compiling on first use. [HN on Unreal's shader counts](https://news.ycombinator.com/item?id=40387637) · [HN on why Unreal compiles on first use](https://news.ycombinator.com/item?id=48824088)

The problem is not unique to Unreal. A Bevy maintainer in 2024 called pipeline compilation a very non-trivial problem. That maintainer said Unreal was also struggling with it. A 2025 commenter said shader stutter is bad in many UE4 games and many non-Unreal games. In their account the problem affects most high-spec games and driver stacks. Epic published a tech blog article on the topic. A 2025 commenter called that article well written. The article explains what the problem is and why modern games make it worse. [HN from a Bevy maintainer on pipeline compilation](https://news.ycombinator.com/item?id=42290263) · [HN on shader stutter beyond UE5](https://news.ycombinator.com/item?id=42569028) · [HN recommending Epic's article on shader stuttering](https://news.ycombinator.com/item?id=43118184)

## Consoles, Steam Deck and PC

Fixed hardware removes most of the problem. A 2023 commenter explained that consoles have known hardware and software. Developers can precompile shaders for that exact target. Several high-profile UE4 games on PC did not precompile shaders at launch or did it poorly. That commenter named Stray and The Callisto Protocol. A 2026 commenter added that fixed targets such as consoles and Steam Deck can ship precached shaders. [HN on consoles and precompiled shaders](https://news.ycombinator.com/item?id=37558678) · [HN on fixed hardware targets](https://news.ycombinator.com/item?id=48824088)

Steam Deck and Linux have their own path. A 2024 commenter explained that Steam Deck compiles shaders through Fossilize before the game launches. Another 2024 commenter explained why Linux makes precompilation almost mandatory. Translating DirectX to Vulkan through DXVK is slow. Every game would stutter without it. That precompilation also fixes Unreal stutter at its root. Steam also offers shader precompilation as a user setting. A 2024 commenter said most players leave the setting off. [HN on Fossilize and Steam Deck](https://news.ycombinator.com/item?id=42157940) · [HN on why Windows PC is the worst case](https://news.ycombinator.com/item?id=42159837) · [HN on Steam's shader precompilation setting](https://news.ycombinator.com/item?id=40400681)

Windows PC is the worst case. The same 2024 commenter called it a maelstrom of worst cases. The developer does not know the user's GPU or driver. The developer cannot ship compiled machine code. An optional precompilation screen helps only if the player waits for it. That commenter expected most players to skip it. [HN on why Windows PC is the worst case](https://news.ycombinator.com/item?id=42159837)

Consoles are not immune. A 2026 commenter claimed UE games still stutter on consoles. In that account players notice less because most console games run at 30 fps. Another commenter in the same thread disputed the 30 fps claim. That commenter counted 31 notable UE5 games on PS5. Twenty-eight had a 60 fps performance mode. Treat the console claim as unsettled. Measure your own console builds with the same frame-time checks you use on PC. [HN claiming UE stutters on consoles too](https://news.ycombinator.com/item?id=48824941) · [HN counting UE5 performance modes on PS5](https://news.ycombinator.com/item?id=48833239)

## Compilation stutter and traversal stutter

Two different hitches get the same name. Separate them before you fix anything.

**Compilation stutter** happens the first time a PSO is needed. The hitch appears when a new material, effect or mesh type first appears. It goes away on a second visit within the same driver cache. A 2024 commenter described the pattern. UE5 compiles and caches shaders while the user plays. The CPU cost causes slowdown in unfamiliar areas. The game gets less stuttery as more shaders are cached. [HN on compile-on-play behavior](https://news.ycombinator.com/item?id=42157940)

**Traversal stutter** happens when the player crosses into a new area of a streamed world. The engine loads packages, creates actors, registers components and streams textures. Some of that work lands on the game thread. The hitch repeats on every visit when streaming has to happen again. A 2024 commenter separated the two. That commenter described traversal stutter as mostly a problem of on-demand loading. Both can be fixed. Neither has a magic bullet. The fix often slips to post-launch patches. A 2026 commenter claimed that every UE5 game has terrain traversal stutter that a top-end GPU cannot overcome. [HN on compilation and traversal stutter](https://news.ycombinator.com/item?id=41818060) · [HN on traversal stutter in UE5 games](https://news.ycombinator.com/item?id=50575069)

Some players would accept a different trade. A 2024 commenter wished for a setting that chose longer loading screens over in-game stutter. That commenter noticed games streaming levels while using a small share of available memory. Consider such a setting for PC players with a lot of RAM. The open-world chapter covers streaming design in [open worlds, streaming and memory](13-open-worlds-streaming-and-memory.md). [HN asking for loading screens over stutter](https://news.ycombinator.com/item?id=41818073)

Use this table to tell the two apart on a capture.

| Signal | Compilation stutter | Traversal stutter |
|---|---|---|
| Repeats on a second visit | No, within the same cache | Often yes |
| Changes after clearing the driver cache | Gets worse | Mostly unchanged |
| Thread that stalls | Render thread or RHI thread waiting on PSO creation | Game thread doing loading or actor setup |
| Insights evidence | PSO creation and precache miss timers | Async loading, level streaming and actor spawn timers |
| Fix | Precache, bundle, reduce permutations | Spread work over frames, preload, reduce actor setup cost |

## The criticism on Hacker News

Digital Foundry's frame-time analysis shapes much of the PC discussion. A 2025 commenter explained why. Digital Foundry cares about frame timing more than average frame rate. Its reviewers praise games that hold a locked, hitch-free 30 fps. Unreal's reputation for shader compilation stutter makes a 60 fps average misleading. A 2023 commenter recommended Digital Foundry's quick look at Stray and The Callisto Protocol as the best introduction. A 2025 commenter described the frame-time graph of a typical UE title as a topographic cross-section of Verdun. [HN on Digital Foundry and frame timing](https://news.ycombinator.com/item?id=44861220) · [HN on Digital Foundry's stutter analysis](https://news.ycombinator.com/item?id=37558678) · [HN on UE frame-time graphs](https://news.ycombinator.com/item?id=45551423)

The blame divides along familiar lines.

Some commenters blame the engine. A 2025 commenter argued that the problem cannot be the individual developers if every UE5 game shows the same problem. A 2026 commenter who once replaced PhysX inside Unreal was more careful. Working around shader compiles is really tough in Unreal. A team can do everything possible and still struggle to remove the stutter. [HN arguing that universal stutter means an engine problem](https://news.ycombinator.com/item?id=45358337) · [HN from a veteran Unreal developer on how hard the fix is](https://news.ycombinator.com/item?id=48828663)

Other commenters blame the studios. A 2025 reply compared Unreal to a sawn-off shotgun. The engine maker cannot be blamed for a studio that shoots itself in the foot. A 2025 commenter pointed out that UE5 provides PSO bundling and precaching. Studios have to use them. Good material design also reduces the number of PSOs. That requires knowing how the material system works. A 2026 commenter added that smaller developers may not know how to set up precompilation. [HN replying that studios misuse the engine](https://news.ycombinator.com/item?id=45358471) · [HN on PSO bundling and precaching tools](https://news.ycombinator.com/item?id=45370635) · [HN on smaller studios and precompilation setup](https://news.ycombinator.com/item?id=48824088)

My reading is that both groups describe the same facts. Unreal's flexibility creates more PSOs than a fixed-shader engine. The tools to manage them exist. The tools need content discipline, a recording process and verification on clean machines. Teams that skip any of the three ship stutter.

## How Unreal collects PSOs

Unreal has three mechanisms in UE 5.x. The documentation for UE 5.9 recommends using them in a fixed order. [Unreal Engine docs on avoiding runtime shader compilation](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimizing-rendering-with-pso-caches-in-unreal-engine)

### PSO precaching

PSO precaching is the main system in current versions. The UE 5.9 documentation says it is enabled by default. When a component loads, the engine collects the PSOs the component could need. The collection uses the component's materials, vertex factories and mesh passes. The engine compiles those PSOs asynchronously on a thread pool. [Unreal Engine docs on PSO precaching](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine)

Precaching changes what happens when a PSO is late. The renderer can delay creating the component's render proxy until the PSO is ready. The object then appears a little late. The renderer can also draw the object with the default material until its PSO is ready. The third option is to draw and accept a hitch. The documentation lists console variables for each choice. Check the defaults in your version before you rely on them.

```ini
; DefaultEngine.ini. Names taken from the UE 5.9 PSO precaching docs.
; Verify each name and default against your engine version.
[/Script/Engine.RendererSettings]
r.PSOPrecaching=1
r.PSOPrecache.Components=1
; Delay proxy creation until the component's PSOs are compiled.
r.PSOPrecache.ProxyCreationWhenPSOReady=1
; 0 skips the draw until ready. 1 draws with the default material.
r.PSOPrecache.ProxyCreationDelayStrategy=0
```

Precaching is a heuristic. A 2026 commenter described it as a newer UE5 technique that guesses which PSOs might be needed. That commenter judged Epic's proposed solutions as patchy workarounds for an architectural problem. Precaching misses state that only appears at draw time. Treat precaching as the first layer. Do not treat it as the whole fix. [HN on PSO precaching heuristics](https://news.ycombinator.com/item?id=47144896)

### Bundled PSO caches

A bundled PSO cache is a list of PSOs recorded while someone plays the game. The build ships the list. On later runs the game compiles those PSOs before the renderer needs them. A 2025 commenter quoted the documentation's three steps. Play the game. Log what is drawn. Include the log in the build. The same commenter named the weakness. If the recording playthrough never hits a code path, a player who does hit that path gets a hitch. A 2026 commenter described the recording as a pre-recorded gameplay loop. Any shader not used in the loop causes stutter. [HN quoting the bundled cache steps](https://news.ycombinator.com/item?id=45551423) · [HN on recorded gameplay loops](https://news.ycombinator.com/item?id=47144896) · [Unreal Engine docs on creating a bundled PSO cache](https://dev.epicgames.com/documentation/en-us/unreal-engine/manually-creating-bundled-pso-caches-in-unreal-engine)

The UE 5.9 documentation says a bundled cache is often unnecessary when precaching is on. A bundled cache can still cover PSOs that precaching misses. Global shaders used in the first frames after loading are one example the documentation gives. Record per platform and per graphics API.

The recording loop looks roughly like this. The steps follow the UE 5.9 bundled cache documentation. File names and folders changed between versions. Check the documentation for your version before you script the loop.

```text
1. Package the game with PSO cache support configured.
2. Run the packaged build with the PSO logging switch.
     MyGame.exe -logPSO
3. Play scripted routes that cover every level, weapon, ability,
   cosmetic, weather state and quality preset.
4. Copy the recorded *.rec.upipelinecache files into one folder.
5. Copy the stable shader key files (*.shk) from the cook output.
     Saved/Cooked/<Platform>/<Project>/Metadata/PipelineCaches
6. Merge both sets into one stable cache file.
     UnrealEditor-Cmd.exe <Project> -run=ShaderPipelineCacheTools expand
       <folder>/*.rec.upipelinecache <folder>/*.shk <folder>/<Name>.spc
7. Put the .spc file in Build/<Platform>/PipelineCaches.
8. Cook again. The cook log should show the commandlet bundling the cache.
```

### Advanced Shader Delivery

The UE 5.9 documentation describes a third mechanism called Advanced Shader Delivery. It targets Windows D3D12 Shader Model 6 builds distributed through the Microsoft Store. The build exports a database of shaders and PSOs from the cooked build. The store then precompiles shaders for supported GPU families and recent drivers. The documentation says to keep precaching and the bundled cache for players the store does not cover. Treat the feature as version specific. Check the release notes for your version. [Unreal Engine docs on avoiding runtime shader compilation](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimizing-rendering-with-pso-caches-in-unreal-engine)

### Hold the loading screen

The precaching documentation recommends designing the first loading screen around PSO compilation. `FShaderPipelineCache::NumPrecompilesRemaining()` reports outstanding compiles. The function covers both the bundled cache and precaching. Keep the loading screen up until the count reaches zero or a time limit passes.

```cpp
// Called each tick while the loading screen is visible.
// The limit stops a slow driver from trapping the player on the screen.
bool UMyLoadingScreenSubsystem::IsShaderWarmupDone(double ElapsedSeconds) const
{
    const uint32 Remaining = FShaderPipelineCache::NumPrecompilesRemaining();
    const double MaxWaitSeconds = 60.0;
    return Remaining == 0 || ElapsedSeconds > MaxWaitSeconds;
}
```

Show progress on the screen. Players tolerate a counted wait more than an unexplained one. Run the same warm-up after a driver change. The engine cannot always detect a driver cache reset. A settings menu button to rebuild the shader cache helps support teams.

## Common precache misses

Validation output turns a vague complaint into a list. The categories below recur in that list. The list is my synthesis. It is not taken from one project.

- **Runtime material swaps.** Gameplay code assigns a new material to a component after the component loaded. Precaching saw only the original material. Add the swap targets to the component's precache data or to a warm-up list.
- **Dynamic render state changes.** Code toggles a custom depth stencil, a render-in-main-pass flag or a translucency sort setting at runtime. Each change can produce a PSO that precaching never saw.
- **Spawned effects.** A Niagara system spawned for the first time during combat brings its own renderers and materials. Preload the systems for each encounter. Spawn them once behind the loading screen if the hitch persists.
- **Rare quality combinations.** A player picks a mix of settings that no recording route used. Record each preset. Record the common custom mixes your telemetry reports.
- **Global shaders on the first frames.** The precaching documentation notes that some global graphics PSOs are created in the first frames after loading. A small bundled cache can cover them.
- **Landscape and other components without delayed proxies.** The documentation warns that some components cannot delay proxy creation. Landscape is the example it gives. Those components can still hitch.

Fix each miss where the state is created. A component that changes its render state should declare the possible states up front. A system that swaps materials should load the alternatives when the parent loads. Write the fix into the component's code review checklist.

## Reduce the number of PSOs at the source

Every PSO you never create is a PSO that cannot hitch. The material rules in [rendering, materials, Nanite and Lumen](10-rendering-materials-nanite-and-lumen.md) apply here in full. The short version follows.

- Keep a small set of master materials. Make content from material instances.
- Replace static switches with runtime parameters where the cost is acceptable.
- Clear "Used with" flags that no asset needs.
- Avoid unique materials on one-off props. Each unique material adds PSOs for every mesh pass it touches.
- Watch for render state variety. Two-sided, masked and translucent variants of the same material are different PSOs.
- Audit Niagara emitters. Each renderer module with a unique material adds pipelines.

Make the PSO count a tracked metric. The cook logs shader counts per platform. Record them in CI next to the build. A jump of thousands in one change deserves a review. The [build farm chapter](17-build-farms-ci-and-derived-data.md) covers where to put that check.

## Shader compile times in the editor

Developers pay for shaders too. A 2025 commenter asked why Unreal makes them wait ten minutes to compile 30,000 shaders whenever it feels like it. In 2022 a commenter reported that the first launch of UE5 on an Apple Silicon Mac took an hour or two. The editor and `ShaderCompileWorker` both ran under Rosetta at the time. A 2026 commenter said the performance problem most people hit in Unreal is compiling shaders. [HN on waiting for 30,000 shaders](https://news.ycombinator.com/item?id=44027360) · [HN on first launch under Rosetta](https://news.ycombinator.com/item?id=30942655) · [HN on shader compiling as the common performance problem](https://news.ycombinator.com/item?id=49079877)

The editor compiles shaders through `ShaderCompileWorker` processes. The editor stores results in the Derived Data Cache, or DDC. A shared DDC lets one machine's compile results serve the whole team. UE 5.x also offers Zen as a local and shared cache server. A distributed build system can farm out shader compiles. A 2026 commenter noted that Epic's newer tools such as Horde and the Unreal Build Accelerator assume Perforce. [HN on Horde and UBA requiring Perforce](https://news.ycombinator.com/item?id=48575595) · [Unreal Engine docs on the Derived Data Cache](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-derived-data-cache-in-unreal-engine) · [Unreal Engine docs on Zen Storage Server](https://dev.epicgames.com/documentation/en-us/unreal-engine/zen-storage-server-for-unreal-engine)

A team-level plan for editor compile times follows. The plan is my synthesis.

1. **Share the DDC.** Point every workstation and build agent at a shared DDC or a Zen server. Fill the cache from CI after each content change. A fresh clone then pulls compiled shaders instead of building them.
2. **Separate engine and content changes.** A change to a common engine shader file invalidates most of the cache. Schedule those changes. Warm the cache on the farm before developers pull them.
3. **Avoid global shader edits on workstations.** Prototype engine shader changes in a separate workspace.
4. **Watch master material edits.** Editing a master material recompiles every permutation of every instance. Make master material changes in batches.
5. **Size the worker pool.** `ShaderCompileWorker` processes use CPU cores and memory. On a laptop, limit the number of workers. On a build agent, give them every core.
6. **Measure.** Log how long editor startup takes on a clean cache and on a warm cache. Put both numbers on the team dashboard.

Read [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md) for the DDC topology. Read [version control for large assets](16-version-control-for-large-assets.md) for workspace layout.

## A mitigation plan with verification

Run this plan from vertical slice to launch. Each step has a check that proves the step worked.

### Step 1. Establish a baseline

Build a test configuration with PSO tracking enabled. Clear the driver shader cache on a clean Windows machine. Play a fixed route through the slice. Record a frame-time capture with Unreal Insights. Count frames above twice the frame budget.

**Check.** Store the hitch count and the capture in the build artifacts. This number is the baseline for every later step.

### Step 2. Turn on and validate precaching

Confirm that precaching is on for your version. Turn on validation with `r.PSOPrecache.Validation`. The UE 5.9 documentation describes levels for lightweight counts and full tracking. Full tracking groups misses by mesh pass and vertex factory. Add the `PSOPrecache: Missed` and `PSOPrecache: Too Late` timers to the Insights view.

**Check.** The miss count falls on the same route. Each remaining miss has an owner. The documentation also describes `r.PSO.RuntimeCreationHitchThreshold`. That variable sets how long a runtime PSO creation must take to count as a hitch. Keep the threshold low.

### Step 3. Fix the misses at the source

Group the misses by material. Reduce static switches. Merge near-duplicate masters. Fix components that change render state after precaching. The validation output names the pass and the shader hashes. The documentation lists console variables that break into the debugger for a named material or pass.

**Check.** The material count and the PSO count in the cook log fall or stay flat. The miss count on the route falls again.

### Step 4. Record a bundled cache for what remains

Script recording routes. Cover every level, every weapon and ability, every cosmetic, every weather and time of day, and every quality preset. Include the menus. Record on each shipping graphics API.

**Check.** A clean-machine run of the route shows no PSO creation above the threshold. A second route that the recording did not use shows only a small number of misses.

### Step 5. Hold the loading screen

Wire the loading screen to `FShaderPipelineCache::NumPrecompilesRemaining()`. Add a time limit. Show progress.

**Check.** On a clean machine the first gameplay frame starts after the count reaches zero. The time limit never fires on minimum-spec hardware.

### Step 6. Separate traversal hitches

Run the route twice in one session. Hitches that remain on the second pass are not compilation hitches. Move them to the streaming work in [open worlds, streaming and memory](13-open-worlds-streaming-and-memory.md).

**Check.** The second-pass hitch list has an owner on the streaming team.

### Step 7. Test the matrix

Test NVIDIA, AMD and Intel GPUs. Test after a driver update. Test on Steam Deck if you ship there. Test the lowest preset. A 2024 commenter reminded readers that a precompilation step does not help a player who skips it. Make the warm-up hard to skip. [HN on players skipping precompilation](https://news.ycombinator.com/item?id=42159837)

**Check.** Every cell of the matrix has a capture. The hitch count in each cell is below the agreed limit.

### Step 8. Guard against regressions

Add the route to CI on a dedicated GPU machine. Clear the driver cache before each run. Fail the build when the hitch count rises above the limit. Review the shader count from the cook on every content merge.

**Check.** A deliberately added unique material on a test branch turns the CI job red.

## Review checklist

- The team can explain the difference between compilation and traversal stutter on a capture.
- PSO precaching is on and validated for the shipping engine version.
- A bundled cache covers the routes that precaching misses.
- The loading screen waits for outstanding precompiles with a time limit.
- Master materials have an owner and a static switch budget.
- The cook's shader count is tracked in CI.
- Clean-machine captures exist for each GPU vendor and the lowest preset.
- The shared DDC is warm before developers pull engine shader changes.

The tabletop exercises in [performance and content](29-tabletop-exercises-performance-and-content.md) include a stutter regression found a week before launch. Use them to rehearse this plan.
