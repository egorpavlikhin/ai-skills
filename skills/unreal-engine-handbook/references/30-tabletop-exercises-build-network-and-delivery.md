# Tabletop exercises: build, network and delivery

[Back to the guide](index.md)

This chapter holds six tabletop exercises about source control, networking, cheating, patches, engine upgrades and crash analysis. The format matches [performance and content](29-tabletop-exercises-performance-and-content.md). Each exercise has a scenario and injects that arrive in stages. Questions for the team come next. A model answer and a list of changes close each exercise. Read the session guidance in that chapter before running one of these.

The problems here share one property. Each one is cheap to prevent and expensive to recover from. Most of the recovery work depends on something the team should have kept or recorded before the incident. Examples include a server checkpoint, a symbol file, a release version manifest or a ledger of engine changes. The exercises are designed to show the team whether it keeps those things today.

Commands and settings below are starting points. Names and defaults move between engine versions and tool versions. Check each one against current documentation before you put it into a runbook. The model answers are the handbook's synthesis. Practitioner reports that support them are cited.

## Exercise 1: A corrupted asset the night before a milestone

**Scenario.** The milestone build is due at 9 the next morning. At 7 in the evening the nightly cook fails. The log reports that a core character Blueprint has a bad package header. Every map that uses the character fails to load in the editor. The artist who last edited the asset is on a flight.

**Inject 1.** The depot is Perforce. `p4 fstat` shows the head revision was submitted at 4 in the afternoon. The file size of the head revision is 0 bytes.

**Inject 2.** `p4 verify -q` on that path reports the head revision as BAD. The previous revision verifies cleanly. Two other files from the same changelist are also bad.

**Inject 3.** The artist's workstation crashed during submit, according to a message sent from the airport. The last server checkpoint ran 26 hours ago. Journals have been rotated daily.

**Questions.**

1. Can the team roll back the asset without losing other work in the same changelist?
2. Who has admin rights on the server tonight? Who decides what gets rolled back?
3. Is the server itself healthy, or only these files?
4. What would the response look like on Git LFS instead?

**Model answer.** Freeze submits to the affected paths first. Then establish scope. Run `p4 verify -q` over the whole depot or at least the content paths. Bad revisions outside the changelist mean a server storage problem. That case is an outage, not a bad submit. In this scenario only three files are bad. All three came from one interrupted submit.

Restore each file to its last good revision with a new changelist. Do not obliterate history at this stage. History of the bad revision helps the post-incident review. Check what else the artist changed in the bad changelist. A partial rollback can leave the character Blueprint out of step with a data asset or an animation. Resave and test the character in the editor. Then restart the cook.

```text
p4 verify -q //depot/CoopGame/Content/...        # list BAD or MISSING revisions
p4 fstat -Ol //depot/CoopGame/Content/Characters/BP_Hero.uasset
p4 sync //depot/CoopGame/Content/Characters/BP_Hero.uasset#41
p4 edit //depot/CoopGame/Content/Characters/BP_Hero.uasset
p4 submit -d "Restore BP_Hero to #41 after corrupt #42 from interrupted submit"
```

Workspace corruption is more common than server corruption. A developer with about 21 years of daily Perforce use said their workspace had become corrupted only after a crash left it half-synced. That developer's fix was to wipe the workspace and force a full sync. Another engineer described fixing broken workspaces as a large part of their job. That engineer said a default reconcile on a large game project might never finish. That warning matters at 7 in the evening. A force sync of only the content folder may be faster than a reconcile of the whole workspace. [HN on a half-synced workspace](https://news.ycombinator.com/item?id=48581899) · [HN on fixing broken Perforce workspaces](https://news.ycombinator.com/item?id=48572947)

The 26-hour-old checkpoint is a second finding. A commenter noted that Perforce means running your own server with backups and networking. Another said publishers often mandate tape backups for studio servers. A checkpoint plus every journal since then gives a full restore point. Confirm that the journals are on separate storage from the depot. [HN on Perforce server overhead](https://news.ycombinator.com/item?id=39088765) · [HN on publisher-mandated backups](https://news.ycombinator.com/item?id=39089679)

On Git LFS the failure looks different. The usual symptom is a text pointer file where the binary should be. Another symptom is a missing object on the LFS server. Commands such as `git lfs fsck` and `git lfs fetch --all` find the gaps. The fix restores the object from any clone that still has it. A 2026 commenter listed common LFS failures for artists. One was a clone over SSH while LFS wanted an HTTPS token. Another was weak file locking. Weak locking makes concurrent edits of binary assets more likely. [HN on Git LFS failure modes](https://news.ycombinator.com/item?id=48576023)

**What to change afterward.** Run `p4 verify` nightly and alert on any BAD or MISSING result. Take checkpoints nightly and copy them offsite. Test a restore every quarter on a spare machine. Add a submit trigger that rejects zero-byte `.uasset` and `.umap` files. Keep exclusive checkout on binary assets. A medium-sized team reported that setting as Epic's recommendation. Write the milestone runbook with names and phone numbers. [HN on exclusive checkout](https://news.ycombinator.com/item?id=37512356) · [version control for large assets](16-version-control-for-large-assets.md)

## Exercise 2: Desync and rubber-banding in a multiplayer test

**Scenario.** A four-player co-op game runs an external playtest with 200 players. The top complaint is rubber-banding. Players snap backward while sprinting. Doors look open on one screen and closed on another. Some players see enemies die twice.

**Inject 1.** The complaints come mostly from clients, not hosts. They rise sharply when the host is far away. They also rise when the host's frame rate is low.

**Inject 2.** `p.NetShowCorrections 1` on a test client shows frequent corrections during sprint. A designer added a sprint ability two weeks ago. The ability changes `MaxWalkSpeed` in a Blueprint on the client and calls a server RPC to do the same.

**Inject 3.** The door uses a multicast RPC to play its open animation. It sets no replicated state. The enemy death uses a multicast RPC and a replicated health value. Both paths spawn the death effect.

**Questions.**

1. Why does a speed change on the client cause corrections?
2. Why does a late joiner see a closed door?
3. Why do some players see the death twice?
4. How should the team test for these problems before a playtest?

**Model answer.** All three bugs share one cause. Client and server disagree about state. The character movement component predicts on the client and checks on the server. The server replays the client's moves with its own values. If the client sprints at 900 and the server still believes 600, every sprint move fails the check. The server sends a correction. The client snaps back. The proper fix moves sprint into the movement component's saved move data. Client and server then apply the same speed at the same move. Gameplay Ability System abilities with movement effects need the same care.

A 2025 commenter described the default model. Movement is predicted on the client and authoritative on the server. A client that cheats on collision gets rolled back. The same mechanism rolls back an honest client with a mismatched speed value. Other developers have reported rubber-banding with the stock setup. One said Unreal rubber-bands worse than GoldSrc by default. A shipped team replaced the movement replication on vehicles with a plugin. They kept praising how lean the stock character replication was. A 2023 commenter went further. That commenter called the movement architecture unreliable by design. In that commenter's view it trusts clients to receive correct data eventually. [HN on predicted and authoritative movement](https://news.ycombinator.com/item?id=43644227) · [HN on default rubber-banding](https://news.ycombinator.com/item?id=35265820) · [HN on replacing vehicle movement replication](https://news.ycombinator.com/item?id=34483780) · [HN calling movement replication unreliable by design](https://news.ycombinator.com/item?id=34479787)

The door bug comes from using an RPC for state. A multicast RPC reaches only the clients connected and relevant at that moment. A late joiner or a player who walks into relevance later never sees it. Replicate the door's open state as a property with a `RepNotify`. Play the animation in the notify. The double death comes from two paths that both spawn the effect. Keep one path. The `RepNotify` on health or a GAS cue should own the effect.

```cpp
// State, not events, for anything a late joiner must see.
UPROPERTY(ReplicatedUsing = OnRep_IsOpen)
bool bIsOpen = false;

void ADoor::OnRep_IsOpen()
{
    PlayOpenAnimation(bIsOpen);   // runs on clients that receive the change
}

void ADoor::ServerSetOpen(bool bOpen)
{
    check(HasAuthority());
    bIsOpen = bOpen;
    OnRep_IsOpen();               // the host does not receive its own RepNotify
}
```

Host frame rate matters on a listen server. The host's game thread runs the server simulation too. A host at 30 frames per second processes client moves late. Clients see more corrections. Budget the host's game thread with the server work included.

Test with emulation before players do. Network emulation settings add latency and packet loss to a play-in-editor session or a packaged build. The Network Insights trace shows bandwidth and property replication per actor. The trace answers which actor sends what and how often. [Unreal Engine docs on networking and multiplayer](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-and-multiplayer-in-unreal-engine)

```ini
; DefaultEngine.ini network emulation profile for tests (verify keys per version)
[PacketSimulationSettings]
PktLag=150
PktLagVariance=30
PktLoss=2
```

**What to change afterward.** Add a review rule: state replicates as properties and RPCs carry requests. Run every gameplay feature under a "bad network" profile before merge. Add an automated test that joins a fourth player mid-session and checks door and objective state. Teach designers that a Blueprint speed change on the client is a desync. See [networking and replication](20-networking-and-replication.md) and [automated testing](22-automated-testing.md).

## Exercise 3: A speed-hack cheat in the wild

**Scenario.** Three weeks after launch a video shows a player in public matchmaking moving at triple speed. The player finishes levels alone and farms rare loot. A cheat seller lists the game. The community asks whether the game has any protection.

**Inject 1.** The game uses listen servers. Public matchmaking puts strangers together. The cheating player hosts in most of the videos.

**Inject 2.** In two videos the cheater is a client, not the host. The cheater's movement looks smooth on other screens. The server logs show no corrections for that player.

**Inject 3.** A programmer finds that a "dash" ability calls a server RPC with the client's target location. The server teleports the character to that location without checks.

**Questions.**

1. What can a cheating host do that a server cannot prevent?
2. Why did the server accept the client cheater's movement?
3. Which fixes ship this week? Which need a design change?
4. How should the team detect cheaters without banning laggy honest players?

**Model answer.** Separate the two cases first. A cheating host is the server. Nothing on that machine can be trusted. A listen-server game cannot stop a host from cheating in their own session. The team can limit the damage. Server-side progression and loot validation through an online backend help. So does keeping public matchmaking separate from private co-op. Dedicated servers are the full answer. They cost money every hour. One developer with ten years of experience said client-authoritative models are open to cheating but arguably fine for co-op. Public loot economies change that judgment. [HN on network models and co-op](https://news.ycombinator.com/item?id=34482234)

The client cheater exposes a real hole. The dash RPC trusts a client-sent destination. Validate every client request on the server. Check distance against the ability's maximum. Check line of sight and collision. Check cooldowns and costs. Reject the request and log it on failure. The engine also offers movement time discrepancy detection on the server. That feature flags clients whose movement timestamps run faster than real time. Check the current settings and their behavior in your version.

```ini
; DefaultGame.ini (sketch; confirm names in your engine version)
[/Script/Engine.GameNetworkManager]
bMovementTimeDiscrepancyDetection=true
bMovementTimeDiscrepancyResolution=true
MovementTimeDiscrepancyMaxTimeMargin=0.25
```

Detection needs care. A commenter argued that simple checks catch many cheats. Distance over time above twice the theoretical maximum catches teleports and speed hacks. A reply warned that lag can trigger the same check. That commenter suspected that one large game banned many lagging players this way. Use detections to flag sessions for review and to correct positions. Do not ban on one sample. [HN on simple server-side speed checks](https://news.ycombinator.com/item?id=46412495) · [HN on false positives from lag](https://news.ycombinator.com/item?id=46414195)

Server authority has limits. A 2026 commenter explained that server validation stops cheats that show up as state. Speed hacks, teleports and impossible positions fall in that group. Wallhacks and screen-reading aimbots never send a false state to the server. Those cheats need client-side measures. Another developer argued the opposite emphasis. That developer called anti-cheat a crutch for protocols that were never hardened. The developer said Unreal games are easy to cheat because attackers already know the engine's memory layout. A third commenter said many online games meet serious cheats within days of release. Cheats for one Unreal game often transfer to another. [HN on what server validation can and cannot stop](https://news.ycombinator.com/item?id=48645429) · [HN on anti-cheat as a crutch](https://news.ycombinator.com/item?id=48389734) · [HN on cheats transferring between Unreal games](https://news.ycombinator.com/item?id=41862857)

This week the team ships server validation for every ability RPC and the time discrepancy check. It also moves loot rolls to the backend. The design change comes later. Public matchmaking may move to dedicated servers or to a trusted host pool. Private co-op stays on listen servers.

**What to change afterward.** Add an RPC review checklist. Every server RPC states what it validates. Write a "hostile client" test that sends out-of-range values to every RPC. Log rejected requests with player ids for review. Decide the server model for public play before the next season. See [online services, security and anti-cheat](21-online-services-security-and-anti-cheat.md).

## Exercise 4: A patch that is 30 GB instead of 300 MB

**Scenario.** The team plans a balance patch. The changes touch twelve data assets and fix one map. The producer expects about 300 MB. The Steam build preview shows a 30 GB download. The game is 45 GB.

**Inject 1.** The patch build ran on a new build machine. The cook started from a clean derived data cache. The release branch picked up a minor engine hotfix last week.

**Inject 2.** A diff of the pak and container file lists against the launch build shows the same files. Almost every container's bytes changed. The pak order file was regenerated from a new profiling run.

**Inject 3.** The project encrypts its pak files. The build machine's config holds a different encryption key from launch. Someone regenerated the key while setting up the new machine.

**Questions.**

1. Which of these changes would alter bytes in content that did not change?
2. How does the store's patching system decide what to download?
3. Can the team ship the balance fix without the large download?
4. How should the release process prevent a repeat?

**Model answer.** Store patching systems compare files in chunks. Unchanged bytes at the same position cost nothing. Anything that moves or re-encrypts bytes forces a download. Check the store's documentation for its current chunking details. Three findings here move or change bytes across the whole game.

- A new encryption key changes every encrypted byte. That change alone can force a full download.
- A new pak order moves assets inside containers. Moved assets look new to a chunk-based diff.
- The engine hotfix may change serialization or shader code. Changed shaders touch every material that uses them.

A clean cache on the new machine should not change bytes by itself. Cook determinism is the property to check. Cook the same changelist twice on two machines. Compare the results. Any difference is a separate bug.

The fix for this week is to restore the launch configuration. Use the launch encryption key. Use the launch pak order file. Build the patch from the launch release version so that only changed packages land in new patch containers. Hold the engine hotfix for a later patch unless it fixes a player-facing bug.

```bat
:: Patch against the launch release (sketch; flags vary by version and setup)
RunUAT.bat BuildCookRun -project=CoopGame.uproject -platform=Win64 ^
  -clientconfig=Shipping -cook -stage -pak -iostore ^
  -basedonreleaseversion=1.0.0 -generatepatch ^
  -addpatchlevel -unattended
```

Practitioners have discussed the size trade-off at length. A former AAA developer explained that compressing everything tightly makes partial updates impossible. That developer's team grouped content by how often it would change. The developer admitted the team sometimes guessed wrong. Other commenters pointed at oversized textures as a common cause of huge patches. A 2025 thread discussed a game that duplicated data on disk to speed up loading from hard drives. A commenter called that a deliberate attempt to improve load times. The commenter said the practice had become outdated. Duplication also multiplies patch size. A changed asset that exists in five places changes in five places. [HN on compression and patch size](https://news.ycombinator.com/item?id=38515354) · [HN on oversized textures and large patches](https://news.ycombinator.com/item?id=45358471) · [HN on deliberate data duplication](https://news.ycombinator.com/item?id=46397103)

Compression choices interact with patch size. A commenter noted that Oodle Kraken and Oodle Texture are free for Unreal developers. Better compression shrinks the install. Pair the compression setting with a chunk layout that keeps frequently changing content apart. [HN on Oodle for Unreal developers](https://news.ycombinator.com/item?id=35661729)

**What to change afterward.** Store the release version manifest, the encryption key reference and the pak order file with every release. Put all three in a protected location the build machine reads. Add a CI check that compares the predicted patch size against a threshold for the type of change. Fail the release job when a balance patch exceeds a set size. Add a cook determinism test to the weekly jobs. See [patching, DLC and mod support](19-patching-dlc-and-mod-support.md) and [packaging, cooking and platforms](18-packaging-cooking-and-platforms.md).

## Exercise 5: An engine upgrade fails halfway through

**Scenario.** A team began an engine minor-version upgrade three weeks ago. The plan said two weeks. The upgrade stream compiles. The editor opens. A third of the maps crash on load. Physics behaves differently in two levels. The publisher demo is in four weeks. Main has received 300 changelists since the upgrade began.

**Inject 1.** The team has 31 local engine changes. Nobody wrote down why 12 of them exist. Their authors have left.

**Inject 2.** The map crashes trace to one marketplace plugin. Its vendor has not released a build for the new engine version.

**Inject 3.** The art team has been working on main. A plan to switch everyone to the upgrade stream next Monday is on the schedule.

**Questions.**

1. Should the team push on, pause or abandon the upgrade?
2. What is the real cost of each option for the demo?
3. How do the 12 unexplained engine changes get handled?
4. How does content made on main reach the upgrade stream safely?

**Model answer.** Stop the Monday switch first. Moving the art team onto a stream where a third of the maps crash puts the demo at risk. Content saved in a newer engine version cannot be opened by the older one. Every asset an artist saves on the upgrade stream becomes one-way.

Then decide with a clear test. Can the plugin problem be solved within a week? The team might patch the plugin source, replace the plugin or remove the feature. If yes, push on and schedule the switch after the demo. If no, pause the upgrade. Keep the stream alive and integrate main into it weekly. Return to the upgrade after the demo.

The evidence on upgrade cost is wide. One engineer who ran upgrades for AAA teams of 50 to 150 people reported two weeks of one engineer plus two weeks spread across others. The engineer said skipping versions made it worse. The engineer still called the investment worth it. A former Epic developer reported half a day per minor version on a later project. Another commenter said upgrades hurt most when a team modified the engine or used APIs that later got rewritten. This team has 31 engine changes and a third-party plugin. It sits at the painful end. [HN on two-week upgrades](https://news.ycombinator.com/item?id=23277939) · [HN on half-day upgrades](https://news.ycombinator.com/item?id=30366993) · [HN on what makes upgrades painful](https://news.ycombinator.com/item?id=23275369)

Handle unexplained engine changes by test, not by memory. Drop each one on the upgrade stream. Run the automation suite and a smoke test of every map. Restore only the changes whose removal breaks something. Write down the reason for each restored change in the engine change ledger.

Content moves from main to the upgrade stream by integration. Content never moves the other way. Assets resaved on the upgrade stream stay there. Artists keep working on main until the switch. The switch happens in one planned step with a content freeze of a day.

Some teams avoid this situation by policy. A game audio developer described forking the engine 8 to 12 months before ship and never merging back. A 2026 commenter said long projects often stay on the version they started with. The decision depends on what the newer version gives the project. A required console SDK forces the upgrade. A nice-to-have rendering feature does not. [HN on freezing the engine before ship](https://news.ycombinator.com/item?id=11911934) · [HN on staying on the starting version](https://news.ycombinator.com/item?id=47826204)

**What to change afterward.** Keep an engine change ledger with an owner, a reason and a test for each change. Check every plugin's support for the target version before starting an upgrade. Time-box upgrades with a written go or no-go date. Upgrade one minor version at a time rather than skipping. Rehearse the content switch on a copy of the project. See [engine upgrades](25-ue4-to-ue5-migration-and-engine-upgrades.md) and [source builds and engine forks](15-source-builds-and-engine-forks.md).

## Exercise 6: A shipping crash with no symbols

**Scenario.** A shipped PC game crashes for about 2% of players in the second boss fight. The crash reporter collects hundreds of reports. Each report shows a call stack of raw addresses in the game executable. Nobody can read the stacks.

**Inject 1.** The build machine deletes intermediate files after each packaging job. The PDB files for the shipping build were in that folder.

**Inject 2.** The release branch still sits at the launch changelist. The build machine and compiler version have not changed since launch.

**Inject 3.** The crash reports include minidumps. The dumps record the module's build id and the exact addresses.

**Questions.**

1. Can a rebuild of the same changelist produce symbols that match the shipped executable?
2. What else in the crash data can narrow the problem without symbols?
3. How should the team ship a fix if the cause stays unclear?
4. What must the build pipeline keep from now on?

**Model answer.** A rebuild produces new PDB files. Each PDB carries a signature and an age that must match the executable's debug record. A rebuild gets a new signature even from identical source. Debuggers refuse mismatched symbols by default. WinDbg can load mismatched symbols with a symbol option that relaxes the check. Function names then usually line up for identical code and an identical compiler. Line numbers may be wrong. Treat the result as a lead, not proof. Verify the version of the debugging tools and the option name before relying on this route.

```text
.symopt+0x40                 $$ WinDbg: allow loading symbols that do not match exactly
.sympath C:\rebuilt\symbols
.reload /f CoopGame.exe
kb                           $$ read the stack; confirm frames against source by hand
```

The rest of the crash data narrows the search. Group the reports by crashing address. A single address suggests one bug. Check the hardware fields in the reports. An Oodle developer described how Epic's crash statistics across Fortnite and other licensees showed one decoder failure clustered on specific Intel CPUs. The cause was hardware, not code. Check the call stack for engine modules too. Engine module symbols are available for the binary engine releases. They are also in your own engine build archive if you keep one. [HN on crash statistics revealing a CPU fault](https://news.ycombinator.com/item?id=44243422)

A commenter explained that Unreal's crash reporter can send a compact call stack format when symbols cannot ship with the game. Developers restore function and line information from it on their side. The commenter added that minidumps are preferred when available. Stack variables give extra hints. Both paths need the matching symbol files on the developer side. Another commenter described writing a minidump uploader in the unhandled exception filter as common practice in games. [HN on Unreal's crash reporter format](https://news.ycombinator.com/item?id=40174816) · [HN on minidump uploaders in games](https://news.ycombinator.com/item?id=44082526)

If the cause stays unclear, ship a diagnostic patch. Build it with symbols archived this time. Add logging around the boss fight's state transitions. The next round of crash reports from the patched build will carry readable stacks. That patch costs a week. Archiving symbols would have cost a few gigabytes of disk.

**What to change afterward.** Archive PDB files for every build that leaves the studio. Add them to a symbol store indexed by build id. Keep shipping symbols for the life of the product plus a margin. Make the packaging job fail if the symbol upload fails. Tag each release in source control with the build id. Test the crash pipeline before launch with a deliberate crash in a test build. Confirm that the stack resolves end to end. See [debugging and crash analysis](23-debugging-and-crash-analysis.md) and [build farms, CI and derived data](17-build-farms-ci-and-derived-data.md).

## Patterns across the exercises

Every exercise in this chapter turned on an artifact the team did or did not keep. The corrupted asset needed a checkpoint and journals. The 30 GB patch needed the launch encryption key, pak order and release manifest. The failed upgrade needed a ledger of engine changes. The unreadable crash needed archived symbols. The network exercises needed a written rule about state and requests.

List those artifacts in the release checklist. Give each one an owner and a retention period. Check that each one can be restored by someone other than its owner. Then run one of these exercises per milestone. Pick the exercise that matches the next risky event on the schedule. The [case study](28-case-study-shipping-a-co-op-game.md) shows where each event falls in a typical project.
