# UI, animation and audio

[Back to the guide](index.md)

This chapter covers three presentation systems that gameplay code drives every frame. The first is user interface: Slate, UMG and CommonUI. The second is character animation: Animation Blueprints, Control Rig and motion matching. The third is audio: MetaSounds and third-party middleware. The chapter also covers the Unreal Editor's own Slate UI and its startup cost. A 2025 investigation into editor launch time is the best public case study of Slate performance. Hacker News evidence is uneven across these topics. UI and editor startup have rich threads. Animation and audio have fewer. Where the chapter relies on Epic's documentation or on the handbook's own synthesis, the text says so.

## The UI stack: Slate underneath, UMG on top

Slate is Unreal's C++ UI framework. The editor and most game UI render through Slate. Slate is retained mode. Widgets persist as objects between frames. Slate builds widget trees with a declarative syntax inside C++. A developer who builds a lot in Slate found the boilerplate frustrating. That developer would rather describe the interface in a data format or an embedded script. A 2015 reader called Slate slick and highly customizable but verbose. Another noted that Slate is resolution independent. [HN on Slate's declarative C++ syntax](https://news.ycombinator.com/item?id=31528712) · [HN calling Slate slick but verbose](https://news.ycombinator.com/item?id=9696069) · [HN on Slate resolution independence](https://news.ycombinator.com/item?id=9103294) · [Unreal Engine docs on Slate](https://dev.epicgames.com/documentation/en-us/unreal-engine/slate-user-interface-programming-framework-for-unreal-engine)

Outside game development Slate gets respect. A 2026 commenter in a thread about Rust GUI toolkits called Slate a proven retained-mode approach. Slate handles IME input, accessibility, cross-platform support and GPU rendering well enough. Slate recently gained an immediate-mode adapter, according to that commenter. A 2022 commenter also noted Slate's Unicode and accessibility support. Tools built on Slate may not use those features. [HN on Slate as a proven retained-mode toolkit](https://news.ycombinator.com/item?id=50597957) · [HN on Slate Unicode and accessibility](https://news.ycombinator.com/item?id=30539388)

UMG (Unreal Motion Graphics) is the designer-facing layer. A UMG Widget Blueprint wraps Slate widgets in UObjects. Designers lay out a UMG widget visually. Designers script the widget in Blueprint. A 2024 commenter listed the alternatives studios use. Ubisoft used Scaleform, a Flash runtime, in several Assassin's Creed games. Sea of Thieves used Coherent UI, a specialized web engine. Games on vanilla Unreal use UMG. [HN on UMG and its alternatives](https://news.ycombinator.com/item?id=38841247)

CommonUI is an Epic plugin on top of UMG. Epic's documentation describes CommonUI as a toolbox for multi-layered, cross-platform UI such as Fortnite's. CommonUI adds a widget library and style data assets. CommonUI also adds input routing for focus in layered menus, platform-specific button icons and gamepad navigation. The handbook found no substantive HN discussion of CommonUI. Treat the documentation as the main source. [Unreal Engine docs on CommonUI](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-ui-plugin-for-advanced-user-interfaces-in-unreal-engine)

## What practitioners say about UMG in shipped games

Opinions on UMG for game UI are mixed. A developer at GDC 2024 said Unreal has no good UI framework for AAA games. In that developer's description of the usual workflow, a UI designer spends days in Figma. A programmer then says parts of the design are impossible to implement. The two go back and forth until something implementable exists. Another commenter praised the UI of Unreal Tournament 99. The same commenter found modern Unreal UI and UX much worse. A third commenter was more positive. UMG lags other parts of the engine. UMG still gets precise visual results more easily than most native toolkits. That commenter pointed to one gap. UMG buttons cannot have convex hit areas. [HN on the lack of a AAA UI framework](https://news.ycombinator.com/item?id=39774077) · [HN on Unreal Tournament 99's UI](https://news.ycombinator.com/item?id=39785436) · [HN on UMG's strengths and gaps](https://news.ycombinator.com/item?id=39812432)

Players notice Unreal UI defaults. A former engine programmer said right-clicking a text box in most Unreal games shows a raw Slate paste menu. A 2026 commenter complained that Unreal games often mishandle the mouse pointer. Epic's own launcher drew criticism in 2023. A user called the launcher, built with UMG, one of the most sluggish applications on the user's PC. [HN on the raw Slate context menu](https://news.ycombinator.com/item?id=48828663) · [HN on mouse pointer handling](https://news.ycombinator.com/item?id=47219011) · [HN on the launcher built with UMG](https://news.ycombinator.com/item?id=35202824)

These reports suggest a polish checklist. The handbook offers the list as synthesis:

- Override or disable the default text box context menu.
- Test mouse capture and cursor visibility on every transition between gameplay and menus.
- Test every menu with a gamepad, a mouse and a keyboard alone.
- Test focus after alt-tab, after a controller disconnect and after a modal dialog closes.

Input focus is the hard part on console. A developer porting a mobile game found that tap-anywhere controls did not translate to a gamepad. Design for focus navigation from the start. CommonUI's input routing exists for this problem. [HN on porting tap controls to gamepad](https://news.ycombinator.com/item?id=34306301)

## Where UI logic belongs

UI is the one place where Blueprint-heavy code is broadly accepted. A AAA programmer who disliked Blueprint for gameplay made an exception for UI code. UI is rarely a performance bottleneck in large 3D games. A team that moved almost entirely to C++ kept Blueprint for small bits of UI presentation logic. Another developer gave the opposite advice. Do as much as possible in C++. Expose functions for Blueprint and UMG to call. [HN on UI code as the Blueprint exception](https://news.ycombinator.com/item?id=37513903) · [HN on keeping Blueprint for UI presentation](https://news.ycombinator.com/item?id=37512438) · [HN on exposing C++ to UMG](https://news.ycombinator.com/item?id=38934667)

The two positions combine cleanly. Keep UI state and formatting rules in C++. Let UMG graphs handle layout, animation and styling. A C++ base class for a widget declares the named child widgets it needs. The Blueprint subclass provides them. The sketch below has not been compiled.

```cpp
UCLASS(Abstract)
class MYGAME_API UHealthBarWidget : public UUserWidget
{
    GENERATED_BODY()

public:
    void BindToHealth(UHealthComponent* Health);

protected:
    // The Widget Blueprint must contain a ProgressBar named HealthBar.
    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UProgressBar> HealthBar;

    // Optional child; the widget still works if the designer omits it.
    UPROPERTY(meta = (BindWidgetOptional))
    TObjectPtr<UTextBlock> HealthText;

    // Designers animate the flash in the Widget Blueprint.
    UFUNCTION(BlueprintImplementableEvent)
    void PlayDamageFlash();

private:
    UFUNCTION()
    void HandleHealthChanged(float NewHealth, float MaxHealth);
};
```

`HandleHealthChanged` runs only when the health component broadcasts a change. The widget sets the bar percentage and the text once per change. Nothing runs on idle frames.

Avoid UMG property bindings for values that change rarely. A property binding is a function that Slate evaluates on every paint. Many teams report that bindings across a large HUD add up. Check the behavior in your engine version with Unreal Insights before you rewrite working bindings. An event-driven update like the sketch above has no per-frame cost. [Unreal Insights](11-profiling-with-unreal-insights.md) shows Slate and UMG timing in the game thread.

## UI performance: invalidation and retainers

Slate repaints by walking the widget hierarchy. Epic's invalidation documentation describes three stages per paint. Slate builds the hierarchy. Slate computes layout. Slate computes paint geometry. The invalidation system caches the results. Only widgets marked dirty are recalculated. [Unreal Engine docs on invalidation in Slate and UMG](https://dev.epicgames.com/documentation/en-us/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine)

The documentation lists the cost of each invalidation type. A color or material change causes Paint invalidation. Paint invalidation is cheap. A move or resize causes Layout invalidation. Layout invalidation costs more. Adding or removing a child causes Child invalidation. Child invalidation is the most expensive type. Child invalidation is acceptable once. Child invalidation every frame becomes a bottleneck. Widgets that change every frame should be marked Volatile. Volatile widgets skip paint caching and avoid wasted cache memory.

Epic describes three tools:

- **Invalidation Box** caches the geometry of its children. Wrap static panels such as a quest log in one.
- **Global Invalidation** applies invalidation to the whole window. Enable it with the `Slate.EnableGlobalInvalidation` console variable.
- **Retainer Panel** renders its children into a texture. Retainers can redraw at a lower rate or on alternating frames. Retainers cost extra memory for the render target. Retainers also cost more when they repaint.

The documentation advises trying Invalidation Boxes first. Use retainers when draw calls are still too high, such as on low-end mobile.

A debugging loop for a slow HUD follows from these rules. The handbook offers the loop as synthesis:

1. Capture an Insights trace with Slate tracing enabled. Find the widgets that paint every frame.
2. Open the Widget Reflector from the editor's debug tools. Inspect the hierarchy depth under the HUD.
3. Replace property bindings on those widgets with event-driven updates.
4. Find code that adds and removes children each frame. Kill-feed lists and damage numbers are common culprits. Pool the child widgets. Toggle visibility instead.
5. Wrap static subtrees in Invalidation Boxes. Mark per-frame widgets such as a compass as Volatile.
6. Trace again. Compare game thread time spent in Slate.

## Worked exercise: an inventory screen that hitches on open

A team reports a 120 ms hitch when the player opens the inventory. The inventory shows 240 slots in a grid. Each slot is a Widget Blueprint with an icon, a count, a rarity border and a tooltip. Walk through the diagnosis. The steps are the handbook's synthesis of the rules above.

1. **Measure first.** Capture an Insights trace across the open. The trace shows three costs. Widget construction dominates. Synchronous texture loads for icons come second. A layout pass over the whole grid comes third.
2. **Stop building what the player cannot see.** The grid creates all 240 slot widgets on open. Only about 40 fit on screen. Replace the hand-built grid with a `UTileView`. List and tile views create entry widgets only for visible rows. List and tile views recycle entries as the player scrolls. The data source becomes an array of lightweight item objects.
3. **Stop building tooltips up front.** Each slot constructs its tooltip widget during slot construction. The editor startup investigation found the same mistake at a larger scale. Create the tooltip widget on first hover. Alternatively, share one tooltip widget across all slots and update its content.
4. **Load icons asynchronously.** Item definitions hold icons as soft references. The slot requests the icon through the streamable manager when the slot becomes visible. The slot shows a placeholder until the icon arrives. The [assets and loading chapter](07-assets-references-and-loading.md) covers soft references and async loading.
5. **Keep the screen alive.** The inventory widget is destroyed on close and rebuilt on every open. Create the inventory widget once. Hide and show it instead. Refresh only the slots whose items changed since the last open.
6. **Cache what does not change.** Wrap the static frame, the category tabs and the background in an Invalidation Box. The tile view itself changes on scroll. Leave the tile view outside the box.
7. **Trace again.** Compare the open cost against the first trace. Check memory too. A persistent widget costs memory for the whole session. That cost is usually acceptable for a screen players open often.

The same steps apply to shop screens, skill trees and server browsers. Each such screen tends to start as a direct translation of a mockup. Each grows a hitch as content teams add items.

## The editor is a Slate application

The Unreal Editor itself is built almost entirely with Slate. A 2021 commenter explained why the UE5 editor looked like UE4 with a dark reskin. Slate's macro-heavy declarative style is hard-coded, not data-driven. A real redesign of the editor would be very difficult. Experienced users also did not want a new workflow. [HN on the editor being written in Slate](https://news.ycombinator.com/item?id=27294649)

The editor's size makes startup slow. In September 2025 a developer published an investigation titled "Speeding up the Unreal Editor launch by not spawning 38000 tooltips". The HN thread drew 86 comments. The post found that setting a tooltip's text in Slate spawned a full tooltip widget immediately. That widget included sub-widgets for text layout and helper objects. A project made from the top-down template created about 38,000 tooltips at startup. Creating the tooltips took 2 to 5 seconds in a debug build. A development build took just under a second. The post estimated almost 40 MB of tooltip widgets in memory. [HN quoting the measured startup cost](https://news.ycombinator.com/item?id=45146992) · [HN quoting why each tooltip is a full widget](https://news.ycombinator.com/item?id=45147729) · [The tooltip investigation](https://larstofus.com/2025/09/02/speeding-up-the-unreal-editor-launch-by-not-spawning-38000-tooltips/)

The fix stored the text and created the widget on first access. Only one tooltip shows at a time. Lazy creation therefore costs nothing noticeable at runtime. The author measured about 0.05 ms per tooltip in debug builds. An Epic engineer later traced most tooltips to two panels. Project Settings and Editor Preferences contributed about 10,000 tooltips each. The author's pull request was not merged. Epic implemented a more general fix with a deferred tooltip wrapper class. The author expected the fix to ship in 5.8. Users on earlier versions can close those two panels in their default layout. Closing them reduces startup work right away. [HN estimating the total saving](https://news.ycombinator.com/item?id=45146964)

HN commenters drew general lessons. Several said a single shared tooltip instance is the obvious design. The UI can only show one tooltip at a time. One argued that immediate-mode GUIs avoid this class of problem by accident. An IMGUI constructs controls on demand. Setup work never runs for invisible controls. A Unity user said Unity's editor uses immediate mode and that it helps quick editor visualizations. A general programmer listed the three options. Create one instance at startup, create lazily on first use or create asynchronously. [HN on a single shared tooltip](https://news.ycombinator.com/item?id=45152260) · [HN on immediate mode avoiding the problem](https://news.ycombinator.com/item?id=45146889) · [HN on Unity's immediate-mode editor](https://news.ycombinator.com/item?id=45147966) · [HN on lazy or asynchronous creation](https://news.ycombinator.com/item?id=45147010)

The same author kept going. A follow-up in late September 2025 found the editor scanning more than 5,500 files at every launch. The scan built the list of feature and content packs for a dialog most users never open. Deferring the scan saved 1.5 to 3 seconds. A better file search function made the scan about six times faster. An August 2026 post found the editor loading 1,585 small culture data files at startup. The files existed to fill language dropdowns in three settings panels. Main thread time for that step varied from 0.4 to 10 seconds. The variation came from contention with other loading threads. Moving the load to first use cut the step to 0.2 to 0.3 seconds. [The content pack investigation](https://larstofus.com/2025/09/27/speeding-up-the-unreal-editor-launch-by-not-opening-5500-files/) · [The culture data investigation](https://larstofus.com/2026/08/16/speeding-up-the-unreal-editor-launch-again-by-not-loading-1585-files/)

The pattern repeats across all three posts. Startup code eagerly prepares UI that most sessions never show. The fix moves the work to first use. The fix accepts a small hitch on first open. Apply the same review to your own editor plugins and game UI:

- Does any widget build hidden content at startup? Build the content when the widget first becomes visible.
- Does any panel enumerate files or assets in its constructor? Defer the enumeration. Cache the result.
- Does the project's default editor layout open heavy panels? Remove them from the shared layout.

HN commenters raised other startup costs. The first launch of a project compiles shaders. Later launches open in seconds. Another user pushed back on the IDE comparison. Code changes in Unreal often require an editor restart. Startup time is therefore paid many times a day. Others called the editor bloated and wanted unused systems stripped. The [shader compilation chapter](12-shader-compilation-and-pso-stutter.md) covers the first-launch cost. The [editor extension chapter](08-editor-extension-and-content-automation.md) covers writing your own Slate tools. [HN on first-launch shader compilation](https://news.ycombinator.com/item?id=45148495) · [HN on restarts making startup matter](https://news.ycombinator.com/item?id=45152189) · [HN calling for a leaner editor](https://news.ycombinator.com/item?id=45150750)

## Animation Blueprints

An Animation Blueprint computes a pose for a skeletal mesh every frame. A 2017 commenter described the model well. Each node takes animation data and transforms it. Nodes mix sources, blend, apply transforms or simulate rigid bodies on some bones. The commenter compared the graph to functional programming over a pose type. A graphical state machine defines states and transition rules. One example rule moves from idle to run when velocity exceeds a threshold. [HN on Animation Blueprints as functional graphs](https://news.ycombinator.com/item?id=15311483) · [Unreal Engine docs on Animation Blueprints](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-blueprints-in-unreal-engine)

Animation is the area where even C++-first developers keep graphs. One skeptic of Blueprint limited its legitimate use to two areas: animation rigging and visual effects. The solo RPG developer kept Animation Blueprints in Blueprint and nearly everything else in C++. A 2022 commenter described baseline engine competence. A developer should be able to give a character a skeleton. The developer should add an Animation Blueprint whose states read character state. The developer should hook the result to input. [HN on Blueprint's strength in animation](https://news.ycombinator.com/item?id=30940258) · [HN on keeping Animation Blueprints in Blueprint](https://news.ycombinator.com/item?id=16590086) · [HN on baseline animation skills](https://news.ycombinator.com/item?id=30922885)

Structure the data flow in one direction. Gameplay code owns movement and state. The Animation Blueprint reads that state and produces a pose. The Animation Blueprint should not change gameplay state. Gameplay should not read bone transforms to make decisions. Montage notifies are the exception. A notify can signal a gameplay moment such as a sword hit window. Keep the gameplay response in C++.

Animation cost scales with character count. Recent engine versions support updating Animation Blueprints on worker threads when the graph only reads thread-safe data. The details vary by version. Check the Animation Blueprint optimization pages for your version before you rely on them. Measure animation time per character in Insights. Use update rate optimization or simpler graphs for distant characters.

## Control Rig and retargeting

Control Rig is Unreal's in-engine rigging system. Epic's documentation describes Control Rig for rigging and animating characters directly in the editor. The documentation covers modular rigging, full-body IK and spline rigging. A Control Rig component lets Blueprint drive a rig at runtime. In 2022 one commenter said procedural animation was not quite there yet. The commenter added that Control Rig was slowly improving. A 2025 contributor to an open-source VR project named Control Rig as a professional standard. That contributor's project had to match that standard in Godot without a budget. [Unreal Engine docs on Control Rig](https://dev.epicgames.com/documentation/en-us/unreal-engine/control-rig-in-unreal-engine) · [HN on Control Rig improving](https://news.ycombinator.com/item?id=30363859) · [HN on Control Rig as a professional benchmark](https://news.ycombinator.com/item?id=44043436)

Retargeting lets one skeleton's animation drive another skeleton. A 2019 commenter corrected a claim that Unreal lacked humanoid retargeting. Unreal had supported retargeting since the early UE4 days. A 2022 music video project captured faces on an iPhone. The project retargeted the capture to a MetaHuman facial rig. [HN on retargeting in early UE4](https://news.ycombinator.com/item?id=18876548) · [HN on face capture retargeted to a MetaHuman](https://news.ycombinator.com/item?id=31580783)

## Motion matching

Motion matching replaces hand-built state machines with a search. Every frame, the system searches a database of animation for the pose that best fits the character's current state and desired trajectory. Unreal ships motion matching in the Pose Search plugin. Epic's documentation presents the Motion Matching node as an alternative to state machines and blend spaces. Adding animation data improves fidelity without new transition logic. [Unreal Engine docs on motion matching](https://dev.epicgames.com/documentation/en-us/unreal-engine/motion-matching-in-unreal-engine)

HN commenters explained the limits. Motion matching is not machine learning. The system searches poses with a hand-designed cost function. The quality depends on a large amount of raw motion capture. Beating hand-made state machines requires that data. Studios plan a "dance card" of movements for actors to perform. Indie teams may not afford a capture studio. Another commenter noted that the database search cost grows with data. Motion matching also only plays back motion it has. Walking while drinking needs a separate layer if the database lacks that motion. A 2023 commenter on Alan Wake 2 named a tension that remains. Responsiveness and animation accuracy pull against each other. [HN on motion matching data requirements](https://news.ycombinator.com/item?id=26688691) · [HN on motion matching limits](https://news.ycombinator.com/item?id=26707471) · [HN on responsiveness versus accuracy](https://news.ycombinator.com/item?id=38185132)

The handbook suggests a decision test as synthesis. Use motion matching for locomotion when you have or can buy a large, consistent locomotion dataset. Use state machines and blend spaces for small casts or stylized animation. Use state machines when animators want explicit control. Many projects combine the two. Motion matching handles locomotion. Montages and state machines handle actions.

## Audio: MetaSounds and middleware

MetaSounds is Unreal 5's procedural audio system. A MetaSound is a node graph that generates or processes sound at runtime. Epic's documentation covers procedural music and templates for footsteps and weapon fire. The documentation also describes a builder API for authoring MetaSounds from Blueprint. A separate page covers scaling playback cost. A 2022 commenter named MetaSounds as a specialty area. An audio engineer could reasonably go deep there without learning the rest of the engine. [Unreal Engine docs on MetaSounds](https://dev.epicgames.com/documentation/en-us/unreal-engine/metasounds-in-unreal-engine) · [HN on MetaSounds as a specialty](https://news.ycombinator.com/item?id=31080624)

Many studios replace the built-in audio stack with middleware. A 2025 commenter listed swapping Unreal audio for FMOD or Wwise as a common engine modification. A 2026 commenter described custom engines assembled from middleware. FMOD and Wwise appear there as standard audio choices. A pre-Fortnite era team shipped with FMOD integrated into a modified engine. Licensing differs. A 2023 commenter contrasted Wwise's per-title or per-seat fees with Unreal's revenue share. [HN on swapping in FMOD or Wwise](https://news.ycombinator.com/item?id=45727476) · [HN on audio middleware in custom engines](https://news.ycombinator.com/item?id=47217796) · [HN on a team shipping with FMOD](https://news.ycombinator.com/item?id=23296649) · [HN on middleware licensing models](https://news.ycombinator.com/item?id=37488164)

Choose between built-in audio and middleware early. The handbook suggests these criteria as synthesis:

- Choose middleware when your sound designers already work in FMOD Studio or Wwise. Also choose middleware when you need the authoring tool's mixing and profiling workflow.
- Choose MetaSounds when you want procedural sound inside the engine. Also choose MetaSounds when you want to avoid another license and another plugin to upgrade with each engine release.
- Either way, keep gameplay code talking to an audio facade of your own. Gameplay posts events such as `Footstep` with a surface tag. The facade maps events to the chosen backend. Switching backends then touches one module.

Spatial audio is a further concern. A 2022 commenter believed UE5 includes a spatial audio engine. That commenter was not certain. Check the audio documentation for your version before you plan around a specific spatialization feature. [HN on spatial audio in UE5](https://news.ycombinator.com/item?id=32888162)

## Review checklist

- UI state and formatting rules live in C++. UMG handles layout, animation and style.
- HUD widgets update on events, not through per-frame property bindings.
- Lists that change often pool their child widgets.
- Static panels sit inside Invalidation Boxes. Per-frame widgets are marked Volatile.
- Menus pass gamepad, mouse and keyboard tests. Focus survives alt-tab and controller disconnects.
- Editor plugins and game UI build hidden content lazily. Nothing enumerates files in a constructor.
- Animation Blueprints read gameplay state and never write it.
- Animation cost per character is measured. Distant characters use cheaper updates.
- The motion matching decision is backed by an available capture dataset.
- Gameplay code reaches audio through a project facade. The audio backend choice is recorded.
