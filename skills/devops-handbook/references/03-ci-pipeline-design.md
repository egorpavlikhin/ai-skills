# CI pipeline design

[Back to the guide](index.md)

A continuous integration (CI) pipeline turns a commit into a verdict and an artifact. The verdict says whether the change may merge. The artifact is the thing you later deploy. This chapter covers pipeline structure, runners and the choice among GitHub Actions, GitLab CI/CD, Jenkins and Buildkite. Its center is the practice Hacker News (HN) practitioners repeat most often. Keep the logic in a script you can run on a laptop. Keep the CI YAML thin. Speed and caching are in [CI speed and build caching](04-ci-speed-and-build-caching.md). Flaky tests and merge queues are in [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md). Credentials, OIDC and runner hardening are in [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md).

## What a pipeline is for

A pipeline has three jobs. It gives the author fast feedback. It protects the main branch. It produces one artifact that later stages promote without rebuilding. Everything else is decoration.

Those three jobs pull in different directions. Fast feedback wants the cheapest checks first. Protecting main wants the full suite before merge. A promotable artifact wants one stored build. Order the work so cheap checks fail first. Expensive work then runs only on changes that survived them.

A typical structure for a service repository looks like this:

| Stage | Runs on | Typical content | Target time |
|---|---|---|---|
| Check | every push to a PR | format, lint, type check, unit tests | under 5 minutes |
| Integrate | PR and merge queue | integration tests, contract tests, image build | under 15 minutes |
| Package | main only | build and sign the artifact once, push to registry | under 10 minutes |
| Deliver | main or tag | promote the stored artifact through environments | see [Continuous delivery and environments](07-continuous-delivery-and-environments.md) |

The handbook's recommendation: write the target times down. A pipeline without a target grows until someone complains.

### Decision tests for pipeline structure

- Can a developer reproduce any failing job with one command on a laptop? If not, fix that before anything else.
- Does the slowest job sit on the critical path for every PR? Move it behind a cheaper gate or split it.
- Does the deploy stage rebuild from source? Stop. Promote the artifact the package stage made.
- Does any job need production credentials to run tests? Separate that job. [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md) covers the boundary.
- Does a failed job tell the author which command failed and how to rerun it? If the log needs archaeology, the job is too clever.

## The case against logic in YAML

The largest body of CI comments on HN in 2025 and 2026 complains about GitHub Actions. The complaints share a shape. People write conditionals, loops and string templating in YAML. They cannot run the result locally. They push a commit to test each change to the pipeline. They wait. They read a log. They push again.

A March 2025 commenter described that loop as pushing CI code, waiting ten minutes, finding one syntax error and pushing again. They called it a massive waste of time. In the same thread a widely replied comment summed up years across Jenkins, GitLab and GitHub. Move most of the CI logic into scripts that the team owns. Make the pipeline runnable on a laptop. Avoid YAML where you can. Use your own runners. [HN on the push-and-wait loop](https://news.ycombinator.com/item?id=43421297) · [HN on keeping CI logic in your own code](https://news.ycombinator.com/item?id=43420361)

A January 2025 commenter stated the policy in its sharpest form. Pipeline files may only orchestrate. Each task is a one-liner. Anything longer becomes a script in the repository. The same one-liner then works from a terminal, an editor task or a git hook. A December 2025 commenter called this a CI best practice for more than a decade. They pointed to the Jenkins pipeline guidance. It says to use Groovy only as glue. They were agreeing with a team that had switched CI vendors twice with little pain. That team's build script carried the logic. [HN on one-liner pipeline steps](https://news.ycombinator.com/item?id=42766316) · [HN on switching CI vendors with a local build script](https://news.ycombinator.com/item?id=46312493) · [Jenkins pipeline best practices](https://www.jenkins.io/doc/book/pipeline/pipeline-best-practices/)

The YAML itself causes a second class of problems. GitHub Actions supports only part of YAML. Anchors arrived late and remain contested. A September 2025 commenter who debugged anchor-heavy CircleCI and Helm files called anchors a mess to debug once tools concatenate files. An August 2026 commenter pointed out that most CI YAML is really YAML wrapped around obscure shell one-liners. Sometimes the one-liner hides in a third-party action in another repository. [HN on YAML anchors in CI files](https://news.ycombinator.com/item?id=45337403) · [HN on YAML plus hidden shell](https://news.ycombinator.com/item?id=49335730)

Not everyone agrees the problem is YAML. A February 2026 commenter argued that runners and vendors matter less than people think. The real trap is unportable vendor YAML. Their fix was to define the whole build and publish flow in Bazel or Nix. The CI system then only calls it. Another February 2026 commenter runs a company on Nix with GitHub Actions on top. All logic lives in Nix. They found GitHub Actions a clear improvement over a Nix-specialized CI vendor. [HN on the vendor YAML trap](https://news.ycombinator.com/item?id=46922751) · [HN on Nix inside GitHub Actions](https://news.ycombinator.com/item?id=46911558)

The handbook's synthesis: the YAML is not the enemy. Logic in the YAML is the enemy. Keep the YAML declarative. It should say which job runs, on which runner, after which other job, with which artifact. It should not decide how to build.

## Worked design: the pipeline as a script

This design fits most service repositories. One script holds every step. The CI files for two different systems both call it. Swapping CI vendors means rewriting about twenty lines.

The entry point lives at `ci/run.sh`. It runs one named step or all of them. It times each step. It fails fast. The `::group::` lines fold log sections in GitHub Actions. Other systems print them as plain text.

```bash
#!/usr/bin/env bash
# One entry point for every CI step. CI YAML calls this file and nothing else.
# Usage: ci/run.sh <lint|test|build|all>
set -euo pipefail
cd "$(dirname "$0")/.."

step() { echo "::group::$1" ; local t0=$SECONDS; "${@:2}"; echo "$1 took $((SECONDS - t0))s"; echo "::endgroup::"; }

lint()  { python -m compileall -q src tests; }
test_() { python -m unittest discover -s tests -v; }
build() { mkdir -p dist && tar -czf dist/app.tar.gz src; }

case "${1:-all}" in
  lint)  step lint lint ;;
  test)  step test test_ ;;
  build) step build build ;;
  all)   step lint lint; step test test_; step build build ;;
  *)     echo "unknown step: $1" >&2; exit 2 ;;
esac
```

The step bodies are placeholders for a small Python project. In a real repository they call your real tools. When a body grows past a few lines, move it into its own script under `ci/`.

The GitHub Actions file only wires jobs together. The `merge_group` trigger lets the same checks run in a merge queue. The `concurrency` block cancels superseded runs on the same branch. Pin third-party actions by commit SHA in real use. [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md) explains why. Tags appear here for readability.

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
  merge_group:
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  lint:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
      - run: ci/run.sh lint
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v7
      - run: ci/run.sh test
  build:
    needs: [lint, test]
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
      - run: ci/run.sh build
      - uses: actions/upload-artifact@v7
        with:
          name: app
          path: dist/app.tar.gz
```

The GitLab CI/CD file expresses the same graph. GitLab groups jobs into stages. The `needs` keyword lets a job start as soon as its inputs finish.

```yaml
stages: [check, build]
default:
  image: python:3.13-slim
  interruptible: true
lint:
  stage: check
  script: [ci/run.sh lint]
test:
  stage: check
  script: [ci/run.sh test]
build:
  stage: build
  needs: [lint, test]
  script: [ci/run.sh build]
  artifacts:
    paths: [dist/app.tar.gz]
```

Three rules keep the design honest:

1. A developer runs `ci/run.sh all` before pushing. The result matches CI except for environment differences you can name.
2. The script reads configuration from environment variables with safe defaults. It never reads secrets it does not need for the step.
3. The job timeout is set. A hung job that eats six hours of runner time is a common surprise on the bill.

Environment drift is the remaining gap. The laptop has one Python. The runner has another. Close the gap with a pinned container image for the job, a tool version file such as `mise.toml` or `.tool-versions`, or a Nix shell. An August 2026 commenter described the container route as step one of leaving GitHub. Their workflows became checkout, set environment variables from secrets and run `make` inside a builder container. They could then deploy from a laptop when CI was down. [HN on moving build logic into a container first](https://news.ycombinator.com/item?id=49201440)

### Where "keep it simple" stops working

A February 2026 commenter pushed back on the one-liner ideal. Any real project encodes some logic in CI. Path-based triggers, branch rules, on-demand deploys, heterogeneous runners and permissions all live there. They found GitLab's job templates and composition the best fit for that logic. They also found its conditionals hard to debug. [HN on why CI logic is unavoidable](https://news.ycombinator.com/item?id=46912164)

The handbook's position: separate orchestration logic from build logic. Orchestration decides when and where. It may live in CI configuration. Build logic decides how. It belongs in the script. When orchestration logic itself grows large, generate the pipeline from code. Buildkite dynamic pipelines, GitLab child pipelines and typed generators for GitHub Actions YAML all do that.

## Choosing a CI system

The system matters less than the practice above. It still matters. The table condenses the 2025 to 2026 HN discussion into conditions.

| System | Reasonable when | Watch for |
|---|---|---|
| GitHub Actions | code lives on GitHub, workloads are modest, you want PR integration and a large action ecosystem | logic creeping into YAML, third-party action risk, control plane outages that also stop self-hosted runners |
| GitLab CI/CD | you self-host the forge or want CI and forge in one product, you need child pipelines and templates | its own bugs and surprising rule semantics, merge trains need a paid tier |
| Jenkins | you need deep customization, on-premises builds or exotic platforms with a named server owner | plugin sprawl, unpatched controllers, Groovy logic that only runs inside Jenkins |
| Buildkite | you bring your own compute at scale and want pipelines generated at build time | you operate the agents, webhook setup per repository |
| Forgejo Actions, Woodpecker and similar | you leave GitHub and want a small self-hosted system | smaller ecosystems, runner platform support varies |

### GitHub Actions

Criticism dominates the HN record. An August 2026 commenter listed slow job queuing, lagging log streaming, YAML sprawl and a runner they found hostile to self-hosting. A November 2026 commenter called GitHub Actions uniquely bad and would pick Jenkins instead. [HN on GitHub Actions design problems](https://news.ycombinator.com/item?id=49456852) · [HN on preferring Jenkins in late 2026](https://news.ycombinator.com/item?id=50462778)

There are defenders. One March 2025 commenter preferred GitHub Actions to Jenkins for one reason. Ephemeral runners are the default. Every stateful-runner company they had worked at had builds that changed with the host and a security incident waiting to happen. [HN on ephemeral runners as the default](https://news.ycombinator.com/item?id=43421061)

### GitLab CI/CD

GitLab gets praise for its model. An October 2026 commenter explained the model to a skeptic. Pipelines are stages. Stages are jobs. A job is the unit a runner executes. A January 2026 commenter replied to praise for GitLab's syntax with a diary of bugs they kept from 2021 to 2024. Every change to their pipeline seemed to hit a new one. [HN explaining GitLab stages and jobs](https://news.ycombinator.com/item?id=50229265) · [HN on a diary of GitLab CI bugs](https://news.ycombinator.com/item?id=46743934)

### Jenkins

Jenkins draws the strongest split. A February 2026 commenter had two employers with solid Jenkins setups. Both stayed close to vanilla. That commenter also preferred Groovy to YAML for defining pipelines. A December 2025 commenter had seen the opposite everywhere. Every Jenkins instance they met was unpatched and unloved. They blamed teams that run infrastructure as an afterthought more than Jenkins itself. [HN on vanilla Jenkins working well](https://news.ycombinator.com/item?id=46909701) · [HN on unloved Jenkins instances](https://news.ycombinator.com/item?id=46135518)

### Buildkite

Buildkite has fans for one feature. A February 2026 commenter praised dynamic pipelines. A test step can spawn a de-flaking step only when a test fails. Parallelism can depend on the files changed. Another commenter in the same thread did not see the appeal. Most established systems already run a single agent binary on your machines. Declarative YAML that calls scripts is already the norm. [HN on Buildkite dynamic pipelines](https://news.ycombinator.com/item?id=46909274) · [HN skeptical of the Buildkite case](https://news.ycombinator.com/item?id=46914070) · [Buildkite dynamic pipelines docs](https://buildkite.com/docs/pipelines/configure/dynamic-pipelines)

## Runners: hosted, managed or self-hosted

A runner is the machine that executes a job. You have three options. Use the vendor's hosted runners. Use a third-party managed runner service that plugs into the vendor's control plane. Run your own.

### Current GitHub Actions pricing

On December 16, 2025 GitHub announced two pricing changes. Hosted runner prices would drop by up to 39% on January 1, 2026. A new $0.002 per minute platform charge for self-hosted runners would start on March 1, 2026. Two days later GitHub postponed the self-hosted charge to re-evaluate it. The hosted price cut went ahead. [GitHub changelog on Actions pricing](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/)

As of the December 2026 snapshot, the GitHub Actions billing documentation lists self-hosted runner usage as free. That usage does not reduce the included compute. The same page lists $0.006 per minute for a standard Linux 2-core x64 runner. It lists $0.002 for the 1-core Linux runner and $0.062 for macOS. Plans now include a dollar amount of compute rather than a count of minutes. The page uses $300 as an example that covers 50,000 standard Linux minutes. [GitHub Actions billing docs](https://docs.github.com/en/billing/concepts/product-billing/github-actions)

The HN record still carries the old announcement. An August 2026 commenter listed self-hosted charges among their complaints. A June 2026 commenter remembered that GitHub walked the charge back. Check the billing page before you plan around a forum claim. [HN listing self-hosted charges](https://news.ycombinator.com/item?id=49456852) · [HN on GitHub's walk-back](https://news.ycombinator.com/item?id=48584642)

The December 2025 thread also produced a fair counterpoint. Other hosted CI services charge for self-hosted runners in some form. CircleCI, for example, limits concurrency by plan. The commenter argued that the control plane costs real money to run. [HN on other vendors charging for self-hosted runners](https://news.ycombinator.com/item?id=46311342)

### Why teams self-host

Cost and speed drive the move. A September 2026 commenter ran about twenty coding agents that push around the clock. Every push fired the full test matrix. They moved CI to one self-hosted box with a fixed monthly cost. Builds got faster because the box kept a warm Docker cache. The first surprise was memory. Concurrent heavy jobs got killed for running out of memory. They spent an afternoon blaming flaky tests before finding it. A July 2026 commenter built self-hosted GitHub runners on Lambda microVMs. They reported a lower per-minute cost than hosted runners and scale to zero. [HN on moving agent-driven CI to one box](https://news.ycombinator.com/item?id=49612773) · [HN on microVM self-hosted runners](https://news.ycombinator.com/item?id=48749731)

The control plane is the catch. In May 2026 a team on a managed runner service still lost CI in a GitHub Actions outage. GitHub remained the system that triggered and tracked their jobs. In August 2026 another commenter was stunned that their self-hosted runners stopped during an outage. Their hotfix path depended on the same service. A December 2025 commenter who built on-demand ephemeral runners found the webhook events arriving out of order or not at all. Jobs sometimes started before their event arrived. [HN on managed runners sharing the control plane](https://news.ycombinator.com/item?id=48278874) · [HN on self-hosted runners stalled by an outage](https://news.ycombinator.com/item?id=49202134) · [HN on missing runner webhooks](https://news.ycombinator.com/item?id=46293588)

Experiences with the runner software itself differ. One December 2025 commenter had administered self-hosted runners for four years. Hundreds of thousands of ephemeral runners came and went without trouble. They said the workflows were fragile and the runners were not. Another commenter in the same thread called the registration process byzantine. They also reported unclean job cancellation and a need for just-in-time mode. [HN on reliable self-hosted runners](https://news.ycombinator.com/item?id=46292753) · [HN on hard-to-host runners](https://news.ycombinator.com/item?id=46294001)

Security is the last cost. Self-hosted runners do not fix GitHub Actions' security model. A May 2025 commenter warned that the defaults are not safe for runners that execute workflows from public repositories. Treat runner hardening as its own project. [HN on securing self-hosted runners](https://news.ycombinator.com/item?id=43931767) · [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md)

### Runner decision table

| Situation | Choice |
|---|---|
| Public open source project | hosted runners, free on GitHub for standard sizes |
| Small private team under the included compute | hosted runners |
| Heavy CPU work, Docker builds, large caches | managed runner service or self-hosted pool with persistent cache |
| Agents or bots pushing all day | self-hosted pool with a fixed cost and a concurrency cap |
| Need to deploy during a forge outage | a second path that does not need the forge control plane |
| Public repository accepting outside PRs | hosted runners for untrusted code, never a persistent self-hosted host |

## Pipelines as code: Dagger and similar

Dagger, Earthly and similar tools move the pipeline into code that runs in containers. The same code runs on a laptop and in CI. CI becomes a thin trigger. As of the December 2026 snapshot, the Dagger documentation describes a 1.0 beta. It positions Dagger as a pipeline runtime for both coding agents and humans. [Dagger docs](https://docs.dagger.io/)

The tools draw both praise and caution. An April 2026 comment from a Dagger founder explained the design. The open source engine runs pipelines. Git events still come from another system such as GitHub Actions. The decoupling is deliberate. A pipeline may need to run before a push or even before a commit. A March 2026 commenter preferred Dagger to Earthly after hitting edge cases in Earthly. They still wanted a distributed cache in the Bazel style. A December 2025 commenter had looked at Dagger earlier and felt pushed toward the paid cloud product. They chose CUE to generate GitHub Actions files instead. [HN on the Dagger engine and triggers](https://news.ycombinator.com/item?id=47939178) · [HN comparing Dagger and Earthly](https://news.ycombinator.com/item?id=47315632) · [HN choosing CUE over Dagger](https://news.ycombinator.com/item?id=46262832)

The handbook's synthesis: pipelines as code pay off when the pipeline itself is complex. Use them for many services, many artifacts or a shared cache across laptop and CI. For one service with three steps, a shell script gives the same local reproducibility with no new dependency. Bazel and Nix give stronger guarantees at a higher adoption cost. [CI speed and build caching](04-ci-speed-and-build-caching.md) covers that trade.

## Where practitioners disagree

**YAML versus a real language.** Declarative YAML is reviewable and policy tools can check it. Code is testable and composable. Choose YAML when the pipeline is a fixed graph of a few jobs. Choose generated YAML or a code-defined pipeline when the graph depends on changed files or spans many projects.

**Hosted versus self-hosted runners.** Hosted runners win when usage is low, jobs are short and nobody wants to run machines. Self-hosted runners win when jobs are CPU-heavy, caches are large or usage never stops. Account for the security work and the control plane dependency before you count the savings.

**Jenkins versus managed CI.** Jenkins is reasonable when a named owner keeps it close to vanilla and patched. It is a liability when it runs as an afterthought. Managed CI is reasonable when you accept the vendor's model and outages.

**Forge-integrated CI versus a separate CI.** Integrated CI gives the best PR experience. A separate CI keeps working when the forge has a bad day. A May 2026 commenter moved to Buildkite with self-hosted Mac minis. They expected the setup to pay for itself within months. [HN on moving to Buildkite with self-hosted agents](https://news.ycombinator.com/item?id=48281733)

## Failure walkthrough: the hotfix that CI would not run

This walkthrough is the handbook's composite example. Production has a bug. The forge's CI control plane is degraded. Jobs sit in the queue. Self-hosted runners are idle because no job reaches them.

1. **Confirm the scope.** Check the vendor status page and your runner logs. Idle runners with no assigned jobs point at the control plane.
2. **Decide whether to wait.** If the outage is expected to clear within your recovery target, wait and communicate. If not, use the break-glass path.
3. **Run the pipeline locally or on a spare host.** This is where `ci/run.sh all` pays for itself. The same script produces the same artifact on any machine with the pinned toolchain.
4. **Record provenance.** Note the commit, the host and the operator. Attach the test output to the incident record.
5. **Deploy through the normal deploy tool.** Only the build step moved. The deploy step should accept an artifact from any trusted builder that signs it.
6. **Reconcile after recovery.** Rerun the full pipeline on the same commit once CI is back. Compare the artifact digest or the test results. Write the gap into the postmortem.

The handbook's recommendation: rehearse this path once a quarter. Teams that never rehearse it find a missing credential or tool on the day they need it. [Tabletop exercises](33-tabletop-exercises.md) has a drill format.

## Migration path off a CI vendor

1. Move every step into `ci/` scripts. The vendor YAML shrinks to wiring. Nothing else changes yet.
2. Pin the toolchain in a container image or tool version file. Make laptop runs match CI.
3. Move compute first. Point the existing workflows at self-hosted or managed runners. Measure cost and time.
4. Stand up the new CI system beside the old one. Run both on every PR for a week and compare verdicts.
5. Switch required checks to the new system. Keep the old one running for a few days as a fallback.
6. Remove the old YAML and runner registrations.

An August 2026 commenter suggested the same order when leaving GitHub. Migrate build runners first. Move integration test and deploy runners next. Move the CI harness after that. Leave the code host for last. [HN on a staged CI migration](https://news.ycombinator.com/item?id=49459390)

## Checklist

- Every CI job calls a script in the repository with a one-line command.
- `ci/run.sh all` or its equivalent runs on a laptop and matches CI.
- The toolchain is pinned in an image or version file.
- Cheap checks run first. Expensive checks run only after cheap ones pass.
- The package stage builds once. Later stages promote that artifact.
- Every job has a timeout. Superseded runs get cancelled.
- Runner choice is written down with its cost, cache and security reasoning.
- You know how to build and deploy when the CI control plane is down.
- Third-party actions are pinned and credentials follow [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md).
- Pipeline time targets exist and someone reviews them. See [CI speed and build caching](04-ci-speed-and-build-caching.md).
