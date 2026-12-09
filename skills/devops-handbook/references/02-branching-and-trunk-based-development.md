# Branching and trunk-based development

[Back to the guide](index.md)

This chapter covers how code moves from a developer's machine into the main line. It compares trunk-based development with long-lived branches and Gitflow. It explains the conditions where each one is reasonable. It then covers the practices that make short-lived branches work at speed: small pull requests, fast review, stacked changes and a few guardrails you can automate. Branching sets the batch size of every change. Batch size drives lead time, change fail rate and how hard a rollback is. Read [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md) for keeping main green under heavy merge traffic. Read [Feature flags](09-feature-flags.md) for hiding unfinished work on trunk. Read [Release engineering and versioning](11-release-engineering-and-versioning.md) for release branches and backports.

## The terms

Teams argue past each other because they use the same words for different things. Fix the definitions first.

- **Trunk** is the single shared branch. Most repositories call it `main`.
- **Trunk-based development** means every developer integrates into trunk at least once a day. Branches, if any, live for hours. DORA's capability page gives three practices linked to better delivery performance in its 2016 and 2017 data. Keep three or fewer active branches. Merge to trunk at least daily. Have no code freezes and no integration phases. [DORA on trunk-based development](https://dora.dev/capabilities/trunk-based-development/)
- **Scaled trunk-based development** adds short-lived branches and pull requests. Each branch is reviewed and merged within a day or so.
- **GitHub flow** is the same idea in GitHub's vocabulary. Branch from main, open a pull request, merge and deploy.
- **Gitflow** keeps a `develop` branch for integration and a `main` branch for released code. Feature, release and hotfix branches move changes between them.
- **Environment branches** map a branch to each environment. A merge from `staging` to `prod` is the deploy.

Trunk-based development does not forbid code review or branches. This is the most common misreading on HN. A February 2026 commenter said the practice avoids long-lived branches for releases and whole features. Small branches that get reviewed and merged quickly are fine. A July 2025 commenter described Google's setup. Nobody submits to main without review. The change or stack of changes goes up for review and lands after approval. They suggested thinking of it as a rebase request rather than a pull request. A February 2025 commenter drew the line clearly. A pull request off main that is reviewed and merged within an hour counts. Long-lived branches or a release branch that differs from production do not. [HN on short-lived branches in trunk-based development](https://news.ycombinator.com/item?id=47098895) · [HN on review at Google](https://news.ycombinator.com/item?id=44665543) · [HN on where the line sits](https://news.ycombinator.com/item?id=43036251)

## Why long-lived branches hurt

A long-lived branch delays integration. Every day it stays open, trunk moves further away. The eventual merge combines two sets of changes that nobody tested together.

The cherry-pick problem is the sharpest version. A June 2024 commenter explained it. With a separate development branch, someone eventually asks to ship feature B but not feature A. Everything was tested with B on top of A. Now B must stand alone. Nobody tested that. With trunk-based development, every production build sits on one linear history that CI checked. Work that must stay hidden goes behind a feature flag. That commenter found that removing cherry-picks made a large difference to reliability. [HN on cherry-picking untested combinations](https://news.ycombinator.com/item?id=40827048)

Environment branches have their own failure set. A July 2025 commenter listed what their team saw with a branch per environment. They had merge conflicts between dev, QA and prod branches. Hotfixes were forgotten on one branch. Baselines drifted apart. The team moved to one main branch. Pipelines now promote the same artifact between environments instead of merging branches. Another July 2025 commenter said the original trunk-based debate was about exactly this. Trunk produces versioned artifacts. Each environment receives a deployment of an artifact, not a merge. See [Continuous delivery and environments](07-continuous-delivery-and-environments.md) for build once, promote many. [HN on dropping environment branches](https://news.ycombinator.com/item?id=44732278) · [HN on artifacts versus branches](https://news.ycombinator.com/item?id=44656452)

Small commits also make rollback simple. A February 2026 commenter preferred small reviewable commits to trunk because each one can be reverted cleanly. Bigger commits are more likely to tangle a rollback with unrelated changes. That commenter would rather have a partial feature in production behind a flag than a long-lived branch. [HN on small commits and rollback](https://news.ycombinator.com/item?id=47099537)

## Where practitioners disagree: trunk versus Gitflow

The strongest trunk advocates go far. A July 2025 commenter with two decades in industry called feature branches and set releases fake safety gaps for teams that do not trust their developers. They also pointed at management. Feature branching makes it easy to cut testing. Trunk-based development needs functional teams that accept shared norms. A November 2026 commenter said it took them a while to switch to deploying only main with feature flags. They now consider their old attachment to release branches and Gitflow a mistake. [HN on fake safety gaps](https://news.ycombinator.com/item?id=44656092) · [HN on a convert from Gitflow](https://news.ycombinator.com/item?id=50633518)

The other side has real cases too. A July 2025 commenter used trunk-based development heavily and was not a fan. Quality was hard to hold, especially on remote teams. They preferred "trunk-based deployments": keep main deployable and ship from it, but use pull requests for context and review. A February 2025 commenter had worked with everyone pushing straight to Perforce. They preferred pull requests because review happens before the merge. They also hated three-month mega pull requests. They concluded both systems can work and both can fail. [HN on trunk-based deployments with PRs](https://news.ycombinator.com/item?id=44656275) · [HN on both systems](https://news.ycombinator.com/item?id=43032109)

A February 2026 commenter described a legitimate need for branches. Their work mixes month-long features with multiple review rounds, normal iteration work and emergency fixes. Each stream has its own QA and release timeline. What goes into a release can change until the last minute. Building a release branch from selected feature branches is simpler for them than flags. Their platform does not support flags well. They accept the merge conflict cost and manage it with planning. [HN on a team that needs release branches](https://news.ycombinator.com/item?id=47073231)

The product type decides more than taste. A February 2026 commenter said trunk-based development fits a single deployed product such as a SaaS. If you distribute software that others deploy, you need versioned releases. Another February 2026 commenter put the boundary the same way. Trunk simplifies life whenever you can always fix forward or roll back. It stops fitting when releases go out with separately tracked versions that need fixes for years. A third commenter saw Gitflow's full machinery as a tool for multiple concurrent releases. They called that uncommon in a SaaS world. They added that lateral movement of commits between branches is valuable for backporting security fixes. [HN on SaaS versus distributed software](https://news.ycombinator.com/item?id=47099639) · [HN on fix forward or roll back](https://news.ycombinator.com/item?id=47059744) · [HN on Gitflow for concurrent releases](https://news.ycombinator.com/item?id=47063237)

Gitflow's author agrees with that boundary. In a March 2020 note on the original post, Vincent Driessen wrote that web apps are continuously delivered and rarely need several supported versions. He suggested a simpler workflow such as GitHub flow for those teams. He kept Gitflow for explicitly versioned software and for software with several supported versions in the wild. [A successful Git branching model, with the 2020 note](https://nvie.com/posts/a-successful-git-branching-model/)

Copying the diagram without the context is the real anti-pattern. A February 2026 HN thread covered a garbled copy of the Gitflow diagram on a Microsoft documentation page. A commenter noted the page had been live for about five months before anyone fixed it. They said teams were already able to cargo-cult Gitflow by copying the picture without reading the text. [HN on cargo-culting the Gitflow diagram](https://news.ycombinator.com/item?id=47058463)

Use this table to choose.

| Your situation | Branching model |
|---|---|
| One production deployment of a web service or SaaS | Trunk-based development with short-lived pull requests |
| Mobile app with store review delays | Trunk plus a short release branch cut per store submission |
| Library or self-hosted product with one supported version | Trunk plus tags. Patch from trunk |
| Product with several supported versions or LTS | Trunk plus long-lived release branches that only receive backports |
| Regulated release with a formal sign-off window | Trunk plus a release branch frozen for sign-off. Keep the window short |
| Team cannot ship partial work behind flags | Fix the flag gap first. Use short feature branches meanwhile |

In every row, new work lands on trunk first. Release branches receive fixes. They never receive features. See [Release engineering and versioning](11-release-engineering-and-versioning.md) for the backport workflow.

## PR size and review latency

Small batches only work if review keeps up. A pull request that waits two days for review becomes a long-lived branch by accident. Review latency and pull request size are the two inner measures behind change lead time.

AI coding tools made this problem acute in 2025 and 2026. An August 2026 thread was titled as a rant against huge pull requests. One commenter argued that a pull request too big for others to review is too big for its author to review. That author has delegated understanding of the code to a model. A March 2026 commenter described the same dynamic in DORA terms. Agents produce complete draft pull requests fast. Review becomes the scarce resource. Teams then batch more into each change. [HN on pull requests too big to review](https://news.ycombinator.com/item?id=49307817) · [HN on review as the bottleneck](https://news.ycombinator.com/item?id=47266366)

Practitioners disagree on whether large changes can always be split. An August 2026 commenter had worked for someone who demanded small pull requests as a matter of faith. Some features could not be half done. They had to be complete to demo. A reply disagreed. That commenter had never met a large feature that could not be staged as several pull requests behind feature flags. They pointed to Chromium's extensive use of flags. Another commenter in the thread found models handle small, ordered commits poorly. Sequencing work for review takes far more context. [HN on features that cannot be split](https://news.ycombinator.com/item?id=49306730) · [HN on staging large features with flags](https://news.ycombinator.com/item?id=49307481) · [HN on models and small commits](https://news.ycombinator.com/item?id=49306219)

Both sides have a condition where they are right. A large mechanical change such as a dependency upgrade or a rename can be one big pull request. The reviewer checks the mechanism and spot-checks the output. A change that adds behavior needs splitting. The reviewer must understand each decision.

An August 2026 commenter described what worked in their organization. Feedback to individuals helped at first. Two things helped more. The first was a small GitHub Actions check that comments on large pull requests. Large ones are allowed, but the author must justify them. The second was early access to GitHub's stacked pull requests. The team also told its coding agent to produce stacks of small pull requests. [HN on a size check plus stacked PRs](https://news.ycombinator.com/item?id=49326135)

## Worked example: guardrails you can automate

Here is a size check in that spirit. It counts changed lines against the base branch. It skips lockfiles and test snapshots. It comments when the total passes 400 lines. The threshold is a starting point. Tune it from your own data.

```yaml
name: pr-size
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
  pull-requests: write
jobs:
  size:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - name: Measure the diff
        id: diff
        run: |
          base="origin/${{ github.base_ref }}"
          changed=$(git diff --numstat "$base"...HEAD -- . ':(exclude)*.lock' ':(exclude)**/__snapshots__/**' \
            | awk '{ s += $1 + $2 } END { print s + 0 }')
          echo "lines=$changed" >> "$GITHUB_OUTPUT"
      - name: Warn on large pull requests
        if: steps.diff.outputs.lines > 400
        env:
          GH_TOKEN: ${{ github.token }}
          LINES: ${{ steps.diff.outputs.lines }}
        run: |
          gh pr comment "${{ github.event.pull_request.number }}" --body \
            "This pull request changes $LINES lines. Consider splitting it into a stack. If it must stay large, explain why in the description."
```

Keep the check advisory. A hard block teaches people to game the count. In production, pin third-party actions to a commit SHA. See [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md).

The second guardrail is branch age. This script lists remote branches whose last commit is older than a limit. Run it daily and post the result to the team channel.

```bash
#!/usr/bin/env bash
# List remote branches whose last commit is older than MAX_DAYS. Run after git fetch --prune.
set -euo pipefail
MAX_DAYS="${1:-3}"
now=$(date +%s)
git for-each-ref --format='%(committerdate:unix) %(refname:short) %(authorname)' refs/remotes/origin \
  | while read -r ts ref author; do
      case "$ref" in origin/HEAD|origin|origin/main|origin/release/*) continue ;; esac
      age=$(( (now - ts) / 86400 ))
      if [ "$age" -gt "$MAX_DAYS" ]; then
        printf '%4d days  %-40s %s\n' "$age" "${ref#origin/}" "$author"
      fi
    done | sort -rn
```

Treat the list as a conversation starter. A branch that is a week old is a design problem, not a discipline problem. Either the change needs splitting or it needs a flag.

Measure review latency too. Track the median time from "ready for review" to first review per team. Show it next to change lead time. Some teams set a working agreement such as "first review within four business hours". The number matters less than having one the team owns.

## Stacked changes

A stack is a chain of small dependent changes. Each change builds on the one below it. Each one gets reviewed on its own. The stack lands in order. Phabricator and Gerrit supported this workflow for years. GitHub added it in 2026.

GitHub's timeline is worth knowing because comments from different months describe different states. An April 2026 announcement drew a large HN thread. Public preview arrived at the end of July 2026. GitHub's October 6, 2026 changelog declared stacked pull requests generally available on all github.com plans. That post says a stack now enters the merge queue as a single merge group. Rebasing an unchanged stack preserves approvals. Auto-merge for stacks was rolling out over the following weeks. GitHub also reported a 5 percent improvement in time to merge for heavy users. That figure is vendor-reported. [GitHub changelog on stacked pull requests](https://github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available)

An April 2026 commenter explained the value. Stacks let you build on work that has not merged yet. Reviewers can review pieces of a larger change independently. That commenter used a stack for a React Native upgrade in a monorepo. The change had to land at once, but review in small pieces was far easier. Another April 2026 commenter clarified a common confusion. Merge queues are an integration method. Stacks are a development method for separate but dependent changes. The two are orthogonal. [HN on why stacks help reviewers](https://news.ycombinator.com/item?id=47758050) · [HN on stacks versus merge queues](https://news.ycombinator.com/item?id=47758076)

The skeptics have a point. An August 2025 commenter said stacks add complexity to solve a problem that frequent small changes avoid. A reply asked how you do frequent small changes without stacks. Either you wait for each review before writing the next change, or you hold commits locally. Stacks decouple the author's pace from the reviewer's pace. An April 2026 commenter offered an alternative for a typical feature. Merge the API with tests first. Merge the UI behind a flag with stub responses. Then merge one small glue change. No stack is needed. A July 2026 commenter struggled with reviewing a database or API change without seeing how it is used. They resolved it by treating each stacked pull request as one commit of a clean larger pull request. [HN on stacks as complexity](https://news.ycombinator.com/item?id=44969900) · [HN on decoupling author and reviewer](https://news.ycombinator.com/item?id=44973631) · [HN on splitting without a stack](https://news.ycombinator.com/item?id=47763720) · [HN on reviewing a stack](https://news.ycombinator.com/item?id=49118837)

When to use which:

- Independent changes that can merge in any order do not need a stack. Open separate pull requests.
- Dependent changes where the lower ones are useful alone suit a stack. Each layer merges when approved.
- One logical change that must land atomically suits a stack reviewed in pieces and merged as a group.
- Teams with a merge queue should confirm their queue handles stacks before adopting them. An August 2026 commenter could not use stacks until GitHub's queue supported them. A July 2026 commenter with a custom queue wanted to land several stacked pull requests at once instead of one rebase and CI run per layer. [HN on stacks and merge queues](https://news.ycombinator.com/item?id=49129824) · [HN on landing a stack in one CI run](https://news.ycombinator.com/item?id=49116142)

Tooling outside GitHub also helps. Jujutsu treats a change as an object that survives rewrites. It rebases the rest of a chain automatically when you edit a change in the middle. An October 2025 commenter credited Jujutsu for their productivity. They tied most of the gain to their team's practices: trunk-based development, small atomic commits and fast review turnaround. [HN on Jujutsu and trunk-based development](https://news.ycombinator.com/item?id=45766312)

## Migration path: from Gitflow to trunk

This sequence is the handbook's synthesis. It suits a SaaS team on Gitflow with a two-week release train.

1. Measure the baseline. Record branch ages, median pull request size, review latency and change lead time for one month.
2. Make `develop` and `main` identical. Deploy from `main` only. Stop merging features into release branches.
3. Add a feature flag system. Ship one real feature dark behind a flag. See [Feature flags](09-feature-flags.md).
4. Turn on the size check and the branch age report. Agree on a review latency target.
5. Shorten the release train from two weeks to one week. Then move to daily deploys of `main`.
6. Delete `develop`. Keep release branches only if you support several versions in the field.
7. Add a merge queue once merge traffic causes broken builds on `main`. See [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md).

Watch for one specific failure during the move. A January 2024 commenter described a team that adopted trunk-based development without a clear release process. Branches were deleted on merge and everything was rebased. Whoever was picked to cut a release spent half a day figuring out how. Write the release procedure down before you switch. Automate it as soon as it is stable. [HN on a trunk switch without a release process](https://news.ycombinator.com/item?id=39084671)

## Failure walkthrough: the hotfix that only reached one branch

This walkthrough is the handbook's synthesis of failure patterns from the comments above.

A team runs Gitflow. Version 3.2 is in production from `main`. Version 3.3 is stabilizing on `release/3.3`. `develop` holds work for 3.4.

Day 1. A payment bug appears in production. A developer branches `hotfix/3.2.1` from `main`, fixes the bug and merges the hotfix into `main`. Production gets 3.2.1. Under pressure, nobody merges the hotfix into `release/3.3` or `develop`.

Day 9. Version 3.3 ships from `release/3.3`. The payment bug returns. The incident review finds the fix exists only on `main`.

Day 10. The team cherry-picks the fix onto `release/3.3`. The code around it changed in 3.3. The cherry-pick applies cleanly but calls a function that 3.3 renamed with new behavior. Tests on the release branch do not cover that path. The second fix ships broken.

Root causes:

- Several long-lived branches each represented a different "truth".
- The hotfix procedure depended on a person remembering three merges.
- A clean cherry-pick was treated as a correct one.

Fixes:

1. Land every fix on trunk first. Then backport to each supported branch with an automated job that opens a pull request per branch.
2. Run the full test suite on each backport pull request. A clean apply proves nothing about behavior.
3. Reduce the number of supported branches. For a SaaS product the answer is one.
4. Add a regression test with the original fix. The test travels with every backport.

## Checklist

- Trunk is the only branch that receives new features.
- Branches live hours to a day or two. A daily report lists anything older.
- Every change is reviewed before it lands. Review does not wait more than a working day.
- Pull requests that add behavior stay small. Large mechanical changes are labeled and justified.
- Unfinished work ships dark behind feature flags instead of waiting on a branch.
- Environments receive versioned artifacts. No branch maps to an environment.
- Release branches exist only when you support several versions. They receive backports, never features.
- Fixes land on trunk first. Backports are automated and tested on each branch.
- Stacks are used for dependent changes. Your merge queue supports them before you adopt them.
- The release procedure is written down and automated before you switch models.
