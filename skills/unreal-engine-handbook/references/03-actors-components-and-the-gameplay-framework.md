# Actors, components and the gameplay framework

[Back to the guide](index.md)

Unreal gives every project a ready-made skeleton. Actors live in a world. Components attach to actors. A game mode sets the rules. Controllers carry player intent. Pawns give that intent a body. The skeleton saves months on a project that fits it. The same skeleton costs months on a project that fights it. This chapter maps the classes, explains their lifecycle and ticking, discusses actor cost, walks through a small game design in the framework and ends with a test for when to bend the engine. The evidence comes from Hacker News threads between 2018 and 2026, plus Epic's documentation. The object system underneath actors is covered in [UObject, reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md).

## The class map

`AActor` is anything that exists in a level. An actor has a transform through its root component. An actor can tick, replicate, receive damage and be spawned or destroyed. `UActorComponent` is a reusable piece of behavior attached to an actor. A plain actor component has no transform. `USceneComponent` adds a transform and attachment. Mesh, collision, camera and audio components all derive from `USceneComponent`. [Unreal Engine docs on components](https://dev.epicgames.com/documentation/en-us/unreal-engine/components-in-unreal-engine)

On top of those sit the gameplay framework classes. Each class answers a different question.

| Class | Question it answers | Where it exists in multiplayer |
|---|---|---|
| `AGameModeBase` / `AGameMode` | What are the rules? Who spawns where? When does the match end? | Server only |
| `AGameStateBase` / `AGameState` | What does everyone need to know about the match? | Server and all clients |
| `APlayerController` | What does this human want? Which UI do they see? | Server and the owning client |
| `APlayerState` | What does everyone need to know about this player? | Server and all clients |
| `APawn` | What body does the controller possess? | Server and relevant clients |
| `ACharacter` | A pawn with a capsule, skeletal mesh and `UCharacterMovementComponent` | Server and relevant clients |
| `UGameInstance` | What survives a level change? | Each process, not replicated |
| Subsystems | Which global service has the same lifetime as the engine, game instance, world or local player? | Each process |

The table is the most useful thing to memorize in Unreal gameplay programming. Most early design mistakes come from state that lives in the wrong row. A score kept on the pawn disappears when the pawn dies. A match timer kept on the game mode never reaches clients. A settings menu kept on the game mode breaks in multiplayer. The networking consequences are covered in [networking and replication](20-networking-and-replication.md). [Unreal Engine docs on the gameplay framework](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-in-unreal-engine) · [Unreal Engine docs on subsystems](https://dev.epicgames.com/documentation/en-us/unreal-engine/programming-subsystems-in-unreal-engine)

## Why the framework feels like a shooter

Unreal grew out of first-person shooters. Commenters still see the lineage. A 2019 commenter said core classes such as `AActor` and `AGameMode` seemed designed with a multiplayer shooter in mind. Every actor carries built-in point damage and radial damage events. The commenter found the base actor much heavier than a Unity `GameObject`. A 2020 commenter counted 448 functions on an empty actor and measured more than 1 KB per instance. The same commenter called the built-in class set a fairly complex architecture biased towards shooters. [HN on core classes designed around shooters](https://news.ycombinator.com/item?id=18881588) · [HN on the size of an empty actor](https://news.ycombinator.com/item?id=24756005)

Other practitioners push back. A 2022 commenter called the shooter label a decade out of date. That commenter pointed to action RPGs, brawlers, racing games, open-world games and RTS projects shipped on the same framework. Another 2022 commenter found the C++ gameplay framework friendly after a move from Unity. A third commenter in a 2022 Unity thread liked that core components already cover movement and replication. The commenter also liked that Unreal avoids a beginner trap around fixed update versus frame update. [HN on the framework beyond shooters](https://news.ycombinator.com/item?id=31069098) · [HN on a friendly C++ framework](https://news.ycombinator.com/item?id=31065917) · [HN on built-in movement and replication](https://news.ycombinator.com/item?id=30417212)

Both views hold. The framework assumes a world of actors controlled by players or AI. The framework assumes a server with authority. The framework assumes a body that moves through space. A strategy game, a card game or a city builder can use the framework. Such a game uses fewer of its parts. The pawn may become a camera rig. The character class may never appear. Using a subset of the framework is fine. Use the classes that answer a question your game asks.

## Inheritance, components and composition

Unreal mixes inheritance and composition. You subclass `AActor` or `ACharacter`. You also attach components. A 2020 commenter found the mix harder than Unity's pure component model. That commenter saw inheritance cause more trouble, especially combined with Blueprint subclasses. A 2018 commenter gave a concrete case. The commenter wanted a four-legged creature with movement. The `Actor` to `Pawn` to `Character` chain only provides walk, jump and fall logic with a capsule as the root component. Any other shape meant rewriting movement or keeping a vestigial capsule in sync. A 2019 commenter called the original Unreal `Actor` and `Pawn` classes god classes. [HN on mixed inheritance and components](https://news.ycombinator.com/item?id=24756005) · [HN on the Character capsule constraint](https://news.ycombinator.com/item?id=18252000) · [HN on god classes in early Unreal](https://news.ycombinator.com/item?id=19015684)

The defense is also on record. A 2024 commenter argued that inheritance is not a legacy technique in Unreal. Newly built engine features still use inheritance. Well-funded codebases keep inheritance without much complaint. A 2023 commenter observed that newer Unreal code prefers interfaces, templates and composition. A 2026 commenter described the usual shape. Game code subclasses `Actor` one level beyond the engine's classes. The behavior then comes from components. That commenter still called the result composition. [HN defending inheritance in Unreal](https://news.ycombinator.com/item?id=41914902) · [HN on composition in newer engine code](https://news.ycombinator.com/item?id=36460077) · [HN on one level of subclassing](https://news.ycombinator.com/item?id=46523942)

The practical rule that follows is this handbook's synthesis. Keep game-specific actor hierarchies shallow. One C++ base per family of actors is enough. Put reusable behavior in components. A health component, an interaction component and an inventory component can attach to a player, an enemy or a door. Use inheritance only where the engine requires a base class. `ACharacter` is the main example. Use interfaces such as a `UINTERFACE` interaction contract when unrelated actors share a verb. Make Blueprint subclasses thin. A Blueprint subclass should set data and assets. A Blueprint subclass should not hold a second copy of the logic. The C++ and Blueprint split is covered in [C++ and Blueprints](04-cpp-and-blueprints.md).

## Spawn and lifecycle

Actor lifecycle order matters more than any other ordering in gameplay code. Epic's lifecycle page lists the paths for loading from disk, play in editor and spawning. For a spawned actor the main sequence is short. The constructor runs. `PostActorCreated` runs. `OnConstruction` runs. Blueprint calls this stage the construction script. Components initialize. `PostInitializeComponents` runs. `BeginPlay` runs. On the way out `EndPlay` runs with a reason. Garbage collection frees the memory later. [Unreal Engine docs on the actor lifecycle](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle)

Each stage has a job:

- **Constructor.** Create default subobjects. Set default values. Configure ticking. Do not touch the world. The constructor also runs for the class default object.
- **`OnConstruction`.** Build editor-visible structure from properties. Examples include placing spline meshes or sizing a trigger volume. The editor runs this stage every time a designer moves the actor or edits a property. Keep it deterministic and cheap. Never spawn gameplay actors here.
- **`PostInitializeComponents`.** Wire components to each other. Bind delegates between components on the same actor.
- **`BeginPlay`.** Start gameplay. Register with subsystems. Start timers. Read other actors.
- **`EndPlay`.** Undo everything `BeginPlay` did. Clear timers. Unbind delegates. Unregister from subsystems.

The documentation adds a detail worth printing on a card. `EndPlay` runs on an explicit `Destroy`, at the end of play in editor, during level transitions and when a streaming level unloads. An actor may even be resurrected after `EndPlay` if a sublevel reloads quickly under certain settings. The documentation recommends moving logic from the legacy `OnDestroyed` into `EndPlay`. Write `EndPlay` as if it can run at any moment. Write `BeginPlay` as if `EndPlay` might have run before.

Deferred spawning helps when an actor needs data before `BeginPlay`. Spawn with `SpawnActorDeferred`. Set properties. Call `FinishSpawning`. The pattern below sets a team and a damage value before the projectile's `BeginPlay` reads them.

```cpp
const FTransform SpawnTransform(GetActorRotation(), MuzzleLocation);

AProjectile* Projectile = GetWorld()->SpawnActorDeferred<AProjectile>(
    ProjectileClass, SpawnTransform, /*Owner*/ this, /*Instigator*/ GetInstigator(),
    ESpawnActorCollisionHandlingMethod::AlwaysSpawn);

if (Projectile)
{
    Projectile->InitDamage(Damage, TeamId);   // runs before BeginPlay
    Projectile->FinishSpawning(SpawnTransform);
}
```

## Failure exercise: the actor that missed its partner

A common bug report reads like this. "The turret works in play in editor. In a packaged build the turret sometimes never finds its power generator." The turret's `BeginPlay` searches the level for the generator and caches a pointer. The search sometimes returns nothing.

The cause is ordering. `BeginPlay` order across different actors is not a contract. Level load order, streaming, spawn timing and network arrival all change the order. Play in editor happens to start the generator first on the developer's machine. The packaged build does not. On a client the generator may not even have replicated yet when the turret begins play.

Work through the fix in steps.

1. Remove the assumption. The turret must not require the generator to exist during its own `BeginPlay`.
2. Pick a registration point that both sides can reach at any time. A world subsystem works well. The generator registers itself in its `BeginPlay`. The generator unregisters in `EndPlay`.
3. Make the subsystem announce changes. The subsystem broadcasts a delegate when a generator registers. A late turret asks the subsystem for the current generator. An early turret binds to the delegate and waits.
4. Hold the reference weakly. The turret stores a `TWeakObjectPtr` to the generator. A streamed-out generator then reads as null instead of as a dangling pointer.
5. Add a test. Spawn the turret first and the generator second in an automated test. Then spawn them in the reverse order. Both orders must end with a powered turret. Test setup is covered in [automated testing](22-automated-testing.md).

The same pattern fixes many related bugs. A HUD looks for a game state that has not replicated yet. An AI controller looks for a patrol route in a sublevel that has not streamed in yet. A component looks for a sibling that another Blueprint adds later. In every case the fix is registration plus notification. Searching once in `BeginPlay` does not work.

A related trap lives in the construction script. `OnConstruction` runs in the editor on every property change and every drag. A construction script that spawns child actors or reads other actors creates duplicates and order bugs at edit time. A 2019 commenter reported frequent trouble with child actors that became corrupt or lost their default values. Treat child actor components with caution. Prefer plain components or spawning in `BeginPlay` when the child needs its own lifecycle. [HN on child actor corruption](https://news.ycombinator.com/item?id=18881588)

## Tick and tick groups

`Tick` runs every frame by default on any actor that enables it. Many teams spend their first optimization pass turning ticking off. A 2020 commenter summarized Epic's guidance at that time. Avoid Blueprint logic on every tick. Prefer event-driven code. Remove actors that do not need per-frame updates from the tick list entirely. A 2021 commenter working on server backends added that the count of ticked objects on a game server varies widely between games. That count drives server scalability more than any general framework does. [HN on avoiding per-frame Blueprint logic](https://news.ycombinator.com/item?id=23278160) · [HN on ticked objects and server scale](https://news.ycombinator.com/item?id=25802912)

Make ticking opt-in in your base classes. Set the defaults in the constructor.

```cpp
AInteractableBase::AInteractableBase()
{
    PrimaryActorTick.bCanEverTick = false;   // most interactables never tick
}

ATurret::ATurret()
{
    PrimaryActorTick.bCanEverTick = true;
    PrimaryActorTick.bStartWithTickEnabled = false;  // enable only while a target exists
    PrimaryActorTick.TickInterval = 0.1f;            // 10 Hz is enough for target selection
    PrimaryActorTick.TickGroup = TG_PrePhysics;
}
```

Then pick a tool by the shape of the work:

- **Every frame, visual.** Use `Tick` in the right group. Camera smoothing and procedural aim belong here.
- **Periodic logic.** Use `TickInterval` or a timer from `FTimerManager`. AI target selection at 5 Hz is a timer.
- **Reaction to a change.** Use a delegate. Health changes, inventory changes and overlaps are events.
- **Many identical things.** Use one manager that ticks and updates an array. Two hundred pickups that bob up and down should not be two hundred ticking actors.

Tick groups control order within a frame. Epic's ticking page describes `TG_PrePhysics`, `TG_DuringPhysics`, `TG_PostPhysics` and `TG_PostUpdateWork`. An actor that moves physics objects belongs before physics. A camera or a laser sight that must read final positions belongs after physics. Tick prerequisites order two specific actors or components without moving one to a different group. The page gives a laser and reticle example. Order bugs show up as one-frame lag. A health bar that trails its character by a frame is the classic sign. Fix order bugs with a group or a prerequisite. Do not fix them by reading last frame's data and compensating. [Unreal Engine docs on actor ticking](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-ticking-in-unreal-engine)

## Actor bloat and actor counts

Actors are heavy. A 2025 thread on removing multiplayer code from the engine to save memory produced a useful set of numbers. The article saved a few hundred bytes per actor. One commenter called actors bloated single-inheritance god classes. That commenter estimated that an actor with a few components takes something like a 4 KB memory page, more in editor builds. Another commenter argued that 25,000 actors would hit many other problems first. That commenter judged one fewer unused texture to be worth more than the saving. A third commenter cited an Epic talk about Robo Recall. The team could spawn only 10 to 20 projectile actors per frame before hitches appeared. The team moved to pooling. A fourth commenter called pooling standard practice for any experienced gameplay programmer. The same commenter noted that Blueprint lacks a standard way to pool. Another suggested instancing or a single actor that manages lightweight `UObject` data instead of tens of thousands of actors. [HN on actors as bloated god classes](https://news.ycombinator.com/item?id=43618116) · [HN on 25,000 actors](https://news.ycombinator.com/item?id=43620688) · [HN on spawn hitches and Robo Recall pooling](https://news.ycombinator.com/item?id=43618115) · [HN on pooling as standard practice](https://news.ycombinator.com/item?id=43619650) · [HN on instancing instead of many actors](https://news.ycombinator.com/item?id=43618279)

Turn those reports into a budget. The numbers below are illustrative starting points for this handbook, not measured limits. Profile your own target hardware with [Unreal Insights](11-profiling-with-unreal-insights.md).

- **Ticking actors.** Keep the count small enough that the game thread tick stays within budget on the slowest target. Track the count per level.
- **Spawns per frame.** Treat a spawn as expensive. Pool projectiles, hit effects, damage numbers and pickups.
- **Static decoration.** Use instanced static mesh or hierarchical instanced static mesh components. One actor can own thousands of instances.
- **Crowds and swarms.** Consider Mass Entity. A 2022 commenter described Mass as a separate data-oriented system alongside actors and components. A 2025 commenter noted that ECS use in Unreal gameplay is still rare. That commenter saw most ECS-style work in graphics and animation. [HN on Mass as a separate system](https://news.ycombinator.com/item?id=32807509) · [HN on limited ECS use for gameplay](https://news.ycombinator.com/item?id=45452225) · [Unreal Engine docs on Mass Entity](https://dev.epicgames.com/documentation/en-us/unreal-engine/mass-entity-in-unreal-engine)

A simple pool is enough for most games. The sketch below keeps inactive projectiles hidden with collision and ticking off.

```cpp
AProjectile* UProjectilePoolComponent::Acquire(const FTransform& Where)
{
    AProjectile* P = Free.Num() > 0 ? Free.Pop(EAllowShrinking::No) : SpawnNew();
    if (P)
    {
        P->SetActorTransform(Where, false, nullptr, ETeleportType::TeleportPhysics);
        P->Activate();      // game-specific: show, enable collision, start movement
        Active.Add(P);
    }
    return P;
}

void UProjectilePoolComponent::Release(AProjectile* P)
{
    P->Deactivate();        // hide, disable collision, stop movement and tick
    Active.RemoveSwap(P);
    Free.Push(P);
}
```

The `Free` and `Active` arrays must be `UPROPERTY` members holding `TObjectPtr`. The pool owns the actors. The garbage collector needs to see that ownership. The `EAllowShrinking` parameter name changed across UE5 releases. Check the `TArray::Pop` signature in your version.

## Worked design: a small game in the framework

Consider a small co-op game called Beacon Hold. One to four players defend three beacons against waves of enemies. Players pick up ammo crates and repair beacons. A match ends when every beacon falls or when the last wave is cleared. The design below shows where each piece lives. The same design scales to single player with no changes.

**Rules in the game mode.** `ABeaconGameMode` runs on the server only. The game mode reads a `UWaveSetDataAsset` that lists waves, enemy classes and counts. The game mode starts a timer for each wave. The game mode spawns enemies at spawn points. The game mode decides when the match is won or lost. Nothing on a client reads the game mode.

**Shared match state in the game state.** `ABeaconGameState` replicates the current wave number, the wave countdown and the match phase. The HUD reads the game state. The game mode writes the game state. Clients never write it.

**Per-player public state in the player state.** `ABeaconPlayerState` replicates score, revives and the chosen loadout. The player state survives pawn death. The score board reads every player state from the game state's player array.

**Input and UI in the player controller.** `ABeaconPlayerController` owns input mapping and creates the HUD widget on the owning client. The player controller sends server RPCs for actions that need authority such as "repair this beacon."

**The body in the character.** `ABeaconCharacter` derives from `ACharacter`. The character gets walk, jump and network movement prediction from `UCharacterMovementComponent`. The character owns components and very little code.

**Behavior in components.** A `UHealthComponent` lives on the character, on each enemy and on each beacon. A `UInteractComponent` on the character traces for interactables. An `IInteractable` interface on beacons and crates receives the interaction. Beacons and crates share no base class.

**Global services in subsystems.** A `UWorldSubsystem` tracks living beacons for AI target selection. Enemies ask the subsystem for the nearest beacon. Nothing iterates all actors with a world query every frame.

The health component shows the event-driven style:

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FOnHealthChanged, float, NewHealth, float, Delta);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnDied, AActor*, Killer);

UCLASS(ClassGroup = (Beacon), meta = (BlueprintSpawnableComponent))
class UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UHealthComponent() { PrimaryComponentTick.bCanEverTick = false; SetIsReplicatedByDefault(true); }

    UPROPERTY(BlueprintAssignable) FOnHealthChanged OnHealthChanged;
    UPROPERTY(BlueprintAssignable) FOnDied OnDied;

    // Server only. Clients learn the result through replication.
    void ApplyDamage(float Amount, AActor* Instigator);

protected:
    UPROPERTY(EditDefaultsOnly, Category = "Health") float MaxHealth = 100.f;
    UPROPERTY(ReplicatedUsing = OnRep_Health) float Health = 100.f;

    UFUNCTION() void OnRep_Health(float OldHealth);
    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& Out) const override;
};
```

The beacon's Blueprint binds `OnDied` to play an explosion. The game mode binds `OnDied` on each beacon to check the loss condition. The character binds `OnHealthChanged` to drive a damage vignette. None of these listeners tick.

Walk through one interaction to check the design. A player presses the interact key near a damaged beacon. The player controller receives the input. The interact component on the pawn finds the beacon by a short trace. The controller calls a server RPC with the beacon reference. On the server, the beacon's `IInteractable` implementation checks range and adds health through its health component. The replicated health value reaches every client. Each client's beacon widget updates through `OnRep_Health` and the delegate. Every step happens in the class that owns the relevant question. A longer multiplayer version of this kind of game appears in the [co-op case study](28-case-study-shipping-a-co-op-game.md). Broader structure such as data assets and the Gameplay Ability System is in [gameplay architecture](06-gameplay-architecture.md).

Three mistakes are common in a first version of such a design. The wave logic ends up in the level Blueprint. The level Blueprint cannot be reused across maps. The score ends up on the character. The score then resets on death. The HUD polls actors every frame. Polling wastes game thread time and hides the flow of events. Each mistake is cheap to avoid on day one and expensive to fix after content depends on it.

## When to fight the framework

Every Unreal team eventually asks whether to replace a built-in system. A 2022 commenter described the cost well. Using Unreal turns every design decision into two questions. What behavior do I want? Is the behavior worth fighting Unreal for? The commenter added that Unreal games end up feeling more Unreal-like as a result. A 2018 commenter said all major engines are monolithic frameworks that own the main loop. Doing things outside the engine's way invites pain. A 2022 commenter listed the cost of learning the engine's way and the loss of design flexibility among the prices of an engine. [HN on whether a behavior is worth fighting Unreal](https://news.ycombinator.com/item?id=30919729) · [HN on engines that own the main loop](https://news.ycombinator.com/item?id=18115075) · [HN on the cost of learning the engine's way](https://news.ycombinator.com/item?id=33722647)

Recent reports from AAA developers lean towards acceptance. A 2026 commenter said studios have spent the last fifteen years writing less custom C++. Those studios converted home-grown systems to Unreal built-ins. The point was to spend less time wrangling the engine. Another 2026 commenter took the case of character movement. Some Unreal abstractions are layered very deep. Others are hard-coded and hard to modify. The commenter named the character movement component as an example. Yet changing movement through `UCharacterMovementComponent` or the newer Mover system was still very doable. A rewrite from scratch would cost far more. [HN on studios converting to Unreal built-ins](https://news.ycombinator.com/item?id=48826687) · [HN on modifying character movement](https://news.ycombinator.com/item?id=48828679)

Some teams go further in the other direction. A 2022 commenter who writes plugins for both Unreal and Unity described a side-loading approach. The plugin does its own work with a minimal API surface towards the engine. The commenter suggested running the full simulation outside the actor framework and using Unreal only to render. A dedicated server might not run Unreal at all. [HN on using Unreal as a renderer](https://news.ycombinator.com/item?id=32718285)

Use a decision test before you replace a framework class. The test is this handbook's synthesis.

1. Can you get the behavior by subclassing and overriding virtual functions? If yes, do that.
2. Can you get the behavior with a component on the existing actor? If yes, do that.
3. Does the built-in system carry value you would have to rebuild? Character movement carries network prediction and correction. Game mode carries player login and spawn flow. If the value is large, extend rather than replace.
4. Is the problem scale rather than behavior? Thousands of entities need a manager, instancing or Mass. Replacing `AActor` with your own base class does not fix scale.
5. Will the change touch engine source? Then weigh the cost of carrying a fork. Fork cost is covered in [source builds and engine forks](15-source-builds-and-engine-forks.md).

Fight the framework at the edges. Accept the framework at the core. A custom movement mode inside `UCharacterMovementComponent` is an edge. A parallel actor system is a fight at the core.

## Looking ahead to UE6

The actor model is not permanent. In 2026 Epic published a roadmap post about Unreal Engine 6. A commenter quoted the post. Actors and Blueprints will remain in early versions of UE6. Both will eventually be deprecated once the new framework matures. Epic promised conversion tools between the two frameworks. A separate 2026 commenter described the change as a move from the actor-based scene graph to an entity component design. Another 2026 commenter worried about C++ projects. That commenter expected to wrap C++ logic in a library for consumption by the Verse scene graph. Two debugging environments and a more complex build would follow. [HN quoting Epic's UE6 roadmap](https://news.ycombinator.com/item?id=48600137) · [HN on replacing the actor scene graph](https://news.ycombinator.com/item?id=48874012) · [HN on C++ under the Verse scene graph](https://news.ycombinator.com/item?id=50727193)

Treat those details as early. Check Epic's current roadmap before you plan around them. The safe response today is the design advice above. Keep game rules and data in plain structs, data assets and components with clear boundaries. Keep actor subclasses thin. Code organized that way moves to a new entity model more easily than logic spread through deep actor hierarchies. The [engine upgrade chapter](25-ue4-to-ue5-migration-and-engine-upgrades.md) covers upgrade planning in general.

## Review checklist

- Each piece of state lives in the class that answers its question. Rules sit in the game mode. Shared match data sits in the game state. Per-player public data sits in the player state. Input and UI sit in the controller.
- Actor hierarchies are one or two levels deep below the engine class.
- Reusable behavior lives in components. Shared verbs use interfaces.
- Constructors create subobjects and set defaults only. `OnConstruction` is cheap and deterministic.
- `EndPlay` undoes everything `BeginPlay` did.
- Ticking is off by default. Every ticking class states its interval and tick group.
- Spawns in hot paths go through a pool.
- Large counts of identical things use instancing, a manager or Mass.
- Any replacement of a framework class passed the decision test above.
