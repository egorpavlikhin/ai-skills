# UObject, reflection and garbage collection

[Back to the guide](index.md)

Every Unreal C++ programmer meets `UObject` on the first day. `UObject` is the base class that gives a C++ type reflection, garbage collection, serialization, Blueprint exposure and replication. The price is a set of rules the compiler does not enforce. This chapter covers the object system, the garbage collector, pointer choice and the survival of saved data through a refactor. The chapter ends with a debugging walkthrough for the most common crash class in gameplay code. The evidence comes from Hacker News threads between 2014 and 2026 and from Epic's documentation.

## What UObject buys you

A plain C++ class knows nothing about itself at runtime. A `UObject` subclass marked with `UCLASS()` carries a `UClass` description. That description lists every `UPROPERTY` and `UFUNCTION` with its type, flags and metadata. The engine uses the description for many jobs. The garbage collector walks it to find references. The serializer walks it to save and load assets. The editor walks it to build the details panel. Blueprint walks it to find callable functions. The replication system walks it to find replicated fields.

One 2023 commenter described the effect well. You write a short header with `UCLASS()`, `GENERATED_BODY()` and a couple of `UPROPERTY` members. The generated code then gives you garbage collection, serialization, script binding and editor UI. Another commenter from 2022 listed the same package from a user's point of view: garbage collection, guaranteed member initialization and type reflection, as long as you stay inside the `UCLASS` and `UPROPERTY` framework. A 2016 commenter who had extended the system on a shipped project said the reflection data went well beyond a type check. The team used the reflection data for editor hints, disk serialization and network serialization. Those are the jobs a C# developer would hand to attributes. [HN on what the generated code provides](https://news.ycombinator.com/item?id=37021075) · [HN on staying inside the framework](https://news.ycombinator.com/item?id=31066876) · [HN on extending the type system](https://news.ycombinator.com/item?id=12143654) · [Unreal Engine docs on the reflection system](https://dev.epicgames.com/documentation/en-us/unreal-engine/reflection-system-in-unreal-engine)

The system is opt-in per type and per member. A 2020 commenter pointed out that Unreal builds its reflection data by parsing headers for its own macros. Only the classes and members you mark get the treatment. An unmarked member is invisible to the garbage collector, the serializer, the editor and Blueprint. The opt-in rule explains most of the surprises later in this chapter. [HN on opt-in reflection by macro](https://news.ycombinator.com/item?id=25323671)

Here is a minimal object with the common markers. The comments describe what each marker changes.

```cpp
// InventoryItem.h
#pragma once

#include "CoreMinimal.h"
#include "UObject/Object.h"
#include "InventoryItem.generated.h"   // must be the last include

UCLASS(BlueprintType)
class MYGAME_API UInventoryItem : public UObject
{
    GENERATED_BODY()

public:
    // Saved, shown in the editor, readable from Blueprint.
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item")
    FName ItemId;

    // A strong reference. The garbage collector sees it and keeps the mesh alive.
    UPROPERTY(EditDefaultsOnly, Category = "Item")
    TObjectPtr<UStaticMesh> PickupMesh;

    // Callable from Blueprint through the reflection data.
    UFUNCTION(BlueprintCallable, Category = "Item")
    int32 GetStackLimit() const { return StackLimit; }

private:
    UPROPERTY(EditDefaultsOnly, Category = "Item", meta = (ClampMin = "1"))
    int32 StackLimit = 1;

    // Not reflected. Not saved. Not seen by the garbage collector.
    float CachedWeight = 0.f;
};
```

## How UHT turns macros into code

`UCLASS`, `UPROPERTY` and `UFUNCTION` expand to almost nothing in the C++ preprocessor. The work happens earlier. The Unreal Header Tool (UHT) parses every header in a module that contains reflection markers. UHT then writes a `.generated.h` file and a `.gen.cpp` file for that header. `GENERATED_BODY()` pulls in the declarations UHT wrote. The `.gen.cpp` file registers the class, its properties and its function thunks with the engine at startup. The Unreal Build Tool (UBT) runs UHT before the C++ compiler. The full build pipeline belongs to [UBT, UHT, modules and plugins](14-ubt-uht-modules-and-plugins.md).

UHT is a parser for a subset of C++. The limited parser causes several daily frictions. A 2023 commenter wanted to use a template or a macro to remove repeated code. UHT could not parse the result for an exported class. The commenter ended up writing the same code once per type. Practitioners have described the system with very different feelings. A 2018 commenter called it a bolted-on reflection system with its own preprocessor. A 2024 commenter thought the extra transpiler layer was a net loss for usability. A 2024 commenter in a thread about favorite codebases called the result a pleasant Unreal C++ language that feels closer to C# than to raw C++. All three describe the same mechanism. [HN on UHT limits for templates and macros](https://news.ycombinator.com/item?id=37688532) · [HN on the bolted-on reflection system](https://news.ycombinator.com/item?id=18120162) · [HN on the cost of the transpiler layer](https://news.ycombinator.com/item?id=40595766) · [HN on Unreal C++ as a pleasant language](https://news.ycombinator.com/item?id=40829669)

Know the rules UHT imposes before you design a type:

- A reflected class or struct cannot be a template. Keep the template as a plain C++ helper. Give the reflected type a concrete member of that helper.
- A `UFUNCTION` parameter must be a type the reflection system understands. Raw `std::` types and arbitrary templates do not qualify. `TArray`, `TMap`, `TSet`, `FString`, `FName`, `FText`, `UObject` pointers, enums marked `UENUM` and structs marked `USTRUCT` do qualify.
- The `.generated.h` include must be the last include in the header.
- Preprocessor conditions around reflected members work only for a short list of build macros such as `WITH_EDITORONLY_DATA`. Do not wrap a `UPROPERTY` in your own `#if`.
- A `USTRUCT` is a value type with reflected fields. The struct is not garbage collected. A `UObject` pointer inside a reflected struct member still counts as a reference.

## The class default object

Every `UClass` owns one special instance called the class default object (CDO). The engine creates the CDO at startup by running the class constructor. The CDO holds the default value of every property. Blueprint subclasses get their own CDO with the Blueprint defaults applied. When the engine spawns an actor or loads an asset, it starts from an archetype. The archetype is usually the CDO.

The CDO has three practical consequences.

First, the constructor of a `UObject` is not the place for gameplay logic. The constructor runs for the CDO before any world exists. The constructor also runs for every instance and for every asset load. Code in the constructor that reads the world, spawns things or registers with a manager will run at the wrong time. Use the constructor for default values and for `CreateDefaultSubobject` calls. Put world-dependent setup in `PostInitProperties`, `PostLoad`, `BeginPlay` or a subsystem's `Initialize`. The actor version of this ordering is in [actors, components and the gameplay framework](03-actors-components-and-the-gameplay-framework.md).

Second, saved data is a delta against the archetype. Tagged property serialization writes a property only when its value differs from the archetype. A designer who never touched `StackLimit` has no value saved for that property. Change the C++ default from 1 to 5 and every untouched asset now reads 5. A designer who set 3 keeps 3. The behavior is usually what you want. The behavior also surprises teams who change a default to fix one asset and silently change hundreds.

Third, the CDO is a real object. A hard asset reference on the CDO keeps that asset loaded for the life of the process. Use soft references for content that should load on demand. Soft references and loading are covered in [assets, references and loading](07-assets-references-and-loading.md).

## How the garbage collector decides what lives

Unreal uses a mark-and-sweep collector for `UObject` memory. A 2024 commenter on arena garbage collection pointed readers to that design. The collector starts from a root set. The root set holds objects flagged as root. The root set also holds objects reported by native code through `FGCObject`. The world and everything it owns are reachable from there. The collector then follows every reference the reflection data describes. Any `UObject` it cannot reach is unreachable. Unreachable objects get their `BeginDestroy` call and are freed later. [HN on Unreal's mark-and-sweep collector](https://news.ycombinator.com/item?id=40803210) · [Unreal Engine docs on object handling and garbage collection](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-object-handling-in-unreal-engine)

The collector sees only references it can find through reflection or through explicit reporting. In practice a reference counts when it is one of these:

- A `UPROPERTY` member of a reachable `UObject` or reflected struct. The property can be a raw pointer, a `TObjectPtr`, or a container of either.
- A reference reported from `AddReferencedObjects` on a `UObject` or on an `FGCObject`.
- A `TStrongObjectPtr` held anywhere.

A raw `UObject*` member without `UPROPERTY` does not count. A `TObjectPtr` member without `UPROPERTY` does not count either. A pointer captured in a lambda does not count. A pointer stored in a plain C++ container in a non-reflected class does not count. A 2015 commenter made the same point about the UE4 era: ordinary pointers are handled by the collector only when they are `UPROPERTY` members of a `UObject`-derived class. [HN on UPROPERTY pointers and the collector](https://news.ycombinator.com/item?id=10805529)

Actors add one twist. A 2022 commenter noted that most objects die when nothing references them. Actors can also be destroyed on purpose. After `Destroy`, the actor is marked as garbage and removed from its level. Reflected references to the actor are cleared on a later collection. Explicit destruction suits a game. A rocket can delete a target that many systems still point at. Explicit destruction also surprises people who expect C# semantics. A 2022 commenter described the same pattern of weak pointers plus a pending-kill mark in a global object array as a general memory-safety technique. [HN on explicit actor destruction](https://news.ycombinator.com/item?id=31066876) · [HN on weak pointers and pending kill](https://news.ycombinator.com/item?id=33834673) · [Unreal Engine docs on the actor lifecycle](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle)

## Choose the pointer type by ownership

The pointer type states who keeps the object alive. Pick it with two questions. Who owns the object? What should happen when the object goes away?

| Situation | Use | Why |
|---|---|---|
| A `UObject` member that must keep another `UObject` alive | `UPROPERTY() TObjectPtr<T>` | The collector sees the reference. Editor builds get access tracking. |
| A `UObject` member that observes an object owned by someone else | `TWeakObjectPtr<T>`, optionally a `UPROPERTY` | The reference does not keep the target alive. The pointer reads as null after the target dies. |
| A reference to an asset that may not be loaded | `TSoftObjectPtr<T>` or `TSoftClassPtr<T>` | The reference stores a path. Loading is explicit. |
| A non-`UObject` C++ class that must keep a `UObject` alive | `TStrongObjectPtr<T>` or an `FGCObject` with `AddReferencedObjects` | Plain C++ classes are invisible to reflection. |
| A lambda or async callback that touches a `UObject` later | Capture a `TWeakObjectPtr` and check it | A raw capture can outlive the object. |
| A local variable inside one function | Raw `T*` | No collection runs in the middle of normal game-thread code. |

`TObjectPtr` arrived with UE5. The migration guide describes `TObjectPtr` as an optional replacement for raw pointers in `UPROPERTY` members. In editor builds `TObjectPtr` adds access tracking and lazy resolution. In non-editor builds `TObjectPtr` performs like a raw pointer. `TObjectPtr` converts to a raw pointer when you pass it to a function. Epic converted engine classes to `TObjectPtr`. The incremental collector described below depends on `TObjectPtr` for correctness. New code should use `TObjectPtr` for every reflected member. [Unreal Engine docs on the UE5 migration guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-migration-guide)

`TWeakObjectPtr` is the default for observers. The object-handling documentation recommends `TWeakObjectPtr` for an object pointer that should not be a `UPROPERTY`. The weak pointer does not prevent collection. The weak pointer can be queried for validity before use. The actor lifecycle documentation also suggests a weak pointer instead of manual pending-kill checks. [Unreal Engine docs on object handling and garbage collection](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-object-handling-in-unreal-engine) · [Unreal Engine docs on the actor lifecycle](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle)

Non-`UObject` owners need explicit reporting. A slate widget, a plain C++ manager or a module singleton has no reflection data. Such a class can derive from `FGCObject` and report its references. The sketch below shows the shape. The exact signature of `GetReferencerName` became required in UE5. Check the header in your engine version.

```cpp
// A plain C++ cache that owns UObjects. It is not a UObject itself.
class FPreviewCache : public FGCObject
{
public:
    void Add(UTexture2D* Texture) { Textures.Add(Texture); }

    // Called by the collector during reachability analysis.
    virtual void AddReferencedObjects(FReferenceCollector& Collector) override
    {
        Collector.AddReferencedObjects(Textures);
    }

    virtual FString GetReferencerName() const override
    {
        return TEXT("FPreviewCache");
    }

private:
    TArray<TObjectPtr<UTexture2D>> Textures;
};
```

For a single object held by a non-`UObject`, `TStrongObjectPtr` is shorter. Treat `TStrongObjectPtr` as a root. An object held this way never dies until the holder releases it. A leak through `TStrongObjectPtr` looks exactly like a leak in any reference-counted system.

## The rules nothing enforces

A 2024 exchange captured the main danger better than any documentation. An engineer who had fixed bugs on several UE4 and UE5 projects listed the questions that engineer asks about Unreal C++ code. Did you tag every member that needs `UPROPERTY`? Did you capture `UObject` pointers in lambdas correctly? Did you keep `UObject` access on the game thread? Is your `TSharedPtr` graph free of cycles? Did you pick the thread-safe mode for shared pointers that cross threads? Are you watching `FName` creation? A second commenter replied that most of the list seemed foreign to their own experience. The first engineer then explained each item. The common theme was that the compiler checks none of them. A missing `UPROPERTY` compiles. The object then dies early and the crash appears far from the cause. A lambda capture compiles. A background thread holding a `UObject*` compiles. [HN on the checklist of unchecked rules](https://news.ycombinator.com/item?id=41340615) · [HN on why the checklist seemed niche](https://news.ycombinator.com/item?id=41347027) · [HN on each rule in detail](https://news.ycombinator.com/item?id=41350374)

Both commenters were right for their contexts. A team that writes gameplay code in components and timers rarely touches threads or lambdas. That team meets few of these bugs. A team that integrates a REST client or a custom async pipeline meets all of them. Plan reviews by the kind of code, not by the seniority of the author.

Turn the list into a review checklist for every pull request that touches C++:

1. Every `UObject` pointer member of a `UObject` or `USTRUCT` is a `UPROPERTY`. If it must not be a `UPROPERTY`, it is a `TWeakObjectPtr` with a comment that says why.
2. Every lambda or delegate bound to a `UObject` uses a weak binding such as `BindUObject`, `AddUObject`, `CreateWeakLambda` or a captured `TWeakObjectPtr`.
3. No `UObject` is created, read or written off the game thread unless the engine API states that the call is thread safe. Background work copies plain data in and posts results back with `AsyncTask(ENamedThreads::GameThread, ...)`.
4. Non-`UObject` owners of `UObject` instances use `FGCObject` or `TStrongObjectPtr`.
5. Plain C++ helpers inside a `UObject` do not hold `UObject` pointers that the outer class fails to report.
6. `TSharedPtr` objects that cross threads use `ESPMode::ThreadSafe`. The smart pointer documentation states that the default mode is not safe across threads. Shared pointers are covered in [Unreal C++ idioms and tooling](05-unreal-cpp-idioms-and-tooling.md). [Unreal Engine docs on smart pointers](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-pointers-in-unreal-engine)

## GC hitches, clustering and incremental collection

A tracing collector costs time. The question is whether that time lands in one frame. Reports on HN span two decades. A 2017 commenter said UE3-era Gears of War dropped two or three frames every 30 seconds when the collector ran. The commenter suggested you could time the hiccup by watching an idle character. A 2019 commenter cited an Epic developer who had linked Fortnite hitches to garbage collection. A 2019 commenter said GC spikes were a common issue in both Unity and Unreal gameplay code. A 2016 commenter took the other side. In that team's profiling the UE4 collector never became a concern. The only large GC hitches came from a bug that produced thousands of small allocations per second. The same engineer still wished Epic would drop the collector. The reason was not speed. The reason was the loss of tight control over object lifetimes. [HN on the UE3 collector interval](https://news.ycombinator.com/item?id=14239582) · [HN on Fortnite GC hitches](https://news.ycombinator.com/item?id=19439981) · [HN on GC spikes in both engines](https://news.ycombinator.com/item?id=21042132) · [HN on a UE4 project with no GC trouble](https://news.ycombinator.com/item?id=12317444)

Those reports agree on the cause. Collection cost grows with the number of live `UObject` instances and with churn. A level with tens of thousands of actors and components pays on every pass. A projectile system that spawns and destroys actors every frame produces garbage on every frame. The fix is usually structural. Pool short-lived actors. Replace many small actors with instanced components or a single manager. Keep transient data in structs instead of `UObject` instances. Actor counts and pooling appear again in [actors, components and the gameplay framework](03-actors-components-and-the-gameplay-framework.md).

The engine offers two built-in mitigations.

**Clustering.** The object-handling documentation describes garbage collection clusters. With clustering on, related objects form one cluster. The collector checks the cluster as one unit during reachability. Reachability gets faster. The cost moves elsewhere. All objects in a dead cluster are unhashed and prepared for deletion in the same frame. A large cluster can cause its own hitch. Cluster merging joins clusters when objects in one reference objects in another. Merged clusters do not split again when the reference goes away. A single live reference can then keep a whole merged cluster alive. Turn on merging only after you measure the effect. [Unreal Engine docs on object handling and garbage collection](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-object-handling-in-unreal-engine)

**Incremental reachability.** A 2025 commenter noted that Unreal now has an incremental collector. Epic's page on the feature labels it experimental at the time of writing. Incremental reachability splits the mark phase across several frames under a soft per-frame time limit. The engine tracks new references during the mark phase through `TObjectPtr` assignments. Engineers call this kind of tracking a write barrier. The page warns that every `UPROPERTY` must use `TObjectPtr`. A raw pointer property can let the collector free an object too early. The page also lists a known limitation. Objects manipulated on worker threads may be missed during the scan. Epic recommends the feature for single-threaded builds such as dedicated servers. [HN on Unreal's incremental collector](https://news.ycombinator.com/item?id=46366452) · [Unreal Engine docs on incremental garbage collection](https://dev.epicgames.com/documentation/en-us/unreal-engine/incremental-garbage-collection-in-unreal-engine)

The documented switches live in `DefaultEngine.ini`. Check the page for your engine version before you copy them. The values below are the shape, not a recommendation.

```ini
[ConsoleVariables]
; Experimental in UE 5.x at the time of writing. Requires TObjectPtr on every UPROPERTY.
gc.AllowIncrementalReachability=1
gc.AllowIncrementalGather=1
gc.IncrementalReachabilityTimeLimit=0.002
```

Use a decision test before you enable incremental reachability on a client build. Has every reflected pointer in game code and plugins moved to `TObjectPtr`? Does any plugin touch `UObject` instances from worker threads? Has the team captured a GC spike in [Unreal Insights](11-profiling-with-unreal-insights.md) that clustering and churn reduction did not fix? If any answer is no, fix the underlying problem first. The documentation also lists stress console variables such as `gc.VerifyNoUnreachableObjects`. Run those in a test build when you trial the feature.

You can also choose when collection happens. Loading screens and level transitions are good moments for a forced collection. Measure first. A forced collection in the wrong place creates the very hitch you wanted to avoid.

## Serialization and versioning of properties

Reflected properties are saved by name. When the engine saves an asset, the serializer writes each changed property with a tag. The tag holds the property name and type. On load, the serializer matches tags to the current class layout. The tagged format survives many changes. You can add a property. You can reorder properties. You can remove a property. The loader then skips the stale tag. Renaming a property or a class is different. The loader sees an unknown tag and drops the saved value.

A 2019 commenter described the format as a wild serialization framework that lives in the engine source. The same commenter added that the editor and the engine are so intertwined that it is hard to tell which was built for the other. Treat the saved format as part of your API. Every `UPROPERTY` name in a shipped class is a contract with every asset that uses the class. [HN on Unreal's serialization framework](https://news.ycombinator.com/item?id=20534389)

Use Core Redirects for renames. A redirect tells the loader that an old name now means a new name. Redirects live in ini files. Epic documents class, struct, enum, function and property redirects. The entry below shows the shape for a property rename. Confirm the exact syntax against the documentation for your version.

```ini
; DefaultEngine.ini
[CoreRedirects]
+PropertyRedirects=(OldName="/Script/MyGame.InventoryItem.StackSize",NewName="StackLimit")
+ClassRedirects=(OldName="/Script/MyGame.OldPickup",NewName="/Script/MyGame.InventoryItem")
```

After a rename, resave the affected assets to write the new name. Delete the redirect only after every asset in every branch has been resaved. [Unreal Engine docs on Core Redirects](https://dev.epicgames.com/documentation/en-us/unreal-engine/core-redirects-in-unreal-engine)

Some changes need code. Changing a property's type or meaning breaks the saved data even with the same name. Splitting one float into a struct is one example. Converting degrees to radians is another. The standard pattern is a custom version plus a fix-up on load:

```cpp
// MyGameCustomVersion.h  (sketch; register the GUID once per project)
struct FMyGameCustomVersion
{
    enum Type
    {
        Initial = 0,
        AngleStoredInRadians = 1,
        LatestVersionPlusOne,
        Latest = LatestVersionPlusOne - 1
    };
    static const FGuid GUID;
};

// In the class that owns the data
void UTurretConfig::Serialize(FArchive& Ar)
{
    Ar.UsingCustomVersion(FMyGameCustomVersion::GUID);
    Super::Serialize(Ar);   // tagged properties load here

    if (Ar.IsLoading() &&
        Ar.CustomVer(FMyGameCustomVersion::GUID) < FMyGameCustomVersion::AngleStoredInRadians)
    {
        TraverseAngle = FMath::DegreesToRadians(TraverseAngle);
    }
}
```

The custom version must be registered with `FCustomVersionRegistration` in one translation unit. Bump the version once per format change. Never reuse a number. Keep each fix-up for as long as any old asset could still load. Save games need the same discipline. Treat a save file as an asset that players keep for years.

## Hot reload, Live Coding and corrupted objects

Changing a class layout while the editor runs is the most reliable way to damage `UObject` data. A 2024 commenter said Unreal developers widely hate the original Hot Reload. Hot Reload could corrupt in-memory `UObject` instances. Hot Reload could also corrupt serialized data that later got saved. Live Coding is built on Live++. The commenter rated Live Coding much better. The commenter warned that Live Coding can still cause the same class of problem with reinstancing turned on. A 2020 commenter reported that adding or removing members of a `UCLASS` or `USTRUCT` could fail or behave unpredictably as of UE 4.18 and 4.19. [HN on Hot Reload corrupting UObjects](https://news.ycombinator.com/item?id=38860572) · [HN on layout changes under reload](https://news.ycombinator.com/item?id=22240776)

The Live Coding documentation describes object reinstancing. With reinstancing on, the engine replaces live instances of reflected types after a structural change. Code that caches pointers to those instances must listen for the reload delegates. Without reinstancing, small changes such as edited function bodies work. Structural changes such as new members tend to crash. [Unreal Engine docs on Live Coding](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime)

A safe team rule follows from both sources. Use Live Coding for function bodies. Close the editor for any change to a header that adds, removes or retypes a `UPROPERTY`. Never save assets after a reload that touched a class layout. Restart the editor, open the asset again and save from a clean state. The tooling side of Live Coding is in [Unreal C++ idioms and tooling](05-unreal-cpp-idioms-and-tooling.md).

## Debugging walkthrough: the pointer that went bad

The symptom is familiar. A crash appears after a few minutes of play. The call stack ends inside a function on an object that looks valid. The member values are garbage. Sometimes the debugger shows `0xDDDDDDDD` or another fill pattern. Sometimes the crash moves when you add a log line.

Work through the cause in order.

1. **Find the pointer that went bad.** Read the crash location. Identify which `UObject` pointer was dereferenced. Note where that pointer is stored.
2. **Check the declaration.** Is the pointer a `UPROPERTY` member of a reflected type? If not, the collector never saw the reference. A missing `UPROPERTY` accounts for most cases.
3. **Check the owner chain.** A `UPROPERTY` only protects its target when the owner itself is reachable. A component that holds a reference keeps the target alive only while its actor lives. A `UObject` created with `NewObject` and stored only in a local variable dies at the next collection.
4. **Check captures.** Search the owning class for lambdas, timers and async callbacks that capture `this` or another `UObject` pointer. Replace raw captures with weak bindings.
5. **Check threads.** Look for task graph work, `Async` calls, HTTP callbacks and custom threads. Confirm that none of them touches `UObject` instances directly.
6. **Check destruction.** If the target is an actor, someone may have called `Destroy`. A reflected pointer to that actor becomes null after the next collection. A raw pointer keeps the old address. Use `IsValid` on reflected pointers before use.
7. **Make the failure early.** Many engine versions offer `gc.CollectGarbageEveryFrame` for stress tests. A collection on every frame turns a five-minute crash into a five-second crash. Check that your version supports the variable.

Record the fix and the stress setting in a regression note.

## Why Unreal C++ feels like a dialect

Many commenters describe Unreal C++ as its own language. A 2025 commenter used the phrase "Unreal C++ dialect with GC" directly. A 2024 commenter claimed that only two production-quality garbage-collected C++ variants exist: C++/CLI and Unreal C++. A 2023 commenter called Unreal's flavor of C++ heavily managed. The same commenter said the header preprocessing creates garbage-collected pointers plus much that a C++ developer does not expect to sign up for. A 2025 commenter observed that everything outside the renderer and platform layers lives in `UObject` and actor land. The renderer avoids normal C++ conventions in its own different way. The engine therefore holds at least two styles of C++. [HN on the Unreal C++ dialect](https://news.ycombinator.com/item?id=46206609) · [HN on garbage-collected C++ variants](https://news.ycombinator.com/item?id=40809004) · [HN on a heavily managed flavor of C++](https://news.ycombinator.com/item?id=37484600) · [HN on UObject land and the renderer](https://news.ycombinator.com/item?id=46222357)

History explains the shape. UE1 through UE3 ran gameplay in UnrealScript. UnrealScript was a managed language with garbage collection. A 2024 commenter recalled Tim Sweeney talking publicly about garbage collection and Java in that period. The commenter thought the object architecture drew on then-new language ideas. UE4 dropped UnrealScript for C++ and Blueprint. The object model, the collector and the reflection data survived the move. The macros let C++ classes carry the metadata that UnrealScript classes once carried. A 2014 commenter reviewing the UE4 source noted that the engine uses its reflection system instead of `dynamic_cast`. The `Cast<T>` template replaces RTTI for `UObject` types. [HN on the language influences behind the object model](https://news.ycombinator.com/item?id=41332289) · [HN on reflection instead of dynamic_cast](https://news.ycombinator.com/item?id=8696425)

A C++ expert should learn the dialect as a dialect. Standard habits still apply to plain structs and math. Ownership habits do not transfer. `std::unique_ptr` has no place holding a `UObject`. RAII destruction order means nothing for an object whose death the collector schedules. The [idioms chapter](05-unreal-cpp-idioms-and-tooling.md) covers containers, strings, delegates and smart pointers in the same spirit. Treat the object system as a managed runtime embedded in C++. Write the code that crosses the boundary with the care you would give to native interop in any managed language.

## Design rules to adopt

- Make every gameplay type either a `UObject` with full reflection or a plain struct with no `UObject` pointers. Avoid the half-and-half class.
- Use `TObjectPtr` for reflected members and `TWeakObjectPtr` for observers.
- Keep constructors to defaults and subobject creation.
- Treat every `UPROPERTY` name in shipped code as a save-format contract. Rename with a redirect. Retype with a custom version.
- Budget live object counts per level. Pool or batch anything that spawns per frame.
- Profile GC time in Insights before you change collector settings.
- Close the editor for header layout changes. Never save assets after a risky reload.

These rules are the handbook's synthesis of the reports above. The rules are not official Epic guidance unless a linked page says so.
