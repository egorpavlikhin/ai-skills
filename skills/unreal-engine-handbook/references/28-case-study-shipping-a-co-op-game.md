# Case study: shipping a co-op game

[Back to the guide](index.md)

This chapter follows one project from the first engine decision to the first engine upgrade after launch. The studio and the game are invented. The decisions are not. Each step names the evidence behind the choice. That evidence is a Hacker News comment from a practitioner or a page of the Unreal Engine documentation. Each step also says what the team would do under different conditions. Treat the whole chapter as a worked synthesis. The individual reports are real. The way they combine into one plan is the handbook's own recommendation.

The studio has 12 people: four programmers, five artists and animators, two designers and a producer. One programmer leans toward rendering and tools. The producer also owns builds and releases. The game is a four-player online co-op action game. Players fight waves of enemies through handcrafted levels. Each character has a small set of abilities with cooldowns and buffs. The target platforms are Steam on Windows and one current console. The schedule is two and a half years from preproduction to launch. A publisher funds the console port and runs some of the QA.

## Step 1: Choose the engine version and read the license

The team picks Unreal for three reasons. The first is the built-in replication system. A former Epic engineer described both the replication system and the Gameplay Ability System as excellent. The engineer added that few other available engines ship either one. The second reason is the publisher. A 14-person studio reported that some publishers rejected their Godot game. Those publishers had QA, localization and console porting pipelines that only worked for Unity and Unreal. Another commenter said the same about porting and certification teams. The third reason is cost at this team size. [HN on replication and GAS as Unreal strengths](https://news.ycombinator.com/item?id=33952494) · [HN from a 14-person studio on publishers](https://news.ycombinator.com/item?id=39105815) · [HN on publisher pipelines built around Unity and Unreal](https://news.ycombinator.com/item?id=32084555)

The producer reads the license before anything else. Commenters in 2025 and 2026 summarized the game terms the same way. The first million dollars of a product's gross revenue carries no royalty. Revenue above that carries a 5% royalty. One commenter also mentioned a paid seat requirement for companies above a revenue threshold. Another noted that some fees change when a game sells on the Epic Games Store. These are second-hand summaries. The producer reads the current EULA and records the clauses that matter for this project in a one-page memo. The memo covers royalty reporting, the store exemption and the rules on sharing engine source with contractors. [HN on the first million and the 5% royalty](https://news.ycombinator.com/item?id=43570824) · [HN on the current royalty threshold](https://news.ycombinator.com/item?id=47510938) · [licensing and royalties](24-licensing-royalties-and-the-epic-ecosystem.md)

The team then picks a version. The rule is simple. Take the newest stable minor release at the start of preproduction. Plan one upgrade during production. Freeze the engine version about a year before launch. The freeze rule comes from a game audio developer who described forking the engine 8 to 12 months before ship with no intention of merging back. A 2026 commenter added that long projects often stay on the version they started with. The rendering pipeline and the workflow become the studio's own over time. [HN on freezing the engine before ship](https://news.ycombinator.com/item?id=11911934) · [HN on projects that stay on their starting version](https://news.ycombinator.com/item?id=47826204)

Under different conditions the choice changes. A publisher may name a version because its console pipeline was validated on that version. In that case the team takes the publisher's version and skips the planned upgrade. A console SDK may require a newer engine release. In that case the upgrade date follows the SDK schedule. A team that needs a feature still marked experimental should prototype on a branch and keep production on the stable release. See [choosing Unreal](01-choosing-unreal-and-its-history.md) and [engine upgrades](25-ue4-to-ue5-migration-and-engine-upgrades.md).

## Step 2: Lay out the project and its modules

The team builds the engine from source. Console work requires a source build in practice. The lead programmer also wants to step into engine code while debugging. The engine lives in its own Perforce stream. The game project sits beside the engine in the same workspace. One rule is written down on day one. Nobody pushes the engine source to a public fork on GitHub. A commenter warned that people should never use the fork button for the Unreal repository. The commenter described a case where console SDK code under NDA was pushed to a private fork and could not be fully removed afterward. The team keeps engine changes in Perforce and tracks each change in a short ledger. [HN on never forking the engine repository publicly](https://news.ycombinator.com/item?id=41066733) · [source builds and forks](15-source-builds-and-engine-forks.md)

The project uses four code modules and a few plugins. The split follows dependency direction, not team ownership.

```text
CoopGame.uproject
Source/
  CoopCore/        Runtime. Types, interfaces, logging categories, no gameplay.
  CoopGame/        Runtime. Game mode, player state, characters, GAS setup.
  CoopUI/          Runtime. UMG widgets and view models. Depends on CoopGame.
  CoopEditor/      Editor only. Validators, asset actions, data import.
Plugins/
  GameFeatures/
    WaveDirector/  Enemy wave logic, loaded as a game feature plugin.
    Abilities_Base/ Shared abilities and effects.
```

```csharp
// CoopGame.Build.cs (sketch)
public class CoopGame : ModuleRules
{
    public CoopGame(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        PublicDependencyModuleNames.AddRange(new[] {
            "Core", "CoreUObject", "Engine", "CoopCore",
            "GameplayAbilities", "GameplayTags", "GameplayTasks",
            "EnhancedInput", "NetCore" });
        PrivateDependencyModuleNames.AddRange(new[] { "OnlineSubsystemUtils" });
    }
}
```

`CoopCore` exists to break cycles. Interfaces live there. Both the game module and the wave plugin can depend on it without depending on each other. The editor module never ships. Its validators run in the editor and in CI. See [UBT, UHT, modules and plugins](14-ubt-uht-modules-and-plugins.md).

A smaller team would use one game module and one editor module. A larger team would split characters, enemies and abilities into plugins with separate owners.

## Step 3: Split work between C++ and Blueprint

The team argues about Blueprint for a week. The evidence settles the argument. One commenter said Unreal was designed for Blueprint first. Teams then move the messy parts to C++. The commenter observed that developers who arrive from Unity and go all in on C++ tend to hit issue after issue. Another commenter said that refusing to learn Blueprint is the most common way new Unreal developers hurt themselves. A third commenter described a personal rule. Prototype in Blueprint. Write heavy calculation, algorithms and replication-relevant code in C++. A fourth worked at roughly 80% Blueprint and moved code to C++ when replication needed finer control. [HN on Blueprint first](https://news.ycombinator.com/item?id=41340741) · [HN on Blueprint as the way to learn the engine](https://news.ycombinator.com/item?id=37510970) · [HN on what belongs in C++](https://news.ycombinator.com/item?id=38928494) · [HN on an 80/20 split](https://news.ycombinator.com/item?id=37513160)

The costs of Blueprint are also on record. Visual scripts do not map cleanly back to text. They do not merge. A commenter on a 2025 editor thread said their best strategy was Blueprint, but Blueprint was poor at source control and code review time. A medium-sized team on Perforce reported that merging Blueprint assets is effectively banned. They mark every `.uasset` file for exclusive checkout. [HN on Blueprint and merging](https://news.ycombinator.com/item?id=44006883) · [HN on Blueprint and code review](https://news.ycombinator.com/item?id=45147656) · [HN on exclusive checkout of uasset files](https://news.ycombinator.com/item?id=37512356)

The team writes the split as a review rule.

- C++ owns every class that holds replicated state. That covers the player state, the characters, the ability system component and the attribute sets.
- C++ owns anything that runs every frame for many actors. Enemy perception and wave spawning are in this group.
- Blueprint owns content. Ability graphs, cosmetic effects, UI flow and level scripting live there.
- Blueprint subclasses C++ classes. Designers tune values in Blueprint defaults and data assets. They do not add replicated variables in Blueprint.
- Any Blueprint function that grows past one screen gets a ticket to move into C++.

One small project reported about 5% C++ for base classes and GAS setup and 95% Blueprint. That ratio fits a solo developer. This team expects closer to 40% C++ by line count. The reason is the replicated state and the wave logic. [HN on a 5% C++ project with GAS](https://news.ycombinator.com/item?id=30927305)

Programmers use Live Coding for iteration. They never use the old Hot Reload path. A commenter warned that the older Hot Reload can corrupt UObjects in memory and on disk. The commenter added that Live Coding can cause similar damage when its reinstancing option is enabled. The team keeps reinstancing off. Any change to a class layout means a full editor restart. [HN on Hot Reload and Live Coding](https://news.ycombinator.com/item?id=38860572) · [C++ and Blueprints](04-cpp-and-blueprints.md)

A team with more designers than programmers would shift the line toward Blueprint. A team that targets low-end hardware would move hot paths to C++ sooner.

## Step 4: Build on the gameplay framework and GAS

The game uses the stock framework classes. `AGameModeBase` lives on the server only. `AGameStateBase` replicates match state. `APlayerState` holds each player's ability system component. The component sits on the player state so abilities survive a pawn respawn. `APlayerController` handles input through Enhanced Input. See [actors, components and the gameplay framework](03-actors-components-and-the-gameplay-framework.md).

The team adopts the Gameplay Ability System. The decision is not free. A 2026 commenter remembered being baffled by the complexity of GAS. The commenter was later baffled by the complexity of what GAS handled once the project stopped using GAS. Another developer listed GAS among the engine systems that two games can share while still feeling very different. The team accepts the learning cost. The game has cooldowns, buffs, damage over time and ability prediction for four players. GAS already handles prediction keys, tag-based blocking and replicated effects. [HN on the complexity of GAS](https://news.ycombinator.com/item?id=50079578) · [HN on shared engine systems such as GAS](https://news.ycombinator.com/item?id=48828663) · [Unreal Engine docs on the Gameplay Ability System](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-for-unreal-engine)

```cpp
// CoopPlayerState.h (sketch)
UCLASS()
class COOPGAME_API ACoopPlayerState : public APlayerState, public IAbilitySystemInterface
{
    GENERATED_BODY()
public:
    ACoopPlayerState();
    virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override { return AbilitySystem; }

private:
    UPROPERTY(VisibleAnywhere)
    TObjectPtr<UAbilitySystemComponent> AbilitySystem;

    UPROPERTY()
    TObjectPtr<UCoopHealthSet> HealthSet;
};

// CoopPlayerState.cpp
ACoopPlayerState::ACoopPlayerState()
{
    AbilitySystem = CreateDefaultSubobject<UAbilitySystemComponent>(TEXT("AbilitySystem"));
    AbilitySystem->SetIsReplicated(true);
    AbilitySystem->SetReplicationMode(EGameplayEffectReplicationMode::Mixed);
    HealthSet = CreateDefaultSubobject<UCoopHealthSet>(TEXT("HealthSet"));
    SetNetUpdateFrequency(60.f); // setter name and default differ across 5.x versions
}
```

The mixed replication mode sends full effect data to the owning client and less to others. Enemies use a separate component on the pawn with minimal replication. Two hundred enemies on screen would otherwise flood the network. The player state update frequency is raised because the stock default is low for an object that carries abilities. Check the default in your version before copying the value.

A game without abilities would skip GAS. A plain component with a few replicated floats and server RPCs is easier to read. A game with dozens of interacting buffs and a team that already knows GAS should adopt it from the first prototype. See [gameplay architecture](06-gameplay-architecture.md).

## Step 5: Design replication for four players

The first networking decision is the server model. Four-player co-op usually runs on a listen server. One player hosts. The others join through Steam sessions on PC and the platform service on console. Dedicated servers cost money every hour. They protect against cheating in competitive games. In co-op the host can already cheat against their own friends. One game developer with ten years of experience listed client-authoritative models as acceptable for co-op games. The developer noted they are open to cheating but easy to implement. The team still keeps the server authoritative for movement and damage. Authority costs little in Unreal. A 2025 commenter explained that movement is client-side predicted and server authoritative out of the box. A client that disables collision gets rolled back by the server. [HN on network models by genre](https://news.ycombinator.com/item?id=34482234) · [HN on server-authoritative movement by default](https://news.ycombinator.com/item?id=43644227)

The team expects the stock movement code to need tuning. A developer who wrote a custom engine said Unreal had the closest thing to working multiplayer of the mainstream engines. The developer also said Unreal rubber-bands badly by default. A studio that shipped a vehicle game replaced the character movement component's networking on vehicles with a marketplace plugin. They praised how lean the stock replication was. A 2026 commenter called Unreal's netcode rock solid. These views fit together. The stock system is a correct and frugal base. It needs tuning for each game's movement feel. [HN on default rubber-banding](https://news.ycombinator.com/item?id=35265820) · [HN on replacing vehicle movement replication](https://news.ycombinator.com/item?id=34483780) · [HN on Unreal's netcode in 2026](https://news.ycombinator.com/item?id=48828212)

The replication rules go into the review checklist.

- Gameplay state replicates as properties with `RepNotify`. RPCs carry events and requests only.
- Clients send input and requests through server RPCs with validation. They never send results.
- Cosmetic effects run from `RepNotify` handlers or GAS cues. They never run from multicast RPCs on every hit.
- Every replicated actor class sets `NetUpdateFrequency`, `NetCullDistanceSquared` and dormancy on purpose. Enemy corpses go dormant.
- Programmers test every feature with network emulation at 150 ms latency and 2% packet loss.

```cpp
// Replicated wave state (sketch)
UPROPERTY(ReplicatedUsing = OnRep_WaveIndex)
int32 WaveIndex = 0;

void ACoopGameState::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& Out) const
{
    Super::GetLifetimeReplicatedProps(Out);
    FDoRepLifetimeParams Params;
    Params.bIsPushBased = true;
    DOREPLIFETIME_WITH_PARAMS_FAST(ACoopGameState, WaveIndex, Params);
}

void ACoopGameState::AdvanceWave()
{
    check(HasAuthority());
    ++WaveIndex;
    MARK_PROPERTY_DIRTY_FROM_NAME(ACoopGameState, WaveIndex, this);
    OnRep_WaveIndex(); // the listen-server host does not receive its own RepNotify
}
```

The team does not adopt Iris, the newer replication system, at the start. A 2023 commenter said Iris was a major improvement over the old replication. The commenter also said it was in an early state with design choices that made custom serializers harder. Check the current status of Iris in your engine version before you decide. [HN on Iris in 2023](https://news.ycombinator.com/item?id=36404697) · [Unreal Engine docs on networking and multiplayer](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-and-multiplayer-in-unreal-engine) · [networking and replication](20-networking-and-replication.md)

A competitive game would choose dedicated servers and stricter validation. A game with deterministic simulation needs, such as an RTS, would need custom netcode. A commenter described one RTS studio that used Unreal for rendering and UI. The same studio wrote its own lockstep simulation and netcode. [HN on an RTS with custom netcode on UE5](https://news.ycombinator.com/item?id=34912302)

## Step 6: Set up the content pipeline and version control

The team chooses Perforce. The evidence is lopsided for a team of this mix. A 2026 commenter took over a team that used Git. The commenter said art reviews went from hours to seconds after the switch. The commenter added that Epic's tools such as Horde and UBA expect Perforce. Another commenter listed the failure modes of Git LFS for artists. An SSH clone breaks because LFS wants an HTTPS token. File locking is weak. Branch-heavy workflows do not suit how artists work. A defender of LFS replied that LFS handles locking as well as Perforce. The defender noted that Perforce enforces more settings from the server. The defender also said artists are easier to set up in Perforce. [HN on moving a UE5 team from Git to Perforce](https://news.ycombinator.com/item?id=48575595) · [HN on Git LFS failure modes for artists](https://news.ycombinator.com/item?id=48576023) · [HN defending Git LFS locking](https://news.ycombinator.com/item?id=42949455)

The cost of Perforce is real. A commenter noted that Perforce means running your own server with configuration, backups and networking. Another commenter described part of their job as fixing workspaces after Perforce goes bad. The producer budgets one day a month for server care. The server gets nightly checkpoints and an offsite copy. [HN on Perforce server overhead](https://news.ycombinator.com/item?id=39088765) · [HN on fixing broken Perforce workspaces](https://news.ycombinator.com/item?id=48572947)

The depot rules are short.

- The typemap marks `.uasset` and `.umap` as exclusive checkout. A medium-sized team reported this setting as Epic's recommendation.
- Source art lives in a separate depot path with its own typemap. Artists check in source files and exported files together.
- Nobody checks in build output. Builds go to a file share and to Steam branches. An indie developer on Git LFS made the same point. Much Perforce pain comes from using source control to distribute builds.
- Unreal Game Sync distributes editor binaries to artists. Artists never compile code.

[HN on not checking in builds](https://news.ycombinator.com/item?id=26775627) · [HN on exclusive checkout as Epic's recommendation](https://news.ycombinator.com/item?id=37512356) · [version control for large assets](16-version-control-for-large-assets.md)

A four-person team of programmers with few artists would use Git with LFS and a hosted service. That team avoids server care entirely. A team above 40 people would add a Perforce edge server per office. It would also add stricter stream permissions.

## Step 7: Run CI and builds

The build machine does four jobs. It compiles the editor and the game for each changelist. It cooks and packages a development build every night. It packages a test build twice a week. It runs automation tests on every nightly build. The producer owns the pipeline. The tools-leaning programmer maintains it.

Expect long clean builds. One studio reported a clean UE5 editor build of about 20 minutes with precompiled headers and adaptive unity builds. Incremental changes took under 5 seconds. Another studio reported that unity builds hide missing includes. They added a pre-merge CI stage that builds without unity files. That stage took about 20 minutes on Linux and longer on Windows. A reply argued the problem is small in practice. The team picks a middle path. A weekly job builds without unity files. A related commenter did the same thing once a week. [HN on clean and incremental UE5 build times](https://news.ycombinator.com/item?id=44405559) · [HN on unity builds hiding missing includes](https://news.ycombinator.com/item?id=40401238) · [HN arguing the unity build risk is small](https://news.ycombinator.com/item?id=40409105)

The team uses a general-purpose CI server, not Horde. A former Epic engineer said Horde and UBA exist to serve how Epic works internally. The engineer had used general CI systems at two studios and pushed out builds in under 15 minutes. The engineer also observed that Horde runs BuildGraph scripts. A simple deploy step would then need a machine with a full engine sync. Another game developer took the opposite view. That developer argued that build systems must understand the build graph. Without that knowledge some builds would take a day. Both views hold. The build tool must understand Unreal. The CI orchestrator need not. [HN on general-purpose CI for games](https://news.ycombinator.com/item?id=46910658) · [HN on build graph awareness](https://news.ycombinator.com/item?id=46910347)

```bat
:: Nightly packaged build (sketch). Paths and platform names vary by setup.
Engine\Build\BatchFiles\RunUAT.bat BuildCookRun ^
  -project=%WORKSPACE%\CoopGame\CoopGame.uproject ^
  -platform=Win64 -clientconfig=Development ^
  -build -cook -stage -pak -iostore -archive ^
  -archivedirectory=%ARTIFACTS%\Win64 ^
  -nocompileeditor -unattended -utf8output
```

Build machines need memory. A commenter who builds games nightly said cooking and packaging big Unreal games needs far more memory than small form factor machines offer. Windows is required for console tools. Another developer noted that Unreal Game Sync and the PlayStation and Xbox tools run only on Windows. The build farm here is two Windows machines with 128 GB of memory each. A shared derived data cache sits on a fast file server. [HN on memory for nightly cooks](https://news.ycombinator.com/item?id=35853754) · [HN on Windows-only console and UGS tools](https://news.ycombinator.com/item?id=42641249) · [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md)

## Step 8: Set a performance budget and fix shader stutter

The target is 60 frames per second on PC at the recommended spec. The console target is 60 in a performance mode and 30 in a quality mode. A 16.6 ms frame splits into rough budgets. Game thread work gets 8 ms. Render thread work gets 8 ms. GPU work gets 14 ms with headroom. Enemy count is capped by the game thread budget, not by art.

The rendering lead decides on lighting early. A 2025 commenter said UE5 runs faster than UE4 with Nanite and Lumen off. The commenter added that those features target hardware where frame rate is not the first priority. A 2026 commenter pointed at a successful UE5 shooter that shipped with neither Nanite nor Lumen. Another noted that the same studio also disabled virtual shadow maps. That commenter expected those features to become an easy choice in later versions. A third commenter described the alternatives. Unreal offers a forward renderer path and baked lighting. Some teams also use other real-time GI plugins. [HN on UE5 with Nanite and Lumen off](https://news.ycombinator.com/item?id=45357702) · [HN on a shooter without Nanite or Lumen](https://news.ycombinator.com/item?id=48760482) · [HN on the cost of Nanite, Lumen and VSM](https://news.ycombinator.com/item?id=46369000) · [HN on mixing renderer features](https://news.ycombinator.com/item?id=48823755)

This game has handcrafted levels with dynamic time of day in two biomes. The team enables Lumen in the quality mode. It uses baked lighting plus a cheaper GI setting in the performance mode. The team profiles both modes every week on the console devkit with Unreal Insights. See [rendering, Nanite and Lumen](10-rendering-materials-nanite-and-lumen.md) and [Unreal Engine docs on Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine).

Shader stutter shows up in the first external playtest on PC. Testers report hitches the first time each ability fires. The evidence explains why. One 2026 commenter said Unreal does not know how a shader will be used until it renders on the target hardware. The commenter noted that console and Steam Deck builds can ship precached shaders because the hardware is fixed. Another described the classic workaround. Record a gameplay run and collect the PSOs used. Precompile that list. Any PSO not seen in the recording can still hitch. The commenter added that newer UE5 versions guess at needed PSOs ahead of time. A third commenter pointed at Epic's own blog post. Its explanation blames the material system. The material system creates very many shader variations at runtime. [HN on why Unreal compiles shaders at first use](https://news.ycombinator.com/item?id=48824088) · [HN on recorded PSO lists and precaching](https://news.ycombinator.com/item?id=47144896) · [HN on the material system and shader variations](https://news.ycombinator.com/item?id=48824941)

The fix has four parts.

1. Turn on PSO precaching and confirm it covers the ability effects. Precaching compiles PSOs when assets load rather than at first draw.
2. Record a bundled PSO cache from scripted playthroughs of every level and every ability. Ship that cache with the PC build.
3. Add a shader warm-up screen on first launch and after driver changes. The screen shows progress and lets players skip it.
4. Cut material permutations. The VFX artist merges material instances that differ only in static switches.

```ini
; DefaultEngine.ini (sketch; verify names against your engine version)
[/Script/Engine.RendererSettings]
r.ShaderPipelineCache.Enabled=1
r.PSOPrecaching=1

; Record on a test build with: CoopGame.exe -logPSO
; Then merge recordings with the ShaderPipelineCacheTools commandlet.
```

The team does not expect zero stutter. A developer who works on shipped Unreal games said you will struggle to remove every shader stutter even if you do everything right. Another commenter argued that developers who use every new feature without tuning are shooting themselves in the foot. The goal is fewer hitches than players notice. [HN on residual stutter](https://news.ycombinator.com/item?id=48828663) · [HN on tuning new features](https://news.ycombinator.com/item?id=45358471) · [Unreal Engine docs on avoiding runtime shader compilation](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimizing-rendering-with-pso-caches-in-unreal-engine) · [Unreal Engine docs on PSO precaching](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine) · [shader compilation and PSO stutter](12-shader-compilation-and-pso-stutter.md)

## Step 9: Package and pass certification

Packaging problems show up late unless the team packages early. The team packages a console build from month three. Each nightly build cooks for both platforms. A former Epic engineer said packaging time improved a great deal in recent years once Epic invested in it. The team still treats cook time as a metric on the build dashboard. [HN on packaging improvements](https://news.ycombinator.com/item?id=49866642)

Platform certification requirements sit behind NDAs. This handbook cannot list them. The publisher's QA team runs pre-certification passes. The team plans for three categories of work. The first is platform behaviors such as suspend, resume and user sign-out. The second is save data and storage rules. The third is network failure handling during co-op sessions. The producer books two pre-certification passes and one buffer week before submission. See [packaging, cooking and platforms](18-packaging-cooking-and-platforms.md).

The packaging layout also sets up future patches. One AAA developer explained the tension. Heavy compression of everything makes partial updates impossible. That developer's team grouped content by how often it would change. They sometimes guessed wrong. This team puts each level in its own chunk. Shared characters and UI go in a base chunk. Abilities go in a third chunk. The layout keeps a balance change from touching level data. [HN on compression and patch size](https://news.ycombinator.com/item?id=38515354)

## Step 10: Launch

Two things fill launch week. The first is crash reporting. The build pipeline archives the PDB files and a symbol store entry for every build that leaves the studio. The packaged game includes the crash reporter. A commenter explained that Unreal's crash reporter can send a compact call stack format without shipped symbols. A minidump gives more context. Crash data at scale also reveals hardware problems. An Oodle developer said Epic's crash statistics across Fortnite and other licensees showed that one decoder failure clustered on specific Intel CPUs. [HN on Unreal's crash reporter format](https://news.ycombinator.com/item?id=40174816) · [HN on crash statistics revealing a CPU fault](https://news.ycombinator.com/item?id=44243422) · [debugging and crash analysis](23-debugging-and-crash-analysis.md)

The second is cheating. A commenter said many online games meet serious cheats within days of release. The commenter added that cheats for one Unreal game transfer to another. Shared engines save cheat makers time. Co-op cheaters mostly ruin their own sessions. Public matchmaking changes that. The team keeps server validation on damage and ability costs. It defers kernel anti-cheat unless public lobbies show abuse. [HN on cheats arriving within days](https://news.ycombinator.com/item?id=41862857) · [online services, security and anti-cheat](21-online-services-security-and-anti-cheat.md)

## Step 11: Ship the first patch

Two weeks after launch the team ships a patch. It fixes a crash in the third level. It also rebalances two abilities and adds PSO cache entries collected from player reports. The release process follows four rules.

- The patch builds from a release branch cut at the launch changelist. Main has moved on and must not leak in.
- The cook uses the launch release version as its base. Only changed packages land in the patch.
- The team compares the patch size against the expected size before upload. A balance change should cost megabytes.
- Config-only fixes ship as hotfixes through the online service when possible.

A former Epic engineer noted that a content hotfix often means updating a remote config file. That task does not need an engine-aware CI node. The team's general CI server handles the step directly. The patch lands at 410 MB on PC. Most of the size comes from the rebuilt level chunk that holds the crash fix. [HN on content hotfixes](https://news.ycombinator.com/item?id=46910658) · [patching, DLC and mod support](19-patching-dlc-and-mod-support.md)

## Step 12: Upgrade the engine minor version

Five months after launch the console SDK requires a newer engine release. The team schedules the upgrade between content updates. The evidence on cost varies by project. One engineer handled upgrades for AAA teams of 50 to 150 people. The commenter reported two weeks of one engineer's time plus two weeks spread across others. The commenter said skipping versions made it worse. A former Epic developer reported half a day for one person across three UE4 minor versions on that developer's project. A third commenter said upgrades hurt most when the team changed engine code or used APIs that later got rewritten. [HN on two-week upgrades](https://news.ycombinator.com/item?id=23277939) · [HN on half-day upgrades](https://news.ycombinator.com/item?id=30366993) · [HN on what makes upgrades painful](https://news.ycombinator.com/item?id=23275369)

This team has 23 engine changes in its ledger. It budgets three weeks. The plan has six steps.

1. Create an upgrade stream from the current release. Integrate the new engine drop into that stream only.
2. Reapply each ledger entry. Drop entries that the new version fixes upstream.
3. Compile the game. Fix deprecation warnings before errors become harder to read.
4. Open every map and resave assets with a commandlet. Check redirectors and Core Redirects for renamed classes.
5. Rebuild the derived data cache and the bundled PSO cache. Shader keys change between versions.
6. Run the full automation suite and a two-day playtest. Compare frame times against the launch build in Insights.

The team ships the upgrade with the next content patch. That patch is large. Most of the shipped content changes after an engine upgrade. The producer warns players about the download size in advance. See [engine upgrades](25-ue4-to-ue5-migration-and-engine-upgrades.md) and [team workflow and production](27-team-workflow-and-production.md).

## What to take from the case

Three habits carried this project. The team wrote each decision down with its evidence. It tested console packaging, network emulation and PSO collection early. It also kept a ledger of every engine change. Each habit costs a few hours a month and saves weeks at a milestone.

Change the plan when the conditions change. A competitive game needs dedicated servers and anti-cheat from the start. A two-person team should drop Perforce and most of the module split. A game that targets low-end PCs should start without Lumen and add it later if the budget allows. The tabletop exercises in [performance and content](29-tabletop-exercises-performance-and-content.md) and [build, network and delivery](30-tabletop-exercises-build-network-and-delivery.md) rehearse what goes wrong when one of these steps slips.
