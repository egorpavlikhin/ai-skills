# Monorepos and polyrepos

[Back to the guide](index.md)

This chapter covers how to decide between one repository and many. It gives the conditions that make each choice reasonable. It covers monorepo build tools, CODEOWNERS and affected-target builds with a tested script. It ends with migration in both directions. The repository layout decides what your CI must compute and who must approve a change. It also decides how a breaking change travels through the code. Read it with [CI pipeline design](03-ci-pipeline-design.md), [CI speed and build caching](04-ci-speed-and-build-caching.md) and [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md).

## What the choice actually decides

A repository is a unit of storage. A deployable is a unit of release. A package version is a unit of compatibility. Most monorepo arguments mix the three.

An August 2024 commenter put the point plainly. A monorepo says only how source code is stored. It does not fix the deployment model. One repository can hold many separately released things. One released thing can be built from many repositories. A November 2024 commenter proposed a stricter rule of thumb. Keep a one-to-one relation between a repository and a deployment. A single monolithic deploy fits a single repository. Separate repositories must then stay forward and backward compatible long enough that no deploy ever needs coordination. [HN on repos versus deployment models](https://news.ycombinator.com/item?id=41296111) · [HN on one repo per deployment](https://news.ycombinator.com/item?id=42065042)

The "atomic commit" argument shows why the distinction matters. A May 2025 thread on a monorepo article argued about it at length. One commenter quoted the article's warning. A cross-repository commit is atomic in the code but not in production. The services in the commit still deploy at different times. A reply agreed that the commit is atomic in the code. The reply added that staggered deployment is a separate problem. Staggered deployment needs backward-compatible changes in either layout. [HN on the atomic commit trap](https://news.ycombinator.com/item?id=44119585) · [HN on atomic code versus staggered deploys](https://news.ycombinator.com/item?id=44120671)

The handbook's recommendation: decide three things separately. Decide where code lives. Decide what deploys together. Decide whether internal consumers pin versions or build from head. Mixing these without naming the choice causes most of the pain below. The mechanics of expand and contract for staggered deploys are in [Database migrations during deploys](10-database-migrations-during-deploys.md).

## Decision table

| Condition | Leans monorepo | Leans polyrepo |
|---|---|---|
| Team size | One to a few dozen engineers on a shared product | Many autonomous teams with separate products |
| Shared code | Libraries change often together with their consumers | Libraries are stable and versioned like third-party code |
| Release cadence | One deploy or a few coupled deploys | Products with independent release schedules |
| Languages | One or two languages with good workspace support | Many ecosystems with no common build tool |
| Access control | Everyone may read everything | Some code must be hidden from some people |
| Tooling budget | You can fund build tooling as a product | No one will own repository-wide tooling |
| Repository size | Fits comfortably in a normal clone | History or binaries already strain Git |

A November 2024 commenter drew a sharp line. A monorepo suits one project with many parts and one or two artifacts per release. The same commenter said a second product with a different release schedule is a signal to reconsider. Another November 2024 commenter named access control as the only strong reason they knew for a polyrepo. [HN on separate products in one repo](https://news.ycombinator.com/item?id=42064969) · [HN on access control as the polyrepo reason](https://news.ycombinator.com/item?id=42066182)

## The cost nobody counts

The most cited complaint in the May 2025 thread was about unfair comparisons. People compare a monorepo plus millions of dollars of tooling against a stock polyrepo. Several replies disputed the framing. One reply said polyrepo organizations do spend similar money. The spend hides inside every team. Another said a central build team makes the cost visible. Without that team the cost splits invisibly across all teams. That reply judged the split version more expensive overall. [HN on unfair comparisons](https://news.ycombinator.com/item?id=44113115) · [HN on hidden polyrepo spend](https://news.ycombinator.com/item?id=44121851) · [HN on visible versus invisible cost](https://news.ycombinator.com/item?id=44113456)

Another commenter in the same thread described two kinds of big company monorepo. The first is the single company-wide repository. It needs custom version control, custom CI and a large support team. The second is a cluster of team or department monorepos. Each cluster picks its own tools. The commenter said both cost millions of dollars over time. An August 2026 commenter added that open source lacks most of the infrastructure a good monorepo needs. Everyone starts from a painful place as a result. [HN on two kinds of monorepo](https://news.ycombinator.com/item?id=44112937) · [HN on missing open source monorepo infrastructure](https://news.ycombinator.com/item?id=49231577)

This is the handbook's synthesis, not a sourced claim. Budget for one of two costs. A monorepo needs someone who owns the build graph, CI selection and repository health. A polyrepo needs someone who owns cross-repository upgrades, shared CI templates and dependency drift. If nobody owns either, the polyrepo degrades more quietly. The monorepo degrades more visibly. The [Platform engineering](30-platform-engineering.md) chapter covers how to staff that ownership.

## Where practitioners disagree

### Start with one repository or split early

A September 2026 commenter argued that monorepos win for most companies. Monorepos have the least overhead while a company is small. Companies stay small for a long time. The commenter had collapsed premature polyrepos at several jobs. The one time they went the other way, productivity dropped. A reply described the opposite trap. Several companies they knew had monorepos creaking under their own weight for years. The monorepo structure underpinned the business. The split never happened. Developers kept cloning a 50 GB repository. [HN on starting with a monorepo](https://news.ycombinator.com/item?id=49822230) · [HN on monorepos that never split](https://news.ycombinator.com/item?id=49823116)

One repository is reasonable when one team owns the product and the code shares a language. Splitting early is reasonable when parts differ in owner, release schedule or confidentiality. Keep package boundaries explicit in a monorepo. The boundaries are your escape route.

### Build from head or depend on released versions

A May 2025 commenter started as a monorepo fan and changed their mind. The web of dependencies became too much. They now prefer that teams consume each other only through released libraries or APIs. A March 2026 commenter gave a concrete case. A rewrite of one shared component needed approvals from all fifteen owning teams of its consumers. In a polyrepo the author would release version 2.0. Only the teams that need 2.0 would upgrade first. [HN on depending only on releases](https://news.ycombinator.com/item?id=44115243) · [HN on fifteen teams of approvals](https://news.ycombinator.com/item?id=47400856)

The other side has evidence too. An April 2024 commenter watched a large organization try a poly to mono conversion. The conversion took almost two years and failed. The same commenter described a single-version failure mode. A security patch to a shared dependency broke dozens of tests across 400 dependent services. Nobody wanted to fix them. Dependencies atrophied instead of staying current. A March 2026 commenter who moved from multi-repo to monorepo saw the same trade from the other side. Multiple repositories let you upgrade incrementally. A monorepo forces the upgrade in one go. [HN on a failed conversion](https://news.ycombinator.com/item?id=40190893) · [HN on incremental versus forced upgrades](https://news.ycombinator.com/item?id=47503848)

Building from head is reasonable when shared code has few consumers and the owners can fix consumers themselves. Released versions are reasonable when a library has many consumers with different priorities. A monorepo can still publish internal versions for its most widely shared libraries. That hybrid is often the practical answer.

### Bazel or language-native tools

Estimates of Bazel adoption cost vary widely. A December 2024 commenter who rolled Bazel out over seven years estimated three to five full-time engineers and about one person-decade of work. They said the cost becomes reasonable at 100 to 200 engineers. That commenter builds a competing build tool. An October 2025 commenter said two or three engineers can scale Bazel indefinitely. They advised against Bazel for anything larger than a single team without that dedicated staff. An April 2025 commenter called such estimates overblown. Their team generates build files with Gazelle and rarely touches the setup. [HN on Bazel rollout cost](https://news.ycombinator.com/item?id=42372115) · [HN on a dedicated Bazel team](https://news.ycombinator.com/item?id=45561920) · [HN on overblown Bazel estimates](https://news.ycombinator.com/item?id=43647279)

Two failure modes recur. An October 2024 commenter described an ex-Google engineer who set up Bazel for a Go monorepo and then left. Nobody wanted to learn it. A September 2026 commenter warned against tying all of CI to one build tool. That bet assumes the tool can build and test everything for every team forever. A 2026 data point cuts the other way. A September 2026 commenter had led a multi-year Bazel conversion for a five-language project. With coding agents they converted a smaller single-language project in two weeks. [HN on an orphaned Bazel setup](https://news.ycombinator.com/item?id=41928545) · [HN on tying CI to one build tool](https://news.ycombinator.com/item?id=49822094) · [HN on agents cutting Bazel setup cost](https://news.ycombinator.com/item?id=49792901)

Bazel or a peer is reasonable with many languages, hermetic build needs and staff to own the build. Language-native workspaces plus a task runner are reasonable for one or two ecosystems. The handbook's recommendation: count the people who will maintain the build in two years. If the count is zero, choose the tool your engineers already understand.

### Do coding agents favor monorepos

A December 2025 commenter had opposed monorepos for years. Coding agents changed their mind. Frontend and backend changes stay in sync in one place. An August 2026 commenter at a monorepo company saw the reverse. Open source tools are not built for monorepos. Agents burn many input tokens searching a huge tree. An October 2026 commenter reacted to a lab redesigning its version control around a 100 GB history. They asked why nobody first questioned the monorepo itself. [HN on agents favoring monorepos](https://news.ycombinator.com/item?id=46437453) · [HN on agents struggling in monorepos](https://news.ycombinator.com/item?id=49232352) · [HN on questioning the monorepo first](https://news.ycombinator.com/item?id=50079137)

Both experiences are consistent. Agents gain from one checkout with all relevant code. Agents suffer when the checkout dwarfs the task.

## Tooling as of December 2026

The versions below come from each project's GitHub releases page in December 2026.

| Tool | Current release | Fits |
|---|---|---|
| Bazel | 9.3.3, with 10.0 in release candidates | Many languages, hermetic builds, remote execution |
| Buck2 | Date-tagged prereleases every two weeks | Similar to Bazel, strong Rust support |
| Pants | 2.33.2 | Python first, also Go, Java, Scala, shell |
| Nx | 24.1.1 | JavaScript and TypeScript first, plugins for others |
| Turborepo | 2.11.14 | JavaScript and TypeScript package workspaces |
| Native workspaces | Cargo, Go modules, pnpm, Gradle | One ecosystem with no extra build tool |

A December 2025 commenter tried Bazel, Buck2 and Pants for a new Rust and Python monorepo. Bazel took over Cargo and broke standard tooling. Pants documentation examples failed for them. Buck2 worked out of the box and left Cargo intact. A May 2025 commenter called Pants the easiest of the big three but still quirky. A January 2026 commenter praised Cargo workspaces as a first-class monorepo story with no extra tool. [HN on Bazel, Buck2 and Pants for Rust](https://news.ycombinator.com/item?id=46384214) · [HN on Pants as the easiest option](https://news.ycombinator.com/item?id=44117932) · [HN on Cargo workspaces](https://news.ycombinator.com/item?id=46740746)

An August 2025 commenter ran more than ten apps and 25 libraries in one Nx workspace at an insurance company. A February 2024 commenter loved Nx when it worked. They found its bugs dangerous for teams without strong QA. A September 2026 commenter had used both Nx and Turborepo. The bottleneck was usually network and disk throughput for cache transfers. Compute was rarely the limit. [HN on Nx at scale](https://news.ycombinator.com/item?id=45040021) · [HN on Nx bugs](https://news.ycombinator.com/item?id=39415181) · [HN on cache I/O as the bottleneck](https://news.ycombinator.com/item?id=49793137)

Your build tool is also a dependency with a supply chain. A September 2025 commenter described the malicious Nx versions published to npm. The editor plugin fetched the latest version automatically. Pinned project dependencies did not help. Local credentials were exfiltrated. Treat build tools and editor plugins like any other dependency. The [Supply chain security](28-supply-chain-security.md) chapter covers pinning and cooldowns. [HN on the Nx supply chain attack](https://news.ycombinator.com/item?id=45184321)

## Affected-target builds

Running every test on every pull request stops scaling at some size. The fix is to compute which packages a change affects. Then run only those packages and their dependents. A September 2025 commenter described the standard design. Each component declares its dependencies. CI finds the changed components and walks the graph to their dependents. [HN on dependency graphs for CI](https://news.ycombinator.com/item?id=45320154)

A September 2026 commenter added the safety rule. Path filters alone are not enough. The affected graph must fail closed when it is unsure. A full run on main must still catch what the graph missed. An April 2024 commenter described the opposite problem. A small change to a popular library triggers rebuilds of many dependents. Flaky tests in those dependents then fail the merge request. [HN on failing closed](https://news.ycombinator.com/item?id=49789947) · [HN on popular libraries and flaky dependents](https://news.ycombinator.com/item?id=39904226)

### A small affected script

The script below works for any language. It needs a manifest of packages, their paths and their internal dependencies. It maps each changed file to the package with the longest matching path. It then adds every transitive dependent. A changed file that no package owns selects everything. A file on the global list selects everything too. Lockfiles, CI workflows and shared build scripts belong on that list.

```json
{
  "packages": {
    "lib-auth":    {"path": "libs/auth"},
    "lib-billing": {"path": "libs/billing", "deps": ["lib-auth"]},
    "api":         {"path": "services/api", "deps": ["lib-auth", "lib-billing"]},
    "worker":      {"path": "services/worker", "deps": ["lib-billing"]},
    "web":         {"path": "apps/web"}
  },
  "global": ["package-lock.json", ".github/workflows/*", "tools/build/*"],
  "ignore": ["*.md", "docs/*"]
}
```

```python
#!/usr/bin/env python3
"""Print the packages affected by changes since a base ref.

Fails closed: a changed file that no package owns selects every package.
"""
import json
import subprocess
import sys
from collections import defaultdict
from fnmatch import fnmatch


def changed_files(base):
    out = subprocess.run(
        ["git", "diff", "--name-only", "--no-renames", base + "...HEAD"],
        check=True, capture_output=True, text=True).stdout
    return [line for line in out.splitlines() if line]


def owner(path, packages):
    best, best_len = None, -1
    for name, pkg in packages.items():
        root = pkg["path"].rstrip("/") + "/"
        if path.startswith(root) and len(root) > best_len:
            best, best_len = name, len(root)
    return best


def affected(changed, manifest):
    packages = manifest["packages"]
    rdeps = defaultdict(set)
    for name, pkg in packages.items():
        for dep in pkg.get("deps", []):
            if dep not in packages:
                sys.exit(f"{name} depends on unknown package {dep}")
            rdeps[dep].add(name)

    hit = set()
    for path in changed:
        if any(fnmatch(path, p) for p in manifest.get("ignore", [])):
            continue
        if any(fnmatch(path, p) for p in manifest.get("global", [])):
            return set(packages), "global file changed: " + path
        name = owner(path, packages)
        if name is None:
            return set(packages), "unowned file changed: " + path
        hit.add(name)

    queue = list(hit)
    while queue:
        for dependent in rdeps[queue.pop()]:
            if dependent not in hit:
                hit.add(dependent)
                queue.append(dependent)
    return hit, None


if __name__ == "__main__":
    args = [a for a in sys.argv[1:] if not a.startswith("--")]
    with open("workspace.json") as f:
        manifest = json.load(f)
    if "--all" in sys.argv:
        result, reason = set(manifest["packages"]), "--all given"
    else:
        base = args[0] if args else "origin/main"
        result, reason = affected(changed_files(base), manifest)
    if reason:
        print("selecting everything, " + reason, file=sys.stderr)
    if "--json" in sys.argv:
        print(json.dumps(sorted(result)))
    else:
        print("\n".join(sorted(result)))
```

The three-dot diff compares against the merge base. Unrelated commits on main stay out of the result. The `--no-renames` flag reports a moved file at both paths. A move between packages then affects both packages. The longest prefix rule stops `services/api-gateway` from matching `services/api`. The ignore list lets documentation-only changes skip CI. Keep that list short. Every entry is a bet that the files cannot break a build.

The script was tested with Python 3.8 in a throwaway Git repository. A change in `libs/billing` selected billing, api and worker. A rename from worker to web selected both. A lockfile change selected everything. Unit tests covered the prefix trap, nested packages, a dependency cycle and documentation-only changes.

### Wiring it into GitHub Actions

GitHub required checks cause a known trap with selective CI. A January 2025 thread explained the trap. A required check that never runs blocks the merge forever. Workarounds included no-op twin workflows and a final job that passes when its dependencies succeed or skip. One commenter argued the deeper point. Skipping tests is a false economy if the tests could run fast. [HN on required checks with path filters](https://news.ycombinator.com/item?id=42774235) · [HN on the no-op workaround](https://news.ycombinator.com/item?id=42773924) · [HN on a single success job](https://news.ycombinator.com/item?id=42775325) · [HN on checking for skipped jobs](https://news.ycombinator.com/item?id=42785093)

The workflow below uses the script to build a test matrix. It makes `ci-ok` the only required check. Pushes to main always test every package.

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      packages: ${{ steps.affected.outputs.packages }}
    steps:
      - uses: actions/checkout@v4   # pin to a full commit SHA in real use
        with:
          fetch-depth: 0
      - id: affected
        run: |
          if [ "${{ github.event_name }}" = "push" ]; then
            pkgs=$(python tools/affected.py --all --json)   # main runs everything
          else
            pkgs=$(python tools/affected.py "origin/${{ github.base_ref }}" --json)
          fi
          echo "packages=$pkgs" >> "$GITHUB_OUTPUT"

  test:
    needs: plan
    if: needs.plan.outputs.packages != '[]'
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        package: ${{ fromJSON(needs.plan.outputs.packages) }}
    steps:
      - uses: actions/checkout@v4
      - run: ./tools/build/test.sh "${{ matrix.package }}"

  ci-ok:
    needs: [plan, test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - run: |
          [ "${{ needs.plan.result }}" = "success" ] || exit 1
          case "${{ needs.test.result }}" in success|skipped) exit 0 ;; *) exit 1 ;; esac
```

Use your build tool's own graph when you have one. Turborepo offers `turbo run test --affected`. Its docs say to fetch full history in CI for the comparison to work. Nx offers `nx affected`. Nx checks each task's declared inputs. A test-only change then skips the production build. Bazel needs an external target determinator. A May 2025 commenter pointed out that Meta open sourced its Buck2 change detector. The hand-written script remains useful for polyglot repositories without a single graph. [Turborepo run reference](https://turborepo.com/docs/reference/run) · [Nx affected docs](https://nx.dev/docs/features/ci-features/affected) · [HN on the open source Buck2 change detector](https://news.ycombinator.com/item?id=44114273)

## CODEOWNERS

CODEOWNERS maps paths to the people or teams who must review changes there. GitHub reads the file from `.github/`, the repository root or `docs/` in that order. The last matching pattern wins. With "Require review from Code Owners" enabled, approval from any one listed owner is enough. Owners need write access. GitHub skips lines with invalid syntax. GitHub suggests giving the CODEOWNERS file itself a trusted owner. [GitHub on code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

```text
# Last matching pattern wins. Keep broad rules at the top.
*                       @example-org/platform
/libs/auth/             @example-org/identity
/libs/billing/          @example-org/payments
/services/api/          @example-org/api
/apps/web/              @example-org/web
/.github/               @example-org/platform
/tools/build/           @example-org/platform
/workspace.json         @example-org/platform
```

Ownership in a monorepo controls writes but not reads. A May 2025 commenter noted that granular approval by directory is standard at large monorepo companies. The same thread asked about restricting reads to some directories. The answer was no. One commenter advised a separate repository for code a contractor should see. [HN on directory ownership](https://news.ycombinator.com/item?id=44115429) · [HN on read restrictions](https://news.ycombinator.com/item?id=44113382)

Watch for two failure modes. The first is the fifteen-team approval chain described earlier. Fix it with fewer owners on shared libraries. The second is a stale file after a reorganization. Run a scheduled job that lists CODEOWNERS errors through the GitHub API.

## Git at repository scale

Plain Git slows down well before Google scale. A November 2024 commenter worked in a repository with about 10 million files. A simple `git status` took seconds. Caches and sparse checkout did not solve the core problem for them. A June 2026 commenter credited sparse checkout with keeping a repository of hundreds of thousands of files usable. A September 2026 commenter described a multi-terabyte monorepo. New writers routinely tried to clone all of it onto 500 GB laptops. [HN on Git at 10 million files](https://news.ycombinator.com/item?id=42069502) · [HN on sparse checkout](https://news.ycombinator.com/item?id=48432102) · [HN on cloning a multi-terabyte repo](https://news.ycombinator.com/item?id=49821590)

A March 2024 commenter credited partial clone and a filesystem monitor for Microsoft's Windows monorepo. A July 2024 commenter merged about fifty microservices into one repository. The repository grew past 100 GB within months. The team made monthly archive checkpoints for new hires. Git ships `scalar` to configure partial clone, sparse checkout and background maintenance together. [HN on partial clone at scale](https://news.ycombinator.com/item?id=39636667) · [HN on a 100 GB merged repository](https://news.ycombinator.com/item?id=40944750) · [Git scalar docs](https://git-scm.com/docs/scalar)

Keep large binaries out of history from day one. Use an artifact registry for build outputs.

## Migration: many repositories into one

1. Pick the build and CI model first. Write the package manifest and the affected script before moving any code.
2. Move one repository at a time. Rewrite its history into a subdirectory with `git filter-repo --to-subdirectory-filter <dir>`. Then merge it into the monorepo with `--allow-unrelated-histories`.
3. Freeze the old repository after the move. Make it read-only and point its README at the new path.
4. Move open pull requests by hand or by script. Issue and pull request numbers collide across repositories.
5. Turn on CODEOWNERS for the new directory before the team starts working there.

A January 2024 commenter answered a team worried about this exact step. Existing commits survive the move. Cross-links between commits, pull requests and issues break because the `#123` namespaces overlap. A November 2024 commenter suggested a gentler route. They used monorepo tools across separate repositories first. Later they split a monorepo that had grown to six-hour pipelines into smaller pieces. The shared tooling made that split possible. [HN on lost cross-references](https://news.ycombinator.com/item?id=38945204) · [HN on monorepo tools without one repo](https://news.ycombinator.com/item?id=42067992)

## Migration: one repository into many

1. Find a package with clear boundaries and a single owner. Check that no other package imports its internals.
2. Extract it with `git filter-repo --subdirectory-filter <dir>` on a fresh clone. The new repository keeps only that path's history.
3. Publish the package as a versioned artifact. Switch consumers in the monorepo to the published version.
4. Delete the directory from the monorepo only after every consumer pins a version.

A December 2025 commenter on the Twilio Segment story explained why teams split. Segment had split into many repositories to isolate integration test failures. Some tests depended on external third-party services. The commenter argued the deeper issue was dependency structure and test quality. Repository count was secondary. A July 2026 commenter suggested a one-way automated subtree split for a public open source slice of a private repository. Manual copying invites drift and leaks. [HN on why Segment split](https://news.ycombinator.com/item?id=46259154) · [HN on one-way subtree splits](https://news.ycombinator.com/item?id=48943082)

## Failure walkthrough: a green pull request breaks main

Symptom: a pull request changed only `libs/auth/config/defaults.yaml`. Affected CI ran the auth tests. They passed. After merge, the full run on main failed in the billing service.

1. Reproduce the selection. Run the affected script against the pull request's merge base. It printed `lib-auth` and its dependents. Billing was in the list but its tests had been skipped.
2. Check the matrix. The billing job ran. Its test script filtered tests by changed directory inside the package. That second filter excluded the failing test.
3. Find the hidden edge. The billing integration test loaded the auth defaults file at runtime. No build file declared that read.
4. Fix the cause. Remove the second filter. Declare the YAML file as an input of the billing test target. Treat a runtime read of another package's files as a dependency edge.
5. Add a guard. Keep the full run on main. Alert when main fails on a commit whose pull request was green. Each such alert means the graph missed an edge.

One selection layer is enough. A second filter inside a job defeats the fail-closed rule.

## Checklist

- Decide separately where code lives, what deploys together and how internal versions work.
- Name an owner for repository-wide tooling in either layout.
- Count who will maintain a build tool in two years before choosing it.
- Make affected-target selection fail closed. Put lockfiles and CI config on the global list.
- Run the full suite on main. Alert when main breaks after a green pull request.
- Make one aggregate job the required check when CI is selective.
- Keep CODEOWNERS short for shared libraries. Protect the file itself.
- Use sparse checkout or partial clone before the repository hurts. Keep binaries out of history.
- Migrate one package at a time in either direction. Freeze or delete the old copy promptly.
- Pin build tools and editor plugins like any other dependency.
