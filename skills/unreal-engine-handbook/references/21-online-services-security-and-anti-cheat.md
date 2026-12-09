# Online services, security and anti-cheat

[Back to the guide](index.md)

A multiplayer Unreal game is a distributed system with hostile clients. Players run the client on hardware they control. Some of them will edit memory, forge packets and read data the game never meant to show. Many others will share their personal data with your services and expect you to protect that data. This chapter covers the platform services that connect players, the hosting that runs your servers and the defenses that keep matches fair. It also covers the limits of asset protection, save game tampering and the privacy rules that apply to games. The replication rules behind much of this chapter live in [networking and replication](20-networking-and-replication.md).

The Hacker News corpus is unusually rich on anti-cheat. Former cheat developers, server operators, game programmers and privacy advocates all argue in the same threads. Their disagreements map onto real trade-offs. The chapter explains which conditions favor each side.

## Start from the threat model

The first rule appears in nearly every thread. The client runs on the attacker's computer. A former cheat developer put it plainly in 2021. However deep the protection goes, cheaters can go deeper. They own the machine and the environment where your code runs. Any check you write can be patched. [HN from a former cheat developer on owning the machine](https://news.ycombinator.com/item?id=28634935)

The second rule follows from the first. The server must never accept the client's word on outcomes. A 2025 commenter called client authority a settled question in the industry. The commenter then drew the important distinction. Server checks stop cheats that lie to the server. A forged "teleport me here" request fails against a well-written server. Server checks cannot stop cheats that only read. A wallhack reads positions the client already holds. A 2026 commenter made the same point more sharply. Netcode and cheat resistance are mostly separate problems. A vision-based aimbot can run on a second machine that reads the screen. Nothing it does crosses the network for the server to reject. [HN on what server authority can and cannot stop](https://news.ycombinator.com/item?id=46093724) · [HN on cheats that never lie to the server](https://news.ycombinator.com/item?id=48645429)

The third rule limits the second. A server that checks everything strictly breaks the game. A 2025 commenter argued that full server-side verification kills prediction and lag compensation. The commenter described high-sensitivity players being rolled back for fast flicks. The commenter also noted that the most common cheat device today is hardware. Recoil scripting adapters and DMA cards with monthly subscriptions sit outside the game process entirely. [HN on the limits of server-only checks](https://news.ycombinator.com/item?id=44934904)

Group cheats by the defense that works against them.

| Cheat | What the cheat does | Primary defense |
|---|---|---|
| Packet or RPC forgery | Sends requests the UI never would | Server validation of every RPC |
| Speed hack | Runs the client clock fast | Server movement checks and time discrepancy detection |
| Teleport or fly | Reports impossible positions | Server-authoritative movement |
| Memory editing of local values | Changes ammo, health or currency on the client | Server-owned state; client values are display only |
| ESP or wallhack | Reads positions of hidden enemies | Send less data; client anti-cheat raises the cost |
| Aimbot in process | Reads memory and writes input | Client anti-cheat; server statistics |
| Aimbot by screen capture or hardware | Reads pixels on a second device | Server statistics and review; tournament control |
| Economy duplication | Exploits races in item transfers | Ordered server transactions with unique item IDs |

A 2026 commenter added a point specific to Unreal. That commenter called anti-cheat a crutch for protocols that never got safety built in. The commenter asked readers to consider why cheating seems easier in Unreal games than in Battlefield. The commenter's answer was not the anti-cheat. The answer was the effort needed to learn what an engine's memory and server are doing. My reading of the commenter's point follows. Many attackers already understand Unreal. A custom engine makes each attacker start from scratch. Accept that attackers already know your engine. Put your effort into the parts they cannot read: server rules, data minimization and detection. [HN on why Unreal games are easier to cheat in](https://news.ycombinator.com/item?id=48389734)

## Validate on the server

Unreal's server RPCs are the main entry point for untrusted input. The original Unreal Tournament shipped a map cycle function that clients could call on any server. A commenter in 2011 remembered how easy marking functions as network callable made that mistake. Every modern project repeats the mistake somewhere. Audit every `Server` function before each release. [HN on the Unreal Tournament map cycle exploit](https://news.ycombinator.com/item?id=2085067)

Send intents, not outcomes. A client should say "I pressed fire at this time with this aim". The client should never say "I hit player 7 for 40 damage". The server then decides what the intent produced.

```cpp
// WeaponComponent.h
UFUNCTION(Server, Reliable, WithValidation)
void Server_RequestReload(uint8 ClientSeq);

UFUNCTION(Server, Unreliable, WithValidation)
void Server_Fire(FVector_NetQuantize Origin, FVector_NetQuantizeNormal Direction, double ClientFireTime);

// WeaponComponent.cpp
bool UWeaponComponent::Server_Fire_Validate(FVector_NetQuantize Origin,
                                            FVector_NetQuantizeNormal Direction, double ClientFireTime)
{
    // Validation rejects malformed input. Returning false disconnects the client.
    // Keep this for impossible values only. Use soft rejection for rule violations.
    return Direction.IsNormalized() && FMath::IsFinite(ClientFireTime);
}

void UWeaponComponent::Server_Fire_Implementation(FVector_NetQuantize Origin,
                                                  FVector_NetQuantizeNormal Direction, double ClientFireTime)
{
    const AActor* OwnerActor = GetOwner();
    const double Now = GetWorld()->GetTimeSeconds();

    // Rule checks. Each failure is logged and counted, not trusted.
    if (!HasAmmo() || Now < NextAllowedFireTime) { RecordRejection(TEXT("FireRate")); return; }
    if (FVector::DistSquared(Origin, GetMuzzleLocationOnServer()) > FMath::Square(MaxOriginErrorCm))
    {
        RecordRejection(TEXT("Origin"));
        return;
    }

    NextAllowedFireTime = Now + FireInterval;
    ConsumeAmmo();

    // Clamp how far back the client may ask the server to rewind.
    const double RewindTo = FMath::Clamp(ClientFireTime, Now - MaxRewindSeconds, Now);
    ResolveHitWithLagCompensation(Origin, Direction, RewindTo); // Server decides damage.
}
```

Use `_Validate` for values no honest client can produce. A `false` result disconnects the client. Use soft rejection inside the implementation for rule violations. Lag and packet loss make honest clients break rate limits now and then. Count soft rejections per player. Feed the counts into review queues instead of banning on one event.

Movement needs its own checks. The character movement component already replays client moves on the server. In UE 5.x at the time of writing, `AGameNetworkManager` also exposes settings for movement time discrepancy detection. Those settings catch clients whose clocks run fast. Read the defaults in your engine version before you rely on them. A solo developer described a more custom approach for vehicles in 2022. The developer drove the game personally to record believable movement curves. The server compared every client move against those curves. The developer also spent a month on noclip and flying cheats. [HN on server-side movement curves](https://news.ycombinator.com/item?id=32936276)

Record enough to judge disputes. The same developer saved server replays of every match for later review. A server operator for a DayZ mod community described the extreme version in 2026. Moderators watched servers almost around the clock. The team wrote custom observability software that tracked and recorded each player on the server. The operator reported that no closet cheater lasted more than a week on their servers. One exception lasted a month. Your team may not staff moderators. You can still log suspicious events with match IDs and keep server replays for a few days. [HN from a DayZ mod server operator on server-side tracking](https://news.ycombinator.com/item?id=49938139)

## Send less data

A cheat can only reveal what the client knows. A 2021 commenter with a decade of networked gameplay work made the point bluntly. If the client has enough information to draw a thing, a cheat has enough to aim at the thing. The commenter noted that culling by relevancy is an out-of-the-box feature in UE4. Default relevancy uses distance. Distance alone still sends enemies behind walls. [HN on culling and what cheats can read](https://news.ycombinator.com/item?id=28042924)

Riot described a stronger approach for Valorant, an Unreal game, on its technology blog. A 2021 commenter quoted the article in the Steam Deck thread. The article describes a fog of war system built to stop wallhacks in a tactical shooter. In Riot's design the server withholds enemy positions until an enemy is close to becoming visible. You can build a simpler version with `IsNetRelevantFor`. [HN summarizing Riot's work against wallhacks](https://news.ycombinator.com/item?id=27851165)

```cpp
bool AShooterCharacter::IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget,
                                         const FVector& SrcLocation) const
{
    if (Super::IsNetRelevantFor(RealViewer, ViewTarget, SrcLocation) == false) { return false; }
    if (IsOnSameTeamAs(ViewTarget)) { return true; }

    // Cache results per viewer for a short window. Running traces for every pair every tick is too costly.
    // Expand the test with a margin so enemies appear before they round a corner.
    return VisibilityCache.IsPotentiallyVisible(ViewTarget, this, PeekMarginCm);
}
```

The approach has real costs. Line-of-sight tests cost server CPU. An enemy that appears late feels like a pop-in bug. Sound cues and footsteps still leak positions unless you gate them too. Spectator and replay systems need full data. Start with team-only data such as health and loadout. Restrict those with `COND_OwnerOnly` or team checks. Then decide whether positions need visibility gating for your genre. A competitive shooter likely does. A co-op game does not.

## Decide on client anti-cheat

Client anti-cheat does not make cheating impossible. A former cheat developer explained what anti-cheat does achieve. Cheats require a lot of reverse engineering. Cheat authors avoid sharing knowledge. A good anti-cheat raises the initial cost of a cheat. Each update also breaks existing cheats and adds maintenance cost. The commenter described BattlEye as feeling more like writing a specific rootkit than writing a cheat. The commenter concluded that anti-cheat has value without a perfect success rate. Another commenter added the economics. If a new account costs real time or money, quick bans can push cheating to an acceptable level. A 2025 commenter called the term misleading. Modern anti-cheat is mostly about detection rather than prevention. [HN from a former cheat developer on raising costs](https://news.ycombinator.com/item?id=28635014) · [HN on ban speed and account cost](https://news.ycombinator.com/item?id=28634968) · [HN on detection rather than prevention](https://news.ycombinator.com/item?id=46138093)

Easy Anti-Cheat is the default choice for Unreal teams. Epic offers it through Epic Online Services. In 2021 Epic extended Easy Anti-Cheat to native Linux and Mac builds. The same announcement included Wine and Proton. A commenter noted that developers must opt in before Proton players can join. A 2026 commenter on Linux gaming said some anti-cheat systems, including Easy Anti-Cheat, run in user mode under Proton if the developer allows it. [HN on the Proton opt-in](https://news.ycombinator.com/item?id=28634282) · [HN on Wine and Proton support](https://news.ycombinator.com/item?id=28634318) · [HN in 2026 on user-mode anti-cheat under Proton](https://news.ycombinator.com/item?id=48130688) · [Epic Online Services docs on anti-cheat](https://dev.epicgames.com/docs/game-services/anti-cheat)

Kernel-level anti-cheat divides players. The pro side argues from experience. A 2026 commenter had installed kernel anti-cheat for decades without harm. That commenter valued matchmaking without cheaters over the theoretical risk. Another 2026 commenter pointed to Arc Raiders, an Unreal Engine game. The second commenter wrote that cheating drove its player count down to a small fraction of its peak. The same commenter also listed Titanfall, H1Z1 and The Cycle: Frontier. [HN in favor of kernel anti-cheat](https://news.ycombinator.com/item?id=50549731) · [HN on cheating and player loss in Arc Raiders](https://news.ycombinator.com/item?id=49799854)

The other side argues from security and ownership. A 2025 commenter said Valve has long avoided kernel anti-cheat in its own VAC. The commenter noted that Steam now requires developers to disclose kernel-level anti-cheat on the store page. The commenter also pointed to blue screens caused by faulty anti-cheat drivers. A 2019 commenter worried that anti-cheat with high privilege downloads a new binary payload each session. Such a channel would make a strong platform for targeted malware. [HN on Valve's stance and Steam's disclosure rule](https://news.ycombinator.com/item?id=42646266) · [HN on anti-cheat as a privileged delivery channel](https://news.ycombinator.com/item?id=19520142)

Linux makes the trade-off concrete. A 2026 commenter summarized why kernel anti-cheat fails there. Valve recommends user-space anti-cheat for Proton. Linux offers no stable binary interface for out-of-tree drivers. Riot has said Linux cannot give Vanguard enough attestation of boot state and kernel modules. Epic itself kept Fortnite off Linux even though both Unreal and Easy Anti-Cheat support Linux. [HN on why kernel anti-cheat does not reach Linux](https://news.ycombinator.com/item?id=49799854) · [HN on Fortnite staying off Linux](https://news.ycombinator.com/item?id=44033733)

Use a decision test. The following test is my synthesis.

- Co-op or PvE without ranked rewards: server validation only. Allow Proton. Anti-cheat adds support load without much benefit.
- Casual PvP: user-mode Easy Anti-Cheat with Proton enabled. Strong server statistics. Fast bans.
- Ranked competitive PvP with real stakes: user-mode or kernel-level anti-cheat, decided by your audience. State the choice on the store page. Budget for false positive appeals.
- Paid tournaments: control the hardware. No software defense beats a supervised machine.

Integrate anti-cheat early in the build pipeline. The following advice is my synthesis. Anti-cheat blocks debuggers, profilers and some overlays by design. Keep a development configuration that runs without protection. Make the protected configuration a separate CI job that packages, launches and joins a test server. Run that job on every release candidate. Anti-cheat integration bugs tend to appear only in shipping builds. A crash on launch in a protected build is a launch-day outage. Test the protected build on every hardware family you support, including Steam Deck if you allow Proton. Collect crash reports from protected builds through the same pipeline described in [debugging and crash analysis](23-debugging-and-crash-analysis.md).

Whichever path you choose, decide the Steam Deck answer early. Steam Deck players notice a broken game on launch day. An anti-cheat configuration that blocks Proton must be a deliberate decision.

## Remember that anti-cheat code is code you push to players

Old Unreal games show the downside of anti-cheat delivered by servers. A 2019 commenter found that many Unreal Tournament 1999 servers pushed DLLs to connecting clients. The game then loaded those DLLs. The DLLs supplied mods and anti-cheat services. Any server host therefore had code execution on every client that joined. A 2020 commenter listed what anti-cheat software often does. Anti-cheat downloads challenges from servers and patches them into memory. Anti-cheat scans memory and files. Some anti-cheat uploads screenshots or memory regions for analysis. Treat your anti-cheat vendor and update channel as part of your security boundary. Never let community servers push native code to clients. [HN on Unreal Tournament servers pushing DLLs](https://news.ycombinator.com/item?id=20639579) · [HN on what anti-cheat software does](https://news.ycombinator.com/item?id=22949867)

Server-controlled content creates the same risk on a smaller scale. A 2024 commenter recalled that Mordhau, an Unreal game, let server owners set a message-of-the-day URL. The game opened that URL in an embedded browser when a player connected. Players had no client-side option to disable the browser. Treat any server-supplied URL, script or asset as untrusted. Sandbox it or drop the feature. [HN on Mordhau's server-controlled browser](https://news.ycombinator.com/item?id=40831805)

## Connect players with online services

Unreal's Online Subsystem gives one interface over many platform services. The Online Subsystem reads `DefaultPlatformService` from `DefaultEngine.ini`. Gameplay code then calls sessions, identity, friends and achievements through the interface. Platform modules exist for Steam, Epic Online Services, consoles and others. A newer Online Services plugin offers a different set of interfaces. The UE 5.9 documentation labels Online Services as Beta at the time of writing. [Unreal Engine docs on the Online Subsystem](https://dev.epicgames.com/documentation/en-us/unreal-engine/online-subsystem-in-unreal-engine) · [Unreal Engine docs on Online Services](https://dev.epicgames.com/documentation/en-us/unreal-engine/online-services-in-unreal-engine)

```ini
; DefaultEngine.ini for a Steam build. A sketch; follow the Steam subsystem docs for your engine version.
[OnlineSubsystem]
DefaultPlatformService=Steam

[OnlineSubsystemSteam]
bEnabled=true
SteamDevAppId=480 ; Valve's test app ID. Replace with your own before any external build.

[/Script/Engine.GameEngine]
+NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="OnlineSubsystemSteam.SteamNetDriver",DriverClassNameFallback="OnlineSubsystemUtils.IpNetDriver")
```

[Unreal Engine docs on the Steam interface](https://dev.epicgames.com/documentation/en-us/unreal-engine/online-subsystem-steam-interface-in-unreal-engine) · [Unreal Engine docs on the EOS plugin](https://dev.epicgames.com/documentation/en-us/unreal-engine/online-subsystem-eos-plugin-in-unreal-engine)

Epic opened Epic Online Services to all developers for free in 2020. A commenter quoted the announcement at the time. The services cover friends, matchmaking, lobbies, achievements, leaderboards and accounts across seven platforms. A 2023 developer described their team's use. EOS connected peer-to-peer lobbies and provided server browsing. The developer called the service basically free for Unreal games. The developer also noted that EOS does not manage game servers. [HN quoting the EOS announcement](https://news.ycombinator.com/item?id=23173522) · [HN on using EOS for P2P lobbies](https://news.ycombinator.com/item?id=37192490)

Experience with the subsystem varies. A 2020 commenter liked Unreal's multiplayer overall. The commenter said you will likely need the Steam or Epic subsystem working to go online. A 2023 critic called writing your own online services provider painful. A 2023 commenter linked a small open-source plugin that adds a custom master server to UE4 and UE5 with a JSON backend. Pick the path by platform count. A Steam-only game can use the Steam subsystem directly. A cross-platform game benefits from EOS for cross-play identity and lobbies. Wrap either behind your own game-specific service layer. Your gameplay code should ask for "a match" rather than call the platform. [HN on getting an online subsystem working](https://news.ycombinator.com/item?id=25292108) · [HN on the pain of a custom services provider](https://news.ycombinator.com/item?id=34478831) · [HN on a custom master server plugin](https://news.ycombinator.com/item?id=34301215)

## Host dedicated servers

EOS and Steam match players. Neither runs your game servers. A 2023 developer framed the real question. Does your game need dedicated servers at all, or will peer-to-peer lobbies do? Servers are expensive to run. Co-op games often ship on listen servers with platform relay. Competitive games pay for dedicated servers. [HN on dedicated servers versus P2P lobbies](https://news.ycombinator.com/item?id=37192490)

Commenters named several hosting options over the years. A small team shipped a UE5 game on AWS GameLift. PUBG, an Unreal game, ran dedicated servers on AWS and Azure. Multiplay hosted many Unreal games, including Apex Legends. Agones runs dedicated game servers on Kubernetes. The designer of AccelByte's managed servers described the developer's ideal. Publish a build. Ask for the build to run in a region. The designer treated Docker images as the distribution format and baked them into VM images per cloud. [HN on a UE5 game on GameLift](https://news.ycombinator.com/item?id=30807940) · [HN on PUBG servers on AWS and Azure](https://news.ycombinator.com/item?id=16579894) · [HN on Multiplay hosting Unreal games](https://news.ycombinator.com/item?id=32399339) · [HN from AccelByte's managed server designer](https://news.ycombinator.com/item?id=46327250)

The game server is only one service. A developer of the UE4 game Breach described the split. The authoritative real-time simulation ran in the Unreal server. Orleans and SignalR ran matchmaking, chat, persistence, quests, purchases, support tools and friends. Keep that split in your design. The Unreal server process should be disposable. Persistence and economy belong in services with databases and audit logs. [HN on an Unreal server with an Orleans backend](https://news.ycombinator.com/item?id=20911086)

## Plan for the end of service

Online games now face regulatory pressure to keep working after shutdown. The Stop Killing Games campaign and a California bill both appeared on HN in 2026. Practitioners disagreed on cost. One commenter who ran a Chivalry server for years called Chivalry 2 just an Unreal game with a server browser. That commenter saw no reason beyond greed to block player-run servers. A game developer replied that some games they worked on needed DynamoDB, Kafka, Lambda services and third-party dependencies just for core logic. For those games a self-hosted server would be a rewrite. A 2024 commenter added the legal side. Server code often contains middleware and SDKs that cannot be redistributed. [HN on Unreal games with server browsers](https://news.ycombinator.com/item?id=48445659) · [HN from a game developer on server dependencies](https://news.ycombinator.com/item?id=48567105) · [HN on legal obstacles to releasing servers](https://news.ycombinator.com/item?id=39910109)

Epic's own older games offer a pattern. A 2022 commenter showed that the Unreal Tournament 2004 master server address lives in an ini file. Community master servers simply replaced Epic's. Epic later let the OldUnreal community maintain patches for the classic games. One commenter credited Epic with handling the discontinuation responsibly. Design your game the same way. Read every backend endpoint from config. Keep a dedicated server binary that can run without your account services. Document the server's command line. Those choices cost little at the start of a project. They cost a rewrite at the end. [HN on replaceable master server addresses](https://news.ycombinator.com/item?id=33998482) · [HN on Epic's handling of the Unreal series](https://news.ycombinator.com/item?id=48159620)

## Learn from private servers and old exploits

Private servers show what attackers can rebuild. The 2024 GUNDAM EVOLUTION private server project began with packet captures. A commenter noted that the shutdown notice gave the author time to capture traffic. Another commenter found that the shipped client contained the entire server. If the client contains your server, a private server costs very little. If your rules live only on your backend, a private server must guess them. A 2024 commenter who had worked near WoW private servers asked how such projects could recover server-side data such as probability tables. The commenter believed those servers relied on leaked server software instead of packet captures. [HN on capturing packets before shutdown](https://news.ycombinator.com/item?id=40048869) · [HN on the server inside the client](https://news.ycombinator.com/item?id=40057318) · [HN on guessing server-side data](https://news.ycombinator.com/item?id=40050204)

Identity bans decay once a game is abandoned. A 2024 Unreal Tournament 2004 server admin explained that UT2004 bans by player GUID. The GUID is a hash of the CD key. Key generators for the abandoned game made GUID bans useless. Admins fell back on IP bans, VPN subnet blocking and fingerprinting of folder structures. Tie bans to platform accounts with real acquisition cost. Steam and console accounts serve that purpose well. Expect even those bans to weaken if the game becomes free. [HN on UT2004 GUID bans and key generators](https://news.ycombinator.com/item?id=41862807)

## Harden the server process and protocol

Assume players will read your protocol. A 2024 commenter put the point simply. If a game is popular enough, players will reverse engineer the client and server communication. Design every message as if the format were public. Security through an obscure packet layout lasts until the first motivated player opens a packet capture. [HN on players reverse engineering game protocols](https://news.ycombinator.com/item?id=40048473)

The following practices are my synthesis for Unreal dedicated servers.

- Run the server process as an unprivileged user in a container or VM. A crash exploit in a parser should not reach the host.
- Keep admin commands off the game port. Put remote administration behind your own authenticated service. Never ship a default admin password in `Game.ini`.
- Cap the rate of connection attempts and RPCs per connection. Log and drop connections that exceed the cap.
- Reject clients whose build version does not match the server. Mismatched builds produce confusing desyncs and hide modified clients.
- Rebuild and redeploy servers for every engine security fix. Track the engine version of each fleet in your deployment records.
- Store server logs centrally with match IDs. Logs are your evidence when a ban is appealed.

## Exercise: respond to a cheating outbreak

Run this exercise as a tabletop session before launch. The scenario is invented. The steps reflect the practices in this chapter.

A week after launch, players report a speed hack in ranked matches. Clips show characters crossing the map twice as fast as normal. Forum posts link to a paid cheat. Support tickets triple overnight.

First, confirm the class of cheat. A speed hack lies to the server about time or position. Server-side defenses can stop a speed hack. Pull server logs for the reported matches. Check correction counts and movement time discrepancy events for the accused players. If the server corrected them constantly, the cheat only looks fast on the cheater's own screen. If the server accepted the movement, the server has a validation gap.

Second, close the gap on the server. Tighten the time discrepancy settings or add a speed check on the server for the movement mode involved. Ship the server change without a client patch. A server deploy reaches every match within hours. A client patch needs platform certification on consoles.

Third, find the affected players. Query the logs for the same pattern across all matches since launch. Flag accounts for review rather than banning automatically. Honest players on bad connections produce some of the same signals. Review a sample by hand before you set a ban threshold.

Fourth, ban in a wave. A wave denies the cheat seller quick feedback on what triggered detection. Announce the wave after it lands. Restore ranked points to the opponents of banned players where your systems allow.

Fifth, write the postmortem. Record which validation was missing and why review missed the gap. Add an automated test that replays a recorded cheating session against the server. The test should fail if the gap reopens. The [automated testing chapter](22-automated-testing.md) covers server tests.

## Know what pak encryption protects

Unreal packs cooked content into pak files or IoStore containers. In UE 5.x at the time of writing, the project's crypto settings can encrypt pak indexes and assets with an AES key. The settings can also sign paks to detect tampering. The key must ship inside the game for the game to read its own data. Anyone determined can find the key. Treat encryption as a speed bump, not a lock. [Unreal Engine docs on packaging your project](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project)

The corpus confirms the speed bump. A 2026 commenter pointed readers to FModel for exploring Unreal game files. A 2025 commenter ported code from the open-source CUE4Parse library. A 2026 commenter criticized a 3D site for promoting a video titled "Ripping Encrypted Unreal Engine Models". The tooling is public and mature. Your art will be extracted if anyone cares about it. [HN pointing to FModel](https://news.ycombinator.com/item?id=49547846) · [HN on porting CUE4Parse code](https://news.ycombinator.com/item?id=44462657) · [HN on tutorials for ripping encrypted Unreal models](https://news.ycombinator.com/item?id=50258584)

Pak structure also helps modders. A developer of an Unreal game wrote in 2024 that the common pak format lets mods replace references instead of overwriting files. Community tools now let modders build mods in Blueprint. The developer still advised shipping an official mod kit. Decide what you want to protect. Encrypt to slow down leaks of unreleased content in early patches. Sign paks to detect tampering in competitive modes. Rely on licenses and takedowns for theft. Embrace mods where your design allows them. The [patching, DLC and mod support chapter](19-patching-dlc-and-mod-support.md) covers mod kits. [HN from an Unreal game developer on pak files and modding](https://news.ycombinator.com/item?id=40048159)

## Treat save games as user input

`USaveGame` objects serialize to `.sav` files through `UGameplayStatics`. A 2026 commenter recovering lost saves noted that Unreal save files begin with the magic value `GVAS`. Players recognize that format. Editors for the format exist. [HN on the GVAS save header](https://news.ycombinator.com/item?id=47969731) · [Unreal Engine docs on saving and loading](https://dev.epicgames.com/documentation/en-us/unreal-engine/saving-and-loading-your-game-in-unreal-engine)

Decide per mode. In a single-player game, players own their saves. Let them edit saves. Tampering harms nobody else. In a game with shared progression, ranked rewards or a real-money economy, the server owns progression. Never load inventory, currency or unlocks from a client file into an online session. A checksum or HMAC on a local save detects casual edits. The key still ships in the client. Use such checks for corruption detection and to deter achievement farming. Do not use them as security.

Co-op games sit in between. A host's save often seeds a listen server session. A modified host save can then hand every guest items. Mark items that came from a modified or unverified save. Keep those items out of any mode with shared stakes. Players accept that rule when you explain it in the UI.

## Meet privacy obligations

Games collect personal data. Account IDs, IP addresses, voice, chat, device identifiers and anti-cheat telemetry all qualify in many jurisdictions. The following advice is a starting point, not legal advice. Involve counsel before launch.

Children's privacy carries the largest penalties. In December 2022 Epic agreed to pay $520 million to resolve FTC allegations about Fortnite. Part of the settlement concerned children's privacy. A commenter quoted the complaint. Real-time voice and text chat for children and teens were on by default. Another commenter explained that the law requires parental consent before recording the voice of a child under 13. A parent noted that voice chat kept turning itself back on at startup. One commenter recommended age gating as the safe road. The commenter pointed out that "directed to children" is a fuzzy test. [HN on default voice chat in the FTC case](https://news.ycombinator.com/item?id=34052383) · [HN on parental consent for voice](https://news.ycombinator.com/item?id=34053234) · [HN on voice chat turning back on](https://news.ycombinator.com/item?id=34054754) · [HN recommending age gating](https://news.ycombinator.com/item?id=34054803)

Build the following into your online layer from the start. This list is my synthesis.

- Ask for age before account creation. Store the answer. Apply child defaults when the age is under the threshold in the player's region.
- Ship voice and text chat off by default for minors. Make the chat settings persist across restarts.
- Collect telemetry for a stated purpose. Drop fields nobody uses. Set retention periods.
- Document what your anti-cheat collects. A 2025 commenter described anti-cheat that collects serial numbers of GPUs, monitors, RAM and peripherals for hardware bans. Players and regulators will ask about such collection.
- Support data export and deletion requests through the same services that store progression.
- Disclose kernel-level anti-cheat on the Steam store page if you use it.

[HN on hardware serial collection by anti-cheat](https://news.ycombinator.com/item?id=44934908)

## Review checklist

- The threat model lists cheats by type and names the defense for each.
- Every `Server` RPC accepts intents only. `_Validate` rejects impossible values. Soft rejections are counted per player.
- Movement checks and time discrepancy settings are reviewed for the engine version.
- Relevancy limits enemy data. Team-only state uses owner or team conditions.
- The anti-cheat decision is written down with the Proton and Steam Deck answer.
- No community server can push native code or unsandboxed web content to clients.
- Gameplay code calls a game service layer, not a platform subsystem directly.
- Backend endpoints come from config. A dedicated server can run without account services.
- Server-only rules and data are absent from the client build.
- Pak encryption and signing match a stated goal. Nobody treats encryption as theft protection.
- Online progression never loads from client save files.
- Age gating, chat defaults, telemetry retention and anti-cheat data collection are documented and reviewed.
