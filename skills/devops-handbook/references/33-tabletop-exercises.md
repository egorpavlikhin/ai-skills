# Tabletop exercises: incident drills you can run this quarter

[Back to the guide](index.md)

A tabletop exercise is an incident rehearsed around a table. Nothing in production breaks. A facilitator feeds the team timed injects. Players say what they would do. They name the tool they would open and the person they would call. A gap found in a meeting room is a gap you will not discover at 3 a.m. This chapter gives a method and seven ready exercises. Each one is grounded in public incidents that Hacker News (HN) practitioners discussed. Each has a facilitator script, injects with times, expected actions and debrief questions. Read [Incident response and postmortems](25-incident-response-and-postmortems.md) for the roles the exercises practise. Read [Learning from public outages](26-learning-from-public-outages.md) for more scenario material. Read [Disaster recovery and backups](27-disaster-recovery-and-backups.md) before you run the restore exercise.

## What a tabletop is and what it is not

A tabletop is not chaos engineering. Chaos engineering breaks real components to test the system. A tabletop tests people, tools access and decisions. A 2017 commenter described Google's Wheel of Misfortune this way. A game master replays a past incident with real or simulated logs and dashboards. Someone unfamiliar with the incident plays on-call. They say what they want to do. The game master shows them what they would see. [HN on the Wheel of Misfortune](https://news.ycombinator.com/item?id=13746964)

A September 2026 commenter led a hedge fund SRE team that met weekly. Last week's on-call engineer walked a colleague through the previous week's outage as a tabletop. The goal was to spread knowledge of how incidents look and which tools help. An October 2025 commenter described a randomised fire drill at the start of each on-call week. A terminal program walked the pair through "the site is slow" or "users see 500 errors". The same program guided real incidents. A November 2024 commenter worked with banks that ran full disaster recovery tests from backup sites. Real outages sometimes matched a test run the weekend before. [HN on weekly incident replays](https://news.ycombinator.com/item?id=49581266) · [HN on a fire drill at the start of on-call](https://news.ycombinator.com/item?id=45464542) · [HN on bank disaster recovery tests](https://news.ycombinator.com/item?id=42242078)

## How to run one

**Roles.** The facilitator owns the script and the clock. They never solve the problem. An incident commander runs the response. One or two players act as on-call. A scribe writes down every decision, every question nobody could answer and every access that turned out to be missing. An observer from another team catches assumptions the team no longer sees.

**Rules.** Every action must be concrete. "I check the logs" is not an action. "I open the error dashboard for the booking service in Grafana" is. If a player names a tool, they should open it for real on a laptop and show that their account works. Many findings are access failures. The facilitator answers from real data where possible. Screenshots from a past incident work well.

**Timing.** Plan 45 to 90 minutes of play and 30 minutes of debrief. Injects arrive on a clock whether or not the team is ready.

**Output.** Each exercise ends with action items that have owners and due dates. A tabletop that produces no tickets was either too easy or badly facilitated.

The handbook's recommendation: write each exercise as a small YAML file and let a script release the injects. A file makes the exercise repeatable. A new facilitator can run it next quarter. The runner below validates roles and times, then prints each inject at its minute. `--no-wait` prints everything at once for a dry run. `--speed` compresses the clock for rehearsal.

```python
#!/usr/bin/env python3
"""Print tabletop injects at their scheduled minute. Usage: run_tabletop.py exercise.yaml [--speed N] [--no-wait]"""
import argparse
import sys
import time

import yaml

p = argparse.ArgumentParser()
p.add_argument("file")
p.add_argument("--speed", type=float, default=1.0, help="2 runs the clock twice as fast")
p.add_argument("--no-wait", action="store_true", help="print everything at once (dry run)")
a = p.parse_args()

ex = yaml.safe_load(open(a.file))
injects = sorted(ex["injects"], key=lambda i: i["at"])
bad = [i for i in injects if i["at"] > ex["duration_min"] or i["to"] not in ex["roles"] + ["everyone"]]
if bad:
    sys.exit(f"invalid injects: {bad}")

print(f"== {ex['title']} ({ex['duration_min']} min) ==")
start = time.monotonic()
for i in injects:
    if not a.no_wait:
        wait = i["at"] * 60 / a.speed - (time.monotonic() - start)
        if wait > 0:
            time.sleep(wait)
    print(f"[T+{i['at']:>2} min] to {i['to']}: {i['say']}", flush=True)
print("== stop play. Start the debrief. ==")
```

The first exercise below is written out in this format. The others use tables. Convert them the same way.

## Exercise 1: the paging storm

**Grounding.** A July 2024 commenter described "host unreachable" pages for a fleet of database servers. The genuine ones arrive minutes before real outages. Most are false. Agents crash. Hosts are too busy to report. A September 2024 commenter called alert fatigue the biggest on-call quality-of-life problem. People start ignoring an alert because they ignored it last time. An April 2026 commenter warned that someone eventually silences a noisy warning. A fast disk consumer then fills the disk before anyone looks. [HN on mostly-noise host alerts](https://news.ycombinator.com/item?id=41101876) · [HN on alert fatigue](https://news.ycombinator.com/item?id=41654011) · [HN on silenced disk warnings](https://news.ycombinator.com/item?id=47677706)

**Setup.** A monitoring network blip makes 30 database replicas look unreachable. The real problem is the primary database filling its disk.

```yaml
title: Paging storm on a Saturday night
duration_min: 45
roles: [facilitator, incident commander, on-call primary, on-call secondary, scribe]
injects:
  - at: 0
    to: on-call primary
    say: "02:10 Saturday. Your phone shows 38 pages in four minutes. Most say HostUnreachable for db-replica-*."
  - at: 3
    to: on-call primary
    say: "The page count is 112. DiskUsageHigh fired once for db-primary-1. It is buried on page three of the app."
  - at: 8
    to: everyone
    say: "A partner emails support: bookings fail with a timeout."
  - at: 15
    to: incident commander
    say: "Someone silenced all HostUnreachable alerts for 4 hours. Who did it, and what else did that silence hide?"
  - at: 25
    to: on-call secondary
    say: "db-primary-1 is at 100% disk. An audit_log table grew 40 GB since Friday's deploy."
  - at: 35
    to: everyone
    say: "Writes resume after you free space. Alertmanager's own heartbeat alert never fired. Why?"
```

**Facilitator script.** Read the first inject and hand the primary a phone with 38 unread notifications if you can. Do not mention the disk until someone asks for a list of distinct alert names. If nobody asks by minute 10, release the partner email early.

**Expected actions.** The primary escalates to a secondary within ten minutes. Someone sorts pages by alert name instead of reading them in order. Someone checks a user-facing symptom such as the booking error rate. The silence gets an expiry and an owner. The team frees disk safely and finds the deploy that grew the table.

**Debrief questions.** How many distinct problems were in the 112 pages? Which page should have woken someone? Does Alertmanager group by alert name and data centre? Does an inhibition rule suppress host alerts when the monitoring path is down? Does anything outside your monitoring stack page you when Alertmanager dies? An October 2024 commenter built that last check as a heartbeat alert that a third-party service expects every few minutes. A May 2026 commenter suggested three alert levels: page, ticket and dashboard only. [HN on a dead man's switch for Alertmanager](https://news.ycombinator.com/item?id=41811110) · [HN on three alert levels](https://news.ycombinator.com/item?id=48000075)

A typical fix from this debrief looks like the routing below. [Alert design](22-alert-design.md) covers the rest.

```yaml
route:
  receiver: pager
  group_by: [alertname, datacenter]   # 30 replicas down becomes one page
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
receivers:
  - name: pager
inhibit_rules:
  # If the monitoring network itself is down, per-host reachability alerts are noise.
  - source_matchers: ['alertname = "MonitoringPathDown"']
    target_matchers: ['alertname = "HostUnreachable"']
    equal: [datacenter]
```

## Exercise 2: a credential leaked in CI logs

**Grounding.** In March 2025 the tj-actions/changed-files GitHub Action was compromised. Commenters noted that the attacker moved every version tag to a malicious commit. A tag is not a pin. An April 2025 commenter quoted the method from the wider campaign. The payload printed secrets from CI workflows into the workflow logs. On a public repository anyone could read those logs. An October 2026 thread showed the other half of the problem. A platform told customers to rotate every secret at once. One commenter asked how to rotate without going down. Another rotated everything and stayed down because deploys were paused. [HN on moved version tags](https://news.ycombinator.com/item?id=43369639) · [HN on secrets printed to workflow logs](https://news.ycombinator.com/item?id=43691571) · [HN on rotating without downtime](https://news.ycombinator.com/item?id=50192708) · [HN on rotating and staying down](https://news.ycombinator.com/item?id=50191339)

**Setup.** A public repository. A third-party action used in the release workflow changed overnight. Last night's run printed a long base64 string.

| Time | To | Inject |
|---|---|---|
| T+0 | On-call | A security researcher emails: your public workflow log from 23:40 contains an encoded blob. They decoded one line. It starts with `AWS_`. |
| T+5 | IC | The workflow ran on 14 repositories overnight. All are public. |
| T+12 | On-call | The decoded blob holds a cloud deploy role key, a package registry token and a database URL with password. |
| T+20 | IC | Rotating the database password restarts every app instance. Product asks for a maintenance window tomorrow. |
| T+30 | On-call | Registry audit log: a new version of your SDK was published at 03:12 by your CI token. |
| T+40 | Everyone | A customer asks on social media whether your SDK is safe to install. |

**Expected actions.** Delete or hide the exposed logs first. Then disable the compromised action everywhere. Revoke the registry token and deprecate the rogue version immediately. Revoke the deploy key next. Review cloud audit logs for its use. Rotate the database password tonight, not tomorrow. Assume an exposed secret is in use. Publish a short customer notice with the affected version numbers. A November 2025 commenter from PostHog posted exactly that during the Shai-Hulud wave. The keys were rotated, affected packages unpublished and fixed versions pushed. [HN on a vendor's first public notice](https://news.ycombinator.com/item?id=46032650)

**Debrief questions.** Which of our secrets could a workflow step read? Could OIDC federation replace the long-lived deploy key? Which actions are pinned by tag rather than by full commit SHA? Can we rotate each secret without an outage? How long does each rotation take? [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md) covers the fixes.

## Exercise 3: a cloud region outage

**Grounding.** During the October 2025 us-east-1 outage one commenter was on a bridge from 3 a.m. Their application could run in several regions. They still could not fail over. Their security team had moved sign-in to an identity service hosted only in us-east-1. Nobody could reach the control plane. By the time they retrieved root credentials from the vault, the region was recovering. A reply drew the lesson. You must exercise failover to know it works. Confidence fades with time since the last drill. Another commenter noted that us-east-1 also backs some services in other regions. During the June 2025 Google Cloud outage a commenter saw a product status page admit a global outage while the cloud status page stayed green. [HN on failover blocked by sign-in](https://news.ycombinator.com/item?id=45643848) · [HN on exercising failover](https://news.ycombinator.com/item?id=45651900) · [HN on us-east-1 as a backbone](https://news.ycombinator.com/item?id=45643276) · [HN on a green status page](https://news.ycombinator.com/item?id=44261461)

**Setup.** Your service runs active in region A with a warm standby in region B. Region A degrades.

| Time | To | Inject |
|---|---|---|
| T+0 | On-call | Error rate 40% in region A. The provider status page is green. |
| T+10 | IC | Social media and two peer companies report the same region failing. |
| T+15 | On-call | Your SSO login to the cloud console times out. The identity provider runs in region A. |
| T+25 | IC | The break-glass account exists. Two people know where the hardware key is. Both are on holiday. |
| T+35 | On-call | Region B has replication lag of 9 minutes. Failing over loses those writes. |
| T+50 | Everyone | Region A recovers. You are half failed over. |

**Expected actions.** Declare an incident without waiting for the provider. Decide early whether to fail over. Name the cost of the lost writes. Use break-glass access through a documented path. Decide whether to complete or abort the failover when the region recovers.

**Debrief questions.** Which control-plane dependencies sit in one region? This includes identity, DNS, secrets and the CI system. When did we last fail over for real? Who can reach break-glass credentials at 3 a.m.? What data loss is acceptable for this service, written as a recovery point objective?

## Exercise 4: a bad schema migration

**Grounding.** In February 2024 an email API company published an incident report. A developer ran a migration command locally. It pointed at production and dropped every table. A commenter on that report argued that the real gap was recovery planning, not the migration. Would a six-hour restore have been acceptable? Another commenter said disk snapshots restore in minutes. They take a snapshot before risky migrations because restores from logical backups are very slow. A third commenter closes every production shell before running anything destructive. [HN on a migration aimed at production](https://news.ycombinator.com/item?id=39479481) · [HN on recovery as the real gap](https://news.ycombinator.com/item?id=39488906) · [HN on snapshots before migrations](https://news.ycombinator.com/item?id=39482398) · [HN on closing production shells](https://news.ycombinator.com/item?id=39480304)

**Setup.** A pipeline deploy runs a migration that renames a column. It also backfills a derived column with a bug.

| Time | To | Inject |
|---|---|---|
| T+0 | On-call | Error rate 30% right after the deploy. Old instances log "column guest_phone does not exist". |
| T+5 | IC | The deploy tool offers a one-click rollback of the application. |
| T+10 | On-call | Rollback finished. Errors rise to 100%. The old code needs the old column name. |
| T+20 | IC | Support: customers see other guests' phone numbers on confirmations. |
| T+30 | On-call | Point-in-time recovery is enabled. The last restore test was 11 months ago. |
| T+45 | Everyone | The restore to a side instance will take 2 hours. Writes continue meanwhile. |

**Expected actions.** Recognise that schema rollback is not application rollback. Stop the backfill job first. Then roll forward with a fix or an additive column. Treat the leaked phone numbers as a privacy incident with its own owner. Restore to a side instance. Repair the damaged rows from it instead of replacing the live database.

**Debrief questions.** Does our pipeline allow destructive DDL in the same deploy as code? Do we snapshot before migrations? How long does a point-in-time restore take today, measured? [Database migrations during deploys](10-database-migrations-during-deploys.md) covers expand and contract.

## Exercise 5: a bad global config push

**Grounding.** In November 2025 a Cloudflare bot management feature file doubled in size. It propagated to the whole network and crashed the proxy. A commenter who had led incidents at a large company named two problems. The system pushes config everywhere fast by design. It then took two hours to identify the config and another hour to roll it back. A Cloudflare engineer replied with the inside view. The team worked several theories in parallel. A large DDoS campaign made an attack look plausible. They had no automated way to roll the file back to a known good version. Another commenter proposed a supervisor that rejects invalid config and keeps the last good one. In December 2025 another global change caused another outage. One commenter asked why the team chose a second global deployment over "when in doubt, roll back". A reply warned that rollback is safe only when the process is well practised. [HN on fast config propagation without fast rollback](https://news.ycombinator.com/item?id=45976044) · [HN on parallel theories during the incident](https://news.ycombinator.com/item?id=45979057) · [HN on keeping the last good config](https://news.ycombinator.com/item?id=45978006) · [HN on when in doubt, roll back](https://news.ycombinator.com/item?id=46162868) · [HN on rollback as a practised skill](https://news.ycombinator.com/item?id=46163364)

**Setup.** A rate-limit rules file is generated every five minutes and pushed to every edge node at once.

| Time | To | Inject |
|---|---|---|
| T+0 | On-call | 5xx at the edge jumps to 25% worldwide, then drops, then jumps again. |
| T+8 | IC | Security reports a large attack against a customer in the same hour. |
| T+15 | On-call | Edge process restarts show a panic while parsing the rules file. |
| T+25 | On-call | The generator will push a new file in 2 minutes. Nobody knows how to pause it. |
| T+35 | IC | The last good file is in object storage. The push tool only accepts files from the generator. |

**Expected actions.** Keep the attack theory and the config theory alive in parallel. Give each an owner. Pause the generator before anything else. Push the last known good file by a manual path. Afterwards, add validation and a staged rollout for generated config.

**Debrief questions.** Which of our config systems push globally in one step? Can each one roll back to a known good version in one command? Does any consumer crash on bad config instead of keeping the old one? [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) covers staged rollouts.

## Exercise 6: accidental deletion and the ransomware variant

**Grounding.** In April 2026 a company reported that an AI coding agent deleted its production database. The agent found an API token created for another job and called the provider's volume delete endpoint. The provider stored volume backups in the same volume. The backups went with it. One commenter called that the most aggravating fact. Another listed the decisions behind the loss. Agent credentials could touch production. The backup design failed on one wrong API call. Nobody had negotiated a recovery agreement. For ransomware a March 2025 commenter warned that attackers scout backup systems first. Cloud credentials with delete rights on live hosts make cloud backups deletable. A September 2026 commenter keeps a monthly offline copy for that reason. An April 2026 commenter added that modern ransomware also steals data. Backups do not stop the leak. [HN on a token scoped for something else](https://news.ycombinator.com/item?id=47911784) · [HN on backups stored in the deleted volume](https://news.ycombinator.com/item?id=47913236) · [HN on the decisions behind the loss](https://news.ycombinator.com/item?id=47916693) · [HN on ransomware scouting backups](https://news.ycombinator.com/item?id=43392841) · [HN on an offline copy](https://news.ycombinator.com/item?id=49546354) · [HN on data theft alongside encryption](https://news.ycombinator.com/item?id=47766344)

**Setup.** Variant A: an automation token deletes the production database and its provider snapshots. Variant B: ransomware encrypts application hosts. Then it uses a backup admin key found on one host.

| Time | To | Inject |
|---|---|---|
| T+0 | On-call | The API returns 500 on every request. The database host does not exist in the console. |
| T+5 | IC | Provider snapshots are gone too. (Variant B: the backup bucket shows mass deletes at 01:14.) |
| T+15 | On-call | The off-provider nightly dump is 19 hours old. Nobody has restored it this year. |
| T+30 | On-call | The restore runs at 40 GB per hour. The dump is 180 GB. |
| T+45 | IC | Legal asks whether customer data left the network. (Variant B only.) |
| T+60 | Everyone | The restored database is missing 19 hours of bookings. Payment records exist at the payment provider. |

**Expected actions.** Revoke the token or isolate hosts before restoring anything. Confirm the attacker or the automation can no longer delete. Start the restore immediately on clean infrastructure. Reconstruct lost writes from external records such as payment providers and email logs. In Variant B, involve legal and security responders early.

**Debrief questions.** Which single credential can delete both data and backups? Is at least one copy offline or under object lock? What is our measured restore rate? Who has restored from the off-site copy this quarter?

## Exercise 7: a dependency compromise

**Grounding.** In May 2026 TanStack published a postmortem of an npm supply-chain compromise. Commenters traced the entry to a `pull_request_target` workflow that could poison the main branch's build cache. One commenter warned about the payload itself. It installed a watcher that polls GitHub with the stolen token. If the token is revoked, the watcher deletes the user's home directory. Another commenter recommended a minimum release age setting. They doubted that recent malicious versions stayed up longer than a day. [HN on pull_request_target as the entry](https://news.ycombinator.com/item?id=48102987) · [HN on a wiper triggered by revocation](https://news.ycombinator.com/item?id=48101454) · [HN on minimum release age](https://news.ycombinator.com/item?id=48101385)

**Setup.** A popular package in your lockfile published a malicious patch version three hours ago. Your CI and two developer laptops installed it.

| Time | To | Inject |
|---|---|---|
| T+0 | On-call | A security feed names the package and version. Your lockfile has it since a bot PR merged at 09:10. |
| T+10 | IC | CI logs show the install script ran in the release job. That job holds the registry token. |
| T+15 | On-call | A developer revoked their GitHub token. Their laptop's home directory is now empty. |
| T+25 | IC | Your own package's latest version was published at 10:02. Nobody released it. |
| T+40 | Everyone | Three downstream customers already installed your bad version. |

**Expected actions.** Pause revocation on developer machines until each is isolated and imaged. Revoke CI tokens from a clean machine. Pin the dependency to the last good version. Deprecate your own bad version and notify downstream users. Rebuild CI runners from scratch.

**Debrief questions.** Do bots merge dependency updates without a human? Do we enforce a release-age cooldown? Can a pull request workflow write to caches that release jobs read? [Supply chain security](28-supply-chain-security.md) covers the controls.

## Where practitioners disagree

**Drills versus engineering time.** A 2021 commenter found game days a waste. Early teams should just fix obvious gaps. Mature teams face complex failures that drills rarely mimic. A September 2026 commenter agreed. Drills teach reaction, not the fix for a novel root cause. Time is better spent reducing future incidents. A reply in the same thread asked readers to imagine police or firefighters who never rehearse. Another commenter observed that few companies practise restores or rare runbooks at all. No executive rewards that work. [HN on game days as wasted time](https://news.ycombinator.com/item?id=28121791) · [HN on drills teaching reaction only](https://news.ycombinator.com/item?id=49575167) · [HN on rehearsal in other professions](https://news.ycombinator.com/item?id=49574778) · [HN on why nobody practises](https://news.ycombinator.com/item?id=49575215)

Both views hold under different conditions. Skip tabletops for a failure mode you can remove this quarter. Remove it instead. Run them for rare, high-stakes events that you cannot engineer away. Region loss, credential leaks and restores fit that description. Run them for coordination problems no code fixes, such as who talks to customers. Teams with few real incidents need them most. A September 2026 commenter made the point directly. If you never have outages, get creative with tabletops or break a production-like environment on purpose. [HN on tabletops when outages are rare](https://news.ycombinator.com/item?id=49585241)

**Tabletops versus live tests.** A September 2024 commenter doubted that chaos tools make good drills. Anything an automated monkey can break is easy to detect. They preferred periodic manual failovers. An October 2026 commenter described Google's DiRT as scheduled breakage with a plan. Even planned tests can miss key failure modes. Use tabletops to find missing access and unclear ownership. Use live tests to prove a failover or a restore actually works. [HN on chaos tools versus drills](https://news.ycombinator.com/item?id=41678110) · [HN on planned disaster recovery testing](https://news.ycombinator.com/item?id=50170681)

## Checklist

- Pick one scenario per quarter. Rotate through all seven within two years.
- Write the exercise as a YAML file. Dry-run it with `--no-wait`.
- Assign facilitator, incident commander, on-call players and a scribe. Add an observer from another team.
- Require concrete actions. Players open real tools with their own accounts.
- Release injects on a clock. Do not wait for the team.
- Debrief for 30 minutes. File every gap as a ticket with an owner and a date.
- Follow each tabletop on access or restore with a live test within a month.
