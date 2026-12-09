# CI credentials and pipeline security

[Back to the guide](index.md)

A CI pipeline holds more power than most engineers. It can push to the main branch, publish packages, sign releases and deploy to production. This chapter covers how attackers reach those credentials and how to take them away. It explains OIDC federation to cloud providers and the risks of `pull_request_target` and similar triggers. It covers pinning actions, the tj-actions and later incidents and self-hosted runners. It also lists the GitHub Actions security features that changed in 2026. It includes a small script that scans workflow files for unpinned actions and risky triggers. This chapter treats the pipeline as an attack surface. For pipeline structure and runner choice see [CI pipeline design](03-ci-pipeline-design.md). For dependency attacks see [Supply chain security](28-supply-chain-security.md). For runtime secrets see [Configuration and secrets](15-configuration-and-secrets.md).

## Why attackers go after CI

Credentials gather in CI. A single pipeline may hold a cloud deploy role, a registry token, a package publish token and a signing key. The pipeline also runs third-party code on every job. Actions, build plugins and test dependencies all execute with access to those credentials.

The HN record from 2025 and 2026 shows the result. In March 2026 the Trivy scanner's GitHub Actions were compromised. LiteLLM ran Trivy in CI. The attacker took LiteLLM's CI credentials, including a PyPI token and a GitHub token. Malicious LiteLLM releases followed. In September 2026 an automated pentest found a GitHub token with admin rights in a company's Docker build history. In December 2026 HashiCorp disclosed a breach of its CI systems. A commenter read the disclosure as long-lived static credentials sitting in GitHub Actions secrets. [HN on the Trivy to LiteLLM chain](https://news.ycombinator.com/item?id=47506354) · [HN on a token in Docker build history](https://news.ycombinator.com/item?id=49717393) · [HN on static credentials in HashiCorp CI](https://news.ycombinator.com/item?id=50798168)

Developer machines feed the same chain. In May 2026 GitHub confirmed that about 3,800 of its internal repositories were accessed. The entry point was a malicious VS Code extension on an employee's machine. A commenter explained the mechanics. The malware collected every token and key on the machine. The attackers then checked what each one could reach. [HN on how stolen tokens reach repositories](https://news.ycombinator.com/item?id=48204905)

## Inventory the credentials first

You cannot protect credentials you have not listed. Start with a table for each repository.

| Credential | Where it lives | Lifetime | Replace with |
|---|---|---|---|
| `GITHUB_TOKEN` | Issued per job | Job duration | Keep it. Set minimal `permissions`. |
| Cloud access keys | Repository or org secrets | Until rotated | OIDC federation to a cloud role |
| Package publish token | Secrets | Months or years | Trusted publishing |
| Personal access token (PAT) for cross-repo work | Secrets | Up to a year or none | GitHub App installation token |
| Signing key | Secrets | Years | Sigstore keyless signing or a KMS key behind OIDC |
| Deploy SSH key | Secrets | Until rotated | OIDC to a deploy service or a short-lived certificate |

Every row that says "until rotated" is a credential an attacker can use after they leave your pipeline. The goal is to empty the second column of anything long-lived.

## OIDC federation to cloud providers

OIDC federation lets a job prove who it is to a cloud provider. No stored key is involved. The job asks GitHub for a signed token. The token names the repository, the branch or environment and the workflow. The cloud provider checks the signature against GitHub's public keys. It then compares the claims with a trust policy. A match returns short-lived cloud credentials. A 2024 commenter summarized the flow. GitHub issues the token. Your cloud trusts tokens from GitHub that match conditions you wrote. [HN on how GitHub OIDC works](https://news.ycombinator.com/item?id=38871267)

A deploy job on AWS looks like this:

```yaml
name: deploy
on:
  push:
    branches: [main]
permissions: {}
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@dc15517bef6b1d2dbba9c6871a971c61ecfbc08e # v6.3.2
        with:
          role-to-assume: arn:aws:iam::111122223333:role/orders-deploy
          aws-region: eu-west-1
      - run: ./scripts/deploy.sh
```

The role's trust policy decides which workflows may assume it:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:example-org/orders:environment:production"
      }
    }
  }]
}
```

The `sub` condition is the whole security boundary. It ties the role to one repository and one GitHub environment. Protect that environment with required reviewers and a branch rule. Only reviewed code on `main` can then deploy. A trust policy without a `sub` condition trusts every GitHub repository in the world. A March 2026 commenter cited Google's Cloud Threat Horizons report for H1 2026. It described attackers who gained AWS admin access through exactly this kind of loose OIDC trust policy. [HN on OIDC trust policy misconfiguration](https://news.ycombinator.com/item?id=47402591)

GitHub changed the `sub` format in 2026. Repositories created after July 15, 2026 get an immutable subject that includes numeric owner and repository IDs. An example is `repo:octo-org@123456/octo-repo@456789:ref:refs/heads/main`. The change stops a recycled organization name from matching an old trust policy. Older repositories keep the previous format unless they opt in. Check which format your repositories use before you write the condition. [GitHub OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)

OIDC has limits. A January 2025 commenter pointed out that the GitHub token is a bearer token. A compromised step can send it elsewhere and use it until it expires. Nothing in the token attests to the state of the build machine. Short role sessions and narrow role permissions limit the damage. [HN on OIDC tokens as bearer tokens](https://news.ycombinator.com/item?id=42790463)

Not every platform supports federation. A May 2026 commenter could not get OIDC from one PaaS to AWS. An October 2026 commenter moved private projects to a self-hosted Gitea and lost OIDC publishing to npm and the Play Store. Where federation is missing, store a narrowly scoped key, rotate it on a schedule and alert on its use from unexpected addresses. [HN on a PaaS without OIDC](https://news.ycombinator.com/item?id=48193964) · [HN on losing OIDC after leaving GitHub](https://news.ycombinator.com/item?id=50311021)

## Least privilege for the job token

Set `permissions: {}` at the top of every workflow. Grant each job only what it needs. A test job needs `contents: read`. A job that comments on pull requests needs `pull-requests: write`. Only the deploy job needs `id-token: write`.

Replace personal access tokens with GitHub App installation tokens. An app token is scoped to chosen repositories and expires within an hour. A PAT acts as a person across every repository that person can reach. Fine-grained PATs narrow the scope but still live for months. A May 2026 commenter wanted to use fine-grained tokens everywhere after the GitHub breach. Missing permissions, such as reading check results, kept pushing them back to broad tokens. Expect that friction and budget time for it. [HN on fine-grained token gaps](https://news.ycombinator.com/item?id=48214278)

Set `persist-credentials: false` on checkout. Otherwise the token stays in the local git config for every later step to read. Put production credentials behind a GitHub environment with required reviewers. An environment secret is not available to a job that does not name the environment.

A January 2024 commenter on the PyTorch runner attack listed the producer side of this. Make read-only the default for new workflows. Keep permissions fine-grained. Minimal tokens stop an attacker from rewriting workflow files to move sideways. [HN on defaults after the PyTorch attack](https://news.ycombinator.com/item?id=38993375)

## Privileged triggers

Most GitHub Actions breaches on HN involve a trigger that runs with the base repository's privileges on input an outsider controls. The main ones are `pull_request_target`, `workflow_run`, `issue_comment` and `issues`.

`pull_request_target` runs the workflow from the base branch with a write token and access to secrets. It exists for labeling and commenting on pull requests from forks. Trouble starts when the job also checks out and runs the fork's code. A May 2026 commenter on the TanStack compromise put it simply. The project did not understand the threat model of this trigger. [HN on the pull_request_target threat model](https://news.ycombinator.com/item?id=48102987)

The incidents follow the same shape:

- **Ultralytics, December 2024.** A workflow injection let an attacker publish backdoored releases to PyPI. The author of one analysis noted the hole was reintroduced after a first fix. [HN on the Ultralytics timeline](https://news.ycombinator.com/item?id=42357972)
- **Nx, August 2025.** Workflows ran with a read and write token when anyone opened or edited a pull request. The attacker took an npm token from there. [HN on the Nx workflow token](https://news.ycombinator.com/item?id=45046546)
- **Cline, March 2026.** An issue title carried a prompt injection into an AI triage workflow. The workflow had only read access to contents. It could still poison the Actions cache. A less restricted workflow then restored the poisoned cache. One commenter said the `issues` trigger is as dangerous as `pull_request_target`. [HN on the read-only workflow that poisoned the cache](https://news.ycombinator.com/item?id=47273601) · [HN on the issues trigger](https://news.ycombinator.com/item?id=47265763)
- **TanStack, May 2026.** A `pull_request_target` job that checked bundle size shared the cache scope of `main`. The attacker poisoned the pnpm store. The release workflow restored it and published malware. [HN on the TanStack cache poisoning](https://news.ycombinator.com/item?id=48102883)
- **Snowflake, August 2026.** An issue workflow expanded `${{ github.event.issue.title }}` inside a shell script. A commenter showed that zizmor flags the line as template injection. Another noted an `if:` guard that looked protective but always evaluated true on `issues` events. [HN on the template injection](https://news.ycombinator.com/item?id=49333161) · [HN on the fail-open condition](https://news.ycombinator.com/item?id=49333456)

A May 2026 commenter described the mental model problem. The cache scope rules are buried in YAML semantics that few engineers can explain. A second commenter proposed the rule GitHub later shipped. Privileged pull request jobs may read the cache but never write it. [HN on cache scope as a hidden rule](https://news.ycombinator.com/item?id=48106119) · [HN on read-only caches for pull_request_target](https://news.ycombinator.com/item?id=48105152)

### What GitHub changed in 2026

GitHub shipped several defaults in 2026 that target these attacks. Dates come from the GitHub changelog.

- **June 18, 2026.** `actions/checkout` refuses to check out a fork's pull request head inside `pull_request_target`. The opt-out input is named `allow-unsafe-pr-checkout`. The name is meant to stand out in review. [Safer pull_request_target defaults](https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/)
- **September 10, 2026.** The `cache-mode` setting controls cache access per workflow or job. The values are `read`, `write`, `write-only` and `none`. Low-trust events such as `pull_request_target` default to `read`. [Cache access with cache-mode](https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode/)
- **October 28, 2026.** Workflow dependency lockfiles became generally available. They are covered below. [Workflow lockfiles GA](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/)
- **December 2, 2026.** A default policy blocks `pull_request_target` in public repositories that had no event policy of their own. Private and internal repositories are not affected. An existing policy that allows the event still applies. [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) · [HN on the December 2 enforcement](https://news.ycombinator.com/item?id=50608904)
- **November and December 2026.** Secret scanning now covers Actions workflow logs. Alerts for leaked secrets in logs became generally available on December 8. [Secret scanning in workflow logs](https://github.blog/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/)

These defaults help new and careless setups. They do not fix a workflow that opted out. They do not cover `issues`, `issue_comment` or `workflow_run`.

### Pass untrusted input through the environment

Template injection is the easiest of these holes to close. GitHub expands `${{ }}` expressions before the shell runs. An issue title that contains `"; curl ... | sh; "` becomes part of the script. Move every untrusted value into an `env:` entry. The shell then sees a variable, not code.

```yaml
on:
  issues:
    types: [opened]
permissions: {}
jobs:
  label:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - env:
          TITLE: ${{ github.event.issue.title }}
          NUMBER: ${{ github.event.issue.number }}
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
        run: |
          case "$TITLE" in
            *crash*) gh issue edit "$NUMBER" --add-label bug ;;
          esac
```

The job can still be fooled into adding a wrong label. It cannot be made to run attacker code. The token can only edit issues. Issue edits are the whole blast radius.

## Pinning actions

A tag such as `@v4` is a pointer the action's owner can move. In March 2025 an attacker with a stolen token for the tj-actions bot account moved every tag of `tj-actions/changed-files` to a malicious commit. The commit dumped runner memory into the build log. Secrets in public repositories became readable by anyone. The Renovate maintainer noted on HN that many people still assume git tags are immutable. They are not. [HN on the moved tags](https://news.ycombinator.com/item?id=43369588) · [HN on the bot account token](https://news.ycombinator.com/item?id=43375487) · [HN on tags not being immutable](https://news.ycombinator.com/item?id=43372246)

Pinning to a full commit SHA fixes the pointer problem. It has three gaps that practitioners found the hard way.

- **One hop only.** The pinned action may call other actions by tag. An April 2026 commenter noted that pinning protects only the first level. [HN on SHA pinning reaching one hop](https://news.ycombinator.com/item?id=47942204)
- **Interior mutability.** The action itself may download "latest" binaries at run time. The Trivy action appeared to do this. A March 2026 commenter audited their CI and found two pinned actions that fetched unpinned code inside. [HN on actions fetching latest binaries](https://news.ycombinator.com/item?id=47474324) · [HN on unpinned fetches inside pinned actions](https://news.ycombinator.com/item?id=47496869)
- **Fork commits.** GitHub resolves a SHA in a repository's fork network. A March 2026 commenter warned that a pinned SHA can point at a commit that exists only in a fork. Check that the SHA belongs to the action's own repository. [HN on SHAs from forks](https://news.ycombinator.com/item?id=47266400)

### Workflow lockfiles

GitHub's workflow lockfiles address the first and third gaps. The `gh actions-lock` extension writes `.github/workflows/actions.lock`. The file records a commit for every action, including transitive ones. At run time GitHub rejects a commit that exists only in a fork or is no longer reachable from the recorded tag. GitHub's docs now say a lockfile supersedes SHA pinning for repositories that adopt it. An organization policy can require lockfiles. [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)

The zizmor maintainer listed caveats in November 2026. Calls to reusable workflows are not locked. Docker image references are not locked. Actions that run `npx` or download binaries remain mutable. Composite actions are locked through their callers. The default lock command also strips SHA pins from a composite action itself. External callers of that action then lose their pinning. [HN on lockfile caveats](https://news.ycombinator.com/item?id=50459919)

The handbook's recommendation: adopt the lockfile. Keep reusable workflow calls pinned by SHA by hand. Pin container images by digest. Let Dependabot update actions with a cooldown of about seven days.

## Self-hosted runners

Self-hosted runners are cheaper and faster. They can reach private networks. They also turn every job into code running on your infrastructure. A May 2025 commenter warned that people expect self-hosted runners to fix GitHub Actions security problems. They do not. The defaults are not secure for public repositories. A runner vendor added that a persistent runner with a broad IAM role is an attacker's way into your cloud. That vendor treats each runner as untrusted and destroys it after one job. [HN on self-hosted runner defaults](https://news.ycombinator.com/item?id=43931767) · [HN on persistent runners and IAM](https://news.ycombinator.com/item?id=43925593)

The PyTorch attack in January 2024 showed the persistence risk. A first-time contributor's pull request ran on a self-hosted runner. The attacker left a process behind. Later jobs on the same machine handled release credentials. A commenter noted that persistence was most of the attack. An ephemeral container per job would have forced a container escape. A November 2024 commenter called this a very common mistake. That commenter knew of a similar report against PyTorch from 2022. [HN on runner persistence in the PyTorch attack](https://news.ycombinator.com/item?id=38994506) · [HN on repeat runner leaks](https://news.ycombinator.com/item?id=42132983)

Rules for self-hosted runners:

- Never attach a self-hosted runner to a public repository.
- Use ephemeral runners that take one job and are destroyed. Actions Runner Controller and the major runner vendors support this.
- Give the runner machine no cloud permissions of its own. Jobs get credentials through OIDC.
- Separate runner groups by trust. Release jobs do not share machines with pull request jobs.
- Restrict network egress to the registries and endpoints your builds need.

## A small workflow scanner

The script below checks workflow files for the problems in this chapter. It flags actions not pinned to a SHA and privileged triggers. It also flags PR head checkouts in privileged workflows, untrusted event fields inside `run:`, missing `permissions` blocks and self-hosted runners reachable from pull requests. It needs Python 3.8 or later and PyYAML. It is a teaching tool. For production use, run zizmor or actionlint as well. [HN recommending zizmor](https://news.ycombinator.com/item?id=50609347)

```python
#!/usr/bin/env python3
"""Flag unpinned actions and risky triggers in GitHub Actions workflows.

Usage: python scan_workflows.py [path ...]   (default: .github/workflows)
Exit code 1 when any HIGH finding exists.
"""
import re
import sys
from pathlib import Path

import yaml

SHA = re.compile(r"^[0-9a-f]{40}$")
RISKY = {"pull_request_target", "workflow_run", "issue_comment", "issues"}
UNTRUSTED = re.compile(
    r"\$\{\{\s*github\.(event\.(issue|comment|review|pull_request|head_commit|commits|discussion)"
    r"[\w.\[\]*]*\.(title|body|message|ref|label|name|email)|head_ref)\s*\}\}")
PR_HEAD = re.compile(r"github\.event\.pull_request\.head\.(sha|ref)|refs/pull/")


def triggers(doc):
    on = doc.get("on", doc.get(True))  # PyYAML reads a bare `on:` key as True
    if isinstance(on, str):
        return {on}
    if isinstance(on, list):
        return set(on)
    return set(on or {})


def check_uses(ref, where, out):
    if ref.startswith("./"):
        return  # local action, reviewed with the repository
    if ref.startswith("docker://"):
        if "@sha256:" not in ref:
            out.append(("MEDIUM", where, f"container not pinned by digest: {ref}"))
        return
    target, _, version = ref.partition("@")
    if not SHA.match(version):
        out.append(("HIGH", where, f"action not pinned to a commit SHA: {ref}"))


def scan(path):
    out = []
    doc = yaml.safe_load(path.read_text(encoding="utf-8")) or {}
    trig = triggers(doc)
    risky = sorted(trig & RISKY)
    if risky:
        out.append(("MEDIUM", path.name, f"privileged trigger(s): {', '.join(risky)}"))
    if "permissions" not in doc:
        out.append(("MEDIUM", path.name, "no top-level permissions block"))
    for job_id, job in (doc.get("jobs") or {}).items():
        where = f"{path.name}:{job_id}"
        if "uses" in job:  # reusable workflow call
            check_uses(job["uses"], where, out)
            if job.get("secrets") == "inherit":
                out.append(("MEDIUM", where, "passes all secrets with secrets: inherit"))
        runs_on = str(job.get("runs-on", ""))
        if "self-hosted" in runs_on and trig & {"pull_request", "pull_request_target"}:
            out.append(("HIGH", where, "self-hosted runner reachable from pull requests"))
        for i, step in enumerate(job.get("steps") or []):
            spot = f"{where}:step{i + 1}"
            if "uses" in step:
                check_uses(step["uses"], spot, out)
                with_ref = str((step.get("with") or {}).get("ref", ""))
                if risky and PR_HEAD.search(with_ref):
                    out.append(("HIGH", spot, "checks out PR head code in a privileged workflow"))
            if UNTRUSTED.search(str(step.get("run", ""))):
                out.append(("HIGH", spot, "untrusted event field expanded inside run:"))
    return out


def main(argv):
    roots = [Path(a) for a in argv] or [Path(".github/workflows")]
    files = []
    for root in roots:
        files += sorted(root.glob("*.y*ml")) if root.is_dir() else [root]
    findings = [f for p in files for f in scan(p)]
    for sev, where, msg in findings:
        print(f"{sev:6} {where}: {msg}")
    print(f"{len(files)} file(s), {len(findings)} finding(s)")
    return 1 if any(f[0] == "HIGH" for f in findings) else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

A sample workflow with the classic mistakes:

```yaml
name: bundle-size
on: pull_request_target
jobs:
  size:
    runs-on: [self-hosted, linux]
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - uses: tj-actions/changed-files@v45
      - uses: docker://alpine:3.20
      - run: echo "Checking ${{ github.event.pull_request.title }}"
  release:
    uses: example-org/shared/.github/workflows/release.yml@main
    secrets: inherit
```

The scanner's output on that file:

```text
MEDIUM bad.yml: privileged trigger(s): pull_request_target
MEDIUM bad.yml: no top-level permissions block
HIGH   bad.yml:size: self-hosted runner reachable from pull requests
HIGH   bad.yml:size:step1: action not pinned to a commit SHA: actions/checkout@v4
HIGH   bad.yml:size:step1: checks out PR head code in a privileged workflow
HIGH   bad.yml:size:step2: action not pinned to a commit SHA: tj-actions/changed-files@v45
MEDIUM bad.yml:size:step3: container not pinned by digest: docker://alpine:3.20
HIGH   bad.yml:size:step4: untrusted event field expanded inside run:
HIGH   bad.yml:release: action not pinned to a commit SHA: example-org/shared/.github/workflows/release.yml@main
MEDIUM bad.yml:release: passes all secrets with secrets: inherit
1 file(s), 10 finding(s)
```

The deploy workflow from the OIDC section passes with zero findings. Run the script in a pre-commit hook and as a required CI check. A repository that adopts workflow lockfiles can skip the SHA check for actions covered by the lockfile.

## Where practitioners disagree

**Is `pull_request_target` ever acceptable?** The zizmor maintainer argued in October 2025 that GitHub should remove it. Its only legitimate uses are labeling and commenting. Those should not need a write token. A commenter in the same thread defended it inside private repositories. The workflow runs as it exists on `main`. The OIDC token carries a fixed `job_workflow_ref` claim. Cloud policies can then grant access to that exact workflow. Use the trigger in private repositories where every pull request author is an employee. Avoid it in public repositories. Never check out fork code inside it. [HN arguing to remove pull_request_target](https://news.ycombinator.com/item?id=45592859) · [HN on pull_request_target in private repos](https://news.ycombinator.com/item?id=45595495)

**Third-party actions at all.** A November 2026 commenter runs no third-party actions, not even GitHub's own checkout action. The handbook's reading is that a short shell script has a smaller surface than a tree of composite actions. That approach suits small teams with simple pipelines. Larger organizations get more from lockfiles, an allow list of actions and Dependabot. [HN on avoiding third-party actions](https://news.ycombinator.com/item?id=50460808)

**Sandboxing versus auditing.** A May 2025 commenter argued that the real gap is the lack of a sandbox. The compromised tj-actions step could read runner memory. A step that only reads a diff should not be able to. Auditing every dependency does not scale. Restricting what each step can do does. GitHub offers no per-step sandbox as of the snapshot. Approximate one by moving untrusted work into a separate job with no secrets and no write token. [HN on sandboxing steps](https://news.ycombinator.com/item?id=43925947)

## Failure walkthrough: a compromised action

A security feed reports that a popular action you use has a malicious tag. Here is the response, in order.

1. **Stop the bleeding.** Disable the workflows that use the action. A policy that blocks the action at the organization level is faster than editing every repository.
2. **Find the runs.** List every workflow run that used the action since the earliest malicious commit. GitHub's dependency graph shows which repositories reference it. Code search catches the rest. Remember composite actions that call it indirectly.
3. **Read the logs.** The tj-actions payload printed secrets into build logs. Download the logs of affected runs before you delete them. Check whether the repository is public. Public logs mean public secrets.
4. **Rotate in blast-radius order.** Start with credentials that reach production and package registries. Revoke PATs and publish tokens. Long-lived secrets go first. OIDC-based roles expire on their own. Review CloudTrail or the equivalent for role sessions from those runs.
5. **Check what you published.** Compare packages and images published during the window with what your pipeline should have produced.
6. **Pin and lock.** Move to a lockfile or a SHA pin for the replacement version. Add the scanner and zizmor as required checks.
7. **Write it up.** Run a blameless postmortem as in [Incident response and postmortems](25-incident-response-and-postmortems.md). [Tabletop exercises](33-tabletop-exercises.md) includes a drill for this scenario.

Teams that already used OIDC for cloud access and trusted publishing for packages spent hours on step 4. Teams with long-lived keys in secrets spent days.

## Checklist

- Every workflow starts with `permissions: {}`. Jobs request only what they need.
- Cloud access uses OIDC. Trust policies pin `sub` to a repository and a protected environment.
- No long-lived cloud keys, publish tokens or PATs remain in Actions secrets where an alternative exists.
- Checkout uses `persist-credentials: false`.
- No workflow checks out or runs fork code under `pull_request_target`, `workflow_run`, `issues` or `issue_comment`.
- No untrusted event field is expanded inside `run:`. Values pass through environment variables instead.
- Privileged and pull request jobs use `cache-mode: read` or `none`.
- Actions are locked with a workflow lockfile or pinned to SHAs from the action's own repository.
- Dependabot updates actions with a cooldown.
- Self-hosted runners are ephemeral, never serve public repositories and hold no cloud permissions.
- zizmor and a workflow scanner run as required checks.
- A runbook covers a compromised action from detection to rotation.
