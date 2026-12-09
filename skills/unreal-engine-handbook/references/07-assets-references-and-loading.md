# Assets, references and loading

[Back to the guide](index.md)

Most Unreal performance problems that look like code problems are asset problems. A menu takes four seconds to open. A pickup spawns with a hitch. The packaged build is 30 GB larger than the content anyone remembers adding. The common cause is the reference graph. Unreal loads an asset together with every asset that the first one references through a hard reference. A careless property on one Blueprint can drag a large share of the game into memory. This chapter covers how references work. The chapter then shows how to load on purpose with the Asset Manager and `FStreamableManager`. The last sections cover how to keep the content tree clean enough for the reference graph to stay readable.

Hacker News rarely discusses `TSoftObjectPtr` by name. The threads do discuss the consequences: binary assets that resist review, packages nobody audited, Blueprint graphs that only open inside a running editor and marketplace content that bloats builds. Where this chapter gives a recommended layout or a workflow, treat it as synthesis from those reports and from the engine documentation. The chapter says so where the distinction matters.

## Hard references load everything they touch

A hard reference is any property that points directly at another asset. In C++ the property is a `UPROPERTY` of type `UObject*`, `TObjectPtr<T>` or `TSubclassOf<T>`. In Blueprint the property is any variable typed as an object or class reference. A cast node in a Blueprint graph also creates a hard reference to the class it casts to. When the engine loads the owning asset, the engine also loads every hard reference. The loader then follows the references of those assets. The process ends only when the whole closure is in memory.

The closure is the problem. Consider a player character Blueprint that casts to `BP_BossDragon` to check a damage type. The character now holds a hard reference to the boss class. The boss class references its skeletal mesh, its animation Blueprint, forty animation sequences, its materials, its textures and its sound cues. The boss has not spawned. The player is in the tutorial. The memory cost has already been paid. Multiply that pattern across a few dozen gameplay Blueprints and the main menu ends up loading half the game.

Hard references also matter for the garbage collector. A `UPROPERTY` reference keeps its target alive. One commenter listed the hazards in 2024. A raw `UObject*` member without `UPROPERTY` is invisible to the collector. A pointer captured in a lambda is also invisible. Both cases fail silently until an object disappears early. The commenter recommended `TWeakObjectPtr` or `TStrongObjectPtr` for lambda captures. A 2026 comment made the matching point about hitches: garbage collection is a leading cause of long hitches in poorly tuned games. Weak object pointers prevent a whole class of use-after-free bugs. Another commenter noted that the collector copes because most game memory sits in assets the collector never needs to scan. That property holds only while large assets stay out of the object graph you actually reach. [HN on UPROPERTY tagging and lambda captures](https://news.ycombinator.com/item?id=41350374) · [HN on garbage collection hitches and weak pointers](https://news.ycombinator.com/item?id=50591488) · [HN on why Unreal's collector copes with asset memory](https://news.ycombinator.com/item?id=40334200)

The detailed mechanics of the collector belong in [UObject reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md). This chapter cares about the loading side. Each hard reference is a load decision made at authoring time. Most teams make those decisions by accident.

## Soft references defer the decision

A soft reference stores a path instead of a pointer. `TSoftObjectPtr<T>` stores an `FSoftObjectPath` for an asset. `TSoftClassPtr<T>` does the same for a class. The owning asset can load without loading the target. The code decides later whether and when to load the target.

```cpp
UCLASS()
class AWeaponPickup : public AActor
{
    GENERATED_BODY()

public:
    // Soft: the pickup can exist in a level without loading the weapon.
    UPROPERTY(EditDefaultsOnly, Category = "Pickup")
    TSoftObjectPtr<UStaticMesh> DisplayMesh;

    UPROPERTY(EditDefaultsOnly, Category = "Pickup")
    TSoftClassPtr<AActor> WeaponClass;

private:
    TSharedPtr<FStreamableHandle> LoadHandle;
};
```

A soft pointer has three states. The path can be null. The path can be set while the target is not loaded. The path can be set while the target is in memory. `Get()` returns the object only in the third state. `LoadSynchronous()` forces the third state on the calling thread. A synchronous load is acceptable in editor tools and on loading screens. A synchronous load during gameplay blocks the game thread for as long as the disk and the decompressor need. A synchronous load is the most common way a soft reference still produces a hitch.

Soft references have costs of their own. Nothing in the editor shows a soft reference as loaded memory. A soft reference can point at an asset that the cook never includes. The cook follows soft references by default. A soft path to a deleted asset therefore surfaces as a warning in the cook log or as a null at runtime. Code that holds soft references needs a plan for each null case. The reference viewer shows soft and hard references with different line styles. Read that distinction before you trust a dependency picture.

Here is a decision test for each property. Ask whether the owning asset can ever be in memory while the target is not needed. If the answer is no, a hard reference is correct. A character and its own mesh belong together. If the answer is yes, use a soft reference and load the target on demand. A pickup and the weapon class it grants are a typical example. A UI icon for an item the player has not unlocked is another.

## Async loading with FStreamableManager

`FStreamableManager` is the engine's async loading service for soft paths. The Asset Manager owns one instance. Most projects should use that instance rather than creating their own.

```cpp
void AWeaponPickup::BeginLoadWeapon()
{
    TArray<FSoftObjectPath> Paths;
    Paths.Add(DisplayMesh.ToSoftObjectPath());
    Paths.Add(WeaponClass.ToSoftObjectPath());

    FStreamableManager& Streamable = UAssetManager::GetStreamableManager();
    LoadHandle = Streamable.RequestAsyncLoad(
        Paths,
        FStreamableDelegate::CreateUObject(this, &AWeaponPickup::OnWeaponLoaded));
}

void AWeaponPickup::OnWeaponLoaded()
{
    if (UStaticMesh* Mesh = DisplayMesh.Get())
    {
        // Apply the mesh. The handle keeps the assets resident.
    }
}
```

The handle matters. A live `FStreamableHandle` keeps the loaded assets referenced. Release the handle when the pickup no longer needs the weapon. The next garbage collection can then free the assets. Code that discards the handle immediately may watch its assets unload before use. Code that never releases the handle leaks memory for the rest of the session. Treat the handle the way you treat a lock or a file descriptor. Give the handle a clear owner and a clear release point.

Async loading runs the file reads and much of the deserialization away from the game thread. The final steps still touch the game thread. Loading many small packages at once still costs frame time. The fix is to request loads early. Request the next area's props while the player crosses a corridor. Request the boss assets when the arena door unlocks. A request made one second before the asset is needed costs nothing visible. The same request made in the frame of use causes the hitch you were trying to avoid.

One team that ported Unreal 5 to the browser described the same principle at a larger scale in 2024. Their virtual file system worked with the engine's async loading threads. The system fetched several assets in parallel. The system also learned which assets players commonly needed and fetched them ahead of time. A memory cache absorbed the latency of small recent assets. The same team described constant loading and unloading as the way their web builds kept memory under control. A browser deployment is unusual. The lesson carries over to disk: overlap the wait with something useful and predict the next request. [HN on a virtual file system that cooperates with Unreal's async loading](https://news.ycombinator.com/item?id=39388130) · [HN on streaming only what the player needs](https://news.ycombinator.com/item?id=42215254) · [Unreal Engine docs on asynchronous asset loading](https://dev.epicgames.com/documentation/en-us/unreal-engine/asynchronous-asset-loading-in-unreal-engine)

## The Asset Manager and primary assets

The Asset Manager gives a project a vocabulary for its loadable content. A primary asset is an asset the game addresses by an `FPrimaryAssetId`. The ID combines a type and a name. Examples are `Weapon:Shotgun`, `Map:Harbor` and `Character:Ranger`. Secondary assets are everything those primary assets pull in. The Asset Manager scans configured directories at startup. The scan builds a list of primary assets without loading them.

The usual pattern is a `UPrimaryDataAsset` subclass per content type. Every heavy field is a soft reference.

```cpp
UCLASS()
class UWeaponDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()

public:
    UPROPERTY(EditDefaultsOnly, Category = "Display", meta = (AssetBundles = "UI"))
    TSoftObjectPtr<UTexture2D> Icon;

    UPROPERTY(EditDefaultsOnly, Category = "Gameplay", meta = (AssetBundles = "Game"))
    TSoftObjectPtr<USkeletalMesh> Mesh;

    UPROPERTY(EditDefaultsOnly, Category = "Gameplay", meta = (AssetBundles = "Game"))
    TSoftClassPtr<AActor> ProjectileClass;

    virtual FPrimaryAssetId GetPrimaryAssetId() const override
    {
        return FPrimaryAssetId(TEXT("Weapon"), GetFName());
    }
};
```

Register the type in `DefaultGame.ini`. The exact settings syntax has changed across releases. Check the project settings UI for your engine version and copy what the UI writes.

```ini
[/Script/Engine.AssetManagerSettings]
+PrimaryAssetTypesToScan=(PrimaryAssetType="Weapon",AssetBaseClass="/Script/MyGame.WeaponDefinition",bHasBlueprintClasses=False,bIsEditorOnly=False,Directories=((Path="/Game/Data/Weapons")),Rules=(Priority=-1,bApplyRecursively=True,ChunkId=-1,CookRule=AlwaysCook))
```

Asset bundles let one definition serve two screens. The inventory screen loads the `UI` bundle. That bundle contains icons only. The game loads the `Game` bundle when the weapon is equipped.

```cpp
void UInventoryWidget::ShowWeapons(const TArray<FPrimaryAssetId>& Ids)
{
    UAssetManager::Get().LoadPrimaryAssets(
        Ids, { FName(TEXT("UI")) },
        FStreamableDelegate::CreateUObject(this, &UInventoryWidget::OnIconsReady));
}
```

The Asset Manager earns its keep in four places. Content queries no longer need a hand-maintained list. A designer drops a new weapon definition into the folder. The definition appears in the next scan. Cook rules can force a type into the build or keep the type out. Chunk assignment lets primary assets drive how the cooked content splits into pak or IoStore containers. That split feeds [patching and DLC](19-patching-dlc-and-mod-support.md). Finally, the loaded state of each primary asset becomes inspectable through the Asset Manager instead of through guesswork. [Unreal Engine docs on asset management](https://dev.epicgames.com/documentation/en-us/unreal-engine/asset-management-in-unreal-engine) · [Unreal Engine docs on referencing assets](https://dev.epicgames.com/documentation/en-us/unreal-engine/referencing-assets-in-unreal-engine)

Small projects sometimes skip the Asset Manager. A game with one level and a few dozen assets can live with hard references and a loading screen. The pattern becomes worth the setup once the game has content the player chooses: levels, characters, cosmetics, items. Introduce the Asset Manager before the content count makes the refactor expensive. The refactor cost grows with each Blueprint that hard-references a definition.

## Reading the reference graph

The editor ships three tools for the graph. Learn all three before the first memory review.

The reference viewer shows a selected asset with its referencers on one side and its dependencies on the other. Raise the search depth. Filter to hard references. Look for edges that cross feature boundaries. A UI widget that references a gameplay character is a warning. A shared function library that references a level is a bigger warning. [Unreal Engine docs on the reference viewer](https://dev.epicgames.com/documentation/en-us/unreal-engine/reference-viewer-in-unreal-engine)

The size map shows the memory and disk footprint of an asset with everything it hard-references. Run the size map on the player character, the game mode, the HUD and the main menu map. Each result should roughly match what you expect that object to need. A main menu with a total size of several gigabytes means a reference chain leaks gameplay content into the front end. The size map reports editor data. Editor-only data inflates the figures. Treat the size map as a pointer to the problem. Confirm the budget in a cooked build.

The asset audit window and the asset registry give a project-wide view. The asset registry is an index the editor builds from package headers. The registry knows dependencies, classes and tags without loading the assets. Editor tools and validators should query the registry instead of loading packages. A tool that loads every asset to inspect a property can take an hour. A registry query takes seconds. [Unreal Engine docs on the asset registry](https://dev.epicgames.com/documentation/en-us/unreal-engine/asset-registry-in-unreal-engine)

```cpp
// Editor-only: list hard package dependencies without loading anything.
IAssetRegistry& Registry =
    FModuleManager::LoadModuleChecked<FAssetRegistryModule>("AssetRegistry").Get();

TArray<FName> Dependencies;
Registry.GetDependencies(
    FName(TEXT("/Game/UI/WBP_MainMenu")),
    Dependencies,
    UE::AssetRegistry::EDependencyCategory::Package,
    UE::AssetRegistry::EDependencyQuery::Hard);
```

The dependency query API changed shape during UE5. Check the header in your engine version before you copy the call above. The [editor automation chapter](08-editor-extension-and-content-automation.md) shows how to turn a query like this into a validator that blocks bad references at submit time.

A runtime check complements the editor tools. Run `obj list class=SkeletalMesh` in a packaged development build at the main menu. Every skeletal mesh in the list is resident in memory. Ask why each one is there. `memreport -full` writes a broader snapshot to the `Saved/Profiling` folder. The [memory section of the open worlds chapter](13-open-worlds-streaming-and-memory.md) covers how to read that report.

## A debugging walkthrough: the front end that loads the game

Here is a typical investigation. The main menu takes eleven seconds to appear on a console devkit. Memory at the menu sits at 2.8 GB. The team expected about 600 MB.

Step one is to measure in a cooked build. Editor numbers include editor-only data and assets that other open tabs loaded. Launch the packaged build. Wait at the menu. Run `memreport -full` and `obj list class=Texture2D`. Sort the texture list by size. The largest entries are character textures from the third act.

Step two is to find the chain. Open the reference viewer on one of those textures in the editor. Walk the referencers upward. The chain runs texture to material instance to skeletal mesh to `BP_Act3Villain`. From there the chain reaches `BP_StoryDirector`. The story director is referenced by the game instance. The game instance loads at startup. A designer had added a cast to the villain class inside the director to check a story flag.

Step three is to cut the edge. Replace the cast with an interface call or a gameplay tag check. Neither creates a class reference. If the director truly needs the villain class, change the variable to `TSoftClassPtr` and load the class when act three begins.

Step four is to prevent recurrence. Add a validator that fails when any asset under `/Game/Core` hard-references anything under `/Game/Content/Acts`. Run the size map on the game instance after each content milestone. Record the result in the build report so the next regression is a diff, not a mystery.

The pattern generalizes. Measure in a cooked build. Find the root that is always loaded. Walk the chain. Cut the cheapest edge. Encode the rule so the chain cannot grow back.

## Redirectors and renames

Unreal assets refer to each other by package path. Renaming or moving an asset would break every referencer. The editor avoids the break by leaving an object redirector at the old path. The redirector forwards loads to the new path. Redirectors are a convenience for the moment of the move. Left in place, they become a liability. Every redirector is a small extra package. Each one can confuse source control merges. A redirector that points at a deleted asset produces confusing load warnings.

Clean redirectors deliberately. Use the content browser's fix-up action on the folder after a reorganization. The command resaves the referencers to point at the new path. Then delete the redirectors. Do the cleanup on a quiet day with exclusive checkout on the affected files. The fix-up resaves many packages. Each resaved package needs a checkout. [Unreal Engine docs on asset redirectors](https://dev.epicgames.com/documentation/en-us/unreal-engine/asset-redirectors-in-unreal-engine)

Code renames need a different tool. A C++ class or property that Blueprints use is referenced by name inside binary assets. A developer on a small team described the approach in 2023. Add a Core Redirect in configuration that maps the old class, property or function name to the new name. Then resave all affected packages to make the rename permanent. The same developer explained that their team sets every `.uasset` file to exclusive checkout in Perforce. Epic recommends that setup. Merging binary assets is close to impossible. A merge usually means opening the editor on two branches and repeating the change by hand.

```ini
[CoreRedirects]
+ClassRedirects=(OldName="/Script/MyGame.OldPickup",NewName="/Script/MyGame.WeaponPickup")
+PropertyRedirects=(OldName="/Script/MyGame.WeaponPickup.MeshRef",NewName="/Script/MyGame.WeaponPickup.DisplayMesh")
```

Keep a Core Redirect until every package that used the old name has been resaved. Removing the redirect too early turns a rename into silent data loss on the next load. [HN on exclusive checkout and Core Redirects](https://news.ycombinator.com/item?id=37512356)

## Binary assets are hard to review

Every Blueprint, material, data asset and level is a binary package. The format has consequences beyond merging. A 2023 commenter called Blueprints close to a write-only language for large teams. Reading one requires a compiled project and a running editor with the assets loaded. Diffing one needs special tooling that integrates poorly with version control. Another developer described leaving Blueprint for nearly all logic after a large refactor. That developer's team had seen a single change mark a hundred files as modified. [HN on why Blueprint assets resist review](https://news.ycombinator.com/item?id=37513912) · [HN on a team that moved logic out of Blueprint](https://news.ycombinator.com/item?id=37512438)

The binary format also blocks automation. In 2026 several developers who use coding agents with Unreal reported the same workaround. They did not rely on the official agent integrations. They added an export step that writes a text version of every Blueprint and the relevant asset data. Agents could then search the project with ordinary text tools. Edits went back through the editor's Python scripting. One commenter said the lack of text assets was the biggest gap for agent work on Unreal. [HN on exporting Blueprints to text for agents](https://news.ycombinator.com/item?id=49807897) · [HN on text versions of every Blueprint](https://news.ycombinator.com/item?id=50576105) · [HN on the missing text asset format](https://news.ycombinator.com/item?id=50575474)

The same export pays off for humans. A nightly job that dumps each data asset's properties to JSON gives code review a readable diff. The export also enables plain text search for "who references this class". Keep the export out of the source of truth. The binary asset stays authoritative. The text dump exists for search, review and tooling.

## Naming conventions and folder layout

Names are the cheapest metadata a project has. A 2016 commenter compared game asset filenames to Redis keys. A good name lets a script recover the type, the owner and the variant from the string alone. In 2018 an Unreal consultant wrote about the fixes the consultant applies to broken Unreal projects. A commenter on that article pointed out that advice such as asset naming conventions applies to any large project. The commenter's own team had used naming conventions for animation work two decades earlier. [HN on asset names as queryable metadata](https://news.ycombinator.com/item?id=11038121) · [HN on the firefighter article's lessons](https://news.ycombinator.com/item?id=16778423)

Epic publishes a recommended prefix list. Common prefixes include `BP_` for Blueprint classes, `SM_` for static meshes, `SK_` for skeletal meshes, `T_` for textures, `M_` for materials, `MI_` for material instances and `WBP_` for widget Blueprints. Many teams add texture suffixes such as `_D`, `_N` and `_ORM` to encode the channel role. That suffix habit is common community practice rather than part of Epic's list. Adopt the prefix list as published. A team-specific variant costs onboarding time and buys nothing. [Unreal Engine docs on recommended asset naming conventions](https://dev.epicgames.com/documentation/en-us/unreal-engine/recommended-asset-naming-conventions-in-unreal-engine-projects)

Folder layout matters more than prefixes for reference hygiene. Two layouts are common.

- Group by asset type: `/Game/Meshes`, `/Game/Textures`, `/Game/Blueprints`. The layout is easy to start. The layout makes ownership invisible. Deleting a feature means hunting through every folder.
- Group by feature: `/Game/Features/Grappling/` holds the Blueprint, meshes, textures and data for the grapple. Shared content lives in `/Game/Core` and `/Game/Shared`. Ownership is clear. A validator can enforce that `Core` never references `Features`.

Feature folders work better for teams above a handful of people. The second layout turns the reference rule into a path rule. A path rule is easy to check with the asset registry. Combine feature folders with [Game Feature plugins](14-ubt-uht-modules-and-plugins.md) when features need to load and unload as units.

## Marketplace and Fab asset hygiene

Bought content saves months. Bought content also arrives with its own references, its own folder layout and its own idea of quality. Commenters have warned about the visible cost for a decade. A 2015 comment predicted that heavy use of marketplace assets makes a game look like every other game that bought the same pack. A 2022 comment expected the Quixel integration to produce beautiful asset flips. A 2025 player complaint listed marketplace sameness next to shader stutter as reasons to avoid UE5 titles. [HN on marketplace assets and visual sameness](https://news.ycombinator.com/item?id=10148509) · [HN on Quixel and asset flips](https://news.ycombinator.com/item?id=30923588) · [HN from a player on marketplace sameness](https://news.ycombinator.com/item?id=45483417)

The technical costs are less visible and more expensive. A typical environment pack ships a demo map, master materials with dozens of switches, 4K textures on small props and Blueprints that reference the whole pack. One 2025 commenter noted that even buying sound effects from Fab required installing the engine and creating a project just to import the files. Plan for that friction. Do not let the import happen inside the main project. [HN on importing Fab assets](https://news.ycombinator.com/item?id=45147352)

A workable intake process:

1. Import the pack into a scratch project that matches the engine version of the game.
2. Review the pack in isolation. Open the size map on the demo map. Check texture sizes, material complexity and Blueprint references.
3. Use the editor's migrate action to copy only the assets you need into the game project. Migrate follows hard references. Inspect the migrate dialog before you accept the list.
4. Move migrated assets into your folder convention. Rename them to your prefixes. Fix up redirectors immediately.
5. Replace the pack's master materials with your own where practical. Ten packs with ten master materials multiply shader permutations. The [shader chapter](12-shader-compilation-and-pso-stutter.md) explains why that matters for stutter.
6. Record the license and the source of each pack in a manifest next to the content. Licensing questions surface at the worst moment. The [licensing chapter](24-licensing-royalties-and-the-epic-ecosystem.md) covers the terms.

Audit what ships. A 2025 commenter remembered spending a whole sprint confirming that nothing extra went into a package. The commenter observed that many current Unity and Unreal games visibly ship unused files. Run the cook with a report of what entered the build and why. Look for demo maps, test assets and editor-only content. [HN on auditing what ships](https://news.ycombinator.com/item?id=46237645)

## One file per actor

Levels used to be single binary files. Two designers could not edit the same level at the same time. World Partition introduced One File Per Actor. Each actor placed in the level saves to its own small package in an external actors folder. The level file holds the world settings and little else. Two designers can now move different props in the same map without a conflict. Source control sees many small files instead of one large file.

The change has trade-offs. A large map can contain hundreds of thousands of actor files. A medium Unreal project already holds a lot of files. One developer described 300,000 files at head and a 350 GB sync for build and cook content alone. Raw source art pushed the total past a terabyte. One File Per Actor multiplies the file count. Source control servers, sync tools and antivirus scanners all feel the difference. The file names are generated hashes. A changelist that touches 400 actor files is hard to read without the editor's changelist tooling. [HN on file counts and sync sizes in a medium Unreal project](https://news.ycombinator.com/item?id=39090598) · [Unreal Engine docs on One File Per Actor](https://dev.epicgames.com/documentation/en-us/unreal-engine/one-file-per-actor-in-unreal-engine)

Use the editor's View Changelists window or your source control integration to see actor labels instead of hashes. Keep exclusive checkout on actor files as well. Plan source control capacity before you convert a large legacy map. The [version control chapter](16-version-control-for-large-assets.md) covers server sizing and stream layout.

## Packaging, chunks and the cooked view

The cooked build is the only view of references that matters to players. The cook resolves every hard and soft reference from the maps and primary assets you include. The cook then writes packages into containers. Consoles favor packed containers for load speed. A 2024 developer of an Unreal game described a side benefit. The common pak format lets mods replace content by reference rather than by overwriting files. Mod conflicts become reference conflicts. [HN on the pak format and modding](https://news.ycombinator.com/item?id=40048159)

Container layout affects load times. A 2025 commenter explained that older games duplicated common assets across level archives. Each level then loaded as one sequential read. The trick helped spinning disks and wasted space on SSDs. Modern Unreal builds on SSD-class storage favor deduplicated containers and many small reads. Check what your target platform's storage rewards before you copy an old packaging scheme. [HN on duplicated assets for sequential reads](https://news.ycombinator.com/item?id=46137756)

Development installs and shipped builds differ by an order of magnitude. A 2025 commenter corrected a claim about The Matrix Awakens demo. The development environment with the engine, MetaHumans and city sample content might approach a terabyte. The console download was about 30 GB. The packaged PC release came in under 20 GB. Use the cooked size as the budget metric. The editor's content folder size is not the budget. [HN on development size against shipped size](https://news.ycombinator.com/item?id=43034190)

The [packaging chapter](18-packaging-cooking-and-platforms.md) covers cook settings and platform containers in depth.

## Review checklist

Use this list when you review a Blueprint, a data asset or a C++ class that adds asset properties.

- Every object or class property has a reason to be hard. The reason fits in one sentence.
- Blueprint graphs do not cast to classes from other features. Interfaces, gameplay tags or base classes in shared code replace the casts.
- Soft references load asynchronously during gameplay. `LoadSynchronous` appears only in tools, loading screens or startup.
- Each `FStreamableHandle` has an owner and a release point.
- Primary asset types are registered for every content category the player chooses from.
- The size map of the main menu, the HUD and the player character matches expectations recorded in the build report.
- No redirectors remain after a reorganization.
- Core Redirects stay until all affected packages are resaved.
- New assets follow the prefix list and the folder rule.
- Imported marketplace content went through the scratch project and the manifest.

## Exercise: cut a reference chain

Take a project you know. Pick the asset that loads first after the engine starts. Usually that asset is the game instance or the front-end map. Open the size map. Write down the total. Find the three largest contributors that the front end does not need. For each one, walk the reference viewer until you find the edge that pulls the asset in. Decide whether to replace the edge with an interface, a tag or a soft reference. Make the change in a branch. Cook. Measure memory at the menu in the packaged build. Compare the result with the number you wrote down. Then write the validator rule that would have caught the edge. The result is a smaller menu and a rule that keeps the menu small.
