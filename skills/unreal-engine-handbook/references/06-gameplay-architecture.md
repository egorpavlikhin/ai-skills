# Gameplay architecture

[Back to the guide](index.md)

The gameplay framework gives you Actors, Components, a GameMode and a PlayerController. The framework does not tell you where an inventory lives or how a damage event reaches the UI. Teams answer those questions with subsystems, data assets, Gameplay Tags, the Gameplay Ability System and interfaces. Large simulations add Mass or a custom simulation layer. This chapter covers each tool at the level of architecture. The chapter explains what Hacker News practitioners report about cost and fit. The chapter ends with a worked design and a review checklist. The basics of Actors and Components are in [actors, components and the gameplay framework](03-actors-components-and-the-gameplay-framework.md). The C++ and Blueprint split is in [C++ and Blueprints](04-cpp-and-blueprints.md). Evidence on these topics is thinner than on Blueprints or rendering. Where a recommendation is the handbook's own synthesis, the text says so.

## Start with the cost of an Actor

Every architecture decision in Unreal starts from one fact. Actors are expensive. A 2025 thread discussed a blog post about stripping multiplayer fields from `AActor` to save memory. One commenter measured `AActor` at 1016 bytes. That size spans sixteen 64-byte cache lines. A loop that updates one field per actor drags in far more memory than the loop uses. Another commenter called Actors bloated single-inheritance god classes. With a few components an Actor occupies closer to a 4 KB page than a cache line. The cost is worst in editor builds. [HN on AActor size in cache lines](https://news.ycombinator.com/item?id=43625739) · [HN on Actors as god classes](https://news.ycombinator.com/item?id=43618116)

Spawning costs as much as memory. One commenter recalled Epic's Robo Recall talk. The team could spawn only 10 to 20 projectile actors per frame before hitches appeared. The team switched to pools. A gameplay programmer called pooling standard practice beyond a dozen entities. Another said the low threshold surprised Epic too. Nobody expected pooling to matter at such small counts on fast machines. [HN on spawn hitches and Robo Recall](https://news.ycombinator.com/item?id=43618115) · [HN on pooling as standard practice](https://news.ycombinator.com/item?id=43619650) · [HN on pooling surprising Epic](https://news.ycombinator.com/item?id=43625933)

Experienced developers set Actor budgets early. One with long Unreal experience said 25,000 Actors in a level will cause many problems. Saving 10 MB of memory on those Actors would be the least of the worries. Another built a brick-building game where players could place a million bricks. Each brick could be an Actor for some purposes. A central manager handled collision, rendering and update logic for all bricks. A commenter on Satisfactory said Unreal's object limits cap how many buildings the game can place. [HN on 25,000 Actors](https://news.ycombinator.com/item?id=43620688) · [HN on a manager for a million bricks](https://news.ycombinator.com/item?id=43622853) · [HN on Satisfactory's object limits](https://news.ycombinator.com/item?id=37487776) · [HN on preferring instancing or a manager actor](https://news.ycombinator.com/item?id=43618279)

Engine features attached to Actors also cost. A developer on ABZÛ removed multiplayer and other cruft from `AActor` and `UPrimitiveComponent`. The team also dropped the built-in overlap events. That developer called overlap events an anti-pattern. The implementation had race conditions, thundering herds and performance cliffs. A simpler custom system was easier. [HN from an ABZÛ developer on stripping Actor features](https://news.ycombinator.com/item?id=43618250) · [HN on overlap event footguns](https://news.ycombinator.com/item?id=43618589)

The handbook draws a rule from these reports. Use an Actor for anything that needs a transform, a lifetime in the level and editor placement. Use a lighter representation for anything that exists in thousands. Options include a struct inside a manager, an instanced static mesh entry or a Mass entity. Decide the representation for each entity type before content creation starts. Changing the representation late means changing every level that placed the entity.

## Decide where each piece of state lives

Most architecture bugs in Unreal are state in the wrong place. The gameplay framework already offers homes with different lifetimes and replication rules. The handbook suggests this placement as synthesis. The [networking chapter](20-networking-and-replication.md) explains the replication side.

- **GameMode** holds match rules. GameMode exists only on the server. Clients never see GameMode state.
- **GameState** holds facts every client needs about the match. Score, phase and time remaining fit here.
- **PlayerState** holds facts about one player that other players see. Name, team and kills fit here. PlayerState survives pawn death.
- **Pawn and its components** hold the body: health, inventory in hand and movement. The pawn dies and respawns.
- **PlayerController** holds input and local presentation for one player. Remote clients do not have your controller.
- **Subsystems** hold services and registries that outlive or sit beside the objects above.

Two tests catch most mistakes. First, ask what happens to the state when the pawn dies. Inventory that should survive death does not belong on the pawn. Second, ask who needs to read the state on a remote machine. State that remote clients read cannot live on the GameMode or another player's controller. Write the placement for each new system into its design note. Reviewers can then check the placement before the code exists.

## Subsystems as the service layer

Subsystems are Unreal's answer to singletons and manager Actors. A subsystem class derives from one of the subsystem bases. The engine creates and destroys the instance with its outer object. The documented lifetimes include engine, editor, game instance and local player. World subsystems exist for state tied to one world. Epic's documentation lists the reasons. Subsystems avoid overriding engine classes. Subsystems avoid adding API to busy classes such as `UGameInstance`. Blueprint and Python get typed access without casts. [Unreal Engine docs on programming subsystems](https://dev.epicgames.com/documentation/en-us/unreal-engine/programming-subsystems-in-unreal-engine)

Pick the lifetime by asking when the state should reset:

| State | Subsystem base | Resets when |
|---|---|---|
| Account, entitlements, settings | `UGameInstanceSubsystem` | The process exits |
| Per-player UI state, input context | `ULocalPlayerSubsystem` | The local player is removed |
| Spawned wave state, level-scoped registries | `UWorldSubsystem` | The world is torn down |
| Editor tooling | `UEditorSubsystem` | The editor exits |

A world subsystem that owns a registry of interactables replaces a common anti-pattern. The anti-pattern is `GetAllActorsOfClass` called every time a system needs the list. The sketch below has not been compiled.

```cpp
UCLASS()
class MYGAME_API UInteractableRegistry : public UWorldSubsystem
{
    GENERATED_BODY()

public:
    void Register(AActor* Interactable) { Interactables.AddUnique(Interactable); }
    void Unregister(AActor* Interactable) { Interactables.Remove(Interactable); }

    UFUNCTION(BlueprintCallable, Category = "Interaction")
    AActor* FindNearest(const FVector& Location, float MaxDistance) const;

protected:
    virtual bool ShouldCreateSubsystem(UObject* Outer) const override
    {
        // Skip editor preview worlds and other non-game worlds.
        const UWorld* World = Cast<UWorld>(Outer);
        return World && World->IsGameWorld();
    }

private:
    UPROPERTY()
    TArray<TWeakObjectPtr<AActor>> Interactables;
};
```

Interactables register in `BeginPlay` and unregister in `EndPlay`. Any system reaches the registry with `GetWorld()->GetSubsystem<UInteractableRegistry>()`. Epic's own Mass framework uses the same structure. Its documentation says all Mass subsystems are world subsystems. [Unreal Engine docs on Mass Entity](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine)

Two cautions apply. First, subsystem initialization order between peers is not something to assume. A subsystem that needs another subsystem should request the dependency explicitly during initialization. Check `Collection.InitializeDependency` in your engine version. Second, a subsystem is still a global. Ten subsystems that call each other form a hidden dependency graph. Keep each subsystem focused on one domain. Route cross-domain communication through events.

## Data assets, data tables and curves

Designers tune games through data. Unreal offers three main containers. A Data Table is a grid of rows that share one struct type. Data Tables import from CSV or JSON. Curve Tables hold tuning curves. A Primary Data Asset is a UObject of your own type, edited in the Details panel. The Asset Manager can find and load Primary Data Assets by type. Epic's data-driven gameplay documentation describes a spreadsheet workflow. Designers edit in Excel and export CSV. The engine imports the CSV. [Unreal Engine docs on data driven gameplay](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-driven-gameplay-elements-in-unreal-engine)

Practitioners use all three. A 2022 commenter answered a typical objection. Someone has 5,000 data points in Excel. Those points go into a Data Table. Blueprints work with the table directly. Curves for gameplay values such as armor effectiveness can be edited visually. A 2024 commenter valued tuning data assets while the game runs in the editor. Hot reload of data works for UObjects. The solo RPG developer from the previous chapter used data-only Blueprints the same way. All logic lived in C++. Damage, radius and effects were Blueprint defaults. [HN on Data Tables and curves from Blueprints](https://news.ycombinator.com/item?id=31933722) · [HN on tuning data assets during play](https://news.ycombinator.com/item?id=42039920) · [HN on data-only Blueprint children](https://news.ycombinator.com/item?id=16590086)

The handbook suggests this split as synthesis:

- **Data Table** for many homogeneous rows that designers balance in a spreadsheet. Loot tables, XP curves and dialogue lines fit here.
- **Primary Data Asset** for rich definitions with references to meshes, sounds and abilities. Weapons, enemy archetypes and items fit here.
- **Data-only Blueprint** when the definition must also be a spawnable Actor class with components.

A minimal item definition looks like this:

```cpp
UCLASS(BlueprintType)
class MYGAME_API UItemDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()

public:
    UPROPERTY(EditDefaultsOnly, Category = "Item")
    FText DisplayName;

    UPROPERTY(EditDefaultsOnly, Category = "Item")
    FGameplayTagContainer ItemTags;

    UPROPERTY(EditDefaultsOnly, Category = "Item")
    TSoftObjectPtr<UStaticMesh> WorldMesh;

    UPROPERTY(EditDefaultsOnly, Category = "Item", meta = (ClampMin = "1"))
    int32 MaxStack = 1;

    virtual FPrimaryAssetId GetPrimaryAssetId() const override
    {
        return FPrimaryAssetId(TEXT("Item"), GetFName());
    }
};
```

The soft pointer matters. A hard pointer to the mesh would load every item mesh whenever the definition loads. The [assets and loading chapter](07-assets-references-and-loading.md) covers soft references and the Asset Manager.

One older warning applies to data as well as code. A pre-Fortnite era team found its data assets and Blueprint scripts less stable after every engine upgrade. Keep data definitions in C++ types you control. Keep Blueprint data classes shallow. Validate data with automated checks after every upgrade. [HN on data assets degrading across upgrades](https://news.ycombinator.com/item?id=23296649)

## Gameplay Tags

Gameplay Tags are hierarchical names such as `Status.Debuff.Stun`. Tags are registered centrally. Tags are cheap to compare. A tag container answers questions such as "does this actor have any `Status.Debuff` tag". Tag queries combine conditions. Two 2026 commenters observed that tag queries form a well-studied class of logical queries. One compared the class to Datalog. Tags give designers a vocabulary that code and data share. A typo becomes an error in the tag picker instead of a silent string mismatch. [HN on Gameplay Tags as a query class](https://news.ycombinator.com/item?id=50535524) · [HN comparing Gameplay Tags to Datalog](https://news.ycombinator.com/item?id=46954563) · [Unreal Engine docs on Gameplay Tags](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-tags-in-unreal-engine)

Declare tags in config or native code. Do not invent tags at runtime from strings.

```ini
; Config/DefaultGameplayTags.ini
[/Script/GameplayTags.GameplayTagsSettings]
+GameplayTagList=(Tag="Status.Debuff.Stun",DevComment="Cannot act")
+GameplayTagList=(Tag="Item.Key.Red",DevComment="Opens red doors")
```

```cpp
// Native declaration keeps code references compile-checked.
UE_DEFINE_GAMEPLAY_TAG_COMMENT(TAG_Status_Debuff_Stun, "Status.Debuff.Stun", "Cannot act");

bool CanAct(const FGameplayTagContainer& OwnedTags)
{
    static const FGameplayTag Debuff = FGameplayTag::RequestGameplayTag(TEXT("Status.Debuff"));
    return !OwnedTags.HasTag(Debuff); // HasTag also matches parent tags. Any debuff blocks.
}
```

Review tag hierarchies like an API. Renaming a tag breaks every asset that references the old name. Tag redirects exist for renames. Plan the top-level categories before content teams start tagging.

## The Gameplay Ability System

The Gameplay Ability System (GAS) is a plugin for abilities, attributes, effects and cooldowns. GAS predicts ability activation on clients and replicates the results. A 2022 commenter called GAS and the replication system two things no other major engine offered out of the box. A 2026 commenter described the trade-off precisely. Using GAS baffled the commenter with framework complexity. Not using GAS baffled the same commenter with the complexity of everything GAS handles. [HN praising GAS and replication](https://news.ycombinator.com/item?id=33952494) · [HN on GAS complexity both ways](https://news.ycombinator.com/item?id=50079578) · [Unreal Engine docs on the Gameplay Ability System](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-for-unreal-engine)

Teams that adopt GAS usually keep the C++ part small. One developer described a project of about 5 percent C++ base classes and GAS setup. The other 95 percent was Blueprint. The solo RPG developer wrote abilities in Blueprint on top of the GameplayAbilities plugin. Abilities are heavy on delegates and latent waits. Visual scripting suited that shape. [HN on 5 percent C++ with GAS](https://news.ycombinator.com/item?id=30927305) · [HN on abilities authored in Blueprint](https://news.ycombinator.com/item?id=16590086)

A former engine programmer noted a side effect in 2026. Many studios now assemble games from the same stock systems: Chaos, UMG, Niagara, GAS and the Mover plugin. Two such games can still feel completely different. The difference comes from the effort spent on top of the stock systems. [HN on games built from stock systems](https://news.ycombinator.com/item?id=48828663)

The handbook suggests a decision test for GAS:

- Adopt GAS when the game is multiplayer and has many abilities with costs, cooldowns and stacking effects.
- Adopt GAS when designers need to author new abilities without new C++.
- Skip GAS for a single-player game with a handful of fixed actions. A small component with a few functions is easier to read.
- Whatever you choose, make attributes and tags the shared vocabulary. Retrofitting GAS later is far easier when the game already speaks in tags.

## Interfaces, delegates and event buses

Systems need to talk without hard references. Unreal offers three tools. A `UINTERFACE` lets any class implement a contract. Blueprint classes can implement the same interface. A dynamic multicast delegate lets listeners subscribe to an event on one object. A message bus lets publishers and subscribers meet on a channel without knowing each other. A 2022 commenter listed interfaces, events and broadcast functions among Blueprint's class features. A 2023 commenter named inheritance and interfaces as Blueprint's tools for avoiding duplication. [HN listing Blueprint interfaces and events](https://news.ycombinator.com/item?id=31933722) · [HN on interfaces for reuse in Blueprint](https://news.ycombinator.com/item?id=37512356)

Use each tool for a different coupling:

- **Interface** when the caller has a specific target and needs a capability from that target. "Can this actor be interacted with?" fits here.
- **Delegate** when one object announces a change to an open set of listeners. "Health changed" on a character fits here.
- **Message bus** when publishers and listeners live in different modules or plugins. "Match phase changed" fits here. Epic's Lyra sample ships a gameplay message subsystem for this pattern. Check the plugin in your Lyra version before you copy the design.

An interface declaration looks like this:

```cpp
UINTERFACE(MinimalAPI, BlueprintType)
class UInteractable : public UInterface { GENERATED_BODY() };

class IInteractable
{
    GENERATED_BODY()
public:
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Interaction")
    bool Interact(AActor* Instigator);
};

// Caller side: works for C++ and Blueprint implementers alike.
if (Target && Target->Implements<UInteractable>())
{
    IInteractable::Execute_Interact(Target, Pawn);
}
```

Note the `Execute_` call. A direct cast to `IInteractable` fails for Blueprint-only implementers. The static `Execute_Interact` wrapper handles both cases.

Message buses have a failure mode. Every event becomes global. Nobody can say who reacts to a message. Restrict the bus to cross-module events. Name channels with Gameplay Tags. Log every publish in development builds.

## State machines and AI

Gameplay logic is full of state machines. Unreal provides several authoring tools. Animation Blueprints contain state machines with transition rules for animation. Behavior Trees drive AI decisions. StateTree is a newer general-purpose hierarchical state machine. StateTree is used for AI and for Mass entities. Smart Objects represent activities in the level that agents reserve and use. The Environment Query System (EQS) scores candidate locations or actors. [Unreal Engine docs on Behavior Trees](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-trees-in-unreal-engine) · [Unreal Engine docs on StateTree](https://dev.epicgames.com/documentation/en-us/unreal-engine/state-tree-in-unreal-engine) · [Unreal Engine docs on Smart Objects](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-objects-in-unreal-engine) · [Unreal Engine docs on EQS](https://dev.epicgames.com/documentation/en-us/unreal-engine/environment-query-system-overview-in-unreal-engine)

A 2025 commenter grouped StateTree editors, Animation Blueprints and plain state machines together. Each is a visual editor that changes behavior without exposing general programming. Such editors strip away core programming concepts for simplicity. A 2016 commenter called Behavior Trees the most popular choice for game AI. Behavior Trees are modular and come with visual tools. Even a skeptic of visual scripting called AI Behavior Tree editing quite nice. [HN on StateTree as a declarative editor](https://news.ycombinator.com/item?id=45240942) · [HN on Behavior Trees as the default](https://news.ycombinator.com/item?id=12238254) · [HN on visual tools that work well](https://news.ycombinator.com/item?id=23253959)

A 2018 write-up on EQS tests explained an architectural detail. Each EQS test declares a cost. Unreal runs cheap tests first. The cheap tests filter out most items. The expensive tests then run on fewer candidates. Apply the same ordering in your own queries. Put distance and tag filters before traces and pathfinding. [HN on EQS test cost ordering](https://news.ycombinator.com/item?id=16212584)

At the architecture level, the handbook recommends three layers for AI as synthesis:

1. **Perception and blackboard.** Sensors write facts. Facts include the visible target, the last known location and the current threat level.
2. **Decision.** A Behavior Tree or StateTree reads facts and selects an activity. Decision assets contain no math.
3. **Action.** C++ tasks perform movement, abilities and animation requests. Tasks report success or failure.

Keep tasks thin and reusable. A task called `MoveToCover` is good. A task called `GuardBehaviorPhase2` hides a design inside code. Profile AI tick with [Unreal Insights](11-profiling-with-unreal-insights.md). Many AI agents that think every frame cost more than the rendering of those agents. Throttle decisions to a few hertz for distant agents.

## Mass and the ECS approach

Unreal Engine 5 added MassEntity, a data-oriented framework. Epic's documentation describes the vocabulary. A Fragment is an atomic piece of data such as a transform or velocity. An Entity is an ID associated with a composition of Fragments. Archetypes group entities with identical compositions in memory chunks. Processors are stateless and run queries over fragments. Tags are data-free fragments whose presence is the signal. [Unreal Engine docs on Mass Entity](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine)

HN commenters noted the naming. Unreal already uses "component" for Actor components. Mass therefore says "fragment" where most ECS libraries say component. One user called Mass great and very scalable. A 2023 commenter described Mass as experimental at the time. A 2025 commenter knew of little use of ECS for gameplay in Unreal. That commenter saw ECS mostly in internal graphics and animation. Treat Mass as a specialist tool for crowds, traffic and large simulations. Do not treat Mass as the default for a hero character. [HN on fragment naming](https://news.ycombinator.com/item?id=32803950) · [HN calling Mass scalable](https://news.ycombinator.com/item?id=32807509) · [HN on Mass being experimental in 2023](https://news.ycombinator.com/item?id=35437614) · [HN on limited ECS gameplay use](https://news.ycombinator.com/item?id=45452225)

Niagara shows the same ideas in a familiar tool. A commenter described Niagara as an ECS in many ways. Each particle has custom data. Modules act as systems. On the CPU, the graphs compile to SIMD-optimized VM bytecode. [HN on Niagara as an ECS](https://news.ycombinator.com/item?id=36659153)

The direction may change in UE6. A 2026 commenter wrote that UE6 will deprecate the Actor-based scene graph and eventually remove it. An entity component system will replace it. Another described writing C++ wrappers for a Verse scene graph. Neither comment quotes Epic directly. The handbook could not fetch Epic's UE6 posts. Treat the claim as direction, not as a schedule. The practical advice holds either way. Code that keeps simulation state in plain data structures moves more easily into any entity model. [HN on UE6 replacing the Actor scene graph](https://news.ycombinator.com/item?id=48874012) · [HN on C++ wrappers for the Verse scene graph](https://news.ycombinator.com/item?id=50727193)

## Separate simulation from presentation

Several practitioners argue for keeping game rules out of Actors entirely. A developer who writes C++ plugins for both Unreal and Unity called "use Unreal as a renderer" underrated. The full simulation logic can live outside the Actor framework. In a client and server game, the server might not use Unreal at all. Frost Giant's RTS Stormgate was described the same way in 2023. Interviews suggested the simulation and netcode were fully custom. Unreal handled rendering, sound, UI and cutscenes. The commenter called that level of customization nontrivial. Such customization is probably out of reach for small projects. [HN on Unreal as a renderer](https://news.ycombinator.com/item?id=32718285) · [HN on Stormgate's custom simulation](https://news.ycombinator.com/item?id=34912302)

The handbook recommends a middle path for most teams. Keep the rules for one system in plain C++ types. Let a subsystem own and tick those types. Let Actors act as views that read the state and play effects. The sketch below shows the shape for a farming system.

```cpp
// Plain data: no UObject, no Actor. Easy to test and serialize.
struct FCropPlot
{
    int32 CropId = INDEX_NONE;
    float Growth = 0.f;      // 0..1
    bool bWatered = false;
};

struct FFarmSim
{
    TArray<FCropPlot> Plots;

    void Step(float Dt, const FCropTable& Table)
    {
        for (FCropPlot& Plot : Plots)
        {
            if (Plot.CropId != INDEX_NONE && Plot.bWatered)
            {
                Plot.Growth = FMath::Min(1.f, Plot.Growth + Dt * Table.Rate(Plot.CropId));
            }
        }
    }
};

UCLASS()
class UFarmSubsystem : public UTickableWorldSubsystem
{
    GENERATED_BODY()
public:
    virtual void Tick(float DeltaTime) override { Sim.Step(DeltaTime, *Table); BroadcastDirtyPlots(); }
    virtual TStatId GetStatId() const override { RETURN_QUICK_DECLARE_CYCLE_STAT(UFarmSubsystem, STATGROUP_Tickables); }
private:
    FFarmSim Sim;
    const FCropTable* Table = nullptr;
};
```

`FFarmSim` can be unit-tested without a world (see [automated testing](22-automated-testing.md)). A save game serializes `Plots` directly. Ten thousand plots cost ten thousand small structs, not ten thousand Actors. Visible plots near the player get a lightweight view Actor or an instanced mesh entry.

## Determinism

Some genres need a deterministic simulation. Lockstep RTS games, rollback fighting games and replays all depend on identical results from identical inputs. Unreal was not built for determinism. A 2023 commenter explained the history. The engine did not start from a fixed timestep. The variable timestep permeates the engine. Unreal's fixed timestep option exists for cinematics and external hardware sync. That option is closer to a fixed frame rate than a true fixed simulation step. [HN on Unreal's variable timestep](https://news.ycombinator.com/item?id=34492891)

A game developer with long networking experience made a stronger claim. Rollback in Unreal means cutting whole swaths of engine code out of use. Frame timing, replication and default Actor movement are deeply integrated. Another commenter stressed that rollback requires a deterministic simulation from the first day. Determinism cannot be added once the game ships. [HN on what rollback in Unreal requires](https://news.ycombinator.com/item?id=34483120) · [HN on designing for determinism first](https://news.ycombinator.com/item?id=34911995)

Physics adds risk. In 2026 the author of Box2D published a post about a new 3D physics engine. A commenter summarized the post. The project relies on determinism and reversibility. The post's videos showed Unreal's built-in physics failing to resolve important collisions in that game. [HN on Box3D and Unreal physics](https://news.ycombinator.com/item?id=49071147)

If your design needs determinism, the handbook suggests these steps:

- Put the deterministic simulation in plain C++ with fixed-point or carefully controlled floating point.
- Step the simulation at a fixed rate from your own accumulator. Do not step from `Tick` delta time.
- Keep Chaos physics, animation and Actor movement on the presentation side only.
- Hash the simulation state every step in development builds. Compare hashes across machines.

The [networking and replication chapter](20-networking-and-replication.md) covers the standard server-authoritative model. That model needs no determinism.

## Worked design: a key-and-door system that scales

Pull the chapter together with a small feature. Players find colored keys. Doors open for actors that carry the matching key. AI guards can carry keys. Designers add new key colors without code.

1. **Vocabulary.** Declare tags `Item.Key.Red` and `Item.Key.Blue` in `DefaultGameplayTags.ini`. New colors are new tags.
2. **Definitions.** Each key is a `UItemDefinition` data asset. The asset holds the key tag in `ItemTags` and a soft pointer to the pickup mesh.
3. **Ownership.** An inventory component on the pawn stores item definitions. The component keeps an aggregated `FGameplayTagContainer` of owned tags. Guards use the same component.
4. **Contract.** Doors implement `IInteractable`. The door's `Interact` checks the instigator's owned tags against its `RequiredKeyTag`. The door never casts to a player class.
5. **Discovery.** Doors register with `UInteractableRegistry` in `BeginPlay`. The player's interaction prompt queries the registry for the nearest interactable.
6. **Events.** The inventory component broadcasts `OnItemsChanged`. The HUD listens through a delegate binding. The HUD does not poll every frame.
7. **AI.** A StateTree task asks the registry for doors near the guard's patrol route. The task checks the guard's tags before choosing a path through a locked door.
8. **Budget.** Doors are Actors because each door needs a transform and editor placement. Keys on the floor are Actors. Keys in an inventory are data entries in the component.

Each step uses one of the tools above for the coupling that tool handles best. The design has no `GetAllActorsOfClass` calls. The design has no casts to concrete pawn classes and no per-frame polling.

## Review checklist

- Each entity type has a decided representation: Actor, managed struct, instance or Mass entity.
- Spawn-heavy entities use pools. The team knows the per-frame spawn budget.
- Global services are subsystems with the right lifetime. No manager Actor sits in every level.
- Designers tune values in data assets, Data Tables or data-only Blueprints. Designers do not tune values in graphs.
- Assets reference heavy content through soft pointers.
- Gameplay Tags are declared centrally. Tag hierarchies are reviewed like APIs.
- GAS adoption has a written reason. Attributes and tags form the shared vocabulary either way.
- Cross-object calls use interfaces. Change notifications use delegates. Only cross-module events use the message bus.
- AI decision assets contain no math. AI tasks are thin C++ actions.
- Simulation that needs scale, tests or determinism lives in plain C++ outside Actors.
- Determinism, if required, was designed in from the first milestone.
