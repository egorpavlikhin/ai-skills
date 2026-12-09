---
name: unreal-engine-handbook
description: Practical Unreal Engine engineering guidance. It cites 882 Hacker News comments from 2007 to 2026, chosen from 12,342 candidates, and links Epic's documentation for version-specific claims. Use when designing, reviewing or debugging Unreal Engine 4 or 5 projects, including UObject and garbage collection, actors and the gameplay framework, C++ and Blueprints, the Gameplay Ability System, assets and loading, editor tooling, UI and animation, rendering with Nanite and Lumen, profiling with Unreal Insights, shader compilation and PSO stutter, open worlds and memory, UnrealBuildTool and modules, source builds and engine forks, Perforce and Git LFS, build farms and the Derived Data Cache, cooking and packaging, patches and mods, networking and replication, anti-cheat, automated tests, crash analysis, licensing and royalties, or a UE4 to UE5 migration or engine upgrade.
---

# Unreal Engine handbook

This skill holds a handbook of 30 chapters in `references/`. Each chapter gives decision tests, worked examples and failure walkthroughs. The last three chapters hold an end-to-end case study and tabletop exercises. Each claim links to the Hacker News comment or the documentation it comes from. The handbook is an independent work. It is not official Epic Games material.

## How to use this skill

1. Find the chapter that matches the task in the table below. Read only that chapter first.
2. Read a second chapter only when the first chapter points to it or the task crosses a boundary.
3. Verify version-specific behavior against the Unreal Engine documentation and release notes for the engine version of the project. Unreal changes between minor versions.
4. Treat the code snippets as sketches. Nobody compiled them. Build and test each one in the project before you rely on it.
5. Treat a Hacker News comment as one practitioner's report. A comment does not show industry consensus.

For reading paths across several chapters, read `references/index.md`.

## Chapters

| Task | Chapter |
| --- | --- |
| Choose an engine, engine history, project fit | `references/01-choosing-unreal-and-its-history.md` |
| UObject, reflection macros, garbage collection, object lifetime | `references/02-uobject-reflection-and-garbage-collection.md` |
| Actors, components, game mode, controllers, tick, lifecycle | `references/03-actors-components-and-the-gameplay-framework.md` |
| C++ or Blueprints, Blueprint maintenance, scripting alternatives | `references/04-cpp-and-blueprints.md` |
| Unreal C++ dialect, containers, strings, delegates, IDEs, Live Coding | `references/05-unreal-cpp-idioms-and-tooling.md` |
| Subsystems, Gameplay Ability System, tags, data assets, Mass, AI | `references/06-gameplay-architecture.md` |
| Hard and soft references, Asset Manager, async loading | `references/07-assets-references-and-loading.md` |
| Editor utilities, Python, commandlets, PCG, import pipelines | `references/08-editor-extension-and-content-automation.md` |
| UMG, Slate, CommonUI, animation, MetaSounds | `references/09-ui-animation-and-audio.md` |
| Materials, Nanite, Lumen, shadows, upscalers | `references/10-rendering-materials-nanite-and-lumen.md` |
| Frame budgets, stat commands, Unreal Insights, GPU tools | `references/11-profiling-with-unreal-insights.md` |
| Shader compilation, PSO caching and precaching, stutter | `references/12-shader-compilation-and-pso-stutter.md` |
| Level streaming, World Partition, large coordinates, memory | `references/13-open-worlds-streaming-and-memory.md` |
| UnrealBuildTool, UnrealHeaderTool, modules, plugins, build times | `references/14-ubt-uht-modules-and-plugins.md` |
| Engine source, source builds, engine forks | `references/15-source-builds-and-engine-forks.md` |
| Perforce, Git LFS, file locking, large binary assets | `references/16-version-control-for-large-assets.md` |
| BuildGraph, Horde, distributed builds, Derived Data Cache | `references/17-build-farms-ci-and-derived-data.md` |
| Cooking, pak and IoStore, build configurations, platforms | `references/18-packaging-cooking-and-platforms.md` |
| Patch size, DLC, mod support, live content | `references/19-patching-dlc-and-mod-support.md` |
| Replication, RPCs, movement prediction, bandwidth | `references/20-networking-and-replication.md` |
| Online services, trust boundaries, cheats, anti-cheat | `references/21-online-services-security-and-anti-cheat.md` |
| Automation tests, functional tests, Gauntlet, soak tests | `references/22-automated-testing.md` |
| Debuggers, symbols, crash reports, GPU crashes | `references/23-debugging-and-crash-analysis.md` |
| License, royalties, source terms, Fab assets | `references/24-licensing-royalties-and-the-epic-ecosystem.md` |
| UE4 to UE5 migration, engine upgrades | `references/25-ue4-to-ue5-migration-and-engine-upgrades.md` |
| Virtual production, visualization, simulation | `references/26-unreal-beyond-games.md` |
| Team roles, onboarding, documentation gaps, small teams | `references/27-team-workflow-and-production.md` |
| One co-op game from engine choice to post-launch upgrade | `references/28-case-study-shipping-a-co-op-game.md` |
| Exercises on GPU cost, stutter, memory, GC, editor startup | `references/29-tabletop-exercises-performance-and-content.md` |
| Exercises on assets, desync, cheats, patches, upgrades, crashes | `references/30-tabletop-exercises-build-network-and-delivery.md` |
