# Release engineering and versioning

[Back to the guide](index.md)

This chapter covers what happens between "the code is on trunk" and "users have a version they can name". It covers version schemes such as SemVer and CalVer. It covers changelogs and release notes. It shows how to automate a release with current tools. It then covers release branches, backports and long-term support (LTS). Release engineering matters most for software that other people install: libraries, CLIs, agents, mobile apps and self-hosted products. A SaaS team that deploys trunk many times a day still needs some of it for client SDKs and for audit. Read [Branching and trunk-based development](02-branching-and-trunk-based-development.md) for the branch model this chapter assumes. Read [Continuous delivery and environments](07-continuous-delivery-and-environments.md) for the deploy side. Read [Supply chain security](28-supply-chain-security.md) for signing and provenance of release artifacts.

## Deploy, release and version

Keep three ideas apart. A deploy puts a build on servers. A release exposes a change to users. A version is a name that lets someone else refer to a specific build and reason about compatibility.

For a hosted service the three often blur. A commit deploys, a feature flag releases it later and nobody outside the team sees a version. For a library the version is the product interface. Users pick it, pin it and upgrade it on their own schedule. An August 2026 commenter drew this line for changelogs. Packages that consumers must consciously adopt deserve careful notes, especially for major versions. Consumer apps that roll features out on the backend over months have a fuzzier notion of a release. Another August 2026 commenter added that flags and experiments mean different customers see different features. The client release that can support a feature is often far from the moment the feature turns on. [HN on changelogs for packages versus apps](https://news.ycombinator.com/item?id=49485582) · [HN on fuzzy releases under continuous deployment](https://news.ycombinator.com/item?id=49484239)

## Version schemes

### SemVer

Semantic Versioning 2.0.0 gives a version three numbers: MAJOR.MINOR.PATCH. A breaking change to the public API increments MAJOR. A backward-compatible feature increments MINOR. A backward-compatible fix increments PATCH. Versions starting with 0 are for initial development. Anything may change in a 0.y.z release. [Semantic Versioning 2.0.0](https://semver.org/)

SemVer's main value is mechanical. A December 2025 commenter explained it well. SemVer lets a package declare compatibility with versions of its dependencies that do not exist yet. Without it, packages either break on fresh installs or pin tight upper bounds that slow down fixes. The commenter separated two ideas that often get mixed. Pinning exact versions is the job of a lockfile. A version scheme is how ranges stay sane. [HN on why SemVer works for dependencies](https://news.ycombinator.com/item?id=46226848)

SemVer fits libraries much better than applications. A May 2024 commenter from the Caddy web server project explained the problem. Caddy has a Go API, two config formats, a config API, network behavior and a CLI. Any of them can break a deployment. One number cannot describe compatibility across all of those surfaces. Go module tooling still forces SemVer rules on the Go API. [HN on SemVer for a multi-surface product](https://news.ycombinator.com/item?id=40519060)

Ecosystems also bend the spec. An April 2026 commenter pointed out that Cargo treats 0.3.5 and 0.3.6 as compatible but 0.4.0 as breaking. The spec says 0.x carries no stability promise at all. Cargo's rule gives 0.x a promise. That commenter argued the rule leaves projects stuck in 0.x because 1.0 looks as disruptive as a major bump. An October 2024 commenter criticized Node.js majors for a different reason. Majors were set by the release calendar and LTS policy. They were part SemVer, part milestone and part marketing. [HN on Cargo and 0.x versions](https://news.ycombinator.com/item?id=47752915) · [HN on Node.js majors](https://news.ycombinator.com/item?id=41861421)

### CalVer

Calendar versioning puts the date in the version. Ubuntu's YY.MM scheme is the best-known example. CalVer tells you how old a release is. It says nothing about compatibility.

Python's core developers considered CalVer in PEP 2026. The PEP proposed numbering Python by release year. Its status on peps.python.org is Rejected. A November 2024 commenter argued for SemVer instead. Version numbers serve machines checking compatibility more than humans checking dates. [PEP 2026](https://peps.python.org/pep-2026/) · [HN on PEP 2026](https://news.ycombinator.com/item?id=42056166)

Node.js chose a middle path in 2026. Its release working group announced that starting with 27.x, Node moves from two major releases a year to one. Every release line becomes LTS. Odd and even numbering ends. Major numbers will line up with the calendar year of the first release in that line. The post says the schedule may still be amended. [Node.js on evolving the release schedule](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule)

Bad hybrid schemes annoy users. An October 2025 commenter called Forgejo's numbering the least intuitive they had seen. They could not tell which releases were LTS without reading a rule about multiples. They wanted either a calendar name or a stable LTS tag. A May 2026 commenter proposed a richer hybrid: a series number for LTS lines, a date and flag letters for breaking, security and feature changes. [HN on a confusing release scheme](https://news.ycombinator.com/item?id=45623451) · [HN on a hybrid scheme](https://news.ycombinator.com/item?id=47974938)

### Build identifiers for continuously deployed services

A service deployed from trunk many times a day rarely needs SemVer. It needs a unique, sortable identifier that maps to a commit. A June 2026 commenter used `git describe` output such as `v1.2.3-4-gabcdef`. Automation generates it for every build. Humans still decide when a new tag such as a new major is warranted. [HN on git describe for continuous delivery](https://news.ycombinator.com/item?id=48416002)

TrunkVer is a published scheme for this case. It formats a timestamp, commit and build id to look like SemVer. A November 2024 thread split on it. One commenter said it is not SemVer-compatible in spirit because it bumps major on every build. Another argued SemVer's value only disappears when a product has a handful of consumers who already coordinate breaking changes. Most distributed libraries are not in that position. [HN on TrunkVer versus SemVer](https://news.ycombinator.com/item?id=42260925) · [HN on when version numbers carry no information](https://news.ycombinator.com/item?id=42262733)

### Choosing a scheme

| What you ship | Scheme | Why |
|---|---|---|
| Library or SDK with a public API | SemVer | Dependency resolvers rely on it |
| CLI or self-hosted product with one main surface | SemVer | Users script against it and need a break signal |
| Product with many surfaces and scheduled releases | CalVer or a year-based major | Dates communicate support windows better |
| OS, distribution or platform with LTS lines | CalVer with marked LTS releases | Users plan upgrades around dates |
| Hosted service deployed from trunk | Build id from `git describe` or a timestamp plus commit | Users never pick a version |
| Public HTTP API | Date-based or major in the URL | Clients pin to a contract, not to a build |

## Where practitioners disagree: is SemVer worth it?

SemVer critics make two arguments. The first is that SemVer is a promise nobody can keep. Any change can break someone. A December 2025 commenter added a second point. SemVer's bigger-number psychology encourages breaking changes. You cannot reach version 10 without many of them. A June 2026 commenter noted that a breaking change is often discovered only after release. A later commit can also undo the breakage. Tools that infer the bump from commit history get both cases wrong. [HN against SemVer](https://news.ycombinator.com/item?id=46386612) · [HN on breaking changes found late](https://news.ycombinator.com/item?id=48423121)

SemVer defenders answer that imperfect signals beat none. The December 2025 commenter quoted earlier said the pre-SemVer Python ecosystem showed the alternative. Installs broke constantly. A February 2024 commenter proposed a fix for the social-contract problem. Turn the promise into a test. Keep an API test suite that may grow during a major version but may never change. A registry could refuse a minor release that fails those tests. [HN on SemVer as a technical contract](https://news.ycombinator.com/item?id=39414343)

Some ecosystems already do a version of this. In Rust, cargo-semver-checks compares a crate's public API against the last published version. It flags changes that need a major bump. The project's GitHub releases list v0.52.0 as of December 2026. Similar API diff tools exist for other languages. [cargo-semver-checks releases](https://github.com/obi1kenobi/cargo-semver-checks/releases)

Conditions for each side:

- Use strict SemVer when machines resolve your version ranges. Libraries in npm, Cargo, PyPI and Go modules are the main case.
- Add a mechanical API check when the library has many dependents. Human judgment misses subtle breaks.
- Relax SemVer for applications with many surfaces. Document which surface the number covers.
- Drop SemVer for hosted services with no external version consumers.

## Changelogs and release notes

A changelog lists notable changes per version for people who integrate with your software. Release notes explain a release to a broader audience. A December 2025 commenter described a funnel that serves both. The commit log is raw material. CHANGELOG.md collects every user-relevant change at release time, one line per feature. GitHub release notes take the important subset and link to the changelog. The website takes user-facing highlights. Social posts take a few headlines. Each level links up the funnel. [HN on a release notes funnel](https://news.ycombinator.com/item?id=46259101)

### Generated or written?

This is the main changelog debate. In a June 2026 thread, the maintainer of Keep a Changelog said they were finishing a long-delayed 2.0 of the format. They argued that commits and changelogs serve different readers. Generating a changelog from every commit assumes every commit matters to users. Most do not. A December 2025 commenter listed further problems with generated changelogs. They lack business context about what matters most. They force commits to serve two audiences at once. Deployment nuance and compatibility notes do not fit in commit messages. [HN from the Keep a Changelog maintainer](https://news.ycombinator.com/item?id=48416598) · [HN on problems with generated changelogs](https://news.ycombinator.com/item?id=46257797)

Generation has real defenders. A June 2026 commenter said Conventional Commits pay off in continuous delivery. Each merge to main can be tagged and shipped automatically. The developer already did the versioning thought when writing the commit message. A January 2026 commenter held that release notes should never be mechanical. They still recommended git-cliff when a team must generate a document from commits. [HN on Conventional Commits for continuous delivery](https://news.ycombinator.com/item?id=48414589) · [HN on git-cliff](https://news.ycombinator.com/item?id=46593220)

A third approach avoids both problems: changelog fragments. Each pull request adds a small file describing its user-visible change. A script assembles the files at release time. A December 2025 commenter pointed to CPython's NEWS.d directory as the model. An October 2026 commenter liked the design for merge reasons. A single changelog file conflicts constantly. A directory of uniquely named files does not. A June 2026 commenter described a monorepo case. One commit can be breaking for one package and a refactor for another. Changesets records the impact per package. That commenter's project found it a clear improvement over commit-based generation. [HN on CPython-style fragments](https://news.ycombinator.com/item?id=46257730) · [HN on fragments and merge conflicts](https://news.ycombinator.com/item?id=50300376) · [HN on Changesets in a monorepo](https://news.ycombinator.com/item?id=48418371)

The handbook's recommendation: use fragments for anything with external consumers. Fragments are written by the person who understands the change, at review time. The reviewer can check the wording. Nobody has to reconstruct intent from commit messages weeks later.

## Worked example: fragments plus automated release

Each pull request adds a file named `changes/<pr-number>.<kind>.md`. The kind is `breaking`, `added` or `fixed`.

```text
changes/1234.fixed.md     Retry uploads after a 503 from the storage API instead of failing the job.
changes/1240.added.md     Add `--dry-run` to the `export` command.
changes/1241.breaking.md  Remove the deprecated `legacy_auth` setting. Use `auth.mode: token`.
```

This script picks the next SemVer version from the fragment kinds. It then prints the changelog section.

```python
"""Assemble changes/<id>.<kind>.md fragments into a CHANGELOG section."""
import pathlib
import sys
from datetime import date

ORDER = [("breaking", "Breaking changes"), ("added", "Added"), ("fixed", "Fixed")]


def assemble(version, frag_dir="changes"):
    frags = {kind: [] for kind, _ in ORDER}
    for path in sorted(pathlib.Path(frag_dir).glob("*.md")):
        ident, kind, _ = path.name.split(".", 2)
        if kind not in frags:
            sys.exit(f"unknown fragment kind '{kind}' in {path.name}")
        frags[kind].append(f"- {path.read_text().strip()} (#{ident})")
    lines = [f"## {version} ({date.today().isoformat()})", ""]
    for kind, title in ORDER:
        if frags[kind]:
            lines += [f"### {title}", ""] + frags[kind] + [""]
    return "\n".join(lines)


def next_version(current, frag_dir="changes"):
    major, minor, patch = (int(x) for x in current.split("."))
    kinds = {p.name.split(".")[1] for p in pathlib.Path(frag_dir).glob("*.md")}
    if "breaking" in kinds:
        return f"{major + 1}.0.0"
    if "added" in kinds:
        return f"{major}.{minor + 1}.0"
    return f"{major}.{minor}.{patch + 1}"


if __name__ == "__main__":
    version = next_version(sys.argv[1])
    print(assemble(version))
```

Run against version 1.4.2 with the three fragments above, the script proposes 2.0.0. Remove the breaking fragment and it proposes 1.5.0. With only the fix it proposes 1.4.3. Add a CI check that fails a pull request with no fragment unless it carries a `no-changelog` label.

Teams that prefer commit-driven automation can use release-please instead. It reads Conventional Commits on main. It keeps a release pull request open with the next version and changelog. Merging that pull request creates the tag and GitHub release. As of the snapshot, the googleapis/release-please-action repository lists v5.0.1. The v5 major moved the action to the Node 24 runtime.

```yaml
name: release
on:
  push:
    branches: [main]
permissions:
  contents: write
  issues: write
  pull-requests: write
jobs:
  release-please:
    runs-on: ubuntu-latest
    outputs:
      created: ${{ steps.rp.outputs.release_created }}
      tag: ${{ steps.rp.outputs.tag_name }}
    steps:
      - id: rp
        uses: googleapis/release-please-action@v5
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json
  publish:
    needs: release-please
    if: needs.release-please.outputs.created == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ needs.release-please.outputs.tag }}
      - run: ./scripts/publish.sh "${{ needs.release-please.outputs.tag }}"
```

```json
{
  "packages": {
    ".": {
      "release-type": "simple",
      "changelog-path": "CHANGELOG.md",
      "bump-minor-pre-major": true
    }
  }
}
```

The manifest file holds the current version, for example `{ ".": "1.4.2" }`. Build the release artifact once from the tag. Sign it and publish provenance as described in [Supply chain security](28-supply-chain-security.md).

### Current tool versions

These versions come from each project's GitHub releases page in December 2026. Check again before you pin.

| Tool | Approach | Latest release seen |
|---|---|---|
| release-please | Release pull request from Conventional Commits | v17.12.0. Action v5.0.1 |
| semantic-release | Fully automated release from Conventional Commits | v26.0.2 |
| Changesets | Per-package fragments for JavaScript monorepos | @changesets/cli 3.1.0 |
| git-cliff | Changelog generation from commits with templates | v2.14.2 |
| GoReleaser | Build, package and publish Go binaries | v2.20.5 |
| release-plz | Release pull requests for Rust crates | v0.5.0 |
| cargo-semver-checks | API break detection for Rust crates | v0.52.0 |

Sources: [release-please](https://github.com/googleapis/release-please/releases) · [release-please-action](https://github.com/googleapis/release-please-action/releases) · [semantic-release](https://github.com/semantic-release/semantic-release/releases) · [Changesets](https://github.com/changesets/changesets/releases) · [git-cliff](https://github.com/orhun/git-cliff/releases) · [GoReleaser](https://github.com/goreleaser/goreleaser/releases) · [release-plz](https://github.com/release-plz/release-plz/releases)

## Debugging walkthrough: a changelog that broke the product

In January 2026 the Claude Code CLI crashed on startup for many users. HN threads traced the cause. The tool parsed its own CHANGELOG.md at startup to show recent release notes. A release changed the version headers to include a date, such as `2.1.0 (2026-01-07)`. The code sorted the headers with a SemVer comparison. The comparison threw on the new format. A commenter linked the GitHub issue. They noted that no test enforced the changelog structure. Another commenter posted the community workaround. It patched the comparison to coerce the strings first. [HN on why a changelog broke the CLI](https://news.ycombinator.com/item?id=46532946) · [HN on the workaround](https://news.ycombinator.com/item?id=46532252)

Walk through the failure as a reviewer would.

1. Symptom. Every user crashes at startup with an invalid version error. Rolling back the package fixes it.
2. Trigger. The only change in the failing release that touches startup is a documentation file.
3. Root cause. A human-facing document became a machine-read input. Nobody declared it as an interface.
4. Detection gap. The release pipeline had no test that parsed the changelog the way the product does.

Fixes that generalize:

- Treat any file your product reads at runtime as an API with a schema. Generate release metadata as JSON at build time. Do not parse prose.
- Parse versions with a tolerant function and fall back gracefully. A bad changelog entry should hide release notes, not stop the program.
- Add a smoke test to the release pipeline that runs the built artifact once. A startup crash then blocks the release.
- Stage the rollout. A canary of a few percent of users would have caught a universal startup crash in minutes. See [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md).

## Release branches, backports and LTS

Release branches exist to keep supported versions alive while trunk moves on. The branch receives fixes. It never receives features.

The workflow that holds up is "trunk first". A fix lands on main with a regression test. A bot or a script then cherry-picks it onto each supported release branch. Each backport opens its own pull request and runs the full test suite on that branch. A February 2026 commenter warned against treating "just cherry-pick it" as the whole process. Outside web development, some industries keep strict compatibility promises. Old code states need real adaptation, not mechanical picks. [HN on backports that need adaptation](https://news.ycombinator.com/item?id=47082923)

This script is the local half of that workflow. It creates one backport branch per target and stops cleanly on conflict.

```bash
#!/usr/bin/env bash
# Usage: backport.sh <commit-on-main> <release-branch>...
# Creates one backport branch per release branch. Stops on conflict for a human.
set -euo pipefail
sha=$(git rev-parse --short "$1"); shift
git merge-base --is-ancestor "$sha" origin/main || { echo "$sha is not on main"; exit 1; }
for target in "$@"; do
  work="backport/${target#release/}/$sha"
  git switch -q -c "$work" "origin/$target"
  if git cherry-pick -x "$sha" >/dev/null; then
    echo "ready: $work (push it and open a pull request into $target)"
  else
    git cherry-pick --abort
    git switch -q -
    git branch -q -D "$work"
    echo "conflict: $sha does not apply to $target. Backport by hand."
  fi
done
```

The `-x` flag records the original commit in the message. Auditors and future backporters can then trace every fix to its trunk commit. A clean apply is not proof of correctness. The test run on the release branch is the real gate.

### How many LTS lines?

Each supported line costs backport work forever. The JDK's answer is a model one July 2024 commenter called "tip and tail". The tip gets features, performance work and fixes. It suits applications that are still evolving. Tail lines are forked from the tip every two years. They receive only security patches and fixes for severe bugs. That keeps them cheap because such fixes are rare. The point is that two audiences want different things. One compromise release train serves neither. [HN on the JDK tip and tail model](https://news.ycombinator.com/item?id=41011421)

LTS quality depends on how backports are tested. An April 2025 commenter in a GrapheneOS thread described Linux kernel LTS branches. Patches marked for stable get applied if they apply cleanly. Patches that do not apply cleanly mostly do not ship. Testing of the result is limited. Backport completeness also falls as a branch ages. Newer branches have more new bugs. Older branches miss more fixes. The project picks a branch with that balance in mind. [HN on Linux LTS backports](https://news.ycombinator.com/item?id=43670190)

Short release cycles change the LTS equation. A June 2026 commenter explained why NixOS loses some users. A new release ships every six months. The old one stops receiving updates almost at once. Compliance teams that demand every CVE be patched on a deadline find NixOS a poor fit. A January 2025 commenter contrasted stable distributions with NixOS. The stable ones backport fixes. NixOS instead relies on fast releases plus automated system tests that run on every backport pull request. [HN on NixOS without LTS](https://news.ycombinator.com/item?id=48735249) · [HN on backports versus fast releases](https://news.ycombinator.com/item?id=42718375)

### Where practitioners disagree: LTS versus keeping current

The Kubernetes LTS debate shows both sides. A February 2025 commenter questioned Canonical's 12-year Kubernetes LTS. Stable APIs such as the core v1 Pod have lasted a decade. LTS makes you depend on one vendor's backports. It blocks new features. Third-party operators will not offer matching LTS support. The commenter added that a team unable to upgrade every year or two will not manage it after twelve. A June 2026 commenter wanted the opposite. They asked for a five-year Kubernetes LTS with no API churn and matching managed offerings. In their view the upgrade treadmill costs more than older immutable infrastructure. See [Kubernetes in practice](17-kubernetes-in-practice.md) for the upgrade side. [HN against long Kubernetes LTS](https://news.ycombinator.com/item?id=43016464) · [HN for a Kubernetes LTS](https://news.ycombinator.com/item?id=48553371)

Conditions for each side:

- Long LTS is reasonable for software embedded in long-lived products, regulated systems and customers who cannot upgrade often. Price it as a product. Budget the backport engineering explicitly.
- Keeping current is reasonable when you control the whole stack and have strong automated tests. Frequent small upgrades then cost less than rare large ones.
- For vendors, offer at most two maintained lines plus the tip. Publish end-of-life dates when you cut each line.

The handbook's recommendation: write an LTS policy before the first customer asks for one. State how many lines you support, for how long and what qualifies for a backport. Security fixes and data-loss bugs qualify. Features never do.

## Checklist

- You can name your version scheme and why it fits what you ship.
- Libraries follow SemVer strictly. A mechanical API check runs where tooling exists.
- Hosted services use a build id that maps to one commit.
- Each user-visible change carries a changelog fragment written at review time.
- Releases are cut by automation from a tag. Nobody edits version numbers by hand.
- Any file the product reads at runtime has a schema and a test.
- Release pipelines run a smoke test of the built artifact before publishing.
- Release branches receive fixes only. Every fix lands on trunk first.
- Backports are cherry-picked with `-x`, opened as pull requests and fully tested per branch.
- A written LTS policy states supported lines, durations and backport criteria.
- Tool versions in pipelines are pinned and checked against release pages on a schedule.
