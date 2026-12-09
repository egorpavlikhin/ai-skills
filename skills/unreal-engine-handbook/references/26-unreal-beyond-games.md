# Unreal beyond games

[Back to the guide](index.md)

Unreal Engine now runs LED stages, car dashboards, architecture walkthroughs and robot simulators. These uses share the engine with games. They do not share the same constraints. A film stage cares about color, sync and latency to the camera. A simulator cares about determinism and sensor fidelity. A car configurator in a browser cares about download size. This chapter covers each domain and the engineering concerns specific to each one. The evidence comes from Hacker News threads between 2013 and 2026. Some participants worked on film productions, automotive software, simulation startups and web ports of the engine.

## Why other industries adopted a game engine

Commenters describe a gradual spread. A 2021 commenter noted that Unreal had moved into film and into dashboard style visualization. A 2025 commenter listed architectural visualization, film backgrounds and industrial visualization. A 2026 commenter added space flight and automotive. The common thread is photorealistic rendering in real time with a mature editor. A 2022 commenter predicted that 3D engines would become general tools the way 3D graphics cards once did. [HN on Unreal in specialized domains](https://news.ycombinator.com/item?id=26696511) · [HN on uses outside games](https://news.ycombinator.com/item?id=42566626) · [HN on space flight and automotive](https://news.ycombinator.com/item?id=47511101) · [HN on engines as general tools](https://news.ycombinator.com/item?id=30923399)

The money changed in 2024. Epic introduced seat pricing for companies outside games with more than one million dollars of annual revenue. The [licensing chapter](24-licensing-royalties-and-the-epic-ecosystem.md) covers the terms. Classify each non-game project before work starts.

Team shape differs from a game studio as well. A non-game project often has one Unreal specialist inside a team of domain experts. The specialist becomes a single point of failure. Write down every engine setting, plugin and build step the project relies on. Pair a second engineer with the specialist early. The rest of this handbook still applies. The [packaging chapter](18-packaging-cooking-and-platforms.md) and the [build farm chapter](17-build-farms-ci-and-derived-data.md) matter as much for a simulator as for a game.

## Virtual production and in-camera VFX

In-camera VFX puts the final background on set. A 2026 commenter explained the distinction. Traditional VFX happen in post. In-camera VFX show the CG environment on giant LED screens while the camera rolls. Unreal typically drives those screens. The LED wall also lights the actors. The cinematographer gets correct light instead of green spill to clean up later. The downside is commitment. The CG is fixed at the moment of the shot. [HN on in-camera VFX](https://news.ycombinator.com/item?id=46703274)

The environment must be a real 3D scene. A 2026 commenter corrected a claim that the backgrounds are AI generated. The background has to react to camera movement to create parallax. That requirement rules out flat video. The engine renders the view from the tracked camera position on the part of the wall the camera sees. Another commenter noted an alternative. A programmed camera dolly can replay a known move against a prerendered background. That approach gives better image quality. It also removes the freedom to change the shot on set. [HN on why the stage needs 3D scenes](https://news.ycombinator.com/item?id=49158907) · [HN on prerendered backgrounds](https://news.ycombinator.com/item?id=46704692) · [HN on flexibility versus quality](https://news.ycombinator.com/item?id=46705713)

The Mandalorian made the technique famous. A 2021 commenter described the 20 foot high, 270 degree LED wall that rendered environments in Unreal. The engine's role after the first season is disputed. A 2024 commenter quoted ILM's pages. StageCraft used Unreal for real time rendering in season one. Season two used ILM's own engine called Helios. Another commenter in the same thread insisted that StageCraft is Unreal. A third replied that StageCraft was Unreal and no longer is. A 2023 commenter agreed that ILM moved to a custom engine. A 2026 commenter added a detail from production. Everything behind the actors in frame was often green. The rest of the volume served as a low resolution lighting reference. [HN on the Mandalorian LED wall](https://news.ycombinator.com/item?id=26696626) · [HN quoting ILM on season two](https://news.ycombinator.com/item?id=39295773) · [HN on StageCraft being Unreal](https://news.ycombinator.com/item?id=39295813) · [HN on StageCraft moving away](https://news.ycombinator.com/item?id=39295964) · [HN on ILM's custom engine](https://news.ycombinator.com/item?id=37057336) · [HN on green behind the actors](https://news.ycombinator.com/item?id=46703773)

Virtual production spread to studios of all sizes. A 2023 commenter named several companies running LED volumes for Star Wars series. A 2021 commenter described BBC football programs filmed with a virtual studio built in Unreal. A 2022 commenter highlighted DMX support. DMX lets live stage lighting and Unreal lighting work together. A 2024 commenter pointed at Unreal's multi-user editing. Several operators can change one scene on a stage at the same time. [HN on LED volume studios](https://news.ycombinator.com/item?id=37326758) · [HN on BBC virtual studios](https://news.ycombinator.com/item?id=26698457) · [HN on DMX in virtual production](https://news.ycombinator.com/item?id=33765542) · [HN on multi-user editing](https://news.ycombinator.com/item?id=41377615)

### Engineering concerns on an LED stage

An LED stage is a distributed rendering system. Unreal's nDisplay system runs the project on several networked computers. Each computer drives part of the display surface. nDisplay calculates each screen's view frustum from the physical layout. The outputs must stay in sync. See [Unreal Engine docs on nDisplay](https://dev.epicgames.com/documentation/en-us/unreal-engine/rendering-to-multiple-displays-with-ndisplay-in-unreal-engine).

Plan the stage around four constraints. The list is my synthesis. Confirm each point with your stage integrator.

- **Frame lock.** Every render node must present the same frame at the same moment. A torn seam between two wall sections ruins a shot. Use hardware sync on the GPUs. Feed the same reference signal to the LED processors and the camera.
- **Latency.** The camera tracking system reports a pose. The engine renders the inner frustum for that pose. The LED wall displays the result. Each stage adds delay. Fast camera moves expose the delay as a lagging background. Measure the full loop and design moves within the budget.
- **Frame time stability.** A game tolerates an occasional slow frame. A stage does not. A hitch during a take costs the take. Disable runtime shader compilation on stage machines. Warm every shader and pipeline state before the shoot day. The [shader compilation chapter](12-shader-compilation-and-pso-stutter.md) covers precaching.
- **Color.** The wall is a light source for the actors. The camera records the wall. Calibrate the wall and manage color through the whole chain. A mismatch between engine output and camera response shows up as a color cast in the edit.

### Exercise: a hitch on shoot day

The scenario below is a failure recovery exercise. The details are invented. The method applies to any stage.

The crew reports a visible stall in the background twice per hour. The stall lasts about a quarter of a second. The stall happens on one wall section only. Start with the logs of the render node that drives that section. Look for shader compilation messages at the stall times. A match points at a material variant that the warm-up pass missed. Add the material to the warm-up level and rebuild the pipeline cache.

If the logs show no compilation, capture a trace with Unreal Insights during the next take. Look for a long frame on the game thread. Garbage collection and asset loading are common causes. A level streaming request triggered by an operator change is another. Move loads to the setup period between takes. Schedule garbage collection at a moment the crew controls.

If the trace shows a clean frame, the cause sits outside the engine. Check the sync signal and the network between nodes. A node that misses frame lock for one frame produces a stall on its section only. Record each finding in the stage log. The next production starts from that log.

Version control matters more on a stage than in a game studio. The stage team changes the scene during the shoot. Lock the scene before the shoot day. Record every change made on set as a reviewed changelist. Keep a known good build that the team can roll back to in minutes. The [team workflow chapter](27-team-workflow-and-production.md) covers branch policy.

Platform support is narrower than for games. A 2023 commenter in the VFX industry said Windows workstations entered studios largely for VR and virtual production. Unreal works best on Windows for that work. Most VFX pipelines run on Linux. Expect a mixed fleet. Budget for tooling that spans both. [HN on Windows in VFX studios](https://news.ycombinator.com/item?id=34215624)

## Film and television final pixels

Rendering final frames in Unreal remains contested. A 2026 thread followed a director's claim that Unreal was a step backwards for film. One commenter argued that a game engine cuts corners for real time speed. Film can afford hours per frame. Another replied that productions use the engine offline for final renders. Large studios run Unreal on their render farms at high quality. Smaller houses make do with less. A third said some shows use Unreal for final renders mainly because they cannot afford anything else. A fourth pointed at VFX videos where Unreal serves as a draft that gets replaced before release. [HN on game engine shortcuts in film](https://news.ycombinator.com/item?id=46703139) · [HN on offline rendering with Unreal](https://news.ycombinator.com/item?id=46703212) · [HN on budget productions](https://news.ycombinator.com/item?id=46703155) · [HN on Unreal as a draft](https://news.ycombinator.com/item?id=46703145)

The economics explain much of the adoption. A 2026 commenter blamed squeezed VFX budgets and directors who change their minds weekly. Real time iteration absorbs those changes. A commenter with two decades on Hollywood productions described a different motive. VFX houses used Unreal to cut costs while billing as before. Both points can be true at once. [HN on deadlines and iteration](https://news.ycombinator.com/item?id=46703390) · [HN from a film veteran on costs](https://news.ycombinator.com/item?id=46704890)

Early pipelines were rough. A 2023 commenter described studio work on a Rogue One sequence with the droid K-2SO. The team rendered only some shots in Unreal. One reason was staffing. Only one lighting artist knew the Unreal pipeline. Unreal was still awkward to fit into the studio's pipeline. Another 2023 commenter said studios used Unreal mostly early in the pipeline. That commenter named previs and on-set motion capture at large houses. [HN on Unreal in a Rogue One sequence](https://news.ycombinator.com/item?id=35214201) · [HN on Unreal in previs and mocap](https://news.ycombinator.com/item?id=37057678)

For offline output use the Movie Render Queue and the Movie Render Graph. These tools batch render sequences with higher quality settings than real time play. They support high quality motion blur and 16-bit linear output. See [Unreal Engine docs on the movie render pipeline](https://dev.epicgames.com/documentation/en-us/unreal-engine/movie-render-pipeline-in-unreal-engine).

Treat a film render node like a build machine. Pin the engine version for the whole show. Store render presets in source control. Render from the command line on the farm. A sketch follows. Check the exact flags for your engine version.

```bash
UnrealEditor-Cmd.exe "D:/Show/Show.uproject" /Game/Maps/Sh010 \
  -game -MoviePipelineConfig="/Game/Render/Presets/Final_EXR.Final_EXR" \
  -windowed -resx=1280 -resy=720 -log -unattended -nosplash
```

## Architecture visualization

Twinmotion is Epic's entry point for architects. A 2026 commenter described the workflow. Model the geometry in SketchUp, Blender or another tool. Import the model into Twinmotion. Texture the model, place lights and walk around. VR headsets work natively. The commenter described Twinmotion as free for personal and small commercial use. Check the current terms. In 2026 Epic reportedly separated Twinmotion from the Unreal subscription. [HN on Twinmotion for archviz](https://news.ycombinator.com/item?id=49107497) · [Twinmotion](https://www.twinmotion.com/)

Teams that outgrow Twinmotion import into Unreal through Datasmith. Datasmith brings whole scenes from tools such as Revit, SketchUp Pro, 3ds Max, Rhino and Archicad. Datasmith also handles CAD and IFC formats. See [Unreal Engine docs on Datasmith](https://dev.epicgames.com/documentation/en-us/unreal-engine/datasmith-plugins-for-unreal-engine).

Data flows one way in most archviz pipelines. A 2026 architect warned that converting models back into CAD for construction drawings takes a lot of time. Keep the CAD or BIM model as the source of truth. Treat the Unreal scene as a derived artifact. Re-import on each design revision. Never let designers fix geometry inside Unreal. Fixes in Unreal vanish on the next import. [HN on converting models back to CAD](https://news.ycombinator.com/item?id=49105122)

Plan the re-import as an automated job. Give each imported scene a stable folder. Keep hand made materials and lighting in a separate level. Load the imported geometry as a sublevel or a level instance. A re-import then replaces geometry without touching the hand authored work. The [editor automation chapter](08-editor-extension-and-content-automation.md) covers scripting such jobs.

Archviz projects also mix scanned data with design data. A 2023 commenter described an architecture firm and Epic releasing a sample project. The sample combined a model of a planned building with a drone lidar scan of the building that was built. A 2026 commenter described photogrammetry sets for archviz. [HN on the Habitat 67 sample](https://news.ycombinator.com/item?id=36037254) · [HN on photogrammetry in archviz](https://news.ycombinator.com/item?id=49121483)

## Automotive

Unreal runs inside cars. A 2026 commenter said Unreal found a market in embedded automotive interfaces. Rivian, Volvo and Ford came up as examples. Cars now show an interactive 3D model of the vehicle. The driver taps a door to unlock that door. A 2024 commenter described a Volkswagen software platform. The platform used Android Automotive without Google services. The 3D model of the car on the settings screens came from Unreal. A 2025 commenter called a game engine in a dashboard silly. [HN on Unreal in car interfaces](https://news.ycombinator.com/item?id=46978150) · [HN on Unreal in a Volkswagen platform](https://news.ycombinator.com/item?id=40824894) · [HN on game engines in dashboards](https://news.ycombinator.com/item?id=42680442)

An in-car interface has constraints that games do not. The interface must start fast after the car wakes. The interface must run for hours without a leak. The hardware is fixed for the life of the car. The software needs safety review where it touches vehicle functions. My recommendations follow. Keep the Unreal scene purely presentational. Route every vehicle command through a separate service that owns the safety logic. Budget memory by hand. Test soak runs of a full day on target hardware. The [profiling chapter](11-profiling-with-unreal-insights.md) covers memory tracing.

Car makers also use Unreal for marketing and engineering visualization. A 2024 commenter described a BMW digital twin demo. Users could select individual parts and remove them from the car. Car configurators are a common product. Configurators lead straight into the streaming question below. [HN on a BMW digital twin](https://news.ycombinator.com/item?id=41893026)

## Simulation, digital twins and robotics

Unreal has served robotics for years. A 2026 commenter questioned a startup's claim to be the first game engine for robotics. The commenter noted that Unreal, Unity and the Bullet physics engine had served robotics for over a decade. [HN on game engines in robotics](https://news.ycombinator.com/item?id=48533239)

AirSim is the best known example. Microsoft Research released AirSim in 2017 as a drone simulator built on Unreal. AirSim later added cars and city environments. A 2017 commenter summarized the car release. Users could download binaries and call Python APIs within minutes. A member of the AirSim team warned about hardware. Moderate Unreal environments could need GPUs with at least 4 GB of memory. Microsoft later archived the open source AirSim project in favor of a successor called Project AirSim. The original code remains available without further updates. See [Microsoft's AirSim project page](https://www.microsoft.com/en-us/research/project/aerial-informatics-robotics-platform/). [HN on AirSim as an Unreal plugin](https://news.ycombinator.com/item?id=13654527) · [HN on AirSim adding cars](https://news.ycombinator.com/item?id=15695242) · [HN from the AirSim team on GPU needs](https://news.ycombinator.com/item?id=13653207)

CARLA is the main open source driving simulator on Unreal. A 2017 commenter praised CARLA for releasing its art assets for free. Other projects fill niches. A 2019 commenter recommended DroneSimLab for software in the loop control of several drones. [HN on CARLA's free assets](https://news.ycombinator.com/item?id=15722258) · [HN on DroneSimLab](https://news.ycombinator.com/item?id=21006039)

### Engineering concerns in simulation

Physics fidelity is the first concern. A 2019 commenter suspected AirSim used Unreal's default vehicle model. The commenter judged that model sub-par. Accurate vehicle physics is hard. Manufacturers use proprietary and expensive systems. Plan to couple Unreal to an external dynamics model for serious work. Let Unreal render and handle sensors. Let the dynamics model own the vehicle state. [HN on vehicle physics in AirSim](https://news.ycombinator.com/item?id=21005907)

Time is the second concern. A 2020 developer fixed a timestamp problem in the AirSim ROS wrapper. Stereo camera images arrived with unsynchronized timestamps. The developer also changed the plugin to produce denser image timestamps when the simulation ran slower than real time. A 2022 indie developer described a related issue in a vehicle game. That developer used Unreal's physics substepping. The developer kept a fixed timestep change ready for a future rewind and replay system. Simulation needs a clock that the test harness controls. [HN on AirSim timestamp sync](https://news.ycombinator.com/item?id=24337468) · [HN on substepping and fixed timesteps](https://news.ycombinator.com/item?id=32936276)

Unreal can run with a fixed frame rate. The settings below are a sketch. Verify names against your engine version.

```ini
; Config/DefaultEngine.ini
[/Script/Engine.Engine]
bUseFixedFrameRate=True
FixedFrameRate=30.000000
bSmoothFrameRate=False
```

```bash
# Run a packaged simulator with a fixed step and no window, on a render-capable GPU.
./MySim.sh -benchmark -fps=30 -RenderOffscreen -unattended -nosound -log
```

A fixed frame rate makes each frame advance simulated time by the same step. The wall clock may run faster or slower than simulated time. Physics substepping and asynchronous work can still break determinism. Run the same scenario twice and compare sensor outputs before trusting a regression test. The [automated testing chapter](22-automated-testing.md) covers harness design.

Synthetic data is the third use. Commenters in 2025 described training data generated in Unreal. One commenter personally built several datasets in Unreal Engine. Another expected new model modules to train on limited data from Unreal and from the field. Ground truth comes cheap in a renderer. Segmentation masks can come from the custom depth stencil buffer. Depth comes from the scene depth. Bounding boxes come from actor bounds. Randomize lighting, materials and camera parameters to cover the domain. [HN on building datasets in Unreal](https://news.ycombinator.com/item?id=43922366) · [HN on training with Unreal data](https://news.ycombinator.com/item?id=42719452)

### Design: a synthetic data capture job

A capture job turns a scene into labeled images. The design below is my synthesis. Build the job as a command line run of a packaged build. Give the run a scenario file with a random seed. The seed controls the camera path, the lighting, the weather and the material swaps. Each frame writes a color image, a depth image and a segmentation image. Write labels in a format the training team already uses. Record the engine version, the scenario file and the seed with every dataset. A dataset without that record cannot be regenerated.

Validate the labels before training. Render a small batch. Overlay the masks on the color images. Inspect a sample by eye. Check that translucent materials, particles and foliage get the right label. Those three cases cause most label errors in a rasterized scene.

Real world terrain is the fourth concern. Cesium for Unreal streams 3D Tiles into the engine. A 2025 commenter at a civil engineering startup placed drone captured construction sites into Unreal with Cesium. A 2021 commenter noted that streaming large areas was not something Unreal handled out of the box at the time. Another explained the 3D Tiles format as a tree of JSON files that point to models. A 2023 project linked Google's photorealistic 3D tiles to Unreal through the same plugin. [HN on drone capture in Unreal with Cesium](https://news.ycombinator.com/item?id=42565614) · [HN on large area streaming in 2021](https://news.ycombinator.com/item?id=26700405) · [HN on the 3D Tiles format](https://news.ycombinator.com/item?id=26698474) · [HN on Google 3D tiles in Unreal](https://news.ycombinator.com/item?id=36001717)

Digital twin work often comes down to tool choice. A 2026 developer building autonomous drone flights weighed Unreal against NVIDIA Omniverse. Another 2026 developer was building a digital twin with a trainer and trainee mode in Unreal. Choose by the dominant need. Pick Unreal for visual fidelity and interactive training. Pick a robotics simulator with a physics focus when contact dynamics matter more than pixels. [HN on Unreal versus Omniverse for drones](https://news.ycombinator.com/item?id=47314143) · [HN on a digital twin trainer in Unreal](https://news.ycombinator.com/item?id=47600300)

## MetaHuman

MetaHuman is Epic's framework for realistic digital humans. Epic's documentation lists MetaHuman Creator for building characters inside Unreal Engine. MetaHuman Animator generates animation from captured footage. Support also extends to Maya, Houdini and Unreal Editor for Fortnite. See [the MetaHuman documentation](https://dev.epicgames.com/documentation/en-us/metahuman/metahuman-documentation).

Early reactions were mixed. In 2021 one commenter called MetaHuman a Hollywood actor generator. The commenter wanted aging, skin conditions and imperfect teeth. Another commenter compared MetaHuman to a competitor whose faces looked more alive in video. Teams that need ordinary looking people should budget for custom sculpting on top of the generator. [HN on MetaHuman's idealized faces](https://news.ycombinator.com/item?id=26191391) · [HN comparing digital human tools](https://news.ycombinator.com/item?id=26193065)

The license changed in 2025. Press coverage of UE 5.6 reported that MetaHumans may be used in other engines and creative tools. Check the [MetaHuman license](https://www.metahuman.com/en-US/license) before shipping a MetaHuman outside Unreal.

Digital humans are expensive at runtime. Each MetaHuman carries detailed grooms, facial rigs and several levels of detail. Plan crowd scenes with lower detail levels. Profile the facial animation cost per character on target hardware.

## Pixel Streaming

Pixel Streaming runs Unreal on a server and streams the frames to a browser. Epic's documentation describes video and audio sent over WebRTC. The viewer interacts through keyboard, mouse, touch or a custom web interface. A signalling server, a matchmaker and a selective forwarding unit live in a separate infrastructure repository. See [Unreal Engine docs on Pixel Streaming](https://dev.epicgames.com/documentation/en-us/unreal-engine/pixel-streaming-in-unreal-engine).

Every viewer needs GPU time. A 2024 commenter ran Unreal Pixel Streaming deployments at scale on a large fleet of GPU servers. A 2023 developer wanted to leave Pixel Streaming for a Rust and WebGPU client. A 2024 commenter called streaming expensive for car configurators. The cost model is the core design decision. Count concurrent viewers. Multiply by GPU instances per viewer. Compare that number with the revenue each session earns. [HN on Pixel Streaming at scale](https://news.ycombinator.com/item?id=39838252) · [HN on leaving Pixel Streaming](https://news.ycombinator.com/item?id=35046285) · [HN on streaming cost for configurators](https://news.ycombinator.com/item?id=39387502)

Design a Pixel Streaming service with these rules. The list is my synthesis.

- Start instances before users arrive. A cold Unreal process takes too long to load for a web visitor.
- Cap session length. Return idle instances to the pool.
- Restart each instance after a session. A fresh process avoids state leaking between users.
- Treat every input message from the browser as untrusted. Validate custom messages on the Unreal side.
- Place servers near users. WebRTC latency grows with distance.

A 2024 developer offered both options for a scanned heritage site. Visitors could stream the Unreal version or download it. Offering both lets the audience pick between bandwidth and wait time. [HN on a streamed Unreal heritage project](https://news.ycombinator.com/item?id=41854040)

## Web targets

Unreal's web story has turned twice. In 2013 Mozilla and Epic showed Unreal Engine 3 running in Firefox through asm.js. A commenter at the time noted the significance. UE3 was a current AAA engine. Earlier browser demos used much older engines. UE4 shipped an HTML5 target. A 2015 commenter cited Mozilla's posts on Unity 5 and UE 4.7 running without plugins. [HN on UE3 in the browser in 2013](https://news.ycombinator.com/item?id=5451989) · [HN on UE 4.7 in the browser](https://news.ycombinator.com/item?id=9199278)

Epic then stepped back. Commenters from a web porting startup said Epic deprecated HTML5 export around UE 4.23 and 4.24. Epic moved the code to a community repository. A 2024 commenter added that the community fork was later abandoned. Another said Epic abandoned web export because the web platform lacked the features Epic needed. Unity kept its WebGL target. [HN on the deprecation of HTML5](https://news.ycombinator.com/item?id=30925351) · [HN on Unity keeping web export](https://news.ycombinator.com/item?id=30030524) · [HN on the abandoned community fork](https://news.ycombinator.com/item?id=40918975) · [HN on why Epic dropped web export](https://news.ycombinator.com/item?id=39412909)

Third parties now port UE5 to WebGPU. In 2024 a founder of Wonder Interactive described several years of work porting Unreal to WebGPU and WebAssembly. The company started with UE4 and moved to UE5. Asset streaming was central to the approach. In 2025 another company working on Unreal in the browser described a custom WebGPU RHI for UE5. The demos then ran in Chromium based desktop browsers and on some Android phones. Commenters stressed that this support is not upstream in Epic's engine. [HN from Wonder Interactive's founder](https://news.ycombinator.com/item?id=40100414) · [HN on a custom WebGPU RHI](https://news.ycombinator.com/item?id=44584988) · [HN on the port being third party](https://news.ycombinator.com/item?id=40100104)

The limits are real. A 2024 commenter noted that Nanite's software rasterizer needs 64-bit atomics. WebGPU did not offer the features that Lumen and Nanite need at the time. Download size is the other limit. A 2024 commenter tried a UE5 car configurator on WebGPU. The page loaded a 117 MB WebAssembly binary and hundreds of tiny files. Another commenter called the whole idea overkill. Most engine features become dead weight in a browser. [HN on Nanite needing 64-bit atomics](https://news.ycombinator.com/item?id=39412983) · [HN on configurator download size](https://news.ycombinator.com/item?id=40381355) · [HN on engine features as dead weight](https://news.ycombinator.com/item?id=39390964)

Pick the web approach by audience and content. Use Pixel Streaming when the visuals must match desktop quality and each session earns enough to pay for a GPU. Use a third party WebGPU port when the content is small and the audience will tolerate a download. Use a web native engine when the content is light and reach matters most. Unity, PlayCanvas and Babylon.js fit that third case. A 2022 commenter recommended PlayCanvas or Babylon.js over Unreal for that reason. [HN on web native engines](https://news.ycombinator.com/item?id=30923390)

## Review checklist for non-game projects

- The project is classified under the right license: game royalty or seat subscription.
- The target hardware is fixed and the team owns test units of that hardware.
- Shader and pipeline state warm-up runs before any live use, such as a shoot day, a demo or a public session.
- The source of truth for geometry lives outside Unreal. Imports are automated and repeatable.
- Simulation runs use a controlled clock and pass a repeatability check.
- Third party plugins such as Cesium, AirSim forks or web ports have an owner and an upgrade plan.
- Streaming services have a cost model per concurrent user.
- The team has tested a full day soak run on the target hardware.
