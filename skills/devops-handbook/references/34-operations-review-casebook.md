# Operations review casebook: eight worked reviews

[Back to the guide](index.md)

Most operational outages begin as a small file that someone approved. A workflow trigger, a plan line, a missing `set -e` or a backup bucket in the wrong account looks harmless in a diff. This chapter works through eight reviews of such files. Each case shows the artifact as submitted, the findings in priority order and the fixed version. Several cases include a small script that automates part of the review. The scripts and the YAML were tested. The chapter draws on practitioner comments from Hacker News (HN). Read [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md), [Terraform state, drift and modules](13-terraform-state-drift-and-modules.md) and [Alert design](22-alert-design.md) for the underlying practices.

## How to review an operations artifact

Code review asks whether the code is correct. Operations review asks five more questions.

1. **What can this delete?** Look for destroy actions, `rm`, retention settings and API calls with broad scope.
2. **Which secrets can this read?** Trace every credential to every piece of code that runs beside it. Then ask who controls that code.
3. **What happens when it half fails?** Look for missing error handling, missing timeouts and steps that assume the previous step worked.
4. **Who runs it at 3 a.m.?** Picture what that person will see. Look for vague messages, missing runbook links and silent success.
5. **How do we undo it?** Name the rollback for every change. "Restore from backup" counts only if someone has restored recently.

Sort findings into three classes. A **block** finding causes data loss, credential exposure or an outage on the happy path. Fix it before merge. A **fix** finding makes failure likely or recovery slow. Fix it in the same change or file a ticket with a date. A **note** is style or hygiene. Do not let notes bury blocks. The handbook's recommendation: write the class next to every review comment.

Linters help with question 3 and parts of question 2. They rarely help with the rest. In Case 4 `helm lint` passes on a values file that leaks a database password. Treat tools as a first pass and read the artifact anyway.

The table below shows where to look first in each kind of artifact. It is the handbook's synthesis of the cases in this chapter.

| Artifact | Look first at | Usual block finding | Tool help |
|---|---|---|---|
| CI workflow | Triggers, secrets, checkout ref | Untrusted code runs with secrets | A workflow linter, SHA pin checks |
| IaC plan | Every `-/+` and every destroy | A stateful resource replaced | A JSON plan gate |
| Dockerfile | Base image, secrets, user | A credential baked into a layer | Image history, a secret scanner |
| Helm values | Secrets, probes, image reference | A password in plain text | `helm template` output, read by a human |
| Alert rules | Expressions on counters, `for` | A rule that never stops firing | A rules linter, a backtest graph |
| Runbook | Names, commands, rollback | A step only one person can do | A tabletop |
| Deploy script | Unset variables, error handling | An `rm` on an empty path | Dry-run mode, stub commands |
| Backup policy | Who can delete, restore tests | Backups deletable with the data | A manifest check, a timed restore |

## Case 1: a GitHub Actions workflow

The workflow runs tests and labels pull requests from forks.

```yaml
name: pr-checks
on:
  pull_request_target:
    types: [opened, synchronize]
jobs:
  test-and-label:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - uses: some-org/bundle-size-action@main
      - run: npm install && npm test
      - run: echo "Testing PR ${{ github.event.pull_request.title }}"
      - run: ./scripts/label.sh
        env:
          GH_TOKEN: ${{ secrets.ADMIN_PAT }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**Findings.**

- **Block.** `pull_request_target` runs with the base repository's secrets and a write token. The job then checks out the fork's code and runs `npm install` and `npm test` on it. Any fork author can read `ADMIN_PAT` and `NPM_TOKEN`. A November 2025 commenter on the Shai-Hulud postmortem put it bluntly: never use this trigger. An October 2025 commenter explained the trap. GitHub offers two nearly identical triggers. One is almost entirely safe. The other is almost impossible to use safely. Some routine tasks such as labelling still push people towards the unsafe one. [HN on never using pull_request_target](https://news.ycombinator.com/item?id=46091824) · [HN on two similar triggers](https://news.ycombinator.com/item?id=45592986)
- **Block.** A self-hosted runner executes fork code. The runner keeps state between jobs. Fork code can persist on it.
- **Block.** The PR title is spliced into a shell command. A title containing `"; curl ... | sh; "` runs as code.
- **Fix.** Actions use moving references. `@v4` is a tag and `@main` is a branch. A March 2025 commenter on the tj-actions compromise made the point that a tag is not a pin. Even GitHub's own actions move their tags. [HN on tags not being pins](https://news.ycombinator.com/item?id=43369504)
- **Fix.** No `permissions` block. A January 2024 commenter on the PyTorch supply chain attack recommended read-only permissions as the default for every new workflow. A March 2026 commenter argued that workflows should get no credentials by default at all. [HN on minimal workflow permissions](https://news.ycombinator.com/item?id=38993375) · [HN on no credentials by default](https://news.ycombinator.com/item?id=47266406)

**Fixed version.** Split the workflow in two. Tests run on `pull_request` without secrets. Labelling runs on `pull_request_target`, but only trusted code from the default branch runs there.

```yaml
# .github/workflows/pr-checks.yml
name: pr-checks
on:
  pull_request:               # fork code runs without secrets and with a read-only token
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest    # ephemeral; never a self-hosted runner for fork code
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: npm ci --ignore-scripts && npm test
      - env:
          PR_TITLE: ${{ github.event.pull_request.title }}   # passed as data, never spliced into the script
        run: echo "Testing PR $PR_TITLE"
---
# .github/workflows/pr-label.yml
name: pr-label
on:
  pull_request_target:        # needs write access to labels; runs trusted code from main only
    types: [opened, synchronize]
permissions:
  pull-requests: write
jobs:
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false   # checks out main, not the PR head
      - run: ./scripts/label.sh "$PR_NUMBER"
        env:
          GH_TOKEN: ${{ github.token }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
```

SHA pins create a new review duty. A March 2025 commenter pointed out that Renovate or Dependabot will propose new hashes. Those PRs run with write privileges. Review a hash bump like a code change. [HN on bots updating pinned hashes](https://news.ycombinator.com/item?id=43386318)

A short script catches the mechanical findings on every PR. It does not replace reading the workflow.

```python
#!/usr/bin/env python3
"""Flag risky patterns in GitHub Actions workflow files. Usage: lint_workflow.py file.yml ..."""
import re
import sys

import yaml

SHA = re.compile(r"@[0-9a-f]{40}$")
UNTRUSTED = re.compile(r"\$\{\{\s*github\.event\.(pull_request\.(title|body|head\.ref)|issue\.(title|body)|comment\.body)")
found = 0
for path in sys.argv[1:]:
    for wf in yaml.safe_load_all(open(path)):
        on = wf.get(True, wf.get("on")) or {}   # PyYAML reads the bare key `on` as True
        prt = "pull_request_target" in on
        if "permissions" not in wf:
            print(f"{path}: {wf['name']}: no top-level permissions block"); found += 1
        for jname, job in wf["jobs"].items():
            if "self-hosted" in str(job.get("runs-on")) and prt:
                print(f"{path}: {jname}: self-hosted runner on pull_request_target"); found += 1
            for step in job.get("steps", []):
                uses = step.get("uses", "")
                if uses and not uses.startswith("./") and not SHA.search(uses):
                    print(f"{path}: {jname}: '{uses}' is not pinned to a full commit SHA"); found += 1
                ref = str(step.get("with", {}).get("ref", ""))
                if prt and "pull_request.head" in ref:
                    print(f"{path}: {jname}: checks out PR head code with base-repo privileges"); found += 1
                if UNTRUSTED.search(step.get("run", "")):
                    print(f"{path}: {jname}: untrusted event text spliced into a shell script"); found += 1
                if prt and "secrets." in str(step.get("env", {})):
                    print(f"{path}: {jname}: repository secrets exposed to a pull_request_target job"); found += 1
sys.exit(1 if found else 0)
```

It reports seven findings on the original file and none on the fixed one.

## Case 2: a Terraform plan with a hidden replacement

The pull request says "add cost-center tags, move audit bucket into logging module, enable DB encryption". The plan has 23 changes. Most are tags. The excerpt below is trimmed to the lines that matter.

```text
  # aws_db_instance.booking must be replaced
-/+ resource "aws_db_instance" "booking" {
      ~ arn                     = "arn:aws:rds:eu-west-1:111122223333:db:booking" -> (known after apply)
      ~ endpoint                = "booking.abc123example.eu-west-1.rds.amazonaws.com:5432" -> (known after apply)
        identifier              = "booking"
      ~ storage_encrypted       = false -> true # forces replacement
      ~ tags                    = {
          + "cost-center" = "travel"
            # (2 unchanged elements hidden)
        }
        # (38 unchanged attributes hidden)
    }

  # aws_s3_bucket.audit_logs will be destroyed
  # (because aws_s3_bucket.audit_logs is not in configuration)
  - resource "aws_s3_bucket" "audit_logs" {
      - bucket        = "larkspur-audit-logs" -> null
      - force_destroy = true -> null
        # (11 unchanged attributes hidden)
    }

  # module.logging.aws_s3_bucket.this will be created
  + resource "aws_s3_bucket" "this" {
      + bucket        = "larkspur-audit-logs"
      + force_destroy = true
    }

Plan: 2 to add, 21 to change, 2 to destroy.
```

**Findings.**

- **Block.** `-/+` on the production database. Turning on storage encryption cannot happen in place. The plan would delete the database and create an empty one under the same name. Encryption needs a snapshot copy and a planned cutover in its own change.
- **Block.** The bucket move has no `moved` block. Terraform sees one address disappear and another appear. It plans to destroy the old bucket. `force_destroy = true` lets it delete every audit log object. The create would then fail or produce an empty bucket.
- **Fix.** Neither resource has deletion protection. A February 2025 commenter noted that one cloud provider's database resource has `deletion_protection` on by default. They had expected `prevent_destroy` to work the same way. It does not. The lifecycle documentation says that removing a resource block destroys the object even with `prevent_destroy` set. Use both protections. [HN on deletion_protection versus prevent_destroy](https://news.ycombinator.com/item?id=43203979) · [Terraform lifecycle reference](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- **Note.** Three unrelated changes in one PR made the plan long. Long plans get skimmed.

A March 2026 story showed the cost of skimming. The author let an agent run plan and apply together and lost a production database. A commenter answered that the two-step process exists so a human confirms the plan before apply. Another commenter had often seen Terraform want to delete critical stateful resources. A November 2026 commenter now lets agents write the code and only reads the plan output. That works only if the plan reader knows what `-/+` means. [HN on reading the plan before apply](https://news.ycombinator.com/item?id=47276261) · [HN on plans that delete stateful resources](https://news.ycombinator.com/item?id=47276765) · [HN on reading only the plan](https://news.ycombinator.com/item?id=50395534)

**Fixed version.** Remove the encryption change from this PR. Add a `moved` block and both protections.

```hcl
moved {
  from = aws_s3_bucket.audit_logs
  to   = module.logging.aws_s3_bucket.this
}

resource "aws_db_instance" "booking" {
  identifier          = "booking"
  storage_encrypted   = false # encryption ships separately: snapshot copy, restore, cutover
  deletion_protection = true
  # ... other arguments unchanged ...
  lifecycle {
    prevent_destroy = true
  }
}

# inside modules/logging
resource "aws_s3_bucket" "this" {
  bucket        = var.bucket_name
  force_destroy = false
  lifecycle {
    prevent_destroy = true
  }
}
```

Add a gate to the pipeline. It reads the JSON plan and blocks deletes of stateful types unless a reviewer names the address. The JSON format encodes a replacement as an actions list that contains both `delete` and `create`. On the original plan the gate blocks two addresses. A reviewer who really wants a deletion re-runs the job with `--allow` and the address. That approval then shows up in the pipeline log. Nobody can approve a deletion by accident while skimming 23 changes.

```python
#!/usr/bin/env python3
"""Fail a pipeline when a plan deletes or replaces stateful resources.

Usage: terraform show -json plan.out > plan.json
       plan_gate.py plan.json [--allow ADDRESS ...]
"""
import argparse
import json
import sys

STATEFUL = {
    "aws_db_instance", "aws_rds_cluster", "aws_s3_bucket", "aws_dynamodb_table",
    "aws_efs_file_system", "aws_ebs_volume", "aws_kms_key", "aws_elasticache_replication_group",
}

p = argparse.ArgumentParser()
p.add_argument("plan")
p.add_argument("--allow", nargs="*", default=[], help="addresses a reviewer approved for deletion")
a = p.parse_args()

plan = json.load(open(a.plan))
counts, blocked = {}, []
for rc in plan.get("resource_changes", []):
    actions = rc["change"]["actions"]
    kind = "replace" if "delete" in actions and "create" in actions else "+".join(actions)
    counts[kind] = counts.get(kind, 0) + 1
    if "delete" in actions:
        mark = "BLOCK" if rc["type"] in STATEFUL and rc["address"] not in a.allow else "note"
        print(f"{mark:5} {kind:8} {rc['address']}")
        if mark == "BLOCK":
            blocked.append(rc["address"])

print("summary:", ", ".join(f"{k}={v}" for k, v in sorted(counts.items())))
if blocked:
    sys.exit(f"{len(blocked)} stateful resource(s) would be deleted. Re-run with --allow after review.")
```

[Infrastructure as code tools](12-infrastructure-as-code-tools.md) covers plan review workflows for other tools.

## Case 3: a Dockerfile

```dockerfile
FROM python:latest
ARG PIP_INDEX_TOKEN
WORKDIR /app
COPY . .
RUN apt-get update && apt-get install -y build-essential curl
RUN pip install --extra-index-url https://__token__:${PIP_INDEX_TOKEN}@pypi.example.com/simple -r requirements.txt
ENV DATABASE_URL=postgresql://booking:devpassword@db:5432/booking
EXPOSE 8000
CMD gunicorn app:app --bind 0.0.0.0:8000
```

**Findings.**

- **Block.** The private index token arrives as a build argument. Build arguments can end up in image metadata and in the layer that used them. A February 2026 commenter listed Docker build arguments among the places their tokens actually live. Tools that only scan `.env` files miss them. [HN on tokens in build arguments](https://news.ycombinator.com/item?id=47137189)
- **Block.** `ENV DATABASE_URL` bakes a password into every copy of the image.
- **Fix.** `python:latest` changes under you. A June 2025 commenter compared unpinned defaults to a `:latest` tag that breaks a new server every time it moves. Pin a version tag and record the digest. [HN on latest tags breaking servers](https://news.ycombinator.com/item?id=44209671)
- **Fix.** `COPY . .` before installing dependencies invalidates the dependency layer on every code change. It also copies `.git` and local `.env` files without a `.dockerignore`. An August 2024 commenter cut builds from minutes to under one with a build cache, multi-stage builds, thin layers and a tuned `.dockerignore`. [HN on faster builds](https://news.ycombinator.com/item?id=41231590)
- **Fix.** The container runs as root with compilers and curl inside. A February 2024 commenter argued that shell-less, distroless images remove most of what an attacker needs after a breach. [HN on shell-less images](https://news.ycombinator.com/item?id=39397545)
- **Note.** Shell-form `CMD` runs through `sh -c`. Depending on the shell, stop signals may not reach gunicorn. The exec form avoids the question.

**Fixed version.** The build stage holds the compilers and the secret mount. The runtime stage holds only the virtual environment and the code.

```dockerfile
# syntax=docker/dockerfile:1
# Pin by digest in CI: python:3.12-slim@sha256:<digest recorded by the build>
FROM python:3.12-slim AS build
RUN apt-get update && apt-get install -y --no-install-recommends build-essential \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
# The token is mounted for this step only. It is not in any layer or in image history.
RUN --mount=type=secret,id=pip_token \
    python -m venv /venv && \
    PIP_INDEX_URL="https://__token__:$(cat /run/secrets/pip_token)@pypi.example.com/simple" \
    /venv/bin/pip install --no-cache-dir -r requirements.txt
COPY src/ ./src/

FROM python:3.12-slim
RUN useradd --system --uid 10001 app
COPY --from=build /venv /venv
COPY --from=build /app/src /app/src
WORKDIR /app
USER 10001
EXPOSE 8000
ENTRYPOINT ["/venv/bin/gunicorn", "--bind", "0.0.0.0:8000", "src.app:app"]
```

Build it with `docker build --secret id=pip_token,src=./pip_token.txt .`. Inject `DATABASE_URL` at runtime from the secret store. A July 2026 commenter applies the runtime half through Compose defaults: rootless, dropped capabilities and no new privileges. They wished more images supported a read-only root filesystem. A December 2025 commenter promotes the same image from PR to main by retagging. They never rebuild. [HN on hardened Compose defaults](https://news.ycombinator.com/item?id=49075405) · [HN on retagging instead of rebuilding](https://news.ycombinator.com/item?id=46258956) · [Containers and images](16-containers-and-images.md)

## Case 4: a Helm values file

```yaml
replicaCount: 1
image:
  repository: registry.example.com/booking
  tag: latest
  pullPolicy: Always
env:
  DATABASE_URL: postgresql://booking:Sup3rS3cret@db.example.internal:5432/booking
  LOG_LEVEL: debug
resources:
  limits:
    cpu: 250m
    memory: 256Mi
livenessProbe:
  httpGet: {path: /readyz, port: 8000}
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 1
```

`helm lint` passes. `helm template` renders it without complaint.

**Findings.**

- **Block.** A database password sits in plain text in a file that goes to Git and into the rendered manifest.
- **Block.** The liveness probe points at the readiness endpoint with `failureThreshold: 1`. A slow database makes readiness fail. Kubernetes then kills every pod at once instead of draining them. One replica means any restart is an outage.
- **Fix.** `tag: latest` with `pullPolicy: Always` means two pods may run different code. Rollback cannot name a version.
- **Fix.** No requests. With only limits set, Kubernetes copies the limits into the requests. The CPU limit throttles a Python server during startup. A December 2025 commenter explained that requests are hints for placement. Limits are for enforcement. A January 2025 commenter saw teams copy resource values between services and only raise memory after an OOM kill. [HN on requests versus limits](https://news.ycombinator.com/item?id=46257467) · [HN on copied resource values](https://news.ycombinator.com/item?id=42667198)
- **Fix.** No pod or container security context. No disruption budget.

**Fixed version.**

```yaml
replicaCount: 3
image:
  repository: registry.example.com/booking
  digest: sha256:0000000000000000000000000000000000000000000000000000000000000000  # set by CI
  pullPolicy: IfNotPresent
env:
  LOG_LEVEL: info
envFromSecret: booking-db          # created by the secret store operator, not by this chart
resources:
  requests:
    cpu: 250m
    memory: 384Mi
  limits:
    memory: 384Mi                  # memory limit = request; no CPU limit to avoid throttling
readinessProbe:
  httpGet: {path: /readyz, port: 8000}
  periodSeconds: 5
  failureThreshold: 3
livenessProbe:
  httpGet: {path: /livez, port: 8000}
  initialDelaySeconds: 20
  periodSeconds: 10
  failureThreshold: 6
podSecurityContext:
  runAsNonRoot: true
  runAsUser: 10001
  seccompProfile: {type: RuntimeDefault}
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities: {drop: [ALL]}
pdb:
  enabled: true
  minAvailable: 2
```

These keys assume a chart that exposes them. The default chart from `helm create` does not expose all of them. A November 2025 commenter found in-house charts pleasant because they are plain manifests with a few values. Public charts are where the complexity lives. Write the small chart. [HN on simple in-house charts](https://news.ycombinator.com/item?id=45903060) · [Kubernetes in practice](17-kubernetes-in-practice.md)

## Case 5: a Prometheus alert set

```yaml
groups:
  - name: booking
    rules:
      - alert: HighCPU
        expr: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[1m])) > 0.8
        labels: {severity: critical}
      - alert: Errors
        expr: http_requests_total{job="booking",code="500"} > 0
        labels: {severity: critical}
      - alert: SlowRequests
        expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{job="booking"}[1m])) > 0.5
        for: 1m
        labels: {severity: critical}
      - alert: DiskWillFill
        expr: node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"} < 0.2
        labels: {severity: warning}
```

**Findings.**

- **Block.** `Errors` compares a counter to zero. Counters never go down. After the first 500 since process start, it fires until the next restart.
- **Fix.** `HighCPU` pages on a cause, not a symptom. Busy CPUs with happy users are fine.
- **Fix.** No `for` on most rules. One bad scrape pages someone. Nothing has a runbook link.
- **Fix.** `SlowRequests` computes a quantile per series without `sum by (le)`. It answers a question about one instance at a time. A one-minute window makes it jumpy at night.
- **Fix.** `DiskWillFill` at 20 percent is the warning alarm an April 2026 commenter warned about. Someone silences it for a host that sits at 81 percent for normal reasons. Then a fast writer fills the disk in minutes. Predict the time to full instead. [HN on silenced disk warnings](https://news.ycombinator.com/item?id=47677706)
- **Fix.** Nothing alerts when alerting itself breaks. An October 2024 commenter kept an always-firing alert that an external service expects. Silence from it pages. [HN on a dead man's switch](https://news.ycombinator.com/item?id=41811110)

**Fixed version.**

```yaml
groups:
  - name: booking
    rules:
      - alert: BookingHighErrorRate
        expr: |
          sum(rate(http_requests_total{job="booking",code=~"5.."}[5m]))
          / sum(rate(http_requests_total{job="booking"}[5m])) > 0.05
          and sum(rate(http_requests_total{job="booking"}[5m])) > 1
        for: 5m
        labels: {severity: page}
        annotations:
          summary: "More than 5% of booking requests fail"
          runbook_url: "https://wiki.example.internal/runbooks/booking-errors"
      - alert: BookingSlowRequests
        expr: |
          histogram_quantile(0.99,
            sum by (le) (rate(http_request_duration_seconds_bucket{job="booking"}[5m]))) > 1.5
        for: 15m
        labels: {severity: ticket}
        annotations:
          summary: "p99 latency above 1.5s for 15 minutes"
          runbook_url: "https://wiki.example.internal/runbooks/booking-latency"
      - alert: DiskFullIn4Hours
        expr: |
          predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4 * 3600) < 0
          and node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"} < 0.4
        for: 10m
        labels: {severity: page}
        annotations:
          summary: "Root disk on {{ $labels.instance }} fills within 4 hours at the current rate"
          runbook_url: "https://wiki.example.internal/runbooks/disk-full"
      - alert: Watchdog
        expr: vector(1)
        labels: {severity: heartbeat}
        annotations:
          summary: "Always firing. An external service pages if this stops arriving."
```

Before merging a new rule, graph its expression over the last month. A July 2025 commenter valued exactly that: write a candidate expression and see when it would have fired in the past. The lint script below automates the structural checks. [HN on backtesting alert expressions](https://news.ycombinator.com/item?id=44551550)

```python
#!/usr/bin/env python3
"""Review helper for Prometheus alert files. Usage: lint_alerts.py rules.yml ..."""
import re
import sys

import yaml

SEVERITIES = {"page", "ticket", "heartbeat"}
problems = 0
for path in sys.argv[1:]:
    for group in yaml.safe_load(open(path))["groups"]:
        for r in group["rules"]:
            if "alert" not in r:
                continue
            name, expr = r["alert"], r["expr"]
            sev = r.get("labels", {}).get("severity")
            notes = []
            if sev not in SEVERITIES:
                notes.append(f"severity {sev!r} is not one of {sorted(SEVERITIES)}")
            if sev != "heartbeat" and "for" not in r:
                notes.append("no 'for': one bad scrape pages someone")
            if sev != "heartbeat" and "runbook_url" not in r.get("annotations", {}):
                notes.append("no runbook_url")
            for counter in re.findall(r"\b(\w+_total)\b", expr):
                if not re.search(rf"(rate|increase)\(\s*{counter}", expr):
                    notes.append(f"{counter} used without rate() or increase()")
            if re.search(r"\[(1m|30s|15s)\]", expr):
                notes.append("very short range window: noisy at low traffic")
            for n in notes:
                print(f"{path}: {name}: {n}")
            problems += len(notes)
sys.exit(1 if problems else 0)
```

## Case 6: a runbook

```markdown
# Booking API down
1. Check the logs.
2. Restart the server.
3. If that doesn't work, call Dave.
```

**Findings.**

- **Block.** "Call Dave" is a person, not a role. Dave left in March.
- **Fix.** "Check the logs" names no log, no command and no pattern to look for. "Restart the server" names no server. It skips the question of whether a restart is safe.
- **Fix.** No symptom, no impact statement and no verification step. A May 2024 commenter drew the line. A runbook carries context, prerequisites and troubleshooting steps. Bare commands are a shell script. [HN on what makes a runbook](https://news.ycombinator.com/item?id=40510731)
- **Note.** No owner and no date of the last test.

**Fixed version.**

```markdown
# Booking API: high error rate (alert BookingHighErrorRate)
Owner: booking team. Last tested: 2026-11-18 in a tabletop. Escalate to: booking on-call secondary, then incident commander rota.

## Impact
Partners cannot hold or confirm rooms. Every 10 minutes costs about 300 bookings at peak.

## First five minutes
1. Acknowledge the page. Post "investigating" in #incident-booking.
2. Was there a deploy in the last hour? `tail -3 /srv/booking/deploys.log`
   - Yes: roll back first, diagnose second. See "Roll back".
3. Which color serves traffic? `cat /srv/booking/live_color`
4. Is the database up? `sudo -u postgres pg_isready` should print "accepting connections".

## Diagnose
- App errors: `journalctl -u booking@$(cat /srv/booking/live_color) --since -15min | grep -c ERROR`
- Disk: `df -h / /var/lib/postgresql`. Above 95%: follow runbooks/disk-full.
- Connections: `sudo -u postgres psql -c "select count(*) from pg_stat_activity"`. Near max_connections: restart the idle color first, then the live one.

## Roll back
1. Check the previous color: `curl -fsS localhost:8001/readyz` (blue) or `:8002` (green).
2. Point nginx at it: `ln -sfn /srv/booking/nginx/upstream-<color>.conf /srv/booking/nginx/upstream-live.conf && sudo systemctl reload nginx`
3. Write the color to /srv/booking/live_color.

## Verify
Error ratio on the dashboard "Booking SLO" below 1% for 10 minutes. Then resolve the page and open a postmortem ticket.
```

Test a runbook the way you test code. Hand it to someone who did not write it. Ask them to follow it during a tabletop from [Tabletop exercises](33-tabletop-exercises.md). Every place they stop to ask a question is a finding. Record the date of that test at the top of the runbook. A runbook untested for a year is a draft.

A February 2025 commenter keeps runbooks in a wiki with screenshots and short clips. Small scripts grow out of the steps over time. A June 2026 commenter, formerly an SRE at Yahoo, described an operations centre where every paging alert had a runbook. Unsolved cases escalated by role. [HN on runbooks that evolve into scripts](https://news.ycombinator.com/item?id=42992093) · [HN on a runbook per paging alert](https://news.ycombinator.com/item?id=48712266)

## Case 7: a deploy script

```bash
#!/bin/bash
# deploy.sh: CI runs this on the server over SSH
cd $APP_DIR
git pull
pip install -r requirements.txt
rm -rf $APP_DIR/static/*
python manage.py collectstatic --noinput
python manage.py migrate
pkill -f gunicorn
nohup gunicorn app:app --bind 0.0.0.0:8000 &
sleep 10
echo "Deploy done"
```

**Findings.**

- **Block.** If `APP_DIR` is unset, `cd $APP_DIR` goes to the home directory. `rm -rf $APP_DIR/static/*` becomes `rm -rf /static/*`. Testing with the variable unset shows exactly that expansion.
- **Block.** No `set -e`. A failed `git pull` or `migrate` is ignored. The script always prints "Deploy done".
- **Fix.** `git pull` and `pip install` build on the production host. Production then runs code that CI never tested. Two CI jobs can run at once. Nothing locks.
- **Fix.** `pkill -f gunicorn` kills every matching process on the host. `nohup` leaves the server without a supervisor. It also binds to every interface.
- **Fix.** `sleep 10` stands in for a health check. A May 2025 commenter recommended both a timeout per check and a maximum number of retries. Fail early rather than wait a long time. [HN on health checks with timeouts and retries](https://news.ycombinator.com/item?id=44102913)

**Fixed version.**

```bash
#!/usr/bin/env bash
# deploy.sh <release-dir>: switch to an unpacked, already-built release. CI runs this over SSH.
set -euo pipefail
trap 'echo "deploy failed at line $LINENO" >&2' ERR

RELEASE=${1:?usage: deploy.sh <release-dir>}
APP_DIR=${APP_DIR:?APP_DIR must be set}
DRY_RUN=${DRY_RUN:-0}
run() { if [ "$DRY_RUN" = 1 ]; then echo "DRY: $*"; else "$@"; fi; }

exec 9>"$APP_DIR/.deploy.lock"
flock -n 9 || { echo "another deploy is running" >&2; exit 75; }

[ -x "$RELEASE/venv/bin/gunicorn" ] || { echo "not a built release: $RELEASE" >&2; exit 1; }

run "$RELEASE/venv/bin/python" "$RELEASE/manage.py" migrate --noinput   # expand-only migrations
run ln -sfn "$RELEASE" "$APP_DIR/current.new"
run mv -T "$APP_DIR/current.new" "$APP_DIR/current"
run systemctl restart booking.service          # systemd owns the process, binds 127.0.0.1 only

for attempt in 1 2 3 4 5 6 7 8 9 10; do
  if [ "$DRY_RUN" = 1 ] || curl -fsS --max-time 3 http://127.0.0.1:8000/readyz >/dev/null; then
    echo "deploy ok: $(basename "$RELEASE") after $attempt check(s)"
    exit 0
  fi
  sleep 3
done
echo "release not ready after 10 checks; previous release is in $APP_DIR/releases" >&2
exit 1
```

`set -e` has a known gap. An April 2025 commenter noted that it does not apply inside a function called from a conditional. A September 2024 commenter showed a five-line script that keeps running past a failed command despite `set -e`. Keep deploy logic flat. Check exit codes explicitly where a function result matters. [HN on set -e inside conditionals](https://news.ycombinator.com/item?id=43623922) · [HN on a set -e counterexample](https://news.ycombinator.com/item?id=41537483) · [Case study: from manual SSH deploys to measured delivery](32-case-study-manual-to-measured-delivery.md)

## Case 8: a backup policy

```yaml
# docs/backup-policy.yaml (as found)
database: booking
method: pg_dump nightly at 02:00 from the primary
destination: s3://larkspur-backups/booking/     # same cloud account as production
retention_days: 7
encryption: bucket default
credentials: instance role of the database VM (s3:* on the bucket)
restore_test: none
monitoring: cron mails root on non-zero exit
```

**Findings.**

- **Block.** The database host can delete its own backups. Anyone who controls the host, or a script running with its role, can wipe data and backups together. An April 2026 incident showed the same shape. One API call deleted a volume and the backups stored with it. A March 2025 commenter warned that ransomware crews look for backup credentials first. [HN on backups deleted with the volume](https://news.ycombinator.com/item?id=47913236) · [HN on attackers hunting backups](https://news.ycombinator.com/item?id=43392841)
- **Block.** No restore test. A September 2026 commenter quoted a teacher's view that nobody values backups. People value restores. Another September 2026 commenter added that a restore test must prove the current application works with the restored data. [HN on valuing restores](https://news.ycombinator.com/item?id=49734216) · [HN on testing restores with the app](https://news.ycombinator.com/item?id=49576319)
- **Fix.** Seven-day retention misses slow corruption found after a week. The policy states no recovery point or recovery time objective.
- **Fix.** Monitoring mails root on failure. A job that never starts sends no mail. A dump that succeeds with half the data sends no mail either.

**Fixed version.**

```yaml
# docs/backup-policy.yaml (after review)
database: booking
objectives:
  rpo: 15m                      # worst-case data loss we accept
  rto: 2h                       # time from decision to restored service, measured quarterly
layers:
  - name: point-in-time recovery
    method: continuous WAL archiving plus a daily base backup
    destination: s3://larkspur-pitr/booking/   # production account, 14 days
  - name: logical dump
    method: pg_dump --format=custom nightly from a replica
    destination: s3://larkspur-vault-backups/booking/   # separate account, object lock (compliance mode)
    retention_days: 35
  - name: offline copy
    method: first dump of each month copied to encrypted media kept off site
    retention_months: 12
credentials:
  writer: put-only role; cannot delete or shorten retention
  reader: restore role in the vault account, used only by the restore test and humans with MFA
encryption:
  key: KMS key in the vault account; key policy reviewed by two people
  escrow: key recovery procedure printed and stored with the offline copy
verification:
  restore_test: weekly, automated, scratch instance, app smoke test, result appended to manifest
  full_drill: quarterly, timed against the rto, run by someone who did not write the runbook
monitoring:
  - newest dump older than 26h pages
  - dump size below 70% of recent median pages
  - no successful restore test in 35 days opens a ticket
```

The weekly restore test proves recent data exists and the application can read it.

```bash
#!/usr/bin/env bash
# restore-test.sh: restore last night's dump into a scratch instance and prove the app can use it.
set -euo pipefail
DUMP=${1:?usage: restore-test.sh <dump-file>}
SCRATCH_URL=${SCRATCH_URL:?scratch database URL}
MANIFEST=${MANIFEST:-/var/lib/backup/manifest.jsonl}
DRY_RUN=${DRY_RUN:-0}
run() { if [ "$DRY_RUN" = 1 ]; then echo "DRY: $*"; else "$@"; fi; }

start=$(date +%s)
run pg_restore --clean --if-exists --no-owner --dbname "$SCRATCH_URL" "$DUMP"
# Data checks: the restore is only useful if recent data is there and the app can read it.
run psql "$SCRATCH_URL" -v ON_ERROR_STOP=1 -c \
  "SELECT 1/(count(*) > 0)::int FROM bookings WHERE created_at > now() - interval '2 days';"
run env DATABASE_URL="$SCRATCH_URL" /srv/booking/current/venv/bin/python -m booking.smoke --read-only
secs=$(( $(date +%s) - start ))
line=$(printf '{"at": "%s", "kind": "restore_test", "bytes": 0, "ok": true, "seconds": %d}' "$(date -u +%FT%T+00:00)" "$secs")
if [ "$DRY_RUN" = 1 ]; then echo "DRY: append $line"; else echo "$line" >> "$MANIFEST"; fi
echo "restore test passed in ${secs}s"
```

Monitoring reads the manifest from outside the backup host. An October 2024 commenter alerts when the newest backup is more than two hours old. A December 2025 commenter exposes backup and replication metrics to alerting the same way. [HN on alerting on backup age](https://news.ycombinator.com/item?id=41712074) · [HN on backup metrics](https://news.ycombinator.com/item?id=46338496)

```python
#!/usr/bin/env python3
"""Check a backup manifest for freshness, size anomalies and restore-test age.

The backup job appends one JSON object per line: {"at": ISO time, "kind": "dump"|"restore_test",
"bytes": int, "ok": bool}. Run this from monitoring, not from the backup host.
"""
import json
import sys
from datetime import datetime, timedelta, timezone
from statistics import median

MAX_DUMP_AGE = timedelta(hours=26)
MAX_RESTORE_TEST_AGE = timedelta(days=35)
MIN_SIZE_RATIO = 0.7   # a dump 30% smaller than usual is suspicious

now = datetime.now(timezone.utc) if len(sys.argv) < 3 else datetime.fromisoformat(sys.argv[2])
rows = [json.loads(line) for line in open(sys.argv[1]) if line.strip()]
for r in rows:
    r["at"] = datetime.fromisoformat(r["at"])

dumps = sorted((r for r in rows if r["kind"] == "dump" and r["ok"]), key=lambda r: r["at"])
tests = sorted((r for r in rows if r["kind"] == "restore_test" and r["ok"]), key=lambda r: r["at"])
problems = []
if not dumps:
    problems.append("no successful dump on record")
else:
    last = dumps[-1]
    if now - last["at"] > MAX_DUMP_AGE:
        problems.append(f"newest dump is {now - last['at']} old")
    prior = [d["bytes"] for d in dumps[-8:-1]]
    if prior and last["bytes"] < MIN_SIZE_RATIO * median(prior):
        problems.append(f"newest dump is {last['bytes']} bytes, median of previous is {median(prior):.0f}")
if not tests or now - tests[-1]["at"] > MAX_RESTORE_TEST_AGE:
    problems.append("no successful restore test in the last 35 days")

for p in problems:
    print("BACKUP:", p)
sys.exit(1 if problems else 0)
```

[Disaster recovery and backups](27-disaster-recovery-and-backups.md) covers recovery objectives and multi-region designs.

## Failure walkthrough: the plan that got approved

Suppose the Case 2 plan had merged on a Friday. The apply job ran. Terraform deleted the database before it created the new one. The booking API failed every request within a minute. Partners called within ten.

The on-call engineer first checked whether a final snapshot existed. The database resource had `skip_final_snapshot = true` from an old test environment copy. No final snapshot was taken. Automated backups are deleted with the instance by default. A separate nightly job had copied the latest snapshot elsewhere. That copy was eleven hours old.

Recovery took three hours. Two of them went to restoring the snapshot and replaying the day's bookings from the payment provider's records. The audit bucket was a smaller loss. Its objects were gone. Two weeks of audit history never came back.

The postmortem found four missing defences. The plan gate, `deletion_protection`, `prevent_destroy` and a final snapshot would each have stopped or softened the loss alone. The review itself was fine on every line it read. Nobody read line three. [Incident response and postmortems](25-incident-response-and-postmortems.md) covers how to write up such a chain without blame.

## Where practitioners disagree

**Is `pull_request_target` ever acceptable?** The November 2025 commenter in Case 1 says never. An October 2025 commenter uses it inside private repositories on purpose. It runs the test suite as defined on main. Fork authors cannot tamper with that version. It also gives a stable workflow identity for fine-grained OIDC access. The condition is the trust boundary. Without forks or outside contributors the risk is much smaller. Public repositories should treat the trigger as a block finding. [HN on pull_request_target in private repositories](https://news.ycombinator.com/item?id=45595495)

**CPU limits.** Case 4 drops the CPU limit. An April 2025 commenter reported that CPU limits made a fleet of async Node services use ten times less CPU overall. A reply came from someone who had argued against CPU limits at every job and could not see why. A December 2025 commenter suspected that most CPU overprovisioning comes from confusing requests with limits. Keep CPU limits where noisy neighbours hurt or where a runtime grabs every core it sees. Drop them for latency-sensitive services on nodes you size yourself. Measure throttling either way. [HN on CPU limits helping](https://news.ycombinator.com/item?id=43660628) · [HN on CPU limits not helping](https://news.ycombinator.com/item?id=43663075) · [HN on requests and limits confusion](https://news.ycombinator.com/item?id=46257298)

**How often to test restores.** A December 2024 commenter called daily restore tests infeasible beyond toy projects. Restoring tens of terabytes is slow and expensive. Even automated tests can miss data that was never in the backup. A November 2025 commenter runs a small SQLite service and tests restores with one command on a laptop. Size decides. Small databases can restore daily. Large ones restore a sample weekly and run a full timed drill each quarter. [HN on daily restores being infeasible](https://news.ycombinator.com/item?id=42367152) · [HN on one-command restore tests](https://news.ycombinator.com/item?id=45817853)

**Helm or something simpler.** A November 2025 commenter called Helm complexity hell and would rather deploy to Kubernetes with Terraform. The commenter in Case 4 likes small in-house charts. Both agree that the default chart and large public charts are hard to review. Keep charts small enough that a reviewer can read the rendered output. [HN on Helm complexity](https://news.ycombinator.com/item?id=45902918)

## Checklist

- Ask the five questions on every operations change: delete, secrets, half failure, 3 a.m., undo.
- Label each finding block, fix or note. Never merge with an open block.
- Workflows: no fork code with secrets, SHA pins, explicit permissions, no event text in scripts.
- Plans: read every `-/+` and every destroy. Gate stateful deletes in the pipeline. Use `moved` blocks for refactors.
- Images: pinned base, multi-stage, secret mounts, non-root user, exec-form entrypoint.
- Values files: no secrets, pinned digest, requests set, separate liveness and readiness, a disruption budget.
- Alerts: rates not raw counters, `for` on every page, runbook links, a heartbeat.
- Runbooks: symptom, impact, commands with expected output, rollback, verification, roles, last-tested date.
- Scripts: `set -euo pipefail`, required variables, a lock, real health checks, honest exit codes.
- Backups: a separate account, write-only credentials, retention lock, tested restores, freshness alerts.
