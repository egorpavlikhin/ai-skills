# SLOs and error budgets

[Back to the guide](index.md)

This chapter covers service level indicators (SLIs), service level objectives (SLOs), service level agreements (SLAs) and error budgets. It works through the math of burn-rate alerts with multiple windows. It includes a small runnable calculator and Prometheus rules. It ends with an error budget policy and the conditions under which SLOs do more harm than good. SLOs turn "is the service reliable enough?" into a number both product and engineering can argue about. Read [Alert design](22-alert-design.md) for how burn-rate alerts fit into paging. Read [Observability: logs, metrics, traces and wide events](21-observability-logs-metrics-traces.md) for the metrics behind SLIs. Read [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) for the release controls an error budget policy triggers.

## The vocabulary

| Term | What it is | Who owns it | Example |
|---|---|---|---|
| SLI | A measurement of user experience, usually a ratio of good events to all events | Engineering | Share of checkout requests that return non-5xx within 1 second |
| SLO | A target for an SLI over a window | Engineering and product together | 99.9% of checkout requests are good over 30 days |
| Error budget | The allowed share of bad events: one minus the SLO | The team that runs the service | 0.1% of requests, about 43 minutes of full outage per 30 days |
| Burn rate | How fast the budget is being spent relative to plan | Measured, not owned | A burn rate of 2 spends a 30-day budget in 15 days |
| SLA | A contract with consequences, usually service credits | Legal and sales | Below 99.5% monthly uptime the customer gets a 10% credit |

The SLO should be stricter than the SLA. The gap gives the team time to react before money changes hands.

## Choosing SLIs

A good SLI measures what users feel. It is a ratio of good events to valid events. Count requests, not minutes. A September 2026 commenter noted that large systems track weighted uptime internally. They count successful requests over total requests rather than wall-clock uptime. Those numbers rarely appear in public because they reveal the customer base. [HN on request-weighted uptime](https://news.ycombinator.com/item?id=49729731)

Time-based uptime hides the shape of an outage. In the same September 2026 thread a commenter pointed out that 12 hours of downtime can be one 12-hour block. It can also be 144 separate five-minute blips. Users experience those very differently. [HN on outage shape](https://news.ycombinator.com/item?id=49729353) Another commenter noted that timing matters too. An hour down during Black Friday costs far more than an hour at 3 a.m. on a Sunday. [HN on when downtime happens](https://news.ycombinator.com/item?id=49729759) Request-based SLIs handle both points without extra work. A busy hour contains more requests and weighs more.

Pick SLIs per user journey, not per server.

- **Availability:** good = responses that are not 5xx, plus timeouts counted as bad. Exclude 4xx caused by the client.
- **Latency:** good = responses faster than a threshold. A latency SLI is a ratio, not a percentile. "99% of requests under 300 ms" is easier to budget than "p99 under 300 ms".
- **Freshness:** good = reads that see data younger than a threshold. Use this for pipelines and replicas.
- **Correctness:** good = outputs that pass a check. Use this for billing and data pipelines.

Latency targets should reflect what users notice. A January 2025 commenter described an SLO where 99.999% of a class of requests had to finish under one second. A short slowdown during a database migration could count as an outage under that SLO. Looser SLOs on other systems would have ignored the same slowdown. [HN on SLOs that match users](https://news.ycombinator.com/item?id=42872034) An April 2025 commenter kept explicit targets in mind for a Django app. Home page under 2 seconds at P95 is one example. Reports under 10 seconds at P99 is another. [HN on concrete latency targets](https://news.ycombinator.com/item?id=43827651)

A December 2025 submission argued for business SLOs. A rideshare app can respond fast while no drivers are nearby. The proposed SLO counted rider requests that had at least three cars close by. [HN on business SLOs](https://news.ycombinator.com/item?id=46365209) Business SLIs catch failures that technical SLIs miss. They also depend on factors the engineering team does not control. Use them as a second layer above technical SLOs.

## Choosing the target

Each extra nine cuts the budget by a factor of ten. The table shows the full-outage equivalent for common targets.

| SLO | Budget per 30 days | Budget per 90 days |
|---|---|---|
| 99% | 7.2 hours | 21.6 hours |
| 99.5% | 3.6 hours | 10.8 hours |
| 99.9% | 43.2 minutes | 2.16 hours |
| 99.95% | 21.6 minutes | 64.8 minutes |
| 99.99% | 4.32 minutes | 12.96 minutes |
| 99.999% | 25.9 seconds | 77.8 seconds |

Do not aim for 100%. A June 2026 commenter quoted the Google SRE book's reasoning during a GitHub outage. Users cannot tell 99.99% from 99.999% when their phone or network is less reliable than either. [HN on the case against 100 percent](https://news.ycombinator.com/item?id=48442734) A 2024 commenter called error budgets one of the two gifts of the SRE book. Before them ops teams were held to 100% uptime for things they could not control. [HN on what error budgets changed](https://news.ycombinator.com/item?id=41444206)

There is a reasoned exception. A 2024 commenter in the thread on how the JSR package registry was built described a 100% uptime objective for one hot path. The team accepted that goal by removing everything that needs scheduled maintenance from that path. No code the team wrote ran in it. [HN on a deliberate 100 percent target](https://news.ycombinator.com/item?id=40014566) A 100% objective is honest only when the design removes your own failure modes from the path.

Lower targets are fine for internal tools and home labs. A 2025 commenter noted that 90% still allows about 72 hours of downtime a month. [HN on how big a 90 percent budget is](https://news.ycombinator.com/item?id=43676215) An April 2026 commenter argued that cloud vendors persuade teams that every web app needs six nines. Most apps run fine on a single VM. [HN on inflated availability goals](https://news.ycombinator.com/item?id=47873365) The handbook's recommendation: set the first SLO slightly below the reliability you achieved over the last quarter. Tighten it only when users or revenue show they need more.

## Where to measure and how dependencies add up

Measure the SLI as close to the user as you can afford. Each layer sees a different truth.

- **Application metrics** miss requests that never reached the process. A crashed pod or a full connection queue looks like silence, not errors.
- **Load balancer logs** catch those failures. They cover most server-side SLIs well.
- **Synthetic probes** run from outside the network. They catch DNS, certificate and routing failures. They sample only a few paths.
- **Real user monitoring** in the browser or app sees everything users see. It is also noisy. Client networks fail for reasons you do not control.

The handbook's recommendation: compute availability SLIs from load balancer data. Add a probe-based SLI for the login and checkout journeys. Watch client-side data for regressions without putting it in the SLO.

Dependencies cap what an SLO can promise. Hard dependencies multiply. A service that calls three hard dependencies at 99.95% each cannot exceed about 99.85% on its own. That is 0.9995 cubed before the service adds any failures of its own. Soft dependencies with fallbacks do not multiply in the same way. A cache miss that falls back to the database costs latency, not availability.

Use that arithmetic in both directions. Before you promise 99.99% to customers, list every hard dependency and its published or measured availability. If the product of those numbers falls short, the options are clear. Add a fallback. Add redundancy across providers. Or lower the promise. A 2024 commenter suspected that few engineers would say outright that 100% is the wrong availability target. Most still understand that each higher target costs more. [HN on the rising cost of higher targets](https://news.ycombinator.com/item?id=38907547)

## SLAs and why credits rarely matter

An SLA is a contract. It usually pays out service credits. A 2024 commenter during a Fly.io outage explained that a 99.99% SLA means you get billing credits after downtime. It does not mean you get 99.99% availability. A follow-up found that Fly.io's SLA required the customer to report the failure to receive credits. [HN on what an SLA promises](https://news.ycombinator.com/item?id=42242449) · [HN on claiming SLA credits](https://news.ycombinator.com/item?id=42266087) An October 2025 commenter dismissed SLAs as worthless to customers who do not care about refunds. [HN on SLAs as refunds](https://news.ycombinator.com/item?id=45756754)

Inbound SLAs can be absurd. A September 2026 commenter described a customer contract that required six nines over a three-to-six-month window. A breach meant refunding a contract worth more than 1.5 million dollars. That target allows only a few seconds of downtime. [HN on a six-nines contract](https://news.ycombinator.com/item?id=49729254) Before you sign, compute the budget in seconds. Compare it with the availability of every dependency in the path. A service cannot beat the product of its hard dependencies' availability.

## Error budgets and burn rate: the math

Take a 99.9% SLO over 30 days. The error budget is 0.1% of requests. At steady traffic the budget equals 43.2 minutes of total outage.

Burn rate is the observed error ratio divided by the budget ratio.

```
burn_rate = error_ratio / (1 - SLO)
```

At a 0.1% error ratio the burn rate is 1. The budget runs out exactly at the end of the period. At a 1.44% error ratio the burn rate is 14.4. The budget runs out in 30 days divided by 14.4. That is 50 hours.

The share of budget spent in a window is the burn rate times the window divided by the period.

```
budget_spent = burn_rate * window / period
```

Turn this around to choose alert thresholds. Decide how much budget may burn before someone is paged. Then solve for the burn rate.

| Budget spent | Long window | Burn rate | Short window | Action |
|---|---|---|---|---|
| 2% | 1 hour | 0.02 × 720 / 1 = 14.4 | 5 minutes | Page |
| 5% | 6 hours | 0.05 × 720 / 6 = 6 | 30 minutes | Page |
| 10% | 3 days | 0.10 × 30 / 3 = 1 | 6 hours | Ticket |

These are the values the Google SRE workbook recommends. The number 720 is the count of hours in 30 days. [Google SRE workbook chapter on alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

### Why two windows per rule

A long window alone is slow to reset. A one-hour window still shows a high average 50 minutes after the incident ends. The alert keeps firing after the fix. The workbook adds a short window at one twelfth of the long window. Both windows must exceed the threshold. The short window drops below the threshold minutes after recovery. The alert then resolves promptly.

### Why several rules

One threshold cannot be both fast and quiet. A burn rate of 14.4 catches a full outage in under a minute. It misses a slow leak that burns at 6 for hours. A burn rate of 1 catches the slow leak but would page on every small blip. Several rules split the work. Fast burns page. Slow burns open a ticket.

### Detection time

For a full outage at 99.9% the error ratio is 100%. The burn rate is 1,000. The one-hour average crosses 1.44% after 1.44% of an hour. That is about 52 seconds. For a burn rate of 7 the six-hour rule needs the six-hour average above 6. That takes 6 / 7 of six hours, about 5.1 hours. By then about 5% of the budget is gone. The slow page is intentionally slow. The lost budget is small enough to fix during the working day.

## A runnable burn-rate calculator

The script below takes one row per minute with total and failed request counts. It applies the three rules and prints when each starts firing. It also prints the share of budget spent.

```python
"""Burn-rate calculator for a request-based availability SLO.

Input: one row per minute with total and failed request counts.
Output: budget spent, burn rate per window and which alert rules fire.
"""
import csv
import sys

SLO = 0.999                    # 99.9% of requests succeed
PERIOD_MIN = 30 * 24 * 60      # 30-day SLO period in minutes
BUDGET = 1 - SLO               # allowed error ratio: 0.001

# (name, long window, short window, burn-rate threshold) in minutes
RULES = [
    ("page-fast", 60, 5, 14.4),
    ("page-slow", 360, 30, 6.0),
    ("ticket", 3 * 24 * 60, 360, 1.0),
]


def burn_rate(rows, end, window):
    """Error ratio over the last `window` minutes divided by the budget."""
    chunk = rows[max(0, end - window):end]
    total = sum(r[0] for r in chunk)
    failed = sum(r[1] for r in chunk)
    if total == 0:
        return 0.0
    return (failed / total) / BUDGET


def firing(rows, end):
    """Names of rules whose long and short windows both exceed the threshold."""
    out = []
    for name, long_w, short_w, factor in RULES:
        if (burn_rate(rows, end, long_w) > factor
                and burn_rate(rows, end, short_w) > factor):
            out.append(name)
    return out


def budget_spent(rows):
    """Share of the period's error budget used so far (1.0 = all of it)."""
    total = sum(r[0] for r in rows)
    failed = sum(r[1] for r in rows)
    if total == 0:
        return 0.0
    # Budget in requests assumes the observed rate continues for the period.
    expected_total = total / len(rows) * PERIOD_MIN
    return failed / (BUDGET * expected_total)


def load(path):
    with open(path, newline="") as f:
        return [(int(r["total"]), int(r["failed"])) for r in csv.DictReader(f)]


if __name__ == "__main__":
    rows = load(sys.argv[1])
    active = set()
    for minute in range(1, len(rows) + 1):
        now = set(firing(rows, minute))
        for name in sorted(now - active):
            print(f"minute {minute}: {name} starts firing")
        active = now
    print(f"budget spent: {budget_spent(rows):.1%}")
```

The handbook tested the script on two days of synthetic data at 1,000 requests per minute. The baseline error ratio was 0.02%. Three incidents were injected.

- Minutes 600 to 604: full outage with 100% errors.
- Minutes 1000 to 1014: a 15-minute blip at 2% errors, a burn rate of 20.
- Minutes 2000 to 2399: a slow leak at 0.7% errors, a burn rate of 7.

The output:

```
minute 601: page-fast starts firing
minute 601: ticket starts firing
minute 603: page-slow starts firing
minute 1014: ticket starts firing
minute 2040: ticket starts firing
minute 2306: page-slow starts firing
minute 2310: page-slow starts firing
budget spent: 19.8%
```

Read the result incident by incident.

- **The outage paged in the first minute.** Five minutes of full outage spent about 11.6% of the month's budget.
- **The 15-minute blip never paged.** Its one-hour average burn rate peaked near 5. That is below 14.4 and below 6 over six hours. The blip spent about 0.7% of the budget. It only reached the ticket rule. Paging a person for 0.7% of a month's budget is not worth the interruption.
- **The slow leak paged after about five hours.** The six-hour average crossed 6 at minute 2306. The prediction above was 5.1 hours. The ticket rule fired 40 minutes into the leak. The truncated three-day window in this test made it fire sooner than it would in production.
- **The slow page fired twice.** Random noise pushed the 30-minute window briefly below the threshold. Alertmanager's `keep_firing_for` or grouping would merge the two into one page.

The ticket rule fired early in the test because two days of data truncate its three-day window. In production the three-day window holds older healthy traffic.

The same test also checked the arithmetic with assertions. Fourteen point four for one hour equals 2% of a 30-day budget. Six for six hours equals 5%. One for three days equals 10%. A rule stops firing once the short window is clean.

## The same rules in Prometheus

Recording rules compute the error ratio over each window once. The alert rules then compare them with the thresholds. The structure follows the workbook's example. The metric and job names are this handbook's.

```yaml
groups:
  - name: checkout-slo-recording
    rules:
      - record: job:slo_errors_per_request:ratio_rate5m
        expr: |
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[5m]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[5m]))
      - record: job:slo_errors_per_request:ratio_rate30m
        expr: |
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[30m]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[30m]))
      - record: job:slo_errors_per_request:ratio_rate1h
        expr: |
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[1h]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[1h]))
      - record: job:slo_errors_per_request:ratio_rate6h
        expr: |
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[6h]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[6h]))
      - record: job:slo_errors_per_request:ratio_rate3d
        expr: |
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[3d]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[3d]))
  - name: checkout-slo-alerts
    rules:
      - alert: CheckoutErrorBudgetBurn
        expr: |
          (job:slo_errors_per_request:ratio_rate1h{job="checkout"} > (14.4 * 0.001)
            and job:slo_errors_per_request:ratio_rate5m{job="checkout"} > (14.4 * 0.001))
          or
          (job:slo_errors_per_request:ratio_rate6h{job="checkout"} > (6 * 0.001)
            and job:slo_errors_per_request:ratio_rate30m{job="checkout"} > (6 * 0.001))
        labels:
          severity: page
        annotations:
          summary: "Checkout is burning its 30-day error budget fast"
          runbook_url: https://runbooks.example.internal/checkout/slo-burn
      - alert: CheckoutErrorBudgetSlowBurn
        expr: |
          job:slo_errors_per_request:ratio_rate3d{job="checkout"} > 0.001
          and job:slo_errors_per_request:ratio_rate6h{job="checkout"} > 0.001
        labels:
          severity: ticket
        annotations:
          summary: "Checkout will exhaust its error budget before the period ends"
```

The handbook parsed this file with PyYAML. It did not load it into Prometheus. Run `promtool check rules` and unit tests with `promtool test rules` before you deploy it. A three-day `rate` over raw counters is expensive on a large Prometheus. Compute long windows from a shorter recorded series when query cost matters.

## Error budget policy

An SLO without a policy is a dashboard. The policy says what happens when the budget runs low. Write it before the first breach. Get product and engineering leadership to sign it.

A minimal policy for a 30-day rolling window:

1. **Budget above 50%:** normal feature work. Releases follow the usual pipeline.
2. **Budget between 0% and 50%:** each release needs a named owner watching the burn rate for an hour after rollout. Risky migrations wait.
3. **Budget exhausted:** feature releases stop for that service. Only reliability fixes, security patches and rollbacks ship. The team spends the freed time on the top causes from the last 30 days.
4. **One incident spent more than 20% of the budget:** a postmortem with at least one action item that prevents recurrence. See [Incident response and postmortems](25-incident-response-and-postmortems.md).
5. **Disputes** go to a named person, usually the engineering director, within two working days.

The original Google model gives SRE teams strong levers. A June 2026 commenter described them. SREs can block releases until SLOs recover. They can hand the pager back to the developers until the product passes a production readiness review. That commenter stressed that the arrangement needs a lot of trust built over time. [HN on release blocks and handing back the pager](https://news.ycombinator.com/item?id=48619543) Most companies do not have a separate SRE team. In that case the policy binds the team that ships and runs the service. The freeze is a team decision backed by leadership.

A May 2026 commenter described a budget consumption ladder of one hour, one day and one week. Only the one-hour burn paged. The others were low priority. [HN on a burn-rate ladder](https://news.ycombinator.com/item?id=48003806) That maps directly onto the page and ticket tiers above.

A budget that is too small breaks the on-call rotation. A May 2026 commenter recalled an IBM Cloud service with such a small error budget that pages were nearly constant. A few contractors finally insisted on fixing the issues. The employees had been willing to let the pages continue. [HN on a budget set too tight](https://news.ycombinator.com/item?id=48280051) If a team spends its whole budget every month, the SLO or the system needs to change. A policy that freezes releases forever is not followed.

## Debugging walkthrough: the burn alert that pages every night

Symptom: the fast-burn page fires most nights around 3 a.m. and resolves within ten minutes. Daytime is quiet.

1. **Check traffic volume at 3 a.m.** At 20 requests per minute, five minutes hold 100 requests. Two failures make a 2% error ratio. That exceeds the 1.44% fast-burn threshold. The math is right. The sample is too small.
2. **Add a minimum-traffic guard.** Require a request count in the short window, for example `sum(increase(http_requests_total{job="checkout"}[5m])) > 500`. Below that volume the rule cannot fire.
3. **Consider synthetic traffic.** A probe that sends a few requests per minute gives a floor of good events. Keep probes out of the SLI if they skew it.
4. **Check what fails.** Nightly failures often come from batch jobs, backups or certificate renewals. Those may need their own SLO or an exclusion with a written reason.
5. **Check the SLO window.** A May 2026 commenter found 7-day and 30-day SLO windows too slow for some backend services. That commenter preferred direct alerts and derived SLOs from them. [HN on SLO windows for backends](https://news.ycombinator.com/item?id=47999758) For low-traffic services, a time-based SLI over probe results can work better than a request ratio.

After the fix, replay the last 30 days of data through the calculator. Confirm the nightly pages disappear and the real incidents still page.

## Where practitioners disagree

- **Error budgets as permission to fail.** A February 2026 commenter called error budgets a term big companies invented to avoid fixing broken things. [HN on error budgets as an excuse](https://news.ycombinator.com/item?id=47122184) A reply argued that budgets make the trade between fixes and features explicit. Fixing is endless work. A team needs a rule for when enough is enough. [HN on error budgets as a trade-off](https://news.ycombinator.com/item?id=47124145) A third commenter would fire anyone proposing an error budget for real errors. That commenter wanted the error pipeline kept clean through log levels instead. [HN on zero tolerance for errors](https://news.ycombinator.com/item?id=47130466) These positions fit different conditions. Zero tolerance works for errors you control and can classify, such as logic bugs. Budgets work for failures that come from load, dependencies and change rate. No amount of effort removes those entirely.
- **SLO-first or alert-first.** A May 2026 commenter would start with SLOs on business-level metrics and use budget burn to find where alerts are needed. [HN on starting from SLOs](https://news.ycombinator.com/item?id=47999210) Teams with low or bursty traffic often do better with direct symptom alerts first. See [Alert design](22-alert-design.md).
- **Uptime percentages on status pages.** A September 2026 commenter argued that status pages became necessary because outages became more noticeable. For services like GitHub and CI providers the percentages matter. [HN on why uptime percentages matter](https://news.ycombinator.com/item?id=49729513) Others in the thread preferred graphs to any single number. Publish percentages when customers compare vendors. Publish incident history graphs when customers need to plan around outages.
- **How many SLOs.** One SLO per critical user journey is enough to start. A dozen SLOs per service dilute attention. Nobody reviews them all.

## Checklist

- Each critical user journey has one availability SLI and one latency SLI defined as good events over valid events.
- The SLO target is below last quarter's achieved reliability and above the SLA.
- The budget is expressed in requests and in minutes of full outage.
- Fast-burn alerts page. Slow-burn alerts open tickets. Each rule has a long and a short window.
- Low-traffic services have a minimum request guard or probe-based SLIs.
- A written error budget policy exists with a named escalation owner.
- SLO rules pass `promtool check rules` and have rule unit tests.
- The team replays past incidents through the burn-rate rules after every threshold change.
