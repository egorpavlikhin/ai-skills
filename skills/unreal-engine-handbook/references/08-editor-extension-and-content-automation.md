# Editor extension and content automation

[Back to the guide](index.md)

The Unreal editor is the product most of your team uses every day. Programmers spend part of the day in an IDE. Artists, designers and technical artists spend the whole day in the editor. Every minute saved in the editor is multiplied by the size of the content team. This chapter covers the ways to extend the editor and automate content work. The options run from a Blueprint button to a headless commandlet on a build agent. The chapter also covers data validation, import pipelines, procedural content generation and editor iteration speed.

The evidence on Hacker News is thinner here than for rendering or performance. Tools rarely make headlines. The comments that exist come from people who built tools for their own teams. Those comments repeat one theme: Unreal gives you every extension point you need, but each one has a learning cost. Where this chapter recommends an order of adoption, treat the order as synthesis rather than a reported consensus.

## Tools are a production investment

Tim Sweeney's account of the first Unreal editor drew a long 2018 thread. Several commenters took the same lesson from it. Tooling has an outsized effect on productivity. Few organizations spend enough on it. One commenter added a practical warning. Short agile sprints produce small work items. No single item seems big enough to justify a tool. A team that wants tools must leave room for someone to see the repeated pattern and build the fix. Another commenter remembered the cost of the original UnrealEd workflow on hardware of the day. Each playtest loaded the full game. The faster round trip of other editors felt very different. [HN on the impact of tooling](https://news.ycombinator.com/item?id=16111063) · [HN on why tool work needs autonomy](https://news.ycombinator.com/item?id=16113856) · [HN on playtest round trips in early UnrealEd](https://news.ycombinator.com/item?id=16114270)

The round trip is still the metric that matters. Measure the time from "a designer changes a value" to "the designer sees the result in play". Measure the time from "an artist exports a mesh" to "the mesh is in a level with correct materials and collision". Each tool in this chapter exists to shorten one of those loops. Pick the tool by the loop you want to shorten.

## Choose the lightest extension point

Unreal offers a ladder of extension points. Each step up adds power and cost.

1. **Editor Utility Blueprints and Editor Utility Widgets.** Designers and technical artists can build these without a compile. They run inside the editor. They suit batch operations on selected assets or actors and small panels of buttons.
2. **Python editor scripting.** The Python plugin exposes most of the editor's reflected API. Python suits batch work across many assets, import automation and glue to external tools. Python runs inside the editor or headless.
3. **C++ editor modules.** An editor module can add asset types, factories, detail panel customizations, component visualizers, viewport modes and Slate panels. C++ suits anything that changes how the editor itself behaves.
4. **Commandlets.** A commandlet is a C++ entry point that runs the editor without a window. Commandlets suit build steps and CI jobs over the whole project.

Here is a worked example. A level designer asks for a way to replace every placed lamp prop with a new lamp Blueprint. The first version is a Python script that a technical artist runs from the editor's Python console. Designers then ask to run the swap themselves. The script gains an Editor Utility Widget with a source picker and a target picker. Later the team wants the swap to run on every map before each milestone build. The same Python script now runs headless on the build agent. No step required C++. A request to draw lamp light radii in the viewport is different. That request needs a component visualizer in an editor module.

Start at the lowest rung that can do the job. Move up when the job outgrows the rung. A batch rename belongs in Python. A new asset type with a custom editor belongs in C++. A nightly check of every map belongs in a commandlet or a Python script run headless.

## Editor Utility Blueprints and widgets

Editor Utility Blueprints, often called Blutilities, are Blueprint classes that only exist in the editor. An asset action utility adds entries to the context menu for selected assets. An actor action utility does the same for actors in the level. Editor Utility Widgets build dockable panels with UMG. A technical artist can build a "snap selected props to landscape" button or a material instance batch editor in an afternoon. [Unreal Engine docs on Editor Utility Widgets](https://dev.epicgames.com/documentation/en-us/unreal-engine/editor-utility-widgets-in-unreal-engine)

These tools have limits. They share the weaknesses of Blueprint assets: binary files, awkward diffs and no text search. They also reach only what the editor exposes to Blueprint. A 2025 developer explained why they built their own interior construction tool outside the engine's tools. Unreal's drag one actor at a time workflow was too slow for interiors. The developer listed the built-in automation options as construction scripts, Blutilities and PCG. The developer found all three a poor fit for fast interior building. A 2026 indie developer described a different wall. That indie developer wanted a small editor utility that changed how viewport selection worked. The indie developer gave up after five layers of abstraction. [HN on built-in automation for interiors](https://news.ycombinator.com/item?id=43617140) · [HN on layers of abstraction behind viewport selection](https://news.ycombinator.com/item?id=48825104)

Read those reports as a boundary marker. Blutilities are good for operations on assets and actors. Blutilities are poor at changing editor interaction itself. Viewport behavior, selection and custom editing modes need C++.

## Python editor scripting

The Python Editor Script Plugin embeds a Python interpreter in the editor. The `unreal` module exposes reflected classes, the editor subsystems and asset libraries. Python is the best default for content automation. Scripts are text. Scripts diff cleanly. Scripts can run on a build agent. Technical artists often know Python from DCC tools already. [Unreal Engine docs on scripting the editor with Python](https://dev.epicgames.com/documentation/en-us/unreal-engine/scripting-the-unreal-editor-using-python)

A typical script audits textures under a folder. The script reports any texture whose size exceeds a budget for its folder.

```python
import unreal

BUDGETS = {
    "/Game/Features/Props": 1024,
    "/Game/Features/Characters": 2048,
}

registry = unreal.AssetRegistryHelpers.get_asset_registry()

def audit(folder, max_size):
    assets = registry.get_assets_by_path(folder, recursive=True)
    for data in assets:
        if data.asset_class_path.asset_name != "Texture2D":
            continue
        tex = data.get_asset()  # loads the asset; keep the folder small or filter first
        width = tex.blueprint_get_size_x()
        height = tex.blueprint_get_size_y()
        if max(width, height) > max_size:
            unreal.log_warning(f"{data.package_name}: {width}x{height} exceeds {max_size}")

for folder, size in BUDGETS.items():
    audit(folder, size)
```

The API surface moves between versions. The field `asset_class_path` replaced an older field during UE5. Check the generated stub file the plugin writes into your project's intermediate folder. The stub gives your IDE completions for the exact engine version.

Run the same script without a window on a build agent.

```shell
UnrealEditor-Cmd.exe MyGame.uproject -run=pythonscript -script="Tools/Audit/texture_budget.py" -unattended -nop4 -nosplash
```

Python also became the preferred bridge for coding agents in 2026. Several developers reported that the official agent integrations underperformed. Their working setup was simpler. They exposed the editor's Python scripting to the agent. They added an export step that writes Blueprints and asset data to plain text. The agent searched the text and wrote changes back through Python. One developer said the setup clearly beat the alternatives that developer's team tried. Another developer mentioned the Remote Control plugin as a way to drive the editor from outside for test automation. [HN on Python scripting plus text export for agents](https://news.ycombinator.com/item?id=49807897) · [HN on writing changes back through editor Python](https://news.ycombinator.com/item?id=50576105) · [HN on the Remote Control plugin for automation](https://news.ycombinator.com/item?id=47229177)

The text export idea deserves attention even without agents. A nightly export of every data asset to JSON gives you grep, diff and review. The [assets chapter](07-assets-references-and-loading.md) explains why binary assets resist those tools.

A 2023 commenter described a team that moved most Blueprint logic and some C++ logic to Python. The team reported faster development and a performance gain. The comment does not say how the team embedded Python at runtime. The stock Python plugin is an editor feature. Do not read that report as evidence that the stock plugin supports shipping gameplay code. Treat runtime scripting as a separate decision with its own plugin and its own risks. [HN on a team that moved logic to Python](https://news.ycombinator.com/item?id=37513390)

## C++ editor modules and custom asset types

Some tools must change the editor itself. Examples include a new asset type with its own editor, a custom details panel for a struct, a component visualizer that draws gizmos, a new editor mode and a Slate panel with complex state. These need an editor module.

An editor module lives in a plugin or in the game project. The module's type in the descriptor keeps it out of packaged builds.

```json
{
  "FileVersion": 3,
  "FriendlyName": "Quest Tools",
  "Modules": [
    { "Name": "QuestRuntime", "Type": "Runtime", "LoadingPhase": "Default" },
    { "Name": "QuestEditor", "Type": "Editor", "LoadingPhase": "PostEngineInit" }
  ]
}
```

```csharp
using UnrealBuildTool;

public class QuestEditor : ModuleRules
{
    public QuestEditor(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        PublicDependencyModuleNames.AddRange(new[] { "Core", "CoreUObject", "Engine" });
        PrivateDependencyModuleNames.AddRange(new[]
        {
            "QuestRuntime", "UnrealEd", "Slate", "SlateCore", "PropertyEditor", "AssetTools"
        });
    }
}
```

Keep the split strict. Runtime modules never depend on editor modules. Editor modules may depend on runtime modules. A runtime module that includes an editor header compiles in the editor and fails in the packaged build. The failure appears on the build farm days later. The [modules chapter](14-ubt-uht-modules-and-plugins.md) covers module types and loading phases in depth.

The cost of this rung is real. A 2024 commenter who came from Unity tried to draw a few lines for a component in the editor. Unity needs a few lines in `OnDrawGizmos`. Unreal needed a component visualizer in a new editor module with build script changes. Some code changes then required closing and reopening the editor. A 2025 commenter contrasted Unity's immediate mode editor GUI with Unreal's retained mode Slate framework. A 2022 commenter who wrote a lot of Slate found the declarative C++ syntax heavy with boilerplate. [HN on the cost of a component visualizer](https://news.ycombinator.com/item?id=41340549) · [HN on immediate mode against retained mode editor UI](https://news.ycombinator.com/item?id=45147966) · [HN on Slate boilerplate](https://news.ycombinator.com/item?id=31528712)

Plan for that cost. Build one editor module per tool family. Do not create one module per tool. Put shared Slate widgets and detail customization helpers in a common editor module. Let a programmer who knows Slate own that module. New tools then cost a day instead of a week.

A custom asset type needs three pieces. The runtime piece is a `UObject` subclass with the data. The editor piece is a factory that creates new instances from the content browser. The editor also needs an asset definition that names the type, picks its color and opens its editor. The asset definition API changed during UE5. Older code registers `FAssetTypeActions_Base` subclasses with the AssetTools module. Newer code can derive from `UAssetDefinitionDefault`. Check which one your engine version recommends before you write the class.

Most custom data does not need a custom asset type. A `UPrimaryDataAsset` subclass with a detail customization covers most designer data. Reach for a custom asset type only when the data needs its own editor window or its own import path.

## Commandlets for headless work

A commandlet is a `UCommandlet` subclass with a `Main` function. The editor runs the commandlet without opening a window. Commandlets fit CI steps that need full engine context. Examples include resaving packages after a Core Redirect, rebuilding derived data, checking every map for missing references and generating reports.

```cpp
UCLASS()
class UCheckMapLightingCommandlet : public UCommandlet
{
    GENERATED_BODY()

public:
    virtual int32 Main(const FString& Params) override
    {
        IAssetRegistry& Registry =
            FModuleManager::LoadModuleChecked<FAssetRegistryModule>("AssetRegistry").Get();
        Registry.SearchAllAssets(/*bSynchronousSearch=*/true);

        TArray<FAssetData> Maps;
        Registry.GetAssetsByClass(UWorld::StaticClass()->GetClassPathName(), Maps);

        int32 Failures = 0;
        for (const FAssetData& Map : Maps)
        {
            // Inspect tags first. Load the package only if the tags are not enough.
            if (!Map.TagsAndValues.Contains(FName(TEXT("LightingScenario"))))
            {
                UE_LOG(LogTemp, Error, TEXT("%s has no lighting scenario tag"), *Map.PackageName.ToString());
                ++Failures;
            }
        }
        return Failures == 0 ? 0 : 1;
    }
};
```

```shell
UnrealEditor-Cmd.exe MyGame.uproject -run=CheckMapLighting -unattended -nop4 -nosplash
```

Return a nonzero exit code on failure. The build system then fails the job without parsing logs. Prefer asset registry queries over package loads. A commandlet that loads every map on a large project can run for hours. Python run headless through the `pythonscript` commandlet covers many of the same jobs. Choose C++ when the job needs engine APIs that Python does not expose or when the job runs long enough for speed to matter. The [build farm chapter](17-build-farms-ci-and-derived-data.md) covers where these jobs sit in the pipeline.

## Data validation

Data validation catches content mistakes before they reach the build. The Data Validation plugin runs validators on save, on demand from the content browser and as part of submit checks. A validator inspects one asset and returns valid, invalid or not validated. [Unreal Engine docs on data validation](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-validation-in-unreal-engine)

There are two ways to add rules. An asset class can override `IsDataValid` to check its own invariants. A separate validator class derived from `UEditorValidatorBase` can check rules that span classes, such as folder reference rules. The validator override signatures changed during UE5. Recent versions pass an `FAssetData` and an `FDataValidationContext`. Copy the signature from the base class header in your engine version.

```cpp
// Sketch of a cross-feature reference rule. Check the base class for exact signatures.
UCLASS()
class UNoCoreToFeatureReferences : public UEditorValidatorBase
{
    GENERATED_BODY()

protected:
    virtual bool CanValidateAsset_Implementation(
        const FAssetData& InAssetData, UObject* InObject, FDataValidationContext& InContext) const override
    {
        return InAssetData.PackagePath.ToString().StartsWith(TEXT("/Game/Core"));
    }

    virtual EDataValidationResult ValidateLoadedAsset_Implementation(
        const FAssetData& InAssetData, UObject* InAsset, FDataValidationContext& Context) override
    {
        IAssetRegistry& Registry = IAssetRegistry::GetChecked();
        TArray<FName> Deps;
        Registry.GetDependencies(InAssetData.PackageName, Deps,
            UE::AssetRegistry::EDependencyCategory::Package,
            UE::AssetRegistry::EDependencyQuery::Hard);

        for (const FName& Dep : Deps)
        {
            if (Dep.ToString().StartsWith(TEXT("/Game/Features")))
            {
                AssetFails(InAsset, FText::Format(
                    NSLOCTEXT("Validation", "CoreRef", "Core asset hard-references feature content: {0}"),
                    FText::FromName(Dep)));
            }
        }
        if (Context.GetNumErrors() == 0)
        {
            AssetPasses(InAsset);
        }
        return Context.GetNumErrors() > 0 ? EDataValidationResult::Invalid : EDataValidationResult::Valid;
    }
};
```

Good validators are fast, specific and explain the fix in the message. A rule that says "invalid" teaches nothing. A rule that says "core asset hard-references feature content, replace the cast with an interface" teaches the convention. Run validators on save for cheap checks. Run the expensive checks in CI. Put a validation pass on changed assets in the pre-submit hook. The [automated testing chapter](22-automated-testing.md) covers how validation fits beside functional tests.

Start with five rules. Pick the five mistakes that cost the team the most time last milestone. Common first rules include texture sizes per folder, naming prefixes, cross-feature hard references, missing collision on placed meshes and material instances whose parent lives outside the approved master materials.

## Import pipelines: FBX, Interchange and Datasmith

Content enters Unreal through importers. The classic FBX importer served UE4 for years. UE5 introduced the Interchange framework. Interchange is a modular import pipeline with translators, pipelines and factories. Pipelines are assets. A team can author a pipeline that applies its own naming, material assignment and collision rules at import time. Interchange has been taking over more formats across UE 5.x releases. The default importer for a given format depends on your version. Check the release notes before you assume which importer runs. [Unreal Engine docs on the Interchange framework](https://dev.epicgames.com/documentation/en-us/unreal-engine/interchange-framework-in-unreal-engine)

Datasmith covers a different source: CAD, architecture and design tools. Datasmith imports whole scenes with hierarchy, metadata and materials. The archviz and industrial users described in [Unreal beyond games](26-unreal-beyond-games.md) lean on it heavily. Game teams use Datasmith less often. [Unreal Engine docs on Datasmith plugins](https://dev.epicgames.com/documentation/en-us/unreal-engine/datasmith-plugins-for-unreal-engine)

Whatever the importer, the rules for a healthy pipeline are the same.

- **Make import repeatable.** Every imported asset keeps its source path in import data. Reimport must reproduce the asset exactly. An asset that only exists because someone hand-fixed it after import will break on the next reimport.
- **Encode conventions in the pipeline.** Prefixes, folders, LOD settings, collision presets and texture compression settings belong in the import pipeline or a post-import script. They do not belong in a wiki page.
- **Validate at import.** Run the same validators on newly imported assets. Reject a 4K texture on a pebble at the door.
- **Keep source art outside the content folder.** Store DCC files in a separate depot or stream. The [version control chapter](16-version-control-for-large-assets.md) covers the layout.

A Python post-import hook is the usual glue. The editor fires import events that a startup script can subscribe to. A small script can rename the new asset, move it to the right folder and apply a preset.

## Procedural content generation

Procedural generation in Unreal has two main routes. The PCG framework is Epic's node-based system for generating content inside the engine. PCG graphs sample surfaces, filter points and spawn meshes or actors. Graphs can run in the editor to bake content or at runtime. Houdini Engine is the other route. Houdini Engine brings Houdini digital assets into the editor. A technical artist builds the generator in Houdini. Level designers then use the generator as a tool in Unreal. PCG node names and features have changed a lot across UE 5.x releases. Check the PCG documentation for your version before you build on a specific node. [Unreal Engine docs on the PCG framework](https://dev.epicgames.com/documentation/en-us/unreal-engine/procedural-content-generation-framework-in-unreal-engine)

Commenters have described both. In 2021 a commenter summarized Houdini as a package for authoring procedural generation tools such as building or level generators. Another commenter at the time noted a licensing limit. The free tier covered SideFX's official engine plugins. The Houdini Engine API for custom integrations was not free. Check current terms before you plan a pipeline around either. In 2025 a performer described a live show that generated its whole world procedurally with Unreal PCG, driven in real time from MIDI controllers. That example shows PCG at runtime rather than as a bake step. [HN on what Houdini Engine provides](https://news.ycombinator.com/item?id=26279435) · [HN on Houdini Engine licensing limits](https://news.ycombinator.com/item?id=26279895) · [HN on a live show built on Unreal PCG](https://news.ycombinator.com/item?id=44703468)

The interior builder mentioned earlier is the counterpoint. PCG fits scattering, distribution and rule-based placement over large areas. Foliage, rocks, debris, fences along splines and building facades are typical. PCG fits poorly where every placement is a deliberate design decision. Interiors, combat spaces and puzzle rooms are typical. The developer who found PCG a poor fit for interiors was making exactly that kind of space. [HN on built-in automation for interiors](https://news.ycombinator.com/item?id=43617140)

Treat a PCG graph as code. Version the graph. Review graph changes. Pin the seed for anything that ships. Decide early whether the graph runs at edit time with baked output or at runtime. Baked output costs disk space and source control churn. Runtime generation costs CPU time and makes bugs harder to reproduce. With World Partition, partitioned PCG generation can follow the grid. The [open worlds chapter](13-open-worlds-streaming-and-memory.md) covers the grid.

## Editor startup and iteration speed

The editor's startup time is a tax on everyone. A 2025 article on startup time reached the Hacker News front page. The author had found the editor building every tooltip widget at startup. Commenters quoted the numbers. In a debug engine build the tooltips cost two to five seconds of startup. A development build spent just under a second. The article also said tooltip text alone took about 1 GB of storage up to version 5.6. Commenters debated what that figure included. The broader thread turned into a debate about editor bloat. One developer said artists at the developer's company loved Unreal while developers liked it much less. The same developer blamed Epic's focus on demos and features over developer experience. [HN quoting the tooltip startup cost](https://news.ycombinator.com/item?id=45146992) · [HN questioning the tooltip storage figure](https://news.ycombinator.com/item?id=45147603) · [HN on developer experience against features](https://news.ycombinator.com/item?id=45150591)

Startup has several distinct costs. Separate them before you try to fix any of them.

- **First open of a project.** The editor compiles shaders and builds derived data. A 2025 commenter replied to a complaint about an afternoon spent opening a project. The long wait came from first-time shader compilation. Later opens took seconds. A shared derived data cache removes most of that wait for everyone after the first user. [HN on first open shader compilation](https://news.ycombinator.com/item?id=45148495)
- **Module and plugin loading.** Every enabled plugin loads its modules. Disable plugins the project does not use. The default project templates enable many.
- **Asset registry scan.** The editor scans the content folders. A large One File Per Actor map adds many files to scan.
- **Map load.** The startup map loads with everything it references. Set a small editor startup map. Do not let the editor open the largest level by default.

Profile the editor the same way you profile the game. Launch the editor with tracing enabled and open the capture in [Unreal Insights](11-profiling-with-unreal-insights.md). The startup timeline shows which modules and which assets dominate.

Iteration after startup is the bigger daily cost. C++ changes go through Live Coding. Live Coding patches the running editor with recompiled functions. Header changes, new reflected properties and new classes still need an editor restart in many cases. A 2025 commenter said a UE5 compile nearly always meant restarting the editor. A 2024 commenter warned against the old Hot Reload feature. Hot Reload could corrupt in-memory and serialized UObjects. The commenter advised leaving Live Coding's reinstancing option off for the same reason. Another 2024 developer described a smooth daily loop with Live Coding. That developer said the loop worked for 98 percent of their changes. [HN on restarting the editor after compiles](https://news.ycombinator.com/item?id=45152189) · [HN on Hot Reload corruption and Live Coding reinstancing](https://news.ycombinator.com/item?id=38860572) · [HN on a working Live Coding loop](https://news.ycombinator.com/item?id=38860726)

Data changes iterate faster than code. A 2024 commenter pointed out that designers can tune data assets while the game runs in the editor. Another commenter noted a gap compared with Unity. Unreal shows spawned actors during play in the editor. Their properties do not update live in the same way. Design data so that tuning happens in data assets and curves. Avoid tuning values that live only in a spawned actor's defaults. [HN on tuning data assets during play](https://news.ycombinator.com/item?id=42039920) · [HN on editing actors during play](https://news.ycombinator.com/item?id=41488743)

Some studios change the language. A 2025 commenter praised Hazelight's AngelScript fork of the engine. The fork adds a scripting language with fast reload. The commenter said the fork brought iteration speed to Unity levels. A fork is a large commitment. The [source builds chapter](15-source-builds-and-engine-forks.md) covers what owning an engine fork costs. [HN on the AngelScript fork](https://news.ycombinator.com/item?id=45148160)

## Building tools designers actually use

Tools fail more often from adoption than from bugs. A tool nobody opens is a cost with no return. Here is a process that works across teams. The process is synthesis, not a reported study.

1. **Watch the work first.** Sit with a designer for an hour. Count repeated clicks. Note every time the designer waits.
2. **Write the loop down.** State the current round trip in seconds. State the target.
3. **Ship the smallest version.** A Blutility button or a Python menu entry is often enough. A polished Slate panel can come later.
4. **Put the tool where the work happens.** Add context menu entries on the asset types the tool works on. Add a toolbar button in the level editor. Do not hide the tool in a menu nobody opens.
5. **Make failure safe.** Wrap changes in an editor transaction so undo works. Check out files through source control before changing them. Print what changed.
6. **Own the tool.** Name an owner. Keep a short changelog. Remove tools nobody uses.

Editor transactions deserve emphasis. A Python batch operation without a transaction cannot be undone with Ctrl+Z. Wrap the work in `unreal.ScopedEditorTransaction`. In C++ use `FScopedTransaction` and call `Modify()` on each object before changing it.

```python
import unreal

with unreal.ScopedEditorTransaction("Snap props to ground") as trans:
    actor_sub = unreal.get_editor_subsystem(unreal.EditorActorSubsystem)
    for actor in actor_sub.get_selected_level_actors():
        actor.modify()
        loc = actor.get_actor_location()
        # Placeholder: compute the ground height with a line trace in your project.
        actor.set_actor_location(unreal.Vector(loc.x, loc.y, 0.0), False, False)
```

## Review checklist

- The tool lives at the lowest rung of the extension ladder that can do the job.
- Editor-only code sits in modules of type `Editor`. No runtime module depends on an editor module.
- Batch operations run inside an editor transaction.
- Batch operations check out files through source control before saving.
- Headless jobs return a nonzero exit code on failure.
- Tools query the asset registry before loading packages.
- Validators explain the fix in their message.
- Import conventions live in the import pipeline or a post-import script.
- PCG graphs are versioned and seeds are pinned for shipped content.
- The editor startup map is small. Unused plugins are disabled.

## Exercise: measure and shorten one loop

Pick one content loop on your project. A good candidate is "artist exports a prop, prop is placed in a level with correct material, collision and LOD". Time the loop with a stopwatch for three real assets. Write down each manual step. Automate the two slowest steps with a Python post-import script. Add one validator that catches the most common mistake in the loop. Time the loop again for three new assets. Record both numbers in the tool's changelog. The numbers justify the next tool better than any argument.
