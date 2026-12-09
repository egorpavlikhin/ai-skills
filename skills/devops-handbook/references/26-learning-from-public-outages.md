# Learning from public outages

[Back to the guide](index.md)

Large providers publish detailed reports when they fail. Those reports are the cheapest reliability training available. This chapter summarizes the classic public outages from 2017 to 2026 in paraphrase. Each entry links the official report and the Hacker News discussion that followed. The second half pulls out the lessons that repeat across companies. Global configuration pushes, missing staged rollouts, retry storms, control plane failures, hidden dependencies and status pages that fail with the system all appear more than once. For running your own incidents read [Incident response and postmortems](25-incident-response-and-postmortems.md). For rollout mechanics read [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md). For backups and regions read [Disaster recovery and backups](27-disaster-recovery-and-backups.md).

## How to read a public postmortem

The handbook's recommendation: answer five questions in writing before reading the comments.

1. **Trigger.** What change or event started it? Was it code, configuration, data, capacity or hardware?
2. **Spread.** Why did a local fault become a global one? What carried it everywhere?
3. **Detection.** How long from impact to the first alert? How long to the right hypothesis?
4. **Recovery.** What made recovery slow? Did restarting cause a second failure?
5. **Communication.** When did the status page change? Did it depend on the failed system?

Then check your own system for the same conditions.

Read with charity. A 2017 commenter noted that commands like the one that broke S3 run safely every day. Another cited Richard Cook: failure-free operation requires experience with failure. [HN on routine commands](https://news.ycombinator.com/item?id=13776237) · [HN on Cook and experience with failure](https://news.ycombinator.com/item?id=45974714)

## The outages

### GitLab database deletion, January 2017

An engineer fighting replication lag late at night ran a directory deletion on the primary database host instead of the secondary. GitLab then found that its backup methods were not working. Regular dumps were producing almost empty files. The cloud storage bucket for backups was empty. Recovery used a snapshot that an engineer had taken by hand about six hours earlier. Users lost about six hours of data. [GitLab postmortem](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/)

One 2017 commenter stressed the risk of working on a live system tired and late at night. Another argued for a written checklist read aloud to a colleague. A third noted that one engineer's manual snapshot was all that stood between GitLab and total loss. [HN on late-night production work](https://news.ycombinator.com/item?id=13537128) · [HN on checklists](https://news.ycombinator.com/item?id=13537177) · [HN on one step from total loss](https://news.ycombinator.com/item?id=13549614)

### AWS S3 in us-east-1, February 2017

An engineer ran an established playbook command to remove a few servers from a billing subsystem. One input was wrong. The command also removed capacity for two core S3 subsystems. Those subsystems had not been fully restarted in the large regions for years. The restart and its safety checks took hours. The AWS Service Health Dashboard could not show per-service status for part of the event because its admin console depended on S3. AWS changed the tool to remove capacity more slowly and to refuse removals below a minimum. [AWS on the S3 disruption](https://aws.amazon.com/message/41926/)

An AWS employee posted on HN during the event that the dashboard was not changing colour because of the S3 issue. Another commenter noticed that the Cloudflare status page logo was served from S3 and had broken too. Another suggested blaming the system's design rather than the person who mistyped. [HN from AWS on the dashboard](https://news.ycombinator.com/item?id=13756997) · [HN on the broken status page logo](https://news.ycombinator.com/item?id=13757192) · [HN on blaming the design](https://news.ycombinator.com/item?id=13777419)

### GitHub, October 2018

Replacing failing optical equipment cut the link between GitHub's US East Coast network hub and its primary East Coast data center for 43 seconds. The database failover tool promoted West Coast replicas to primary during that window. Writes then existed on both coasts. GitHub chose to protect data integrity over fast recovery. It rebuilt from backups and replayed writes. Service was degraded for 24 hours and 11 minutes. [GitHub post-incident analysis](https://github.blog/2018-10-30-oct21-post-incident-analysis/)

A 2018 commenter said the worst outages of their career came from automatic failover. Another noted the trade GitHub made. A small set of unreconciled writes cost a day of degraded service. A Google Cloud engineer pointed at the restore time. Remote backups took hours to download even though the restore was tested daily. [HN on failover causing outages](https://news.ycombinator.com/item?id=18341875) · [HN on the integrity trade](https://news.ycombinator.com/item?id=18341864) · [HN on remote restore time](https://news.ycombinator.com/item?id=18341698)

### Cloudflare WAF regular expression, July 2019

A new web application firewall rule contained a regular expression with catastrophic backtracking. Cloudflare deployed WAF rules globally in one step. CPU on every edge machine went to 100%. The outage lasted 27 minutes. A protection that limited regex CPU use had been removed weeks earlier during a refactor. [Cloudflare on the July 2019 outage](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)

A 2019 commenter summarized Cloudflare's own list of what went wrong. The engine had no complexity guarantees. The test suite did not measure CPU. The process allowed a non-emergency rule to skip staged rollout. Another commenter defended fast rule pushes. Security and abuse rules must reach the edge quickly. In their view a rule that needs days to reach the edge is close to useless. [HN on what went wrong](https://news.ycombinator.com/item?id=20422966) · [HN on fast security pushes](https://news.ycombinator.com/item?id=20422684)

### Fastly, June 2021

A software deploy on May 12 introduced a latent bug. On June 8 a customer pushed a valid configuration that hit the bug. About 85% of Fastly's network returned errors. Fastly detected the problem within a minute. Most of the network recovered within 49 minutes. [Fastly on the June 8 outage](https://www.fastly.com/blog/summary-of-june-8-outage)

A 2021 commenter explained why redundancy did not help. A multi-tenant cache node crashes for every tenant at once. One customer config with worldwide traffic takes out every location. [HN on multi-tenant crashes](https://news.ycombinator.com/item?id=27447367)

### Facebook, October 2021

During routine maintenance a command meant to assess backbone capacity took down every backbone connection. An audit tool should have stopped the command. A bug let it through. Facebook's DNS servers then withdrew their BGP routes because they could not reach the data centers. That safety rule made Facebook vanish from the internet. Internal tools and remote access went down with DNS. Engineers had to go on site to secure facilities. Restoring power and traffic all at once risked a second failure. Facebook brought load back gradually. [Facebook on the October 4 outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/)

A 2021 commenter asked why no dead-man switch rolled the change back automatically. Another pointed to the "commit confirmed" feature on some network gear. It reverts a change unless an operator confirms it in time. A third described how reconnecting billions of users exposes one overloaded layer after another. [HN on dead-man switches](https://news.ycombinator.com/item?id=28753885) · [HN on commit confirmed](https://news.ycombinator.com/item?id=28753999) · [HN on reconnecting at scale](https://news.ycombinator.com/item?id=28753481)

### AWS us-east-1, December 2021

An automated activity to scale one service triggered unexpected behaviour from many clients inside AWS's internal network. A surge of connections overwhelmed the devices between the internal and main networks. Latency caused more retries. Retries caused more congestion. The congestion also cut off real-time monitoring for AWS's own operators. The Service Health Dashboard failed to move to its standby region. [AWS on the December 2021 event](https://aws.amazon.com/message/12721/)

A 2021 commenter called this the third major outage where AWS could not update its status page. Another recalled their own retry bug. Their clients reset exponential backoff after one successful response and went back to aggressive retries. A third noted that disrupted incident tooling is common in long incidents. [HN on three status page failures](https://news.ycombinator.com/item?id=29516943) · [HN on a backoff reset bug](https://news.ycombinator.com/item?id=29517544) · [HN on disrupted incident tooling](https://news.ycombinator.com/item?id=29518866)

### CrowdStrike, July 2024

CrowdStrike pushed a "rapid response content" update to its Windows sensor. A bug in its content validator let a malformed template instance through. The sensor's kernel-mode interpreter crashed on it. Millions of Windows machines crashed and many sat in boot loops. Content updates went to all customers at once. CrowdStrike's mitigations included staggered deployment with canaries and more customer control over update timing. [CrowdStrike preliminary post incident review](https://www.crowdstrike.com/blog/falcon-content-update-preliminary-post-incident-report/)

A 2024 commenter described the general pattern. Organizations build a careful delivery path, find it slow and invent a faster path for "just data". A developer of agent software installed on other people's servers called the incident their nightmare. Their rules are to let host owners control update timing and otherwise roll out very slowly. A commenter with enterprise rollout experience said a CrowdStrike representative had pushed back on their staged rollout plan. [HN on the fast path](https://news.ycombinator.com/item?id=41187485) · [HN on letting hosts control updates](https://news.ycombinator.com/item?id=41063265) · [HN on vendor pressure against staging](https://news.ycombinator.com/item?id=41002864)

### Google Cloud, June 2025

A new quota policy feature in Service Control shipped in May without a feature flag or proper error handling. On June 12 a policy change with blank fields was written to a globally replicated database. Every region read it within seconds. The new code path hit a null pointer and crashed. Engineers used a prepared "red button" to disable the path. Restarting tasks in a large region then overloaded the database that Service Control depended on. The code lacked randomized exponential backoff. Full recovery there took close to three hours. [Google Cloud incident report](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW)

A Google Cloud engineer explained that binaries and config files roll out slowly region by region. Policy data in a replicated database bypassed that path. A former Google SRE said nearly every global Google outage looked like this. Another commenter noted that a canary proves nothing unless the canary also receives the data that activates the new path. [HN on data bypassing rollout](https://news.ycombinator.com/item?id=44276338) · [HN on bespoke config systems](https://news.ycombinator.com/item?id=44276237) · [HN on canaries without data](https://news.ycombinator.com/item?id=44276726)

### AWS DynamoDB DNS in us-east-1, October 2025

A latent race condition in DynamoDB's DNS management left the regional endpoint with an empty DNS record. Automation failed to repair it. Services that depend on DynamoDB failed in turn. EC2's droplet management system fell into congestive collapse while re-establishing leases. No recovery procedure existed for that state. The event ran from late on October 19 to the afternoon of October 20 Pacific time. [AWS on the DynamoDB disruption](https://aws.amazon.com/message/101925/)

A former Route 53 engineer explained the race on HN. One slow component applied an old plan while another kept producing newer plans. A customer described the hardest lesson of the day. Their application could fail over to another region. Their single sign-on lived only in us-east-1. Nobody could reach the AWS control plane to start the failover. Another commenter warned that us-east-1 hosts backbone pieces for other regions. [HN on the DNS race](https://news.ycombinator.com/item?id=45681136) · [HN on single sign-on in one region](https://news.ycombinator.com/item?id=45643848) · [HN on us-east-1 as backbone](https://news.ycombinator.com/item?id=45643276)

### Cloudflare, November and December 2025

On November 18 a database permissions change caused a query to return duplicate rows. The Bot Management feature file doubled in size. The core proxy had a hard limit on features and failed. The file was regenerated every five minutes from a partly updated cluster. The network flapped between good and bad states. Cloudflare's status page, hosted off Cloudflare, went down by coincidence. Some responders suspected an attack. Core traffic recovered after about three hours. [Cloudflare on the November 18 outage](https://blog.cloudflare.com/18-november-2025-outage/)

On December 5 Cloudflare raised a request body buffer to protect customers from a React vulnerability. The rollout was gradual. An internal testing tool did not support the change. Engineers turned it off through the global configuration system. That path hit a latent bug in the older proxy. About 28% of HTTP traffic failed for about 25 minutes. [Cloudflare on the December 5 outage](https://blog.cloudflare.com/5-december-2025-outage/)

A FAANG incident lead said the core problem in November was rapid global propagation without matching visibility and rollback. Another commenter noted that the remediation list did not mention canaries. In December a commenter asked why a second global change followed errors from the first instead of a rollback. [HN on rapid propagation](https://news.ycombinator.com/item?id=45976044) · [HN on missing canaries](https://news.ycombinator.com/item?id=45973945) · [HN on rolling back](https://news.ycombinator.com/item?id=46162868)

### 2026: Cloudflare BYOIP, GitHub capacity and Microsoft 365

In February 2026 a Cloudflare cleanup task meant to remove a few customer IP prefixes sent a query flag with no value. The API read that as a request for every prefix. The task began withdrawing customer routes. About 1,100 prefixes went offline. The change was rolling out in steps. Cloudflare reverted it before it reached every customer. Full restoration took just over six hours. [Cloudflare on the February 20 outage](https://blog.cloudflare.com/cloudflare-outage-february-20-2026/)

One commenter's team had debated whether an endpoint with no filter should return everything or nothing. They chose nothing. Another customer was glad the staged rollout spared them. [HN on empty filters](https://news.ycombinator.com/item?id=47104970) · [HN on being spared by staging](https://news.ycombinator.com/item?id=47104211)

On August 17, 2026 GitHub was down for 7 hours and 47 minutes. GitHub said a critical component in its Central US data center failed to scale with a new traffic peak. During recovery a client retry loop in some Copilot services added load. GitHub committed to consistent retry limits, retry budgets and variable timeouts. An HN commenter rejected the "capacity failure" framing. The system should shed low-priority traffic and throttle clients instead of collapsing. Another commenter described engineers who pessimize the "wretched path". They add naive retries that make rare failures much worse. [GitHub on the August 17 outage](https://github.blog/news-insights/company-news/the-august-17-outage-and-the-work-ahead/) · [HN on graceful degradation](https://news.ycombinator.com/item?id=49384447) · [HN on the wretched path](https://news.ycombinator.com/item?id=49382946)

On November 12 and 13, 2026 Microsoft 365 lost email and other services for about a day. The Register reported Microsoft's preliminary review. A defect shipped in July lurked in network gateway servers. A Teams failover added load while part of the gateway capacity was out of service. Lock contention exhausted the servers. Traffic moved to healthy servers. Those servers then failed too. At the worst point more than 80% of servers were unresponsive. Rollback was impossible because the change was months old. Engineers wrote a fix that restored the earlier code path. [The Register on Microsoft's preliminary review](https://www.theregister.com/saas/2026/11/16/microsoft-blames-monster-email-outage-on-software-defect-introduced-in-july-fix/5310026)

An HN commenter compared the recovery to a power grid black start. Operators shed all load and restore it block by block. Another noted that responders reportedly coordinated in Teams chats while Microsoft 365 was failing. [HN on black starts](https://news.ycombinator.com/item?id=50518809) · [HN on fixing Teams through Teams](https://news.ycombinator.com/item?id=50632225)

## Summary table

| Outage | Trigger | What spread it | Lesson |
|---|---|---|---|
| GitLab 2017 | Manual deletion on wrong host | Untested backups | Restore regularly or you have no backup |
| AWS S3 2017 | Mistyped playbook input | Tool allowed large removal | Rate-limit destructive tools |
| GitHub 2018 | 43-second network cut | Automatic cross-region failover | Failover logic is a risk surface |
| Cloudflare 2019 | Regex in WAF rule | Global one-step rule push | Config pushes are deploys |
| Fastly 2021 | Valid customer config | Latent bug on every node | Multi-tenant blast radius |
| Facebook 2021 | Backbone maintenance command | DNS withdrew routes by design | Keep out-of-band access |
| AWS 2021 | Automated scaling | Retry storm in internal network | Retries need budgets |
| CrowdStrike 2024 | Content file | No canary for content | Data paths need staging |
| Google Cloud 2025 | Policy row with blank fields | Global database replication | Flag-gate new code paths |
| AWS 2025 | DNS race condition | DynamoDB dependents and EC2 collapse | Know your hidden dependencies |
| Cloudflare 2025 | Doubled feature file | Global file propagation | Validate generated config |
| GitHub 2026 | Traffic peak | Retries during recovery | Shed load instead of collapsing |
| Microsoft 2026 | Latent July defect | Failover onto failing servers | Old changes cannot be rolled back |

## Cross-cutting lessons

### Configuration pushes are deployments

Cloudflare in 2019 and 2025, CrowdStrike in 2024 and Google Cloud in 2025 share one pattern. A path for "just data" skipped the safety steps that code deploys get. The handbook's recommendation: inventory every mechanism that changes production behaviour, including flags, rule sets, generated files and DNS. Each needs validation, staged rollout and a fast path back to the last known good state. See [Feature flags](09-feature-flags.md) and [Configuration and secrets](15-configuration-and-secrets.md).

### Staged rollout needs real exposure

A canary only works if it exercises the new path. The Cloudflare 2026 report shows the benefit when staging works. Where speed matters for security rules, stage in minutes instead of days. A 2025 commenter noted the trade between canary depth and rollout speed for bot defence. [HN on canary speed for bot rules](https://news.ycombinator.com/item?id=45977845)

### Retries and recovery cause second outages

AWS in 2021, Google Cloud in 2025 and both 2026 outages suffered extra load from their own clients or restarts. Use exponential backoff with jitter. Cap retries with a budget. Shed low-priority work early. Plan recovery as a staged reconnection, not a switch.

### Control plane versus data plane

The data plane serves requests. The control plane changes configuration, scales capacity and handles identity. The AWS 2025 customer who could not log in to start a failover shows the trap. Your recovery runbook is a control plane operation. Test failover with the primary region's identity provider switched off.

### Hidden dependencies

S3 in 2017 broke many services that never knew they depended on S3. A 2017 commenter guessed during the event that an unintended S3 dependency had crept in. In 2025 Cloudflare Workers KV failed during the Google Cloud outage because of a third-party dependency. A 2025 commenter explained how that happens. A service reads a config URL at startup. When the URL is unavailable, every restart fails. An April 2026 commenter added the arithmetic. A service's availability is capped by its critical dependencies. [HN on an unintended S3 dependency](https://news.ycombinator.com/item?id=13757314) · [HN on the Workers KV dependency](https://news.ycombinator.com/item?id=44263040) · [HN on startup config URLs](https://news.ycombinator.com/item?id=44263842) · [HN on availability caps](https://news.ycombinator.com/item?id=47880044)

### Tools that fail with the system

AWS lost its status dashboard in 2017 and 2021. Facebook lost internal tools and remote access in 2021. A June 2025 commenter noted that Google Chat went down during the Google Cloud outage and that SREs fell back to IRC. Keep the status page, paging, incident chat and break-glass credentials on infrastructure that shares nothing critical with production. [HN on Google Chat and IRC fallback](https://news.ycombinator.com/item?id=44262080)

## Worked example: a guard for generated configuration

This sketch treats a generated config file like a deploy. It validates size, duplicates and growth before any machine sees the file. Then it widens exposure in stages and keeps the last known good file when a stage fails.

```python
import json, hashlib

LIMITS = {"max_features": 200, "max_bytes": 64_000}
STAGES = [0.01, 0.05, 0.25, 1.0]          # share of the fleet per stage

def validate(raw, previous):
    cfg = json.loads(raw)
    names = [f["name"] for f in cfg["features"]]
    errors = []
    if len(raw) > LIMITS["max_bytes"]:
        errors.append(f"file is {len(raw)} bytes")
    if len(names) > LIMITS["max_features"]:
        errors.append(f"{len(names)} features exceeds {LIMITS['max_features']}")
    if len(set(names)) != len(names):
        errors.append("duplicate feature names")
    if previous and len(names) > 1.5 * len(previous["features"]):
        errors.append("feature count grew more than 50% since last push")
    return cfg, errors

def push(raw, previous, canary_error_rate):
    cfg, errors = validate(raw, previous)
    if errors:
        return previous, f"rejected before rollout: {errors}"
    for share in STAGES:
        rate = canary_error_rate(cfg, share)
        if rate > 0.01:
            return previous, f"halted at {share:.0%}: error rate {rate:.1%}, kept last known good"
    return cfg, "fully rolled out " + hashlib.sha256(raw).hexdigest()[:12]
```

A file with duplicated rows fails validation before rollout. A file that raises errors at the 5% stage halts there. Production keeps the previous file. The growth check is the one most teams skip. A file that doubles overnight is suspicious even under every hard limit.

## Where practitioners disagree

**Speed versus staging for security content.** Defenders of fast pushes say attack rules lose value by the hour. A 2024 commenter said security vendors focused on robust interpreters because waiting hours could let ransomware through. Critics answer that robustness failed in each case above. Both positions are reasonable under different conditions. Fast global pushes are defensible when the consumer cannot crash on bad input and an automatic revert exists. Without both conditions, stage the push even if the stages take minutes. [HN on why security content ships fast](https://news.ycombinator.com/item?id=41097523)

**Multi-cloud versus one cloud done well.** After the 2021 AWS outage one commenter argued that only multiple providers keep you up when one fails. Another estimated that running one cloud well takes about 25 full-time people. In October 2025 a commenter insisted that finance and critical infrastructure must survive a region failure. Multi-cloud fits regulated firms whose downtime cost justifies the staff. Multi-region on one provider fits most other teams. Accepting the provider's outages fits small teams whose customers will forgive a few hours. See [Leaving the cloud](20-leaving-the-cloud.md). [HN for multi-cloud](https://news.ycombinator.com/item?id=29518719) · [HN on the cost of each cloud](https://news.ycombinator.com/item?id=29474922) · [HN on region failure for finance](https://news.ycombinator.com/item?id=45642326)

**Automatic failover.** The GitHub 2018 thread showed distrust of automatic failover. An August 2026 commenter reported that switching a Postgres cluster to automatic failover caused more downtime in months than manual failover had caused in years. Automatic failover suits stateless tiers and well-tested database tooling with fencing. Manual failover with a rehearsed runbook suits stateful systems where split brain is worse than downtime. [HN on automatic Postgres failover](https://news.ycombinator.com/item?id=49382527)

## Walkthrough: audit your own dependencies

Run this exercise with your team in an afternoon. This method is the handbook's synthesis.

1. List every system needed to detect, communicate and recover from an outage. Include paging, status page, chat, VPN, identity provider, CI/CD, artifact registry, DNS and secret store.
2. For each one, write the region and provider it runs on.
3. Mark every system that shares a region, provider or identity provider with production.
4. For each marked system, write the fallback, such as break-glass credentials in a sealed vault.
5. Pick one marked system and test the fallback this quarter. The AWS 2025 single sign-on story is the scenario to rehearse first.

Repeat the audit for configuration paths that propagate globally in under a minute. Turn the results into a [tabletop exercise](33-tabletop-exercises.md).

## Checklist

- Every configuration and data path that changes production behaviour has validation and staged rollout.
- Canaries receive the data or traffic that exercises new code paths.
- Consumers keep the last known good config when new config is invalid.
- Clients use exponential backoff with jitter and a retry budget. Servers shed low-priority load.
- Recovery plans bring traffic back in stages.
- Failover runbooks work without the primary region's identity provider and console.
- Status page, paging, incident chat and break-glass access share no critical dependency with production.
- Backups are restored on a schedule and the restore time is measured.
- Destructive operational tools rate-limit and refuse to go below safe minimums.
- The team reads one public postmortem a month against the five questions.
