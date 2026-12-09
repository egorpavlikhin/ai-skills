# Networking and replication

[Back to the guide](index.md)

Unreal ships a complete client and server networking layer. Few engines on the market offer as much. The same layer draws some of the harshest criticism in the Hacker News corpus. Some practitioners call Unreal's netcode rock solid. Others say the defaults rubberband worse than engines from the 1990s. Both groups describe real experiences. The difference usually comes down to genre, player count and how much of the default movement and timing code a team kept. This chapter explains the model, the tools Epic ships and the places where teams replace the defaults. It ends with a test plan and a review checklist. Security and anti-cheat get their own treatment in [online services, security and anti-cheat](21-online-services-security-and-anti-cheat.md).

## Know where the model came from

Tim Sweeney described Unreal's networking architecture in a document last updated in July 1999. A 2011 thread about that document is still worth reading. One commenter said the description remained accurate for Gears of War, Borderlands and most Unreal games released since 1999. Another commenter linked the UE3 successors of the document on replication of state, functions and content. A third commenter learned to program by making Unreal Tournament mods. That commenter called the replication model one of the best they had seen. Someone else in the thread pointed readers to the Quake 3 network architecture as the companion read. [HN on the 1999 document still describing the engine](https://news.ycombinator.com/item?id=2084625) · [HN listing the maintained UE3 networking pages](https://news.ycombinator.com/item?id=2085262) · [HN from a former Unreal Tournament modder](https://news.ycombinator.com/item?id=2085067) · [HN on the Quake 3 architecture as a companion](https://news.ycombinator.com/item?id=2085126)

The heritage still shows in the code. A developer of a single-player game built on an early Unreal version remembered UnrealScript full of branches that did one thing in single player and another in multiplayer. A second commenter said Epic used the same pattern to fit the engine onto the PS2 and the original Xbox. A 2025 article measured the memory that networking fields add to every `AActor`. A developer of ABZÛ replied that the ABZÛ team ripped multiplayer support out of `AActor` and `UPrimitiveComponent` for that game. The change saved memory and removed hidden reads and writes. [HN on multiplayer branches in UnrealScript](https://news.ycombinator.com/item?id=43621436) · [HN on stripping networking for older consoles](https://news.ycombinator.com/item?id=43624054) · [HN from an ABZÛ developer on removing multiplayer from AActor](https://news.ycombinator.com/item?id=43618250)

The heritage also explains the criticism. One recurring critic wrote that the 1999 design treats clients as places where state eventually becomes roughly right. The critic contrasted that design with Quake-family engines that replicate frame-aligned entity snapshots. The critic also blamed the variable timestep for making frame-exact rewind hard. Other practitioners pushed back. A 2023 commenter found UE4 netcode decent out of the box for rooms of up to 16 players with the whole scene loaded. A 2022 commenter called the replication system excellent and rare among public engines. In 2026 a commenter called Unreal's netcode rock solid. That commenter contrasted Unreal with Doom: The Dark Ages. The commenter said the newer Doom has no netcode at all. [HN calling the default architecture unreliable by design](https://news.ycombinator.com/item?id=32859085) · [HN on decent netcode for small rooms](https://news.ycombinator.com/item?id=34912202) · [HN calling the replication system excellent](https://news.ycombinator.com/item?id=33952494) · [HN in 2026 on rock solid netcode](https://news.ycombinator.com/item?id=48828212)

Read the disagreement as a decision test rather than a verdict. Unreal's model fits games where the server owns state and clients smooth over the gaps. Co-op games, third-person action games, survival games and most shooters with modest player counts fit well. The model fits poorly when the game needs a deterministic simulation that every peer steps in lockstep. Fighting games with rollback and large real-time strategy games fall in that group. Frost Giant built Stormgate on UE5 and wrote its own simulation and rollback netcode. Commenters described the engine's role there as rendering, audio and UI. [HN on Stormgate's custom netcode inside UE5](https://news.ycombinator.com/item?id=34912302) · [HN on why studios replace the networking layer](https://news.ycombinator.com/item?id=34481427)

## The server owns the truth

Every networked Unreal game runs in one of four net modes. `NM_Standalone` has no networking. `NM_DedicatedServer` runs the game with no local player. `NM_ListenServer` runs a server inside a player's game. `NM_Client` connects to a server. Query the mode with `GetNetMode()` on any actor or world. Call `GetNetMode()` sparingly. Code that branches on net mode spreads quickly and hides bugs.

Each replicated actor also has a role on each machine. The server copy usually has `ROLE_Authority`. The client copy of the locally controlled pawn has `ROLE_AutonomousProxy`. Every other client copy has `ROLE_SimulatedProxy`. Gameplay code asks `HasAuthority()` before it changes state that matters. A client may change cosmetic state on its own copy. The server overwrites everything else on the next update.

Ownership decides who may call what. Each `APlayerController` owns its connection. Actors owned by that controller, directly or through a chain of owners, belong to that connection. A client can only send server RPCs through actors it owns. Set the owner when you spawn an actor for a player. Forgetting the owner is the most common cause of a server RPC that silently never runs.

The gameplay framework already splits state by who needs it. `AGameModeBase` exists only on the server. `AGameStateBase` replicates to everyone. `APlayerState` carries per-player data that every client may see. The [gameplay framework chapter](03-actors-components-and-the-gameplay-framework.md) covers those classes in detail. Put rules in the game mode. Put state that clients must display in the game state or player state. A designer who puts scoring logic in a widget has written a single-player game.

One commenter offered a useful mental model from the commenter's own engine work. That commenter argued for one codebase with shared, client and server paths gated by conditions. The commenter described Unreal's ownership and roles as the same idea expressed in a more confusing way. A newcomer can use that translation directly. Roles and ownership are the conditions. The engine evaluates them for you. [HN on one codebase with split execution](https://news.ycombinator.com/item?id=32858561)

[Unreal Engine docs on networking and multiplayer](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-and-multiplayer-in-unreal-engine)

## Replicate state with properties

Properties carry state. The server sends a property to clients when the value changes. A late joiner receives the current value when the actor first becomes relevant. Mark a property with `Replicated` or `ReplicatedUsing`. Register it in `GetLifetimeReplicatedProps`. The second specifier names a RepNotify function that runs on clients after a new value arrives.

```cpp
// DoorActor.h
UCLASS()
class ADoorActor : public AActor
{
    GENERATED_BODY()
public:
    ADoorActor();
    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

    // Server only. Called by an interaction component after validation.
    void SetOpen(bool bNewOpen);

protected:
    UPROPERTY(ReplicatedUsing = OnRep_IsOpen)
    bool bIsOpen = false;

    UFUNCTION()
    void OnRep_IsOpen();

    UFUNCTION(NetMulticast, Unreliable)
    void Multicast_PlayOpenEffects();

    void ApplyDoorPose(bool bAnimate);
};

// DoorActor.cpp
#include "Net/UnrealNetwork.h"

ADoorActor::ADoorActor()
{
    bReplicates = true;
    SetNetUpdateFrequency(2.f); // A door rarely changes. Check the setter name for your engine version.
}

void ADoorActor::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME(ADoorActor, bIsOpen);
}

void ADoorActor::SetOpen(bool bNewOpen)
{
    check(HasAuthority());
    if (bIsOpen == bNewOpen) { return; }
    bIsOpen = bNewOpen;
    OnRep_IsOpen();              // C++ RepNotifies do not fire on the server by themselves.
    Multicast_PlayOpenEffects(); // Only clients that can see the door right now get the effect.
}

void ADoorActor::OnRep_IsOpen()
{
    ApplyDoorPose(/*bAnimate=*/false); // Late joiners snap to the final pose.
}
```

The door is a good teaching example. A 2021 commenter explained the pattern after a video about why doors are hard in games. The server sends a multicast for the opening animation. Only clients inside the door's relevancy radius receive the multicast. Each of those clients plays the animation once. The server then sets the replicated state to open. A player who walks up later sees an open door without the animation. The multicast carries the moment. The property carries the truth. [HN on doors, multicast and replicated state](https://news.ycombinator.com/item?id=28436763)

Two rules fall out of that example. First, never rely on an RPC for state a late joiner needs. Second, make every RepNotify idempotent. The engine may skip intermediate values. A client that missed three changes sees only the last one. Write the OnRep handler to converge on the current value rather than replay a transition.

Conditions trim traffic. `COND_OwnerOnly` sends ammo counts only to the owner. `COND_SkipOwner` sends a value to everyone except the owner. That condition suits state the owner already predicts locally. `COND_InitialOnly` sends a value once when the actor appears. Use the `DOREPLIFETIME_CONDITION` macro to apply a condition. [Unreal Engine docs on replicating actor properties](https://dev.epicgames.com/documentation/en-us/unreal-engine/replicate-actor-properties-in-unreal-engine)

## Use RPCs for events and requests

A remote procedure call runs a function on another machine. `Server` functions run on the server when a client calls them on an actor the client owns. `Client` functions run on the owning client. `NetMulticast` functions run on the server and on every client where the actor is relevant. RPCs cannot return values. Design them as one-way messages.

Epic's documentation states the reliability rules plainly. RPCs are unreliable by default. An unreliable RPC is dropped if its packet is lost. A reliable RPC is resent until acknowledged. Later reliable RPCs on the same actor wait behind it. Treat that last rule as a latency hazard. A reliable RPC fired every frame can queue behind a lost packet. In practice an overflowing reliable buffer disconnects the client. Reserve `Reliable` for rare events whose loss would break the game. Firing a weapon every frame does not qualify. Equipping an item does. [Unreal Engine docs on remote procedure calls](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-procedure-calls-in-unreal-engine)

Treat every server RPC as untrusted input. The 2011 thread includes a sharp early example. The original Unreal Tournament shipped a map cycle function marked as callable from the client. Any player could switch maps on any server. The commenter noted how easy the replication syntax made that mistake. The modern equivalent is a `Server` function that accepts a damage amount or an item ID without checks. Add `WithValidation` and reject impossible arguments. Then check game rules in the implementation. The [security chapter](21-online-services-security-and-anti-cheat.md) expands on validation. [HN on the Unreal Tournament map cycle exploit](https://news.ycombinator.com/item?id=2085067)

## Control what each client receives

The server does not send every actor to every client. Relevancy decides whether a client hears about an actor at all. By default an actor is relevant within `NetCullDistanceSquared` of the viewer. `bAlwaysRelevant` overrides distance. `bOnlyRelevantToOwner` restricts an actor to its owner. Override `IsNetRelevantFor` for custom rules such as team visibility. [Unreal Engine docs on actor relevancy](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-relevancy-in-unreal-engine)

Priority decides the order of updates when bandwidth runs short. `NetPriority` scales an actor's share. The engine also raises the priority of actors that have waited longer. `NetUpdateFrequency` caps how often the server even considers an actor. A pickup that never moves does not need 100 checks per second.

Dormancy removes quiet actors from consideration entirely. Epic's documentation lists the states. `DORM_DormantAll` stops replication until you wake the actor. `DORM_Initial` suits actors placed in the map. Call `FlushNetDormancy` or `ForceNetUpdate` before you change a replicated property on a dormant actor. Forgetting the flush produces a classic bug. The server changes a value. No client ever sees the change. [Unreal Engine docs on actor network dormancy](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-network-dormancy-in-unreal-engine)

Relevancy has a security side. A 2021 commenter with a decade of networked gameplay work pointed out that culling is an out-of-the-box feature in UE4. The commenter added that any position the server sends to a client is a position a cheat can read. Tight relevancy is your first defense against wallhacks. The [security chapter](21-online-services-security-and-anti-cheat.md) covers line-of-sight relevancy. [HN on culling and what cheats can read](https://news.ycombinator.com/item?id=28042924)

## Scale with the replication graph and Iris

The default replication driver walks every replicated actor for every connection each net tick. That cost grows with actors times connections. A 100-player match with thousands of actors cannot afford the walk. Epic built the replication graph for that scale. A replication graph sorts actors into nodes such as a spatial grid, an always-relevant list and per-connection lists. The server then gathers candidates from a few nodes instead of the whole world. [Unreal Engine docs on the replication graph](https://dev.epicgames.com/documentation/en-us/unreal-engine/replication-graph-in-unreal-engine)

The replication graph has costs. You write a graph class for your game. Every new actor class needs a routing decision. The documentation warns that the graph does not work in splitscreen games. A 2022 commenter raised the same limitation with some heat. Another commenter found UnrealNet slow even with band-aids like the replication graph. Plan the graph when actor counts or player counts demand it. Do not adopt it on day one of a four-player co-op game. [HN on the splitscreen limitation](https://news.ycombinator.com/item?id=32861132) · [HN on the replication graph as a band-aid](https://news.ycombinator.com/item?id=32858922)

Iris is Epic's newer replication system. Iris is opt-in. The UE 5.9 documentation still labels it Experimental at the time of writing. A 2023 commenter called Iris a major improvement on UE4 replication. In the same comment the commenter complained that design choices made custom network serializers much harder to write. Treat Iris as a branch experiment until the release notes for your engine version call it production ready. Measure server CPU and bandwidth on your own content before you switch. [Unreal Engine docs on the Iris replication system](https://dev.epicgames.com/documentation/en-us/unreal-engine/iris-replication-system-in-unreal-engine) · [HN on Iris and custom serializers](https://news.ycombinator.com/item?id=36404697)

Actor count matters before either system. A commenter in the 2025 memory thread called actors bloated single-inheritance god classes. Another said that spawning more than a handful of heavy actors per frame causes hitches. That commenter recalled that Epic's Robo Recall team switched projectile bullets to pools for that reason. Replicated projectiles multiply the problem. Prefer one replicated actor that manages many lightweight items over many replicated actors. [HN on actor size](https://news.ycombinator.com/item?id=43618116) · [HN on spawn hitches and pooling](https://news.ycombinator.com/item?id=43618115)

## Understand character movement prediction

`UCharacterMovementComponent` is the most important networking code in the engine. The owning client simulates its own movement immediately. It saves each move with a timestamp. It sends compressed moves to the server. The server replays the moves with its own simulation. When results diverge beyond a tolerance, the server sends a correction. The client snaps to the corrected state and replays its unacknowledged moves on top. Simulated proxies on other clients receive replicated movement and smooth between updates. [Unreal Engine docs on networked movement in the character movement component](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine)

The component is large and hard to read. A 2024 commenter used it as an example of game code as messy as enterprise software. The commenter mentioned headers thousands of lines long. A 2026 commenter said some parts of the component are hard-coded and impossible to modify. The same commenter still advised customizing the component over writing movement from scratch. The commenter described a typical custom movement change as doable after a short tutorial. [HN on the complexity of CharacterMovementComponent](https://news.ycombinator.com/item?id=41785573) · [HN in 2026 on customizing CMC or Mover](https://news.ycombinator.com/item?id=48828679)

The component is also efficient. A developer who shipped a game with networked vehicles replaced it with a marketplace plugin for better interpolation. The developer noted that the plugin used more bandwidth than Unreal's movement replication. The developer called Unreal's movement replication very lean. That lean encoding explains why so many teams keep the component and extend it. [HN on lean movement replication](https://news.ycombinator.com/item?id=34483780)

Extend the component through its saved move. A custom ability such as sprint needs three parts. The client stores the input in the saved move. The compressed flags carry the input to the server. Both sides apply the same speed rule. Skipping any part produces corrections that feel like rubber banding.

```cpp
// A sketch of the classic pattern. Check signatures against your engine version.
class FSavedMove_MyCharacter : public FSavedMove_Character
{
public:
    uint8 bWantsToSprint : 1;

    virtual void Clear() override { FSavedMove_Character::Clear(); bWantsToSprint = 0; }

    virtual uint8 GetCompressedFlags() const override
    {
        uint8 Flags = FSavedMove_Character::GetCompressedFlags();
        if (bWantsToSprint) { Flags |= FLAG_Custom_0; }
        return Flags;
    }

    virtual bool CanCombineWith(const FSavedMovePtr& NewMove, ACharacter* Character, float MaxDelta) const override
    {
        if (bWantsToSprint != static_cast<FSavedMove_MyCharacter*>(NewMove.Get())->bWantsToSprint) { return false; }
        return FSavedMove_Character::CanCombineWith(NewMove, Character, MaxDelta);
    }

    virtual void SetMoveFor(ACharacter* Character, float InDeltaTime, FVector const& NewAccel,
                            FNetworkPredictionData_Client_Character& ClientData) override;
    virtual void PrepMoveFor(ACharacter* Character) override;
};

void UMyCharacterMovement::UpdateFromCompressedFlags(uint8 Flags)
{
    Super::UpdateFromCompressedFlags(Flags);
    bWantsToSprint = (Flags & FSavedMove_Character::FLAG_Custom_0) != 0; // Server reads the input.
}

float UMyCharacterMovement::GetMaxSpeed() const
{
    const float Base = Super::GetMaxSpeed();
    return (bWantsToSprint && IsMovingOnGround()) ? Base * SprintMultiplier : Base; // Same rule on both sides.
}
```

Never replicate the sprint flag as a property for this purpose. A property arrives after the server already simulated the move without it. The server then corrects the client every time the player starts sprinting.

Epic's next movement system is Mover. The UE 5.9 documentation labels Mover Experimental. The documentation says Epic intends Mover to eventually replace the character movement component. It also says Epic will support the old component for the foreseeable future. Start new movement prototypes on Mover only if you can absorb API changes. Ship on the character movement component if your date is fixed. [Unreal Engine docs on Mover](https://dev.epicgames.com/documentation/en-us/unreal-engine/mover-in-unreal-engine)

Movement feel deserves its own review. A 2023 commenter who once shipped on the Quake 2 codebase argued that many shooters inherit Unreal's default friction. The commenter described it as sticky compared with Quake-derived movement. The commenter linked an open-source project that ports Quake and Source style movement into the Unreal component. The point is not that one feel is correct. The default feel is a design choice your team inherits unless someone changes it on purpose. [HN on inherited movement feel](https://news.ycombinator.com/item?id=35728159)

## Predict more than movement

Client-side prediction applies to any action whose result the player sees immediately. The client runs the action locally. The server runs it again with authority. The client reconciles when the answers differ. A 2020 commenter described the visible cost of reconciliation. Positions lurch. A player can die "out of nowhere". Interpolation hides small position errors over a few frames. Larger errors must snap. [HN on reconciliation lurch](https://news.ycombinator.com/item?id=25594362)

A solo developer described a complete hybrid design in 2022. The developer built a vehicle combat game on a fork of UE 4.20 with substepped physics. Basic vehicle movement used non-deterministic physics with deterministic overrides. Special moves and weapons were deterministic and client predicted. Clients predicted hits. The server authorized them. Other players' vehicles moved by projective velocity blending. The server checked each client move against believable movement curves. It also recorded replays of every match for later review. The developer admitted that true networked physics would need a fixed timestep and a rewind system. The developer had a pull request for that work waiting. [HN on a hybrid prediction design for vehicles](https://news.ycombinator.com/item?id=32936276)

That design shows a sound pattern. Predict deterministic actions fully. Blend non-deterministic physics toward server state. Let the server decide outcomes that affect score. Record enough data to audit disputes later. The Gameplay Ability System offers prediction keys for abilities. Its rules are beyond this chapter. The principle is the same.

Rollback needs more than prediction. A critic who studied adding rollback to Unreal described the obstacles in 2023. The main loop uses a variable frame rate. The replication system favors RPCs over explicit payload structures. Default actor movement ties into both. The critic concluded that rollback requires replacing actor movement and engine timing. Without consistent frame times each client rolls back across a different timeline. Treat the critic's account as the cost estimate for rollback on Unreal. Most teams should not pay that cost. Teams building fighting games or lockstep strategy games should budget for rollback from the first week. [HN on the obstacles to rollback in Unreal](https://news.ycombinator.com/item?id=34483120)

A game developer of ten years summarized the genre split in the same thread. Fighting games use rollback. StarCraft uses delay-based deterministic lockstep. Shooters typically use server-authoritative state sync with client-side prediction. Some cheap co-op games trust the client entirely. Pick the model from that list before you pick the engine features. [HN on networking models by genre](https://news.ycombinator.com/item?id=34482234)

## Compensate for lag on the server

Lag compensation answers one question. Did the shot hit what the shooter saw? The shooter's screen shows other players slightly in the past. The server must judge the shot against that past. Unreal does not ship a general hitscan lag compensation system. A 2022 commenter listed bullet and projectile latency correction as work Unreal still leaves to the team. A 2020 commenter recalled that older Unreal Tournament titles predicted movement but left shooting latency visible. The commenter preferred Quake 3 mods where hitscan weapons hit what the player saw. [HN on latency correction left to the team](https://news.ycombinator.com/item?id=31066950) · [HN on prediction history in Unreal Tournament](https://news.ycombinator.com/item?id=22459286)

The standard design rewinds hitboxes. The server keeps a short history of each character's hitbox transforms. A client fire request carries a timestamp in server time. The server rewinds candidate targets to that time, runs the trace and restores them.

```cpp
// Server-side history for rewinding hitboxes. A sketch, not a drop-in component.
USTRUCT()
struct FHitboxFrame
{
    GENERATED_BODY()
    double ServerTime = 0.0;
    TArray<FTransform> BoxTransforms; // One per hitbox, in a fixed order.
};

UCLASS(ClassGroup=(Net), meta=(BlueprintSpawnableComponent))
class ULagCompHistory : public UActorComponent
{
    GENERATED_BODY()
public:
    // Record after movement each server tick.
    void Record(double ServerTime);
    // Interpolate between the two frames around RequestedTime. Clamp to MaxRewindSeconds.
    bool Sample(double RequestedTime, TArray<FTransform>& OutBoxes) const;

    UPROPERTY(EditDefaultsOnly)
    float MaxRewindSeconds = 0.2f; // Cap rewind. A high-ping shooter must not hit players already behind cover for long.

private:
    TArray<FHitboxFrame> Frames; // Ring buffer in a real implementation.
};
```

Cap the rewind window. A long window rewards high ping. Players behind cover then die well after they reached safety. A 2025 commenter described the trade-off from the other direction. The commenter argued that strict server-side checks multiply peeker's advantage and roll back fast flicks. Lag compensation is a fairness policy. Decide the policy with designers and write the cap into the design document. [HN on peeker's advantage under strict server checks](https://news.ycombinator.com/item?id=44934904)

Big Unreal shooters wrote their own versions. A 2022 commenter claimed that Fortnite and Valorant do not use the default multiplayer networking code for movement, input and lag compensation. The commenter described Valorant's patches to the engine as a hack job forced by inconsistent frame timing. The commenter is a strong critic of Unreal's netcode. Nothing in the corpus confirms the commenter's account from Riot's side. The commenter's broader claim is still plausible. Competitive shooters customize the engine where hit registration meets timing. [HN on Fortnite and Valorant customizing the netcode](https://news.ycombinator.com/item?id=33692736) · [HN on Valorant's engine patches](https://news.ycombinator.com/item?id=33617859)

## Choose dedicated or listen servers

A listen server runs inside one player's game. Hosting costs nothing. The host has zero latency and full authority. The host can also cheat or quit. Listen servers suit co-op and private matches among friends. A dedicated server runs headless on hardware you control. Dedicated servers cost money and operations work. They remove the host advantage. Competitive games need them.

A dedicated server build needs a server target. In UE 5.x at the time of writing, dedicated server targets require a source build of the engine. Add a target file next to your game target.

```csharp
// Source/MyGameServer.Target.cs
using UnrealBuildTool;

public class MyGameServerTarget : TargetRules
{
    public MyGameServerTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Server;
        DefaultBuildSettings = BuildSettingsVersion.Latest;
        IncludeOrderVersion = EngineIncludeOrderVersion.Latest;
        ExtraModuleNames.Add("MyGame");
    }
}
```

Epic's dedicated server guide walks through building the Lyra sample this way. The guide notes that a dedicated server listens on port 7777 by default. See [source builds and engine forks](15-source-builds-and-engine-forks.md) for the build setup and [packaging, cooking and platforms](18-packaging-cooking-and-platforms.md) for cooking the server. [Unreal Engine docs on setting up dedicated servers](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-dedicated-servers-in-unreal-engine)

Decide what server code your client ships. A 2024 thread covered a private server for GUNDAM EVOLUTION after the game shut down. A commenter guessed that engines implement single player as a local server. Another replied that the shipped client contained the entire server, down to binding a UDP port. The submitter's original title made the point bluntly. Server code in the client invites private servers. Gate server-only logic with `WITH_SERVER_CODE` or the `UE_SERVER` define where the code matters. Keep economy and progression rules in services the client never contains. [HN on the full server inside the client](https://news.ycombinator.com/item?id=40057318) · [HN on the original title of the private server story](https://news.ycombinator.com/item?id=40056450)

Decide early whether the game is multiplayer at all. A commenter in the 2025 memory thread warned that adding multiplayer later is very hard. Synchronization and prediction are much easier when the game starts as multiplayer with a local server. The ABZÛ team made the opposite choice for a single-player game. Both choices are sound. The unsound choice is to defer the question. [HN on adding multiplayer late](https://news.ycombinator.com/item?id=43624912)

## Set a bandwidth budget

Write the budget down before content arrives. The following worksheet is my own synthesis, not a reported practice. Start from the worst connection you promise to support. Pick a server send rate per client. Divide by the net update rate to get bytes per update. Subtract packet headers. Allocate the remainder by system.

| Item | Example value |
|---|---|
| Promised minimum downstream per client | 64 KB/s |
| Server net tick rate | 30 Hz |
| Bytes per client per tick | about 2,100 |
| Movement for 20 nearby characters | 20 × 40 bytes = 800 |
| Projectiles and effects | 400 |
| Inventory, abilities and UI state | 300 |
| Headroom for spikes and reliable resends | 600 |

The numbers above are illustrative. Measure your own. Networking Insights in Unreal Insights shows bytes per actor class, per property and per RPC. Capture a trace from a busy match on the server. Sort by bytes. The top five entries usually explain most of the budget. [Unreal Engine docs on Networking Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-insights-in-unreal-engine)

Per-connection limits live in config. Property names have shifted across versions. Verify them in the base engine config for your release.

```ini
; DefaultEngine.ini. Check names and defaults against BaseEngine.ini for your engine version.
[/Script/Engine.Player]
ConfiguredInternetSpeed=64000
ConfiguredLanSpeed=64000

[/Script/OnlineSubsystemUtils.IpNetDriver]
NetServerMaxTickRate=30
MaxClientRate=64000
MaxInternetClientRate=64000
```

Shrink the data before you raise the limits. Use quantized types such as `FVector_NetQuantize` for positions that do not need full precision. Replicate an enum instead of a string. Move rarely changing actors to dormancy. Raise `NetUpdateFrequency` only for actors that players watch closely. The [profiling chapter](11-profiling-with-unreal-insights.md) covers trace capture in general.

## Test on a bad network every day

Play In Editor can launch several clients as a listen server or against a dedicated server. The editor and a listen server count as players. A dedicated server does not. Run separate processes when you need realistic timing. [Unreal Engine docs on testing multiplayer](https://dev.epicgames.com/documentation/en-us/unreal-engine/testing-multiplayer-in-unreal-engine)

Network emulation makes the test honest. Unreal can add latency and packet loss on outgoing packets. Settings can come from the command line, from `DefaultEngine.ini` or from the console with the `NetEmulation.` prefix. A critic of Unreal's defaults issued a fair challenge in 2022. Build a multiplayer game, turn on fake lag and compare the feel with older games. Accept the challenge as a test. [Unreal Engine docs on network emulation](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-network-emulation-in-unreal-engine) · [HN on testing with fake lag](https://news.ycombinator.com/item?id=33617859)

```text
; Console commands during a PIE session. Apply on the server and on each client.
NetEmulation.PktLagMin 60
NetEmulation.PktLagMax 120
NetEmulation.PktLoss 2
NetEmulation.Off
```

Build a standard set of network profiles and name them. A "good home" profile might use 30 ms and no loss. A "bad mobile" profile might use 150 to 250 ms with 3 percent loss. Run every gameplay review on the bad profile at least once. Automate a soak test with bots on a dedicated server. Record server tick time, bandwidth per client and correction counts per minute. A rising correction count is a movement bug. The [automated testing chapter](22-automated-testing.md) covers running these sessions in CI.

## Worked design: a replicated inventory

An inventory shows most of the rules in one feature. The following design is my own synthesis. A 2025 Ask HN post described an open-source Unreal inventory with grid support, multiplayer, predictive moves and item locking. The author called the work challenging. The author also said it became less fun as the work went on. Plan for the same effort. [HN on building a predictive multiplayer inventory](https://news.ycombinator.com/item?id=44425789)

Put the inventory in a component on the player state or the pawn. Store items in a `TArray` of structs inside a `FFastArraySerializer`. A fast array sends only changed entries. The engine then calls per-item add, change and remove callbacks on clients. Replicate the array with `COND_OwnerOnly`. Other players rarely need to see a full backpack. Replicate the equipped weapon separately to everyone.

Clients send requests, never results. A move request names a source slot, a target slot and the item's server-assigned ID. The server checks that the item exists in the source slot. It checks capacity and rules. It then applies the move and lets replication update the client. The client can predict the move in its UI for responsiveness. Keep a pending flag on the predicted slots. Clear the flag when the server's version arrives. Roll the UI back when the server's version disagrees.

Give every item a unique ID on the server. Never let a client mint IDs or quantities. Duplication bugs usually come from two requests that both pass validation against stale state. Apply requests in order on the server. Reject a request whose source slot no longer holds the expected item ID. Log every rejection with the player ID. A spike in rejections is either a bug or an exploit attempt. Both deserve a look.

## Migrate to the replication graph safely

Teams usually reach for the replication graph late. Migrate in steps. First, capture a Networking Insights trace and a server CPU profile from a full match. Second, list every replicated class with its relevancy rule. Third, write the graph with a spatial grid node for most actors and an always-relevant node for game state. Route player-owned actors through per-connection nodes. Fourth, run the old driver and the new graph side by side on the same match replay. Compare which actors each client receives. A missing actor on one client is the most common migration bug. Keep the old driver selectable by config until the graph survives a full playtest cycle.

## Debug a rubber band

A walkthrough helps when players report rubber banding. Reproduce the report on the bad network profile. Enable the character movement debug output on the client. Count corrections per minute. Zero corrections with visible jitter points to simulated proxy smoothing. Frequent corrections point to a mismatch between client and server simulation.

Look for the usual causes in order. A speed rule that reads a replicated property instead of saved move data. A root motion montage played on one side only. A movement mode change in Blueprint that runs only on the client. A server frame rate so low that its simulation steps differ from the client's. Fix the mismatch. Do not raise the correction tolerance first. A larger tolerance hides the bug and widens the space for speed hacks.

## Review checklist

- The design document names the networking model: server authoritative with prediction, lockstep or rollback.
- Every replicated actor has an owner where clients send RPCs through it.
- State that late joiners need lives in properties. One-off effects use unreliable multicasts.
- Every RepNotify converges on the current value. C++ code calls the handler on the server when needed.
- Every `Server` RPC validates its arguments. No RPC accepts an outcome such as damage dealt.
- `Reliable` appears only on rare events. No reliable RPC fires every frame.
- Relevancy, `NetUpdateFrequency` and dormancy are set for each replicated class.
- Custom movement flows through saved moves and compressed flags.
- Lag compensation has a documented rewind cap.
- The client build excludes server-only rules where they matter.
- A bandwidth budget exists. A recent Networking Insights capture matches the budget.
- Every playtest runs once on a named bad network profile.
- Experimental systems such as Iris and Mover have an owner and a fallback plan.
