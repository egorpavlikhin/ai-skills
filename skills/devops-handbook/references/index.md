# The DevOps engineering handbook

This handbook turns practitioner discussions on Hacker News into worked designs, failure analyses, runbooks and migration paths for DevOps work. It covers practices, not one vendor's product. Tools appear as worked examples of a practice. The chapters follow a change from a commit to production. They also cover the infrastructure that runs the change. The last volumes cover the work that keeps that infrastructure reliable, secure and affordable.

Start with the volume that matches the decision you face. The casebooks at the end show how several decisions interact during a real migration or incident.

Each chapter cites individual Hacker News comments by permalink. A comment is one practitioner's report and not a consensus. Version-sensitive claims link to official documentation. Where a chapter gives a recommendation that no single source makes, the chapter marks it as the handbook's synthesis. This handbook is an independent work. It is not official material of any vendor or project that it names.

## Snapshot

- Source: the Hugging Face dataset `adhikasp/hackernews` at revision `9370e02299cd6246991e68296afff499106468bc`.
- Latest comment in the snapshot: 2026-12-08 21:29 UTC.
- Tool versions and product status are as of December 2026.

## Terms used in every chapter

- A **deploy** puts a build on servers. A **release** exposes a change to users. A feature flag lets the two happen at different times.
- A **rollback** returns to the previous version. A **roll forward** ships a fix on top of the current version.
- A **pipeline** is made of **jobs**. A job is made of **steps**. A **runner** executes jobs. An **artifact** is the output that later stages promote between **environments**.
- **SLI**, **SLO**, **error budget** and **burn rate** follow the Google SRE usage. Chapter 23 defines them.
- The DORA metrics are **change lead time**, **deployment frequency**, **failed deployment recovery time**, **change fail rate** and **deployment rework rate**. Chapter 01 explains them.

## Volume I | Foundations

- [@01-devops-foundations-and-dora.md](01-devops-foundations-and-dora.md): What DevOps means in practice, team models, and DORA metrics with their misuse.
- [@02-branching-and-trunk-based-development.md](02-branching-and-trunk-based-development.md): Trunk-based development, long-lived branches, stacked changes and review latency.

## Volume II | Continuous integration

- [@03-ci-pipeline-design.md](03-ci-pipeline-design.md): Pipeline structure, hosted CI services, self-hosted runners and pipelines you can run locally.
- [@04-ci-speed-and-build-caching.md](04-ci-speed-and-build-caching.md): Measuring CI time, caching layers, remote execution and test sharding.
- [@05-flaky-tests-and-merge-queues.md](05-flaky-tests-and-merge-queues.md): Flaky test detection and quarantine, keeping main green, and merge queues.
- [@06-monorepos-and-polyrepos.md](06-monorepos-and-polyrepos.md): Monorepo or polyrepo, build tools, ownership and affected-target builds.

## Volume III | Delivery and release

- [@07-continuous-delivery-and-environments.md](07-continuous-delivery-and-environments.md): Continuous delivery and deployment, artifact promotion, staging, preview environments and change approval.
- [@08-deployment-strategies-and-rollback.md](08-deployment-strategies-and-rollback.md): Rolling, blue/green and canary deploys, health checks, rollback and blast radius.
- [@09-feature-flags.md](09-feature-flags.md): Flag types, flag systems, kill switches, flag debt and flags as dynamic config.
- [@10-database-migrations-during-deploys.md](10-database-migrations-during-deploys.md): Expand and contract, online schema change, backfills and schema rollback.
- [@11-release-engineering-and-versioning.md](11-release-engineering-and-versioning.md): SemVer, CalVer, changelogs, release automation, release branches and backports.

## Volume IV | Infrastructure as code and configuration

- [@12-infrastructure-as-code-tools.md](12-infrastructure-as-code-tools.md): Terraform, OpenTofu, Pulumi, CDK, Crossplane and CloudFormation, and how to choose.
- [@13-terraform-state-drift-and-modules.md](13-terraform-state-drift-and-modules.md): State storage and locking, state splitting, drift, imports, modules and plan review.
- [@14-gitops.md](14-gitops.md): GitOps principles, Argo CD and Flux, repository layout, promotion and the limits of GitOps.
- [@15-configuration-and-secrets.md](15-configuration-and-secrets.md): Configuration and secrets, environment variables, secret stores, SOPS and rotation.

## Volume V | Runtime platforms

- [@16-containers-and-images.md](16-containers-and-images.md): Dockerfile practice, base images, image size, rootless containers and registries.
- [@17-kubernetes-in-practice.md](17-kubernetes-in-practice.md): Resources, upgrades, Helm and Kustomize, operators, ingress and managed clusters.
- [@18-when-not-to-use-kubernetes.md](18-when-not-to-use-kubernetes.md): Simpler hosting options and the conditions that justify Kubernetes.
- [@19-paas-versus-self-managed.md](19-paas-versus-self-managed.md): Hosted PaaS, self-hosted PaaS and managed databases.
- [@20-leaving-the-cloud.md](20-leaving-the-cloud.md): Cloud versus on-premises and colocation, repatriation reports and a migration path.

## Volume VI | Observability and reliability

- [@21-observability-logs-metrics-traces.md](21-observability-logs-metrics-traces.md): Logs, metrics, traces, wide events, OpenTelemetry, cardinality and cost.
- [@22-alert-design.md](22-alert-design.md): Symptom-based alerts, alert fatigue, paging versus tickets, runbooks and dashboards.
- [@23-slos-and-error-budgets.md](23-slos-and-error-budgets.md): SLIs, SLOs, SLAs, error budgets, burn-rate alerts and budget policy.
- [@24-on-call.md](24-on-call.md): Rotations, compensation, burnout, escalation, toil and handoffs.
- [@25-incident-response-and-postmortems.md](25-incident-response-and-postmortems.md): Incident roles, severity, communication, timelines and blameless postmortems.
- [@26-learning-from-public-outages.md](26-learning-from-public-outages.md): Cross-cutting lessons from public outage postmortems.
- [@27-disaster-recovery-and-backups.md](27-disaster-recovery-and-backups.md): RPO and RTO, backup design, restore testing, multi-region and ransomware.

## Volume VII | Security, platforms and cost

- [@28-supply-chain-security.md](28-supply-chain-security.md): Pinning, lockfiles, release-age cooldowns, SBOMs, signing and provenance.
- [@29-ci-credentials-and-pipeline-security.md](29-ci-credentials-and-pipeline-security.md): CI credential exposure, OIDC federation, risky triggers, pinned actions and runners.
- [@30-platform-engineering.md](30-platform-engineering.md): Platform teams, internal developer platforms, golden paths and when a platform is premature.
- [@31-cloud-cost-management.md](31-cloud-cost-management.md): FinOps practice, allocation, commitments, egress, anomalies and unit cost.

## Volume VIII | Casebooks

- [@32-case-study-manual-to-measured-delivery.md](32-case-study-manual-to-measured-delivery.md): One service from manual SSH deploys to a measured, reversible pipeline.
- [@33-tabletop-exercises.md](33-tabletop-exercises.md): Incident and recovery drills with injects and debrief questions.
- [@34-operations-review-casebook.md](34-operations-review-casebook.md): Worked reviews of pipelines, plans, Dockerfiles, alerts, runbooks and backup policies.

## Reading paths

### Set up delivery for a new service

1. [@07-continuous-delivery-and-environments.md](07-continuous-delivery-and-environments.md) for the shape of the path to production.
2. [@03-ci-pipeline-design.md](03-ci-pipeline-design.md) and [@02-branching-and-trunk-based-development.md](02-branching-and-trunk-based-development.md) for the pipeline and the branch model.
3. [@16-containers-and-images.md](16-containers-and-images.md) for the artifact.
4. [@18-when-not-to-use-kubernetes.md](18-when-not-to-use-kubernetes.md) or [@19-paas-versus-self-managed.md](19-paas-versus-self-managed.md) to pick where the service runs.
5. [@08-deployment-strategies-and-rollback.md](08-deployment-strategies-and-rollback.md) and [@23-slos-and-error-budgets.md](23-slos-and-error-budgets.md) before the first production release.
6. [@32-case-study-manual-to-measured-delivery.md](32-case-study-manual-to-measured-delivery.md) for the whole path worked end to end.

### Make deploys reversible

1. [@08-deployment-strategies-and-rollback.md](08-deployment-strategies-and-rollback.md) for deploy strategies and rollback.
2. [@10-database-migrations-during-deploys.md](10-database-migrations-during-deploys.md) for the part that a rollback cannot undo.
3. [@09-feature-flags.md](09-feature-flags.md) to separate deploy from release.
4. [@33-tabletop-exercises.md](33-tabletop-exercises.md) to rehearse a bad migration.

### Speed up a slow or unreliable CI

1. [@04-ci-speed-and-build-caching.md](04-ci-speed-and-build-caching.md) to measure and cache.
2. [@05-flaky-tests-and-merge-queues.md](05-flaky-tests-and-merge-queues.md) to stop flaky failures.
3. [@06-monorepos-and-polyrepos.md](06-monorepos-and-polyrepos.md) when the repository layout drives the build time.

### Adopt or clean up infrastructure as code

1. [@12-infrastructure-as-code-tools.md](12-infrastructure-as-code-tools.md) to choose a tool.
2. [@13-terraform-state-drift-and-modules.md](13-terraform-state-drift-and-modules.md) for state, drift and modules.
3. [@14-gitops.md](14-gitops.md) when the target is Kubernetes.
4. [@15-configuration-and-secrets.md](15-configuration-and-secrets.md) for the values that do not belong in the code.

### Decide whether to run Kubernetes

1. [@18-when-not-to-use-kubernetes.md](18-when-not-to-use-kubernetes.md) for the decision table.
2. [@17-kubernetes-in-practice.md](17-kubernetes-in-practice.md) for the operating cost when you choose Kubernetes.
3. [@30-platform-engineering.md](30-platform-engineering.md) for the team that will own the cluster.

### Decide where to host

1. [@19-paas-versus-self-managed.md](19-paas-versus-self-managed.md) for PaaS and self-hosted PaaS.
2. [@20-leaving-the-cloud.md](20-leaving-the-cloud.md) for cloud versus on-premises.
3. [@31-cloud-cost-management.md](31-cloud-cost-management.md) to measure the cost before you move.

### Build observability and on-call from nothing

1. [@21-observability-logs-metrics-traces.md](21-observability-logs-metrics-traces.md) for the signals.
2. [@23-slos-and-error-budgets.md](23-slos-and-error-budgets.md) for the targets.
3. [@22-alert-design.md](22-alert-design.md) for the pages.
4. [@24-on-call.md](24-on-call.md) and [@25-incident-response-and-postmortems.md](25-incident-response-and-postmortems.md) for the people and the process.

### Respond to a leaked credential or a compromised dependency

1. [@29-ci-credentials-and-pipeline-security.md](29-ci-credentials-and-pipeline-security.md) for CI credentials.
2. [@28-supply-chain-security.md](28-supply-chain-security.md) for dependencies.
3. [@15-configuration-and-secrets.md](15-configuration-and-secrets.md) for rotation.
4. [@33-tabletop-exercises.md](33-tabletop-exercises.md) to rehearse both cases.

### Prepare for a region outage or data loss

1. [@27-disaster-recovery-and-backups.md](27-disaster-recovery-and-backups.md) for RPO, RTO and restore tests.
2. [@26-learning-from-public-outages.md](26-learning-from-public-outages.md) for how real outages unfolded.
3. [@33-tabletop-exercises.md](33-tabletop-exercises.md) for the drill.

### Start a platform team or measure delivery

1. [@01-devops-foundations-and-dora.md](01-devops-foundations-and-dora.md) for the metrics and their limits.
2. [@30-platform-engineering.md](30-platform-engineering.md) for the platform team.
3. [@34-operations-review-casebook.md](34-operations-review-casebook.md) for review standards that a platform can encode.
