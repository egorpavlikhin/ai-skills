# Alert design

[Back to the guide](index.md)

This chapter covers how to decide what wakes a person up. It explains symptom alerts and cause alerts. It covers alert fatigue and the line between pages and tickets. It covers runbooks and dashboards as the two things an alert should link to. It ends with a worked review of a real-looking alert set. Bad alerting is the fastest way to burn out an on-call rotation. Good alerting turns telemetry into a short list of decisions. Read [Observability: logs, metrics, traces and wide events](21-observability-logs-metrics-traces.md) for the signals behind the alerts. Read [SLOs and error budgets](23-slos-and-error-budgets.md) for burn-rate alerting. Read [On-call](24-on-call.md) for rotations and the human cost.

## What an alert is for

An alert is a request for a human decision. Every alert should pass three tests.

1. **Is a user or the business hurt, or about to be?** If not, the alert is information. Information belongs on a dashboard or in a report.
2. **Can the person who receives the alert do something about it now?** If not, the alert is noise for that person.
3. **Does the response need to happen faster than the next business day?** If not, the alert is a ticket.

A May 2026 commenter argued that alerting must be designed from the top down. Start with what matters to the business and which failures threaten it. Then work down to metrics and alerts. That commenter had pushed back many times on teams that read "better monitoring" as "more metrics and alerts". [HN on top-down alert design](https://news.ycombinator.com/item?id=47997511) Another commenter in the same thread made the same point with SLOs. Define business-level SLOs first. Then use error budget burn to find where alerts are needed. [HN on starting from SLOs](https://news.ycombinator.com/item?id=47999210)

A startup engineer in that thread offered an uncomfortable data point. Their best alerting source was a growth marketer who watched product funnels in the CRM. Next came Slack channels fed by partners and in-product instrumentation. The metrics stack ranked below both. [HN on business signals beating metrics](https://news.ycombinator.com/item?id=47998233) The lesson for design is plain. A drop in completed checkouts is an alert candidate. CPU on one host is usually not.

## Symptoms versus causes

A symptom alert fires on what users experience. Examples are error ratio, latency, failed logins and stuck jobs. A cause alert fires on a condition that might lead to a symptom. Examples are CPU, memory, disk, queue depth and a dead replica.

| | Symptom alerts | Cause alerts |
|---|---|---|
| Fires when | Users are affected now | Something might affect users later |
| False positives | Few, if the threshold has a duration | Many; most high CPU is harmless |
| Coverage | Catches unknown causes | Catches only causes you predicted |
| Diagnosis | Tells you that something is wrong | Tells you where to look |
| Default route | Page | Ticket or dashboard |

An October 2025 commenter put the rule simply. If CPU above 80 percent is not an error state for the application, delete the alert. That commenter weighed each alert by the severity of the bad state times the probability it is real. Marginal states need high confidence before paging. Catastrophic states can page on weaker evidence. [HN on CPU alerts and severity times probability](https://news.ycombinator.com/item?id=45649078) A reply in that thread recommended alerting on sustained error ratios per endpoint instead of CPU. Every false alarm should lead to a decision about the alert. [HN on alerting on reliability](https://news.ycombinator.com/item?id=45649428)

CPU percent is a poor cause signal even for capacity. A November 2025 author switched from CPU and load average to Linux pressure stall information (PSI). High CPU with low PSI usually means the host is just busy. High CPU with high PSI means tasks are waiting. The author noted that PSI does not replace application latency or SLO alerts. [HN on CPU versus PSI](https://news.ycombinator.com/item?id=46053905)

### When a cause alert earns a page

Cause alerts are not always wrong. A 2024 SRE described "host unreachable" pages for a fleet of critical databases. Genuine alerts arrived minutes before the application error spike. Most of the alerts were not genuine. Crashed agents, broken restart scripts and bad file-descriptor limits all produced false pages. Fixing each source of noise took a lot of effort. [HN on cause alerts that lead symptoms](https://news.ycombinator.com/item?id=41101876)

The handbook's recommendation: page on a cause only when three things hold. The cause reliably precedes user impact. The lead time is long enough to act. The false-positive rate is low enough that responders still trust the page. Track that rate. Downgrade the alert to a ticket the month it slips.

## Alert fatigue

Alert fatigue is the learned habit of ignoring alerts. It develops when most alerts need no action. A 2024 commenter called it the biggest quality-of-life issue in on-call. Repeated pages lead to normalized deviance. People start saying they ignored the same alert last time. [HN on fatigue and normalized deviance](https://news.ycombinator.com/item?id=41654011)

Fatigue is often a staffing problem that looks like a tooling problem. A 2024 engineer on a team that runs critical infrastructure said the alerts were real. The team lacked the time to root-cause them. Fixes were not prioritized after a 40 percent headcount cut. [HN on fatigue from understaffing](https://news.ycombinator.com/item?id=41095770) A tool that classifies alerts as noise does not fix that. A 2024 commenter on the same launch thread compared noise-classifying filters to retrying flaky tests until they pass. The noise becomes the new baseline. [HN on filtering noise instead of fixing it](https://news.ycombinator.com/item?id=41098517)

Two cheap practices work well.

- **Ask after every page.** A 2024 commenter described a button on every alert asking "Was this alert useful?". Alert owners received reports of the useful share. That one button greatly improved on-call happiness. [HN on the useful-alert button](https://news.ycombinator.com/item?id=41101520)
- **Run a monthly report.** An October 2025 commenter tags each page as actioned or not actionable. A script then counts firings over 30 or 90 days and the not-actionable share per alert. A recurring meeting removes or reconfigures the worst offenders. [HN on an actionable-rate report](https://news.ycombinator.com/item?id=45650229)

A May 2026 commenter rejected the idea of fatigue for their team. They send many alerts to specialized Slack channels. Only critical alerts escalate to on-call. Chronic flapping goes to dedicated "hell channels". [HN on many alerts without fatigue](https://news.ycombinator.com/item?id=48000061) This view is compatible with the rest of the chapter. Fatigue comes from interruptions, not from the number of alert rules. Unlimited non-paging alerts are fine if nobody is forced to look at them.

## Pages, tickets and silent alerts

Most mature setups use three tiers. A May 2026 commenter described them as critical, warning and suspicious. Critical pages a person and needs action at once. Warning creates a ticket to fix within days. Suspicious notifies nobody and appears on an alert dashboard to guide investigations. [HN on three alert tiers](https://news.ycombinator.com/item?id=48000075) An October 2025 commenter used the same three levels with business-hours response for the middle tier. Only user-visible failures could ring a phone at any hour. [HN on P1, P2 and P3 routing](https://news.ycombinator.com/item?id=45648668)

| Tier | Routing | Response time | Example |
|---|---|---|---|
| Page | Phone, 24x7 | Minutes | Checkout error ratio above 2% for 5 minutes |
| Ticket | Queue, business hours | Days | Disk predicted to fill within 7 days |
| Silent | Alert dashboard only | During an investigation | Pod restarted once |

Duration filters matter as much as thresholds. A January 2025 SRE wanted phase-shift detection rather than raw anomalies. One customer's bad calls in one minute are not actionable. The same error rate over ten minutes is. Alerting tools have a duration field for that reason. That SRE found anomaly detection more useful after an alert fires. [HN on durations and anomaly detection](https://news.ycombinator.com/item?id=42561059) An October 2025 commenter sketched the time budget for the Azure outage. Ten minutes of sustained signal avoids flapping. Then responders need several minutes to wake up and open the right tools. [HN on the page time budget](https://news.ycombinator.com/item?id=45765978)

Predictive alerts beat static thresholds for resources. An April 2026 commenter called a 50 percent disk warning a recipe for fatigue. Some host always sits at 57 percent for normal reasons. That commenter also warned that a fast writer can fill 10 GB of free space in 80 seconds on a standard volume. No alert can save you then. Separate mount points and quotas can. [HN on disk warnings and fast fills](https://news.ycombinator.com/item?id=47677706) A reply in that thread recommended a linear prediction of when usage crosses the limit. Set the alert by how long remediation takes. [HN on predictive disk alerts](https://news.ycombinator.com/item?id=47675919)

Friction on pages is a double-edged tool. A May 2026 commenter attaches tickets and postmortems to every top-severity alert. The friction keeps that level rare. [HN on adding friction to top alerts](https://news.ycombinator.com/item?id=47999887) A reply warned that friction becomes punishment. People then push to delete or downgrade the alert instead of fixing the cause. [HN on friction as punishment](https://news.ycombinator.com/item?id=48000291) The handbook's synthesis: attach review to the alert's quality, not to the person who received it. Review the false positive. Do not make the responder fill in forms.

## Worked alert review

Below is the starting alert set for a checkout service. Every rule pages.

```yaml
groups:
  - name: checkout-legacy
    rules:
      - alert: HighCPU
        expr: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m])) > 0.8
        labels:
          severity: page
      - alert: DiskWarning
        expr: node_filesystem_avail_bytes / node_filesystem_size_bytes < 0.5
        labels:
          severity: page
      - alert: AnyError
        expr: increase(http_requests_total{job="checkout",code=~"5.."}[1m]) > 0
        labels:
          severity: page
      - alert: PodRestarted
        expr: increase(kube_pod_container_status_restarts_total{namespace="checkout"}[10m]) > 0
        labels:
          severity: page
```

Step one is data. Export 30 days of alert history with an outcome column. The script below counts firings, the actioned share and night pages per alert.

```python
import csv, sys
from collections import defaultdict

# Columns: alert, severity, fired_at (ISO), outcome (actioned|not_actionable|duplicate)
stats = defaultdict(lambda: {"fired": 0, "actioned": 0, "night": 0})
with open(sys.argv[1], newline="") as f:
    for row in csv.DictReader(f):
        s = stats[(row["alert"], row["severity"])]
        s["fired"] += 1
        s["actioned"] += row["outcome"] == "actioned"
        hour = int(row["fired_at"][11:13])
        s["night"] += hour >= 22 or hour < 7

print(f"{'alert':28} {'sev':7} {'fired':>5} {'action%':>7} {'night':>5}  verdict")
for (name, sev), s in sorted(stats.items(), key=lambda kv: -kv[1]["fired"]):
    pct = s["actioned"] / s["fired"]
    verdict = "keep"
    if pct < 0.5:
        verdict = "fix or delete" if sev == "page" else "review"
    print(f"{name:28} {sev:7} {s['fired']:5} {pct:7.0%} {s['night']:5}  {verdict}")
```

On a synthetic month of history the report printed:

```
alert                        sev     fired action% night  verdict
AnyError                     page       63     22%    26  fix or delete
HighCPU                      page       41      7%    12  fix or delete
PodRestarted                 page       22      5%     8  fix or delete
DiskWarning                  page       18      6%     3  fix or delete
CheckoutDBReplicaLag         page        6     83%     3  keep
```

That is 150 pages in a month with 52 at night. Only the replica-lag alert behaves like a page. The review then goes rule by rule.

- **AnyError** fires on a single 5xx. A busy service always has a few. Replace the count with an error ratio. Add a minimum traffic guard so two failures out of three requests at 4 a.m. do not page.
- **HighCPU** is a cause with no user link. Delete the page. Keep CPU on the dashboard for capacity planning.
- **PodRestarted** fires on any restart. Kubernetes restarts are the self-healing working as intended. Keep a ticket for crash loops only.
- **DiskWarning** uses a static 50 percent threshold. Replace it with a prediction of time to full.

The revised set has two pages and two tickets.

```yaml
groups:
  - name: checkout-symptoms
    rules:
      - alert: CheckoutErrorRatioHigh
        expr: |
          sum(rate(http_requests_total{job="checkout",code=~"5.."}[5m]))
            / sum(rate(http_requests_total{job="checkout"}[5m])) > 0.02
          and sum(rate(http_requests_total{job="checkout"}[5m])) > 1
        for: 5m
        keep_firing_for: 10m
        labels:
          severity: page
          team: payments
        annotations:
          summary: "Checkout is failing {{ $value | humanizePercentage }} of requests"
          runbook_url: https://runbooks.example.internal/checkout/error-ratio
          dashboard: https://grafana.example.internal/d/checkout-overview
      - alert: CheckoutLatencyHigh
        expr: |
          histogram_quantile(0.99,
            sum by (le) (rate(http_request_duration_seconds_bucket{job="checkout"}[5m]))) > 2
        for: 10m
        labels:
          severity: page
          team: payments
        annotations:
          summary: "Checkout p99 latency is above 2s"
          runbook_url: https://runbooks.example.internal/checkout/latency
  - name: checkout-causes
    rules:
      - alert: DiskWillFillIn24h
        expr: predict_linear(node_filesystem_avail_bytes{mountpoint="/var/lib/app"}[6h], 24 * 3600) < 0
        for: 30m
        labels:
          severity: ticket
          team: payments
        annotations:
          summary: "{{ $labels.instance }} disk will fill within a day at the current rate"
          runbook_url: https://runbooks.example.internal/node/disk-fill
      - alert: CheckoutCrashLooping
        expr: increase(kube_pod_container_status_restarts_total{namespace="checkout"}[30m]) > 5
        labels:
          severity: ticket
          team: payments
        annotations:
          summary: "{{ $labels.pod }} restarted more than 5 times in 30 minutes"
```

Design notes on the revision:

- `for: 5m` requires the condition on every evaluation for five minutes. `keep_firing_for: 10m` stops the alert from resolving and refiring during a choppy incident.
- The `team` label drives Alertmanager routing. The `severity` label picks the receiver. Pages go to the paging tool. Tickets go to the issue tracker.
- Every page carries a runbook link and a dashboard link. A page without a runbook should fail review.
- Once the service has an SLO, replace `CheckoutErrorRatioHigh` with the burn-rate alert from [SLOs and error budgets](23-slos-and-error-budgets.md). The fixed 2 percent threshold is a stopgap.
- The `checkout-causes` group never pages. It exists for the owning team's backlog.

The handbook parsed both rule files with PyYAML. It did not run `promtool check rules`. Run that check in CI before you merge alert changes. Store the rules in the same repository as the service. A May 2026 commenter noted that alerts-as-code and dashboards-as-code are what make this scale. That commenter found few teams willing to invest in the configuration languages involved. [HN on alerts and dashboards as code](https://news.ycombinator.com/item?id=48000075)

## Routing, grouping and inhibition

The rule decides when a condition is true. The router decides who hears about it and how often. Many noisy setups have reasonable rules and a bad router.

```yaml
route:
  receiver: team-payments-tickets
  group_by: [alertname, team]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: ['severity="page"', 'team="payments"']
      receiver: team-payments-pager
      repeat_interval: 1h
    - matchers: ['severity="ticket"']
      receiver: team-payments-tickets
      repeat_interval: 24h

inhibit_rules:
  - source_matchers: ['alertname="CheckoutErrorRatioHigh"']
    target_matchers: ['alertname="CheckoutLatencyHigh"']
    equal: [team]

receivers:
  - name: team-payments-pager
    webhook_configs:
      - url: https://pager.example.internal/hooks/payments
  - name: team-payments-tickets
    webhook_configs:
      - url: https://tickets.example.internal/hooks/payments
```

This Alertmanager config does four jobs.

- **Grouping.** `group_by` folds fifty instances of one alert into one notification. Without grouping, a zone outage sends one page per host.
- **Waiting.** `group_wait` holds the first notification for 30 seconds. Related alerts that arrive in that window join the same message.
- **Repeating.** `repeat_interval` controls reminders. Pages remind hourly. Tickets remind daily.
- **Inhibition.** The inhibit rule mutes the latency page while the error-ratio page fires for the same team. One incident produces one page.

The default route sends unknown alerts to the ticket queue, not the pager. A new rule must opt in to paging with an explicit label. That default protects the rotation from a careless merge. As of the snapshot, the latest Alertmanager release is 0.35.1. Check the matcher syntax against the docs for your version. [Alertmanager releases](https://github.com/prometheus/alertmanager/releases)

Status pages are a separate audience. A November 2025 commenter explained why public status pages lag. Teams triage and validate alerts before posting. Some companies abuse that delay to hide outages. [HN on delayed status pages](https://news.ycombinator.com/item?id=45810608) A January 2026 commenter asked Cloudflare to include status page post times in its postmortem timelines. In that incident the first post came 12 minutes after impact ended. [HN on status page timing](https://news.ycombinator.com/item?id=46739384) The handbook's recommendation: let a confirmed page open a draft status update automatically. A human still approves the text. The draft removes the blank-page delay.

## Runbooks

A runbook tells the responder what the alert means and what to do first. The typical failure is described well by an April 2025 commenter. The system that breaks is one you rarely touch. Everyone who knows it is unavailable. The runbook exists but is both obsolete and wrong. [HN on stale runbooks](https://news.ycombinator.com/item?id=43766842)

Keep runbooks short and structured.

1. **What the alert means** in one sentence, including the user impact.
2. **First checks** with links to the exact dashboard panels and log queries.
3. **Safe mitigations** in order: roll back, fail over, shed load, disable a feature flag.
4. **Escalation** with names of teams, not people.
5. **Last reviewed** date and owner.

A 2024 commenter asked why a runbook that can be automated is not simply automated away. Repeated problems with known fixes are toil. The investment should go into removing them. [HN on automating runbooks away](https://news.ycombinator.com/item?id=40582615) An October 2026 SRE made the same point about AI operations tools. Alert noise calls for better alerts. A routine runbook step should become a scheduled job. A known issue should be fixed at the source. [HN on fixing causes instead of adding AI](https://news.ycombinator.com/item?id=50306701)

Practitioners also use AI assistants on alert triage. A September 2026 commenter built a triage skill with deterministic helper scripts and fixed data sources. It sizes the problem and tests a hypothesis against a second source. It then asks the human for the decision. [HN on an AI triage workflow](https://news.ycombinator.com/item?id=49762255) Treat such a tool as a runbook executor with a human gate. Keep the alert itself well designed.

Runbooks must survive the outage they describe. A September 2026 commenter recalled an outage that also took down the wiki. The wiki and production sat on the same storage system. The runbooks were unreachable. [HN on runbooks lost in the outage](https://news.ycombinator.com/item?id=49732650) Keep a copy of critical runbooks in the code repository or another system that does not share failure domains. Rehearse rare runbooks. A September 2026 commenter observed that few companies practice backup restores, rarely used runbooks or secret rotation. [HN on unpracticed runbooks](https://news.ycombinator.com/item?id=49575215) See [Tabletop exercises](33-tabletop-exercises.md) for drill formats.

## Dashboards

Dashboards serve investigation, not detection. Nobody should need to stare at one to learn about an outage. A May 2026 commenter remembered an office TV showing service health. In later jobs nobody looked at dashboards until monitors fired. [HN on dashboards versus monitors](https://news.ycombinator.com/item?id=47999866)

A good service dashboard has a fixed layout.

- **Top row:** the SLIs that pages fire on. Show request rate, error ratio and latency percentiles with the alert threshold drawn on the graph.
- **Second row:** dependencies. Database latency, cache hit ratio, downstream error rates.
- **Third row:** saturation. CPU pressure, memory, queue depth, connection pools.
- **Bottom:** deploy markers and feature-flag changes as annotations across every panel.

Place related charts in the same column. A March 2026 commenter explained that people read correlation from proximity. Shared crosshairs only help when the charts are visible together. [HN on dashboard layout and correlation](https://news.ycombinator.com/item?id=47303799)

Resist the single health number. A September 2026 commenter described a push to collapse a dashboard into one easy number. The number lost the detail experts needed. Goodhart's law applied. [HN on the single-number dashboard](https://news.ycombinator.com/item?id=49731953) Keep stable dashboards in version control. A November 2025 commenter was tired of rebuilding Grafana dashboards and alerts every year. When something breaks they have no time to relearn the UI. [HN on dashboard churn](https://news.ycombinator.com/item?id=45936607)

## Debugging walkthrough: the page that never came

Symptom: customers report checkout failures for 40 minutes. No page fired.

1. **Did the alert evaluate?** Check the rule's state history in Prometheus. A rule with a typo in a label matcher returns no data and never fires. Add an absence alert for critical series. `absent(up{job="checkout"})` catches a dead scrape target.
2. **Did the alert fire but not route?** Check Alertmanager for the alert and its matched route. A missing `team` label can send the alert to a default receiver nobody watches.
3. **Did the receiver deliver?** Check the paging tool's delivery log. Phone numbers and escalation policies drift.
4. **Is the alerting pipeline itself alive?** A 2024 commenter described an always-firing alert that pinged an external webhook. If the heartbeat stopped, a separate service paged the team that Alertmanager was down. [HN on a dead man's switch](https://news.ycombinator.com/item?id=41811110) Configure the same pattern with your paging vendor's heartbeat feature.
5. **Did the threshold match the failure?** A failure that hits 5 percent of users may sit under a 10 percent threshold for hours. Lower the threshold or move to burn-rate alerting.

Write the gap into the postmortem as an action item. See [Incident response and postmortems](25-incident-response-and-postmortems.md).

## Where practitioners disagree

- **Few alerts versus many alerts.** Keep few pages if responders must act on each one. Allow many non-paging alerts if they flow into channels that nobody must read. A May 2026 commenter compared alerts to tests. Small "unit alerts" on single hosts, "integration alerts" on whole pages and "regression alerts" for past incidents all have a place. [HN on alerts as tests](https://news.ycombinator.com/item?id=48000338)
- **SLO-first versus alert-first.** SLO burn-rate alerts suit services with steady traffic and clear user journeys. A May 2026 commenter found SLO windows of 7 or 30 days too slow for some backend services. That commenter built direct alerts first and derived SLOs from them. [HN on SLOs being too slow for some backends](https://news.ycombinator.com/item?id=47999758) Use direct symptom alerts for low-traffic or batch systems. Use burn rates where traffic is high enough for ratios to be stable.
- **Impossible-to-fix alerts.** A 2024 commenter said an alert that shows customer impact but cannot be acted on should become an SLO. [HN on turning unfixable alerts into SLOs](https://news.ycombinator.com/item?id=41097112)
- **Alerts tuned forever versus alerts deleted.** An October 2025 commenter treats alerting as a constant iterative process with periodic team review. High-priority alerts that lose signal get downgraded or rethresholded. [HN on iterative alert review](https://news.ycombinator.com/item?id=45648078) Deletion is the right call when nobody can name the decision the alert supports.

## Checklist

- Every page maps to user or business impact and to an action.
- Pages, tickets and silent alerts route to different receivers.
- Every page has a `for` duration and a minimum traffic guard.
- Resource alerts predict time to exhaustion instead of using static percentages.
- Every page links to a runbook and a dashboard.
- Runbooks live outside the systems they help recover and carry a review date.
- The team reviews actionable rates monthly and deletes or fixes the worst alerts.
- A heartbeat alert proves the alerting pipeline works.
- Alert rules live in version control and pass `promtool check rules` in CI.
