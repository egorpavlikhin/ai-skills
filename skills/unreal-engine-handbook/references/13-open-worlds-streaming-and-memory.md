# Open worlds, streaming and memory

[Back to the guide](index.md)

An open world is a memory problem disguised as a content problem. The world is larger than RAM. The engine must load the part near the player and unload the rest. The engine must do that work while the game runs at a steady frame rate. Every system in this chapter serves that goal. Level streaming and World Partition decide what is loaded. Data layers and HLOD decide what form the loaded content takes. Large world coordinates keep positions precise far from the origin. Memory budgets and profiling tell you whether the plan fits the hardware.

Hacker News threads cover this area from two sides. Players and observers complain about traversal stutter in UE5 games. Engine developers and shipped teams describe what it took to make large worlds work. The two sides agree on one point. Large worlds in Unreal are possible. Making them smooth takes deliberate engineering work.

## Unreal was not always an open world engine

Unreal grew up on linear shooters. A professional who worked with the engines said in 2026 that open worlds in UE3 needed invasive changes. UE3 lacked geometry streaming and other pieces needed for seamless transitions between large areas. Some MMO teams used UE3 only as a renderer. They rebuilt the game tick, physics and networking themselves. A 2018 commenter made the general argument. Off-the-shelf engines were not designed from the ground up for open world simulation. Most open world games then ran on custom engines. [HN on open worlds in UE3](https://news.ycombinator.com/item?id=48758418) · [HN on general engines and open worlds](https://news.ycombinator.com/item?id=17166221)

The picture changed with UE4 and again with UE5. A 2021 developer who had shipped games alone in UE4 and Godot said UE4's tooling wins for open worlds. The same year two commenters disagreed about whether Unreal supported large-area streaming out of the box. One said the engine did not. The other pointed to the existing landscape tiling and level streaming tools. Both were partly right. The tools existed. Assembling them into a seamless world was still a project. [HN from a solo developer on UE4 open world tooling](https://news.ycombinator.com/item?id=29366533) · [HN doubting out of the box streaming](https://news.ycombinator.com/item?id=26700405) · [HN replying that streaming exists](https://news.ycombinator.com/item?id=26703649)

UE5 brought World Partition as the default for large maps. Even so, the largest projects still extend the engine. A 2025 commenter described CD Projekt Red's Witcher 4 work on UE5. The studio wrote its own World Partition streaming engine. The studio also created a new non-actor asset type for environment art. The studio added many multithreading improvements. Treat that report as calibration. A small team can ship a medium open world on stock World Partition. A AAA open world with dense content should budget for engine work. The [source builds chapter](15-source-builds-and-engine-forks.md) covers what that commitment means. [HN on CD Projekt Red extending UE5](https://news.ycombinator.com/item?id=44185495)

## Classic level streaming

Before World Partition, a large Unreal map was a persistent level plus streaming sublevels. The persistent level held what must always exist: the game mode, global lighting and streaming volumes. Sublevels held geometry and actors for each region. Streaming volumes or Blueprint calls loaded and unloaded the sublevels. `ULevelStreamingDynamic::LoadLevelInstance` can still load a level asset at runtime at any transform. [Unreal Engine docs on level streaming](https://dev.epicgames.com/documentation/en-us/unreal-engine/level-streaming-in-unreal-engine)

Classic streaming still has a place. Linear games with clear chokepoints suit sublevels. Interiors entered through a door suit sublevels. Procedural dungeons assembled from room levels suit `LoadLevelInstance`. The designer controls exactly what loads and when. The loading boundary can hide behind an elevator, a corridor or a door animation.

The cost of classic streaming is manual work. Someone must cut the world into sublevels and place the volumes. Someone must keep the cuts sensible as the world changes. Two designers who need the same sublevel block each other. World Partition was built to remove that manual layer.

## World Partition

World Partition stores one map with every actor in its own file through One File Per Actor. The [assets chapter](07-assets-references-and-loading.md) covers the source control side. At cook time the engine sorts actors into a grid of cells. At runtime streaming sources load the cells within their loading range. The player controller is the default streaming source. [Unreal Engine docs on World Partition](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-in-unreal-engine)

The editor side changes too. Designers load only regions of the map they need. The map no longer has to fit in the editor's memory at once. A 2021 commenter described UE5's streaming in the Matrix demo era as working nicely for static content loaded from a local SSD. The commenter pointed out that dynamic, modifiable worlds served over a network remained a separate problem. World Partition is built around the first case. Plan persistence of player changes yourself. [HN on UE5 streaming of static worlds](https://news.ycombinator.com/item?id=29519242)

Key decisions for a World Partition map:

- **Grid cell size and loading range.** Smaller cells stream at finer grain. Smaller cells also produce more streaming requests. The loading range must cover the distance the player can travel before a cell finishes loading. Fast vehicles need a larger range than walking characters.
- **Spatially loaded or always loaded.** Each actor has a flag that decides whether the grid streams the actor. Game-wide managers, quest givers that track state and large landmarks may need to stay loaded. Keep that list short. Every always-loaded actor is permanent memory.
- **Streaming sources beyond the player.** A cinematic camera, a fast-travel destination or a spectator needs its own streaming source. Add a `UWorldPartitionStreamingSourceComponent` to the actor that should pull cells in.
- **Level instances and packed level actors.** Reusable building blocks such as a farmhouse with its props can live in a level instance. Packed level actors merge static meshes into instanced components. Both reduce actor count. [Unreal Engine docs on level instancing](https://dev.epicgames.com/documentation/en-us/unreal-engine/level-instancing-in-unreal-engine)

Speed is the hard case. A 2022 commenter noted that adventure games with slow third-person movement stream well in Unreal. Cars and planes are much trickier. The commenter knew of no UE5 flight simulator at the time. Fast travel through dense content demands either a large loading range or lower-detail content far from the player. Both cost memory. Decide your maximum traversal speed early. Put that number in the technical design document. [HN on streaming and vehicle speed](https://news.ycombinator.com/item?id=33394618)

## Data layers

Data layers let one map hold several states. A village can exist in a peaceful version and a burned version. A night-only event can carry its own actors. An editor-only layer can hold reference geometry that never ships. Runtime data layers can be activated, loaded but hidden, or unloaded by gameplay code. The World Partition documentation links the data layer pages for your version.

Two rules keep data layers manageable. First, every runtime data layer needs one owner system. That system decides when the layer changes state. Quest code, time of day and level scripts should not all toggle the same layer. Second, count memory per layer. A loaded but hidden layer still occupies memory. A hidden burned village next to the visible peaceful village doubles the cost of that area.

## Hierarchical level of detail

HLOD replaces groups of distant actors with merged, simplified representations. The player sees a distant town as a few merged meshes with baked materials. The town's thousands of individual actors stay unloaded. In World Partition, HLOD layers define how actors merge. A build step generates the HLOD actors. The build can run from the editor or from the World Partition builder commandlet on a build agent. [Unreal Engine docs on the World Partition builder commandlet](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-builder-commandlet-reference)

```shell
UnrealEditor-Cmd.exe MyGame.uproject /Game/Maps/Overworld -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionHLODsBuilder -AllowCommandletRendering -unattended
```

Check the commandlet reference for the argument list in your version. HLOD generation can take hours on a large map. Run the build on the farm. Check the HLOD output into source control or distribute it through the [derived data pipeline](17-build-farms-ci-and-derived-data.md). Rebuild after any significant content change in a region. Stale HLOD shows as distant buildings that do not match their near versions.

The concept is old. A 2021 commenter explained how the Cesium 3D tiles format streams geography. A tree of small JSON files describes which models cover which regions of space. The viewer walks the tree from the camera position and picks a detail level by distance. The viewer downloads the needed models and evicts irrelevant ones from the GPU. HLOD with World Partition applies the same idea to authored content. [HN on how 3D tiles stream a hierarchy](https://news.ycombinator.com/item?id=26698474)

## Large world coordinates

Single-precision floats lose precision as values grow. At a few kilometers from the origin, physics jitters and animation wobbles. Rendering shows shimmering and z-fighting. Older engines worked around the limit with origin rebasing. A 2015 commenter explained that UE4 could move the world origin with a single player to keep physics precise. The same commenter noted the trick did not work with multiple players and Unreal's server model at the time. Every client needs a different origin. The server needs a consistent one. [HN on UE4 origin rebasing and multiplayer](https://news.ycombinator.com/item?id=9133576)

UE5 switched core math types to double precision. `FVector`, `FRotator`, `FTransform` and related types use doubles by default. Float variants such as `FVector3f` exist for storage and GPU data. A 2022 commenter observed that UE5 changed to doubles everywhere for large world coordinates. The commenter wondered what problems Epic had to solve. A 2025 commenter noted the memory side. A full double-precision transform is larger than a cache line. Actors were already heavy. [HN on UE5's switch to doubles](https://news.ycombinator.com/item?id=33243931) · [HN on transform size with 64-bit coordinates](https://news.ycombinator.com/item?id=43618116) · [Unreal Engine docs on large world coordinates](https://dev.epicgames.com/documentation/en-us/unreal-engine/large-world-coordinates-in-unreal-engine-5)

Doubles in C++ do not finish the job. The GPU still works in floats. The renderer keeps extra precision for large positions with its own encoding. That encoding changed across UE 5.x releases. Custom materials that read world position must use the large world coordinate aware nodes. A material that does its own world position math in plain floats reintroduces the jitter. Custom shaders, Niagara modules and plugins written for UE4 need the same review.

The practical checklist for large worlds:

- Grep project and plugin code for `FVector3f` and `float` used for world positions. Floats are fine for local offsets. Floats are wrong for absolute world positions.
- Check network serialization. Quantized vector types have range limits. A replicated position that exceeds the range gets clamped.
- Test at the far corner of the map, not only near the origin. Put an automated test level at the maximum coordinate.
- Review materials with world-aligned textures and world position offsets at the far corner.

Some projects need more than doubles. A 2025 commenter planned a plugin extending large world coordinates toward arbitrary precision for objects at extreme scales. Space games and planetary renderers live in that territory. Most games do not. [HN on extending large world coordinates](https://news.ycombinator.com/item?id=46376492)

## Traversal stutter

Traversal stutter is a hitch that happens as the player moves into a new area. The frame time spikes as content arrives. The term is now common in reviews of UE5 games. A 2024 commenter separated two typical Unreal stutters. One comes from on-demand shader compilation. The other is traversal stutter when entering new areas. The commenter said both can be fixed with a lot of work and no single trick. Teams often push the fixes to later patches. A 2026 commenter was blunter. That commenter claimed terrain traversal stutter appears in every UE5 game and often never gets fixed. Treat that claim as a player's frustration rather than a measurement. The frustration itself is real. [HN on shader stutter against traversal stutter](https://news.ycombinator.com/item?id=41818060) · [HN on traversal stutter in UE5 games](https://news.ycombinator.com/item?id=50575069)

Separate the two causes before you fix either one. Shader and PSO stutter happens the first time a material and mesh combination renders. Traversal stutter happens when the streaming system adds or removes content. The [shader chapter](12-shader-compilation-and-pso-stutter.md) covers the first. This section covers the second. A 2024 commenter attributed most UE5 stutter to the shader pipeline. Do not assume. Measure. [HN on shader compilation as the main stutter source](https://news.ycombinator.com/item?id=42157940)

Traversal hitches come from work that lands on the game thread when a cell or level finishes loading. The usual suspects:

- **Actor registration and BeginPlay.** Each streamed actor registers its components and runs its begin play logic. Heavy Blueprint construction scripts or `BeginPlay` logic multiply across a cell. A 2025 commenter recalled an Epic talk on Robo Recall. The team could spawn only 10 to 20 projectile actors per frame before hitches. The team switched to pooling. [HN on actor spawn cost and pooling](https://news.ycombinator.com/item?id=43618115)
- **Physics state creation.** Creating collision for many components in one frame costs time. Simplify collision on props. Disable collision on decorative meshes.
- **Garbage collection after unload.** Unloaded cells leave objects for the collector. A 2026 commenter named garbage collection as probably the leading cause of long hitches in poorly tuned UE games. A 2021 commenter said they spent more time than they liked hiding the collector's hitch on AAA games. A 2016 developer offered the counterpoint. That developer had not yet seen the collector as a concern in their own profiling. The developer's one bad case was a bug that made thousands of small allocations per second. The difference between those reports is object count. Fewer, larger objects keep collection cheap. [HN on garbage collection as a hitch source](https://news.ycombinator.com/item?id=50591488) · [HN on hiding the collector's hitch](https://news.ycombinator.com/item?id=26560250) · [HN on a team that saw no GC problem](https://news.ycombinator.com/item?id=12317444)
- **Storage bandwidth.** A 2022 commenter summarized a Digital Foundry analysis of a UE5 demo. A hard disk choked on asset streaming. A SATA SSD kept up. Platforms with fast storage hide streaming cost that slower PCs expose. [HN on disk speed and UE5 streaming](https://news.ycombinator.com/item?id=34001887)
- **PSO creation for newly visible materials.** The two kinds of stutter overlap here. New content brings new materials.

Some players would rather wait. A 2024 commenter wished for a setting that trades longer loading screens for fewer in-game stutters. The commenter noted that some games stream levels even when most of the commenter's VRAM and RAM sits unused. The Oblivion remaster drew the opposite complaint in 2025. A commenter found its frequent loading screens tiring. The same commenter admitted the original game had them too. Your design sits somewhere between those two reports. Choose deliberately. [HN on preferring loading screens to stutter](https://news.ycombinator.com/item?id=41818073) · [HN on loading screens in the Oblivion remaster](https://news.ycombinator.com/item?id=43967163)

### Debugging walkthrough: a hitch at the river crossing

Testers report a 120 ms hitch when riding a horse across a river into a new region. Here is a methodical approach. The steps are synthesis from standard Unreal practice.

1. **Reproduce in a cooked build.** Editor play mode loads differently. Use a development or test configuration on the target hardware.
2. **Capture a trace.** Launch with tracing that includes CPU, loading and memory channels. Channel names vary by version. A starting point is `-trace=default,loadtime,memory`. Open the capture in [Unreal Insights](11-profiling-with-unreal-insights.md). Find the long frame.
3. **Read the game thread.** Expand the long frame. Look for actor registration, component creation, `BeginPlay`, physics body creation, garbage collection or a synchronous load. A synchronous load inside a streaming frame usually means a hard reference to something outside the cell. The [assets chapter](07-assets-references-and-loading.md) shows how to find that reference.
4. **Check the streaming view.** Run `wp.Runtime.ToggleDrawRuntimeHash2D` in the build. The overlay shows the grid with loaded and pending cells. Check whether the cell finished loading before the player reached it. If not, the loading range is too short for horse speed.
5. **Fix by category.** Spread actor initialization across frames. Move heavy setup out of `BeginPlay`. Merge props into packed level actors. Simplify collision. Extend the loading range for fast travel modes. Pool frequently spawned actors.
6. **Lock the fix in.** Add an automated traversal test. A spline-driven camera flies the route in a cooked build. The test records frame times and fails on any frame above budget. Run the test nightly.

## Memory budgets

A memory budget turns "the game uses too much memory" into an engineering problem with owners. A 2023 developer said their open world game had to run in 1.3 GB of RAM at minimum spec. The developer could not see how to hit that target in Unreal. Constraints that tight are an engine choice question. Most UE5 targets are larger. Every platform still has a ceiling. Console memory figures sit under platform NDAs. Read your platform holder's documentation for the exact available memory. [HN on a 1.3 GB minimum spec](https://news.ycombinator.com/item?id=37490187)

Write a budget table early. Rows are categories. Columns are platforms. Typical categories:

| Category | Owner | Measured with |
|---|---|---|
| Textures (streaming pool and non-streamed) | Art lead | `stat streaming`, `ListTextures` |
| Meshes, including Nanite streaming data | Art lead | `memreport`, LLM |
| Animation | Animation lead | LLM tag, `memreport` |
| Audio | Audio lead | LLM tag, audio stats |
| UObjects and actors | Gameplay lead | `obj list`, LLM |
| Physics | Engine programmer | LLM tag |
| Render targets and GPU buffers | Rendering programmer | `memreport`, platform GPU tools |
| Streaming headroom | Technical director | Insights during traversal |

Measure each row in a cooked build at a few fixed locations. Repeat the measurement on every milestone. A row that grows without an owner's sign-off is a bug.

Actor count is a budget line people forget. A 2025 article showed that removing multiplayer fields from `AActor` saved a few hundred bytes per actor. A developer who worked on ABZÛ said the ABZÛ team had stripped multiplayer and other unused features from `AActor` and `UPrimitiveComponent`. Dropping built-in overlap events saved memory and cut many needless reads and writes. Others put the saving in proportion. One experienced developer calculated about 10 MB for 25,000 actors. That developer said removing one unneeded texture saves more. Another commenter said that if you have a million of something, a custom manager beats individual actors. That commenter had built a brick game that way. The lesson is about count. Keep heavy actors to the things that need actor behavior. Use instanced components, mass entities or a manager for the rest. [HN on stripping features from AActor](https://news.ycombinator.com/item?id=43618250) · [HN putting actor savings in proportion](https://news.ycombinator.com/item?id=43620688) · [HN on avoiding tens of thousands of actors](https://news.ycombinator.com/item?id=43618279) · [HN on a custom manager for a million bricks](https://news.ycombinator.com/item?id=43622853)

## The texture streaming pool

Textures usually dominate memory. The texture streamer keeps the mips each texture needs for its screen size. The streamer fits them into a fixed pool. When the wanted mips exceed the pool, the streamer drops quality. Players see blurry textures that sharpen late. Development builds print a "texture streaming pool over budget" warning on screen. [Unreal Engine docs on texture streaming](https://dev.epicgames.com/documentation/en-us/unreal-engine/texture-streaming-in-unreal-engine)

Useful commands in a development build:

```text
stat streaming            ; pool size, wanted mips, over-budget amount
stat streamingdetails     ; breakdown by texture group
ListTextures              ; every loaded texture with size and current mip
r.Streaming.PoolSize 2000 ; set the pool in MB for an experiment
```

Do not fix an over-budget pool by raising the pool size first. Find out why the wanted mips are high. Common causes are oversized textures on small props, missing mip generation, textures flagged never to stream and UI textures loaded at full size. A pool size that hides those problems on a PC with 16 GB of VRAM fails on the lowest platform. Set the pool per platform in the device profiles. Keep headroom for streaming spikes during fast traversal.

Virtual textures and Nanite change the picture. Runtime virtual textures and streaming virtual textures have their own pools. Nanite streams geometry pages into its own pool. Geometry streaming makes storage bandwidth matter even more. Add each pool to the budget table as its own row.

## Memory profiling tools

Unreal has three main memory tools. Each answers a different question.

**Low Level Memory Tracker.** LLM tags every allocation with a category such as Textures, Meshes, Animation, Audio or UObject. Launch with `-llm` and run `stat llm` or `stat llmfull` to see live totals. Add `-llmcsv` to write totals to a CSV over time. LLM answers "which category grew". LLM costs some memory and CPU. Use LLM in development and test builds, not in shipping builds. Add custom tags for your own systems with the LLM scope macros. Check the header in your version for the macro names.

**memreport.** The `memreport -full` console command writes a snapshot report to the profiling folder. The report includes object counts by class, texture lists, render target lists and level lists. Take a memreport at the same location on every milestone. Diff the reports. The diff shows which class counts and which textures appeared.

**Memory Insights.** Unreal Insights can record every allocation with a callstack. Memory Insights answers "which code allocated this" and "what was alive at time T". Recording allocations has a high overhead. Capture a short session focused on one question. [Unreal Engine docs on Memory Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)

A typical investigation uses all three. LLM shows that the Animation category grew by 300 MB since the last milestone. A memreport diff shows that a new creature set loads 180 animation sequences at the main hub. A Memory Insights capture shows the allocations come from an animation Blueprint referenced by the hub's ambient wildlife spawner. The fix is a soft reference. The [profiling chapter](11-profiling-with-unreal-insights.md) covers Insights in depth.

Measure in the right build. Editor builds carry editor-only data. Editor tooling also runs alongside the game. Editor memory figures overstate shipped memory. Make every budget decision on cooked builds.

## Loading screens done right

Every game has some loading screens. Even a seamless world needs one at startup and after fast travel. The engine's movie player can show a Slate widget or a movie while a map loads on the main thread. A minimal setup hooks the map load delegates in the game instance.

```cpp
// Requires the "MoviePlayer" module in the game's Build.cs.
#include "MoviePlayer.h"

void UMyGameInstance::Init()
{
    Super::Init();
    FCoreUObjectDelegates::PreLoadMap.AddUObject(this, &UMyGameInstance::BeginLoadingScreen);
}

void UMyGameInstance::BeginLoadingScreen(const FString& MapName)
{
    if (IsRunningDedicatedServer())
    {
        return;
    }

    FLoadingScreenAttributes Attributes;
    Attributes.bAutoCompleteWhenLoadingCompletes = true;
    Attributes.MinimumLoadingScreenDisplayTime = 1.0f;
    Attributes.WidgetLoadingScreen = FLoadingScreenAttributes::NewTestLoadingScreenWidget();
    GetMoviePlayer()->SetupLoadingScreen(Attributes);
}
```

Replace the test widget with your own Slate widget. The movie player runs its widget on a separate thread. UMG widgets that depend on game thread ticking will not animate during a blocking load. Keep the loading widget simple.

A loading screen should hide more than the map load. Keep the screen up until the world is ready to play. With World Partition, wait until the cells around the player have streamed in. `UWorldPartitionSubsystem` exposes a streaming completion query. Check its signature in your version. Also wait for the first batch of PSOs to compile if the [PSO precaching](12-shader-compilation-and-pso-stutter.md) work is still running. Then enable input. A player who drops into a world that is still streaming sees the stutter the loading screen was supposed to hide.

Fast travel inside a World Partition map follows the same rule. Fade to black. Move a streaming source to the destination. Wait for streaming to complete. Teleport the player. Fade in. The fade costs a second. Skipping the wait costs the first five seconds of play at the destination.

## Engine features and world size

Some engine features fit open worlds better than others. A 2023 commenter argued that Lumen suits games that do not need more than 60 fps and do not have open worlds. The commenter described Lumen's CPU cost on the render thread as a poor fit for CPU-heavy open world games. A 2025 developer listed problems that developer hit when using general engines for an open world RPG. Features disable each other. Some features only work when baked in the editor and cannot change at runtime. Those reports are opinions from specific projects. The [rendering chapter](10-rendering-materials-nanite-and-lumen.md) gives the full trade-offs. The practical step is to prototype the worst area of the world early. Use the target density, the target lighting and the target traversal speed. Measure on the lowest platform. [HN on Lumen and open worlds](https://news.ycombinator.com/item?id=37693840) · [HN on baked features in open world projects](https://news.ycombinator.com/item?id=44039327)

## Review checklist

- Maximum traversal speed is written down. Loading ranges cover that speed.
- Always-loaded actors are listed and justified.
- Each runtime data layer has one owning system. Hidden layers are counted in memory.
- HLOD builds run on the farm. Stale HLOD is rebuilt after content changes.
- World positions use double-precision types. Materials and shaders use the large world coordinate aware paths.
- Replicated positions fit the quantization range of their serialization type.
- A traversal test runs nightly in a cooked build and fails on frame spikes.
- The memory budget table has owners. Measurements come from cooked builds on target hardware.
- The texture pool is set per platform. Over-budget warnings are treated as bugs.
- Loading screens stay up until streaming and PSO precaching are complete.

## Exercise: the far corner and the fast horse

Take the largest map in your project. Place a test actor at the point farthest from the origin. Walk a character there in a cooked build. Note any jitter in animation, physics or rendering. Then pick the fastest traversal mode in the game. Record an Insights trace while crossing three region boundaries at full speed. List every frame above budget with its top game thread cost. For each spike, assign one category: actor initialization, physics creation, garbage collection, synchronous load or PSO creation. Fix the largest category first. Repeat the run. Add the run to the nightly test suite once it passes.
