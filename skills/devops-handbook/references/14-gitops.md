# GitOps: reconciling environments from Git

[Back to the guide](index.md)

GitOps means the desired state of a system lives in version control. An agent keeps the running system in line with that state. The idea grew up around Kubernetes. Flux and Argo CD are the two common agents. The principles apply more widely. The value is a reviewed record of every change and automatic correction of drift. A rebuild becomes a fresh cluster pointed at the same repository. The costs are a second repository to manage and a slower path for urgent fixes. Secrets need care. A Git hosting outage can stop deploys. This chapter covers the principles and the push versus pull debate. It compares Flux and Argo CD and gives a tested repository layout with a promotion flow. It also covers secrets and the conditions where GitOps hurts. Infrastructure outside the cluster is covered in [Infrastructure as code tools](12-infrastructure-as-code-tools.md). Drift in Terraform and OpenTofu is covered in [Terraform state, drift and modules](13-terraform-state-drift-and-modules.md). Delivery flow and environments are covered in [Continuous delivery and environments](07-continuous-delivery-and-environments.md).

## The principles

The OpenGitOps project publishes four principles. Desired state is declarative. It is versioned and immutable. Software agents pull it automatically. Agents continuously reconcile the running system toward it. The last two principles separate GitOps from a pipeline that runs `kubectl apply` on merge.

A January 2026 commenter named the core benefit. The repository holds the desired state. You stop worrying about whether a pipeline's API call failed halfway. You also stop worrying about whether someone changed the system after that call. The reconciler keeps comparing and correcting. [HN on declarative reconciliation](https://news.ycombinator.com/item?id=46493649)

### Push or pull

The same thread argued about whether push-based delivery counts as GitOps. One commenter said Argo CD covers only pull-based GitOps. Push-based GitOps needs no Kubernetes at all. Plain pipelines are enough. Another replied that without the four principles a pipeline is just a pipeline. A third defended push as simple and effective. Pipelines package the unit, update a reference and deploy. [HN on push GitOps](https://news.ycombinator.com/item?id=46493072) · [HN on the four principles](https://news.ycombinator.com/item?id=46493186) · [HN defending push](https://news.ycombinator.com/item?id=46494290)

A fourth commenter listed what a pull agent solves. Push pipelines must solve the same problems by hand. How do you alert on failed deploys without tying alerts to one CI vendor? How do you chain dependent deploys? How do you run health checks without giving CI runners root on every cluster? In their view Flux and Argo CD already solve those. [HN on what agents solve](https://news.ycombinator.com/item?id=46509212)

Conditions for each:

- Pull agents fit Kubernetes estates with several clusters. They also fit teams that want CI to hold no cluster credentials and teams that care about continuous drift correction.
- Push pipelines fit single targets and non-Kubernetes platforms. They also fit small teams. A push pipeline can still follow most of the principles. The desired state sits in Git and the pipeline applies it on every merge. Continuous reconciliation is what it lacks. A scheduled job can rerun the apply to approximate it.

### Decision tests

Answer these before you install an agent:

1. How many clusters do you run? One cluster with one team rarely needs an agent. Three or more clusters usually do.
2. Who holds production credentials today? If CI runners hold cluster admin, a pull agent removes that risk.
3. How often does someone change the cluster by hand? Frequent hand changes mean drift correction will pay off. Those changes will also fight the agent until the team changes habits.
4. Can your Git host be a deploy dependency? If not, plan a mirror or OCI artifacts from the start.
5. Who approves production changes? GitOps turns that approval into a pull request review. The approvers need repository rights and a fast review path.

## Flux and Argo CD

Both projects are CNCF graduated projects. Release pages checked in December 2026 show Argo CD 3.6.4 from 2 December 2026. The 3.5 and 3.4 lines still receive patches. Flux 2.10.1 came out on 20 November 2026.

| Trait | Flux | Argo CD |
|---|---|---|
| Shape | A set of controllers driven by custom resources | A server with an API, a web UI and an application controller |
| Helm | A helm-controller that installs real Helm releases | Renders charts to manifests and applies them |
| Sources | Git, Helm repositories, OCI artifacts and buckets | Git, Helm repositories and OCI |
| UI | None built in | A rich web UI with diffs and sync history |
| Multi-tenancy | Kubernetes RBAC and service account impersonation per object | Projects, its own RBAC and SSO |
| Rendered manifests | Rendered in cluster | Source Hydrator can commit rendered manifests to Git. The docs list the feature as beta since 3.5.0 |

Practitioners pick for concrete reasons. A 2024 commenter chose Flux for its helm-controller. Argo CD renders the chart and applies plain manifests. Flux kept the existing Helm releases and made migration easier. A November 2025 commenter added that Flux's post-renderers can patch a third-party chart's output. Helm tooling still works against the cluster. Another November 2025 commenter preferred Argo CD with Helm used only for templating. They ran production that way for years. [HN on the helm-controller](https://news.ycombinator.com/item?id=39271733) · [HN on post-renderers](https://news.ycombinator.com/item?id=45904130) · [HN on Argo CD with Helm templating](https://news.ycombinator.com/item?id=45914297)

The UI is the other split. A 2024 commenter called the Argo CD UI an anti-feature. They objected to a large JavaScript surface on a component with cluster-admin rights. They also worried about its permission model built on impersonation. A 2023 commenter found the Argo CD UI excellent and intuitive for newcomers. They advised trying both tools. [HN on UI attack surface](https://news.ycombinator.com/item?id=39271207) · [HN on trying both](https://news.ycombinator.com/item?id=37940072)

The handbook's recommendation: choose Argo CD when many application teams need to see and sync their own apps through a UI. Choose Flux when a platform team wants composable controllers and native Helm releases with no extra server. Either tool is a sound default. Switching later costs weeks, not months. The manifests stay the same.

## Repository layout

Most layouts separate three things. One part holds what to run: application bases. Another holds where it differs: environment overlays. A third holds which cluster runs what: cluster entry points.

```
platform-config/
  apps/
    orders/
      base/                  # Deployment, Service, shared config
      overlays/
        staging/             # image tag bumped by CI on every main build
        production/          # image tag changed only by a promotion pull request
  infrastructure/
    controllers/             # ingress, cert-manager, external-secrets
  clusters/
    staging/                 # Flux Kustomizations or Argo CD Applications for staging
    production/
```

A 2024 commenter described this shape with Flux in a monorepo. Kustomize bases and overlays hold plain YAML. Images are swapped in with Kustomize's image override. Flux watches Git and applies. They called the result the nicest delivery setup they had used. A 2025 commenter used Kustomize to build an Argo CD install. Kustomize handled all per-environment differences cleanly. [HN on Flux with overlays](https://news.ycombinator.com/item?id=41138402) · [HN on Kustomize for environments](https://news.ycombinator.com/item?id=44615448)

### Config in the app repo or a separate repo

Keep deployment config in a separate repository when several services deploy together. Also separate it when the deploy approvers differ from the code reviewers, or when CI writes tags often. Keep it in the application repository when one team owns one service end to end.

A 2024 commenter warned against implicit GitOps in a monorepo. Implicit GitOps treats the tip of main as the deployed state of everything. They proposed explicit release specifications instead. Each separately deployed component gets its own manifest. Delivery happens only when that file changes. An October 2026 commenter made a related point about tags. Do not put the environment name in the version tag. Tag a version once. Keep a separate file that says which version each environment runs. [HN on explicit GitOps](https://news.ycombinator.com/item?id=42069461) · [HN on per-environment version files](https://news.ycombinator.com/item?id=50082977)

### Worked example: overlays and a Flux entry point

The production overlay pins the image tag and the replica count.

```yaml
# apps/orders/overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: orders
resources:
  - ../../base
replicas:
  - name: orders
    count: 6
images:
  - name: registry.example.com/orders
    newTag: "2026.12.05-a17d0b4"   # changed only by a promotion pull request
```

The cluster entry point tells Flux what to reconcile. It also turns on pruning, health waits and SOPS decryption.

```yaml
# clusters/production/orders.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: platform-config
  namespace: flux-system
spec:
  interval: 1m
  url: https://git.example.com/platform/config.git
  ref:
    branch: main
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: orders
  namespace: flux-system
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./apps/orders/overlays/production
  prune: true
  wait: true
  timeout: 5m
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

`prune: true` deletes objects whose manifests were removed from Git. An April 2026 commenter called that behavior close to ideal. Deleting a manifest deletes the resource. `wait: true` marks the reconciliation as failed when workloads do not become healthy. Alerts can then fire on a failed rollout instead of a silent one. [HN on pruning](https://news.ycombinator.com/item?id=47915487)

The Argo CD equivalent uses an ApplicationSet. A Git directory generator creates one Application per production overlay.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: production-apps
  namespace: argocd
spec:
  goTemplate: true
  generators:
    - git:
        repoURL: https://git.example.com/platform/config.git
        revision: main
        directories:
          - path: apps/*/overlays/production
  template:
    metadata:
      name: '{{index .path.segments 1}}-production'
    spec:
      project: production
      source:
        repoURL: https://git.example.com/platform/config.git
        targetRevision: main
        path: '{{.path.path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{index .path.segments 1}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

Testing: every YAML file in this chapter parses with PyYAML. Both overlays were rendered offline with `kubectl kustomize`. The production render showed six replicas and the pinned tag. The staging render showed two replicas and the newer tag. The Flux and Argo CD objects were not applied to a cluster. kubeconform is not installed in the handbook's test environment. The resources were not schema-checked.

## Promotion between environments

Promotion moves one tested artifact from staging to production. In GitOps a promotion is a commit that changes the production version pointer. The image digest or tag stays the same. Build once and promote. Never rebuild for production. [Continuous delivery and environments](07-continuous-delivery-and-environments.md) covers the reasons.

A promotion flow that works with either agent:

1. CI builds the image on merge to the application's main branch. It pushes the image with an immutable tag.
2. CI commits the new tag to the staging overlay. Staging reconciles within minutes.
3. Automated checks run against staging. Smoke tests, error rates and synthetic transactions are typical.
4. A bot opens a pull request that copies the staging tag to the production overlay. The script below does the copy.
5. A human or a policy approves. Merging the pull request is the production deploy.
6. Rollback is a revert of that commit. The reconciler applies the old tag.

```python
#!/usr/bin/env python3
"""Copy the image tag from one overlay to another. Usage: promote.py <from-dir> <to-dir> <image>"""
import re
import sys
from pathlib import Path

src, dst, image = Path(sys.argv[1]), Path(sys.argv[2]), sys.argv[3]
pattern = re.compile(r'(- name: ' + re.escape(image) + r'\n\s+newTag: ")([^"]+)(")')


def read_tag(text):
    m = pattern.search(text)
    if not m:
        sys.exit(f"{image} not found")
    return m.group(2)


tag = read_tag((src / "kustomization.yaml").read_text())
target = dst / "kustomization.yaml"
text = target.read_text()
old = read_tag(text)
if old == tag:
    sys.exit(f"already at {tag}")
target.write_text(pattern.sub(lambda m: m.group(1) + tag + m.group(3), text))
print(f"{image}: {old} -> {tag}")
```

The script edits text with a regular expression instead of a YAML library. Comments and formatting survive the edit. The script was tested on the sample overlays. It moved production from the old tag to the staging tag. A second run exited with an "already at" message and code 1. The edited file still parsed. The production render showed the new image.

Promotion is the weakest area of plain GitOps tools. A 2023 commenter said Argo CD falls short on monorepos and promotion between environments. Teams end up scripting promotion with Argo Workflows and Events. A Kargo lead explained the gap in the same year. With only Kustomize and Argo CD, a change to a shared base reaches every environment at once. Kargo moves changes stage by stage instead. It revalidates the change at each stage. The release page lists Kargo 1.12.8 in December 2026. [HN on Argo CD promotion limits](https://news.ycombinator.com/item?id=37940629) · [HN on Kargo stages](https://news.ycombinator.com/item?id=37558059)

The shared-base problem is real even without Kargo. A change to `base/` is a change to production. Guard it with one of these rules:

- Changes to a base go through the same approval as a production overlay change.
- Version bases. Overlays reference a tagged base with a remote resource URL. Promotion then bumps the base version per environment.

Avoid image updaters that commit tags straight to production. A 2023 commenter called write-back from an image updater arguably an anti-pattern. Git is not a database. Automatic bumps are fine for dev and staging. Production should move by reviewed commit. [HN on write-back](https://news.ycombinator.com/item?id=37940072)

## Secrets in GitOps

Plain Kubernetes Secrets cannot go into Git. Three patterns exist. [Configuration and secrets](15-configuration-and-secrets.md) covers secret stores in depth.

| Pattern | Examples | What is in Git | Rotation path |
|---|---|---|---|
| Encrypted in Git | SOPS with age or a cloud KMS key, Sealed Secrets | Ciphertext | Commit new ciphertext and wait for reconcile |
| Reference in Git | External Secrets Operator | A pointer to a secret store entry | Change the value in the store. The operator syncs it |
| Injected at runtime | CSI secrets driver, Vault agent | A mount or annotation | Change the value in the store |

Release pages in December 2026 list SOPS 3.13.3, Sealed Secrets 0.41.2 and External Secrets Operator 2.15.0. External Secrets Operator reached 1.0 in November 2025. Its maintainers said the release signaled stability and semantic versioning. [HN on External Secrets Operator 1.0](https://news.ycombinator.com/item?id=45845574)

Encrypted secrets in Git are common practice. A 2022 commenter defended storing ciphertext in repositories as common and safe. Most orchestration tools support it. The same commenter noted that personal data is a separate issue. Encryption does not remove legal duties. [HN on encrypted secrets in Git](https://news.ycombinator.com/item?id=30559381)

The encrypted pattern has two known costs:

- Key custody. A 2024 commenter used git-crypt and Sealed Secrets. The hard part was always backing up the master key. Sealed Secrets rotates its key on a schedule. They kept a calendar reminder to copy the new key to their root of trust. [HN on master key backup](https://news.ycombinator.com/item?id=40798087)
- Rotation speed. A 2022 commenter disliked secrets in code for incident response. A leaked secret should be replaced in minutes. CI checks and merge approvals slow that down. They preferred treating secrets as state held in a vault. [HN on rotation during incidents](https://news.ycombinator.com/item?id=30693600)

A former Sealed Secrets maintainer explained a third cost. The tool was designed for write-only secrets. Many users need to edit one key inside a composite secret. Write-only encryption makes that awkward. [HN on composite secrets](https://news.ycombinator.com/item?id=36820981)

The reference pattern avoids all three. A 2024 commenter paired External Secrets Operator with a cloud vault. Resource teams then produced and maintained the secrets. A 2025 homelab commenter chose External Secrets Operator with 1Password over SOPS to save effort. [HN on External Secrets with a vault](https://news.ycombinator.com/item?id=39931331) · [HN on External Secrets with 1Password](https://news.ycombinator.com/item?id=45508531)

The handbook's recommendation: use SOPS for a small team with few secrets and no secret store. Use External Secrets Operator once you have a cloud secret manager or Vault. Use it too if rotation during an incident must take minutes. In both cases the reconciler's own credentials should be short-lived and narrow. A September 2026 commenter made that point after a public breach. GitOps beats manual applies from workstations. The agent still needs workload identity and least privilege instead of broad admin grants. [HN on GitOps credentials](https://news.ycombinator.com/item?id=49724511)

## Failure walkthrough: a hotfix applied by hand

Symptom: during an outage an engineer runs `kubectl edit` to raise a memory limit. The service recovers. Ten minutes later the reconciler puts the old limit back. The outage returns.

Steps:

1. Suspend reconciliation for that one object. Do not suspend the whole cluster. Use `flux suspend kustomization orders` in Flux. In Argo CD, turn off auto-sync for the application.
2. Apply the emergency change by hand. Record the exact command in the incident channel.
3. Commit the same change to Git through an expedited review. Use a small pull request with one approver on call.
4. Resume reconciliation. Confirm the diff is empty. `flux diff kustomization` or the Argo CD diff view shows any remaining difference.
5. In the postmortem, ask why Git could not take the fix first. A slow pipeline or missing on-call approval rights are common answers.

A December 2025 commenter described a recovery for teams with less GitOps maturity. After kubectl changes during an outage, iterate on the Git configuration. Stop when a dry-run diff against the live cluster shows no changes. They used Helmfile diffs for that loop. [HN on reconciling after kubectl](https://news.ycombinator.com/item?id=46396682)

The handbook's recommendation: write the suspend and resume steps into the on-call runbook. Practice them in a tabletop exercise. See [Tabletop exercises](33-tabletop-exercises.md).

## Where GitOps hurts

### When Git is down

The reconciler reads Git. If Git hosting is down, no change can reach production. In October 2026 a commenter warned colleagues about moving all CI and GitOps onto GitHub. Putting all the eggs and the fridge key in one basket was their phrase. A November 2026 commenter moved from Argo CD reading Git to Flux pulling OCI artifacts from a cloud registry. GitHub Actions built and pushed the artifacts. GitHub then no longer had to be up for deploys. Another commenter recommended the cloud provider's own Git service for critical pipelines. [HN on one basket](https://news.ycombinator.com/item?id=50154277) · [HN on OCI artifacts](https://news.ycombinator.com/item?id=50368668) · [HN on provider Git hosting](https://news.ycombinator.com/item?id=49995026)

Mitigations: mirror the config repository, or publish rendered config as OCI artifacts to a registry you already depend on. Keep a documented break-glass path that applies a known artifact by hand.

### Values that users change at runtime

A November 2026 commenter named the most uncomfortable case. Some settings can be changed in a product UI or CLI and also in a Helm chart in Git. A UI change then fights the reconciler. Routing every UI change through a commit and a reconcile ruins the user experience. Quick experiments need a temporary commit or a paused controller. [HN on UI-driven settings](https://news.ycombinator.com/item?id=50423563)

Fix the ownership instead. Values that operators change at runtime belong in a feature flag or config system. Keep them out of the manifests. Use field ignore rules so the reconciler leaves runtime-owned fields alone. See [Feature flags](09-feature-flags.md).

### Bootstrapping and CRD ordering

A January 2026 commenter called GitOps a lie. They had never seen a system truly follow "the repo is the state". Something always needed an out-of-band fix or a revert that did not fix it. A reply agreed that out-of-band fixes are common during bootstrap. The reply said such fixes are rare for routine changes. The reply blamed Argo CD's handling of custom resource definitions. The definitions do not have to exist before later sync waves use them. Another commenter worried that the agents themselves depend on CRDs. A Kubernetes upgrade can break them. [HN on GitOps as a lie](https://news.ycombinator.com/item?id=46494430) · [HN on bootstrap pain](https://news.ycombinator.com/item?id=46500293) · [HN on CRD upgrades](https://news.ycombinator.com/item?id=46494912)

Mitigations: bootstrap the agent and its CRDs with Terraform, OpenTofu or a script. Order dependencies explicitly. Use `dependsOn` in Flux and sync waves in Argo CD. Test cluster upgrades on a staging cluster that runs the same agent version.

### Irreversible changes

An April 2026 commenter pointed out that cluster state is not always reversible. Reverting a commit does not undo a dropped column or a deleted volume. GitOps makes rollback of manifests easy. It does nothing for data. [HN on irreversible state](https://news.ycombinator.com/item?id=47917912)

Pair GitOps with expand and contract migrations. See [Database migrations during deploys](10-database-migrations-during-deploys.md).

## Where practitioners disagree

- **GitOps for early products.** A 2025 commenter read a "GitOps considered harmful for MVPs" essay as an argument about policy. GitOps itself was not the target. Sandbox environments do not need production review rules. Conditions: use GitOps from day one when the team already runs Kubernetes. Relax approvals for sandboxes. Delay GitOps when one service runs on one host. [HN on GitOps for MVPs](https://news.ycombinator.com/item?id=45384325)
- **Reconcilers as an outage source.** A 2024 commenter said GitOps caused several outages at their company. They opposed arbitrary pulls and applies from Git. Conditions: automatic sync fits staging and stateless services. Production for stateful systems can use manual sync with an automatic diff. [HN on GitOps outages](https://news.ycombinator.com/item?id=41136961)
- **Terraform for cluster contents.** Some teams manage workloads with the Terraform Kubernetes provider. A 2025 commenter suggested OpenTofu for the cluster and a GitOps agent for everything inside it. Conditions: the split fits most teams. Terraform for workloads fits small clusters with few changes and one owning team. [HN on the split](https://news.ycombinator.com/item?id=45625973)
- **GitOps and AI agents.** An April 2026 Flux maintainer argued that GitOps matters more with agents. Agents open pull requests instead of running kubectl. Incident fixes get committed. The record survives for the next incident. Conditions: agents get write access to the config repository only through pull requests. Agents get no direct cluster write access. [HN on agents and GitOps](https://news.ycombinator.com/item?id=47686932)

## Checklist

- Every cluster's desired state lives in a repository with branch protection and required review.
- The agent runs with workload identity and the least privilege it needs. CI holds no cluster admin credentials.
- Production overlays change only by reviewed commit. Image updaters write only to dev and staging.
- Shared bases are versioned or protected with the same approval as production.
- Rollback is a revert. The runbook covers suspend and resume for emergency hand fixes.
- Secrets in Git are encrypted. The decryption key has a documented backup. Or secrets live in a store behind External Secrets Operator.
- A Git hosting outage has a documented fallback, such as a mirror or OCI artifacts.
- Runtime-owned fields are ignored by the reconciler or moved to a config or flag system.
