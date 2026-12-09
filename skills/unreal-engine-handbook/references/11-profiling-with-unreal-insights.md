# Profiling with Unreal Insights

[Back to the guide](index.md)

Most Unreal performance arguments end in the same place. Somebody has to measure. A 2025 commenter who had worked on AAA and AA games was blunt about how rarely that happens. Most programmers, including engine programmers, rarely think about performance. Someone pulls out a profiler only when things look visibly bad. This chapter is for the team that wants to profile before things look bad. It covers frame budgets, the quick `stat` commands, Unreal Insights traces, GPU capture tools and the threads that make up an Unreal frame. It ends with a worked session from symptom to fix. Rendering features are explained in [rendering, materials, Nanite and Lumen](10-rendering-materials-nanite-and-lumen.md). Hitches caused by pipeline compilation have their own chapter in [shader compilation and PSO stutter](12-shader-compilation-and-pso-stutter.md). [HN on how rarely game programmers profile](https://news.ycombinator.com/item?id=45068758)

Hacker News has fewer detailed profiling stories than rendering arguments. The commenters below supply the principles. The procedures in this chapter come mainly from Epic's documentation and from my own synthesis. The text says which is which.

## Frame budgets

A frame budget is the time one frame may take. A 60 Hz game has 16.6 ms. A 30 Hz game has 33.3 ms. A 120 Hz mode has 8.3 ms. The budget applies to each thread separately. The game thread, the render thread and the GPU work in a pipeline. Each must finish its share of a frame within the budget. The slowest one sets the frame rate.

Write the budget per system. A shooter at 60 Hz on console might start with the split below. The numbers are an illustration, not a recommendation.

| Thread | Budget | Main consumers |
|---|---|---|
| Game thread | 10 ms | Actor tick, animation update, AI, physics setup, Blueprint logic, UI |
| Render thread | 10 ms | Visibility, culling, mesh draw command setup |
| RHI thread | 8 ms | Submitting commands to the graphics API |
| GPU | 15 ms | Base pass, shadows, lighting, translucency, post-processing |

Leave headroom. The budget must hold in the worst scene the game ships. A busy combat scene with many characters breaks budgets that an empty corridor meets. Measure minimum frame rate as well as the average. A 2023 commenter who was exploring game development out of curiosity chose minimum frame rate as the metric to optimize. That commenter described Fortnite's competitive mode as a case where client and server performance collapsed once many players met in one area. Casual play rarely triggered it. Test the crowded case on purpose. [HN on optimizing for minimum frame rate](https://news.ycombinator.com/item?id=36440831)

Frame-time consistency matters as much as the mean. A 2025 commenter described why Digital Foundry focuses on frame timing. A locked, hitch-free 30 fps can feel better than an unstable 60. Track the 1% low frame time and the count of frames above twice the budget. Those two numbers catch hitches that an average hides. [HN on Digital Foundry and frame timing](https://news.ycombinator.com/item?id=44861220)

## The threads in an Unreal frame

Unreal splits a frame across several threads.

- **The game thread** runs gameplay. Actor and component ticks, Blueprint execution, animation update, AI and most of the gameplay framework run here.
- **The render thread** turns the game state into rendering work. It performs visibility and culling. It builds mesh draw commands.
- **The RHI thread** translates rendering work into calls to Direct3D 12, Vulkan, Metal or a console API.
- **Worker threads** run task graph jobs. Animation evaluation, physics, streaming and parallel rendering tasks use them.
- **The GPU** executes the submitted commands.

Gameplay code mostly lives on one thread. A 2017 commenter knew that UE4 ran all game logic on a single thread. Code could not touch UObjects from other threads. A 2023 commenter said the same of current Unreal. In their account all gameplay code runs on a single thread. The default game framework leads developers toward slow object-oriented code with too much pointer chasing. That commenter added that Unreal ships fairly advanced profiling tools to find those problems. [HN on UE4 game logic on one thread](https://news.ycombinator.com/item?id=15560813) · [HN on Unreal gameplay code and profiling tools](https://news.ycombinator.com/item?id=37514386)

The threads pipeline frames. The render thread usually works one frame behind the game thread. The GPU works behind that. A 2017 commenter explained the wider idea. Many engines run the game loop at a different rate from the render loop. The commenter said UE4 came with that kind of asynchronous architecture out of the box. A 2021 commenter pointed out that a tutorial describing a game thread and a render thread for "upcoming" UE4 was long out of date. Check the threading model of your engine version before you design around it. Newer versions moved more work to parallel tasks. [HN on game loop and render loop rates](https://news.ycombinator.com/item?id=15557909) · [HN on dated descriptions of UE4 threading](https://news.ycombinator.com/item?id=26535562)

Single-thread bottlenecks show up in shipped games. A 2024 commenter cited Digital Foundry's analysis of Star Wars Jedi: Survivor. That game was heavily bound by single-thread performance even on fast CPUs. The commenter said only the developers could explain why. A profile is how the developers would find out. [HN on single-thread bound Unreal games](https://news.ycombinator.com/item?id=41818060)

## Quick checks with stat commands

Start every investigation with `stat unit`. The UE 5.9 documentation describes the command. `stat unit` shows the time for the frame, the game thread, the draw thread, the GPU, the RHI thread and dynamic resolution. The documentation says to run the command in a non-debug build. [Unreal Engine docs on stat commands](https://dev.epicgames.com/documentation/en-us/unreal-engine/stat-commands-in-unreal-engine)

Read `stat unit` like this.

- **Frame** is the total time for one frame.
- **Game** is the game thread.
- **Draw** is the render thread.
- **RHIT** is the RHI thread.
- **GPU** is the GPU time for the frame.

The largest of Game, Draw, RHIT and GPU is usually the bottleneck. Frame close to Game means the game thread is the limit. Frame close to GPU means the GPU is the limit. Use `stat unitgraph` to see the values over time. A graph shows hitches that the numbers hide.

The next layer of commands narrows the search.

```text
stat unit            ; per-thread times
stat unitgraph       ; the same values as a graph
stat fps             ; frame rate and frame time
stat game            ; game thread breakdown such as tick time
stat gpu             ; GPU time per rendering pass
stat scenerendering  ; render thread counters, draw calls, visibility
stat rhi             ; RHI counters such as draw primitive calls
stat initviews       ; visibility and culling cost
stat streaming       ; texture streaming pool state
stat memory          ; high-level memory counters
profilegpu           ; one-frame GPU breakdown in the editor
```

Command names and outputs change between versions. Check the stat commands page for your version.

Do not trust editor numbers for shipping decisions. The editor runs extra systems. Play In Editor shares the process with the editor's own rendering. Use a Development or Test build on the target hardware for every measurement you plan to act on.

## CPU-bound or GPU-bound

Decide which side limits the frame before you open a deep profiler. Use these tests. They are standard practice. The combination is my synthesis.

1. **Read `stat unit`.** Compare Game, Draw, RHIT and GPU against Frame.
2. **Change resolution.** Run `r.ScreenPercentage 50`. A GPU-bound frame gets much faster. A CPU-bound frame barely changes.
3. **Remove the frame cap.** Turn off VSync and `t.MaxFPS` limits. A capped frame hides the real cost.
4. **Change the scene, not the pixels.** Stop AI updates or hide half the characters. A game-thread-bound frame gets faster.
5. **Pause the game.** Use `pause` with the camera still rendering. Game-thread cost drops. Render and GPU cost stay.

Engine features can move the bottleneck with a click. A 2022 commenter said many games are GPU-bound on common machines. In their account less experienced developers do not understand what lighting, shadows and post-processing cost. Unity and Unreal let a team switch on very expensive features with a few mouse clicks. Run the five tests again every time a project setting changes. [HN on costly engine features and GPU-bound games](https://news.ycombinator.com/item?id=30802673)

## Unreal Insights

Unreal Insights is Epic's trace-based profiler. The application records events from the engine into a trace. The Insights tool analyzes the trace later or during a live session. The UE 5.9 documentation describes the parts. Trace sessions are stored in `.utrace` files. The engine sends trace data to `UnrealTraceServer`. The Insights tool includes Timing Insights, Memory Insights, Networking Insights, Slate Insights, Asset Loading Insights, Cooking Insights and Audio Insights. [Unreal Engine docs on Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine)

### Channels

Trace data comes from channels. Each event type belongs to one or more channels. An event on a disabled channel is not recorded. The UE 5.9 trace documentation lists the channels enabled by default. They are Bookmark, Cpu, Frame, Gpu, Log, Region and Screenshot. The same page lists channels such as AssetLoadTime, File, Task and memory channels. [Unreal Engine docs on Trace](https://dev.epicgames.com/documentation/en-us/unreal-engine/trace-in-unreal-engine-5)

Choose channels by question. Each extra channel adds overhead and file size.

| Question | Channels to add | Insights view |
|---|---|---|
| Why is the frame slow? | Default channels | Timing Insights |
| Which Blueprint or function is slow? | Default plus named stat events | Timing Insights timers |
| Why does memory grow? | Memory allocation channels | Memory Insights |
| Why does loading hitch? | AssetLoadTime and File | Asset Loading Insights |
| Why is bandwidth high? | Networking channel | Networking Insights |
| Which UI widget is slow? | Slate channel | Slate Insights |
| Why does a PSO hitch? | Default channels with precache validation | Timing Insights timers |

Start a trace from the command line or from the console. The exact switches depend on the engine version. The examples below follow the pattern in the UE 5.9 trace documentation. Verify each switch for your version.

```text
:: Record to a file with the default channels plus loading.
MyGame.exe -trace=default,assetloadtime,file -tracefile=D:\Traces\combat.utrace

:: Add named events for Blueprint and stat scopes. Higher overhead.
MyGame.exe -trace=default -statnamedevents

:: Start and stop from the console during a session.
trace.start combat_market
trace.stop
```

Add a bookmark at each test step. Bookmarks make traces from different builds comparable. Use `TRACE_BOOKMARK` in C++ or a console command from the test script.

### Instrument your own code

Insights shows engine scopes by default. Add scopes to your own systems. A named scope costs very little when the channel is off.

```cpp
#include "ProfilingDebugging/CpuProfilerTrace.h"

void UCrowdSubsystem::Tick(float DeltaTime)
{
    TRACE_CPUPROFILER_EVENT_SCOPE(UCrowdSubsystem::Tick);

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(Crowd_UpdateTargets);
        UpdateTargets(DeltaTime);
    }
    {
        TRACE_CPUPROFILER_EVENT_SCOPE(Crowd_Avoidance);
        RunAvoidance(DeltaTime);
    }
}
```

Name scopes after systems and phases. A scope named after a system answers the planning question "which team owns this cost". The [Unreal C++ idioms chapter](05-unreal-cpp-idioms-and-tooling.md) covers other macros. Keep instrumentation in shipping code paths. Test and Shipping configurations can compile tracing out.

### Memory, loading and networking traces

Memory Insights records allocation events and rebuilds the memory pattern during analysis. Use it for growth across a session. Asset Loading Insights shows load time per package and asset type. The documentation says it also helps check whether async loading respects package priorities. Networking Insights shows replication traffic per connection and per property. The chapters on [open worlds, streaming and memory](13-open-worlds-streaming-and-memory.md) and [networking and replication](20-networking-and-replication.md) use these views. [Unreal Engine docs on Memory Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine) · [Unreal Engine docs on Networking Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-insights-in-unreal-engine)

Keep a sense of scale when a memory number looks interesting. A 2025 thread discussed an article that saved 328 bytes per actor by stripping multiplayer data. An experienced Unreal developer replied with numbers. A level with 25,000 actors would save about 10 MB. That level would have bigger problems than 10 MB. Removing one unneeded texture or compressing one animation better would save more. Another commenter in the thread asked for numbers before any claim about cache effects. The game thread might be spending its time on navigation mesh queries instead. Profile first. Optimize the largest measured cost. [HN on memory savings in context](https://news.ycombinator.com/item?id=43620688) · [HN asking for numbers before optimizing](https://news.ycombinator.com/item?id=43622238)

## GPU capture tools

Insights shows GPU time per pass. It does not show what each draw call did. Use a GPU capture tool for that.

- **RenderDoc** captures a frame and lets you step through every draw and dispatch. It shows textures, buffers and pipeline state. Unreal has a RenderDoc plugin. [Unreal Engine docs on RenderDoc](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-renderdoc-with-unreal-engine)
- **PIX** is Microsoft's tool for Direct3D 12 on Windows and Xbox. It adds GPU timing and occupancy data to frame captures.
- **Vendor tools** such as NVIDIA Nsight Graphics, AMD Radeon GPU Profiler and console tools show hardware counters. Use them to find out why a pass is slow on one vendor's hardware.

A frame capture can settle an argument. In 2021 a commenter reported that colleagues had run the first UE5 demo and analysed it in RenderDoc. The capture suggested Nanite largely delivered its promise. A third-party write-up from the same period reverse-engineered Nanite from RenderDoc captures. [HN on analysing Nanite in RenderDoc](https://news.ycombinator.com/item?id=27350830) · [HN pointing to a RenderDoc analysis of Nanite](https://news.ycombinator.com/item?id=27344313)

Read GPU captures with the renderer's structure in mind. A 2025 commenter who builds a Nanite-like renderer explained where Nanite spends time. Raster speed is not the main cost. The many passes, dispatches and memory accesses cost more. Material resolve after the visibility buffer adds more. A capture of a Nanite scene therefore shows many small compute dispatches. Look at their total. [HN on where Nanite spends GPU time](https://news.ycombinator.com/item?id=42619418)

Tool quality varies by platform. A 2021 commenter compared Android GPU tools with RenderDoc, the Xcode tools, PIX and Sony's Razor. In their account Android lagged far behind at the time. A 2026 commenter said profiling and debugging tools on Windows are radically better than on other desktop platforms. Plan your profiling hardware around the tools. A Windows PC with the same GPU vendor as the target often gives the fastest iteration. [HN on GPU tooling across platforms](https://news.ycombinator.com/item?id=29746114) · [HN on Windows profiling tools](https://news.ycombinator.com/item?id=47994319)

## Reading GPU time per pass

A GPU-bound frame needs a per-pass breakdown. `stat gpu` gives one in a running build. `profilegpu` gives a one-frame tree in the editor. Insights shows GPU scopes on the GPU track when the Gpu channel is on. All three group the frame by rendering pass. [Unreal Engine docs on Timing Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/timing-insights-in-unreal-engine)

Read the breakdown against the budget table from the start of this chapter. The usual suspects in a UE5 frame follow. The list is my synthesis.

- **Base pass and Nanite passes.** Cost rises with screen resolution and material complexity. Overdraw from foliage pushes it up.
- **Shadow depths.** Cost rises with the number of shadow-casting lights and with invalidated virtual shadow map pages.
- **Lumen scene and screen probes.** Cost depends on the Lumen quality settings and on the internal resolution.
- **Translucency.** Particles and glass stack up. Each layer shades again.
- **Post-processing.** Depth of field, bloom and motion blur each cost a fixed share at a given resolution.
- **Upscaler.** TSR or a vendor upscaler costs a fixed amount. That cost is usually repaid by a lower internal resolution.

Change one thing at a time. Toggle a pass with its console variable and record the change in GPU time. Write the measured cost of each feature into the scalability presets. The [rendering chapter](10-rendering-materials-nanite-and-lumen.md) explains what each pass does.

## Hitches versus slow frames

A slow frame and a hitch need different tools. A slow frame is slow every time. Averages and per-pass breakdowns find it. A hitch is one frame that takes far longer than its neighbors. Averages hide it.

Find hitches in Timing Insights. Open the Frames panel. Sort or scan for the tallest bars. Select one long frame. Look at what ran on each thread in that frame only. The thread that stalls tells you the category.

- **Game thread stalls** often come from synchronous loads, large actor spawns, garbage collection or a Blueprint that does too much on one event.
- **Render thread or RHI thread stalls** often come from pipeline state creation. The [shader compilation chapter](12-shader-compilation-and-pso-stutter.md) covers that case in full.
- **Waits on the GPU** mean the GPU fell behind. Look for a one-off expensive pass such as a shadow cache rebuild.

Garbage collection deserves a specific check. A collection pass appears as a long scope on the game thread. Its length grows with the number of live UObjects. The [garbage collection chapter](02-uobject-reflection-and-garbage-collection.md) explains how to reduce object counts and spread collection work.

Loading hitches need the loading channels. Record AssetLoadTime and File together. Asset Loading Insights shows which package loaded on the frame of the hitch. A synchronous load of a large asset during gameplay is the classic cause. Replace it with an asynchronous load issued earlier. The [assets and loading chapter](07-assets-references-and-loading.md) shows the patterns.

Count hitches the same way in every report. One simple rule is a frame longer than twice the budget. Report the count per minute of the test route. A number per minute lets you compare routes of different length.

## Profile on target hardware

A developer workstation lies about performance. It has more cores, more memory and a faster GPU than most players. Its drivers already hold compiled shaders. Profile on the minimum-spec PC, on each console and on a Steam Deck if you ship there.

Set up a performance lab. The checklist below is my synthesis.

- One machine per target class. Keep each machine at a fixed driver and OS version. Record those versions in each report.
- A Test build configuration with tracing enabled and most debug checks removed.
- A scripted camera path or a replay for each test level. Run the same path on every build.
- Automated trace capture with bookmarks at each step.
- A results store that keeps the `.utrace` files next to the build number.
- A dashboard that shows per-thread times, the 1% low and the hitch count per level.

Automate the runs. The [automated testing chapter](22-automated-testing.md) shows how to drive the game from Gauntlet or a functional test. The [build farm chapter](17-build-farms-ci-and-derived-data.md) shows where to schedule the runs.

## A worked profiling session

The session below is a composite example. It combines common Unreal failure modes. It is not a report from one studio.

### Symptom

A co-op action game targets 60 Hz on PC and console. Playtesters report drops to about 40 fps in the market district. The drops happen when a large enemy wave spawns. The empty market runs at a steady 60.

### Step 1. Reproduce and measure

The performance engineer builds a Test configuration. She records a replay of the wave on the minimum-spec PC. `stat unit` during the wave shows these values.

```text
Frame  24.8 ms
Game   24.1 ms
Draw    9.2 ms
RHIT    6.0 ms
GPU    13.5 ms
```

Frame tracks Game. The game thread is the bottleneck. GPU time is within budget.

### Step 2. Confirm with a resolution test

She runs `r.ScreenPercentage 50` during the same replay. Frame time stays near 24 ms. GPU time falls. The frame is CPU-bound on the game thread. Graphics settings will not fix this frame.

### Step 3. Capture a trace

She launches the replay with the default trace channels and named stat events.

```text
MyGame.exe -trace=default -statnamedevents -tracefile=D:\Traces\market_wave.utrace
```

She adds a bookmark when the wave spawns. In Timing Insights she selects the frames after the bookmark. She sorts the timers by exclusive time on the game thread.

### Step 4. Read the trace

Three costs stand out.

1. Enemy Blueprint ticks take 7 ms in total. Each of 80 enemies runs a Blueprint `Tick` with a loop over all players and all cover points. The loop performs vector math in Blueprint nodes.
2. Character movement takes 6 ms. Every enemy runs full movement updates at full rate, including those behind the camera.
3. Animation update takes 5 ms. Every enemy evaluates its Animation Blueprint on the game thread.

The Blueprint finding matches practitioner experience. A 2023 commenter said one AAA game they worked on did literal math in Blueprints. The team then wondered why it could not hit 60 fps. That commenter estimated general Blueprint use at about 10 times slower than C++. Exposing C++ functions to Blueprint mitigates much of the cost. A 2025 commenter described the usual path. Teams prototype in Blueprint and then convert hot paths to C++. [HN on Blueprint math and missing 60 fps](https://news.ycombinator.com/item?id=37513903) · [HN on converting Blueprint hot paths to C++](https://news.ycombinator.com/item?id=43619995)

### Step 5. Fix in order of measured cost

- Move the cover search to a C++ function in a subsystem. Run it once per frame for all enemies. Spread the work across frames with a fixed budget per frame.
- Set enemy tick intervals by distance and visibility. Far enemies tick at 10 Hz. Hidden enemies skip cosmetic updates.
- Turn on animation update rate optimization for distant enemies. Move animation evaluation to worker threads where the Animation Blueprint allows it.
- Reduce character movement cost for distant enemies with simpler movement modes.

The [gameplay architecture chapter](06-gameplay-architecture.md) covers tick management and significance in more depth.

### Step 6. Verify

She records the same replay on the same machine with the new build. `stat unit` now shows Game at 13 ms during the wave. The trace confirms each fix moved its own timer. Frame time now tracks GPU time at 14 ms. The 1% low rises from 31 fps to 55 fps. She stores both traces with the build numbers. She adds the replay to the nightly performance run with a game-thread budget of 14 ms.

### Step 7. Look at the next bottleneck

The frame is now close to GPU-bound. The next optimization belongs to the GPU. A RenderDoc or PIX capture of the wave frame is the next step. Fixing one bottleneck always reveals the next one.

## A second example: the editor itself

Profiling applies to tools as well. A 2025 article examined why the Unreal Editor launched slowly. A commenter quoted the cause. A function that seemed to set tooltip text actually spawned a full tooltip widget with sub-widgets and helper objects. The editor did this for every tooltip at startup. Up to version 5.6, the article said, the tooltip text alone took about a gigabyte of storage. The fix was to create tooltips lazily. The lesson carries over to game code. An innocent-looking setter can hide object creation. A trace shows where the time goes. Guesses do not. [HN quoting the editor tooltip finding](https://news.ycombinator.com/item?id=45147729)

## Who owns performance

Tools do not help a team that has nobody to use them. A 2026 commenter said a studio needs a few engine programmers to use UE5 efficiently. Artists and designers can do most of the development. Without engine programmers the optimization will be poor. A 2025 commenter said the culprit in slow UE5 games is often something simple such as oversized textures. [HN on needing engine programmers for optimization](https://news.ycombinator.com/item?id=48820678) · [HN on oversized textures](https://news.ycombinator.com/item?id=45358471)

Assign an owner for each budget line. Review the dashboard weekly. Make a budget regression block a milestone the way a crash would. The [team workflow chapter](27-team-workflow-and-production.md) covers how to fit this into production.

## Review checklist

- Each thread has a written budget for each target platform.
- Every performance claim comes with a trace or a `stat unit` capture from a non-debug build.
- The team runs the CPU-bound and GPU-bound tests before choosing a fix.
- Gameplay systems have named trace scopes.
- The lab has one machine per target class with fixed drivers.
- Scripted replays run nightly. Results include the average, the 1% low and the hitch count.
- GPU captures exist for the heaviest scene on each platform.
- Every fix is verified with the same replay on the same machine.

The tabletop exercises in [performance and content](29-tabletop-exercises-performance-and-content.md) walk a team through a frame-rate regression and a memory leak with these tools.
