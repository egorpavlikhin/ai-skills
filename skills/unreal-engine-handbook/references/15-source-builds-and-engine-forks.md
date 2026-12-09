# Source builds and engine forks

[Back to the guide](index.md)

Unreal ships its full C++ source to every licensee. Source access is one of the engine's main selling points. Source access also tempts teams into a maintenance burden they did not plan for. This chapter covers how to get the source, how a source build differs from the launcher build and when a team needs one. It then covers how to host and branch a fork, how to merge upstream releases and how to price each engine modification. The goal is a fork that stays as small as the game allows.

## How the source reaches you

The engine source lives in a private repository in Epic's GitHub organization. A visitor without access sees a 404 page. Access requires an Epic Games account, a linked GitHub account and acceptance of the license terms. Epic then adds the GitHub account to its organization. Several commenters explained this to readers who expected a public repository. One noted that the source is free to view but by no means public. [HN on the 404 for the private repository](https://news.ycombinator.com/item?id=37415581) · [HN on joining Epic's GitHub organization](https://news.ycombinator.com/item?id=31627760) · [HN on linking an Epic account to GitHub](https://news.ycombinator.com/item?id=20535104) · [Unreal Engine docs on downloading the source](https://dev.epicgames.com/documentation/en-us/unreal-engine/downloading-source-code-in-unreal-engine)

The arrangement dates from the UE4 launch in 2014. At that time a subscription cost 19 dollars a month plus a 5 percent royalty. Source access came with the subscription. Commenters at the launch were struck by the price compared with earlier engine licenses. A 2015 commenter recalled source licenses that had cost hundreds of thousands of dollars. Epic dropped the subscription in 2015. The source then became available for free. Commenters valued that the source was updated live on GitHub. One pointed out that Epic accepts pull requests. [HN at the UE4 launch on price and source](https://news.ycombinator.com/item?id=7430656) · [HN on earlier engine license prices](https://news.ycombinator.com/item?id=9133960) · [HN on free source after the subscription ended](https://news.ycombinator.com/item?id=9167395) · [HN on live source updates on GitHub](https://news.ycombinator.com/item?id=9139428) · [HN on Epic accepting pull requests](https://news.ycombinator.com/item?id=9165523)

Business terms changed over the years and may change again. [Licensing, royalties and the Epic ecosystem](24-licensing-royalties-and-the-epic-ecosystem.md) covers the current terms. Read the EULA for your engine version before making decisions that depend on it.

## Source-available is not open source

The source is visible to licensees. Licensees can modify it. Visibility and modification rights do not make Unreal open source. A 2025 commenter used Unreal as the example of a source-available license. Anyone who accepts a clickthrough license can read the code. Royalties apply above a revenue threshold. Other commenters listed limits on sharing. One said modified engine code cannot be dumped publicly on GitHub. Modified engines can still ship inside compiled games. Another said public distribution of modified engine code goes through Epic's marketplace. Modifications remain bound by the original license. A 2020 commenter cited the rule that allows posting up to 30 lines of engine code in public forums. [HN on Unreal as source available](https://news.ycombinator.com/item?id=46226124) · [HN on sharing modifications](https://news.ycombinator.com/item?id=41469509) · [HN on redistributing modified engines](https://news.ycombinator.com/item?id=41469685) · [HN on the 30 line rule](https://news.ycombinator.com/item?id=23173901)

Ownership of engine changes is another gray area. A developer whose game changed owners said both companies' lawyers frowned over the license language. They concluded that the studio's engine changes were its own property. The developer added that the wording is fuzzy. Treat that report as one company's experience. Get legal advice before you build a business on engine modifications. [HN on ownership of engine changes](https://news.ycombinator.com/item?id=34483803)

The license also explains why some old engines stay closed. Epic said in 2014 that releasing UE2 and UE3 source was impractical. Too many integrated third-party libraries had redistribution limits. Only the cleanup done for UE4 made the public source release possible. Commenters in 2025 still asked Epic to open the original Unreal and UT99 sources. [HN quoting Epic on old engine source](https://news.ycombinator.com/item?id=11317852) · [HN asking for old engines to be opened](https://news.ycombinator.com/item?id=46147120)

## Launcher builds and source builds

The Epic Games Launcher installs a prebuilt engine. Launcher builds are installed builds. The engine binaries are fixed. A project can add C++ modules and plugins. A project cannot change engine code. Several features need a source build. Dedicated server targets have historically required one. Custom engine patches require one. A unique build environment in a target file also needs the engine to compile for that project alone. Check the current documentation for your version before you assume a feature works with the launcher build. [Unreal Engine docs on target rules](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-build-tool-target-reference)

Platform support adds another reason. In 2022 a commenter noted that Epic did not ship Linux binaries through its launcher at the time. Linux users had to link GitHub, clone the repository and build from source. That took a few hours and about 70 GB of disk. A 2021 commenter tried UE5 Early Access from source. The first compile took about an hour. Reaching a running sample took about an hour and a half. Some sample content was available only through the Windows launcher. [HN on building on Linux from source](https://news.ycombinator.com/item?id=31630819) · [HN on the first UE5 source compile](https://news.ycombinator.com/item?id=27294595)

The first build from source follows a fixed sequence on Windows. The commands below are a sketch. Check the README in your branch. Paths and flags change between releases.

```bat
git clone --branch release --depth 1 https://github.com/EpicGames/UnrealEngine.git
cd UnrealEngine
Setup.bat
GenerateProjectFiles.bat
rem Open UE5.sln and build the UnrealEditor target in Development Editor.
```

`Setup.bat` downloads binary dependencies that are too large for Git. `GenerateProjectFiles.bat` asks UBT to write solution and project files. Run `GenerateProjectFiles.bat` again after adding modules or plugins. Linux and macOS use `Setup.sh` and `GenerateProjectFiles.sh`. Use a release branch or tag for production work. Development branches move daily and can break. [Unreal Engine docs on downloading the source](https://dev.epicgames.com/documentation/en-us/unreal-engine/downloading-source-code-in-unreal-engine)

## Pair the project with the engine

A project file records which engine it expects in its `EngineAssociation` field. Launcher engines use a version number such as `5.4`. Source engines registered on a machine use a generated identifier that differs per machine. That identifier causes churn in source control. Two common layouts avoid the churn.

The first layout puts the game folder inside the engine tree as a sibling of the `Engine` folder. UBT then finds the engine by relative path. `GenerateProjectFiles.bat` at the root builds one solution with both engine and game. It suits teams that keep engine and game in one Perforce stream.

The second layout keeps engine and game in separate repositories. A setup script registers the engine on each machine under one fixed name chosen by the studio. The project's `EngineAssociation` field holds that name. On Windows the registration is a per-user registry entry. Verify the exact location for your engine version before scripting it. Generate the game solution with the engine's own script:

```bat
<EngineRoot>\GenerateProjectFiles.bat -project="<ProjectDir>\MyGame.uproject" -game -engine
```

The second layout suits teams that share one engine fork across several games. Pick one layout per studio. Mixed layouts confuse build scripts and new hires.

## Decide whether you need a fork at all

A source build without engine changes is easy to maintain. The trouble starts with the first local engine edit. Experienced commenters disagreed about how often teams need that edit.

A former Epic developer said in 2022 that modifying the engine is no longer a requirement for making a game. Much of what once needed engine edits now fits in plugins or game code. The commenter added that Epic had become more careful about breaking projects. A developer with thirteen years in games made a related point in 2015. Source access rarely mattered on that developer's projects. When those teams did modify an engine, tricky merges followed every later release. The developer argued that engine modifications belong to dedicated engine programmers. [HN from a former Epic developer on plugins over engine edits](https://news.ycombinator.com/item?id=30371278) · [HN on tricky merges after engine changes](https://news.ycombinator.com/item?id=9077710)

A different engineer had worked at several AAA source licensees. Every one of them made large engine changes. That engineer pointed to published talks about rollback netcode in a fighting game and about running UE3 at 60 frames per second on console. The engineer said avoiding engine changes was realistic only for small indies. The same engineer also said small engine changes merge easily. A 2026 commenter noted that many Unreal games fork the engine. [HN on large engine changes at AAA licensees](https://news.ycombinator.com/item?id=23278187) · [HN on many Unreal games forking the engine](https://news.ycombinator.com/item?id=48825433)

Both positions hold under different conditions. Use this test before approving an engine change.

1. Can a plugin, subsystem, module override or console variable do the job? If yes, do not touch the engine.
2. Is the change a bug fix that Epic has already made upstream? If yes, cherry-pick Epic's commit. Do not write your own version.
3. Is the change small and local, such as a virtual specifier or an extra delegate? If yes, make it. Mark it. Offer it upstream.
4. Does the change replace a whole system, such as the movement model or the network layer? If yes, staff it with an engine programmer who will own the merges for the life of the project.

A 2025 commenter described a team of fewer than ten people. The lead wanted Unreal mostly for the right to modify the engine. The commenter was trying to talk the lead out of it. A small team that plans engine changes from the start should budget for them the way a larger team budgets for an engine group. [HN on a small team planning engine changes](https://news.ycombinator.com/item?id=45148896)

## Host the fork privately

Do not fork Epic's repository with the GitHub fork button. A 2024 commenter explained why. Forks on GitHub share an object network with the parent repository. Commits pushed to a private fork stay reachable by hash. The commenter tells people to make a manual copy instead. Someone once pushed console SDK code that was under strict NDA to a private fork. That code remains retrievable by anyone who guesses the commit hash. Nothing can remove it. The same question came up at the UE4 launch in 2014. [HN on data leaking through private forks](https://news.ycombinator.com/item?id=41066733) · [HN in 2014 on forking the private repository](https://news.ycombinator.com/item?id=7430588)

Mirror the engine into your own server instead. Epic develops the engine in Perforce and mirrors it to GitHub, according to a 2026 commenter. Many studios follow the same shape. The engine lives in a Perforce stream next to the game. Other studios keep a private Git server for the engine. Console platform code needs extra care in either case. Platform holders license that code separately. Keep it in access-controlled locations. [HN on Epic's Perforce to GitHub mirror](https://news.ycombinator.com/item?id=48571543) · [Version control for large assets](16-version-control-for-large-assets.md)

## Branch layout for a fork

A vendor branch keeps the fork manageable. The layout below is a common pattern. It is this handbook's synthesis rather than a single reported setup.

```text
//engine/vendor      pristine Epic releases, one changelist per import
//engine/main        studio engine = vendor + studio changes
//game/main          game project, depends on //engine/main
//game/release-1.2   release branch cut from //game/main
```

Import each Epic release into the vendor branch with no local changes. Tag the import with the Epic version and commit hash. Merge vendor into the studio branch. The vendor branch then answers two questions at any time. What did Epic ship? What did we change? A diff between vendor and main is the list of studio modifications.

Mark every engine edit in the code. A comment pair works well:

```cpp
// MYSTUDIO BEGIN: expose root motion scale to gameplay code (ENG-1432)
virtual float GetRootMotionScale() const { return RootMotionScale; }
// MYSTUDIO END
```

The markers make merges searchable. They also let an engineer count modifications per module before an upgrade. Keep a ledger with one row per change. Record the ticket, the owner, the reason and whether Epic has a fix upstream. Delete the row when the change goes away.

## Merging upstream releases

Merge cost depends on how far the fork has drifted. A 2022 commenter who interviewed at about a dozen studios said each studio ends up with its own fork from a specific revision. That commenter estimated that merging the latest upstream changes takes at least a month at those studios. A former Epic developer reported a very different experience. On that developer's project one person upgraded a major UE4 version in half a day. Most of that time went into syncing from empty to confirm that everything worked. The team went from 4.25 to 4.26 to 4.27 without pain. Another commenter recalled a UE3 project where one person spent two weeks merging each new engine version. That project had modified the engine heavily. Epic was building Gears of War on UE3 at the time. The project's game was quite different from Gears. [HN on month-long merges at studios](https://news.ycombinator.com/item?id=33368938) · [HN on a half-day upgrade](https://news.ycombinator.com/item?id=30366993) · [HN on two-week UE3 merges](https://news.ycombinator.com/item?id=30370550)

The spread is the lesson. A light fork upgrades in days. A heavy fork upgrades in weeks or months. A merge procedure that has worked for teams of different sizes looks like this:

1. Read the release notes and upgrade notes for the target version. List every deprecated API your game uses.
2. Import the new release into the vendor branch.
3. Create a merge branch from the studio engine branch. Integrate vendor into it.
4. Resolve conflicts module by module. Use the change markers and the ledger. Drop any change that Epic now covers.
5. Build every target the game ships: editor, game, client and server. Build every platform.
6. Fix the game code against the new APIs. [UE4 to UE5 migration and engine upgrades](25-ue4-to-ue5-migration-and-engine-upgrades.md) covers deprecations in depth.
7. Resave a sample of assets and run the automated tests from [automated testing](22-automated-testing.md).
8. Cook and package a full build. Run a smoke test on each platform.
9. Merge to main at a quiet point in the schedule. Announce the required full rebuild and derived data cache rebuild.

Schedule upgrades around milestones. Never upgrade the engine in the weeks before a submission or a public test. Some teams lock the engine version once content production is in full swing. They take only cherry-picked fixes after that point.

## Cherry-picking fixes

A full upgrade is often too much risk late in a project. A single upstream fix is cheaper. Find the fix in Epic's repository by searching commit messages or the issue tracker number. Cherry-pick the commit onto the studio branch. Record the upstream hash in the commit message and in the ledger. The next full upgrade then shows the change as already present. The merge resolves cleanly.

Some fixes depend on earlier refactors. A cherry-pick that conflicts in many files is a warning sign. Pulling in the prerequisite refactor may cost more than writing a narrow local fix. Write the local fix in that case. Mark it as temporary. Delete it at the next upgrade.

## Installed builds for the rest of the team

Artists and designers should not compile the engine. A source-built engine can be packaged as an installed build. An installed build behaves like the launcher engine but contains your changes. The installed build script is a BuildGraph script that ships with the engine. Its options control platforms, debug files and whether the build includes derived data. Run it on the build farm and distribute the result. [Unreal Engine docs on installed builds](https://dev.epicgames.com/documentation/en-us/unreal-engine/create-an-installed-build-of-unreal-engine)

Teams that keep engine and game in one Perforce depot often use precompiled binaries instead. A 2021 commenter described the practice. Teams avoid making artists recompile the editor after every sync. An automated build runs after each code submit and checks in compiled binaries. The commenter warned that binary check-ins come with traps. Some engine helper tools and platform DLLs need special handling. An indie developer replied that using source control to distribute builds is a workflow choice with its own costs. The indie developer called much of the resulting pain self-inflicted. Epic's own answer is Unreal Game Sync. UGS lets artists sync to a changelist and download matching precompiled binaries from a separate store. [HN on binaries checked in for artists](https://news.ycombinator.com/item?id=26773932) · [HN calling binary check-ins self-inflicted](https://news.ycombinator.com/item?id=26775627) · [Unreal Engine docs on Unreal Game Sync](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-game-sync-ugs-for-unreal-engine)

Pick one distribution channel and keep it boring. Installed builds suit teams with a separate engine team and infrequent engine changes. UGS precompiled binaries suit teams that change engine and game code together every day. [Build farms, CI and derived data](17-build-farms-ci-and-derived-data.md) covers the farm side.

## What engine modifications cost

The visible cost is merge time. The hidden costs are larger.

**Hiring and onboarding.** A commenter who interviewed widely described the effect on staff. Every studio ends up with a slightly different engine. Some programmers enjoy building systems on top of the engine. Others leave because they do not want to rewrite systems or act as code janitors. One selling point of Unreal is that studios can hire people who already know it. A heavily modified fork erodes that benefit. [HN on forks and hiring](https://news.ycombinator.com/item?id=33368938)

**Upstream features you cannot take.** A fork that replaced a subsystem cannot easily adopt Epic's improvements to that subsystem. Each later release widens the gap.

**Tooling and support.** Marketplace plugins and community answers assume a stock engine. Bugs in a modified area are yours alone to diagnose.

**Security and platform compliance.** Platform updates arrive through engine releases. A fork that falls behind must port each platform change by hand.

Some organizations accept those costs for good reasons. NVIDIA maintains its own Unreal branches for its rendering features, according to commenters in 2023 and 2025. ILM modified the engine source extensively to render a film character in real time. Microsoft once published a UE4 fork for its Universal Windows Platform. The repository later disappeared. A solo developer in 2022 worked on a fork of UE 4.20. That developer had a fixed timestep change waiting as a pull request for later rewind and replay work. Each case has a clear owner and a clear reason. [HN on NVIDIA's fork](https://news.ycombinator.com/item?id=37524562) · [HN on NVIDIA's fork in 2025](https://news.ycombinator.com/item?id=45936221) · [HN on ILM's engine changes](https://news.ycombinator.com/item?id=35177995) · [HN on Microsoft's UWP fork](https://news.ycombinator.com/item?id=12211597) · [HN from a solo developer on a 4.20 fork](https://news.ycombinator.com/item?id=32936276)

## Contributing upstream

Every change that Epic accepts is a change you no longer carry. Submit small, general fixes as pull requests against Epic's repository. Keep each pull request focused. Include a reproduction. Expect some pull requests to wait a long time. A 2026 commenter had maintained a source control plugin as a pull request. The commenter expected its odds of merging to drop after Epic announced its own version control system. Do not plan a schedule around an upstream merge. Carry the change locally until it lands in a release. [HN on a long-lived pull request](https://news.ycombinator.com/item?id=48575679)

## Failure recovery exercise

Assume a studio is on a fork of 5.x with about 200 marked changes. The team wants a fix from the next minor release. The cherry-pick conflicts in thirty files. Work through the decision.

First, count which of the 200 changes touch the conflicted files. Suppose twelve do. Second, check the ledger for those twelve. Suppose five now have upstream equivalents. Delete those five on a branch and retry the cherry-pick. Suppose the conflict count drops to eight files. Third, estimate the full upgrade. Merge the whole release onto a test branch and count remaining conflicts. If that count is small, a full upgrade may now cost less than the cherry-pick plus future debt. If it is large, take the narrow fix. Schedule the full upgrade after the next milestone. Either path leaves the fork smaller than before. Each upgrade should prune the ledger.

## Review checklist

- The engine comes from a manual mirror on your own server. Nobody uses the GitHub fork button.
- A vendor branch holds pristine Epic releases. The studio branch holds every local change.
- Every engine edit carries a marker comment and a ledger row with an owner.
- Each proposed engine change passes the plugin-first test before approval.
- Artists receive engine binaries through installed builds or UGS. They never compile the engine.
- Upgrades follow a written procedure and avoid the weeks before a milestone.
- Cherry-picked fixes record the upstream commit hash.
- Console platform code sits in access-controlled locations.
- Legal review covers any plan to distribute modified engine code outside the studio.
