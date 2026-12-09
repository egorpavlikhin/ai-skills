# DevOps foundations and DORA metrics

[Back to the guide](index.md)

This chapter covers what DevOps means in practice and the argument over "DevOps engineer" as a job title. It shows how to organize teams around ownership of running software. It then covers the five current DORA metrics. You will see how to measure them for one service and how they get gamed once they become targets. Every later chapter assumes a team that owns its pipeline and can see its own delivery data. Read [Branching and trunk-based development](02-branching-and-trunk-based-development.md) for the small-batch practice behind good DORA numbers. Read [Platform engineering](30-platform-engineering.md) for the team that builds shared tooling. Read [On-call](24-on-call.md) for the operational half of "you build it, you run it".

## What DevOps means in practice

DevOps started as a reaction to a specific failure. A development team built software and handed it to a separate operations team. The operations team ran it without knowing how it worked. Developers wanted to ship features fast. Operators wanted stability and uptime. Each side optimized for its own goal and blamed the other for outages and slow releases.

The practical meaning of DevOps is a set of practices that remove that handoff. The people who change the software also feel the consequences of running it. Deploys, infrastructure, tests and policy live in version control. Changes move through an automated pipeline in small batches. Failures feed back into the work of the team that caused them.

HN commenters in 2025 and 2026 still describe DevOps in those terms. A January 2026 commenter listed what DevOps is not: a tool, an excuse to cut half the staff, or an org chart. That commenter called it collaboration between two roles with opposed incentives. They put the blame for failures on management that never rewarded the team jointly for features and uptime. A January 2025 commenter gave the most concrete version. The conflict between dev and ops should be expressed in code rather than in meetings. Infrastructure, deploys, tests, builds and policy all live in repositories. Anyone can then propose a change outside their own silo with a pull request. [HN on what DevOps is not](https://news.ycombinator.com/item?id=46663150) · [HN on expressing the conflict in code](https://news.ycombinator.com/item?id=42594028)

The feedback loop is the part teams most often skip. A February 2026 commenter put it plainly. If alarms fire at night or deploys are hard, the engineering team should feel that pain. An April 2025 commenter called this a forcing function. A team that runs its own product improves its own quality and deployment. [HN on feeling the pain](https://news.ycombinator.com/item?id=46919523) · [HN on the forcing function](https://news.ycombinator.com/item?id=43661840)

Not everyone accepts the premise. A January 2025 commenter with years in both dev and ops called DevOps a flawed concept. In their view, management sets developers and operators conflicting goals. Better communication cannot fix a conflict that management creates. The reply above argued the opposite: DevOps exists to make that conflict explicit and resolvable. Both comments agree on one point. Org design and incentives decide the outcome more than tooling does. [HN on DevOps as a flawed concept](https://news.ycombinator.com/item?id=42593289)

## Where practitioners disagree: DevOps as a job title

The loudest DevOps debate is about the title. One camp says DevOps is a methodology. A team called "DevOps" that excludes developers is a renamed operations team. The other camp says a dedicated team with strong automation skills does real and valuable work. The name matters less than the work.

The methodology camp is large on HN. In January 2026 several commenters in one thread made the case. One said DevOps only works when ops people sit inside the development team and take part in its planning. They added that many companies refuse because they want separate dev and ops budgets. Another put it in one line: DevOps is a methodology, not a role. A third remembered the original meaning. Developers handled the operational side of their own software instead of throwing it over the wall for someone else's 3 a.m. page. [HN on ops inside the dev team](https://news.ycombinator.com/item?id=46663045) · [HN on methodology not role](https://news.ycombinator.com/item?id=46663011) · [HN on the original meaning](https://news.ycombinator.com/item?id=46662856)

The title skeptics also point at outcomes. A November 2026 commenter listed five infrastructure titles held over a career. They called all of them meaningless except one. They added that organizations who understood DevOps would not hire a "DevOps Engineer". Another November 2026 commenter, newer to the industry, said every DevOps team they had seen was a bottleneck that everyone accepted. A July 2025 commenter who had led several DevOps teams called the existence of a "DevOps" team a red flag. That commenter also noted the title predicts little about skills. [HN on meaningless titles](https://news.ycombinator.com/item?id=50499468) · [HN on the DevOps team bottleneck](https://news.ycombinator.com/item?id=50501034) · [HN on a team name as a red flag](https://news.ycombinator.com/item?id=44640356)

The other side has its own evidence. A July 2024 commenter at a Fortune 500 company described a DevOps team that owns platforms, processes and operations while developers own application code. The commenter admitted this is not the original vision. They still found it worked. The DevOps staff were far more skilled than the old sysadmin group. A January 2026 commenter warned against the opposite failure. A DevOps team that thinks it knows best builds tooling nobody wants. It then grows into a single point of failure with its own hiring agenda. [HN on a working central DevOps team](https://news.ycombinator.com/item?id=40888984) · [HN on a DevOps team that grows into a bottleneck](https://news.ycombinator.com/item?id=46662786)

Conditions that make each position reasonable:

- A central team with "DevOps" in the name works when it builds self-service tooling and measures itself by how fast product teams ship. It also works when the company has strict compliance needs that a central group must implement.
- The title fails when the team becomes a ticket queue that does deploys for developers. The old wall between dev and ops is then back with a new label.
- Embedding operations specialists in product teams works when the specialists keep a strong reporting line to a central infrastructure group. Without that line, sprint pressure absorbs them.

The handbook's recommendation: judge a team by the flow of work, not by its name. Ask who gets paged when a deploy breaks. Ask who can create a new service without filing a ticket. The answers tell you more than the org chart.

## Team structures that work

Four structures show up repeatedly. Each fits a different size and risk profile.

| Structure | How it works | Fits when | Watch for |
|---|---|---|---|
| Product team owns everything | The team that writes the service deploys it, runs it and carries the pager | Small companies; services on a PaaS; teams of senior generalists | Burnout from on-call; weak security baselines |
| Embedded ops specialist | An infrastructure engineer sits in a product team but reports to a central group | Mid-size companies with uneven ops skills across teams | Specialist turns into the team's deploy servant |
| Platform team plus product teams | A platform team builds self-service paths. Product teams run their own services on top | 50 or more engineers; many similar services | Platform built without user research; mandatory adoption |
| Central ops or SRE team | A separate team runs production for many services | Regulated environments; shared critical infrastructure | Throw-over-the-wall returns; developers lose feedback |

The embedded model has a known failure. A February 2026 commenter described embedded engineers who reported to a product manager and had to argue for infrastructure work every sprint. Central management kept stepping in to protect them politically. A reply from another commenter described a version that works on AWS. A central team sets guardrails across the organization: no public storage buckets, budget limits per account and security monitoring. Each product team owns its own deploys and monitoring inside those guardrails. The embedded person acts as an expert, not a gatekeeper. That commenter expected teams to learn fast once their own pages started. [HN on embedded engineers under sprint pressure](https://news.ycombinator.com/item?id=46928448) · [HN on central guardrails with team ownership](https://news.ycombinator.com/item?id=46929352)

The platform model is the current favorite at scale. A March 2026 commenter defined a real platform team. It builds an internal product whose customers are developers. Developers create environments and deploy services without tickets. The results comply with company policy by default. The same commenter drew a sharp line. Letting developers submit pull requests against raw Terraform and Kubernetes files is not a platform. That arrangement just moves the work onto developers. A July 2025 commenter described a platform that does work this way. Product teams create services from a set of opinionated Terraform modules and Helm charts. Those modules and charts form the golden path. Teams may try new approaches. Successful ones get folded back into the golden path. See [Platform engineering](30-platform-engineering.md) for the full treatment. [HN on what makes a platform team](https://news.ycombinator.com/item?id=47302371) · [HN on a golden path that product teams use](https://news.ycombinator.com/item?id=44471136)

"You build it, you run it" and a platform team are not opposites. A May 2024 commenter pushed back on an article that said the principle only works for small systems. Platform engineering should enable that ownership, not replace it. An April 2026 commenter added a nuance. A central team of operators can still exist. When that team deploys and supports applications from other teams, the arrangement is something other than DevOps, for better or worse. [HN on platforms enabling ownership](https://news.ycombinator.com/item?id=40533670) · [HN on central operators](https://news.ycombinator.com/item?id=47646384)

Team Topologies is the common vocabulary for these structures. It names stream-aligned, enabling, complicated-subsystem and platform teams. HN reception is mixed. A January 2024 commenter described a reorganization based on the book that went badly. Feature-aligned teams inherited slices of shared backend systems. On-call load became uneven. Enabling teams dictated decisions without knowing the existing system. A reply argued the book describes the old structure as a legitimate team type. Another reply said team structures and power structures are separate. Any structure can be used to take authority away from the teams that need it. [HN on a Team Topologies reorganization that failed](https://news.ycombinator.com/item?id=38909567) · [HN on team types versus power](https://news.ycombinator.com/item?id=38909730)

The handbook's recommendation: change team structure one capability at a time. Measure on-call load per team before and after. Be wary of any plan that splits ownership of one system across several teams. Each of those teams then needs expert knowledge of that system to carry its pager. Small companies on a PaaS can skip most of this. See [PaaS versus self-managed](19-paas-versus-self-managed.md).

## The DORA metrics as of December 2026

DORA is the DevOps Research and Assessment program, now run by Google Cloud. Its metrics come from a decade of survey research that links delivery performance to organizational outcomes. The metric set has changed. Many dashboards and blog posts still show the original "four keys". Check the current set on dora.dev before you build anything.

As of December 2026, dora.dev lists five software delivery performance metrics in two groups. [DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/)

Throughput:

- Change lead time. The time from a commit to version control until the change runs in production.
- Deployment frequency. The number of deployments in a period, or the time between deployments.
- Failed deployment recovery time. The time to recover from a deployment that fails and needs immediate intervention.

Instability:

- Change fail rate. The share of deployments that need immediate intervention, such as a rollback or a hotfix.
- Deployment rework rate. The share of deployments that are unplanned and happen because of a production incident.

Two changes explain the difference from older material. In 2023 DORA replaced mean time to recover (MTTR) with failed deployment recovery time. The old metric mixed recovery from bad changes with recovery from external events such as a data center outage. The new one counts only failures caused by a change. In 2024 DORA added deployment rework rate as a fifth metric. The research found that change fail rate acted as a proxy for rework. DORA's January 2026 history post groups failed deployment recovery time under throughput. Older reports grouped recovery time with stability. [A history of DORA's software delivery metrics](https://dora.dev/insights/dora-metrics-history/)

Many HN comments still use the old names. A May 2026 commenter wrote that anyone who says MTTR should know to balance it with the other three metrics. The point stands even though the name is out of date. Map MTTR in older advice to failed deployment recovery time. [HN on balancing MTTR](https://news.ycombinator.com/item?id=48156639)

The 2025 DORA report changed focus. It is titled "State of AI-assisted Software Development". The report frames AI as an amplifier of an organization's existing strengths and weaknesses. DORA's own year-in-review says AI improves throughput but often costs stability when the foundation is weak. A March 2026 HN commenter summarized the report's figures as roughly 17 percent higher individual effectiveness and roughly 9 percent more instability. That commenter's own experience matched. A February 2026 commenter drew the same lesson. Organizations with strong quality discipline gained speed from AI. Those with weak practices got more outages. [DORA 2025 report page](https://dora.dev/research/2025/dora-report/) · [DORA 2025 year in review](https://dora.dev/insights/dora-2025-year-in-review/) · [HN on the 2025 report's numbers](https://news.ycombinator.com/item?id=47296004) · [HN on AI as an amplifier](https://news.ycombinator.com/item?id=47079201)

## Worked example: measuring one service

DORA recommends measuring one application or service at a time. Blending teams or a whole organization hides context. Start with a deploy log you probably already have. Every deploy needs an id, a timestamp, the commits it contained and two flags. The first flag says whether the deploy failed and needed intervention. The second says whether the deploy was unplanned work caused by an incident.

Here is a minimal deploy log for one service over two weeks.

```json
{
  "service": "checkout",
  "window_days": 14,
  "deploys": [
    {"id": "d1", "deployed_at": "2026-11-02T10:00:00Z", "commit_times": ["2026-11-01T15:00:00Z", "2026-11-02T08:30:00Z"]},
    {"id": "d2", "deployed_at": "2026-11-03T14:00:00Z", "commit_times": ["2026-11-03T09:00:00Z"], "failed": true, "recovered_at": "2026-11-03T14:40:00Z"},
    {"id": "d3", "deployed_at": "2026-11-03T15:10:00Z", "commit_times": ["2026-11-03T14:50:00Z"], "unplanned": true},
    {"id": "d4", "deployed_at": "2026-11-06T11:00:00Z", "commit_times": ["2026-11-04T16:00:00Z", "2026-11-05T10:00:00Z"]},
    {"id": "d5", "deployed_at": "2026-11-10T09:30:00Z", "commit_times": ["2026-11-09T17:00:00Z"]},
    {"id": "d6", "deployed_at": "2026-11-12T13:00:00Z", "commit_times": ["2026-11-12T10:00:00Z"]}
  ]
}
```

This script computes all five metrics. It uses medians for time metrics. A single slow change should not dominate the picture.

```python
"""Compute DORA's five delivery metrics for one service from a deploy log."""
import json
import statistics
import sys
from datetime import datetime


def ts(value):
    return datetime.fromisoformat(value.replace("Z", "+00:00"))


def summarize(deploys, days):
    n = len(deploys)
    lead_hours = [
        (ts(d["deployed_at"]) - ts(c)).total_seconds() / 3600
        for d in deploys
        for c in d["commit_times"]
    ]
    failed = [d for d in deploys if d.get("failed")]
    recovery_hours = [
        (ts(d["recovered_at"]) - ts(d["deployed_at"])).total_seconds() / 3600
        for d in failed
        if d.get("recovered_at")
    ]
    rework = [d for d in deploys if d.get("unplanned")]
    return {
        "deploys_per_week": round(n / (days / 7), 1),
        "lead_time_p50_hours": round(statistics.median(lead_hours), 1),
        "change_fail_rate": round(len(failed) / n, 2),
        "recovery_p50_hours": round(statistics.median(recovery_hours), 1) if recovery_hours else None,
        "rework_rate": round(len(rework) / n, 2),
    }


if __name__ == "__main__":
    with open(sys.argv[1]) as f:
        log = json.load(f)
    print(json.dumps(summarize(log["deploys"], log["window_days"]), indent=2))
```

For the sample log the script reports 3.0 deploys per week and a median lead time of 10.8 hours. Change fail rate is 0.17. Median recovery time is 0.7 hours. Rework rate is 0.17.

The definitions take more effort than the code. Settle these questions with the team before you publish a number.

- What counts as a deploy? Count production deploys of the service. Do not count config pushes to staging.
- What counts as a failure? Pick a rule such as "rolled back, hotfixed or paged within 24 hours". Write the rule down.
- When does recovery end? Use the time the service met its SLO again. Do not use the time the ticket closed. See [SLOs and error budgets](23-slos-and-error-budgets.md).
- Which commit time starts lead time? Use the commit time, not the pull request open time. Then add pull request open time as a second, team-internal measure.

DORA's guide suggests starting with conversations or the DORA Quick Check before building precise integrations. A March 2026 commenter who built a DORA tool tracks the metrics per repository. Each of their four teams has its own codebase. When a number looks wrong, the team digs into the cause. Tickets may be too large. One developer may be stuck. [HN on team-level DORA tracking](https://news.ycombinator.com/item?id=47563893)

## Signals versus targets

Goodhart's law says a measure that becomes a target stops being a good measure. DORA lists this as its first pitfall. A statement like "every application must deploy several times a day by year end" invites gaming. DORA's guide also warns against one metric to rule them all, against comparing unlike applications and against competing between teams.

HN commenters have watched the cycle happen. A January 2024 commenter described the usual path. Metrics start as informal signals. Leadership then uses them to evaluate teams. Teams reshape tickets and the deploy cycle to raise the numbers while nothing real improves. An April 2024 commenter gave a simple boundary. DORA metrics are probably fine as long as they stay out of stack ranking, bonuses and bullying. [HN on how DORA metrics get gamed](https://news.ycombinator.com/item?id=39123967) · [HN on keeping DORA out of reviews](https://news.ycombinator.com/item?id=40141992)

The paired design of the metrics is the main defense. A February 2024 commenter answered an article about perverse incentives. Change fail rate exists to balance lead time and deployment frequency. Without it, a team could build a pipeline that ships buggy code very fast. A March 2026 commenter added that change fail rate is a tolerance, not a score to minimize. When changes fail too often, teams slow down and invest. When failures are rare, teams speed up. [HN on change fail rate as the balancing metric](https://news.ycombinator.com/item?id=39484461) · [HN on change fail rate as a tolerance](https://news.ycombinator.com/item?id=47266366)

Even balanced metrics can mislead. A December 2025 commenter described a company that dissolved QA because developers would "own quality". Velocity and deployment frequency rose. Cycle time fell. Dashboards were green. User experience quietly degraded. The QA team had held the institutional memory of how the product breaks. A May 2026 commenter described a related trap with recovery time. Recovery is easy to measure and manage. Teams can lower it through practice and some gaming. Time between failures depends on engineering quality that no KPI controls well. [HN on green dashboards and degraded quality](https://news.ycombinator.com/item?id=46115657) · [HN on recovery time versus failure rate](https://news.ycombinator.com/item?id=48156965)

Use these decision tests before you put a DORA number on a slide.

| Question | If yes | If no |
|---|---|---|
| Is the number for one service with a known owner? | Show it to that team first | Split it by service before showing anyone |
| Does the team choose its own target? | Use the target as a team goal | Remove the target. Show the trend only |
| Are throughput and instability shown together? | Keep the pair | Add the missing half |
| Is the number tied to pay or ranking? | Stop. The data will degrade | Proceed |
| Does a bad number trigger a conversation about constraints? | Good use | Reframe the review |

A 2022 commenter, author of a lead time article, made a point that still holds. Upper management at one company introduced the DORA targets verbatim. Engineers did not relate to the numbers. Adoption was close to zero. The commenter argued that each organization and team should set its own targets. [HN on imported targets that failed](https://news.ycombinator.com/item?id=32481130)

## Failure walkthrough: a metrics rollout that backfires

This walkthrough is the handbook's synthesis of patterns from the comments above. It is not a single sourced incident.

A 120-engineer company buys a DORA dashboard. Leadership publishes a ranking of 14 teams by deployment frequency. The goal is "elite" status for every team by the next quarter.

Week 2. Two teams split each deploy into several partial deploys of the same pull request. Their deployment frequency triples. Nothing real changed.

Week 5. The payments team sits at the bottom because each deploy needs a manual compliance check. The team skips a staging soak to raise its numbers. Its change fail rate rises. The dashboard averages that rate across all teams and hides the rise.

Week 8. A payments deploy fails. The team marks it "recovered" when the rollback finishes. Customers see failed checkouts for two more hours while a data repair runs.

Recovery steps:

1. Remove the ranking. Show each team only its own trend. DORA's guide names comparison and competition as pitfalls.
2. Fix the definitions. Recovery ends when the SLI is back within the SLO. Partial deploys of one change count as one deploy.
3. Show the pair. Every chart of deployment frequency sits next to change fail rate and rework rate for the same service.
4. Automate evidence collection for the manual compliance check. That check is the payments team's real bottleneck. See [Continuous delivery and environments](07-continuous-delivery-and-environments.md) for change approval patterns.
5. Review the trends in each team's retrospective. Do not review them in a leadership meeting.

The useful signal from the payments team was never its rank. The signal was that one manual step dominated its lead time.

## DORA in the AI era

Some commenters in 2026 argue that DORA metrics no longer fit. A March 2026 commenter wrote that traditional DORA metrics carry less signal for teams that work through coding agents. They proposed measuring the number of turns a human spends correcting an agent. A May 2026 commenter questioned that claim. Lead time and recovery time measure what the customer experiences. That kind of measure should survive a change in how code is written. [HN on DORA in agentic development](https://news.ycombinator.com/item?id=47387144) · [HN on why customer-facing metrics still hold](https://news.ycombinator.com/item?id=48324427)

The March 2026 commenter quoted earlier raised a subtler problem. Coding agents produce complete draft pull requests fast. Review and manual testing become the scarce step. Teams then have an incentive to batch changes into larger pull requests. The meaning of "a change" grows. Lead time can look stable while batch size quietly doubles. Track pull request size next to lead time if your team uses agents heavily. See [Branching and trunk-based development](02-branching-and-trunk-based-development.md). [HN on review as the new bottleneck](https://news.ycombinator.com/item?id=47266366)

The handbook's recommendation: keep the five DORA metrics as the outer measure of delivery. Add inner measures that explain them. Good inner measures are pull request size, time to first review, CI duration and the share of changes behind a feature flag. Inner measures belong to the team. Outer measures go to leadership as trends per service.

## Checklist

- Every production service has a named owning team that is paged for it.
- The owning team can deploy without filing a ticket with another team.
- Central teams set guardrails and golden paths. They do not perform routine deploys.
- You use the five current DORA metrics and the current names from dora.dev.
- Each metric has a written definition the team agreed on, including when recovery ends.
- Metrics are reported per service. Throughput and instability always appear together.
- No DORA number feeds pay, ranking or performance reviews.
- Each team sets its own targets and reviews its own trends in retrospectives.
- Teams that use coding agents also track pull request size and review latency.
- Reorganizations move one capability at a time. On-call load is measured before and after.
