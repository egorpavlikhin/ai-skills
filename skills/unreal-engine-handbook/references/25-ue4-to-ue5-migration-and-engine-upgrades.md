# UE4 to UE5 migration and engine upgrades

[Back to the guide](index.md)

An Unreal project never finishes upgrading. Epic ships several minor versions a year. Each one moves APIs, deprecates systems and changes defaults. Every few years a major version arrives. A major version replaces whole subsystems. This chapter treats upgrades as a recurring engineering cost with a schedule and a rollback plan. It covers the UE4 to UE5 transition and the systems that did not survive it. It then gives case reports from studios on Hacker News, a cadence policy for minor versions and a staged upgrade plan. It closes with a testing strategy and an outlook on UE6. Recommendations without a cited report are the handbook's own synthesis.

## What an engine upgrade actually costs

The cost of an upgrade depends on how far your engine has drifted from Epic's. Commenters gave a wide range of reports.

A former Epic developer described the light end in 2022. On their project after Epic, one person upgraded a major engine version in about half a day. Most of that time went to syncing from empty and checking that everything worked. They had moved from 4.25 to 4.26 to 4.27 with almost no pain. The same comment recalled the UE3 era. Merging a new version of UE3 took one person two weeks on one project. [HN from a former Epic developer on upgrade effort](https://news.ycombinator.com/item?id=30366993)

A developer with eleven years in Unreal described the heavier middle. Upgrading to the latest version took their team weeks. They called the claim that upgrades are no big deal true only for tiny Blueprint-only projects. [HN on weeks-long upgrades](https://news.ycombinator.com/item?id=37512877)

The worst case came from a UE3 team. They rebaselined the engine on a three-month cadence. Each rebaseline took about three months. The team was upgrading back to back with no gap. [HN on back-to-back UE3 rebaselines](https://news.ycombinator.com/item?id=35035225)

The variable is engine modification. Commenters disagree on how much a studio should change the engine. One camp argues that you should avoid engine changes wherever possible. A commenter with AAA experience replied that every source licensee they worked at made large engine changes. Mortal Kombat's rollback netcode and running UE3 at 60 fps on console were their examples. The same commenter said small engine changes merge easily. Another commenter described Gears of War. Parts of its renderer had diverged so far that they were barely recognizable as UE4. Both positions are reasonable. A studio that needs a capability Epic does not ship must change the engine. That studio must then budget the upgrade tax that follows. [HN on large engine changes at AAA licensees](https://news.ycombinator.com/item?id=23278187) · [HN on Gears of War's diverged renderer](https://news.ycombinator.com/item?id=23665762)

The [source builds chapter](15-source-builds-and-engine-forks.md) explains how to structure engine changes to keep merges small. The short version: isolate changes behind plugins and clearly marked blocks. Track every engine change in a list with a reason and an owner.

## The cost of staying on an old version

Not upgrading also has a cost. It arrives later and all at once.

Rocket League is the clearest case in the corpus. The game shipped on UE3 and stayed there. In 2020 Psyonix dropped macOS and Linux when it moved to DirectX 11. A commenter explained the bind. A move to Vulkan would have required moving to UE4 first. A 2022 commenter explained why new features slowed down. The game's logic lived in UnrealScript. UE4 had removed UnrealScript. The team needed to rebuild the game in UE5. Features added to the UE3 version would be wasted effort. In 2026 a new Rocket League was revealed on UE6. [HN on Rocket League needing UE4 for Vulkan](https://news.ycombinator.com/item?id=22171751) · [HN on Rocket League's UnrealScript bind](https://news.ycombinator.com/item?id=30827121) · [HN on Rocket League on UE6](https://news.ycombinator.com/item?id=48262661)

PUBG is a second case. In 2019 a commenter argued that Bluehole failed to keep rebasing onto UE4 improvements. Some of those improvements had been made for PUBG. The commenter connected that to the cheating problems that cost the game players. Take the causal claim as one commenter's view. The pattern is common. A team that falls behind upstream also falls behind on fixes. [HN on PUBG and upstream tracking](https://news.ycombinator.com/item?id=18884190)

A 2015 commenter explained why big franchises stayed on UE3 well into the UE4 era. Batman and Mortal Kombat had years of engine work in diverged UE3 branches. Upgrading the renderer and porting to new consoles was cheaper than rewriting years of custom work. That reasoning holds for long-running franchises today. [HN on franchises staying on UE3](https://news.ycombinator.com/item?id=10150747)

Content compatibility is a quieter cost. A university lab described running Unreal for students in 2022. Unreal updated often. Files from one version did not reliably open in another. They wanted several engine versions installed. Disk space prevented it. Assets saved by a newer engine generally cannot be opened by an older one. That one-way door shapes the rollback plan later in this chapter. [HN on version compatibility in a teaching lab](https://news.ycombinator.com/item?id=34005184)

The list of costs from staying old is predictable.

- New platform SDK versions and new consoles require recent engine versions.
- Graphics API changes require engine work you would otherwise get from Epic.
- Security and anti-cheat fixes arrive upstream first.
- Plugins from the marketplace and middleware vendors drop support for old versions.
- New hires learned the current engine. Documentation and forum answers describe it.

## What UE5 removed or replaced

The [Unreal Engine 5 migration guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-migration-guide) lists the mandatory changes. Four removals caused most of the work reported on HN.

### PhysX to Chaos

UE5 uses Chaos as its physics engine. The migration guide states that Chaos replaces PhysX as the default. It warns that simulation behaves differently. Tuned physics content needs adjustment.

Commenters were blunt about the transition period. In 2022 one commenter noted that 4.26 and 4.27 still used PhysX by default. They described the Chaos option in those versions as close to unusable from bugs and performance. Fortnite used it. The commenter thought Epic had optimized only the subset Fortnite needed. In 2025 a developer building a custom level tool called Chaos a huge performance regression from PhysX for their workload. Their game made large numbers of collision queries for a bullet-hell design. They wrote their own volumetric query structure. [HN on Chaos in 4.26 and 4.27](https://news.ycombinator.com/item?id=33521564) · [HN on Chaos query performance](https://news.ycombinator.com/item?id=43617140)

Another commenter put the switch in context. Unreal had supported Bullet in version 3 and PhysX in version 4. It dropped both. The commenter argued that no physics engine is good enough for all games. [HN on Unreal changing physics engines](https://news.ycombinator.com/item?id=34404300)

Treat physics as a feel migration, not a code migration. Vehicles, ragdolls, projectiles and character movement interacting with physics bodies will feel different. Budget designer time to retune them. Record reference videos and numeric traces from the UE4 build before you upgrade. Compare them against the UE5 build.

### Blueprint nativization

UE4 could convert Blueprints to C++ at cook time. A commenter noted in 2022 that the feature was brittle enough to be removed in 5.0. The migration guide confirms that nativization does not exist in UE5. Projects keep working. Performance may drop where nativized Blueprints carried hot paths. [HN on the removal of nativization](https://news.ycombinator.com/item?id=31066323)

The migration step is profiling. Run Unreal Insights on the UE4 build with nativization on. Repeat on the UE5 build. Any Blueprint that shows up in the frame budget is a candidate for manual conversion to C++. The [C++ and Blueprints chapter](04-cpp-and-blueprints.md) explains where that line belongs.

### Matinee to Sequencer

Sequencer replaced Matinee for cinematics. A commenter greeted Sequencer in 4.12 as the release's headline feature. The migration guide says Matinee was deprecated in UE4. Sequencer fully replaces it in UE5. Convert Matinee sequences while you are still on UE4. The conversion tooling lives in the UE4 editor. The [Unreal Engine docs on cinematics](https://dev.epicgames.com/documentation/en-us/unreal-engine/cinematics-and-movie-making-in-unreal-engine) cover Sequencer. [HN on Sequencer replacing Matinee](https://news.ycombinator.com/item?id=11822292)

### The HTML5 target

Epic removed HTML5 export much earlier. Commenters date the deprecation to 4.23 in 2019. The code moved to a community fork. A commenter noted in 2024 that the fork had been abandoned. Third parties later built WebGPU and WebAssembly ports of UE5. A commenter stressed that these ports came from a third party, not from Epic. If your product depends on a browser target, Epic does not ship one. [HN on HTML5 deprecation in 4.23](https://news.ycombinator.com/item?id=28271462) · [HN on the abandoned HTML5 fork](https://news.ycombinator.com/item?id=40918975) · [HN on third-party web ports](https://news.ycombinator.com/item?id=39412891)

### Smaller changes that still break builds

The migration guide lists other mandatory changes. Target platform names changed. `WindowsNoEditor` became `Windows`. `Windows` became `WindowsEditor`. Build scripts that name platforms must change. Object pointer properties gained the `TObjectPtr` wrapper. An optional conversion tool updates headers. Scripts, CI configurations and packaging profiles all need review.

## Early versions are for evaluation, not migration

Each major version has a rough start. When UE5 early access shipped in 2021, a commenter advised against migrating projects yet. They had seen reports of projects with custom C++ modules that lacked support after migration. In 2023 a commenter described 5.0 as very buggy. They thought Epic had built it for Fortnite first. Only the features Fortnite used had been fixed. [HN on not migrating to early access](https://news.ycombinator.com/item?id=27346256) · [HN on 5.0 and Fortnite](https://news.ycombinator.com/item?id=34298820)

Fortnite itself migrated before it used UE5's headline features. A commenter noted at UE5's release that Fortnite had run on UE5 for months. Lumen and Nanite were not yet enabled. The comment called it a smooth migration. The lesson is useful for any studio. Move to the new engine with the old rendering path first. Turn on new features one at a time after the base migration is stable. [HN on Fortnite's staged migration](https://news.ycombinator.com/item?id=30923794)

Players notice even a careful migration. A 2026 commenter felt that Fortnite's move to UE5 changed the feel of the game on their hardware. One player's impression is not data. It is still a warning. Game feel is a test target. The testing section below covers it. [HN on Fortnite's feel after UE5](https://news.ycombinator.com/item?id=47508110)

Minor versions also deprecate things mid-project. A student reported in 2022 that an instructor moved a class from 5.0.3 to 5.1. A well-established system for basic game parameters turned out to be deprecated. The class lost time to it. [HN on a deprecation between 5.0 and 5.1](https://news.ycombinator.com/item?id=33794070)

## A cadence policy for minor versions

Use a written policy for minor upgrades. The following options suit different teams. The choice is the handbook's synthesis of the reports above.

**Wait for the first hotfix.** The developer with eleven years in Unreal described a policy shared by teams they knew. Wait for the first hotfix release of a new version before attempting the upgrade. A `.1` release has had a few weeks of field use. This is a sensible default for every team. [HN on waiting for the first hotfix](https://news.ycombinator.com/item?id=37512877)

**Small teams with no engine changes.** Take every minor version after its first hotfix during preproduction and early production. Each step is small. Skipping versions makes the next step bigger.

**Teams with engine changes.** Upgrade once or twice a year. Schedule the upgrade between milestones. Cherry-pick specific fixes from newer versions in between.

**Teams within six months of release.** Lock the engine version. Accept only targeted fixes. Plan the next upgrade for after launch.

**Live games.** Upgrade on a fixed yearly or half-yearly rhythm. Align it with platform SDK deadlines. A live game cannot fall behind a console SDK requirement.

## A staged upgrade plan with rollback

The plan below assumes Perforce streams or Git branches. It assumes a team large enough to separate engine work from content work. Scale it down for a small team.

### Phase 0: inventory

Before you touch the engine, write down what you depend on.

- Every engine change, with its reason and owner.
- Every plugin, including marketplace plugins and middleware. Record the vendor's supported engine versions.
- Use of systems the target version removes or deprecates. For UE4 to UE5 that means PhysX-specific code, Matinee assets, nativized Blueprints and any HTML5 target.
- Platform SDK versions the target engine requires.
- Build scripts and CI jobs that name platforms, configurations or engine paths.

The inventory tells you whether the upgrade is a day, a week or a quarter.

### Phase 1: the upgrade branch

Create an upgrade branch from main. Integrate the new engine into it. Update the project's engine association.

```json
{
  "FileVersion": 3,
  "EngineAssociation": "5.4",
  "Category": "",
  "Description": "",
  "Modules": [
    { "Name": "MyGame", "Type": "Runtime", "LoadingPhase": "Default" }
  ]
}
```

Source-built engines use an identifier instead of a version string. Follow your studio's convention. Compile the editor and every game target. Fix compile errors first. Then turn deprecation warnings into a tracked list. Do not suppress them. Each warning is a removal in a future version.

Mark your own APIs the same way when you change them.

```cpp
UE_DEPRECATED(5.4, "Use UInventoryComponent::AddItemById instead.")
void AddItem(UItemDefinition* Item);
```

Renamed classes and properties need redirects. Without them, existing assets lose their references.

```ini
; DefaultEngine.ini
[CoreRedirects]
+ClassRedirects=(OldName="/Script/MyGame.LegacyWeapon",NewName="/Script/MyGame.Weapon")
+PropertyRedirects=(OldName="/Script/MyGame.Weapon.Damage",NewName="/Script/MyGame.Weapon.BaseDamage")
```

### Phase 2: content on the branch

Load every map on the upgrade branch. Fix warnings. Resave content only on the upgrade branch. A resave writes the new engine's format. The old engine on main can no longer read it. Use a commandlet for bulk resaves. Check the parameters for your version.

```bat
UnrealEditor-Cmd.exe "%PROJECT%" -run=ResavePackages ^
  -projectonly -fixupredirects -unattended -stdout
```

Content keeps flowing on main during this phase. Integrate main into the upgrade branch regularly. Each integration may bring assets that need a resave. Never integrate from the upgrade branch back to main before cutover.

### Phase 3: parity testing

Run the full test strategy from the next section on the upgrade branch. Keep a list of differences. Classify each one as a bug, an accepted change or a retuning task. Hold a review with design and art before cutover. They must agree that the differences are acceptable.

### Phase 4: cutover

Pick a cutover window. A short content freeze is the simplest approach. During the freeze, do one final integration from main. Resave. Run the cook for every platform. Merge the upgrade branch into main. Announce the new engine version. Make the new editor binaries available through your distribution tool. Unreal Game Sync is the usual one.

Keep the old engine build and its derived data cache available. Keep the last pre-cutover changelist number in the announcement.

### Rollback

Rollback is cheap before cutover. Delete or abandon the upgrade branch. Main never saw the new engine.

Rollback after cutover is expensive. Any asset saved after cutover is in the new format. Reverting the engine loses those saves or forces a re-creation. Set a rollback window of a few days after cutover. During that window, limit content changes to work you could redo. Define the rollback trigger in advance. A good trigger is concrete: the game cannot ship a build on a required platform, or a crash rate above a set threshold persists for two days. If the window passes without a trigger, the upgrade is permanent. Fix forward from there.

## Plugins, middleware and engine changes

Third-party code often sets the upgrade date. A marketplace plugin that lacks a build for the new version blocks the whole upgrade. Middleware vendors certify specific engine versions. Check every vendor's support matrix during the inventory. Ask vendors for their schedule if the matrix is silent.

Three options exist for a plugin without a new build.

- **Wait.** Delay the upgrade until the vendor ships. This is right when the plugin is central and the vendor is reliable.
- **Port it yourself.** Code plugins ship with source. Port the plugin on the upgrade branch. Record the changes as a patch. Drop your patch when the vendor's version arrives.
- **Replace it.** Sometimes the new engine version ships the capability itself. UE5's own systems replaced several middleware categories. A 2022 commenter listed examples: MetaHuman for character creation, an in-house level of detail generator in place of Simplygon and Chaos in place of PhysX. Check the release notes for an engine feature that covers the plugin's job. [HN on Epic replacing middleware](https://news.ycombinator.com/item?id=32788641)

Engine changes need a marker convention. A searchable marker turns the merge into a checklist. A common pattern wraps each change in a comment block with a studio tag and a ticket number.

```cpp
// MYSTUDIO_BEGIN: ENG-1423 Allow per-actor network relevancy override.
if (Actor->HasCustomRelevancy())
{
    return Actor->IsCustomRelevantFor(Viewer);
}
// MYSTUDIO_END
```

Before an upgrade, search the engine tree for the tag. Every hit belongs in the inventory. After the merge, search again. Every hit must still compile and still be needed. Delete changes that the new version made obsolete. Each deleted change makes the next upgrade cheaper.

Keep engine changes small and close to the call sites they affect. A change that touches ten lines in one function merges in minutes. A change that restructures a class merges in days. When a change grows large, consider proposing it upstream. Epic accepts pull requests on its GitHub repository. An accepted change disappears from your merge list.

## Testing strategy during an upgrade

An engine upgrade changes everything at once. The test strategy must cover more than unit tests. The [automated testing chapter](22-automated-testing.md) covers the tools. This section covers what to test.

**Build and cook every platform.** A green editor build means little. Cook and package every shipping platform from the upgrade branch every night. Platform SDK requirements often change with the engine.

**Boot and load every map.** An automated pass that loads each map and runs for a minute catches missing assets, broken references and crashes on load.

**Compare performance captures.** Capture Unreal Insights traces on fixed camera paths in the old and new builds. Compare frame time, game thread time, render thread time and memory. The [profiling chapter](11-profiling-with-unreal-insights.md) shows how to script captures. Shader compilation changes between versions too. Rebuild your PSO caches. The [shader chapter](12-shader-compilation-and-pso-stutter.md) covers the steps.

**Compare game feel.** Record input traces of key moves on the old build. Replay them on the new build. Compare character positions, velocities and physics object states over time. The Fortnite report shows players notice feel. Physics changes make feel tests mandatory for UE4 to UE5.

**Run network tests.** Replication defaults and network code change between versions. Run your multiplayer soak tests. Check that old clients cannot join new servers by accident. Bump your network version. The [networking chapter](20-networking-and-replication.md) covers versioning.

**Check save compatibility.** Load saves from the shipped game in the new build. Players carry saves across your engine upgrade.

**Check mods and DLC.** Cooked mods and DLC built against the old engine will not load in the new one. Plan to rebuild every DLC container. Tell mod authors when the new kit arrives. The [patching and mods chapter](19-patching-dlc-and-mod-support.md) covers mod kits.

**Watch the first patch size.** An engine upgrade rewrites most cooked packages. The first patch after an upgrade is close to a full download. Tell players in advance.

## Switching to Unreal is a larger version of the same problem

Some studios upgrade by changing engines entirely. CD Projekt Red moved from its own engine to UE5. A 2022 commenter called the Witcher remake in UE5 a smart move. The studio could learn the engine and build tooling on a lower-stakes game before the next big title. An industry veteran explained switching costs in 2024. A late engine change can double preproduction time. Existing systems, tools and workflows must be ported. Larger studios usually change engines only at the start of a project. The same reasoning applies to a major Unreal version. Start a new project on the new major version. Migrate a shipping project only when the benefit is concrete. [HN on the Witcher remake as a learning project](https://news.ycombinator.com/item?id=33364587) · [HN on engine switching costs](https://news.ycombinator.com/item?id=41522609)

## The road to UE6

In 2026 Epic announced its path to UE6. A commenter quoted the 5.8 release announcement. It said 5.8 was the last planned major UE5 release on the roadmap. The commenter thought the transition came early, eight years after UE4 gave way to UE5. Plans change. Epic's documentation site lists a 5.9 version at the time of writing. Check Epic's current roadmap before you plan around a final UE5 version. [HN on 5.8 as the last planned UE5 release](https://news.ycombinator.com/item?id=48585567)

Another commenter quoted Epic's "road to UE6" post. Epic said it intended to bring existing projects along without a hard break. Actors and Blueprints would remain in early UE6 versions. They would be deprecated once the new framework matured. Conversion tools would move projects from one framework to the other. [HN quoting Epic's UE6 transition plan](https://news.ycombinator.com/item?id=48600137)

Commenters described the new framework in broad strokes. One described UE6 as replacing the Actor-based scene graph with an entity component system over time. Another expected Verse, the language from UEFN, to appear in UE6. The same commenter noted that Embark had shipped The Finals and ARC Raiders with AngelScript integrated into UE5. Some commenters went further. They claimed UE6 would drop C++ for gameplay code. Those claims were not sourced in the threads. Treat them as rumor until Epic's documentation says otherwise. [HN on UE6 and an entity component system](https://news.ycombinator.com/item?id=48874012) · [HN on Verse and AngelScript](https://news.ycombinator.com/item?id=48842250) · [HN with an unsourced claim about C++ in UE6](https://news.ycombinator.com/item?id=50437309)

What should a UE5 team do now? The handbook's suggestion follows the lessons above.

- Keep upgrading UE5 minor versions on your normal cadence. The last UE5 versions will be the base for any conversion tooling.
- Keep gameplay logic in clear layers. Data in data assets. Logic in components with narrow interfaces. A layered design converts more easily to a new framework.
- Avoid deep engine modifications in areas Epic plans to replace. Changes to the Actor model are the most likely to be stranded.
- Prototype on UE6 early with a small project. Do not migrate a shipping project to an early version. The UE5 early access advice applies again.

## Upgrade checklist

- The inventory lists engine changes, plugins, deprecated system use, SDK versions and build scripts.
- The upgrade happens on a branch. Main stays on the old engine until cutover.
- Deprecation warnings are tracked as a list. None are suppressed.
- Renamed types have core redirects.
- Content is resaved only on the upgrade branch.
- Every platform cooks and packages nightly from the upgrade branch.
- Performance captures and game feel traces are compared between old and new builds.
- Save files from the shipped game load in the new build.
- DLC and mod rebuilds are scheduled. Players know the first patch will be large.
- The cutover has a freeze window, a rollback window and a concrete rollback trigger.
- The old engine build and its cache stay available through the rollback window.
- The next upgrade date is on the calendar.
