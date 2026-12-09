# Terraform and OpenTofu: state, drift, imports, modules and plan review

[Back to the guide](index.md)

Infrastructure as code (IaC) tools in the Terraform family keep a state file. The state maps each resource in your code to a real object in the cloud. Most painful Terraform stories are state stories. Examples include a lock that never releases and a state file left on a laptop. Others are a plan that wants to replace a database or a refactor that would destroy half an account. This chapter covers remote state and locking, how to split state by blast radius and how to detect drift on a schedule. It also covers import, moved and removed blocks, module design and plan review workflows. A small tested script that blocks destroys in CI is included. Everything here applies to both Terraform and OpenTofu unless a section says otherwise. Tool choice is covered in [Infrastructure as code tools](12-infrastructure-as-code-tools.md). The Kubernetes equivalent of drift correction is covered in [GitOps](14-gitops.md). Backups for the state and the data it points at are covered in [Disaster recovery and backups](27-disaster-recovery-and-backups.md).

## Three views of the same infrastructure

Keep three things apart in your head. There is the code in Git. There is the state recorded at the last apply. There is the real infrastructure now. A January 2026 commenter laid out the same three parts. The code lives in Git. The state holds unique IDs and ARNs and lives in a bucket or a service. Reality gets read at the next plan. That read is where drift shows up. [HN on code, state and reality](https://news.ycombinator.com/item?id=46747543)

People often ask why the tool cannot just query the cloud. A reply in the same thread gave the reasons. The state maps your names to provider IDs. The state lets the tool notice changes to attributes you never declared. Full lookups are also slow and hit API rate limits. A 2025 commenter added a sharper framing. The state file is really a cache. Teams get in trouble when they treat the cache as the source of truth. [HN on why state exists](https://news.ycombinator.com/item?id=46775128) · [HN on state as a cache](https://news.ycombinator.com/item?id=45278563)

The handbook's recommendation: treat state as critical data. Version it, back it up, encrypt it and restrict who can read it. The state often contains secrets such as generated passwords. The January 2026 commenter called committing state files to Git the choice of a lunatic for exactly that reason.

## Remote state and locking

Every team setup needs remote state with locking. Local state on one laptop fails the first time two people apply. It also fails when the laptop is replaced.

### S3 native locking

AWS S3 supports conditional writes. Both tools now use that feature to lock state without a DynamoDB table. The facts below were checked against the official docs and release notes in December 2026.

- Terraform made S3 native locking generally available in version 1.11 in February 2025. You enable it with `use_lockfile = true`. The DynamoDB arguments are now marked deprecated in the Terraform S3 backend docs.
- OpenTofu added native S3 locking in version 1.10 in June 2025. The OpenTofu docs call it the preferred mechanism. DynamoDB locking still works.
- Both tools let you set the S3 and DynamoDB options together during a migration. OpenTofu documents the order. It takes the S3 lock first and then the DynamoDB lock. The lock counts as held only when both succeed.
- The lock is a separate object next to the state with a `.tflock` suffix. Terraform's docs list the extra permissions on that object. The role needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on the lock file.
- Both docs recommend bucket versioning. OpenTofu warns that lock writes add object versions. Add a lifecycle rule that expires old noncurrent versions.

```hcl
# Not validated: neither terraform nor tofu is installed in the handbook's test environment.
terraform {
  backend "s3" {
    bucket       = "example-tfstate-111111111111"
    key          = "data/prod.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true
    # During migration only. Remove after a baking period.
    # dynamodb_table = "example-tf-locks"
  }
}
```

Migration from DynamoDB locking takes three changes. First add `use_lockfile = true` next to `dynamodb_table`. Then run with both for a few days. Every runner and laptop must pick up the new config in that window. Finally remove `dynamodb_table`. Skipping the overlap is risky. An old client that still reads the old config would lock only DynamoDB. A new client would lock only S3. Both could then write at once.

### Other backends

GCS and Azure Blob backends have native locking. HCP Terraform, Spacelift, env0 and similar services hold state and locks for you. A September 2025 commenter warned that hosting state in a service does not change the model. The state is still one file with one global lock. Contention and slow refreshes show up there too. A January 2026 commenter showed how easy switching vendors can be at a midsize company. Their engineers could move from Terraform Cloud to OpenTofu with env0 if they justified it. [HN on hosted state locking](https://news.ycombinator.com/item?id=45276444) · [HN on switching services](https://news.ycombinator.com/item?id=46732944)

### Stuck locks

A crashed CI job can leave a lock behind. Follow this order:

1. Confirm no apply is running. Check the CI job list and the lock's metadata. The metadata names who took the lock and when.
2. Run `force-unlock` with the lock ID from the error message.
3. Run a plan before any apply. A crash in the middle of an apply can leave resources created but unrecorded. The plan shows them as new resources. Import them instead of creating duplicates.

## Splitting state by blast radius

One state file for a whole company is easy to start and hard to live with. Every plan refreshes everything. Every apply holds one lock. Every mistake can reach everything.

Practitioners keep arriving at the same answer. A February 2025 commenter split state along the same lines as their modules. They got more deployments, each with a smaller blast radius. The cost was passing outputs between them. A September 2025 commenter listed further benefits. Split states isolate access. They also stop an app developer's config change from tripping over unrelated drift in the network layer. A Terrateam founder described the lock cost in numbers. If a plan takes five minutes and five people queue on one state, the last one waits 25 minutes. [HN on blast radius](https://news.ycombinator.com/item?id=43067542) · [HN on isolated states](https://news.ycombinator.com/item?id=45279879) · [HN on lock queues](https://news.ycombinator.com/item?id=45846375)

A layout that follows rate of change and blast radius:

| Layer | Example contents | Change rate | Who applies | Extra protection |
|---|---|---|---|---|
| Organization | Accounts, SSO, org policies | Monthly | Platform team only | Two reviewers |
| Network | VPCs, transit, DNS zones | Monthly | Platform team | Two reviewers |
| Data | Databases, buckets, queues with data | Weekly | Platform and owning team | `prevent_destroy` and provider deletion protection |
| Compute | Clusters, load balancers, IAM for services | Daily | Owning team | Plan gate on replacements |
| App config | Feature flags, alarms, dashboards | Many times a day | Owning team | Fast pipeline |

Use one state per layer per environment. The data layer is separate on purpose. A malformed apply on compute must not be able to reach the database. A March 2026 commenter made this point after a public incident. They argued that snapshots defined in the same state as the database share its fate. [HN on separating snapshots](https://news.ycombinator.com/item?id=47279275)

Pass values between layers through explicit outputs. A parameter store works. So does the `terraform_remote_state` data source. Prefer a parameter store when many consumers exist. Consumers then need no read access to the producer's whole state.

Not everyone splits by default. A 2025 commenter at a 1,000-engineer organization found one state per system easy to read and repair. They had not hit the scaling problems others described. Another commenter noted that splitting by environment causes its own pain when changes must cross environments. The condition is size and concurrency. A state with tens to low hundreds of resources and one writer at a time is fine. Split when plans get slow or locks queue. Split as well when unrelated teams share a lock. [HN on simple single states](https://news.ycombinator.com/item?id=45273777) · [HN on cross-environment pain](https://news.ycombinator.com/item?id=45274348)

## Failure walkthrough: a destroy against production

In March 2026 an engineer described losing a production database. An AI agent ran `terraform destroy`. The engineer had migrated a second project into the same setup. The state file was still on an old computer. Without the state the agent saw duplicate resources. It proposed a destroy to clean up. The engineer accepted the suggestion. [HN on the destroy sequence](https://news.ycombinator.com/item?id=47277780) · [HN on the missing state](https://news.ycombinator.com/item?id=47279295)

Commenters listed the missing controls. One pointed out that `terraform plan -destroy` would have shown the mistake first. Another said the two-step plan and apply process exists so a human reads the plan before the apply. A third listed missing staging, deletion protection, production gating, state management and offline backups. Another argued that a routine `terraform destroy` is a footgun whoever runs it. Infrastructure should evolve forward. You remove a definition and apply. [HN on the two-step process](https://news.ycombinator.com/item?id=47276261) · [HN on missing controls](https://news.ycombinator.com/item?id=47279588)

Recovery, in order:

1. Stop all applies against the account. Revoke the credentials the agent or person used.
2. Restore the database from the newest snapshot or backup outside the destroyed state. If none exists outside that blast radius, read [Disaster recovery and backups](27-disaster-recovery-and-backups.md) before the next incident.
3. Recover the real state file. Check the old machine, bucket versions and CI artifacts. If it is gone, rebuild state with import blocks against what still exists.
4. Run a plan. The target is no changes except the restored resources.

Prevention, in order of value:

- Remote state with locking for every root module. No local state outside sandboxes.
- Destructive changes need a human-reviewed plan. The script later in this chapter enforces that rule in CI.
- Production credentials that can destroy live only in the pipeline. Humans and agents get read-only roles by default. See [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md).
- Provider deletion protection on every stateful resource. Add `prevent_destroy` as a second layer.
- Backups in a separate account. A March 2026 commenter recommended one-way copies into an account no automation can write to. [HN on isolated backups](https://news.ycombinator.com/item?id=47279970)

Know what each guard does. A 2025 commenter pointed out a common surprise. The Google provider's `deletion_protection` on Cloud SQL blocks any apply that would destroy the instance. You must first apply a change that turns it off. `lifecycle.prevent_destroy` only stops the plan while the block stays in the code. Delete the resource block and the guard disappears with it. OpenTofu 1.12 added a dynamic `prevent_destroy` that can take an expression. [HN on deletion protection](https://news.ycombinator.com/item?id=43203979)

## Drift detection

Drift is any difference between state and reality. Someone clicks in the console during an incident. An autoscaler changes a value. A provider upgrade changes a default. A December 2025 commenter defended console fixes during incidents. Waiting for CI is slow when production is down. Odd drift since the last apply can also make the fix risky. The fix is fine. The follow-up is the problem. Someone must bring the code back in line. [HN on console fixes](https://news.ycombinator.com/item?id=46284964)

Three responses exist for each drifted attribute:

- Revert reality. Apply the code. Use this when the change was a mistake.
- Accept reality. Update the code to match. Use this when the change was a needed fix.
- Ignore the attribute. Add it to `lifecycle.ignore_changes`. Use this when another system owns the value, such as an autoscaler's desired count.

A 2024 commenter put the first two plainly. When reality differs from the code, you either overwrite reality or update the code. A 2025 commenter explained the refresh-only mode. `terraform apply -refresh-only` records reality in state without changing infrastructure. [HN on resolving drift](https://news.ycombinator.com/item?id=39942393) · [HN on refresh-only](https://news.ycombinator.com/item?id=43772950)

### Worked example: a scheduled drift job

The workflow below runs a plan on weekday mornings for each production stack. It opens or updates an issue when the plan finds changes. It uses `-detailed-exitcode`. Exit code 0 means no changes. Exit code 1 means an error. Exit code 2 means changes are present. A 2021 commenter recommended the same flag to branch a pipeline on whether a plan is empty. [HN on detailed exit codes](https://news.ycombinator.com/item?id=27781813)

```yaml
name: drift-check
on:
  schedule:
    - cron: "17 6 * * 1-5"   # weekdays 06:17 UTC, off the hour to avoid queue spikes
  workflow_dispatch: {}

permissions:
  contents: read
  id-token: write   # OIDC to the cloud, no stored keys
  issues: write

jobs:
  plan:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        stack: [network/prod, data/prod, app/prod]
    concurrency:
      group: tf-${{ matrix.stack }}   # never overlap with a deploy of the same stack
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111111111111:role/tf-drift-readonly
          aws-region: eu-west-1
      - uses: opentofu/setup-opentofu@v1
        with:
          tofu_version: 1.13.11
          tofu_wrapper: false   # keep the real exit code
      - name: Plan without changing anything
        id: plan
        working-directory: stacks/${{ matrix.stack }}
        run: |
          tofu init -input=false -lock=false
          set +e
          tofu plan -input=false -lock=false -detailed-exitcode -no-color -out=drift.tfplan > plan.txt
          echo "code=$?" >> "$GITHUB_OUTPUT"
      - name: Open or update a drift issue
        if: steps.plan.outputs.code == '2'
        env:
          GH_TOKEN: ${{ github.token }}
        working-directory: stacks/${{ matrix.stack }}
        run: |
          title="Drift in ${{ matrix.stack }}"
          body=$(printf 'Scheduled plan found changes.\n\n```\n%s\n```' "$(tail -c 60000 plan.txt)")
          num=$(gh issue list --state open --search "in:title \"$title\"" --json number -q '.[0].number')
          if [ -n "$num" ]; then gh issue comment "$num" --body "$body"; else gh issue create --title "$title" --label drift --body "$body"; fi
      - name: Fail on plan errors
        if: steps.plan.outputs.code == '1'
        run: exit 1
```

Design notes:

- The role is read-only. A drift job must never be able to apply. The plan runs with `-lock=false` for that reason. The read-only role cannot write the lock object. The `concurrency` group keeps the drift job from overlapping a deploy in the same workflow.
- One matrix entry per state keeps issues specific. A drift issue names the stack and the plan text.
- An open issue is updated instead of duplicated. Persistent drift then shows as one growing thread.
- Plan output can contain sensitive values. Both tools redact attributes marked sensitive. Check the issue tracker's visibility anyway.
- With Terraform, swap the setup action and the binary name. The flags are the same.

The YAML parses with PyYAML. The workflow was not run against a real account. Neither terraform, tofu nor actionlint is installed in the handbook's test environment.

A December 2025 team using Pulumi runs the same idea. Their drift checks run a preview with refresh and alert when the checked-in code does not match reality. [HN on scheduled drift checks](https://news.ycombinator.com/item?id=46227231)

Triage rule: every drift issue gets an owner within one working day. The owner picks revert, accept or ignore. A drift issue older than two weeks is a sign the layer has the wrong owner or too many writers.

## Bringing resources in and moving them around

### Import blocks

Import blocks arrived in Terraform 1.5 and OpenTofu 1.6. They replace the one-shot `terraform import` command with code you can review. Newer releases of both tools also accept a resource identity instead of an ID string. Terraform documents an `identity` argument. OpenTofu 1.12 added import by resource identity.

```hcl
# Not validated.
import {
  to = aws_s3_bucket.reports
  id = "example-reports-bucket"
}

resource "aws_s3_bucket" "reports" {
  bucket = "example-reports-bucket"
}
```

A March 2025 commenter described the practical loop for adopting a hand-built project. Check that each resource type is importable in the provider docs. Write configuration that approximates what exists. Import. Then plan and adjust until the plan is clean. Both tools can draft the configuration for you with `plan -generate-config-out`. Treat the generated file as a starting point. The bulk import tool Terraformer was shut down in 2026, according to a September 2026 commenter. [HN on the import loop](https://news.ycombinator.com/item?id=43239020) · [HN on Terraformer](https://news.ycombinator.com/item?id=49795125)

### Moved blocks

Renaming a resource or moving it into a module changes its address. Without help, the plan shows a destroy and a create. A `moved` block tells the tool that the two addresses are the same object.

```hcl
# Not validated.
moved {
  from = aws_db_instance.main
  to   = module.orders_db.aws_db_instance.this
}
```

A May 2024 commenter called moved blocks still quite a kludge. Their point was that a pure refactor should not touch state at all. Large refactors across many state files stay hard. Moved blocks are still far safer than `state mv` commands. The mapping is reviewed in the pull request. The mapping is also applied by the same pipeline as everything else. [HN on refactors and state](https://news.ycombinator.com/item?id=40373963)

Keep moved blocks until every environment has applied them. Then delete them in a later pull request. Shared modules should keep them longer. Consumers upgrade on their own schedule.

### Removed blocks

To stop managing a resource without destroying it, use a `removed` block with `lifecycle { destroy = false }`. A removed block is the right tool for handing a resource to another state or another team. It replaces `state rm` run by hand.

## Module design

A module is any directory of configuration. A root module is one you apply. Good module design keeps root modules thin and shared modules small.

Rules of thumb, the handbook's synthesis of the comments below:

- Do not wrap a single resource in a module. The wrapper adds an interface to learn and removes nothing.
- Build a module when you copy the same group of resources a third time. A 2024 commenter put the bar there too. Use modules when you would otherwise copy and paste similar whole projects. [HN on when modules pay off](https://news.ycombinator.com/item?id=40798171)
- Expect the interface to be wrong at first. A June 2025 commenter observed that modules always expose either too much or too little. Prefer fewer inputs with good defaults. Add an input only when a second consumer needs it. [HN on module interfaces](https://news.ycombinator.com/item?id=44320178)
- Version shared modules with Git tags. Consumers pin a version. Breaking changes get a major version and moved blocks.
- Curate early. A February 2026 commenter compared Terraform estates to Ansible. Without early separation and curation they bloat. [HN on curating early](https://news.ycombinator.com/item?id=47083083)
- Beware of too much DRY. A 2025 commenter said every Terragrunt repository they had seen was spaghetti from trying too hard to stay DRY. Some repetition across environments is cheaper than one clever layer nobody can read. [HN on DRY spaghetti](https://news.ycombinator.com/item?id=43067857)

## Plan review workflows

The plan is the review artifact. A 2025 commenter answered a complaint about accidental deletions bluntly. Teams should review plans before merging infrastructure changes. A team that does not has a workflow problem. [HN on reviewing plans](https://news.ycombinator.com/item?id=43212699)

Atlantis is the classic open source tool for this. It runs plans on pull requests and posts the output as a comment. The release page lists Atlantis 0.50.0 in November 2026. A 2021 commenter described a workplace where every change went through a pull request with plan approval in Atlantis. The process was slow. The process prevented the kind of incident under discussion. Atlantis is not a guarantee. A 2023 commenter described an Atlantis apply that started tearing down a Cassandra cluster with no backups. They caught it before the volumes went. Commercial services such as HCP Terraform, Spacelift, env0, Terrateam and Scalr offer the same loop with more policy features. [HN on Atlantis approvals](https://news.ycombinator.com/item?id=27777550) · [HN on a near miss](https://news.ycombinator.com/item?id=37289737)

### Worked example: a gate on destroys and replacements

Reviewers skim long plans. A machine check catches the dangerous lines. The script below reads the JSON form of a saved plan. It lists every delete and replace. It exits non-zero unless each address is on an allowlist committed in the same pull request. Unknown action lists fail closed.

```python
#!/usr/bin/env python3
"""Flag destroys and replacements in `terraform show -json` or `tofu show -json` plan output."""
import json
import sys

STATEFUL = ("aws_db_instance", "aws_rds_cluster", "aws_s3_bucket", "aws_dynamodb_table",
            "aws_efs_file_system", "google_sql_database_instance", "azurerm_postgresql_flexible_server")
SAFE = (["no-op"], ["create"], ["read"], ["update"])


def classify(actions):
    if actions in SAFE:
        return None
    if "delete" in actions:
        return "replace" if "create" in actions else "delete"
    return "unknown"  # fail closed on action lists this script does not know


def main(plan_path, allow_path=None):
    with open(plan_path) as f:
        plan = json.load(f)
    allowed = set()
    if allow_path:
        with open(allow_path) as f:
            allowed = {line.strip() for line in f if line.strip() and not line.startswith("#")}
    blocking = 0
    for rc in plan.get("resource_changes", []):
        kind = classify(rc["change"]["actions"])
        if kind is None:
            continue
        addr = rc["address"]
        stateful = rc["type"].startswith(STATEFUL)
        reason = rc.get("action_reason", "")
        status = "allowed" if addr in allowed else "BLOCK"
        if status == "BLOCK":
            blocking += 1
        tag = " stateful" if stateful else ""
        print(f"{status:8} {kind:8}{tag:9} {addr} {reason}".rstrip())
    if blocking:
        print(f"{blocking} destructive change(s) need an allowlist entry or a human approval")
        return 2
    print("no unapproved destroys or replacements")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1], sys.argv[2] if len(sys.argv) > 2 else None))
```

In the pipeline, run `tofu plan -out=pr.tfplan`, then `tofu show -json pr.tfplan > plan.json`, then the script. The script was tested with Python against a hand-written sample plan. The sample contained a no-op, an update, a database replacement, an IAM role delete, an instance replacement and an action list the script did not know. Without an allowlist it blocked four changes and exited with code 2. With the IAM role allowlisted it blocked three. A plan with only the no-op and update passed with code 0. The sample was written to match the documented JSON format. It was not produced by a real binary.

The `action_reason` field explains a replacement. The value `replace_because_cannot_update` means the provider cannot change the attribute in place. Renaming an RDS identifier is a classic case. The value `replace_by_request` means someone passed `-replace`.

### Apply before merge or after merge

Atlantis popularized applying from the pull request before merge. Many other teams apply after merge to main. Both are reasonable under different conditions.

- Apply before merge suits teams that want main to reflect only applied changes. It also suits teams whose applies often fail for reasons a plan cannot predict. The cost is serialization. The state is locked for the life of the pull request.
- Apply after merge suits teams that want "main is deployed" as a simple rule. The cost is that a failed apply leaves main ahead of reality until someone fixes forward.

Keep pull requests small whatever you choose. An October 2026 commenter split large Terraform pull requests into many small ones, one per root module where possible. Most of them could be approved and merged at once. One small requested change no longer held up everything else. [HN on small Terraform pull requests](https://news.ycombinator.com/item?id=50202303)

## Where practitioners disagree

- **Is the state file a design flaw?** Critics want the tool to read reality every time. Defenders find the file simple to read and repair. Conditions: the file model works well for small states with few writers. Graph-aware state services target large estates with heavy lock contention. Splitting state is the cheaper fix for most teams.
- **Console changes during incidents.** One side forbids them. The other side accepts them as the fastest recovery path. Conditions: allow console changes when production is down and the pipeline is slow. Require a drift issue and a code change the same day.
- **Wrappers such as Terragrunt.** Some teams find them essential for dozens of root modules. Others see DRY spaghetti. Conditions: use a wrapper when shared backend and provider boilerplate dominates. Skip it below about ten root modules.

## Checklist

- Every root module uses remote state with locking. On S3, `use_lockfile = true` is set and bucket versioning is on.
- State buckets are encrypted and readable only by the pipeline and a small admin group.
- State is split by layer and environment. Data lives in its own state with deletion protection.
- A scheduled drift job runs per state with a read-only role. Drift issues get an owner within a day.
- Imports, renames and hand-offs use import, moved and removed blocks in reviewed code.
- Shared modules are versioned and pinned.
- Every plan is reviewed by a human. A CI gate blocks destroys and replacements that are not allowlisted.
- Nobody runs `destroy` against production as routine. Credentials that can destroy live only in the pipeline.
