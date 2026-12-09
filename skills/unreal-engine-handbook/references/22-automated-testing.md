# Automated testing

[Back to the guide](index.md)

Most Unreal projects test less than a web team of the same size would. Practitioners on Hacker News have argued about the reasons for years. Some blame cheap manual QA. Some say gameplay is too fluid to pin down. Some point to studios that test heavily and ship with less crunch. This chapter covers the tools Unreal gives you and the places where tests pay for themselves. It also covers the failure modes that make engine tests flaky. The evidence comes from engineers at studios that shipped on Unreal and on custom engines. The test layout at the end of the chapter is the handbook's own synthesis.

## Why game studios test less

A 2017 Ask HN thread asked whether AAA studios use test-driven development. Most answers said no. One commenter described the economics. Large teams of manual testers cost little. Their managers push them hard. Cheap manual QA makes an automated regression suite look like a luxury. Another reply added that only humans can judge most game properties. Automated checks catch crashes and broken protocols. They do not tell you whether a jump feels good. [HN on the economics of manual QA](https://news.ycombinator.com/item?id=14802437) · [HN on what automation cannot judge](https://news.ycombinator.com/item?id=14802493)

Game code also changes faster than business code in its early life. A developer who moved from indie work to a 250-person studio said behavior specs make little sense when the target is "fun". Nobody can write the acceptance test for a punchy reload. A second commenter put the same point another way. Gameplay code starts as prototype soup. Designers play it and ask for changes. The stable parts emerge only later. Tests written against the soup slow the team down. [HN on specifying fun](https://news.ycombinator.com/item?id=14802446) · [HN on prototyping before testing](https://news.ycombinator.com/item?id=14802484)

The same thread contains the counterargument. One engineer said tests on the core technology are common. Studios test data, networking and engine layers when the code must outlive one title. The engineer said gameplay tests come later. They arrive once a mechanic is locked down. A reply pushed back hard. Skipping tests is fast in the short term. A large refactor without tests is slow and risky. Both engineers agreed on one thing. The value of a test depends on how stable the code under test is. [HN on where tests usually live in game code](https://news.ycombinator.com/item?id=14802686) · [HN arguing that skipped tests cost more later](https://news.ycombinator.com/item?id=14803771) · [HN on testing once a mechanic is locked](https://news.ycombinator.com/item?id=14804875)

The industry's habits also shaped the code. A former EA engineer from the early 2000s said the main obstacle was cultural. Engineers simply did not think about unit tests. Another commenter argued in 2017 that games were throwaway projects. Most sales came in the first week. Few teams maintained code for years. That argument has aged badly. Live service games and multi-year DLC plans keep codebases alive for a long time. Several replies in the thread said exactly that. [HN on testing culture at EA](https://news.ycombinator.com/item?id=14802581) · [HN on games as throwaway code](https://news.ycombinator.com/item?id=15557107) · [HN on long-lived live games](https://news.ycombinator.com/item?id=14803004)

The engine itself is not a model of high coverage either. In 2020 a developer with a full engine source license said UE4 had some unit and functional tests. That developer called the overall coverage very low. Another engineer replied that Unreal relies on assertions instead. That engineer argued that heavy assertions test real running code on every run. A third commenter disagreed. The third commenter said scripting, networking and audio code can all be unit tested with a little design effort. Treat that exchange as a description of Unreal's culture. Assertions are the first line of defense. Tests fill the gaps you choose to fill. [HN on UE4 test coverage](https://news.ycombinator.com/item?id=25561450) · [HN on assertions in place of unit tests](https://news.ycombinator.com/item?id=25563014) · [HN arguing engine code is testable](https://news.ycombinator.com/item?id=25563120)

## The studios that do test

Rare is the best documented counterexample. In 2017 an engineer there said the studio had used TDD and continuous integration for five or six years. The practice started on Kinect Sports Rivals. Sea of Thieves extended it to continuous delivery. The engineer said the change reduced overtime and crunch. New hires did a TDD kata as their first exercise. The kata used the studio's coding guidelines and build farm. New engineers learned the workflow before they touched Unreal. [HN from a Rare engineer on TDD and CI](https://news.ycombinator.com/item?id=14802509)

The same engineer described what Rare tested. The team unit tested all new code that could be unit tested. It used dependency injection where possible to make mocking easier. Rendering, lighting and shaders went through a visual test framework. Each run rendered small test scenes and compared them with the previous run using SSIM. A rendering change needed a test result in code review. Physics and collision tests covered the water simulation. Flow tests drove the game from the start menu through matchmaking into a loaded map. AI tests covered the navmesh. [HN on what Rare tested](https://news.ycombinator.com/item?id=14802706)

The engineer also admitted a limitation. Some rendering tests were not deterministic. Compute shaders made exact output hard to reproduce. Image comparison with a similarity threshold handles part of that problem. A human still reviewed the weekly results. An earlier commenter had described the same idea with exact matching. That commenter compared each test scene against a known good image. When a small precision change broke the match, the commenter inspected the new image and promoted it to the new reference. [HN on non-deterministic rendering tests](https://news.ycombinator.com/item?id=14802835) · [HN on pixel-perfect render tests](https://news.ycombinator.com/item?id=10148366)

Path of Exile took a different route. A developer there said unit tests for gameplay code had little success. The studio has four times more non-programmers than programmers. Most commits change assets, not code. Every commit therefore runs through a pipeline that loads each changed asset and each asset that depends on it. The pipeline test-loads whole levels. The team adds targeted checks for common mistakes. One check looks at animations with "walk" or "run" in the name. [HN on asset tests at Path of Exile](https://news.ycombinator.com/item?id=14803192)

A server engineer on another AAA game described the same pattern from the network side. That engineer's web services were fully test-driven. The game client had no unit tests. It did have a very large set of asset compiler and engine integration tests. The engineer said that coverage turned out to be sufficient, even though the feedback loop was longer. An automation developer from two other studios agreed. Integration tests that run continuously catch most regressions. [HN on asset and engine integration tests](https://news.ycombinator.com/item?id=14806507) · [HN from an automation developer on integration tests](https://news.ycombinator.com/item?id=14806526)

The lesson for an Unreal team is clear. Pick the test level by the kind of change your team makes most often. A content-heavy team gets the most from asset validation and map load tests. A systems-heavy team gets more from unit tests on pure logic. Every team gets value from a smoke test that boots the game and plays a level.

## The Automation framework

Unreal ships a test framework inside the engine. Tests register themselves with the automation system. You run them from the Session Frontend in the editor or from the command line. A 2020 commenter pointed to the documentation that describes the system for unit tests, feature tests and content stress tests. [HN on the automation system](https://news.ycombinator.com/item?id=25561325) · [Unreal Engine docs on the Automation Test Framework](https://dev.epicgames.com/documentation/en-us/unreal-engine/automation-test-framework-in-unreal-engine)

The simplest form is a simple automation test. It is a class with one `RunTest` function. Put tests in a module that only builds for editor or development targets. A minimal example looks like this.

```cpp
// MyGameTests/Private/InventoryMathTest.cpp
#include "Misc/AutomationTest.h"
#include "Inventory/InventoryMath.h"

IMPLEMENT_SIMPLE_AUTOMATION_TEST(
    FInventoryStackSplitTest,
    "MyGame.Inventory.StackSplit",
    EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter)

bool FInventoryStackSplitTest::RunTest(const FString& Parameters)
{
    const FStackSplit Split = InventoryMath::Split(/*Count*/ 7, /*MaxStack*/ 5);
    TestEqual(TEXT("first stack is full"), Split.First, 5);
    TestEqual(TEXT("remainder carries over"), Split.Second, 2);
    return true;
}
```

The flags say where the test may run and which filter group it belongs to. The exact flag names have shifted across UE 5.x releases. Check the header in your engine version before you copy a flag list.

Spec tests give you a behavior-style layout. You write `Describe` and `It` blocks inside a `Define` function. Specs also support latent steps with `LatentIt` for code that needs several frames. Spec files read better than long `RunTest` bodies once a feature has many cases. [Unreal Engine docs on Automation Spec](https://dev.epicgames.com/documentation/en-us/unreal-engine/automation-spec-in-unreal-engine)

```cpp
BEGIN_DEFINE_SPEC(FCooldownSpec, "MyGame.Abilities.Cooldown",
    EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter)
    FCooldownTracker Tracker;
END_DEFINE_SPEC(FCooldownSpec)

void FCooldownSpec::Define()
{
    BeforeEach([this]() { Tracker = FCooldownTracker(/*Duration*/ 2.0f); });

    Describe("Start", [this]()
    {
        It("blocks activation until the duration has passed", [this]()
        {
            Tracker.Start(/*Now*/ 10.0f);
            TestFalse(TEXT("blocked at 11s"), Tracker.IsReady(11.0f));
            TestTrue(TEXT("ready at 12s"), Tracker.IsReady(12.0f));
        });
    });
}
```

Notice what these two tests have in common. Neither test spawns an actor. Neither test needs a world. The logic under test takes time as a parameter instead of reading it from the engine. That design choice matters more than the framework. The next section explains why.

## Unit test gameplay logic outside the engine

The cheapest tests run without a `UWorld`. They exercise plain C++ types. Build your rules so that the actor or component is a thin adapter around a plain object. The component reads input, calls the plain object and applies the result. The plain object holds the rule. Cooldowns, damage formulas, inventory stacking, economy math and quest state machines all fit this shape.

The author of a large Unity simulation game described the same idea in 2025. That author kept all non-rendering code free of engine types. The author could then test and benchmark the simulation with ordinary tooling. The Rare engineer described a similar habit inside Unreal. The engineer used dependency injection to make mocking possible. Neither practice is specific to one engine. Both make the rule independent of the frame loop. [HN on a simulation layer with no engine dependencies](https://news.ycombinator.com/item?id=46416920) · [HN on dependency injection for testing at Rare](https://news.ycombinator.com/item?id=14802706)

Apply three rules when you write such a type.

1. Pass time in. Do not call `GetWorld()->GetTimeSeconds()` inside the rule.
2. Pass randomness in. Accept an `FRandomStream` or a seed. A test can then pin the sequence.
3. Return decisions instead of side effects. Return "apply 30 damage" and let the component call `ApplyDamage`.

Unreal C++ types like `TArray`, `FString` and `FMath` are fine in these classes. `UObject` types are the boundary. Once a rule needs a `UObject`, the test needs the engine's object system. The test then needs at least an editor context. That cost is acceptable for some tests. It should not be the default.

Some teams go further. They place pure logic in a separate module with no `CoreUObject` dependency. Recent engine versions include a low-level test path built on a third-party C++ test library. That path can build test executables without starting the editor. The setup differs between versions. Read the release notes for your engine before you adopt it. The handbook does not have a verified link for that feature. See [modules and plugins](14-ubt-uht-modules-and-plugins.md) for how to structure a test-only module.

Blueprint logic is harder to test. A commenter asked a Blueprint-heavy developer in 2023 how that developer unit tested and code reviewed three-year-old Blueprints. The question had no good answer in the thread. Move rules that need tests into C++. Expose them to Blueprint as `BlueprintCallable` functions. Designers keep their graphs. The rule gets a test. [HN on unit testing Blueprints](https://news.ycombinator.com/item?id=37490505) · [C++ and Blueprints](04-cpp-and-blueprints.md)

## Functional tests in levels

Some behavior only exists in a running world. Collision, navigation, replication, ability activation and save and load all fall in this group. Unreal's functional testing framework covers it. You place `AFunctionalTest` actors in a test map. Each actor runs a scenario and reports success or failure through `FinishTest`. The automation system discovers test maps and runs each test actor in turn. [Unreal Engine docs on functional testing](https://dev.epicgames.com/documentation/en-us/unreal-engine/functional-testing-in-unreal-engine)

Design test maps like unit tests. Each map should be small and load fast. Each test actor should check one behavior. Name the map after the system it covers. A map called `FTEST_Nav_Ledges` that tests ledge traversal is easier to maintain than one large playground.

A functional test in C++ usually follows this shape.

```cpp
UCLASS()
class AFTest_DoorOpensForKeyHolder : public AFunctionalTest
{
    GENERATED_BODY()

public:
    UPROPERTY(EditInstanceOnly) TObjectPtr<ADoorActor> Door;
    UPROPERTY(EditInstanceOnly) TObjectPtr<AActor> KeyHolderStart;

    virtual void StartTest() override
    {
        Super::StartTest();
        // Spawn a pawn with the key at KeyHolderStart and walk it into the trigger.
        // Then poll the door state on Tick with a timeout.
    }

    virtual void Tick(float DeltaSeconds) override
    {
        Super::Tick(DeltaSeconds);
        if (Door && Door->IsOpen())
        {
            FinishTest(EFunctionalTestResult::Succeeded, TEXT("door opened"));
        }
    }
};
```

Set a time limit on every functional test. A test that waits forever blocks the whole run. Fail on timeout with a message that names the missing condition.

The Talos Principle team used a stronger variant. Croteam ran bots through the puzzles after level design changes. The bots checked that each level was still completable. A commenter in the TDD thread cited that work. Another reply noted the limits. A bot only checks the paths it knows about. A corner that drops the player out of the world can still slip through. [HN on Croteam's completion bots](https://news.ycombinator.com/item?id=14802795) · [HN on the limits of completion bots](https://news.ycombinator.com/item?id=14803239)

## Gauntlet and device runs

The editor is not the shipped game. Cooked builds behave differently. Consoles and phones behave differently again. Gauntlet is Unreal's framework for tests that launch real builds. A Gauntlet test is a C# script that runs under the Unreal Automation Tool. The script deploys a build, starts one or more processes, watches their logs and decides the result. It can start a server and several clients for a network test. [Unreal Engine docs on Gauntlet](https://dev.epicgames.com/documentation/en-us/unreal-engine/gauntlet-automation-framework-in-unreal-engine)

Use Gauntlet for three kinds of checks.

1. Boot tests. Start the cooked game on each platform. Load the front end. Load one gameplay map. Quit cleanly.
2. Multiplayer tests. Start a dedicated server and two clients. Join a session. Play a scripted round. Verify that both clients agree on the score.
3. Performance captures. Fly a camera along a fixed path. Record frame times. Compare them with a baseline.

A Gauntlet invocation runs through `RunUAT`. The exact arguments depend on the test and the engine version. The shape is roughly this.

```text
RunUAT.bat RunUnreal -project=MyGame -platform=Win64 -configuration=Development ^
  -build=<path-to-staged-build> -test=MyGame.BootTest -unattended
```

The Gauntlet controllers you write in C++ run inside the game process. The C# side runs outside. Keep the protocol between them simple. Log lines with a fixed prefix work well. The C# side scans for `MYGAME_TEST: PASS` or `MYGAME_TEST: FAIL reason`.

## Running tests in CI

Every test above needs a machine that runs it without a human. The editor can run automation from the command line. A 2016 commenter posted a full invocation. The commenter launched the editor with `-ExecCmds="Automation RunTests ..."`, `-unattended`, `-nopause` and a `-testexit` condition. The test itself took a second. The compile before it took almost seven minutes on the commenter's Mac. Build time is the main cost of engine tests in CI. Plan the pipeline around it. [HN on running automation from the command line](https://news.ycombinator.com/item?id=11411671)

A current invocation looks similar. Check the flags against your engine version.

```text
UnrealEditor-Cmd.exe MyGame.uproject ^
  -ExecCmds="Automation RunTests MyGame.;Quit" ^
  -unattended -nopause -nosplash -NullRHI ^
  -ReportExportPath="%WORKSPACE%\TestReport" -log
```

`-NullRHI` skips GPU initialization. Use it for tests that do not render. Rendering tests need a real GPU on the build agent. Keep those on a separate pool of machines.

Split the suite into tiers.

| Tier | Runs on | Contents | Time budget |
|---|---|---|---|
| Pre-submit | Every change | Pure logic tests, asset validation of changed files | A few minutes |
| Post-submit | Every change on the main stream | Editor automation, functional test maps | 15 to 30 minutes |
| Nightly | Once a day | Cooked boot tests per platform, Gauntlet multiplayer, render comparisons | Hours |
| Weekly | Once a week | Soak tests, full performance captures | As long as needed |

The Path of Exile pipeline is a good model for the content tier. Load every changed asset and its dependents. Fail the build when a load fails or a validator reports an error. Unreal's data validation system and editor utility scripts can drive those checks. See [editor extension and content automation](08-editor-extension-and-content-automation.md) and [build farms and CI](17-build-farms-ci-and-derived-data.md) for the agent setup.

## Performance regression tests

Performance bugs rarely show up in one change. Frame time drifts up a little each week. Nobody notices until a milestone review. A performance test turns that drift into a failing build.

Make the test deterministic first. Use a fixed map, a fixed camera path and a fixed resolution. Disable dynamic resolution. Lock the frame rate cap off. Warm up for a fixed number of frames before you record. Record frame time, game thread time, render thread time and GPU time. Unreal's CSV profiler can write per-frame stats to a file. Unreal Insights can record a full trace for the runs that fail. See [profiling with Unreal Insights](11-profiling-with-unreal-insights.md) for the trace workflow.

Compare medians and high percentiles against a stored baseline. Fail when the 95th percentile grows by more than a set margin. Ten percent is a common starting margin. Run each capture at least three times. Take the median of the runs. A single run on shared hardware is noise.

Store the baselines per platform and per hardware class. Update a baseline only through a reviewed change. A baseline that anyone can overwrite will drift with the regressions it should catch.

Shader compilation and PSO stutter need their own test. Run the capture on a clean cache as well as a warm one. The clean run shows the hitches a player sees on first launch. See [shader compilation and PSO stutter](12-shader-compilation-and-pso-stutter.md).

## Soak tests

A soak test runs the game for hours and watches what grows. Memory, handle counts, actor counts and log volume are the usual suspects. A colleague at a football game studio described one form of soak test. The team left a computer-versus-computer match running for hours or days to catch rare crashes. The same team used brute force for physics. It placed a player at the penalty spot and shot the ball at every angle and strength. The check was simple. The ball must never leave the stadium into space. [HN on brute force and long-running AI matches](https://news.ycombinator.com/item?id=14803567)

Design a soak test around a loop that players actually repeat. Load a level, play for a few minutes, return to the menu, load again. Record memory after each cycle. Use `memreport` or the stat commands to capture a snapshot at the same point each time. Plot the numbers. A line that rises across cycles is a leak, even when no single cycle looks wrong. Run soak tests on the platform with the smallest memory budget first. See [open worlds, streaming and memory](13-open-worlds-streaming-and-memory.md) for what to do with the results.

## Replays as tests

A replay turns one manual session into a repeatable test. A commenter in the 2017 thread described integration testing as the area where game developers are ahead of everyone else. Record a test session in detail. Replay it. When something breaks, the recording becomes an automated test case. [HN on record and replay as integration tests](https://news.ycombinator.com/item?id=14802515)

Unreal's replay system records network traffic through the demo net driver. The `demorec` and `demoplay` console commands start and play a recording in many projects. A replay reproduces what the server sent. It does not reproduce client-side randomness or frame timing exactly. Use replays to reproduce visual and state bugs. Do not expect bit-exact simulation.

Determinism is the hard part. A Path of Exile developer described how the team validated a move to lockstep networking. Client and server both logged every gameplay decision. Each log line updated a running hash. The server sent its hash to the client. The two sides stopped as soon as the hashes differed. The team kept adding log lines until the runs matched. That technique works for any replay test. Hash the state you care about at fixed points. Compare hashes instead of screenshots. [HN on hashing gameplay logs to find divergence](https://news.ycombinator.com/item?id=14808029)

Be honest about how deterministic Unreal is. A developer who built panoramic video with UE4 found that particles and environment effects did not stay in sync across GPUs or machines. Physics with variable time steps diverges too. A replay test should assert on gameplay state that the server owns. Leave cosmetic systems out of the comparison. [HN on non-determinism across machines](https://news.ycombinator.com/item?id=22382110) · [networking and replication](20-networking-and-replication.md)

## Flaky tests in engines

Engine tests fail randomly for a short list of reasons. Learn the list before you blame the test framework.

- **Frame timing.** A test waits two frames for something that usually takes one. On a loaded build agent the work takes three. Wait for a condition with a timeout. Never wait a fixed number of frames.
- **Asynchronous loading.** An asset is still streaming when the test checks it. Flush or await the load explicitly.
- **Garbage collection.** A test holds a raw pointer to a `UObject`. Collection runs between frames. The pointer dangles. Keep test references in `UPROPERTY` members or use `TStrongObjectPtr`.
- **Shared state.** One test leaves a subsystem configured. The next test inherits it. Reset global state in `BeforeEach` or a test fixture.
- **Order dependence.** Tests pass in one order and fail in another. Run the suite in random order on a nightly job to find these.
- **GPU nondeterminism.** Compute shaders and driver versions change pixel output. Compare with a similarity threshold. Pin the driver version on render test agents.
- **Agent health.** A full disk or a stale derived data cache fails tests that have nothing to do with the change.

Treat a flaky test as a defect with an owner. Quarantine it in a separate filter group. Keep it running. Report its pass rate. Fix it or delete it within a set time. A suite with permanent red noise teaches the team to ignore red.

## Tests and AI agents

Coding agents changed the conversation in 2025 and 2026. A former MMO and indie developer wrote in 2026 that models push games toward determinism. That developer saw value in verifiable code. The developer also warned that most games are not verifiable simulators. Forcing a game to satisfy a verifier caused churn in that developer's projects. [HN on AI agents and determinism in games](https://news.ycombinator.com/item?id=50078115)

Agents can also drive the editor. One 2025 commenter gave Claude access to Unreal's Remote Control API. The agent moved an avatar and took screenshots to debug a scene. A 2026 Show HN offered plugins that let agents control Unity, Godot and Unreal editors over HTTP. They could simulate input and inspect the scene. Treat these tools as exploratory testers. They find problems and produce repro steps. A repro step still belongs in a deterministic functional test before it guards the build. [HN on an agent using the Remote Control API](https://news.ycombinator.com/item?id=46118156) · [HN on agents that control engine editors](https://news.ycombinator.com/item?id=47121917)

Unreal also serves as a test harness for other software. A former Cruise engineer said the company used UE4 for integration testing of self-driving inference. The same rules apply there. Fix the scenario. Fix the seed. Assert on the outputs that matter. [HN on Unreal as a simulation test harness](https://news.ycombinator.com/item?id=48533087)

## A test plan for a mid-sized Unreal project

The following plan is the handbook's synthesis of the reports above. Adjust the proportions to your team's mix of code and content.

1. **Week one.** Add a test module. Add one pure logic test and one spec. Wire the command line run into CI. A red build must block a merge.
2. **First milestone.** Add asset validation for changed assets on every submit. Add a boot test for each target platform in the nightly build.
3. **Systems lock.** When designers sign off a mechanic, move its rules into plain C++ types. Write unit tests for those rules. Leave the prototype tests out.
4. **Multiplayer.** Add one Gauntlet test with a server and two clients. Run it nightly.
5. **Content scale.** Add functional test maps for traversal, doors, pickups and save and load.
6. **Performance.** Add one camera path per major map. Store baselines. Fail on regressions above the agreed margin.
7. **Pre-launch.** Add weekly soak tests on the weakest platform. Track memory per cycle.

Review the suite each quarter. Delete tests that never fail and cost minutes. Keep tests that caught real bugs. The Rare engineer described tests as the reason that engineer's studio crunched less. That outcome only holds when the suite stays fast and trusted. See [debugging and crash analysis](23-debugging-and-crash-analysis.md) for what to do when a test finds a crash.

## Review checklist

- Does every gameplay rule with numbers in it live in a type you can test without a world?
- Does the pre-submit tier finish within a few minutes?
- Does a cooked build boot on every target platform every night?
- Do functional tests wait on conditions with timeouts instead of fixed frame counts?
- Do performance tests compare percentiles against reviewed baselines?
- Does a soak test record memory across repeated load cycles?
- Does every quarantined test have an owner and a deadline?
