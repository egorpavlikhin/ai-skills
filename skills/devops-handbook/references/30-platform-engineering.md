# Platform engineering

[Back to the guide](index.md)

This chapter covers platform teams and the internal developer platforms (IDPs) they build. It covers the Team Topologies view of platforms and the idea of running a platform as a product. It covers golden paths, with a worked template that you can adapt. It also covers Backstage and the criticism it attracts. The chapter ends with the conditions under which a platform team is premature. Practitioners on HN are split on platform teams. Some report real gains. Others describe gatekeepers who invent work. Both groups describe the same mechanisms. The useful question is which conditions produce which outcome. Read [DevOps foundations and DORA](01-devops-foundations-and-dora.md) for the team models behind this chapter. Read [CI pipeline design](03-ci-pipeline-design.md) and [When not to use Kubernetes](18-when-not-to-use-kubernetes.md) for the parts a platform usually wraps.

## What a platform team is for

A platform team builds shared capabilities that other teams consume through self-service. Typical capabilities are a deploy path, CI templates, databases, secrets, observability and environments. The product teams still own their services. The platform removes the work that every team would otherwise repeat.

A March 2026 thread showed the most common objection. One commenter saw the platform team as the old ops team with a new name. Others disagreed. One reply said the success criteria differ entirely. Another described a true platform as a product for developers. In that view developers create environments and deploy services without opening tickets. The ops team becomes one more customer. [HN on platform teams as rebranded ops](https://news.ycombinator.com/item?id=47295659) · [HN on different success criteria](https://news.ycombinator.com/item?id=47296751) · [HN on a platform as a product for developers](https://news.ycombinator.com/item?id=47302371)

The distinction matters because the two models fail differently. An ops team fails by becoming a queue. A platform team fails by building something nobody asked for. A 2024 commenter noted that "you build it, you run it" and platform engineering are not opposites. A good platform is what makes running your own service affordable. [HN on platforms enabling you build it, you run it](https://news.ycombinator.com/item?id=40533670)

The research is mixed in a useful way. The 2024 DORA report found that internal developer platforms raise individual productivity, team performance and organizational performance. The same report found that platforms can lower throughput and change stability. DORA advised a careful rollout focused on developer independence. Treat a platform as an intervention that you measure, not as a default. [DORA 2024 report](https://dora.dev/research/2024/dora-report/)

## The Team Topologies view

Team Topologies names four team types. Stream-aligned teams own a flow of business work. Enabling teams coach other teams through obstacles. Complicated-subsystem teams own deep specialist components. Platform teams provide services that let stream-aligned teams deliver with less effort. The book also names three interaction modes: collaboration, X-as-a-Service and facilitation. A platform should mostly run in X-as-a-Service mode. Teams consume it with little conversation. [Team Topologies key concepts](https://teamtopologies.com/key-concepts)

Two ideas from the book do most of the work. The first is cognitive load. A team can only hold so much in its head. A platform earns its cost by taking load off product teams. A 2024 commenter at a company of about 400 engineers described Kubernetes bugs that reached their team in single digits per year. They credited the platform team that owned the deploy ecosystem. The second idea is the thinnest viable platform. Build the smallest platform that speeds teams up. Sometimes that is a wiki page and a few templates. [HN on a platform team absorbing Kubernetes load](https://news.ycombinator.com/item?id=39283957)

The model draws criticism when it is applied as a reorganization. A 2024 commenter described a high-performing group that was reshuffled by the book's recommendations. Teams ended up with huge areas of responsibility. Three teams each owned slices of Kafka. Each had to learn all of it to cover on-call. Senior engineers were told to stop meeting across teams. A reply blamed the mandate rather than the book. [HN on a bad Team Topologies rollout](https://news.ycombinator.com/item?id=38909567) · [HN on the mandate behind it](https://news.ycombinator.com/item?id=38909730)

Readers also confuse platform teams with enabling teams. A 2024 commenter drew the line clearly. Enabling teams work closely with other teams to transfer skills. Platform teams build internal services that others use without talking to them. [HN on enabling versus platform teams](https://news.ycombinator.com/item?id=38908973)

## Platform as a product

"Platform as a product" means the platform has users, a roadmap driven by their problems and a way to lose them. The last part is the hard one. Internal users are often captive. A September 2026 commenter argued that this captivity breeds dysfunction. Their fix: act as if the teams you serve could leave. A platform lead replied with two caveats. Their own team did not use the platform day to day. The team lost empathy for small papercuts as a result. Their product managers also invented capabilities nobody asked for while a backlog of real requests waited. [HN on acting as if teams could leave](https://news.ycombinator.com/item?id=49898093) · [HN on product managers inventing capabilities](https://news.ycombinator.com/item?id=49909162)

The same thread offered a rule for scope. Building a platform for one project is a one-off. Two projects may be coincidence. Three projects show a pattern. They also show how generic the platform needs to be. [HN on the rule of three for platforms](https://news.ycombinator.com/item?id=49911109)

Research methods transfer from external products. An October 2026 commenter recommended friction logs. Watch an internal customer use your tool and write down every stumble. The practice drives adoption and improves the tool at once. [HN on friction logs for platform teams](https://news.ycombinator.com/item?id=50043327)

The gatekeeper failure is the one product teams remember. A 2025 commenter described platform teams that refuse anything off their ideal vision. That vision is never ready for six to twelve months. A platform owner replied that their team is judged on getting things done. They help teams ship now in a shape that can align with the long-term design later. Another commenter had only ever met the two extremes. One kind of team helps with sensible trade-offs. The other demands a 50-item checklist and months of meetings. [HN on platform teams as gatekeepers](https://news.ycombinator.com/item?id=43343092) · [HN on a platform owner's counterpoint](https://news.ycombinator.com/item?id=43343682) · [HN on the two kinds of platform team](https://news.ycombinator.com/item?id=43748237)

### Measuring a platform

An April 2026 article priced a platform team of eight serving 100 engineers. The platform had to save each user about three hours a week to break even. Commenters attacked the model from two sides. One questioned whether saved hours turn into useful work at all. Another said the model ignored reliability. A platform that prevents one outage a month may pay for itself on that alone. [HN on the break-even model](https://news.ycombinator.com/item?id=47755080) · [HN on whether saved hours are real](https://news.ycombinator.com/item?id=47749118) · [HN on reliability as platform value](https://news.ycombinator.com/item?id=47750701)

The handbook's recommendation: track a small set of numbers per capability.

| Measure | What it tells you | Watch out for |
|---|---|---|
| Voluntary adoption among new services | Whether the path is actually easier | Mandates make this meaningless |
| Time from idea to first production deploy | Onboarding friction | Measure the median and the slowest decile |
| Tickets to the platform team per deploy | How self-service it really is | A falling count can mean users gave up |
| DORA metrics for teams on and off the path | Delivery effect | Compare like with like |
| Incidents caused by platform changes | Blast radius of the platform itself | A platform outage hits every team |

See [DevOps foundations and DORA](01-devops-foundations-and-dora.md) for the DORA measures. See [SLOs and error budgets](23-slos-and-error-budgets.md) for giving the platform its own SLOs.

### The platform is production for its users

A platform outage stops every team at once. A September 2026 commenter described a core platform team's new authorization system. It ran on three EKS clusters that all failed if the main one failed. The platform team planned to try it first on the commenter's small team. Their reasoning was that a failure there would hurt fewer people. The commenter asked for a buffet of optional pieces instead of one tower. They later left the job, largely over this mandate. [HN on being a platform's test subject](https://news.ycombinator.com/item?id=49906347)

A reply in the same thread stated the rule from the consumer's side. A product team's beta environment should call the platform's production, never the platform's beta. Platform outages break product testing. That delay reaches product deadlines. Breaking changes to a platform need the same planning as any production release. The commenter added a documentation test. If your internal design system is documented half as well as Bootstrap, teams will pick Bootstrap. [HN on platform changes as production changes](https://news.ycombinator.com/item?id=49911006)

The handbook's recommendation: give each platform capability an SLO, an on-call rotation and a changelog. Roll out platform changes with canaries across a few consumer teams first. Pick volunteers who agree to go first. Do not pick the team that complains least. See [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) and [On-call](24-on-call.md).

## Golden paths

A golden path is the supported way to build a common kind of thing. A 2025 commenter pointed to Charity Majors' 2018 recipe. A small council of senior engineers picks default components. The organization promises full support for that set: upgrades, security fixes, backups, monitoring and deploy tooling. Teams may leave the path. They then own what they chose. [HN on Charity Majors' golden path](https://news.ycombinator.com/item?id=44581968)

Two failure modes followed in the same thread. One commenter warned against a path that nobody wants to walk. The path needs early user input. Paving every "desire line" fails in the other direction. Another commenter described decay. After a year or two executives asked why the path cost so much. Support was cut until the path itself punished its users. Their example was a UX framework frozen on Angular from 2016. [HN on paths nobody wants](https://news.ycombinator.com/item?id=44583963) · [HN on golden paths that rot](https://news.ycombinator.com/item?id=44584317)

Narrow paths are a feature. An April 2026 commenter explained why a small service still lands on Kubernetes at work. The platform team can support one or two deploy models. Leaving the path means owning service accounts, secret paths, firewalls, pipelines and registries yourself. [HN on why teams accept one deploy model](https://news.ycombinator.com/item?id=47874455)

Guardrails are part of the path. They must explain themselves. A November 2026 commenter described a required check for signed commits. On a fork the check waited for maintainer approval and told the author nothing. A pull request sat for six days. The fix was a comment listing the bad commits, the reason and two commands to fix them. Their summary: a silent guardrail is as bad as a path nobody can find. A former Cloudflare Postgres platform lead made a related point in September 2026. Their team published migration guidance and CI checks for 170 teams. Most developers just wanted a yes or no answer on whether a migration was safe. [HN on guardrails that fail silently](https://news.ycombinator.com/item?id=50496748) · [HN on a safe or not safe answer for migrations](https://news.ycombinator.com/item?id=49854800)

## Worked design: an HTTP service golden path

Here is a worked golden path for the most common case: a containerized HTTP service. This is the handbook's synthesis, not a sourced design. Adapt the runtime to yours. The same shape works for Kubernetes, ECS or plain VMs.

### The contract

Write down who owns what before you write a template.

| The platform team owns | The service team owns |
|---|---|
| The shared CI workflow, pinned by major version | Application code and tests |
| Base images and their patching | Choosing when to adopt a new path version |
| Deploy mechanics, rollback and canary tooling | SLO targets and alert routing |
| Default dashboards and SLO alert rules | The runbook content |
| Database provisioning and backups by data tier | Schema and migrations |
| Support for the current and previous path versions | Anything they add outside the path |

The data tier links this chapter to [Disaster recovery and backups](27-disaster-recovery-and-backups.md). A tier 0 service gets point-in-time recovery and weekly restore drills without asking.

### The template

The template creates a repository from a skeleton and registers it in the catalog. The example uses the Backstage scaffolder format. The same idea works with Cookiecutter or a plain script.

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: http-service
  title: HTTP service (golden path v3)
  description: Container service with CI, deploy, SLO alerts and a runbook stub.
  tags: [golden-path, http]
spec:
  owner: group:platform
  type: service
  parameters:
    - title: Service
      required: [name, owner, tier]
      properties:
        name:
          type: string
          pattern: '^[a-z][a-z0-9-]{2,30}$'
        owner:
          type: string
          ui:field: OwnerPicker
          ui:options:
            catalogFilter: { kind: Group }
        tier:
          type: string
          enum: ['0', '1', '2', '3']
          description: Data tier from the backup policy. Drives backups and alerts.
        database:
          type: string
          enum: [none, postgres]
          default: none
  steps:
    - id: fetch
      name: Render skeleton
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}
          owner: ${{ parameters.owner }}
          tier: ${{ parameters.tier }}
          database: ${{ parameters.database }}
          pathVersion: 3
    - id: publish
      name: Create repository
      action: publish:github
      input:
        repoUrl: github.com?owner=example-org&repo=${{ parameters.name }}
        defaultBranch: main
    - id: register
      name: Add to catalog
      action: catalog:register
      input:
        repoContentsUrl: ${{ steps['publish'].output.repoContentsUrl }}
        catalogInfoPath: /catalog-info.yaml
  output:
    links:
      - title: Repository
        url: ${{ steps['publish'].output.remoteUrl }}
```

The skeleton's catalog entry records the owner, the tier and the path version. The version annotation is what makes later upgrades possible.

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: ${{ values.name }}
  annotations:
    example.com/golden-path: http-service@${{ values.pathVersion }}
    example.com/data-tier: "${{ values.tier }}"
    example.com/runbook: docs/runbook.md
    backstage.io/techdocs-ref: dir:.
spec:
  type: service
  lifecycle: production
  owner: ${{ values.owner }}
```

The most important design choice is in the CI file. The skeleton does not copy build logic into each repository. It calls one reusable workflow owned by the platform team and pinned by major version.

```yaml
name: service
on:
  push:
    branches: [main]
  pull_request:
jobs:
  golden-path:
    uses: example-org/platform-workflows/.github/workflows/http-service.yaml@v3
    with:
      service: ${{ values.name }}
      tier: "${{ values.tier }}"
    secrets: inherit
```

A template runs once. Files it copies drift from that day on. Logic it references keeps improving. Put build, scan, deploy and rollback behind the reference. Copy only what the team must own. One trap: GitHub Actions expressions use the same `${{ }}` syntax as the scaffolder. List such files under `copyWithoutTemplating` in the fetch step, or escape the expressions.

### Keeping services on the path

The decay story above happens when nobody can see who is on which version. A small conformance check closes that gap. Run it in the shared workflow and nightly across all repositories. Publish the results as a scorecard.

```python
#!/usr/bin/env python3
"""Score a repository against the http-service golden path. usage: path_check.py <repo-dir>"""
import re, sys
from pathlib import Path
import yaml

CURRENT = 3          # newest golden path major version
SUPPORTED = {2, 3}   # N and N-1 get platform support
WORKFLOW = "example-org/platform-workflows/.github/workflows/http-service.yaml@v"

def check(repo):
    fails, warns = [], []
    info = yaml.safe_load((repo / "catalog-info.yaml").read_text())
    meta, spec = info.get("metadata", {}), info.get("spec", {})
    ann = meta.get("annotations", {})
    if not str(spec.get("owner", "")).startswith("group:"):
        fails.append("spec.owner must be a team (group:...), not a person or blank")
    m = re.fullmatch(r"http-service@(\d+)", ann.get("example.com/golden-path", ""))
    if not m:
        fails.append("not on the golden path: no example.com/golden-path annotation")
    elif int(m.group(1)) not in SUPPORTED:
        fails.append(f"golden path v{m.group(1)} is out of support (supported: {sorted(SUPPORTED)})")
    elif int(m.group(1)) < CURRENT:
        warns.append(f"golden path v{m.group(1)} works but v{CURRENT} is current")
    runbook = repo / ann.get("example.com/runbook", "docs/runbook.md")
    if not runbook.exists():
        fails.append(f"runbook missing at {runbook.relative_to(repo)}")
    majors = set()
    for wf in (repo / ".github" / "workflows").glob("*.y*ml"):
        for job in (yaml.safe_load(wf.read_text()) or {}).get("jobs", {}).values():
            uses = str(job.get("uses", ""))
            if uses.startswith(WORKFLOW):
                majors.add(int(uses[len(WORKFLOW):]))
    if not majors:
        fails.append("CI does not call the platform workflow")
    elif not majors <= SUPPORTED:
        fails.append(f"CI pins unsupported workflow versions {sorted(majors - SUPPORTED)}")
    return fails, warns

if __name__ == "__main__":
    fails, warns = check(Path(sys.argv[1]))
    for w in warns:
        print("WARN:", w)
    for f in fails:
        print("FAIL:", f)
    print("on the golden path" if not fails else "off the golden path")
    sys.exit(1 if fails else 0)
```

The checker was run against three rendered repositories. A fresh v3 service passed. A v2 service passed with a warning. A repository owned by a person, on v1 and missing its runbook, failed four checks.

The upgrade policy completes the design. Support the current and the previous major version. Announce each new major with a migration guide and a date. Open upgrade pull requests across repositories with automation. The decay story in the golden path thread is a funding problem. A support window written into the contract makes the cost visible before an executive asks.

## Backstage and its critics

Backstage is the best-known open source framework for developer portals. Spotify created it. It is now a CNCF incubation project. Its core is a software catalog, software templates and TechDocs for docs stored as code. As of the snapshot the docs list v1.57.0 as stable. The new frontend system is stable as of version 1.0 of its core packages. [Backstage overview](https://backstage.io/docs/overview/what-is-backstage) · [Backstage frontend system](https://backstage.io/docs/frontend-system/)

The criticism on HN is consistent. In 2024 one commenter disputed the claim of a plugin architecture. Installing a plugin meant editing the source of your own deployment in several places. Others said that made upgrades of the core and plugins laborious. A commenter who piloted Backstage and aborted said it needs a dedicated Backstage team. An ops team that touches it now and then is not enough. Another asked who the customer is. Small companies do fine with the cloud console. Big companies already have portals they cannot retire. [HN on plugins that require source edits](https://news.ycombinator.com/item?id=40259325) · [HN on upgrade labor](https://news.ycombinator.com/item?id=40260286) · [HN on needing a Backstage team](https://news.ycombinator.com/item?id=40259231) · [HN on who Backstage is for](https://news.ycombinator.com/item?id=40258640)

Success stories exist. A commenter at a 50,000 person company adopted Backstage in 2020. They moved almost all developer portals into it. Most teams now share one catalog of owners and dependencies. Their concern was Spotify selling a commercial version. In 2025 another commenter described the opposite outcome. The lead developer left. The portal was 20 percent populated and the rest of the company did not know it existed. [HN on a large company's success](https://news.ycombinator.com/item?id=40259643) · [HN on a portal nobody adopted](https://news.ycombinator.com/item?id=44575848)

Stale ownership data is the slow failure. A 2025 commenter suggested tying ownership to the identity groups that already grant access. If the group that can deploy the service is the owner, the data stays current. [HN on deriving ownership from access groups](https://news.ycombinator.com/item?id=44577410)

AI agents have made the catalog more valuable and the portal less central. A February 2026 commenter argued that Spotify's AI fleet changes depend on Backstage data about ownership, builds and dependencies. The November 2026 commenter quoted earlier went the other way on the portal. Agents found tools through an `AGENTS.md` file and skills in each repo. That took an afternoon. [HN on the catalog under Spotify's AI changes](https://news.ycombinator.com/item?id=46994364) · [HN on agents skipping the portal](https://news.ycombinator.com/item?id=50496748)

The handbook's recommendation: build the catalog before the portal. A `catalog-info.yaml` in every repository and a nightly job that checks it give you most of the value. Adopt Backstage when the catalog has real users and someone can own the deployment full time. Buy a hosted portal when nobody can.

## When a platform team is premature

A platform team costs several engineers. It pays off only when it removes repeated work from many teams. A January 2025 commenter said you need hundreds of product engineers before a platform team adds velocity. A reply said a small company's "platform team" is really a product team working on infrastructure. Another commenter described how platforms grow in startups. Service templates become a custom DSL. Then an audit forces strict permissions. The platform becomes inconvenient overnight. [HN on needing hundreds of engineers](https://news.ycombinator.com/item?id=42632392) · [HN on small platform teams as product teams](https://news.ycombinator.com/item?id=42632505) · [HN on how startup platforms grow](https://news.ycombinator.com/item?id=42636106)

A 2025 commenter described what worked at every effective company they knew. A slim platform team made company-specific deploy templates. Individual teams created and owned their own infrastructure. [HN on slim platform teams](https://news.ycombinator.com/item?id=45754725)

The handbook's synthesis, not a sourced claim:

| Signal | Premature | Worth a team |
|---|---|---|
| Product engineers | Fewer than about 50 | Several hundred |
| Teams solving the same problem | One or two | Three or more, as the rule of three says |
| Deploy models in use | One, owned by its users | Many, each half maintained |
| Who would staff it | Your only infrastructure people, taken from product work | People with product empathy and capacity |
| What it would build | A portal | Removal of a measured, repeated chore |

Below the threshold, use the thin version. Keep a shared CI workflow, a service template and a written golden path. Name one person in an enabling role who helps teams adopt them. Revisit when three teams hit the same wall.

## Where practitioners disagree

**Central team or inner source.** A 2023 commenter fought against new platform teams in their organization. Two business divisions needed different features from one team at once. A senior VP had to arbitrate a small software decision. Their alternative is inner source. Product teams add features to a shared platform under light architectural review. Inner source suits organizations with strong engineers in every team. A central team suits deep specialist areas such as databases or networking. [HN on inner source instead of platform teams](https://news.ycombinator.com/item?id=36903844)

**Mandatory or optional.** A 2023 commenter argued that a mandated platform loses its main feedback signal, the adoption rate. Without that signal nothing ever gets retired. The other side holds that security and compliance need some guarantees. The handbook's synthesis: mandate the guardrails such as identity, secrets and audit logs. Keep the paths optional. Measure voluntary adoption. [HN on optionality as feedback](https://news.ycombinator.com/item?id=36904441)

**Will platform teams last.** A 2024 commenter predicted that platform engineering will fade as clouds become easier. Nobody needs a compiler engineer to set quotas before they compile. The counterpoint is the company-specific glue. That includes your identity, your compliance rules and your data tiers. No vendor ships those. A thin team will likely persist even if the thick ones shrink. [HN on platform engineering fading](https://news.ycombinator.com/item?id=40533568)

## Failure walkthrough: the platform nobody uses

A team of six spends a year building a portal and a Kubernetes abstraction. Launch day brings three adopters. Six months later most new services still deploy the old way. Leadership asks whether to disband the team. This is the handbook's synthesis of the HN failure stories above.

1. **Find the real users.** Interview the three adopters and five teams who did not adopt. Run friction logs with two of them.
2. **Find the repeated chore.** Count tickets and chat questions by topic for a quarter. The top item is usually environment setup, secrets or deploy permissions. It is rarely the portal.
3. **Shrink to one path.** Freeze new features. Pick one golden path that removes the top chore for three teams. Ship it in weeks.
4. **Make guardrails talk.** Every failing check must say what failed and how to fix it.
5. **Publish a scorecard.** Show path version, owner and runbook status for each service. Publish your own SLOs too.
6. **Decide with data.** After two quarters compare voluntary adoption and lead time for teams on and off the path. Disband or merge the team if the path is not winning.

## Checklist

- The platform has named users, a published roadmap and its own SLOs.
- At least three teams share the problem each capability solves.
- Each golden path has a written contract of who owns what.
- Templates reference shared, versioned logic instead of copying it.
- Every service records its owner team, data tier and path version.
- A conformance check runs nightly and its failures explain the fix.
- The current and previous path versions are supported with an end date.
- Guardrails are mandatory. Paths are optional. Adoption is measured.
- Platform changes roll out with the same canary and rollback care as product changes.
- Below a few hundred engineers, a thin platform is the default.
