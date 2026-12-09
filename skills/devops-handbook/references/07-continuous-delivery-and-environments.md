# Continuous delivery and environments

[Back to the guide](index.md)

This chapter covers the path a change takes after it merges. It separates continuous delivery from continuous deployment. It explains why you build an artifact once and promote it. It covers the long argument about staging environments and when preview environments pay off. It also covers change approval boards, deploy freezes and Friday deploys. A worked promotion pipeline with a tested gate script sits in the middle. The rollout mechanics inside production are in [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md). Separating deploy from release is in [Feature flags](09-feature-flags.md). Promotion through Git is in [GitOps](14-gitops.md).

## Continuous delivery versus continuous deployment

The two terms differ in one decision. Martin Fowler's definition says continuous delivery keeps software deployable at any time. A team may still choose when to deploy. Continuous deployment sends every change that passes the pipeline to production automatically. Both depend on the same automation. Only continuous deployment removes the human decision. [Fowler on continuous delivery](https://martinfowler.com/bliki/ContinuousDelivery.html)

The case for continuous deployment is batch size. A September 2024 commenter called small batches the most important reason to practice continuous deployment. A break with one to three changes is easy to diagnose. A break after a forty-PR release is painful to unwind. The same commenter never convinced a boss to adopt it. Each boss feared more regressions. A February 2024 commenter said small changes are the core of safe continuous deployment. A March 2026 commenter added that continuous deployment always required thorough automated validation. Coding agents only raise that bar. [HN on small batches](https://news.ycombinator.com/item?id=41545988) · [HN on small changes as the core](https://news.ycombinator.com/item?id=39480101) · [HN on validation as the price](https://news.ycombinator.com/item?id=47535396)

Not every product can deploy on every merge. A November 2025 commenter noted that much software ships to customers who install releases on a slower rhythm of weeks or months. A June 2024 commenter in a regulated setting said production deploys several times a day are impossible in most industries. Their pipeline deployed continuously to development and integration environments instead. [HN on customer-side deployment](https://news.ycombinator.com/item?id=46006342) · [HN on continuous deployment to non-production](https://news.ycombinator.com/item?id=40826900)

| Condition | Continuous deployment | Continuous delivery with a manual trigger |
|---|---|---|
| Where it runs | Services you operate | Installed software, mobile apps, firmware |
| Rollback | Automated and fast | Slow, or controlled by the customer |
| Test signal | Trusted and fast | Partial, or needs manual exploratory work |
| Release control | Feature flags separate deploy from release | Release equals deploy |
| Regulation | Peer review satisfies audit | A named approver is mandatory |
| Batch pressure | Many small merges per day | Few large changes per week |

DORA measures the results with five metrics. The current names on dora.dev are change lead time, deployment frequency and failed deployment recovery time for throughput. Instability uses change fail rate and deployment rework rate. The [DevOps foundations and DORA](01-devops-foundations-and-dora.md) chapter covers how to use them without gaming them. [DORA metrics guide](https://dora.dev/guides/dora-metrics/)

The handbook's recommendation: aim for continuous delivery everywhere. Turn on continuous deployment per service once rollback is automatic. The service also needs a deploy that rarely surprises anyone.

## Build once and promote the same artifact

A promotion pipeline moves one artifact through environments. It never rebuilds the artifact per environment. A February 2024 commenter explained why. Once an artifact passes tests, deploying that exact artifact is the only way to ship what was tested. The artifact can be an image, a ZIP file, a wheel or a binary. The same commenter found production different from other environments in one more way. Production has an approval step the others lack. [HN on deploying the tested artifact](https://news.ycombinator.com/item?id=39380685)

Practitioners describe the same rule from different stacks. A December 2025 commenter retags the same image when promoting from pull request to main. The code is never rebuilt. The goal is provenance. A May 2026 commenter runs Docker Compose in staging and production. The image validated in staging is the image deployed to production. [HN on retagging without rebuilding](https://news.ycombinator.com/item?id=46258956) · [HN on the same image in staging and production](https://news.ycombinator.com/item?id=48022159)

Build once only works if configuration stays out of the artifact. An October 2026 commenter put the rule clearly. Separate release from deployment. Produce artifacts from a versioned commit. Decide at deploy time which version runs where. Define every runtime difference at runtime through environment variables. The commenter called out frontend builds as a common exception. Teams bake API URLs into frontend bundles at build time. Each environment then needs its own build. [HN on runtime configuration](https://news.ycombinator.com/item?id=50083935)

Rules for build once:

- Reference images by digest in deploy manifests. Tags move. Digests do not.
- Keep one build job. No environment job may run a compiler or a package install.
- Load configuration at startup from the environment or a config service. The [Configuration and secrets](15-configuration-and-secrets.md) chapter covers the options.
- For frontends, serve a small runtime config file. Do not inline environment values at build time.
- Record which digest each environment runs. The promotion gate below reads that record.
- Sign the artifact and attach provenance at build time. The [Supply chain security](28-supply-chain-security.md) chapter covers signing.

## Worked design: a promotion pipeline

The design below suits one service with staging and production. It uses GitHub Actions. The same stages map onto GitLab CI/CD or any runner.

1. Pull request checks run tests and build a throwaway image. Nothing deploys.
2. A merge to main builds the release image once. The job pushes it and outputs its digest.
3. The staging job deploys that digest. Smoke tests run against staging. A record step writes the result to a deploy ledger.
4. The production job waits for the environment protection rules. A gate script checks the ledger and the freeze calendar.
5. The production deploy uses the same digest. Progressive rollout and automated rollback follow the patterns in [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md).

```yaml
name: deliver
on:
  push:
    branches: [main]

concurrency:
  group: deliver-main
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image: ${{ steps.push.outputs.image }}
    steps:
      - uses: actions/checkout@v4   # pin to a full commit SHA in real use
      - run: make test
      - id: push
        run: |
          repo=registry.example.com/shop/api
          docker build --label "git.sha=$GITHUB_SHA" -t "$repo:$GITHUB_SHA" .
          docker push "$repo:$GITHUB_SHA"
          ref=$(docker inspect --format '{{index .RepoDigests 0}}' "$repo:$GITHUB_SHA")
          echo "image=$ref" >> "$GITHUB_OUTPUT"

  staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: ./ops/deploy.sh staging "${{ needs.build.outputs.image }}"
      - run: ./ops/smoke.sh https://staging.example.com
      - run: ./ops/record.sh staging "${{ needs.build.outputs.image }}" smoke_passed

  production:
    needs: [build, staging]
    runs-on: ubuntu-latest
    environment: production   # required reviewers and branch rules live here
    steps:
      - uses: actions/checkout@v4
      - run: python ops/promote_gate.py "${{ needs.build.outputs.image }}"
      - run: ./ops/deploy.sh production "${{ needs.build.outputs.image }}"
      - run: ./ops/smoke.sh https://www.example.com
```

The `concurrency` group serializes runs on main. A newer commit then cannot overtake an older one halfway through promotion. The image output is a full reference with a digest. Every later job uses that string.

GitHub environment protection rules do the human part. The docs describe required reviewers with up to six users or teams. Any one reviewer can approve. A setting prevents the person who started the deploy from approving it. A wait timer delays the job by 1 to 43,200 minutes. Deployment branch rules restrict which branches may deploy. Some of these rules need a paid plan for private repositories. [GitHub on deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)

The gate script holds the rules that GitHub settings cannot express. It refuses a digest that never passed staging smoke tests. It refuses a digest that has not soaked in staging for thirty minutes. It refuses all deploys inside a freeze window unless the digest is a listed exception.

```python
#!/usr/bin/env python3
"""Allow a production deploy only for a digest that passed staging and soaked.

Usage: promote_gate.py <digest> [ledger.jsonl] [freezes.json]
"""
import json
import sys
from datetime import datetime, timedelta, timezone

SOAK = timedelta(minutes=30)


def parse(ts):
    return datetime.fromisoformat(ts.replace("Z", "+00:00"))


def check(digest, ledger, freezes, now):
    for window in freezes:
        if parse(window["start"]) <= now < parse(window["end"]):
            if digest not in window.get("exceptions", []):
                return "deploy freeze active: " + window["reason"]
    passed = [e for e in ledger
              if e["digest"] == digest and e["env"] == "staging"
              and e["result"] == "smoke_passed"]
    if not passed:
        return "digest never passed staging smoke tests"
    soaked_at = min(parse(e["at"]) for e in passed) + SOAK
    if now < soaked_at:
        return "staging soak not finished, wait until " + soaked_at.isoformat()
    return None


if __name__ == "__main__":
    digest = sys.argv[1]
    ledger_file = sys.argv[2] if len(sys.argv) > 2 else "deploys.jsonl"
    freeze_file = sys.argv[3] if len(sys.argv) > 3 else "freezes.json"
    with open(ledger_file) as f:
        ledger = [json.loads(line) for line in f if line.strip()]
    with open(freeze_file) as f:
        freezes = json.load(f)
    problem = check(digest, ledger, freezes, datetime.now(timezone.utc))
    if problem:
        sys.exit("refusing to promote " + digest + ": " + problem)
    print("ok to promote " + digest)
```

Set the production wait timer to at least the soak time. The gate then passes on the first try in the normal case. Store the ledger somewhere the deploy jobs can append to. A table in your deploy service works. So does a file in an ops repository. The freeze file is an approved change like any other. The exception list gives an emergency fix a reviewed path through a freeze.

The gate was tested with Python 3.8. The tests covered a digest still in its soak, a soaked digest, a digest whose smoke tests failed, an unknown digest, a freeze and an approved freeze exception. The workflow YAML parses cleanly. It was not run on GitHub.

## Where practitioners disagree: is staging worth it

The 2022 thread "We don't use a staging environment" still frames the debate. One commenter said Facebook had no staging. Engineers went from a dev VM through review into production. Feature flags and slow rollouts carried the risk. Another commenter argued staging never matches production. Real traffic has more variety and jitter. Nobody builds staging at production scale. A third commenter said shared staging environments turn a day of work into weeks of coordination. That commenter preferred a private environment per developer. [HN on Facebook without staging](https://news.ycombinator.com/item?id=30899520) · [HN on staging never matching production](https://news.ycombinator.com/item?id=30900469) · [HN on shared staging as a bottleneck](https://news.ycombinator.com/item?id=30899812)

The other side is just as firm. A commenter in the same thread said complex systems span many services. Nobody can run them locally. Fully automated infrastructure keeps staging close to production. A March 2026 commenter said you ultimately need staging. They do about 95 percent of work locally with emulators. Staging covers the rest. The parent comment made the matching point. Nobody's staging mirrors production perfectly. Local emulators fill the gap for fast feedback. [HN on staging for complex systems](https://news.ycombinator.com/item?id=30899578) · [HN on local work plus staging](https://news.ycombinator.com/item?id=47475710) · [HN on imperfect staging](https://news.ycombinator.com/item?id=47475669)

An October 2025 commenter described the data problem. Persistent staging drifts away from production over time. Copying production data is a bad answer. Fixtures are the third option with their own pitfalls. The commenter saw no shortcut through those lessons. [HN on staging data drift](https://news.ycombinator.com/item?id=45662076)

Skipping staging is reasonable under these conditions:

- Feature flags gate risky behavior. Most deploys change nothing users see.
- Canary rollout and automated rollback catch regressions within minutes.
- Services are small enough to test in isolation with contract tests.
- Schema changes follow expand and contract. The [Database migrations during deploys](10-database-migrations-during-deploys.md) chapter covers the pattern.

Keeping staging is reasonable under these conditions:

- The system has many coupled services or third-party integrations with no sandbox.
- Infrastructure changes need a dry run against real cloud APIs.
- Rollback is slow or impossible. Mobile clients and data migrations are examples.
- Auditors expect evidence of pre-production testing.

Whatever you choose, isolate staging from production completely. An April 2026 thread discussed an incident account that made the point. According to the account, a coding agent working on staging used an API key it had found. The key carried more scope than intended. Deleting a staging volume also took out the production database. Use separate cloud accounts and separate credentials. Staging must have no path to production data. [HN on a staging key that reached production](https://news.ycombinator.com/item?id=47911784)

## Preview environments

A preview environment is a short-lived copy of the application for one pull request. It replaces part of what shared staging did. Reviewers, designers and product people can click through a change before merge.

The deployment part is usually easy. A December 2025 commenter described their setup. Each Helm chart has value files for production, staging and preview. A branch creation renders a preview chart and commits an Argo CD application. Branch deletion removes it. Another commenter in that thread runs a namespace per branch. A script wires each namespace to shared staging instances of RabbitMQ and Temporal. [HN on preview environments with Argo CD](https://news.ycombinator.com/item?id=46341236) · [HN on namespace per branch](https://news.ycombinator.com/item?id=46340110)

The data part is hard. A 2022 commenter seeded previews from staging snapshots. They called data the crux of the problem. A November 2026 author of a database branching tool said the same thing. Per-PR previews are common. The database is usually still shared. A July 2025 commenter branches staging and production databases with a managed Postgres service on every deploy. Migrations run against real data in the preview. End-to-end tests run there too. They reported no incidents in a few years with that setup. [HN on data as the crux](https://news.ycombinator.com/item?id=34096773) · [HN on shared preview databases](https://news.ycombinator.com/item?id=50506944) · [HN on branching databases per deploy](https://news.ycombinator.com/item?id=44665560)

Cost and sprawl are the other risks. A 2022 commenter judged previews too expensive for large systems with heavy data stores. Another team ran a nag process for environments that stayed up too long. An April 2026 commenter found previews still messy for agent-generated pull requests. Each preview needed two services, databases and Redis. [HN on preview cost at scale](https://news.ycombinator.com/item?id=34095367) · [HN on nagging stale previews](https://news.ycombinator.com/item?id=34095437) · [HN on previews for agent pull requests](https://news.ycombinator.com/item?id=47869945)

A preview environment design that holds up:

- Isolate what the change touches. Share stable dependencies such as queues and identity providers.
- Give every preview its own database branch or a fresh seeded schema. Never point a preview at production data.
- Put previews behind authentication. A public preview URL leaks unreleased features.
- Use preview-scoped credentials with no access to production secrets.
- Delete the preview when the pull request closes. Add a time limit for forgotten ones.
- Treat previews as a review tool. The production promotion still starts from the main branch build.

## Change approval boards and deploy freezes

DORA research does not support external change approval. The dora.dev capability page says approval by a change advisory board or senior manager hurts delivery performance. The research found no evidence that such approval lowers change fail rate. DORA recommends peer review during development to meet segregation of duties. It also recommends automation that detects and corrects bad changes early. [DORA on streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/)

Practitioners describe the cost directly. A May 2026 commenter at a large enterprise said code takes six to twelve months from commit to production. Writing the code was not the slow part. Approvals, change management and release scheduling were. AI-written code now piles up waiting for a release train. A May 2024 commenter described SOC 2 preparation at their company. Reviews and scheduling multiplied. Every change followed the full process however trivial. [HN on six to twelve months to production](https://news.ycombinator.com/item?id=48020925) · [HN on SOC 2 slowing delivery](https://news.ycombinator.com/item?id=40302753)

Auditors sometimes push for separation anyway. A March 2024 commenter said SOX auditors insisted developers must not push to production. A separate team held production permissions. A January 2024 commenter built a different answer on a platform team. Changes went in as pull requests to a self-service system. Merge triggered the deploy. Rules in code could approve a pull request automatically. That design kept audit satisfied without blocking developers. [HN on SOX auditors and separation](https://news.ycombinator.com/item?id=39623832) · [HN on self-service changes that satisfy audit](https://news.ycombinator.com/item?id=39056960)

The handbook's recommendation: turn the change board into a pipeline policy. Peer review on the pull request is the approval. The pipeline records who approved and which digest deployed. Production environment rules prevent self-approval. A human board then reviews only the changes the policy cannot classify. Database schema changes and network changes are typical examples.

Freezes divide practitioners the same way. A November 2024 commenter usually opposed change freezes. They still favored a freeze around major holidays after seeing outages cluster in holiday weeks. A reply argued that a freeze stops the careful small fixes. Urgent revenue features still get pushed through as exceptions. That reply advised dropping the freeze and staying calm instead. An April 2026 commenter described the flood after a freeze lifts. Many large pull requests land together. Bisecting a regression gets hard. [HN on holiday freezes](https://news.ycombinator.com/item?id=42242578) · [HN against freezes](https://news.ycombinator.com/item?id=42242669) · [HN on the post-freeze flood](https://news.ycombinator.com/item?id=47803324)

A September 2026 commenter added an incident-time cost. They worked at Salesforce during conference freezes. They wondered whether emergency change approval had slowed the response to a global outage during one. [HN on emergency approvals during a freeze](https://news.ycombinator.com/item?id=49732833)

A freeze is reasonable around predictable peaks when on-call staffing is thin. Keep these rules if you freeze:

- Freeze releases rather than the pipeline. Security patches and rollbacks must still deploy.
- Publish an exception path with a named approver. Encode it in the gate as above.
- Stagger the thaw. Cap how many changes go out on the first day after a freeze.
- Keep merging small changes behind flags during the freeze. Merging during the freeze avoids a giant batch at the end.

## Where practitioners disagree: Friday deploys

The argument splits on what a Friday deploy means for the people on call. One camp treats the rule as a symptom. A March 2024 commenter called "no Friday deploys" a temporary workaround for weak automated checks and missing feature flags. They excepted mobile apps and teams with regulatory manual QA. An August 2024 commenter said good observability, automated rollback and flags made deploys a non-event. They had not lost a weekend to a deploy in a decade. A July 2025 commenter put it bluntly. If you fear Friday deploys, you should not deploy on Monday either. [HN on Friday rules as a workaround](https://news.ycombinator.com/item?id=39629601) · [HN on deploys as a non-event](https://news.ycombinator.com/item?id=41243087) · [HN on Friday fear](https://news.ycombinator.com/item?id=44656092)

The other camp points to context. A 2023 commenter on infrastructure never shipped after 4 p.m. or on weekends. Their customers relied on many behaviors that a change could break. Another 2023 commenter called it disrespectful to push risky changes into a teammate's on-call weekend without warning. A November 2026 commenter argued from staffing. Teams that work Monday to Friday gain nothing from a Friday deploy. A truly critical system is better patched on the weekend with staff on hand. [HN on infrastructure risk](https://news.ycombinator.com/item?id=34604009) · [HN on respect for on-call](https://news.ycombinator.com/item?id=34615465) · [HN on staffing and weekends](https://news.ycombinator.com/item?id=50497713)

An August 2024 commenter offered the bridge. Separate deploys from releases. Deploys behind flags should change nothing users see. Releases belong early in the week. That timing leaves room to watch user behavior. [HN on deploys versus releases on Fridays](https://news.ycombinator.com/item?id=41230787)

| Situation | Friday deploy | Friday release |
|---|---|---|
| Flagged code, automated rollback, staffed on-call | Fine | Prefer early week |
| Infrastructure or shared platform change | Avoid late in the day | Avoid |
| Schema change without expand and contract | Avoid | Avoid |
| Security fix for an exploited flaw | Deploy now | Release now |
| Thin on-call or holiday weekend | Avoid | Avoid |

The handbook's synthesis: measure instead of arguing. Track change fail rate by weekday and by hour. If Friday afternoon changes fail more often, find out why. Then fix the cause. The fix might be a missing rollback path. It might be a review queue that only clears on Fridays.

## Failure walkthrough: staging passed and production failed

Symptom: digest `sha256:9f2c...` passed staging smoke tests and soaked for an hour. Five minutes after the production deploy, error rates rose on checkout.

1. Roll back first. The deploy script points production at the previous digest from the ledger. Errors stop within two minutes. The [Incident response and postmortems](25-incident-response-and-postmortems.md) chapter covers the roles.
2. Confirm the artifact. The ledger shows the same digest in both environments. The build is not the cause.
3. Diff the configuration. Production sets a payment provider timeout of two seconds. Staging uses the provider's sandbox with no timeout setting. The new code path reads the timeout as an integer. Production stores it as a string with a unit.
4. Find why staging missed it. Staging config omits the key entirely. The code falls back to a default there.
5. Fix the cause. Validate configuration against a schema at startup. Make the process exit on a type error before it takes traffic. Add the key to staging with the production format.
6. Close the gap. Add a pipeline check that compares config key sets across environments. Differences in values are expected. Differences in keys need an explanation.

Build once removed one suspect immediately. The remaining difference between environments was configuration. Configuration is where to look first in most staging-passed failures. Data volume and real traffic come next.

## Checklist

- Write down whether each service uses continuous delivery or continuous deployment. Name what blocks the switch.
- Build each artifact once. Deploy by digest. Keep environment values out of the build.
- Record which digest runs in which environment. Make the production gate read that record.
- Use environment protection rules for approvals. Prevent self-approval where audit needs it.
- Decide on staging with the conditions above. Isolate staging credentials from production completely.
- Give preview environments their own data, authentication and an expiry.
- Replace change board review with pipeline policy for standard changes. Keep a human path for the rest.
- If you freeze, freeze releases. Keep the pipeline open for fixes and rollbacks.
- Track change fail rate by weekday before setting a Friday rule.
- Validate configuration at startup. Compare config keys across environments in CI.
