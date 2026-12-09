---
name: devops-handbook
description: Practical DevOps engineering guidance grounded in 1,229 cited Hacker News comments, mostly from 2024 to 2026, chosen from 1,289,815 candidates, with version-sensitive claims checked against official documentation. Use when designing, reviewing or debugging CI pipelines and build caching, flaky tests and merge queues, monorepos, branching strategy, continuous delivery, canary and blue/green deploys, rollbacks, feature flags, database migrations during deploys, release versioning, Terraform or OpenTofu and other infrastructure as code, state and drift, GitOps with Argo CD or Flux, configuration and secrets, container images, Kubernetes and simpler alternatives, PaaS versus self-hosting, leaving the cloud, logs, metrics, traces and OpenTelemetry, alerts, SLOs and error budgets, on-call, incident response and postmortems, disaster recovery and backups, software supply-chain security, CI credential exposure, platform engineering, cloud cost management and DORA metrics.
---

# DevOps handbook

This skill holds a handbook of 34 chapters in `references/`. It covers DevOps practices. Tools appear as worked examples of a practice. Each chapter gives decision tests, worked designs and a checklist. Each claim links to the Hacker News comment or the documentation it comes from.

## How to use this skill

1. Find the chapter that matches the task in the table below. Read only that chapter first.
2. Read a second chapter only when the first chapter points to it or the task crosses a boundary.
3. When you review a pipeline, a plan, a Dockerfile, an alert or a runbook, use the checklist at the end of the chapter. For worked review findings, read `references/34-operations-review-casebook.md`.
4. When practitioners disagree, the chapter gives the conditions for each side. Match the conditions to the user's situation before you recommend an approach.
5. Verify version-specific behavior against current documentation. The chapters describe tools as of December 2026.
6. Treat a Hacker News comment as one practitioner's report. A comment does not show industry consensus.

For reading paths across several chapters, read `references/index.md`.

## Chapters

| Task | Chapter |
| --- | --- |
| What DevOps means, team models, DORA metrics | `references/01-devops-foundations-and-dora.md` |
| Trunk-based development, long-lived branches, stacked changes, review latency | `references/02-branching-and-trunk-based-development.md` |
| Pipeline structure, GitHub Actions, GitLab CI/CD, Jenkins, runners | `references/03-ci-pipeline-design.md` |
| Slow CI, build caches, remote execution, test sharding | `references/04-ci-speed-and-build-caching.md` |
| Flaky tests, quarantine, keeping main green, merge queues | `references/05-flaky-tests-and-merge-queues.md` |
| Monorepo or polyrepo, affected builds, CODEOWNERS | `references/06-monorepos-and-polyrepos.md` |
| Continuous delivery, promotion, staging, preview environments, freezes | `references/07-continuous-delivery-and-environments.md` |
| Rolling, blue/green and canary deploys, rollback, blast radius | `references/08-deployment-strategies-and-rollback.md` |
| Feature flags, kill switches, flag debt, OpenFeature | `references/09-feature-flags.md` |
| Schema changes during deploys, expand and contract, backfills | `references/10-database-migrations-during-deploys.md` |
| SemVer, CalVer, changelogs, release branches, backports | `references/11-release-engineering-and-versioning.md` |
| Terraform, OpenTofu, Pulumi, CDK, Crossplane, choosing an IaC tool | `references/12-infrastructure-as-code-tools.md` |
| State, locking, drift, imports, module design, plan review | `references/13-terraform-state-drift-and-modules.md` |
| GitOps, Argo CD, Flux, repo layout, environment promotion | `references/14-gitops.md` |
| Configuration, environment variables, secret stores, rotation | `references/15-configuration-and-secrets.md` |
| Dockerfiles, base images, image size, registries | `references/16-containers-and-images.md` |
| Running Kubernetes: resources, upgrades, Helm, ingress, operators | `references/17-kubernetes-in-practice.md` |
| Simpler hosting than Kubernetes and when Kubernetes is justified | `references/18-when-not-to-use-kubernetes.md` |
| PaaS, self-hosted PaaS, managed databases | `references/19-paas-versus-self-managed.md` |
| Cloud versus on-premises, repatriation, colocation | `references/20-leaving-the-cloud.md` |
| Logs, metrics, traces, wide events, OpenTelemetry, cardinality | `references/21-observability-logs-metrics-traces.md` |
| Alert design, alert fatigue, paging, runbooks, dashboards | `references/22-alert-design.md` |
| SLIs, SLOs, error budgets, burn-rate alerts | `references/23-slos-and-error-budgets.md` |
| On-call rotations, compensation, burnout, handoffs | `references/24-on-call.md` |
| Incident roles, communication, blameless postmortems | `references/25-incident-response-and-postmortems.md` |
| Lessons from public outages at AWS, Cloudflare, CrowdStrike and others | `references/26-learning-from-public-outages.md` |
| RPO and RTO, backups, restore tests, multi-region, ransomware | `references/27-disaster-recovery-and-backups.md` |
| Dependency pinning, cooldowns, SBOMs, signing, provenance | `references/28-supply-chain-security.md` |
| CI credentials, OIDC, pull_request_target, pinned actions, runners | `references/29-ci-credentials-and-pipeline-security.md` |
| Platform teams, internal developer platforms, golden paths | `references/30-platform-engineering.md` |
| FinOps, tagging, commitments, egress, cost anomalies | `references/31-cloud-cost-management.md` |
| One service from manual deploys to a measured, reversible pipeline | `references/32-case-study-manual-to-measured-delivery.md` |
| Incident drills and recovery exercises | `references/33-tabletop-exercises.md` |
| Worked reviews of pipelines, plans, Dockerfiles, alerts and runbooks | `references/34-operations-review-casebook.md` |
