# Cloud cost management

[Back to the guide](index.md)

Cloud cost management is the practice of knowing what you spend, who spends it and what each unit of business costs. It also covers changing those numbers on purpose. The FinOps community calls it FinOps. This chapter covers the practice, tagging and cost allocation, commitments such as reserved instances and savings plans, egress and NAT gateway charges, anomaly detection and unit cost. It includes a small anomaly detector you can run on a billing export. It ends with surprise-bill stories and what each one teaches. Read [Leaving the cloud](20-leaving-the-cloud.md) if the numbers say the cloud no longer fits. Read [PaaS versus self-managed platforms](19-paas-versus-self-managed.md) for PaaS billing traps. Read [Alert design](22-alert-design.md) before you wire cost alerts to a pager.

## FinOps as a practice

The FinOps Foundation describes three phases. Inform means seeing cost, usage and efficiency data. Optimize means finding and ranking ways to improve. Operate means making the changes and building habits. Teams cycle through the phases repeatedly. [FinOps Foundation on the phases](https://www.finops.org/framework/phases/)

The word FinOps annoys some engineers. A February 2025 commenter said needing a FinOps team means something is wrong with your whole paradigm. [HN on FinOps as a smell](https://news.ycombinator.com/item?id=42993277) A reply said FinOps is not a dedicated job. A cloud engineer can do it as part of the work, the same way DevOps need not be a separate function. [HN on FinOps as part of the job](https://news.ycombinator.com/item?id=42997671) Another reply advised starting with architects and developers. They are the first and cheapest place to cut cost. A FinOps role can grow later. Its work will mostly be reactive. [HN on educating engineers first](https://news.ycombinator.com/item?id=42995520)

The handbook's recommendation: start with one owner and one weekly review. The owner can be a platform engineer who spends a few hours a week on cost. The review looks at three things. Look at the top ten cost lines and their week-over-week change. Look at any anomalies. Look at the cost of one unit of business. Add a dedicated FinOps role when the bill is large enough that a few percent pays a salary.

The cost of not doing this shows up as missing metrics. A June 2024 commenter put it bluntly. If you cannot state cost per customer or per user, your business is missing key metrics. [HN on cost per customer](https://news.ycombinator.com/item?id=40826603)

## Tagging and allocation

Allocation answers who spent the money. Without it every conversation about cost turns into a hunt.

**Choose a small tag schema.** Two or three required keys are enough to start. Use `team`, `env` and `service`. Allow a fixed list of values. Free text drifts into `Checkout`, `checkout` and `check-out` within a month.

**Enforce at creation.** Put default tags in your infrastructure as code (IaC) provider configuration. Reject plans that create untagged resources. On AWS, an Organizations tag policy defines allowed keys and values. The policy below requires a `team` tag on EC2, RDS and S3 resources and limits its values. The syntax follows the AWS tag policy reference. [AWS on tag policy syntax](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_example-tag-policies.html)

```json
{
  "tags": {
    "team": {
      "tag_key": { "@@assign": "team" },
      "tag_value": { "@@assign": ["checkout", "search", "platform", "shared"] },
      "report_required_tag_for": {
        "@@assign": ["ec2:ALL_SUPPORTED", "rds:ALL_SUPPORTED", "s3:ALL_SUPPORTED"]
      }
    },
    "env": {
      "tag_key": { "@@assign": "env" },
      "tag_value": { "@@assign": ["dev", "staging", "production"] },
      "report_required_tag_for": { "@@assign": ["ec2:ALL_SUPPORTED"] }
    }
  }
}
```

One trap is easy to miss. The AWS docs say untagged resources do not appear as noncompliant in tag policy results. A policy with only allowed values will not find resources that have no tag at all. The required-tag reporting key closes that gap.

**Activate the tags for billing.** Tags on resources do not reach the bill until you activate them as cost allocation tags. A September 2025 commenter set up AWS budget actions for a client. Cost data, cost allocation tags and the budget itself each took up to 24 hours to become available. The whole setup took 48 to 72 hours. [HN on budget action lead time](https://news.ycombinator.com/item?id=45160156) Activate tags on day one. History before activation stays untagged.

**Allocate the shared lines.** Some cost will never carry a team tag. NAT gateways, support plans, shared Kubernetes nodes and data transfer are examples. Split them by a stated rule. Use each team's share of tagged compute or each team's request volume. Publish the rule. Teams accept an imperfect rule they can see more readily than a precise one they cannot.

**Get the data out of the console.** A November 2024 commenter built a FinOps function on hourly AWS cost and usage reports loaded into Postgres. They warned to choose incremental updates. Full exports pile up terabytes in S3. [HN on loading cost reports into Postgres](https://news.ycombinator.com/item?id=42134146) The FOCUS specification from the FinOps Foundation gives billing exports common column names across providers. In December 2026 the FOCUS site lists exports from AWS, Microsoft Azure and Google Cloud at version 1.2. Several other vendors export at version 1.3. [FOCUS specification site](https://focus.finops.org/) The script later in this chapter reads FOCUS-style columns.

## Commitments: reserved instances and savings plans

Commitments trade flexibility for a discount. You promise a level of spend or usage for one or three years. The provider lowers the rate.

Real bills often sit well below list price. A September 2025 commenter priced rented hardware against their AWS bill after commitments. They found a saving of about 20%. Articles based on on-demand prices had suggested about 80%. [HN on list prices versus real bills](https://news.ycombinator.com/item?id=45087904) An October 2025 commenter said large customers typically get 50% to 60% off through committed spend agreements. They put reserved instance discounts near 70% and spot discounts as high as 90%. They said nobody at commercial volume pays list price. [HN on discount levels](https://news.ycombinator.com/item?id=45673133) Treat those figures as one commenter's experience. Check your own rates in your billing console.

Commitments also reshape small bills. An October 2025 commenter took a post's Fargate figure of about $70 a month at retail. They applied a Compute Savings Plan at about 50% off. They switched the tasks to ARM for about 25% more. The result was about $26 a month. [HN on savings plan arithmetic](https://news.ycombinator.com/item?id=45618582)

**A worked commitment decision.** This is the handbook's synthesis. Take an hourly usage history for the last 90 days. Find the level that usage stays above 95% of the time. That floor is your commitment candidate. Commit to the floor, not the average. Usage above the floor stays on demand or moves to spot. Prefer a compute savings plan over instance-specific reservations if your instance types change often. Prefer one-year terms if your architecture may change. That includes a planned migration such as the one in [Leaving the cloud](20-leaving-the-cloud.md). 37signals timed every phase of its exit to commitment end dates.

Prices can also change under you. In January 2026 AWS raised prices on some GPU capacity blocks by about 15%. A commenter noted that the pricing page had said prices would be updated in January. It did not say in which direction. [HN on the 2026 GPU price change](https://news.ycombinator.com/item?id=46511561) Commitments protect a rate only for what they cover.

## Egress, NAT gateways and cross-zone traffic

Network charges cause more surprise than compute. They hide in lines with names like "AWS Other" or "Data Transfer".

**NAT gateways.** A private subnet reaches the internet through a NAT gateway. AWS bills the gateway per hour in each availability zone. It also bills per GB processed. The AWS VPC pricing page uses $0.045 an hour and $0.045 per GB in its US East (Ohio) example as of December 2026. [AWS VPC pricing](https://aws.amazon.com/vpc/pricing/) Internet egress is charged on top. A February 2024 commenter said a NAT gateway once made up about 90% of their AWS bill. It served no customer traffic. It only connected background jobs to a serverless database. [HN on the NAT tax](https://news.ycombinator.com/item?id=39233362) An August 2024 commenter said they had replaced the gateway with their own NAT instance. Outages during instance maintenance pushed them back. The managed gateway is reliable. The problem is that AWS charges twice for the same bytes. [HN on NAT instance trade-offs](https://news.ycombinator.com/item?id=41164535)

The most common NAT trap involves S3. In November 2025 a post described a $1,000 AWS mistake. A commenter who gets called into exploding bills said the pattern comes up often. Same-region EC2 to S3 transfer is free. Traffic that goes through a NAT gateway is not. Their checklist had three items. Use a gateway endpoint for S3 and DynamoDB from private subnets. Give NAT its own cost view and treat an unexpected jump as a bug. Sketch every leg of a new bulk data flow and who charges for it. They also credited AWS Cost Anomaly Detection with catching the problem at $1,000 instead of $20,000. [HN on the NAT and S3 pattern](https://news.ycombinator.com/item?id=45982808)

**Cross-zone traffic.** Traffic between availability zones in the same region is billed in both directions. A December 2024 commenter said the price distorts engineering. Running across two or three zones is best practice. The charges push teams to silo data in one zone or route through S3 as an accounting workaround. [HN on inter-AZ pricing distorting design](https://news.ycombinator.com/item?id=42541430) A November 2025 commenter said their cross-zone Elasticsearch replication on AWS once cost more than hosting the whole cluster on Hetzner bare metal. [HN on cross-AZ replication cost](https://news.ycombinator.com/item?id=45919168)

**Internet egress.** A January 2024 commenter suggested a blunt alternative to sophisticated cost analysis. Leave the cloud or put egress behind a provider that does not charge for it. [HN on avoiding egress pricing entirely](https://news.ycombinator.com/item?id=38999495) A reply defended the cloud on self-service grounds. Without it, teams wait on tickets for slow and misconfigured VMs. [HN on cloud self-service value](https://news.ycombinator.com/item?id=38999887) Both points hold. Before you leave over egress, put a CDN in front of public assets and check your commitment discounts. Measure how much of the line is avoidable.

| Line | First check | Typical fix |
|---|---|---|
| NAT gateway processing | Which subnets and jobs send the bytes? | Gateway endpoints for S3 and DynamoDB; move chatty jobs to public subnets with tight security groups |
| Inter-AZ transfer | Which services talk across zones? | Zone-aware routing; keep replicas but read locally |
| Internet egress | Which hostnames serve the bytes? | CDN with a fixed bandwidth price; compression; cache headers |
| Idle NAT hours | How many gateways exist per account? | Consolidate in non-production accounts |

## Cost anomaly detection

Budgets catch slow drift. Anomaly detection catches sudden change. You need both. Providers offer built-in anomaly detection. Their alerts can arrive late. In December 2026 a thread titled "Google sent me to collections" described a GCP alert that fired ten hours late on a $76,000 bill. A former member of a Google FinOps team said hard caps were hard to build in that billing system. They recalled a customer whose bad BigQuery job ran up millions of dollars overnight. [HN from a former cloud FinOps team member](https://news.ycombinator.com/item?id=50764265)

Your own detector on your own export is a useful second layer. The script below reads a FOCUS-style CSV with `ChargePeriodStart`, `ServiceName`, `Tags` and `BilledCost`. For each service and day it computes a robust z-score against the trailing 14 days. It compares weekdays with weekdays and weekends with weekends. It flags a day only when the score passes a threshold and the dollar change is large enough to matter. It also prints tag coverage.

```python
#!/usr/bin/env python3
"""Flag daily cost anomalies per service in a FOCUS-style CSV export.
Usage: cost_anomaly.py costs.csv [--window 14] [--threshold 3.5] [--min-delta 25]"""
import argparse, csv, datetime, statistics
from collections import defaultdict

def load(path):
    daily = defaultdict(lambda: defaultdict(float))   # service -> day -> cost
    untagged = tagged = 0.0
    for r in csv.DictReader(open(path, newline="")):
        cost = float(r["BilledCost"])
        day = datetime.date.fromisoformat(r["ChargePeriodStart"][:10])
        daily[r["ServiceName"]][day] += cost
        if "team=" in r.get("Tags", ""):
            tagged += cost
        else:
            untagged += cost
    return daily, tagged, untagged

def anomalies(series, window, threshold, min_delta):
    days = sorted(series)
    out = []
    for i, day in enumerate(days):
        weekend = day.weekday() >= 5
        hist = [series[d] for d in days[max(0, i - window):i]
                if (d.weekday() >= 5) == weekend]
        if len(hist) < 4:
            continue                                   # not enough history yet
        med = statistics.median(hist)
        mad = statistics.median(abs(x - med) for x in hist) or 0.01 * med or 1.0
        score = 0.6745 * (series[day] - med) / mad     # robust z-score
        delta = series[day] - med
        if abs(score) >= threshold and abs(delta) >= min_delta:
            out.append((day, series[day], med, score))
    return out

def main():
    p = argparse.ArgumentParser()
    p.add_argument("csv")
    p.add_argument("--window", type=int, default=14)
    p.add_argument("--threshold", type=float, default=3.5)
    p.add_argument("--min-delta", type=float, default=25.0)
    a = p.parse_args()
    daily, tagged, untagged = load(a.csv)
    total = tagged + untagged
    print(f"tag coverage: {100 * tagged / total:.1f}% of {total:,.0f} USD")
    found = 0
    for svc in sorted(daily):
        for day, cost, med, score in anomalies(daily[svc], a.window, a.threshold, a.min_delta):
            found += 1
            print(f"{day} {svc:<16} cost={cost:8.2f} median={med:8.2f} score={score:6.1f}")
    return 1 if found else 0

if __name__ == "__main__":
    raise SystemExit(main())
```

A test run used 60 days of generated data for six service and team pairs. The sample uses simplified service names. Your provider may report NAT charges under a compute line such as "EC2 Other". The data had a one-day EC2 spike on November 10. It had a fourfold jump in NAT processing from November 22. The output caught both.

```text
tag coverage: 92.9% of 54,274 USD
2026-11-10 AmazonEC2        cost=  947.83 median=  634.39 score=  26.2
2026-11-22 AmazonVPC        cost=  166.15 median=   41.50 score=  74.1
2026-11-23 AmazonVPC        cost=  191.88 median=   47.53 score=  91.0
...
```

Design notes. The median and median absolute deviation resist the outliers they are meant to find. A mean and standard deviation would let one spike inflate the baseline. The weekday split stops every Monday from looking like a spike. The dollar floor stops tiny services from paging anyone over a ten-cent change. The exit code is 1 when it finds anything. That lets a scheduled CI job fail and notify a channel. A step change keeps firing for about a week until the new level enters the baseline. Treat that as a reminder to explain the change. Send the output to a ticket queue, not a pager. Cost anomalies rarely need a response at 3am. The exception is a runaway job that spends faster than your daily review. See [Alert design](22-alert-design.md).

**Spend limits.** Hard caps divide practitioners. A June 2025 commenter said hard dollar caps are rarely the right choice. App Engine once had them. Sites stopped working exactly when traffic peaked. [HN against hard caps](https://news.ycombinator.com/item?id=44179523) An August 2024 commenter said a cap is hard to define. Hitting a limit raises a question. Should the provider delete the database and its backups because storage is billed? [HN on why caps are hard](https://news.ycombinator.com/item?id=41331798) Others said a simple toggle would satisfy most users. [HN asking for a simple cap](https://news.ycombinator.com/item?id=41331861) In September 2026 AWS shipped project-level spend limits in its new account experience. When a project reaches its limit, AWS pauses it and stops its resources. Data is preserved. If nobody acts within 90 days, AWS permanently deletes the project data. Limits apply to up to ten projects. AWS describes them as built for experimentation, learning and sandboxes. [AWS on spend limits](https://docs.aws.amazon.com/accounts/latest/reference/create-spend-limit.html) An October 2026 commenter noted that existing accounts cannot use them. Only new projects can. [HN on spend limit restrictions](https://news.ycombinator.com/item?id=49959580)

The handbook's recommendation: use hard limits for sandboxes, demos and personal accounts. Use budgets, anomaly detection and a human decision for production. A production outage caused by a billing cap is still an outage.

## Unit cost

Total spend goes up when the business grows. Total spend alone cannot tell good growth from waste. Unit cost can. Pick a unit that the business already counts. Examples include cost per active customer, per order, per thousand API requests or per GB ingested. Divide allocated cost by that count every week.

A February 2026 commenter described this for an AI feature. Retries and growing context multiplied spend with the same user behavior. Their team tracks cost per request and cost per user action for each endpoint. They also track a retry ratio. When either drifts after a deploy, the fix is usually quick. [HN on tracking cost per request](https://news.ycombinator.com/item?id=47161246)

A worked unit cost design follows. This is the handbook's synthesis.

1. Pull daily cost per `service` tag from the billing export.
2. Pull daily business counts per service from your metrics store. Use orders for checkout and searches for search.
3. Compute cost per unit per day. Plot a 7-day rolling value next to deploy markers.
4. Run the anomaly script on the unit cost series as well as the raw cost. A raw cost spike during a sale is fine. A unit cost spike during a sale is a bug.
5. Report unit cost in the weekly review. Set a target per unit, not a total budget.

## Surprise bill stories and their lessons

**The static site under attack.** In February 2024 a developer received a $104,000 Netlify bill after a traffic flood against a static site. Commenters compared the bandwidth price with flat-rate hosts. One noted Hetzner included 20 TB with a VM and charged about 1.19 euros per extra TB at the time. [HN comparing the Netlify bill to flat-rate traffic](https://news.ycombinator.com/item?id=39521357) The lesson is to put a fixed-price CDN or firewall in front of anything public. Set a spend limit where the platform offers one. See [PaaS versus self-managed platforms](19-paas-versus-self-managed.md).

**Range requests on S3.** In May 2024 a team described a denial-of-wallet issue on S3. Clients sent range requests and cancelled them early. One of the authors clarified the cause. AWS billed the full requested range as egress even when few bytes had been sent. [HN from the S3 range request authors](https://news.ycombinator.com/item?id=40229712) A commenter on a related thread advised never serving public traffic straight from S3. They also advised turning on Cost Anomaly Detection to limit damage. [HN on public S3 buckets and billing attacks](https://news.ycombinator.com/item?id=40207972)

**WebSockets on EC2.** In November 2024 a company said WebSockets cost it $1 million on its AWS bill. One commenter argued the real issue was the design. The team streamed raw video data where a video protocol would do. [HN on the WebSockets design](https://news.ycombinator.com/item?id=42073457) Another priced a large Graviton instance under a savings plan at about $1,000 a month. They put the AWS markup over rented hardware nearer four times. [HN on the WebSockets instance math](https://news.ycombinator.com/item?id=42069533) The lesson is to price the data path before you pick the protocol.

**Forgiveness is not a plan.** In August 2024 Fly.io announced an accident forgiveness policy. The top comment said providers waive bills mostly after public outrage. Often a blog post and a front-page thread came first. [HN on bill forgiveness](https://news.ycombinator.com/item?id=41331261)

The common thread is that nobody was watching the right line at the right time. A daily anomaly check on each service, with a dollar floor, would have caught each case within a day.

## Where practitioners disagree

**Optimize in place or leave.** One camp says sophisticated cost analysis is a sign to leave the cloud. Another says self-service and elasticity are worth a premium. Optimizing in place is reasonable when most spend is compute you can commit to, egress can go through a CDN and the team relies on managed services. Leaving is reasonable when load is steady, the discounted bill is large and you can staff the alternative. [Leaving the cloud](20-leaving-the-cloud.md) has the tests.

**Hard caps or alerts.** Caps protect small accounts from ruin. They also turn a billing problem into an outage. Use caps where an outage is cheaper than the bill. Use alerts and a human decision everywhere else.

**A FinOps team or FinOps as a habit.** A dedicated team helps in a large organization. It can surface data for thousands of engineers. A small company does better with one owner, one weekly review and engineers who see their own costs. The size of the bill should decide. A fashion trend should not.

## Debugging walkthrough: "AWS Other" doubled

The monthly bill shows "EC2 Other" or "AWS Other" up by 100%. Nobody shipped anything large.

1. Group the billing export by usage type, not service. Network charges show as usage types such as NAT gateway bytes, regional data transfer and data transfer out.
2. Find the top movers. Suppose NAT gateway bytes went from 2 TB to 9 TB a month.
3. Turn on VPC flow logs for the NAT gateway's network interface for one day. Group by destination. Suppose 80% of the bytes go to S3 prefix ranges in the same region.
4. Find the source. Match source IPs to pods or instances. Suppose a new nightly export job copies data from S3 to a private subnet and back.
5. Fix the path. Add an S3 gateway endpoint to the private route tables. Check the job's endpoint and region settings.
6. Verify. Watch the NAT line on the next run of the job. Feed the NAT usage type to the anomaly script as its own series. A NAT line rolled into a larger service hides its own jumps.
7. Write it up. Add "sketch the data path and who charges for each leg" to the design review checklist.

## Checklist

- One named owner runs a weekly cost review with top lines, anomalies and unit cost.
- Required tags are enforced at creation and activated as cost allocation tags.
- Shared costs are split by a published rule.
- Billing exports land in a queryable store in FOCUS format where available.
- Commitments cover the steady usage floor and end before planned migrations.
- Private subnets use gateway endpoints for S3 and DynamoDB. NAT has its own cost view.
- Cross-zone traffic is measured per service.
- A daily anomaly job runs on your own export with a dollar floor. Its output goes to a ticket queue.
- Sandboxes and personal accounts have hard spend limits.
- Unit cost per business metric is plotted next to deploy markers.
