# Incident response and postmortems

[Back to the guide](index.md)

An incident is the period when normal work stops and a group of people coordinate to restore a service. A postmortem is how the organization learns from that period. This chapter covers incident roles, severity levels, communication and status pages, timelines and blameless postmortems. It also covers the criticism of "blameless", the debate about root causes and the hard part that most teams skip: finishing the action items. It includes a status update template, a postmortem template and a small linter that keeps action items honest. The person who gets paged first is covered in [On-call](24-on-call.md). Real outage reports from AWS, Cloudflare, Google and others are analysed in [Learning from public outages](26-learning-from-public-outages.md). Practice scenarios are in [Tabletop exercises](33-tabletop-exercises.md).

## Declaring an incident

Declare early. Declaring costs a channel and a few minutes. Not declaring costs coordination when it matters most. The handbook's recommendation: any on-call engineer may declare an incident without approval. Downgrading later is free.

Severity sets who joins, how fast and who must be told. Keep the scale small and tie each level to user impact rather than to internal cause.

| Severity | User impact | Response | Communication |
|---|---|---|---|
| SEV1 | Core function down for many users, data loss or security breach in progress | Incident commander assigned at once, all hands available, executives informed | Status page within 15 minutes, updates every 30 minutes |
| SEV2 | Core function degraded or a major feature down | Incident commander assigned, owning team engaged | Status page within 30 minutes, updates every hour |
| SEV3 | Minor feature degraded, workaround exists | Owning team handles in working hours | Status page optional, ticket updates |
| SEV4 | No user impact yet, risk identified | Ticket | None |

This table is the handbook's synthesis, not a sourced standard. Pick numbers that your team can actually meet. A status-page promise you miss does more damage than no promise.

## Roles

The Google SRE book describes the classic split. The incident commander holds the overall picture and assigns work. The operations lead and their team are the only people who change the system during the incident. A communications lead sends updates. A planning lead handles longer-running needs such as handoffs and tracking. The commander holds every role that they have not delegated. [Google SRE book on managing incidents](https://sre.google/sre-book/managing-incidents/)

Small teams can still apply the split with two people. A 2017 commenter on the GitLab database incident argued that any ops response needs two people. One triages. The other talks to stakeholders and gathers help. The commenter compared the second person to an army radio operator who frees the commander to decide. [HN on separating triage from communication](https://news.ycombinator.com/item?id=13537807)

A November 2026 commenter recalled a good large-company setup. It had two shared notes pages. One was a free-form chat with technical details. The other was curated by major incident managers. It held the current state, impact, theories and the teams working on each. A reply suggested FEMA's Incident Command System training as a foundation. [HN on curated incident notes](https://news.ycombinator.com/item?id=50631719) · [HN on ICS training](https://news.ycombinator.com/item?id=50632414)

Technical leadership changes the feel of the room. A 2025 former Google SRE said war rooms gave responders licence to refuse all other work. Competent leaders contributed by writing queries and asking the right questions. At another company the leaders did not understand the service. They could only demand updates. They yelled. [HN on war rooms](https://news.ycombinator.com/item?id=43152904)

## Running the first thirty minutes

The incident commander's main job is to keep the problem-solving effort moving. An article on "dead air" during incident calls described a common failure. One responder says they see odd log lines and goes quiet for five minutes. Everyone else waits on that hunch. A 2024 commenter agreed the pattern is real. The group tends to latch onto the first "let me check something" idea. The commander should break the silence. Ask the responder to share the screen and post the query link. Ask when the log lines started. [HN on dead air during incident calls](https://news.ycombinator.com/item?id=39753425)

Mitigate before you diagnose. A 2025 FAANG incident lead reviewed the Cloudflare November 2025 outage. Their view was that standard practice is to roll back to a known good state. Reliability depends less on bug-free code than on seeing the link between changes and behaviour quickly. Rollback has to be available too. Another commenter described begging people in charge to try a rollback while those people preferred to keep investigating. [HN on rollback first](https://news.ycombinator.com/item?id=45976044) · [HN on resistance to rollback](https://news.ycombinator.com/item?id=46060124)

Rollback is not free in every case. A December 2025 commenter warned that a rollback process nobody has practised is a risk in itself. The handbook's recommendation: write the default mitigation for each service into the runbook ahead of time. Rehearse the rollback during calm periods. See [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md). [HN on unrehearsed rollbacks](https://news.ycombinator.com/item?id=46163364)

Work several hypotheses in parallel. During the November 2025 Cloudflare outage, a Cloudflare commenter explained that the bad feature file was a candidate within 30 minutes. A concurrent DDoS campaign made an attack look more plausible. Nothing in the changelogs seemed to explain why the file had grown. The team also lacked an automated way to roll the file back. [HN from Cloudflare on parallel theories](https://news.ycombinator.com/item?id=45979057)

## Communication and status pages

Status pages lag reality. A November 2025 Ask HN thread asked why. A former cloud provider engineer walked through the chain. Alarms fire after 3 to 15 minutes of degradation. The on-call validates the problem. A manager joins. A director decides whether to post. Communications and legal staff review the wording. The best case is over half an hour. A former SRE at an incident tooling vendor said the update is usually manual and often forgotten. Some companies also prefer not to admit downtime. A May 2026 commenter added that AWS alarms often need three consecutive bad five-minute periods before anyone is paged. [HN on why status pages lag](https://news.ycombinator.com/item?id=45810781) · [HN on manual status updates](https://news.ycombinator.com/item?id=45816621) · [HN on alarm windows](https://news.ycombinator.com/item?id=48279934)

Users notice the lag. A 2024 Kagi user said a green status page during a real outage made them uneasy. A June 2025 commenter found that Firebase acknowledged a Google Cloud outage while the Google Cloud status page still showed everything green. A November 2026 commenter said GitHub's status page had become like an asymptomatic patient. Red means a problem. Green means maybe. An April 2026 commenter added that per-service uptime is a managed number. The number that matters is what users experience. [HN on a green page during an outage](https://news.ycombinator.com/item?id=39020201) · [HN on Google Cloud's green page](https://news.ycombinator.com/item?id=44261461) · [HN on GitHub's status page](https://news.ycombinator.com/item?id=50366293) · [HN on per-service uptime](https://news.ycombinator.com/item?id=47933451)

"Too busy fixing to update" does not satisfy customers. A July 2026 commenter left a hosting provider partly because outages showed green while forum threads filled up. The provider then went hours between updates. [HN on missing updates](https://news.ycombinator.com/item?id=49052875)

Host the status page away from the systems it reports on. A 2026 commenter noted that some VPS providers host their own website elsewhere for exactly this reason. A February 2026 commenter put it bluntly after a CDN outage. If your alerting depends on the broken system, you learn about the outage from social media like your customers do. [HN on hosting status pages elsewhere](https://news.ycombinator.com/item?id=47753970) · [HN on monitoring on the same infrastructure](https://news.ycombinator.com/item?id=46968346)

The status page should also carry the follow-up. A 2025 commenter listed GitLab, Hetzner, GitHub and Bitbucket incidents whose status entries link to the postmortem and its prevention steps. [HN on linking postmortems from status entries](https://news.ycombinator.com/item?id=45202847)

Use a fixed template so the communications lead never starts from a blank page.

```markdown
**[Investigating | Identified | Monitoring | Resolved]** · SEV2 · 14:32 UTC
**What is affected:** Card payments in the EU fail for about 30% of attempts.
**What is not affected:** Saved cards in the US, refunds, the dashboard.
**What we are doing:** We rolled back the 13:58 deploy and are watching error rates.
**What you can do:** Retry failed payments after 15:00 UTC. No action is needed for completed payments.
**Next update:** 15:00 UTC or sooner if the status changes.
```

Every update names a next update time. Keep that promise even when nothing has changed. Say "no change" rather than staying silent.

## Timelines

The timeline is the backbone of the postmortem. Build it from evidence, not from memory. Chat logs, deploy records, alert history and status page posts all carry timestamps. A scribe or a bot should capture decisions in the incident channel as they happen.

Readers check timelines closely. A January 2026 commenter on Cloudflare's route leak report asked for status page post times in the timeline. Impact ended 12 minutes before the first status post. A May 2026 commenter caught a report that claimed the root cause was identified before the event that caused it. A 2024 commenter sketched a good timeline as times and observed facts. That means "at 14:02 we observed POST failures", not "at 14:02 the tooling failed us". [HN on status post times in timelines](https://news.ycombinator.com/item?id=46739384) · [HN on an inconsistent timeline](https://news.ycombinator.com/item?id=48211720) · [HN on facts in timelines](https://news.ycombinator.com/item?id=41301553)

The handbook's recommendation: include five timestamps for every incident. Record when impact started and when it was detected. Record when someone acknowledged it, when it was mitigated and when it was resolved. The gaps between them show where to invest. A long detection gap points to [alert design](22-alert-design.md). A long gap from acknowledgment to mitigation points to runbooks and rollback.

## Blameless postmortems

The SRE book frames the blameless postmortem as a review that focuses on contributing causes without blaming individuals for bad behaviour. An October 2026 commenter in the thread announcing the book's second edition singled out a passage on blame. Blame lets people discharge discomfort. Hindsight bias makes past events look predictable. Blamelessness shifts responsibility from people to the systems and processes that allowed the incident. It assumes people acted in good faith with the information they had. [Google SRE book on postmortem culture](https://sre.google/sre-book/postmortem-culture/) · [HN on the second edition's view of blame](https://news.ycombinator.com/item?id=50072832)

Blameless does not mean responsibility-free. A 2019 commenter separated avoiding blame from acknowledging responsibility. Never target the engineer who deployed the change. Do own the tooling or process that let the unsafe change through. A 2024 commenter called blameless and shared responsibility two halves of one coin. The person who triggered the event is not culpable if they acted reasonably and followed procedure. [HN on blame versus responsibility](https://news.ycombinator.com/item?id=20341045) · [HN on shared responsibility](https://news.ycombinator.com/item?id=39177730)

Blamelessness lives in phrasing and in culture. A 2025 commenter argued that names can stay in an internal postmortem. Removing them hides facts and defeats the purpose. Their test has two parts. A sentence with a value judgement is not blameless. A culture where any name invites blame is not blameless either. Anonymization will not fix a broken culture. [HN on phrasing and culture](https://news.ycombinator.com/item?id=44189530)

Phrasing examples help reviewers. "The engineer forgot to check the target host" carries a judgement. "The command accepted a production host without confirmation" describes the system. The second sentence also suggests the fix.

## The criticism of "blameless"

A sizeable group of practitioners thinks "blameless" has gone too far. In January 2026 a thread about a flawed management paper turned into a debate on the topic. One commenter said blameless culture can be taken so far that a consistently careless person is protected for years. Bad actors learn they can blame the system. Another said they had watched a toxic colleague thrive under blameless norms until caught sabotaging work. A 2025 commenter said they keep seeing "blameless" used as cover for lying about why something happened. [HN on blameless taken to extremes](https://news.ycombinator.com/item?id=46755969) · [HN on toxicity under blameless norms](https://news.ycombinator.com/item?id=46756162) · [HN on blameless as cover](https://news.ycombinator.com/item?id=43877716)

Defenders answered with conditions rather than denial. One January 2026 reply said blameless procedures assume good faith. When someone refuses to address a material error, the organization switches to accountability procedures. Another said postmortems are the wrong place for HR issues. Personnel problems belong in private. A third argued that a person who keeps failing is still a system failure. The system hired them and kept them in the role. An October 2026 commenter noted that blameless was never meant to absolve gross negligence. Pilots can still lose their jobs after an air accident investigation. [HN on good faith as the precondition](https://news.ycombinator.com/item?id=46756905) · [HN on keeping HR out of postmortems](https://news.ycombinator.com/item?id=46757816) · [HN on hiring as a system failure](https://news.ycombinator.com/item?id=46755346) · [HN on gross negligence](https://news.ycombinator.com/item?id=50190493)

The incentive problem is real at large companies. A 2021 commenter described an ex-Amazon engineer who fought every status page update. Each postmortem became a long argument that someone else was at fault. A reply called that exceptional and said the broad culture is blameless. Another reply said many Amazon engineers see the Correction of Error process as punitive. A former Walmart leader wrote postmortems owning their team's failures twice. They were marked down in their performance review both times. [HN on an engineer avoiding blame](https://news.ycombinator.com/item?id=29474205) · [HN on Amazon's broad culture](https://news.ycombinator.com/item?id=29475756) · [HN on Correction of Error as punitive](https://news.ycombinator.com/item?id=29476203) · [HN on ownership punished in reviews](https://news.ycombinator.com/item?id=29475176)

## Where practitioners disagree

**Names in postmortems.** A 2017 commenter on GitLab's live incident notes said a public postmortem should never name individuals. Most readers will not read the whole report and will blame the named person. The 2025 commenter above argued the opposite for internal documents. Both positions hold under different conditions. Name people in internal timelines when the culture is safe and the facts depend on who knew what. Use role names in public documents. Use role names everywhere if a named engineer was ever punished after a postmortem. [HN against naming individuals](https://news.ycombinator.com/item?id=13540125)

**Learning versus accountability.** A December 2025 commenter framed blameless as separating learning from discipline. Once people feel on trial, the document turns defensive and loses signal. Accountability still happens elsewhere. The critics above want the postmortem to name repeated carelessness. The handbook's synthesis is to keep the postmortem about systems. Run a separate private process for conduct. Never let the private process pull its facts from the postmortem. [HN on separating learning from discipline](https://news.ycombinator.com/item?id=46337888)

**How much detail to publish.** Public postmortems serve customers. Internal ones serve engineers. A 2025 FAANG incident commander lead noted that the public document is high level. The internal one holds many action items, some of them quarter-long projects. Publish enough for a customer to judge the risk. Keep exploit details and personal details internal. [HN on public versus internal postmortems](https://news.ycombinator.com/item?id=45978427)

## Root cause versus contributing factors

Richard Cook's "How Complex Systems Fail" is the most cited text in these threads. Cook argues that catastrophe needs multiple failures. The search for a single root cause is fundamentally wrong. An October 2025 commenter told readers of the AWS DynamoDB postmortem to read Cook first. They argued the DNS race was not the big story. [How Complex Systems Fail](https://how.complexsystems.fail/) · [HN on reading Cook first](https://news.ycombinator.com/item?id=45685855)

Others say the debate is mostly about words. A former AWS engineer said their postmortems were called "root cause analysis". Everyone understood that incidents had several causes. The analyses always became fishbone diagrams. [HN on RCA as fishbone diagrams](https://news.ycombinator.com/item?id=46059925)

The practical risk is stopping too early. A November 2025 commenter said a good analysis of the Cloudflare outage would start from the failing `unwrap()` call. Then it would ask why one change affected so many customers. Next it would ask why detection and recovery took so long. An August 2026 commenter rejected GitHub's framing of its outage as a capacity failure. Capacity is always finite. The real question is why the system collapsed instead of shedding low-priority traffic. A May 2026 commenter warned about rushed reviews. With half a day per incident, every root cause becomes "push X was not tested enough". [HN on starting from the proximate cause](https://news.ycombinator.com/item?id=45976806) · [HN on collapse versus degradation](https://news.ycombinator.com/item?id=49384447) · [HN on shallow root causes](https://news.ycombinator.com/item?id=48297227)

The handbook's recommendation: write a "Contributing factors" section with at least three entries. Cover the trigger, the condition that let it spread and the condition that delayed detection or recovery. If you can only find one, keep asking.

## Action items and follow-through

Action items are where postmortems fail. A 2025 commenter said most organizations with a real postmortem culture still do not reliably drain the action items. Proactive reliability work is then a moot point. A December 2025 commenter put it more simply. A postmortem that changes nothing has no point. [HN on undrained action items](https://news.ycombinator.com/item?id=42593787) · [HN on postmortems that change nothing](https://news.ycombinator.com/item?id=46159725)

Regulated industries offer a stricter model. A September 2026 commenter from life sciences described corrective and preventive actions (CAPA). Each serious failure gets a root cause and a process correction. The correction is folded into standard procedures and staff retrain on it. Auditors check the evidence. The commenter admitted most software shops lack that discipline. [HN on CAPA](https://news.ycombinator.com/item?id=49744626)

Good action items share four traits. Each has a named owner, a due date and a ticket. Each also changes the system, not a person's intentions. An April 2026 commenter reviewing an AI agent postmortem added a fifth. Fix your own flaws first. Do not write action items for another team without their review. [HN on owning your action items](https://news.ycombinator.com/item?id=47924964)

Classify each item. "Detect" items shorten the time to notice. "Mitigate" items shorten the time to recover. "Prevent" items stop recurrence. A postmortem with only "prevent" items has usually missed the cheaper wins.

AI-written postmortems create a new failure mode. A September 2026 commenter said they look complete. They have root cause, timeline and action items in the right sections. They do not show what was checked or ruled out. Readers cannot tell whether the fix was tested or only sounds plausible. Another September 2026 commenter proposed a better use. Let AI handle routine incidents and turn its reports into training cases for hypothesis forming. [HN on AI postmortems](https://news.ycombinator.com/item?id=49803288) · [HN on AI reports as training cases](https://news.ycombinator.com/item?id=49574772)

## Worked example: postmortem template and linter

```markdown
# Postmortem: <short title>  (SEV2, 2027-01-11)
Status: draft | in review | final      Authors: <roles>      Review date: <date>

## Summary
Two or three sentences a customer could read.

## Impact
Users affected, duration, error rate, revenue or SLO budget consumed, data loss.

## Timeline
All times UTC. Facts only.
| Time | Event | Source |
|---|---|---|
| 13:58 | Deploy 4411 reaches 100% | deploy log |
| 14:03 | Impact starts: card auth errors at 30% | dashboard |
| 14:11 | Page fires, acknowledged 14:13 | paging tool |
| 14:32 | First status page post | status page |
| 14:40 | Rollback complete, errors back to baseline | deploy log |

## Contributing factors
- Trigger: the new connection pool limit was below peak concurrency.
- Spread: the change went to all regions in one step.
- Detection: the error alert used a 10-minute window.

## What went well
## Where we got lucky
## Action items
| Action | Type | Owner | Due | Ticket |
|---|---|---|---|---|
| Alert on pool saturation above 80% | detect | chen | 2027-02-01 | OPS-101 |
| Roll out pool settings region by region | prevent | bo | 2027-02-15 | OPS-102 |
```

"Where we got lucky" is the most useful heading after the timeline. It surfaces near misses that would have made the incident worse.

The linter below rejects drafts with missing sections, vague actions, missing owners or tickets and overdue items. Run it in CI on the postmortem repository. Run it weekly against final postmortems to report overdue items.

```python
import re, sys, datetime as dt

REQUIRED = ["Summary", "Impact", "Timeline", "Contributing factors",
            "What went well", "Where we got lucky", "Action items"]
VAGUE = re.compile(r"\b(be more careful|more vigilant|improve monitoring|add more tests)\b", re.I)

def lint(text, today):
    problems = [f"missing section: {h}" for h in REQUIRED
                if h not in re.findall(r"^## (.+)$", text, re.M)]
    block = re.search(r"^## Action items\n(.*?)(?=^## |\Z)", text, re.M | re.S)
    rows = [r for r in (block.group(1) if block else "").splitlines()
            if r.startswith("|") and not set(r) <= set("|- ")]
    for row in rows[1:]:
        cells = [c.strip() for c in row.strip("|").split("|")]
        if len(cells) != 5:
            problems.append(f"malformed row: {row}")
            continue
        action, kind, owner, due, ticket = cells
        if VAGUE.search(action):
            problems.append(f"vague action: {action}")
        if owner.lower() in ("", "team", "tbd", "everyone"):
            problems.append(f"no named owner: {action}")
        if not re.fullmatch(r"[A-Z]+-\d+", ticket):
            problems.append(f"no ticket: {action}")
        try:
            if dt.date.fromisoformat(due) < today:
                problems.append(f"overdue: {action}")
        except ValueError:
            problems.append(f"bad due date: {action}")
    return problems

found = lint(open(sys.argv[1], encoding="utf-8").read(), dt.date.today())
print("\n".join(found) or "ok")
sys.exit(1 if found else 0)
```

A draft with "Be more careful with deploys" owned by "team" fails on three counts. The fix is a concrete change to the deploy tool with a named owner.

## Failure walkthrough: an incident that ran itself

This composite is the handbook's synthesis.

1. An alert fires at 02:10. The on-call acknowledges it and starts reading logs alone. Nobody declares an incident.
2. Three more engineers join the chat. Each investigates a different theory. Nobody writes down which theories were ruled out.
3. Support asks for a status update at 02:40. The on-call is too busy to answer. The status page stays green.
4. At 03:15 someone suggests rolling back the evening deploy. A senior engineer wants to understand the bug first. The rollback waits 40 minutes.
5. The rollback fixes the problem. The postmortem lists "deploy had a bug" as the root cause and "add more tests" as the only action item.

Map each step to a fix. Step 1 needs a rule that any page with user impact gets a declared incident and a commander. Step 2 needs a scribe and a shared hypothesis list. Step 3 needs a communications role and the update template. Step 4 needs a runbook default of rollback first for recent changes. Step 5 needs the contributing factors rule and the linter. The incident did not lack skill. It lacked structure.

## Checklist

- Any on-call engineer can declare an incident. Severity levels are tied to user impact.
- Every SEV1 and SEV2 has a named incident commander and a separate communications role.
- The default mitigation for recent changes is rollback. The rollback is rehearsed.
- Status updates use a template and always name the next update time.
- The status page and incident tooling do not depend on the systems they report on.
- The timeline is built from logs and includes detection, acknowledgment and first status post.
- Postmortems describe systems, not people. Conduct issues go through a separate private process.
- Each postmortem lists at least three contributing factors.
- Every action item has an owner, a due date, a ticket and a type.
- Overdue action items are reported weekly and reviewed with the same weight as feature work.
