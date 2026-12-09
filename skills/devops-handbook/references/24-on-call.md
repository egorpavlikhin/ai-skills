# On-call

[Back to the guide](index.md)

On-call is the arrangement that puts a named person between a production failure and the users who feel it. This chapter covers when you need a rotation and how to size it. It also covers escalation, pay and burnout. It also covers toil and the shift handoff, with a worked rotation and a handoff template you can copy. On-call quality depends on what pages people. Read [Alert design](22-alert-design.md) for paging rules and [SLOs and error budgets](23-slos-and-error-budgets.md) for deciding what deserves a page. What happens once a page turns into an incident is in [Incident response and postmortems](25-incident-response-and-postmortems.md).

## What on-call is for

An on-call engineer has one job. They keep the service running during their shift and leave a clear record of what they did. Practitioners keep returning to the same picture. One commenter with years on large cloud services described the on-call engineer as the bus driver. The driver documents every step in the ticket and updates operational docs while working. The driver does not own long-term fixes. A ticket that reads only "manual intervention, resolved" after three hours is worthless to the next person. Another commenter compared the role to medical triage. Stabilize the patient with restarts or scaling, then file follow-up tickets for the root causes into the pool of work the whole team shares. [HN on on-call as the bus driver](https://news.ycombinator.com/item?id=41654521) · [HN on on-call as triage](https://news.ycombinator.com/item?id=41618305)

The same threads name what on-call is not. One 2024 manager described a rotation that also handled bugs, customer support and reporting. A reply called that an organizational smell. Routine work had no owner. The rotation became the place where unowned work landed. Urgent work and routine work need different owners. A rotation that absorbs everything nobody else owns will never get quieter. [HN on the org smell](https://news.ycombinator.com/item?id=41654805)

The handbook's recommendation: write a one-paragraph charter for each rotation. Name the services it covers, the response time it promises and the work it explicitly does not do. Put the charter at the top of the runbook index.

## Decision test: do you need a rotation at all

Not every system needs someone reachable at 3 a.m. A 2024 commenter asked whether a small startup serving one time zone really needed night coverage. Their answer was usually no. A June 2026 platform engineer described a narrow scope instead. Only the paging tool could reach them off hours. It paged only for critical downtime. [HN on whether you need night coverage](https://news.ycombinator.com/item?id=41654621) · [HN on paging only for critical downtime](https://news.ycombinator.com/item?id=48708521)

The absence of a rotation is not the absence of on-call. A 2024 commenter on a small agency team said that with no rotation every engineer was on call all the time. A formal rotation would let them ignore their phone when off duty. Another commenter called the "everyone keeps an eye out" model a terrible solution for the same reason. [HN on everyone being on call](https://news.ycombinator.com/item?id=42224638) · [HN on informal on-call](https://news.ycombinator.com/item?id=40034887)

| Question | If yes | If no |
|---|---|---|
| Does an hour of night downtime cost more than a month of on-call pay? | Staff a night rotation | Business-hours response is enough |
| Are your users in more than one region? | Consider follow-the-sun or split shifts | One time zone covers most traffic |
| Can the service degrade safely until morning? | Write a runbook step that disables the feature and defers the page | Someone must be reachable |
| Is anyone informally answering calls today? | Formalize it and pay for it | Keep business hours and say so publicly |
| Do fewer than five people know the system? | Fix staffing before you add a rotation | A rotation is viable |

This is the handbook's synthesis, not a sourced claim.

## Sizing the rotation

The Google SRE book gives the most quoted staffing arithmetic. SREs spend no more than 25% of their time on call. With a primary and a secondary on week-long shifts, a single-site team needs at least eight engineers. A dual-site team needs at least six per site. The same chapter sets an upper bound on load. Each incident takes about six hours of follow-up. That allows at most two incidents per 12-hour shift. [Google SRE book on being on-call](https://sre.google/sre-book/being-on-call/)

Most teams cannot staff eight people per rotation. HN commenters have questioned the arithmetic itself. One 2024 commenter asked what a 13-minute response time means across a week-long shift. Does the engineer never leave the house for seven days? Response time and shift length interact. A five-minute response target with a week-long shift is a week of house arrest. A thirty-minute target makes a week bearable. [HN on response time and shift length](https://news.ycombinator.com/item?id=41654761)

Rotation frequency also has a lower bound. A Danish commenter described a rotation of almost fifty people. Each person served one week a year. That turned out unsustainable because people forgot how to handle common issues, fill out incident reports and hand off correctly. A 2025 commenter made the same point from the other side. Someone on call often becomes fluent in the diagnostic tools. Someone on call once every five months never does. [HN on a fifty-person rotation](https://news.ycombinator.com/item?id=42220236) · [HN on tool fluency](https://news.ycombinator.com/item?id=43403235)

The handbook's recommendation: aim for one primary week in four to one in eight. Below one in four the load becomes a second job. Above one in eight the skills decay. Add shadow shifts or drills if the rotation is larger.

## Shift shapes

Week-long shifts are the default because tools make them easy. Practitioners report several better shapes for specific conditions.

- **Split weekday and weekend.** One 2024 team paired engineers per area and ran Monday midday to Friday midday on weekdays. A separate weekend shift ran from Friday midday to Monday midday. The weekend paid double the weekday rate. Nobody was on call more than once a month. [HN on split weekday and weekend shifts](https://news.ycombinator.com/item?id=42223237)
- **Short blocks.** Another team ran Monday and Tuesday, Wednesday and Thursday, Friday alone and then the weekend. The team size must not divide evenly into the number of blocks. Otherwise the same people always draw the weekend. Swaps also become easier because a two-day block is easy to trade. [HN on two-day blocks](https://news.ycombinator.com/item?id=42219512)
- **Day and night split.** One commenter liked alternating a business-hours week with an evenings-and-weekends week. Total hours stayed the same. Planning life around a reasonable response time became easier. [HN on day and night splits](https://news.ycombinator.com/item?id=42219390)
- **Follow the sun.** Three sites eight hours apart each cover their own working day. A 2024 commenter found two- or three-day shifts with follow-the-sun worked best. Week-long shifts worked worst. [HN on follow-the-sun](https://news.ycombinator.com/item?id=42219559)

Handoff timing matters as much as shift length. A 2024 commenter pointed out that a Friday-evening handoff meeting is a meeting nobody wants. Moving the handoff earlier in the day creates a gap between the sync and the actual change of responsibility. Hand off mid-morning on a working day. [HN on handoff timing](https://news.ycombinator.com/item?id=42219390)

## Worked example: a six-person rotation as code

Scheduling is a recurring source of friction. A 2024 commenter listed the pain points. They included split weekday and weekend shifts and people joining without reshuffling everyone. Holiday policies and shadow shifts for new people added more work. Another 2026 commenter described a homegrown tool that read a spreadsheet and configured the paging service from it. [HN on scheduling pain](https://news.ycombinator.com/item?id=41102587) · [HN on a spreadsheet-driven rotation](https://news.ycombinator.com/item?id=46575313)

Keep the rotation rules in version control and generate the schedule from them. The following example describes a six-person team with a weekday block and a weekend block.

```yaml
# rotation.yaml: one service team, one site, business-hours users
team: payments-api
timezone: Europe/Berlin
people: [ana, bo, chen, dee, eli, fay]
shifts:
  - name: weekday
    days: [mon, tue, wed, thu]
    start: "10:00"        # handoff during working hours, never on a Friday evening
    hours: 96
  - name: weekend
    days: [fri, sat, sun]
    start: "10:00"
    hours: 72
roles:
  primary: {ack_minutes: 5}
  secondary: {ack_minutes: 10, escalate_to: eng-manager}
rules:
  max_shifts_per_person_per_6_weeks: 2
  min_gap_days: 7
  shadow_shifts_before_primary: 2
  recovery: "half day off after any page between 22:00 and 07:00"
```

The checker below builds six weeks of slots and verifies the fairness rules. It fails the build when a rule breaks.

```python
import sys, collections, datetime as dt
import yaml

cfg = yaml.safe_load(open(sys.argv[1]))
people, shifts, rules = cfg["people"], cfg["shifts"], cfg["rules"]
start = dt.date(2027, 1, 4)  # a Monday
days = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"]
slots = [(start + dt.timedelta(weeks=w, days=days.index(s["days"][0])), s["name"])
         for w in range(6) for s in shifts]

# Shift the order by one after each full pass. An even team with two
# shifts a week otherwise gives the same half of the team every weekend.
order = []
for k in range(len(slots) // len(people) + 1):
    order += people[k % len(people):] + people[:k % len(people)]
plan = []
for i, (day, name) in enumerate(slots):
    secondary = plan[i - 2][2] if i >= 2 else people[-1 - i]
    plan.append((day, name, order[i], secondary))

load = collections.Counter(p for _, _, p, _ in plan)
weekends = collections.Counter(p for _, n, p, _ in plan if n == "weekend")
problems, last = [], {}
for day, name, p, s in plan:
    if p == s:
        problems.append(f"{day}: {p} is primary and secondary")
    if p in last and (day - last[p]).days < rules["min_gap_days"]:
        problems.append(f"{day}: {p} back on primary too soon")
    last[p] = day
if max(weekends.values()) - min(weekends.get(p, 0) for p in people) > 1:
    problems.append(f"weekend load is uneven: {dict(weekends)}")
problems += [f"{p} has {n} shifts" for p, n in load.items()
             if n > rules["max_shifts_per_person_per_6_weeks"]]
print("problems:", problems or "none")
sys.exit(1 if problems else 0)
```

The first version of this script walked the list without the shift. With six people and two blocks a week, ana, chen and eli drew every weekday block. Bo, dee and fay drew every weekend. The weekend check caught the imbalance. This is the same trap the two-day-block commenter described. The fix is one line. The lesson is that fairness rules belong in code because the failure only appears over several weeks.

The person who was primary two slots earlier becomes secondary. That person still remembers the recent state of the system. Run the checker in CI on every change to the rotation file.

## Escalation

Escalation exists so the primary does not have to be perfect. One 2025 commenter described their preferred chain. The primary gets five minutes. Then the secondary gets five minutes. Then something drastic happens, either the whole team or a manager. The commenter's point was that this redundancy lets the primary go for a run or see a film. An occasional five-minute delay is a fair price. Rested responders probably lower total time to recovery. [HN on a primary, secondary and drastic escalation chain](https://news.ycombinator.com/item?id=43398095)

Some large companies escalate unacknowledged pages up the management chain automatically. A 2024 commenter described pages that climbed the org chart every 30 minutes through the directory service. Managers carried pagers as a result. Ops culture sharpened quickly when a director got paged. The approach also revealed teams that had never set up paging. [HN on escalating up the org chart](https://news.ycombinator.com/item?id=41665199)

Senior engineers can form a second tier. One 2024 commenter served as the escalation path for six teams on a six-week rotation. [HN on a senior escalation tier](https://news.ycombinator.com/item?id=41678038)

Runbooks decide when to escalate. A 2024 commenter argued that the escalation process is the most important part of any runbook. Some runbooks disable a feature until business hours instead of waking anyone. The same commenter warned that rare incidents create their own risk. New hires stop learning by osmosis. Periodic training then has to replace real pages. [HN on runbook escalation](https://news.ycombinator.com/item?id=41677492)

Give the on-call engineer real authority. A former Google SRE on an ads rotation said the on-call could cancel scheduled downtime, pause deploys, stop abusive jobs and invoke a senior vice president if two groups fought. A 2025 commenter added that on-call engineers should have free rein to change anything in their ops environment. The pitch to management is that the interruptions will eventually fall. [HN on on-call authority at Google](https://news.ycombinator.com/item?id=45688917) · [HN on free rein to fix the environment](https://news.ycombinator.com/item?id=44516944)

## Compensation

Compensation is the most argued on-call topic on HN. The practical options are a flat standby payment, per-page payment, time off in lieu, a salary uplift or nothing.

Concrete figures appear in the threads. A Danish commenter received about 7,200 DKK per week of standby. Each started hour of paged work paid 150% of the hourly rate. A page at 22:00 and another at 03:00 paid two hours each even if each fix took five minutes. A 2026 commenter's employer paid close to $1,000 a month plus phone and internet for being on call. [HN on Danish on-call pay](https://news.ycombinator.com/item?id=42220236) · [HN on a monthly on-call stipend](https://news.ycombinator.com/item?id=48710831)

The case for explicit pay rests on incentives. A 2024 commenter proposed a flat standby rate plus a per-page payout that rises outside business hours. Management then sees the cost of fragile engineering. Another commenter proposed double pay or an hour of leave per on-call hour. A telecom veteran told the strongest version of the story. Their first rotations on a new system were hell. The team taught first-line staff to restart the right components and fixed bugs by day. The calls stopped. The rotation was eventually cancelled. The commenter noted that pay tied to pages would have rewarded the opposite. [HN on standby plus per-page pay](https://news.ycombinator.com/item?id=42219611) · [HN on double pay or leave](https://news.ycombinator.com/item?id=41654462) · [HN on a rotation that paid itself out of existence](https://news.ycombinator.com/item?id=41103032)

Law shapes the options. A German commenter described mandatory rest periods after paged work. A noisy application that paged nightly stalled the whole team's daytime work. Product managers suddenly cared. A 2025 commenter noted that some European employers limit on-call frequency to one week in six. [HN on German rest-time rules](https://news.ycombinator.com/item?id=43502282) · [HN on European on-call limits](https://news.ycombinator.com/item?id=43499505)

## Where practitioners disagree

**Separate on-call pay versus pay folded into salary.** One camp says separate pay is the only honest signal. Two June 2026 commenters described a company that converted on-call pay into a one-time salary raise fifteen years ago. Later hires got nothing. Then teams without on-call were told to start it with no adjustment. One of them concluded that folding the pay into salary removes the incentive to reduce on-call work. The other camp worries about the opposite effect. A 2024 commenter said bonuses normalize on-call and can reward dragging out incidents. A 2026 reply argued that segregated pay penalizes the team that builds a quiet system. [HN on pay folded into salary](https://news.ycombinator.com/item?id=48709235) · [HN on the lost incentive](https://news.ycombinator.com/item?id=48710456) · [HN on bonuses normalizing on-call](https://news.ycombinator.com/item?id=41097274) · [HN on the penalty for quiet systems](https://news.ycombinator.com/item?id=48713617)

Separate pay is reasonable when page volume varies a lot between teams. It also works where law requires it or where management will not otherwise see the cost. Salary-inclusive pay is reasonable when the role says so at hiring and the load is low and stable. Both models need a cap on load and a recovery rule. Neither model works if leadership keeps adding pages.

**Developers on call versus a dedicated operations tier.** A 2025 commenter called on-call a managerial duty that is toxic for developers. Their objection was to doing development and operations at the same time. A sibling comment from the same thread accepted developer on-call if development duties pause during the shift. An August 2026 commenter took the opposite view. They liked on-call because a rotation makes each person deal with what they create. Without a rotation, conscientious people fix operational issues quietly and look unproductive. [HN on on-call as a managerial role](https://news.ycombinator.com/item?id=43400898) · [HN on pausing development during on-call](https://news.ycombinator.com/item?id=43406753) · [HN on rotations making ownership visible](https://news.ycombinator.com/item?id=49494593)

Developer on-call suits teams that own their service end to end and can fix what pages them. A dedicated tier suits regulated environments and very large fleets. It also suits services where runbooks can resolve most pages without code changes. A 2024 commenter described a staffed overnight team abroad that could start and roll back deployments from runbooks. [HN on a staffed overnight tier](https://news.ycombinator.com/item?id=42228131)

**Whether 3 a.m. response works at all.** A 2025 commenter argued that someone woken at 3 a.m. cannot think clearly or push a production change alone. A reply said the on-call has to be trusted with that call. Another commenter's mentor framed the goal modestly: patch the hole in the tire and get the car to the service centre. The handbook's synthesis is that night response should aim for mitigation only. Root-cause work waits for daylight. [HN on the 3 a.m. myth](https://news.ycombinator.com/item?id=43396041) · [HN on trusting the on-call](https://news.ycombinator.com/item?id=43398599) · [HN on patching the tire](https://news.ycombinator.com/item?id=43406753)

## Toil and the on-call day job

Google defines toil as manual, repetitive, automatable and tactical work with no enduring value. Toil grows linearly with the service. The SRE book sets a goal of keeping toil below 50% of each SRE's time. A February 2026 commenter used that definition to separate toil from creative work in a debate about AI tools. [Google SRE book on eliminating toil](https://sre.google/sre-book/eliminating-toil/) · [HN on the definition of toil](https://news.ycombinator.com/item?id=47076376)

Toil reduction is the on-call engineer's day job between pages. A 2024 commenter said on-call staff should not do feature work during their shift. Quiet hours on shift go to making on-call itself less painful. Another commenter appointed an "operational excellence czar" outside the rotation. That person carried long investigations across shifts and planned fixes for repeating problems. The mandate was 20% of their time. [HN on no feature work during the shift](https://news.ycombinator.com/item?id=41655247) · [HN on an operational excellence czar](https://news.ycombinator.com/item?id=41654516)

Incentives often push the other way. A 2025 commenter noted that performance reviews rarely credit alert tuning or runbook updates. A rational engineer might snooze alerts until the rotation ends. The commenter had never seen anyone do so. Make toil reduction a tracked deliverable in the sprint. Review the page count in the same meeting as feature progress. [HN on perverse on-call incentives](https://news.ycombinator.com/item?id=43500477)

Code quality feeds back into on-call. A March 2026 commenter said a quieter on-call is the main reason owners keep AI-assisted code clean. Another March 2026 commenter credited strict review, static verification and tests for the quietest rotation of their career. [HN on AI code and on-call load](https://news.ycombinator.com/item?id=47391716) · [HN on a quiet rotation](https://news.ycombinator.com/item?id=47542560)

## Burnout

Burnout on HN shows up as specific behaviour. A 2025 commenter described carrying a second phone and taking calls in supermarkets. One of their jobs ran a one-in-two rotation for £30 a month toward broadband. A December 2025 commenter who did hospital IT on call reported lasting trauma symptoms. An October 2025 commenter wrote during the AWS outage that they would never take an on-call job again. [HN on the weight of carrying a pager](https://news.ycombinator.com/item?id=43421826) · [HN on lasting effects](https://news.ycombinator.com/item?id=46216691) · [HN on leaving on-call](https://news.ycombinator.com/item?id=45641475)

Alert fatigue is the most common cause. A 2024 commenter repeated the phrase three times for emphasis. When the same alert fires again and again, deviance becomes normal. The commenter's remedies were concrete. Give a paged engineer the morning off after a night incident. Root-cause the recurring pages. Put everyone who touches a system on call for it. A 2025 commenter showed where unchecked fatigue ends. Their postmortems routinely noted that alerts fired but were ignored until customers complained. Promised days off had quietly disappeared. [HN on alert fatigue](https://news.ycombinator.com/item?id=41654011) · [HN on normalized deviance](https://news.ycombinator.com/item?id=44517585)

The handbook's recommendation: track four numbers per rotation each month. Count pages per shift and night pages per shift. Count pages with no action taken. Count hours of recovery time actually used. Raise an alarm when night pages exceed two per week or when recovery time goes unused. See [Alert design](22-alert-design.md) for how to cut the pages themselves.

## Handoffs

The handoff is where context gets lost. One commenter said handover keeps longer investigations from being dropped. Another described a regular mid-week meeting to pass the baton. [HN on handover meetings](https://news.ycombinator.com/item?id=41654521) · [HN on mid-week handovers](https://news.ycombinator.com/item?id=41655247)

Use a written template. Post it in the team channel at the handoff time and keep it short enough to read in five minutes.

```markdown
## On-call handoff: payments-api, 2027-01-11 10:00 CET
Outgoing: ana   Incoming: chen   Secondary: ana

### Open incidents and investigations
- INC-4412 (SEV3) Elevated 502s from card-auth in eu-west. Mitigated by
  scaling to 12 pods. Root cause unknown. Next step: compare connection
  pool metrics before and after the 2027-01-09 deploy. Owner after handoff: chen

### Pages this shift
| When (CET) | Alert | Action | Actionable? |
|---|---|---|---|
| Sat 03:12 | CardAuthErrorBudgetBurn | scaled pods | yes |
| Sun 14:40 | DiskSpaceWarning db-replica-2 | none, self-cleared | no: ticket OPS-88 to fix threshold |

### Changes in flight
- Feature flag `new-3ds-flow` at 10% (owner: bo). Kill switch: flag off in console.
- Database migration 0142 expand phase done. Contract phase scheduled Wed.

### Watch items
- Vendor status page shows degraded SMS delivery in APAC.

### Runbook and alert debt created
- Runbook card-auth.md step 4 points to a removed dashboard. Ticket OPS-89.

### Recovery owed
- ana: half day for the Sat 03:12 page.
```

The "Actionable?" column feeds alert tuning. The "Recovery owed" line makes recovery time visible to the manager.

## Failure walkthrough: a rotation that decays

This composite walkthrough shows how a healthy rotation decays. It is the handbook's synthesis, assembled from the threads cited in this chapter.

1. A team of six starts a rotation for a new service. The team fixes the noisiest alerts. Pages drop to two a week.
2. Two people leave and are not replaced. Nobody recomputes the load.
3. A product push skips the alert review. Pages climb back to five a week.
4. The secondary role lapses. The primary now has no backup.
5. A noisy disk alert fires nightly. People snooze it. A real disk exhaustion looks the same and goes unnoticed. Customers report the outage first.
6. The postmortem action item is to "be more vigilant".

The fix sequence runs the other way. First restore the secondary, even if that means borrowing people from a neighbouring team. Next delete or downgrade every alert that fired without action in the last month. Then cap the rotation at the sizing rule and escalate the staffing gap to management in writing. Finally replace the vigilance action item with a change to the alert. [Incident response and postmortems](25-incident-response-and-postmortems.md) explains why "be more careful" is not an action item.

## Tooling and vendor risk

Paging tools hold your escalation chains and schedules. That makes switching expensive. A February 2026 commenter warned that per-seat prices rise once escalation policies depend on the tool. Product retirements force migrations too. Atlassian says existing Opsgenie customers can keep using the product until December 15, 2027. The product shuts down after that date. [HN on paging tool lock-in](https://news.ycombinator.com/item?id=47088882) · [Atlassian on the Opsgenie migration](https://www.atlassian.com/software/opsgenie/migration)

The handbook's recommendation: keep rotation definitions and escalation rules in a repository, as in the worked example. The vendor then becomes a delivery mechanism. Send a periodic test page. A former Google SRE said their team did so to make sure the pager actually beeped. [HN on test pages](https://news.ycombinator.com/item?id=45688917)

Practice outside real incidents. A September 2026 commenter who ran SRE at a hedge fund held a weekly tabletop replay of the prior week's outage. See [Tabletop exercises](33-tabletop-exercises.md) for scenarios. [HN on weekly tabletop replays](https://news.ycombinator.com/item?id=49581266)

## Checklist

- The rotation has a written charter that names its services, response time and excluded work.
- Shift frequency is between one week in four and one week in eight per person.
- A secondary exists and escalation timers are explicit.
- The rotation schedule is code and a CI check enforces fairness rules.
- Handoffs happen mid-morning on a working day using a written template.
- Compensation is written down, matches local law and includes recovery time after night pages.
- Pages per shift, night pages and unactioned pages are reviewed monthly.
- Every unactioned page produces an alert change, not a reminder to be vigilant.
- The on-call engineer does no feature work during the shift and owns toil reduction.
- New members shadow at least two shifts and the team drills when real pages are rare.
