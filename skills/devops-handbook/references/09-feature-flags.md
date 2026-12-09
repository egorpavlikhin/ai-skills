# Feature flags

[Back to the guide](index.md)

A feature flag lets running code change behavior without a new deploy. Flags separate the deploy from the release. Teams use them to merge unfinished work, ramp features to a share of users, run experiments and switch off broken parts in an incident. Flags also add branches, state and a runtime dependency. A flag system that fails can take the product down with it. This chapter covers flag types, build versus buy, OpenFeature, implementation details that matter in an outage, kill switches and flag debt. It includes a worked cleanup process. Read it with [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) for the deploy side. See [Branching and trunk-based development](02-branching-and-trunk-based-development.md) for merging dark code. See [Configuration and secrets](15-configuration-and-secrets.md) for long-lived dynamic config.

## Why flags exist: deploy is not release

A deploy puts a build on servers. A release exposes a change to users. A November 2026 commenter who used to work at LaunchDarkly put the value plainly. Code ships dormant behind a runtime check. The team can then target users or segments and ramp gradually. A bad release no longer means a bad deployment. A December 2025 commenter made the risk argument. Deploys and releases are both risky. Doing both at once multiplies the risk. Separating them adds complexity. In their experience that complexity was easier to analyze. [HN on separating deploy from release](https://news.ycombinator.com/item?id=50393708) · [HN on risk multiplying when deploy and release coincide](https://news.ycombinator.com/item?id=46353169)

Martin Fowler's article calls these "feature toggles". This handbook uses "feature flag" throughout. [Fowler on feature toggles](https://martinfowler.com/articles/feature-toggles.html)

## Flag types

Most flag trouble comes from treating every flag the same. A September 2026 commenter spent a long time arguing with their engineering department about this. They listed experiment flags, user permission checks, plan gating, rollout flags and account configuration. Each one was being forced through one `hasFeatureFlag(user, flag)` call. A May 2026 commenter drew the line between flags and dynamic config. A flag is a gate on whether code runs. A dynamic config holds runtime values such as timeouts and limits. Flags are usually built on top of dynamic config. [HN on flags that are not all the same thing](https://news.ycombinator.com/item?id=49536328) · [HN on flags versus dynamic config](https://news.ycombinator.com/item?id=48296342)

| Type | Purpose | Expected lifetime | Who flips it | Value when the flag system is down |
|---|---|---|---|---|
| Release | Hide unfinished or risky code. Ramp a new feature. | Days to weeks | Owning team | Old behavior |
| Experiment | Compare variants against a metric | One experiment | Product and data | Control variant |
| Ops or kill switch | Turn off a dependency or feature under load or failure | Permanent | On-call | Feature on (normal path) |
| Permission or entitlement | Decide what a customer paid for | Permanent | Billing system | Must not depend on the flag system |
| Dynamic config | Tune a number or list at runtime | Permanent | Owning team | Last known good value |

The last row is not a flag. The fourth row should usually not be one. A September 2026 commenter called entitlements a huge source of confusion. Some live in auth, some in billing and some in flags. Another commenter described the result. A team gated paid features with the flag service. The service went down. Users lost access to features they had paid for. [HN on entitlements in flags](https://news.ycombinator.com/item?id=49540087) · [HN on paid features locked out by a flag outage](https://news.ycombinator.com/item?id=49538271)

The handbook's recommendation: give every flag a declared type at creation. Let the type decide the lifetime, the owner and the fallback value. Keep entitlements in the system that bills for them.

## Build versus buy

The HN record splits sharply. A November 2026 commenter's company used three flag services in five years. They called the whole effort an expensive way to run a one-row SQL lookup. Another commenter built a system for millions of daily users in about a month of part-time work. It supported targeting, segments and progressive rollout. They also chose the wrong hash for bucketing at first. Stair-step patterns in the buckets revealed the mistake. A former LaunchDarkly engineer replied that commercial systems had already solved latency. Flags stream to servers and reach browsers once from a CDN. [HN on paying for a boolean lookup](https://news.ycombinator.com/item?id=50395322) · [HN on building a flag system in a month](https://news.ycombinator.com/item?id=50396633) · [HN on what vendors already solve](https://news.ycombinator.com/item?id=50398793)

A February 2025 commenter told the strongest build story. Their team built a five nines flag system serving 200,000 queries per second. It had local caching, a predicate language, percentage rollout, ACLs and history. It took half an engineer to maintain. Management then mandated a move to LaunchDarkly. The migration caused more outages and cost more. [HN on a homegrown five nines flag system](https://news.ycombinator.com/item?id=42900398)

Pricing drives many decisions. A November 2026 commenter estimated that one million monthly active users costs about $10,000 a month on LaunchDarkly. Another described a team that evaluated a pricing flag against every user for analysis. The bill reached six figures a year. Treat both figures as anecdotes. Check current pricing yourself. [HN on per-MAU pricing](https://news.ycombinator.com/item?id=50391642) · [HN on a six-figure flag bill](https://news.ycombinator.com/item?id=49538271)

The DIY path grows. A September 2026 commenter on their second flag startup described the arc. You start with booleans in JSON. Then you want a rollout, then targeting rules, then typed values, then changes without a deploy. A November 2026 commenter suggested building in-house first as needs validation. Buy once you know exactly what you need. [HN on how DIY flag files grow](https://news.ycombinator.com/item?id=49535158) · [HN on building first to learn requirements](https://news.ycombinator.com/item?id=50399405)

| Situation | Reasonable choice |
|---|---|
| One service, deploys in minutes, a handful of flags | Config file or environment variables, changed by deploy |
| Several services, flags flipped by engineers only | Small in-house service or open-source server with local evaluation |
| Product managers flip flags, audit trail required, many SDK languages | Open-source platform or vendor |
| Experiments with statistics, many teams, compliance reviews | Vendor or mature open-source platform with an experimentation layer |
| Any of the above | Code against OpenFeature to keep the switch cheap later |

## OpenFeature

OpenFeature is a vendor-neutral API for flag evaluation. As of the snapshot its site describes it as a CNCF incubating project under the Apache 2 license. Application code calls one SDK. A provider translates those calls to a vendor, an in-house system or the flagd daemon. Hooks run around each evaluation for logging and metrics. The project also publishes the OpenFeature Remote Evaluation Protocol (OFREP). OFREP is an HTTP protocol for remote evaluation. [OpenFeature introduction](https://openfeature.dev/docs/reference/intro/) · [OpenFeature home page](https://openfeature.dev/) · [OFREP repository](https://github.com/open-feature/protocol)

Opinions differ. A May 2026 commenter who is CTO of a flag vendor said customers now arrive with OpenFeature as a requirement. Weigh that with the source in mind. A February 2025 commenter started with only an environment variable provider. They valued one API and one place where all flags were defined. A July 2024 commenter thought the spec misses dynamic config and experiments. A September 2024 commenter asked why a thin in-house shim would not do. [HN on OpenFeature adoption from a vendor](https://news.ycombinator.com/item?id=48291744) · [HN on starting OpenFeature with env vars](https://news.ycombinator.com/item?id=42902841) · [HN on gaps in the spec](https://news.ycombinator.com/item?id=40932333) · [HN asking why not a shim](https://news.ycombinator.com/item?id=41624189)

A minimal Node.js example with the in-memory provider follows. It ran against `@openfeature/server-sdk` 1.23.0, the npm version at the snapshot. Swap the provider for a real one in production.

```javascript
import { OpenFeature, InMemoryProvider } from '@openfeature/server-sdk';

await OpenFeature.setProviderAndWait(new InMemoryProvider({
  'release-checkout-v2': {
    variants: { on: true, off: false },
    defaultVariant: 'off',
    disabled: false,
    contextEvaluator: (ctx) => (ctx.plan === 'internal' ? 'on' : 'off'),
  },
  'ops-disable-recommendations': {
    variants: { on: true, off: false },
    defaultVariant: 'off',
    disabled: false,
  },
}));

const client = OpenFeature.getClient('checkout-service');

export async function renderCheckout(user) {
  const ctx = { targetingKey: user.id, plan: user.plan };
  const v2 = await client.getBooleanValue('release-checkout-v2', false, ctx);
  const recsOff = await client.getBooleanValue('ops-disable-recommendations', false, ctx);
  return { page: v2 ? 'checkout-v2' : 'checkout-v1', recommendations: !recsOff };
}
```

An internal user gets `checkout-v2`. A `pro` user gets `checkout-v1`. A misspelled key returns the code default with the error code `FLAG_NOT_FOUND`. A typo silently disables the feature. The audit script later in this chapter catches unregistered keys before they ship.

## Implementation details that matter in an outage

The evaluation path is where flags hurt production. Four details decide what happens when the flag system misbehaves.

**Evaluate locally.** Server SDKs should fetch rules and evaluate in process. A flag check then costs no network call. A November 2026 commenter from Unleash described that design. A September 2023 commenter suggested a relay proxy close to services for extra resilience. [HN on local evaluation](https://news.ycombinator.com/item?id=50391168) · [HN on relays and defaults](https://news.ycombinator.com/item?id=37612655)

**Keep the last known good rules.** A fetch failure must never reset rules to empty. The same 2023 commenter warned that falling back to defaults will eventually cause production problems. People will put things in flags that should not be there. A September 2026 commenter saw a LaunchDarkly incident flip behavior for many customers. The flags reverted to code defaults. An April 2026 commenter described the worst case. The backend goes down and 300 flags all evaluate to false. [HN on a vendor incident reverting flags to defaults](https://news.ycombinator.com/item?id=49543137) · [HN on 300 flags evaluating to false](https://news.ycombinator.com/item?id=47842119)

**Bucket with a salted, stable hash.** Hash the flag key with the user id. The same user then gets the same answer on every request. Raising the percentage keeps earlier users enabled. Salting by flag key stops the same users from landing in the first 1 percent of every rollout.

**Keep one view per request.** A February 2025 commenter suggested passing the evaluated flags down each request. Every service then sees the same values for that request. Another commenter noted that config rolled through a large fleet can take hours to converge. A flag stored in a transactional database flips at one point in time. [HN on passing flags per request](https://news.ycombinator.com/item?id=42901404) · [HN on fleet-wide config taking hours](https://news.ycombinator.com/item?id=42910106)

A small client that applies the first three rules:

```python
import hashlib
import logging


def bucket(flag_key, user_id):
    """Stable bucket 0..9999 for a user and flag."""
    digest = hashlib.sha256(("%s:%s" % (flag_key, user_id)).encode()).digest()
    return int.from_bytes(digest[:4], "big") % 10000


class FlagClient:
    def __init__(self, fetch, defaults):
        self.fetch = fetch          # returns {"key": {"percent": 25}} or raises
        self.defaults = defaults    # safe code-level value for every registered flag
        self.rules = {}

    def refresh(self):
        try:
            self.rules = self.fetch()
        except Exception:
            logging.warning("flag fetch failed; keeping last known good rules")

    def enabled(self, key, user_id):
        rule = self.rules.get(key)
        if rule is None:
            return self.defaults[key]   # KeyError for unregistered flags is deliberate
        return bucket(key, user_id) < rule["percent"] * 100
```

Tested on 20,000 synthetic users. A 25 percent rule enabled 24.98 percent. Two independent 10 percent flags overlapped on 1.01 percent of users, as independent salting predicts. Raising a flag from 25 to 50 percent kept every earlier user enabled. A failed fetch kept the previous rules.

## Kill switches

A kill switch is a permanent ops flag. On-call uses it to turn off a feature or dependency under stress. A May 2026 commenter who had worked at Shopify said the company mandated short-lived flags of two to four weeks. Operational kill switches were the one sanctioned exception. Their example was disabling Apple Pay while that integration had problems. Another commenter ran payment systems moving billions a day. They used long-lived flags as control plane levers. They labeled those flags clearly and kept other teams from touching them. [HN on kill switches as the long-lived exception](https://news.ycombinator.com/item?id=48292123) · [HN on labeled control plane levers](https://news.ycombinator.com/item?id=48292392)

A kill switch is only useful if three things hold.

1. **The off path works.** Exercise each switch on a schedule. A switch never flipped is an untested code path.
2. **The switch propagates safely.** Cloudflare's December 2025 outage came through a killswitch subsystem. Engineers used the switch to disable an internal test ruleset. The switch took its input from the global configuration system. That system skips gradual rollout. The change reached a latent Lua bug and served HTTP 500s across much of the network. [Cloudflare on the December 5, 2025 outage](https://blog.cloudflare.com/5-december-2025-outage/)
3. **The switch exists before launch.** A September 2026 commenter shipped a new behavior with a remote off switch. Users who had turned telemetry off also lost the flag fetch. The new behavior then never activated for them. They said they should have found another way to launch with a kill switch. [HN on a kill switch tied to telemetry](https://news.ycombinator.com/item?id=49815363)

After the November 2025 Cloudflare outage the company listed more global kill switches among its fixes. A November 2025 commenter pushed back. A global switch is itself a global change. They noted that wave-based rollout of configuration was missing from the list. [HN on the risk of global kill switches](https://news.ycombinator.com/item?id=45973945)

## Flags are dynamic config that can cause outages

A flag flip changes production. A flag flip is a deploy in everything but name. A February 2025 commenter with SRE experience said many incidents in large systems come from configuration changes. Configuration is harder to test than code. Another commenter at a payments company said that at scale the availability of the flag system becomes the company's availability. Flags there controlled rollouts, beta groups, backfill states and control plane gates. Mistakes caused state corruption in multi-stage migrations and thundering herds. [HN on config changes causing incidents](https://news.ycombinator.com/item?id=42910106) · [HN on flag nines becoming company nines](https://news.ycombinator.com/item?id=42901594)

Three public incidents show the range.

- **Missing flag.** Google Cloud's June 2025 incident report said the new quota code was not protected by a feature flag. A commenter noted that the failing path did not go through the normal release process. Another recognized the pattern. A product owner wants a feature on for everyone at once and skips the flag. [Google Cloud incident report](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW) · [HN on the missing flag](https://news.ycombinator.com/item?id=44276179) · [HN on pressure to skip flags](https://news.ycombinator.com/item?id=44276065)
- **Reused flag.** Knight Capital lost hundreds of millions of dollars in 2012. A new deploy repurposed an old flag that once activated dead trading code. One server missed the deploy. A 2023 commenter called flag reuse asking for trouble. A 2020 commenter proposed embedding the quarter and ticket number in every flag name. A reused name would then be impossible. [HN on the Knight Capital flag reuse](https://news.ycombinator.com/item?id=37464643) · [HN on dated flag names](https://news.ycombinator.com/item?id=24099031) · [HN linking the Knight Capital story](https://news.ycombinator.com/item?id=47231375)
- **Flag flipped by another team.** A May 2026 commenter who had worked at Shopify said flag flips were a major source of incidents. A flip by one team often broke another team. The victims could not find the cause in the deploy log. [HN on flags flipped by other teams](https://news.ycombinator.com/item?id=48292231)

The handbook's recommendation: send every flag change to the same event stream as deploys. Show both on the dashboards on-call uses. Ramp risky flags in steps with the canary checks from chapter 08. Require review for flips of ops flags outside an incident.

### Failure walkthrough: the flag service goes down

Symptom: error rates jump in several services at once. No deploy happened. The flag vendor's status page shows degraded service.

1. Check what each SDK did on fetch failure. Did it keep cached rules or fall back to code defaults?
2. List flags whose code default differs from the production value. Those flags changed behavior for every user at once.
3. Find entitlement or pricing flags in that list. Those flags affect money and access. They need the fastest fix.
4. For the immediate fix, pin known values through a local override file or environment variable. Choose an override path that does not depend on the flag service.
5. Afterwards, make the fallback the last known good rules on disk. Move entitlements out. Set code defaults to match the safe production state for every permanent flag.

## Flag debt and a worked cleanup process

Every flag adds a branch. A 2020 commenter warned about flags piled on flags. Each flag can be toggled independently. Independent toggles do not make every combination a valid state. Wrap dependent flags in one check that fails to a valid state. A March 2026 commenter said deleting dead flags is always last on the priority list. Most projects end up with a graveyard of them. An August 2026 example showed cleanup risk too. Cursor broke a usage CSV export while removing an old flag. [HN on flags piled on flags](https://news.ycombinator.com/item?id=24551655) · [HN on flag graveyards](https://news.ycombinator.com/item?id=47224319) · [HN on a cleanup that broke an export](https://news.ycombinator.com/item?id=49136792)

Practitioners shared tactics that work:

- Create the removal ticket when you create the flag. A September 2026 commenter does this every time. [HN on removal tickets](https://news.ycombinator.com/item?id=49537423)
- Open the removal pull request on the same day and leave it dormant. A 2015 commenter called it a removal branch. [HN on removal branches](https://news.ycombinator.com/item?id=10501332)
- Give every flag an expiry date that fails CI when passed. An April 2026 commenter wanted exactly that. [HN on expiry dates in CI](https://news.ycombinator.com/item?id=47842119)
- Cap the number of flags in flight. A 2024 commenter called this a flag budget, modeled on an error budget. [HN on flag budgets](https://news.ycombinator.com/item?id=41100828)
- Escalate automatically. A June 2025 commenter's flag service sent reminders for finished rollouts. Ignored reminders escalated to SRE. [HN on escalating cleanup reminders](https://news.ycombinator.com/item?id=44277060)

The worked process below combines those tactics. This is the handbook's synthesis, not a sourced claim.

1. Register every flag in a file in the repository with key, type, owner, creation date and expiry.
2. Name flags with a type prefix such as `release-`, `experiment-` or `ops-`. Never reuse a key.
3. Open the removal pull request when the flag ships.
4. Run an audit in CI on every merge. Fail the build for expired release flags and for unregistered keys in code.
5. Report release flags that have been at 100 percent for more than two weeks. Delete the old path and the flag together.
6. Report kill switches not exercised in six months. Schedule a game day.
7. Review the report in the weekly ops review. Each overdue flag gets an owner and a date.

The registry:

```yaml
flags:
  - key: release-checkout-v2
    type: release
    owner: team-payments
    created: 2026-09-01
    expires: 2026-11-15
    rollout_percent: 100
    rollout_100_since: 2026-10-20
  - key: experiment-pricing-copy
    type: experiment
    owner: team-growth
    created: 2026-11-20
    expires: 2027-01-31
    rollout_percent: 50
  - key: ops-disable-recommendations
    type: ops
    owner: team-discovery
    created: 2025-03-02
    expires: null
    last_exercised: 2026-06-01
```

The audit script:

```python
#!/usr/bin/env python3
"""Report flags that need cleanup. Exit 1 when any release flag is overdue."""
import datetime as dt
import pathlib
import re
import sys

import yaml

TODAY = dt.date.fromisoformat(sys.argv[3]) if len(sys.argv) > 3 else dt.date.today()
FULL_ROLLOUT_GRACE_DAYS = 14
OPS_EXERCISE_DAYS = 180
KEY_IN_CODE = re.compile(r"""["']((?:release|experiment|ops|perm)-[a-z0-9-]+)["']""")


def as_date(value):
    if value is None or isinstance(value, dt.date):
        return value
    return dt.date.fromisoformat(str(value))


def main(registry_path, src_root):
    registry = {f["key"]: f for f in yaml.safe_load(open(registry_path))["flags"]}
    in_code = {}
    for path in pathlib.Path(src_root).rglob("*.py"):
        for key in KEY_IN_CODE.findall(path.read_text()):
            in_code.setdefault(key, []).append(path.as_posix())

    problems = []
    for key, f in sorted(registry.items()):
        expires = as_date(f.get("expires"))
        if f["type"] == "release" and expires and expires < TODAY:
            problems.append("OVERDUE   %s expired %s (owner %s)" % (key, expires, f["owner"]))
        since = as_date(f.get("rollout_100_since"))
        if f.get("rollout_percent") == 100 and since and (TODAY - since).days > FULL_ROLLOUT_GRACE_DAYS:
            problems.append("AT-100%%  %s fully on for %d days; delete the old path"
                            % (key, (TODAY - since).days))
        exercised = as_date(f.get("last_exercised"))
        if f["type"] == "ops" and (exercised is None or (TODAY - exercised).days > OPS_EXERCISE_DAYS):
            problems.append("UNTESTED  %s kill switch last flipped %s" % (key, exercised))
        if key not in in_code:
            problems.append("ORPHAN    %s is in the registry but not in code" % key)
    for key, paths in sorted(in_code.items()):
        if key not in registry:
            problems.append("UNKNOWN   %s used in %s but not registered" % (key, ", ".join(paths)))

    print("\n".join(problems) or "no flag debt found")
    return 1 if any(p.startswith(("OVERDUE", "UNKNOWN")) for p in problems) else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1], sys.argv[2]))
```

Run on a sample repository dated 2026-12-09. The code referenced `release-checkout-v2`, `ops-disable-recommendations` and an unregistered `release-legacy-banner`.

```text
ORPHAN    experiment-pricing-copy is in the registry but not in code
UNTESTED  ops-disable-recommendations kill switch last flipped 2026-06-01
OVERDUE   release-checkout-v2 expired 2026-11-15 (owner team-payments)
AT-100%  release-checkout-v2 fully on for 50 days; delete the old path
UNKNOWN   release-legacy-banner used in src/checkout.py but not registered
```

The build fails on the overdue and unknown lines. The orphan line deserves a look before deletion. The experiment may live in a frontend repository the script did not scan. Extend the file glob to every language you use.

## Testing flagged code

Each independent flag doubles the possible states. An August 2026 commenter counted 2 behaviors for one flag and 4 for two. A May 2026 commenter showed the cost. Three interacting flags turn 100 tests into 900. Many teams skip the combinations and find the broken one in production. A reply noted that the same explosion exists for any config with the same bits. [HN on flag combinations](https://news.ycombinator.com/item?id=49227882) · [HN on 900 test cases](https://news.ycombinator.com/item?id=48292217) · [HN on config having the same problem](https://news.ycombinator.com/item?id=48301143)

Two commenters in an August 2026 thread disagreed on what follows. One said a release behind a flag often skips end-to-end tests and is untested until launch. Another said user overrides in flag systems exist to make those tests possible. The practical answer is to test two states per flag. Test the current production state. Test the target state with every flag scheduled to flip in this release. Do not test the full matrix. [HN on flagged releases being untested](https://news.ycombinator.com/item?id=49228581) · [HN on testing with user overrides](https://news.ycombinator.com/item?id=49228735)

## Where practitioners disagree

**Flags as a rollback mechanism.** An August 2026 commenter who worked at AWS for seven years said AWS and Google use flags but roll back failed deploys instead. Another deployed to more than 40 availability zones. A flag flip took two minutes and a rollback took hours. A third ran a semi-stateful proxy that keeps old pods for five days. Every rollback multiplied pod counts. Flags were their only fast lever. Flags as the first response suit slow, large or stateful deploys. Rollback suits fast pipelines where the deploy log explains every change. [HN on rollback over flags at AWS](https://news.ycombinator.com/item?id=49233037) · [HN on flags beating slow rollbacks](https://news.ycombinator.com/item?id=49230972) · [HN on flags for a stateful proxy](https://news.ycombinator.com/item?id=49228936)

**Flags as a sign of a mature or an immature pipeline.** A February 2025 commenter called flag-based de-risking a symptom of a bad deploy pipeline. Two replies disagreed. One org banned unflagged changes after unflagged code caused large incidents. Another framed deploys as a trade between safety, latency and engineering cost. Flags buy safety without a full end-to-end suite. [HN on flags signalling a mature pipeline](https://news.ycombinator.com/item?id=42900953) · [HN on the deploy trade-off](https://news.ycombinator.com/item?id=42901036)

**Long-lived flags.** One camp says flags must be short-lived and anything permanent belongs in code or config. The other camp says one well-run mechanism can serve both if every flag is labeled. Both work when the label is enforced. The audit above enforces it. Without enforcement the short-lived rule is safer. [HN on permanent levers in one system](https://news.ycombinator.com/item?id=48292392)

**Config-file flags or a runtime service.** A September 2026 commenter wanted flags as a config section until a team proves it needs more. A February 2025 commenter had spent a long time fixing harm from hardcoded flags in a slow release cycle. Config-file flags suit teams that deploy within the hour. A runtime service suits release cycles measured in days. [HN on flags as plain config](https://news.ycombinator.com/item?id=49538553) · [HN on hardcoded flags with slow releases](https://news.ycombinator.com/item?id=42902274)

## Checklist

- Every flag has a type, owner, creation date and expiry in a registry under version control.
- Flag keys carry a type prefix and are never reused.
- Entitlements and pricing do not depend on the flag system.
- SDKs evaluate locally and keep the last known good rules on fetch failure.
- Code defaults match the safe production state for every permanent flag.
- Bucketing uses a stable hash salted by flag key.
- Flag changes appear in the same event stream as deploys.
- Risky flags ramp in steps with automated checks.
- Kill switches are exercised on a schedule and do not ride a global config path without validation.
- CI fails on expired release flags and unregistered keys.
- Release flags at 100 percent are deleted within two weeks, old path included.
