# Rendering, materials, Nanite and Lumen

[Back to the guide](index.md)

Unreal Engine 5 ships with a renderer that can produce film-quality frames. The same renderer gets the blame for blurry, stuttering PC releases. Both reputations are earned. This chapter explains the main parts of the renderer and what each one costs. It also covers when to switch each part off. The evidence comes mostly from Hacker News threads between 2024 and 2026. Practitioners in those threads argued about whether UE5 performance problems belong to the engine or to the studios that use it. Older threads from the UE4 era add context on the deferred renderer, forward shading and VR. Shader compilation stutter has its own chapter in [shader compilation and PSO stutter](12-shader-compilation-and-pso-stutter.md). Measurement has its own chapter in [profiling with Unreal Insights](11-profiling-with-unreal-insights.md).

## Start from the frame you need to ship

Pick the target hardware and the frame rate before anyone opens the material editor. A 60 Hz target gives you 16.6 ms per frame. A 30 Hz target gives you 33.3 ms. A VR headset at 90 Hz gives you about 11 ms for two eye views. The rendering features in this chapter each spend part of that budget. Some of them spend a fixed amount whatever the scene contains. Others scale with resolution, with the number of lights or with the amount of foliage on screen.

Write the budget down as a table. Give the GPU side a line for the base pass, shadows, global illumination, reflections, translucency, post-processing and upscaling. Then measure each line on the lowest hardware you intend to support. The chapter on [profiling](11-profiling-with-unreal-insights.md) shows how. The rest of this chapter helps you decide which features earn their line.

## Deferred and forward rendering

Unreal's default desktop renderer is deferred. The base pass writes surface properties into a set of render targets called the GBuffer. Lighting then runs as a separate pass that reads the GBuffer. A 2017 commenter summarized the trade. Deferred shading is more complex. Its cost stays closer to constant as you add lights. Forward rendering shades each object with its lights in one pass. The same commenter noted that Unreal used a forward path on mobile at that time. Epic was also adding forward shading as an option for VR because VR needs a shorter minimum frame time. [HN on deferred and forward rendering in UE4](https://news.ycombinator.com/item?id=15560121)

VR exposed the weakness of the deferred path first. Deferred rendering does not combine well with hardware multisample anti-aliasing. The edge-detect and temporal methods used instead looked too blurry at headset resolutions. A 2017 commenter described a trend back to forward rendering for VR with modern techniques to handle many lights. UE4 added its forward shading renderer for that reason. [HN on deferred rendering and MSAA in VR](https://news.ycombinator.com/item?id=13903633) · [Unreal Engine docs on the forward shading renderer](https://dev.epicgames.com/documentation/en-us/unreal-engine/forward-shading-renderer-in-unreal-engine)

The forward path is still there in UE5. A 2026 commenter listed it as one of the ways to mix and match features. The forward path works well on lighter hardware. Baked lighting remains an option in place of Lumen. Third parties have built other real-time global illumination systems as plugins. The same commenter warned about one limit. You cannot easily change the material and shader pipeline without overhauling the engine. [HN on mixing UE5 rendering features](https://news.ycombinator.com/item?id=48823755)

A competitive shooter shows where the forward path pays. A 2026 commenter pointed at Valorant. Riot runs a custom forward renderer in Unreal for that game. [HN on Valorant's forward renderer](https://news.ycombinator.com/item?id=48760482)

### A decision test for the renderer path

Use these questions in the first month of a project. The answers are my synthesis of the threads above. They are not reported experience from one studio.

1. Does the game target standalone VR, a mobile GPU or a very high frame rate? If yes, prototype on the forward renderer or the mobile renderer first.
2. Does the art direction depend on many dynamic lights, dynamic time of day or destructible geometry? If yes, the deferred path with dynamic global illumination is the natural fit.
3. Does the game need MSAA for thin geometry such as wires or text in the world? If yes, forward shading supports MSAA. Deferred shading usually relies on temporal methods instead.
4. Will the team modify the renderer? If yes, budget engine programmers from the start. Read [source builds and engine forks](15-source-builds-and-engine-forks.md) before you commit.

Switch the path in `DefaultEngine.ini` and verify the switch in a packaged build. The setting below is a renderer project setting. Changing the setting triggers a full shader recompile.

```ini
[/Script/Engine.RendererSettings]
; Forward shading for the desktop renderer. Requires a full shader rebuild.
r.ForwardShading=True
; MSAA only applies when forward shading is on. Check the anti-aliasing
; method setting for your engine version.
r.AntiAliasingMethod=3
r.MSAACount=4
```

Check the console variable names against your engine version. Anti-aliasing settings moved between project settings and console variables over several releases.

## Materials, material instances and shader permutations

Unreal materials are node graphs. The material editor compiles each graph to HLSL. The engine then compiles that HLSL into many shader permutations. A permutation exists for each combination of vertex factory, feature switches, quality level and platform. Artists like the editor. A 2024 commenter praised the live preview. You drag a value and see the change applied to the object in the scene almost at once. A 2020 commenter described the other side. Unreal's shader compile process was nearly undocumented for anyone writing custom shader code. [HN on the material editor's live preview](https://news.ycombinator.com/item?id=42039847) · [HN on custom shaders and the undocumented compile process](https://news.ycombinator.com/item?id=24784107)

The permutation count is the hidden cost. A 2025 commenter who had worked on AAA and AA games made a pointed argument. Shader compilation stutter shows up in engines that let artists build materials in a visual editor. Those editors generate shaders without the author seeing the implications. Engines that give artists a small set of fixed shaders rarely have the problem. The commenter named current id Tech as an example. A 2026 commenter pointed at Epic's own explanation. The material system was designed to create a near-infinite number of shader variations in response to game state. [HN on visual material editors and shader counts](https://news.ycombinator.com/item?id=45068758) · [HN on Unreal's material system and shader variations](https://news.ycombinator.com/item?id=48824941)

Treat the material graph as code with a build cost. The following rules keep the permutation count under control.

- **Build a small set of master materials.** Each master material covers one surface family such as opaque props, foliage, characters or decals. Artists create material instances from the master. They do not create new graphs.
- **Prefer parameters to static switches.** A scalar or vector parameter changes a uniform value at runtime. A static switch parameter creates a new permutation for each combination. Two static switches on one master make four permutations. Ten make 1,024 in the worst case.
- **Use material instance constants for content.** A `UMaterialInstanceConstant` asset shares the parent shader when it only changes non-static parameters. Use `UMaterialInstanceDynamic` at runtime only when gameplay code must change a value.
- **Turn off usage flags you do not need.** Each "Used with" flag on a material adds vertex factory permutations. A material used with skeletal meshes, Niagara sprites and instanced static meshes compiles for all three.
- **Review new master materials like a code change.** A technical artist or graphics programmer approves each new master. The review checks static switches, usage flags and the shading model.

A runtime material change in C++ looks like this. The pattern creates one dynamic instance per component and caches it. Do not create a new instance every frame.

```cpp
// Cache the dynamic instance once. Creating one per frame leaks objects
// and defeats batching.
void UDamageFlashComponent::BeginPlay()
{
    Super::BeginPlay();
    if (UMeshComponent* Mesh = GetOwner()->FindComponentByClass<UMeshComponent>())
    {
        FlashMaterial = Mesh->CreateAndSetMaterialInstanceDynamic(0);
    }
}

void UDamageFlashComponent::SetFlash(float Amount)
{
    if (FlashMaterial)
    {
        // A scalar parameter changes a uniform value. It does not create a
        // new shader permutation.
        FlashMaterial->SetScalarParameterValue(TEXT("FlashAmount"), Amount);
    }
}
```

Store `FlashMaterial` in a `UPROPERTY()` member. The garbage collector otherwise frees it. The chapter on [UObject reflection and garbage collection](02-uobject-reflection-and-garbage-collection.md) explains why.

## Nanite: what it solves

Nanite is Unreal's virtualized geometry system. A 2025 commenter listed its parts. Nanite builds a continuous level of detail hierarchy from clusters of triangles. It rasterizes very small triangles in software inside a compute shader. That avoids the quad overdraw hardware rasterizers suffer on pixel-sized triangles. It also defers materials. The geometry pass writes material IDs and a few geometric values. Textures and material logic are applied later. Another commenter added that Nanite includes a streaming system for geometry. It also handles batching of material draws, lighting and shadow casting. [HN on what Nanite does](https://news.ycombinator.com/item?id=42932170) · [HN on Nanite's streaming and batching](https://news.ycombinator.com/item?id=42932295) · [Unreal Engine docs on Nanite](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine)

The headline promise is that cost scales with screen resolution more than with scene complexity. In 2021 a commenter reported that colleagues had run the first demo and analysed it in RenderDoc. At a glance Nanite delivered on that promise. A 2025 commenter who worked with a UE5 graphics programmer explained the production motive. Nanite lets artists spend less time tweaking LODs and optimizing meshes. The same commenter described graphics programmers at that studio as largely tech support for artists. [HN on Nanite analysed in RenderDoc](https://news.ycombinator.com/item?id=27350830) · [HN on Nanite and artist time](https://news.ycombinator.com/item?id=44459693)

## Nanite: limits and when not to use it

Nanite has a base cost. A 2025 commenter summed up the trade. Nanite has overhead for simple scenes. It renders large complex scenes with high-quality models more efficiently and with a more stable frame rate. It is optional. Many published UE5 games do not use it. [HN on Nanite's overhead and when it pays](https://news.ycombinator.com/item?id=44452744)

Critics put numbers on the overhead. A 2024 commenter said Nanite runs at about a quarter of the hardware rate for triangles that are not one to three pixels in size. In that view the main selling point is lower artist cost. A high-quality automatic LOD built offline may strike a better balance. Another commenter in 2025 said enabling Nanite on meshes that already have good LODs causes large performance losses by itself. That commenter called Nanite a performance regression made to streamline artist workflows. A 2025 commenter who builds a Nanite-like system disagreed about where the cost lies. Raster speed is not the main bottleneck. The bigger cost is the many passes, dispatches and memory accesses in the pipeline. Material resolve after the visibility buffer adds more. [HN on Nanite rasterization cost](https://news.ycombinator.com/item?id=41461610) · [HN on Nanite against hand-made LODs](https://news.ycombinator.com/item?id=42600487) · [HN on Nanite pipeline complexity](https://news.ycombinator.com/item?id=42619418)

Foliage and thin geometry are the weak spot. The same practitioner explained that two-pass occlusion culling handles thin and aggregate geometry badly. Trees therefore perform poorly in Nanite compared with solid opaque meshes. Alpha masking is also inefficient under Nanite. A 2024 commenter pointed to Epic's own account of Fortnite. Epic modelled individual leaves as real geometry with opaque materials. That avoided masked materials altogether. A 2026 commenter said Nanite only recently gained foliage support. Another 2026 commenter found documentation for skeletal mesh support in Nanite marked experimental. [HN on Nanite foliage and masked materials](https://news.ycombinator.com/item?id=39422495) · [HN on Nanite animation and foliage support](https://news.ycombinator.com/item?id=46581857) · [HN on experimental Nanite skeletal meshes](https://news.ycombinator.com/item?id=46584856)

Mesh topology still matters. A 2026 commenter explained that long thin triangles hurt Nanite's hierarchical streaming and culling. Dense, even meshes stream and cull better. Content size also grows. A 2024 commenter described developers importing a movie-quality mesh of more than a gigabyte and enabling Nanite on it. The game never needed that fidelity. [HN on thin triangles and Nanite clusters](https://news.ycombinator.com/item?id=50197265) · [HN on oversized Nanite meshes](https://news.ycombinator.com/item?id=42178393)

### Nanite checklist

Use Nanite when most of the following hold.

- The scene has many high-polygon static meshes such as rock, architecture or photogrammetry scans.
- Authoring LODs by hand would cost more artist time than the team has.
- The target hardware is a current console or a mid-range PC GPU or better.
- The game uses Lumen or virtual shadow maps. Both work best with Nanite geometry.

Avoid Nanite or test it carefully when these hold.

- The meshes are already low-poly with good LODs. Stylized art often fits this description.
- The scene is dominated by masked foliage or thin aggregate geometry.
- The target includes mobile, standalone VR or low-end PCs.
- The disk budget is tight. Nanite meshes import at full resolution.

Test with a fixed camera path. Capture GPU time with Nanite on and off for the same content. Use `r.Nanite 0` in a development build to compare. Look at the Nanite visualization modes in the editor viewport for overdraw and cluster density. Set a per-asset policy for the source triangle count. A scanned rock does not need 50 million triangles to fill 3% of the screen.

## Lumen: software and hardware ray tracing

Lumen is UE5's dynamic global illumination and reflection system. In 2021 an Epic technical director explained in an interview that Lumen traces rays against a scene representation of signed distance fields, voxels and height fields. That design meant it needed no ray tracing hardware. A commenter quoted that interview. The early access documentation said the same thing. Software ray tracing through distance fields was the default. Hardware ray tracing gave higher quality on supporting cards. [HN quoting Epic on Lumen's scene representation](https://news.ycombinator.com/item?id=27296335) · [HN quoting the early access docs on Lumen](https://news.ycombinator.com/item?id=27296822)

The two modes trace against different data. A 2022 commenter clarified that Lumen uses software or hardware tracing for different parts of its work. Hardware ray tracing is limited to the acceleration structures the GPU supports. [HN on Lumen's software and hardware modes](https://news.ycombinator.com/item?id=30921263) · [Unreal Engine docs on Lumen](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine)

Choose the mode by target hardware and by content.

- **Software Lumen** runs on GPUs without ray tracing units. It approximates the scene with distance fields. Thin walls, small objects and mirror reflections suffer first.
- **Hardware Lumen** traces real triangles. It costs more on weak ray tracing hardware. It handles thin geometry and sharp reflections better.

The 2021 early access notes set hardware tracing requirements at NVIDIA RTX 2000 series and AMD RX 6000 series or newer. A commenter predicted that the software fallback would lose support as ray tracing cards spread. Check the current Lumen documentation for the requirements of your engine version. [HN on Lumen hardware requirements](https://news.ycombinator.com/item?id=27348068) · [HN predicting the fate of software Lumen](https://news.ycombinator.com/item?id=27347792)

Lumen accumulates lighting over several frames. A 2021 commenter noticed weird, slow fades during fast lighting changes. Another explained that many ray tracing implementations accumulate over frames for the same reason. Design gameplay with that latency in mind. A light switch that should snap the room to dark may fade instead. [HN on Lumen's lighting transitions](https://news.ycombinator.com/item?id=27346640) · [HN on multi-frame accumulation](https://news.ycombinator.com/item?id=27346663)

### What Lumen costs in shipped games

Players feel Lumen's cost when it scales down badly. A 2025 commenter described the Oblivion Remaster. Setting Lumen to its lowest level gave completely flat lighting on vegetation. That setting was needed for an acceptable frame rate on a mid-range PC. The commenter saw the same pattern in S.T.A.L.K.E.R. 2. Another commenter in the same thread pointed to Digital Foundry's analysis. The ideal hardware for that game did not exist. [HN on Lumen's low settings in the Oblivion Remaster](https://news.ycombinator.com/item?id=43973450) · [HN on the Oblivion Remaster's hardware demands](https://news.ycombinator.com/item?id=43973172)

Some well-regarded UE5 games skip Lumen. A 2025 commenter named Satisfactory. Lumen is an option in that game for players who accept its trade-offs. A 2026 commenter named Split Fiction as another title that skipped it. Both commenters treated skipping Lumen as a normal product decision. [HN on Satisfactory and Lumen](https://news.ycombinator.com/item?id=45272043) · [HN on games that skip Lumen](https://news.ycombinator.com/item?id=48607822)

The scalable fallback is baked lighting. A 2025 commenter called Lumen a relief for teams who no longer want to bake. That commenter noted light baking is still available when Lumen does not fit. Plan the fallback early. A level lit only by Lumen looks wrong with Lumen off. A level lit for both needs light maps, reflection captures and a second lighting pass by artists. [HN on falling back to baked lighting](https://news.ycombinator.com/item?id=42572889)

### MegaLights

UE 5.5 introduced MegaLights as an experimental feature. A 2024 commenter quoted the documentation. MegaLights is a stochastic direct lighting technique. It traces a fixed number of rays per pixel toward important light sources. The cost therefore depends less on the number of lights. A 2026 commenter added that MegaLights needs Lumen. Lumen in turn works best with Nanite. Treat the three as a package. Turning one off changes the others. [HN quoting the MegaLights documentation](https://news.ycombinator.com/item?id=42174990) · [HN on how the UE5 features depend on each other](https://news.ycombinator.com/item?id=48821736) · [Unreal Engine docs on MegaLights](https://dev.epicgames.com/documentation/en-us/unreal-engine/megalights-in-unreal-engine)

## Virtual shadow maps

Virtual shadow maps replace cascaded shadow maps with one very large virtual shadow texture per light. The engine allocates and renders only the pages that the camera needs. Virtual shadow maps pair with Nanite. Nanite renders the shadow pages efficiently. Non-Nanite meshes with heavy vertex animation can invalidate pages every frame. That forces re-rendering and raises the cost. The documentation for your version lists the current caching rules. [Unreal Engine docs on virtual shadow maps](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine)

The cost shows up in shipped games. A 2025 commenter pointed out that Embark turned off Nanite, Lumen and virtual shadow maps for Arc Raiders. That commenter did not hate UE5. The commenter expected Nanite and virtual shadow maps to become easy choices once newer versions and hardware caught up. A 2026 commenter used the same game to argue the opposite. Arc Raiders ran well because the studio avoided the headline features. [HN on Arc Raiders turning off UE5 features](https://news.ycombinator.com/item?id=46369000) · [HN arguing that UE5 features cause poor performance](https://news.ycombinator.com/item?id=48760482)

Shadow costs are not new. In 2017 a reader of "How Unreal Renders a Frame" noticed that UE4 rendered one shadow map per dynamic prop per light for stationary lights. Count shadow-casting lights in every lighting review. The cheapest shadow is the one a light never casts. [HN on UE4 per-object shadows](https://news.ycombinator.com/item?id=15559605)

Practical rules for virtual shadow maps follow. These rules are my synthesis.

- Turn off shadow casting on small dynamic lights. Use contact shadows or none.
- Limit world position offset on foliage that casts shadows. Animated vertices dirty shadow pages.
- Watch the page pool. The `r.Shadow.Virtual.*` console variables and the shadow visualization modes show cache behavior. Check the names in your version.
- Keep a cascaded shadow map configuration for low-end scalability levels.

## TSR, upscalers and the blur debate

Modern Unreal frames depend on temporal techniques. Lumen, virtual shadow maps, hair, dithered transparency and many post effects produce noisy or partial results each frame. A temporal pass blends them over time. Temporal Super Resolution, or TSR, is Unreal's built-in temporal upscaler. A 2025 commenter ranked the options. Plain TAA blurs the whole frame during camera rotation when it is tuned aggressively. TAA combined with temporal upscaling, which Unreal calls TSR, does better. An ML upscaler such as DLSS does better still on hardware that supports it. The same commenter explained that MSAA no longer works with the modern rendering approach. [HN on TAA, TSR and DLSS](https://news.ycombinator.com/item?id=44447570) · [Unreal Engine docs on Temporal Super Resolution](https://dev.epicgames.com/documentation/en-us/unreal-engine/temporal-super-resolution-in-unreal-engine)

Players notice the cost. A 2024 commenter said UE5 relies on temporal algorithms and upscaling for playable performance. The result looks fine for still shots. In motion it looks like vaseline smeared on the screen. A 2025 commenter said several visual effects have a hard dependency on temporal anti-aliasing. That dependency gives a blurry picture with ghosting whenever anything moves. A 2026 commenter added that TSR also suffers from ghosting and artifacts. [HN on temporal smearing in UE5](https://news.ycombinator.com/item?id=42176039) · [HN on effects that depend on TAA](https://news.ycombinator.com/item?id=45147846) · [HN on TSR ghosting](https://news.ycombinator.com/item?id=50118842)

Some critics see a deeper cause. A 2025 commenter had read several discussions about Unreal's default pipeline. In their account Epic tuned the defaults for dynamic, photorealistic lighting in complex moving scenes. That is what Fortnite needs. Most games are not like that. In that account TAA recovers performance lost in pipelines nobody optimized. Ghosting and lost detail are the price. [HN on Unreal's defaults and TAA](https://news.ycombinator.com/item?id=44446613)

Upscaler choice is project specific. A hobbyist in 2025 tried FSR in a personal project. FSR handled some cases worse than the default TAA. That commenter admitted the TAA might have been hiding a flicker bug. The lesson is general. Temporal anti-aliasing can mask problems that should be fixed at the source. [HN on comparing FSR and TAA in a project](https://news.ycombinator.com/item?id=45223602)

### An image-quality review

Run this review on a build at the lowest supported settings. It is my synthesis of the complaints above.

1. Record a fast camera pan and a strafe past foliage at the target resolution. Watch for ghosting trails behind moving characters.
2. Turn the camera quickly across thin geometry such as fences and wires. Look for shimmering and broken lines.
3. Compare the native resolution with each upscaler preset. Note the internal resolution each preset uses.
4. Turn off effects that need temporal accumulation one at a time. Find out which effect forces the blur.
5. Check the default motion blur, film grain and chromatic aberration. A 2026 commenter complained that many Unreal games ship with a laggy default motion blur turned on. [HN on bad default motion blur](https://news.ycombinator.com/item?id=48822406)
6. Give players a sharpening control and an option to turn off motion blur. Expose the upscaler and its quality mode in the settings menu.

## Mobile, VR and low-end targets

Unreal can scale down. A 2026 commenter pointed out that Fortnite is a UE5 game that runs well on phones. The commenter's point was that many studios use UE5 poorly. In 2021 a commenter expected Fortnite's move to UE5 to force wide performance scaling into the engine. [HN on Fortnite running on phones](https://news.ycombinator.com/item?id=48820259) · [HN on Fortnite driving UE5 scalability](https://news.ycombinator.com/item?id=29540583)

Scaling down takes a different renderer and different content. The mobile renderer has its own shading paths and a smaller feature set than the desktop renderer. Check the mobile rendering documentation for the defaults in your version. Treat Nanite, Lumen and virtual shadow maps as unavailable on mobile unless the documentation for your version says otherwise. Plan baked lighting, hand-made LODs and a short list of mobile master materials.

Practitioners disagree about standalone VR. A 2023 VR developer said nobody should choose Unreal for standalone VR. In their account the forward renderer lacked features on mobile VR. Deferred was untenable. A 2022 commenter saw the opposite on Quest. In their view more games squeezed more performance out of Unreal than out of the alternatives. Both may be right for different art styles. Build a vertical slice on the actual headset before choosing. [HN on Unreal for standalone VR](https://news.ycombinator.com/item?id=36439155) · [HN on Unreal performance on Quest](https://news.ycombinator.com/item?id=32089781)

Logic cost hurts more on mobile. A 2021 commenter watched non-programmer teams start quickly with Blueprints. Those teams then hit a wall on mobile. Programmers inherited a hacked-together prototype close to the deadline. Plan the [C++ and Blueprint split](04-cpp-and-blueprints.md) with the mobile CPU in mind. [HN on Blueprint prototypes hitting a wall on mobile](https://news.ycombinator.com/item?id=28094447)

## Engine failure or studio failure

The argument about UE5 performance runs through every thread in this chapter. The positions are clear enough to lay out.

### The case against the engine

Some commenters say the engine itself is at fault. A 2026 commenter put it plainly. Nearly all UE5 games suffer the same stutter problems. If studios could optimize the problem away, the engine's baseline would not show the problem in most games. A 2025 commenter blamed incentives. In their account Epic sells to studio executives. Executives want flashy headline features such as Nanite and Lumen. Consistent frame delivery matters less in that sale. A 2026 commenter used Arc Raiders as evidence. That game skipped Nanite and Lumen. Valorant replaced the renderer. Studios that care about performance avoid the big features. [HN arguing UE5 stutter is an engine limitation](https://news.ycombinator.com/item?id=48823230) · [HN on Epic's incentives](https://news.ycombinator.com/item?id=45548148) · [HN on performance-focused studios avoiding headline features](https://news.ycombinator.com/item?id=48760482)

### The case against the studios

Other commenters blame how studios use the engine. A 2025 commenter said studios want every new feature. They will not put in the effort to tune those features. The culprit is often oversized textures. A second 2025 commenter said many studios fired experienced developers. Those studios hired cheaper programmers because they believed in building games with Blueprints. A 2026 commenter put the point more directly. Teams still need a few engine programmers to use UE5 efficiently. Artists and designers can carry most development. Without engine programmers the optimization will be poor. A 2026 commenter called the performance gap a skill issue with studios shipping on time constraints. [HN on studios not tuning features](https://news.ycombinator.com/item?id=45358471) · [HN on studios replacing experienced developers](https://news.ycombinator.com/item?id=45358493) · [HN on needing engine programmers](https://news.ycombinator.com/item?id=48820678) · [HN calling it a skill issue](https://news.ycombinator.com/item?id=48840001)

### The middle position

A third group says both are true. A 2025 commenter said switching off Nanite and Lumen typically makes UE5 faster than UE4. Those features are not meant for low-end hardware or high frame rates. Another 2025 commenter said Nanite was never meant to be a silver bullet. In their view Nanite enables dense mesh streaming and high-fidelity shadows with Lumen. A reply narrowed the argument. Nanite and the upscalers are optional. Lumen is the feature that is hard to replace. A 2025 commenter called the problem a game studio leadership problem. The classic tools are still in the engine. The vendor does not advertise them. [HN on UE5 with Nanite and Lumen off](https://news.ycombinator.com/item?id=45357702) · [HN on Nanite as a deliberate trade](https://news.ycombinator.com/item?id=42568132) · [HN on which features are hard to replace](https://news.ycombinator.com/item?id=42569092) · [HN on studio leadership choices](https://news.ycombinator.com/item?id=45547457)

My reading of these threads is as follows. Defaults matter. Epic chooses defaults that favor high-end visuals and artist time. A studio that accepts the defaults inherits their cost. A studio that measures and turns features off can ship a fast UE5 game. That still requires engineers who understand the renderer. A 2026 commenter added that the renderer can be extended without a rewrite. A single new native render pass is achievable for a team that could write its own renderer. [HN on adding a native render pass](https://news.ycombinator.com/item?id=48824523)

## A feature budget review

Run this review at the end of preproduction and again at alpha. Each line is a decision with an owner.

| Feature | Question to answer | Evidence to attach |
|---|---|---|
| Renderer path | Deferred, forward or mobile? | Frame capture on target hardware |
| Nanite | Which mesh classes use it? | GPU time on and off on a camera path |
| Lumen | Software, hardware or baked? | Lumen GPU time at each scalability level |
| MegaLights | Experimental in your version? | Release notes and a test level |
| Shadows | Virtual or cascaded per scalability level? | Shadow page cache statistics |
| Anti-aliasing | TSR, TAA, DLSS, FSR, XeSS or MSAA? | Motion captures at native and upscaled resolution |
| Materials | How many master materials and static switches? | Shader count report from the cook |
| Fallbacks | What does the lowest preset turn off? | A capture on minimum spec hardware |

Write the scalability presets yourself. Do not ship Epic's defaults unchanged. Store them in `DefaultScalability.ini` with a comment that names the measured cost of each change. The tabletop exercises in [performance and content](29-tabletop-exercises-performance-and-content.md) rehearse this review with a team. [Unreal Engine docs on scalability](https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-in-unreal-engine)
