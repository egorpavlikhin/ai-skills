# Build farms, CI and derived data

[Back to the guide](index.md)

A web service build compiles code and runs tests. An Unreal build compiles an engine and a game for several platforms. It compiles thousands of shaders, cooks gigabytes of assets, packages the result and copies it to test hardware. General purpose CI can run those steps. It cannot make them fast without help. This chapter covers the tools Epic ships for automation: Unreal Automation Tool, BuildCookRun, BuildGraph, Horde and Unreal Build Accelerator. It covers distributed compilation, the derived data cache, agent sizing, artifact storage and pipeline design. Practitioners disagree about how much of Epic's own stack a studio should adopt. The chapter explains the conditions that favor each side.

## The shape of an Unreal pipeline

Every Unreal pipeline runs the same stages in some order.

1. Sync engine and project source at a fixed changelist.
2. Compile tools, the editor target and the game targets.
3. Cook content for each target platform.
4. Stage and package the cooked content with the binaries.
5. Run automated tests against the editor and against packaged builds.
6. Archive artifacts and publish them to testers, stores or platform portals.

Compilation and cooking dominate the time. [Shader compilation and PSO stutter](12-shader-compilation-and-pso-stutter.md) explains why cooking is expensive. [Packaging, cooking and platforms](18-packaging-cooking-and-platforms.md) covers the cook and package steps in detail. This chapter focuses on how the farm runs them.

## Unreal Automation Tool and BuildCookRun

Unreal Automation Tool (UAT) is a C# program that drives the engine's command line tools. You invoke it through `RunUAT.bat` or `RunUAT.sh`. Its most used command is `BuildCookRun`. That command compiles, cooks, stages, packages and archives in one call. [Unreal Engine docs on Unreal Automation Tool](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-automation-tool-for-unreal-engine) · [Unreal Engine docs on build operations](https://dev.epicgames.com/documentation/en-us/unreal-engine/build-operations-cooking-packaging-deploying-and-running-projects-in-unreal-engine)

```bat
Engine\Build\BatchFiles\RunUAT.bat BuildCookRun ^
  -project="<ProjectDir>\MyGame.uproject" ^
  -platform=Win64 -clientconfig=Shipping ^
  -build -cook -stage -pak -archive ^
  -archivedirectory="<ArtifactDir>\Win64" ^
  -nop4 -utf8output
```

Treat that command as a starting point. Flag names and defaults shift between versions. Run it from a clean agent once to confirm it works for your engine release. Add `-server -serverplatform=Linux` for a dedicated server. Use `-iterate` for incremental cooks on agents that keep their workspace.

A single `BuildCookRun` call is fine for a small project. It does not parallelize across machines. It also hides failures inside one long log. Larger teams split the steps with BuildGraph.

## BuildGraph

BuildGraph is an XML scripting system for build pipelines. A script declares nodes and the agents that run them. Each node lists what it requires and what it produces. BuildGraph can run every node on one machine. It can also export the graph to a CI system that schedules nodes across agents. Epic's installed engine build is itself a BuildGraph script. [Unreal Engine docs on BuildGraph](https://dev.epicgames.com/documentation/en-us/unreal-engine/buildgraph-for-unreal-engine)

A minimal graph for one game looks like the sketch below. It has not been run. Check the element and attribute names against the BuildGraph reference for your engine version.

```xml
<?xml version='1.0' ?>
<BuildGraph xmlns="http://www.epicgames.com/BuildGraph"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://www.epicgames.com/BuildGraph ../../Engine/Build/Graph/Schema.xsd">

  <Option Name="ProjectFile" DefaultValue="" Description="Full path to MyGame.uproject"/>

  <Agent Name="Compile Win64" Type="Win64">
    <Node Name="Compile Editor" Produces="#EditorBinaries">
      <Compile Target="MyGameEditor" Platform="Win64" Configuration="Development"
               Arguments="-Project=&quot;$(ProjectFile)&quot;"/>
    </Node>
    <Node Name="Compile Game" Produces="#GameBinaries">
      <Compile Target="MyGame" Platform="Win64" Configuration="Shipping"
               Arguments="-Project=&quot;$(ProjectFile)&quot;"/>
    </Node>
  </Agent>

  <Agent Name="Cook Win64" Type="Win64">
    <Node Name="Cook Windows" Requires="#EditorBinaries">
      <Cook Project="$(ProjectFile)" Platform="Windows"/>
    </Node>
  </Agent>

  <Aggregate Name="Nightly" Requires="Compile Game;Cook Windows"/>
</BuildGraph>
```

```bat
Engine\Build\BatchFiles\RunUAT.bat BuildGraph ^
  -Script="MyGame\Build\Nightly.xml" -Target="Nightly" ^
  -set:ProjectFile="<ProjectDir>\MyGame.uproject"
```

The value of BuildGraph is the dependency graph. The cook waits only for the editor binaries. The shipping compile runs in parallel on another agent. A failed node reruns alone. The graph also documents the pipeline in one reviewed file.

BuildGraph has a cost. A former Epic engineer pointed it out in 2026. Every BuildGraph node runs inside UAT. Each node therefore needs a machine with the engine synced. The engineer objected to using a fully synced engine node just to send one HTTP request. Uploading a finished build to Steam with `steamcmd` does not need the engine either. Neither does pushing a remote config file for a content hotfix. Keep those steps in plain CI jobs outside BuildGraph. [HN from a former Epic engineer on BuildGraph overhead](https://news.ycombinator.com/item?id=46910658)

## Horde and Unreal Build Accelerator

Horde is Epic's build automation and remote execution server. It schedules BuildGraph jobs, tracks build health and provides compute for distributed work. Unreal Build Accelerator (UBA) distributes compilation and other work across machines. UBA can use Horde as its source of remote compute. [Unreal Engine docs on Horde](https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-in-unreal-engine)

Practitioners split on whether a studio should adopt them. A 2026 commenter argued for build systems that understand the game's build graph. The commenter said few vendors serve game studios. The ones that do charge a king's ransom, with Incredibuild as the example. Without graph awareness a studio waits longer or keeps dirty incremental workspaces. Dirty workspaces introduce transient bugs. The commenter saw Horde and UBA as tools that grew from those needs. That commenter said a general purpose approach would leave some builds waiting over a day. [HN on why game studios need graph-aware build systems](https://news.ycombinator.com/item?id=46910347)

The former Epic engineer quoted above replied with the opposite view. That engineer agreed that build tools must understand the game. The engineer argued that CI systems should stay general purpose. FASTBuild, Incredibuild, SN-DBS and sccache already provide caching and distribution. Compiling a game engine is not very different from compiling a web browser. The engineer had worked at two studios that used general purpose CI. Both pushed out builds in under fifteen minutes. The engineer said Horde and UBA exist to handle how Epic works internally. A studio without Epic's constraints does not share its needs. [HN on general purpose CI for Unreal](https://news.ycombinator.com/item?id=46910658)

Another 2026 commenter added operational details. Horde configuration can live only locally or in Perforce. Horde supported only Perforce at that time. That commenter had never seen distributed UBA deployed without Horde. SN-DBS, FASTBuild and Incredibuild were more popular in that commenter's experience. A third commenter ran into disk trouble with Horde. Its storage is tightly coupled to caches, object files and database references. Manual cleanup was hard and risky. Configuring Horde to keep fewer artifacts let it clean itself. Cleanup still needs free disk space to run. A 2025 commenter noted that UGS and Horde do not run on Linux. [HN on Horde and Perforce](https://news.ycombinator.com/item?id=48581177) · [HN on Horde disk usage](https://news.ycombinator.com/item?id=47675159) · [HN on Horde and Linux](https://news.ycombinator.com/item?id=43504225)

Use this test. Adopt Horde and UBA when the team already uses Perforce and Unreal Game Sync. Adopt them when Windows agents dominate and the team wants Epic's dashboards for build health. Stay with Jenkins, TeamCity, GitLab CI or similar when the team uses Git. Stay with them when the team already runs a general CI system well. Stay with them when much of the pipeline is not Unreal work. In either case keep store uploads and notifications out of BuildGraph. Check the Horde documentation for current source control support before deciding. Support may have widened since these comments.

## Distributed compilation

Compilation spreads well across machines. Several tools do the spreading.

- **Incredibuild** is the long-standing commercial option. A 2019 commenter said most C++ shops the commenter worked at used MSVC with Incredibuild. Another engineer objected to its per-core licensing in 2023. That engineer's studio would have spent more on licenses each year than on hardware. [HN on Incredibuild in C++ shops](https://news.ycombinator.com/item?id=19349432) · [HN on Incredibuild's per-core cost](https://news.ycombinator.com/item?id=37280599)
- **SN-DBS** from SN Systems is used by many game developers. A 2025 commenter said it distributes compilation, shader compilation and custom jobs. The commenter's team had moved to it from Incredibuild. Colleagues were evaluating FASTBuild. [HN on SN-DBS](https://news.ycombinator.com/item?id=43008797)
- **FASTBuild** is open source with caching and distribution. A UE4 team planned to adopt it for persistent caching on Mac agents in 2021. [HN on FASTBuild for UE4](https://news.ycombinator.com/item?id=29528882)
- **UBA** ships with the engine and pairs with Horde, as described above.

Distribution helps clean builds most. Incremental builds on a developer machine depend more on adaptive unity and include hygiene. [UBT, UHT, modules and plugins](14-ubt-uht-modules-and-plugins.md) covers those. One 2022 commenter took about thirty minutes for a full UE5 build on a 16-core desktop. The commenter noted that a full build can use far more cores through Incredibuild. [HN on full builds and Incredibuild](https://news.ycombinator.com/item?id=33347744)

## The derived data cache

Unreal converts source assets into platform-ready data. Compiled shaders, compressed textures, built meshes and cooked audio are all derived data. The engine stores the results in the derived data cache (DDC). Each entry has a key built from the inputs and the version of the code that produced it. When the key matches, the engine reuses the stored result instead of rebuilding it. [Unreal Engine docs on the derived data cache](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-derived-data-cache-in-unreal-engine)

The DDC has layers.

- **Local DDC.** A per-machine cache on the developer's disk. It is fast and private.
- **Shared DDC.** A network share or server that the whole team and the build farm read and write. The first person to build an asset pays the cost. Everyone else downloads the result.
- **Cloud DDC.** A shared cache reachable over the internet. Remote developers use it when a LAN share is too slow or out of reach.
- **Zen.** Epic's storage server. In UE 5.x it serves as the local cache and as a store for cooked output. Check the Zen documentation for the role it plays in your version. [Unreal Engine docs on Zen](https://dev.epicgames.com/documentation/en-us/unreal-engine/zen-storage-server-for-unreal-engine)

Point every machine at the same shared cache. The DDC documentation describes the `UE-SharedDataCachePath` environment variable. It overrides the shared cache location without editing project config. Set it on each workstation and agent.

```bat
setx UE-SharedDataCachePath "\\ddc-server\UnrealDDC"
```

The `-ddc=` command line argument selects a cache graph for a single run. Use it on agents that should run without the shared layer. A cold agent that must never pollute the shared cache is one example. Check the graph names in your engine's `BaseEngine.ini` before relying on a specific value.

A 2025 commenter explained why central caches matter for farms. The more build agents a team runs, the older each agent's workspace becomes. Scaling up or recycling agents makes the next builds very slow. Engines answer that with central intermediate caches. The commenter named Unreal's UBA and Unity's Cache Server as examples. A 2024 commenter moved the DDC onto the same deduplicated ReFS volume as the commenter's workspaces. The move cut the DDC footprint further. [HN on central caches for build farms](https://news.ycombinator.com/item?id=45675588) · [HN on the DDC on a deduplicated volume](https://news.ycombinator.com/item?id=40781865)

Run a nightly job that warms the shared DDC. The job syncs the latest content. It opens or cooks every map for each platform. It then writes the results to the shared cache. Developers who sync in the morning then download shaders instead of compiling them. Check the cache's free space each night. Prune old entries on a schedule. A full shared cache slows the whole team silently.

## Warm agents and clean agents

Agents can keep workspaces between jobs or start clean every time. Each choice has a cost.

A warm agent keeps its sync, its intermediate files and its local DDC. Incremental builds take minutes. The risk is drift. A 2026 commenter said dirty workspaces introduce transient bugs. A 2021 UE4 team ran three TeamCity agents. They pinned each build configuration to one agent and used incremental builds. Terraform and Packer managed the machines. The team rebuilt the images about once a month and paid the full compile cost then. [HN on dirty workspaces](https://news.ycombinator.com/item?id=46910347) · [HN on pinned TeamCity agents](https://news.ycombinator.com/item?id=29528882)

A practical rule combines both. Use warm agents for per-changelist builds that give developers fast feedback. Use clean agents for nightly, release and submission builds. A clean build catches missing files, stale generated code and unity build ordering bugs. Add a periodic non-unity compile as described in chapter 14. Give release builds their own configuration. A 2024 commenter described the split. Local builds optimize for build time. Farm builds for players optimize for runtime. Game teams keep them as separate configurations. [HN on separate local and farm configurations](https://news.ycombinator.com/item?id=41152063)

## On premises or cloud

Game build infrastructure usually stays on premises. A 2020 commenter in game development listed three reasons. The first was bandwidth. The commenter saturated a gigabit link for an hour at a time. Servers pulled even more. The second was security. Build servers often sit on isolated networks to limit exfiltration. The third was hardware. Console devkits sit under strict NDAs with physical security rules. Builds need access to an assortment of phones and devkits for testing. [HN on why game build servers stay on premises](https://news.ycombinator.com/item?id=23098742)

A 2019 commenter listed the CI constraints at the commenter's own studio. Almost all builds had to run on Windows. Some needed GPUs. Builds needed specific versions of Unreal, Unity or a console SDK. Artifacts reached several gigabytes. They had to reach a tester's devkit on the local network quickly. The studio ran Jenkins on bare metal in its office for those reasons. A former build engineer said in 2023 that moving CI to the cloud made builds and downloads much slower for that engineer. [HN on a studio's CI constraints](https://news.ycombinator.com/item?id=21915681) · [HN on cloud CI being slower](https://news.ycombinator.com/item?id=37852649)

The cloud still fits some work. Burst capacity for distributed compiles works well when the cache is near the compute. Linux dedicated server builds suit the cloud. So do store uploads. Keep the version control server and the shared DDC close to the agents that use them. A 2025 commenter from European game studios saw GitLab CI and Jenkins at every studio where the commenter had worked. The same commenter never saw GitHub Actions used professionally. [HN on CI systems in European studios](https://news.ycombinator.com/item?id=44591203)

## Sizing build machines

Size agents for the slowest stage. Compilation wants cores and memory. Cooking wants memory, fast disk and a warm DDC. Packaging wants disk throughput.

Memory limits parallelism first. A tech director specified 2.5 GB of RAM per core for workstations. A measurement on UnrealFrontend used only half its cores because of memory pressure. Apply at least the same ratio to compile agents. [HN on 2.5 GB per core](https://news.ycombinator.com/item?id=44403925) · [HN on memory-limited parallelism](https://news.ycombinator.com/item?id=44397303)

Disk matters more than many teams expect. Workspaces for large projects run to hundreds of gigabytes before a build starts. Intermediate files, the local DDC and staged builds add more. A 2024 commenter used copy-on-write file copies during staging. The commenter reported that archive, stage and package times dropped by about 80 percent. Use NVMe storage for workspaces. Consider a file system with deduplication when one agent keeps several workspaces. [HN on copy-on-write staging](https://news.ycombinator.com/item?id=40781865)

A reasonable starting point for a mid-sized team follows. Treat it as a synthesis. Measure before buying in bulk.

| Role | CPU | RAM | Disk | Count |
|---|---|---|---|---|
| Per-changelist compile agent | 16 to 32 cores | 64 to 128 GB | 2 TB NVMe | 2 to 4, warm |
| Cook agent per platform | 16 cores | 128 GB | 2 to 4 TB NVMe | 1 per active platform |
| Nightly and release agent | 32 cores | 128 GB | 4 TB NVMe | 1 to 2, clean |
| Shared DDC server | modest | 32 GB | several TB, fast network | 1, backed up |

## Artifact storage and distribution

Builds produce three kinds of artifacts. Each needs a different home.

**Editor binaries for the team.** Artists need editor binaries that match the content they sync. Some teams check binaries into Perforce from the farm. A 2021 commenter described that practice and its traps. An indie developer argued that distributing builds through source control causes pain of its own. Unreal Game Sync offers a cleaner path. The farm uploads precompiled binaries for each code changelist. UGS downloads the matching set when an artist syncs. [HN on binaries checked in for artists](https://news.ycombinator.com/item?id=26773932) · [HN on build distribution through source control](https://news.ycombinator.com/item?id=26775627) · [Unreal Engine docs on Unreal Game Sync](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-game-sync-ugs-for-unreal-engine)

**Packaged builds for testers.** Store packaged builds on a file share or object store with a retention policy. Keep every build from the last two weeks. Keep every release candidate. Keep one build per day for older periods. Copy builds to devkits on the local network. Do not route them through the cloud.

**Symbols.** Store debug symbols for every build that leaves the farm. A crash from a tester is useless without them. [Debugging and crash analysis](23-debugging-and-crash-analysis.md) covers symbol servers.

Set retention limits on every store. The Horde disk story above shows what happens when a system runs out of space. The cleanup job itself may need free space to run.

## Worked design: a pipeline for a twenty-person team

The design below is a synthesis for a team of about twenty people. The team uses Perforce, a source-built engine, Windows and a Linux dedicated server.

**On every code submit.** A warm compile agent builds the editor target and the game target in Development. BuildGraph runs the two compiles in parallel. A successful editor build uploads precompiled binaries for UGS. Target time is under fifteen minutes.

**On every content submit.** A warm agent runs asset validation and a fast cook of changed maps. The fast cook catches broken references before the nightly build. [Editor extension and content automation](08-editor-extension-and-content-automation.md) covers validators.

**Nightly.** A clean agent syncs to the last green changelist. It builds every target and platform in Shipping and Test configurations. It cooks every map. It warms the shared DDC. It runs the automated test suite from [automated testing](22-automated-testing.md). It packages, archives and stores symbols.

**Weekly.** A clean agent compiles with unity builds and precompiled headers off. A failure becomes a ticket for the code owner.

**Release.** A clean agent builds from a labeled changelist. Plain CI jobs upload to the store and notify the team. Those jobs sit outside BuildGraph.

Each stage reports to one channel. Each failure names the changelist and the owner. Build health is reviewed in a short daily stand-up.

## Failure recovery: the farm is suddenly slow

Assume nightly builds jumped from two hours to six. Work through the causes in order.

1. Check the shared DDC. A full disk or a broken path makes every agent rebuild shaders locally. Look for cache misses in the cook log.
2. Check for an engine change that invalidated derived data. A change to shader code or a DDC version key forces a full rebuild. The first night after such a change is slow by design. The second night should recover.
3. Check agent memory. A new plugin or a larger map can push compilation or cooking into swapping.
4. Check the version control server. Slow syncs often come from a busy server or a long reconcile on an agent.
5. Check disk space on agents and on the artifact store. Out of space conditions fail in odd ways.

Record the cause and the fix in the build runbook. The same failure will return.

## Review checklist

- BuildGraph scripts are reviewed like code. Non-engine steps such as store uploads run outside BuildGraph.
- The team chose Horde and UBA or a general CI system using the test above. The reason is written down.
- Distributed compilation or caching covers clean builds.
- Every workstation and agent points at the same shared DDC. A nightly job warms that cache.
- Warm agents serve fast feedback. Clean agents build nightly and release builds.
- A periodic non-unity build catches include errors.
- Compile agents have at least 2.5 GB of RAM per core and NVMe storage.
- Artists receive binaries through UGS or installed builds.
- Every artifact store has a retention policy and free-space alerts.
- Symbols are stored for every build that leaves the farm.
