# Patching, DLC and mod support

[Back to the guide](index.md)

The first release is the easy build. Every build after it must change what players already have. A patch must be small enough to download without anger. A DLC must install without breaking the base game. A mod must load without corrupting saves. All three depend on decisions made before the first release: container layout, chunk rules, serialization stability and how much of the engine you expose. This chapter covers how Unreal builds patches and why patch size explodes on some stores. It covers chunk-based DLC and live content delivery. Its second half covers mod support. That half explains official mod kits and community tools. It also asks what makes one Unreal game moddable and another a sealed box. The [packaging chapter](18-packaging-cooking-and-platforms.md) explains containers and chunks. Read it first if those terms are new.

## How Unreal builds a patch

Unreal's patching model works on cooked packages. You mark a shipped build as a release version. Later builds compare their cooked output against that release. They write only the changed packages into a new container. The [Unreal Engine docs on creating a patch](https://dev.epicgames.com/documentation/en-us/unreal-engine/how-to-create-a-patch-in-unreal-engine) describe the workflow. Several details in that page shape your release process.

- The smallest unit of a patch is a whole package. A one-byte change to a large `.umap` ships the whole map.
- The patch container carries a `_P` suffix. The engine mounts it with a higher priority than the base containers. Content in the patch wins.
- You must keep the released cooked content. The packaging tools compare against it to decide what goes in the patch.
- You must lock down serialization code paths at release time. A change to how a type serializes changes every package that contains it.

From the command line the flow looks like this. Flag names change between versions. Check the help output of your UAT before you script it.

```bat
:: Release 1.0. Keep the release metadata and cooked output forever.
RunUAT.bat BuildCookRun -project="%PROJECT%" -platform=Win64 ^
  -clientconfig=Shipping -build -cook -stage -pak -iostore ^
  -createreleaseversion=1.0.0 -archive -archivedirectory="%ARCHIVE%\1.0.0"

:: Patch 1.0.1. Compare against the 1.0.0 release and write only changed packages.
RunUAT.bat BuildCookRun -project="%PROJECT%" -platform=Win64 ^
  -clientconfig=Shipping -build -cook -stage -pak -iostore ^
  -basedonreleaseversion=1.0.0 -generatepatch ^
  -archive -archivedirectory="%ARCHIVE%\1.0.1"
```

Store the release metadata in version control or durable storage. Losing the 1.0.0 cooked output means the next patch becomes a full reinstall. Treat that directory like a signing key.

Unreal's model assumes you control distribution. An older commenter pointed this out in 2017. Unreal had long been able to produce patch containers. Distribution and application of the patch are the harder part. Most early access games did not bother. [HN on Unreal patch generation](https://news.ycombinator.com/item?id=13670045)

## Patch size on Steam

On Steam you usually do not ship Unreal's patch containers at all. You upload the full new build. Steam computes what changed. The way Steam does that decides your patch size.

The Steamworks documentation explains the mechanism. Several commenters summarized it. Steam splits each file into 1 MB chunks. It hashes the chunks. It downloads only the chunks that changed. Chunks are compressed in transit and deduplicated. Steam does not use a rolling hash. It does not understand asset boundaries inside a pack file. [HN on Steam's 1 MB chunks](https://news.ycombinator.com/item?id=27404413) · [HN on the lack of a rolling hash](https://news.ycombinator.com/item?id=45434379) · [Steamworks docs on uploading](https://partner.steamgames.com/doc/sdk/uploading)

Two consequences follow. Both are spelled out in the Steamworks page.

First, an insertion near the start of a pack file can shift every later byte. Every 1 MB chunk after the insertion then looks new. A table of offsets that grows by a few bytes can do the same. The documentation warns that a few small asset changes can force players to download more than half of a pack file.

Second, Steam rebuilds a changed pack file next to the old one. It then swaps them. A commenter quoted the example from the docs. A ten-byte change to a 25 GB pack file still writes a new 25 GB file on the player's disk. On a slow drive the disk work takes longer than the download. [HN on Steam rebuilding pack files](https://news.ycombinator.com/item?id=35318216)

Commenters disagree about how much Steam knows about Unreal paks. A 2017 commenter believed Steam understood pak files well enough to decompress, delta encode and recompress them. The commenter also noted that Unreal's append mode saved nothing on Steam. Append mode adds new content in a separate pak. The current Steamworks page describes 1 MB chunks with no knowledge of asset boundaries. Design for the documented behavior. Treat any smarter handling as a bonus. [HN on pak handling on Steam in 2017](https://news.ycombinator.com/item?id=13670348)

Practical rules for Unreal on Steam follow from the mechanism.

- **Keep package order stable between builds.** Unreal can write packages in a load order from a file-open log. Regenerate that order only when you accept a large patch.
- **Keep changes local.** Put frequently changing content in its own chunk. A balance patch then touches one small container.
- **Avoid whole-container compression changes in patches.** A new compression level or codec rewrites every block.
- **Measure before release.** Build version N and version N+1 on the build farm. Run a chunk-level diff with the same 1 MB rule. Fail the release if the estimated download exceeds your budget.

The last rule is the most valuable. A simple script that splits both builds into 1 MB blocks and counts new hashes predicts the Steam download closely. It costs an afternoon to write.

## Lessons from Riot's patcher

Riot Games built its own content-defined chunking patcher for League of Legends and VALORANT. Their engineers described the work on HN. VALORANT is an Unreal game. Their reports are the most detailed account of Unreal patch engineering in the corpus.

One engineer described file-type aware chunking. The patcher understands Unreal pak files. Chunk boundaries never straddle two entries in the archive. Files that move inside the archive still match their old chunks. The gain was a 5 to 10 percent reduction in download size. [HN from Riot on file-type aware chunking](https://news.ycombinator.com/item?id=27572101)

The author of Riot's patcher article added more in 2023. The patcher deduplicates content-defined chunks on the CDN. It rebuilds the original files on disk. Games expect their files intact. The team also built a tool that repacks Unreal pak files. Assets keep a consistent layout across versions. Disk I/O for VALORANT updates fell by more than 90 percent. Update times halved. [HN from Riot on repacking pak files](https://news.ycombinator.com/item?id=35336121)

Another commenter built a similar patcher at a different company. The design let players update between any two versions, forwards or backwards. The server side stayed simple. [HN on a content-defined chunking game patcher](https://news.ycombinator.com/item?id=41834422)

You do not need Riot's scale to use the lesson. Container layout is a patching decision. A stable layout helps every distribution system. A content-defined chunker gains from it. So does Steam's fixed 1 MB chunking.

## Keep serialization stable after release

Patch size, save compatibility and mod compatibility all depend on one thing. The bytes a type writes must not change by accident. Unreal gives you the tools. Teams forget to use them.

Every `UPROPERTY` you add to a widely used `USTRUCT` changes the serialized form of every package that contains the struct. Tagged property serialization keeps old packages loadable. It does not keep the new cooked bytes identical. The patch grows. Before release, list the structs embedded in many assets. Common examples are stat blocks, item definitions and shared settings structs. Require review for changes to those types after launch.

When a format must change, version it explicitly. A custom version lets old data load through a conversion path. The sketch below shows the pattern for a save game or a custom binary blob. Treat it as an outline. Check the `FCustomVersion` API in your engine version.

```cpp
// MyGameCustomVersion.h
struct FMyGameCustomVersion
{
    enum Type
    {
        Initial = 0,
        AddedItemRarity = 1,
        // Add new versions above this line.
        VersionPlusOne,
        LatestVersion = VersionPlusOne - 1
    };

    static const FGuid GUID;
};

// MyGameCustomVersion.cpp
const FGuid FMyGameCustomVersion::GUID(0x1A2B3C4D, 0x5E6F7A8B, 0x9C0D1E2F, 0x3A4B5C6D);
FCustomVersionRegistration GRegisterMyGameCustomVersion(
    FMyGameCustomVersion::GUID, FMyGameCustomVersion::LatestVersion, TEXT("MyGameVer"));

// In the serializer
void FItemRecord::Serialize(FArchive& Ar)
{
    Ar.UsingCustomVersion(FMyGameCustomVersion::GUID);
    Ar << ItemId;
    if (Ar.CustomVer(FMyGameCustomVersion::GUID) >= FMyGameCustomVersion::AddedItemRarity)
    {
        Ar << Rarity;
    }
    else if (Ar.IsLoading())
    {
        Rarity = EItemRarity::Common;
    }
}
```

Generate a fresh GUID for your project. Never reuse the one in an example. The same discipline protects mods. A mod built against version 1.2 of your types should either load in 1.3 or fail with a clear message. A silent misread corrupts saves.

## Console patch rules

Console patch rules sit under the platform holders' NDAs. This handbook cannot list them. Three facts are public enough to plan around.

First, each platform has its own package format and patch tooling. Unreal's platform extensions wrap that tooling. You get them after you sign with the platform holder.

Second, console patches usually go through certification. A patch is a release with its own test pass and its own lead time. A hotfix on PC can ship the same day. The console version of the same fix may need more time. Plan your live content so that most changes avoid a binary patch. The section on live content below covers how.

Third, players notice patch sizes on consoles as much as on PC. A 2024 thread about console games complained that Call of Duty updates stayed around 200 GB regardless of what was installed. Another commenter explained why patching against disc content is hard. Studios do not track every disc variant. Some discs hold only a license. [HN on huge console updates](https://news.ycombinator.com/item?id=39416485) · [HN on patching against disc content](https://news.ycombinator.com/item?id=39419736)

Read your platform holder's patch guidelines at the start of production. Build the 1 MB diff check above for each platform's chunking rule if the guidelines describe one.

## Chunk-based DLC

DLC in Unreal is content that ships in its own containers. The base game discovers and mounts those containers when the player owns the content. Two approaches exist.

**Chunks in the base project.** Assign the DLC's content to its own chunk with a Primary Asset Label. The packaging step writes a separate container for that chunk. The store delivers that container only to owners. The [Unreal Engine docs on preparing assets for chunking](https://dev.epicgames.com/documentation/en-us/unreal-engine/preparing-assets-for-chunking-in-unreal-engine) show the label setup.

**DLC plugins.** Put the DLC in a content plugin. Package it against a base release version with UAT's DLC options. This keeps DLC authoring separate from the base project. It works well when a separate team builds expansions after launch.

Game Feature plugins add a runtime model on top. A Game Feature plugin can be registered, loaded and activated at runtime. Activation adds components, data and abilities to existing actors. The [Unreal Engine docs on Game Features](https://dev.epicgames.com/documentation/en-us/unreal-engine/game-features-and-modular-gameplay-in-unreal-engine) describe the system. Activation of an owned expansion can look like the following sketch. Check the exact signatures against your engine version.

```cpp
#include "GameFeaturesSubsystem.h"

void UMyDlcManager::ActivateExpansion(const FString& PluginName)
{
    FString PluginURL;
    UGameFeaturesSubsystem& GameFeatures = UGameFeaturesSubsystem::Get();
    if (!GameFeatures.GetPluginURLByName(PluginName, PluginURL))
    {
        UE_LOG(LogMyDlc, Warning, TEXT("Expansion %s is not installed."), *PluginName);
        return;
    }

    GameFeatures.LoadAndActivateGameFeaturePlugin(
        PluginURL,
        FGameFeaturePluginLoadComplete::CreateUObject(this, &UMyDlcManager::OnExpansionActivated));
}
```

Three rules keep DLC from breaking the base game.

1. **The base game never hard references DLC content.** Use soft references and the Asset Manager. A hard reference pulls DLC content into the base chunk. It also crashes or fails the cook when the DLC is absent.
2. **Saves tolerate missing content.** A player who loses access to a DLC must still load the save. Store item identifiers as Primary Asset IDs or gameplay tags. Resolve them at load. Replace missing items with a safe fallback.
3. **Entitlement checks live in one place.** One subsystem asks the platform what the player owns. Everything else asks that subsystem. The [online services chapter](21-online-services-security-and-anti-cheat.md) covers platform entitlement APIs.

## Live content delivery

Most live-ops changes should not need a binary patch. A former Epic engineer described the shape of game delivery work in 2026. Deploying an already packaged game goes to Steam through `steamcmd`. A content hotfix may be nothing more than an update to a remote config file. That engineer argued that general-purpose CI suits those steps. Engine-aware build tools are needed only for the engine build itself. [HN on content hotfixes through remote config](https://news.ycombinator.com/item?id=46910658)

Fortnite set the pace for live content. A 2019 commenter pointed to Fortnite's frequent content updates and game events as the model Epic would bring to Rocket League. A 2022 commenter argued that Epic's advantage in Fortnite was the speed at which it could ship content. [HN on Fortnite's content cadence](https://news.ycombinator.com/item?id=19801559) · [HN on content speed as Epic's advantage](https://news.ycombinator.com/item?id=31071837)

Use a tiered model for live changes.

- **Tier 0: server-side values.** Prices, drop rates, event schedules and feature flags live on your backend. Unreal reads them at login and on a timer. No client change ships.
- **Tier 1: data-only content.** New cosmetics or playlists that reuse existing code ship as new data assets in a dedicated chunk. On PC this is a small download. On consoles it may still need certification. Check the platform rules.
- **Tier 2: code changes.** Anything that changes C++ or Blueprint logic ships as a full patch with the release process.

Design gameplay code so that most balance and content work lands in tiers 0 and 1. Put tunable numbers in data tables and curve tables. Drive event logic from server-delivered schedules. A designer who can change a drop rate without a build saves the studio a patch.

## Mod support: why Unreal games were hard to mod

Modding was once central to Unreal's identity. Unreal Tournament shipped mutators. Commenters remember mutators as server-level mods. UnrealScript made them easy to write. Another commenter remembered that the full editor and game code came with the game. That made single-player content easy to add. [HN on Unreal Tournament mutators](https://news.ycombinator.com/item?id=46146115) · [HN on Unreal Tournament's bundled tools](https://news.ycombinator.com/item?id=38616804)

UE4 dropped UnrealScript for C++ and Blueprint. Commenters describe a decade in which modern Unreal games were hard to mod. In 2024 one commenter called it almost impossible for Unity or Unreal games. In 2025 another took Bethesda's statement that the Oblivion remaster would not support mods as a sign. Unreal 5 seemed hard to mod without official support. A modder in 2023 called the experience with Unreal 4 mod kits worse than engines that let you edit scripts in any text editor. [HN on the end of easy modding](https://news.ycombinator.com/item?id=39544227) · [HN on the Oblivion remaster and mods](https://news.ycombinator.com/item?id=43764853) · [HN on Unreal 4 mod kits](https://news.ycombinator.com/item?id=37415518)

The reasons are structural.

- Cooked packages are a binary format tied to the exact engine version and the game's C++ types.
- Game code is compiled C++. There is no shipped script layer to edit.
- The editor is required to author content. The game's editor build is not public unless the studio ships one.
- Containers may be signed or encrypted. Shipping builds may refuse unsigned containers.

## Mod support: why it is getting easier

The same structure eventually helped. A developer of an Unreal game made the argument in 2024. Unreal's packaged asset system locked mods out for years. Over time the community built Unreal-native tools. Mods can be authored in Blueprint. They should not break on every update the way C# mods for Unity games often did. The common pak format means mods replace references, not files on disk. A mod conflict becomes a reference override question. That developer still recommended shipping a mod kit. They noted that communities can generate their own kits if they care enough. [HN from an Unreal game developer on modding](https://news.ycombinator.com/item?id=40048159)

Community tools fall into two groups.

**Asset tools** read and write containers. FModel browses the contents of Unreal game containers. A commenter recommended it in 2026 to someone reverse engineering game files. CUE4Parse is an open source C# library for parsing Unreal containers. A hobbyist mentioned porting parts of it to Python. [HN on FModel](https://news.ycombinator.com/item?id=49547846) · [HN on CUE4Parse](https://news.ycombinator.com/item?id=44462657)

**Runtime injectors** load code into the running game. They walk the engine's reflection data to find classes, properties and functions. UE4SS is the best known general scripting injector. The corpus has no technical discussion of UE4SS itself. It does discuss UEVR. UEVR injects into Unreal games to add VR support. A 2024 thread on the UEVR write-up showed how far the approach goes. One commenter said UEVR made them welcome big games moving to UE5. Every move meant a day-one VR port. In 2025 a commenter reported that UEVR worked under Proton on Linux. Another commenter noted that UEVR still takes fiddling with settings for many games. [HN on UEVR and UE5 games](https://news.ycombinator.com/item?id=41872794) · [HN on UEVR under Proton](https://news.ycombinator.com/item?id=44976840) · [HN on UEVR setup friction](https://news.ycombinator.com/item?id=41870506)

The reason injectors generalize is the same reason cheats generalize. A commenter noted in 2024 that more games share engines. What works in one Unreal game saves a cheat developer time on the next. Reflection data, object arrays and name tables have the same shape in every Unreal game of a given version. A tool written once works on hundreds of titles. Your choices about mods and anti-cheat are linked. Decide them together. [HN on cheats reusing work across Unreal games](https://news.ycombinator.com/item?id=41862857)

A studio has three reasonable stances toward injectors. The right one depends on the game.

- **Single-player games can tolerate them.** Injected mods extend the life of the game at no cost to the studio. Avoid breaking them for no reason. Do not strip reflection data or rename classes in patches unless the change has a purpose.
- **Competitive multiplayer games must block them.** An injector that reads reflection data can read player positions. Anti-cheat should reject unknown modules in ranked play. Offer a separate unranked or offline mode for modded play if the community wants one.
- **Cooperative games sit in between.** Allow mods in private sessions. Make the session browser show whether a host runs mods.

Write the stance into the store page and the support FAQ. Players accept a clear rule more readily than silent breakage after a patch.

Community reverse engineering also preserves games. A developer described an offline patch for a UE3 game. The game's always-online backend had shut down while the game was still on sale. The patch required reimplementing stock UE3 netcode. Their regret was about licensing drama, not the engineering. If your game depends on a backend, plan an offline mode before shutdown. [HN on an offline patch for a UE3 game](https://news.ycombinator.com/item?id=44803340)

## Official mod kits

An official mod kit is a cut-down editor build. It contains your project with proprietary code compiled and the C++ source removed. Modders author content in Blueprint against your exposed classes. The kit cooks and packages their content into a container the game will mount.

A Blueprint seller described the Conan Exiles mod kit in 2022. The kit exposed almost everything a salaried developer had. Proprietary systems stayed compiled in C++. They were exposed to Blueprint. The commenter called this the killer feature of Unreal for user content. [HN on the Conan Exiles mod kit](https://news.ycombinator.com/item?id=31072120)

Epic's own answer for Fortnite is Unreal Editor for Fortnite. A 2023 commenter described it as Unreal 5 tools for building Fortnite content with Verse. Epic shares revenue with creators. UEFN is a platform rather than a mod kit. It shows Epic's view of user content: a curated editor, a scripting language and a managed cook. [HN on UEFN](https://news.ycombinator.com/item?id=35286024)

A practical mod kit plan has these parts.

1. **Decide the extension points.** List the classes and data assets modders may subclass or add. Mark them `BlueprintType` and `Blueprintable`. Keep everything else internal.
2. **Ship a stable mod API.** Treat the exposed classes as a public API. Deprecate before you remove. Version the API. Write the version into each mod's descriptor.
3. **Build the kit from the release branch.** The kit's engine version and project version must match the shipped game exactly. A cooked mod from a mismatched kit can crash on load.
4. **Mount mods with explicit priority.** Load mod containers from a known directory. Mount them above base content. Log every mounted container at startup. That log is the first thing a support engineer asks for.
5. **Sandbox what you can.** Blueprint-only mods cannot load native DLLs. Decide whether C++ mods are allowed. If they are, accept that a mod is arbitrary code.
6. **Plan distribution.** Steam Workshop and third-party services such as mod.io handle hosting, discovery and console distribution. Evaluate them against your platforms. Console mod support has platform rules of its own.
7. **Keep mods out of competitive play.** Disable mods on ranked servers or require server-approved lists. Make the client report its mounted containers.

## What makes an Unreal game moddable

Use this checklist when you decide how open your game will be. It is the handbook's synthesis of the reports above.

- **Data lives in data assets and tables.** Mods can add rows and assets without touching code.
- **Gameplay uses soft references and the Asset Manager.** A mod can register new Primary Assets. The game finds them without a code change.
- **Systems are exposed to Blueprint.** Modders can subclass without C++.
- **The game discovers content.** It scans for new Primary Assets or Game Feature plugins. It does not rely on hard-coded lists.
- **Save files tolerate unknown and missing content.** Removing a mod must not corrupt a save.
- **Containers are unsigned for mods.** Or the signing policy has a mod exception.
- **The engine version is stable for long periods.** Every engine upgrade breaks cooked mods. The [engine upgrade chapter](25-ue4-to-ue5-migration-and-engine-upgrades.md) covers the cost.
- **The team accepts support load.** Mods generate bug reports that are not bugs in the game. Crash reports must record mounted mod containers.

A game that fails most of these items can still be modded. The community will do it with injectors and asset tools. The difference is whether the studio shapes the result or reacts to it.

## Tabletop exercise: a patch that tripled in size

The scenario is the handbook's own synthesis. A team ships version 1.3 on Steam. Players report a 28 GB download for a patch that changed a few balance values and one map. Version 1.2 downloads were under 2 GB.

Work through it in order.

1. **Reproduce the estimate.** Run the 1 MB block diff between 1.2 and 1.3 builds. Confirm that most of the main container changed.
2. **Compare container manifests.** List packages in order for both builds. Check whether the package order changed. A regenerated file-open order log reorders everything.
3. **Check compression settings.** Compare the codec and level in both builds' packaging settings. A changed setting rewrites every block.
4. **Check serialization.** Search the 1.3 changes for a modified `USTRUCT` used by many assets. A new property in a common struct changes every package that uses it.
5. **Decide the fix.** If the order changed, restore the 1.2 order file and rebuild. If serialization changed, the large patch is real. Explain it to players before release next time.
6. **Prevent the recurrence.** Add the block diff to the release pipeline with a size budget. Fail the build when the budget is exceeded. Require a sign-off to ship a large patch on purpose.

## Release checklist for patches, DLC and mods

- Release metadata and cooked output for every shipped version are archived durably.
- Serialization changes to common types require review against patch size.
- Package order in containers is stable between builds unless a change is approved.
- A block-level diff estimates download size before every release.
- Frequently changing content lives in its own chunk.
- The base game holds no hard references to DLC content.
- Saves load with DLC or mods missing.
- Live tuning uses server-side values and data assets where possible.
- The mod policy is written down. It covers kit, API version, mount order, distribution, crash reporting and competitive play.
- Anti-cheat and mod support were decided together.
