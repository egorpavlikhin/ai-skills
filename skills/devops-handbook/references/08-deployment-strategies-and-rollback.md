# Deployment strategies and rollback

[Back to the guide](index.md)

This chapter covers how a new build reaches production servers and how you get it off them again. It compares rolling, blue/green and canary deployments. It shows how progressive delivery and automated canary analysis decide when to continue. It ends with rollback versus roll forward and with ways to limit blast radius. A good strategy turns a bad build into a small incident. A poor strategy turns the same build into a global outage. Read this chapter with [Feature flags](09-feature-flags.md) for releases that do not need a deploy. Read [Database migrations during deploys](10-database-migrations-during-deploys.md) for the state that makes rollback hard. Read [Learning from public outages](26-learning-from-public-outages.md) for the full stories behind the incidents cited here.

## Deploy is not release

A deploy puts a build on servers. A release exposes a change to users. The strategies in this chapter control deploys. Feature flags control releases. Rolling back a deploy swaps binaries. Turning off a flag changes behavior without a deploy. The two levers fail in different ways.

A November 2026 commenter summed up the stance. At some point no further test is possible without production traffic. Canaries and rehearsed rollback procedures cover the gap between tests and production. [HN on testing in production](https://news.ycombinator.com/item?id=50478337)

## The strategies at a glance

| Strategy | How it works | Extra capacity | Rollback speed | Good fit | Poor fit |
|---|---|---|---|---|---|
| Recreate | Stop old, start new | None | Slow, a full redeploy | Batch jobs, dev environments | Anything with users online |
| Rolling | Replace instances a few at a time | A small surge | Medium, another rolling deploy | Stateless services on many instances | Changes that break mixed versions |
| Blue/green | Run a full new stack, then switch traffic | Double, for a while | Fast, switch back | Small fleets, release-day cutovers | Shared writable state, huge fleets |
| Canary | Send a small share of traffic to the new version | Small | Fast, drop the canary | High-traffic services with good metrics | Low traffic, no reliable signal |
| Progressive delivery | Canary in steps with automated checks between steps | Small | Fast and automatic | Frequent deploys, many teams | Teams without trustworthy metrics |
| Shadow traffic | Copy requests to the new version and compare | Double | Nothing to roll back | Workloads where no request may fail | Side-effecting requests you cannot replay |

Decision tests, in order:

1. Can two versions run side by side against the same data? If not, fix that first. Every strategy except recreate needs a mixed-version window.
2. Do you have enough traffic to see a difference within minutes? If not, a canary only adds delay. Use rolling deploys with strong health checks and a fast rollback.
3. Can a failed request be tolerated? If not, use shadow traffic before any real cutover.
4. Can you afford double capacity during the deploy? If yes, blue/green gives the fastest switch back.

## Rolling deployments and the health checks they depend on

A rolling deploy is only as good as its signal for "this instance is ready". Kubernetes separates three probes. A startup probe holds the other probes until the process has finished booting. A readiness probe decides whether the Pod receives traffic. A failing readiness probe removes the Pod from the Service endpoints. A liveness probe decides whether to restart the container. [Kubernetes on liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

Practitioners keep the two common probes simple and distinct. A March 2025 commenter described a hard-won design. Liveness returns success unless the process is truly wedged and wants a restart. Readiness returns success only when the instance can serve traffic. Their load balancer pointed at readiness only. On shutdown a preStop hook signals the app to fail readiness. The load balancer drains the target. Only then does Kubernetes send SIGTERM. Another commenter in the same thread called that delay lame duck mode. They added two refinements. Fail the health check during the delay. The ingress controller then does not need to notice on its own. Also send `Connection: close` to end keep-alive sessions. [HN on readiness and liveness with an ALB](https://news.ycombinator.com/item?id=43326437) · [HN on lame duck mode](https://news.ycombinator.com/item?id=43326082) · [HN on why the app must fail its own check](https://news.ycombinator.com/item?id=43329096)

Here is a Deployment that applies those lessons. The image tag is a fake example.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
spec:
  replicas: 12
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
  minReadySeconds: 20
  selector:
    matchLabels: {app: checkout}
  template:
    metadata:
      labels: {app: checkout}
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: app
          image: registry.example.com/checkout:2026.12.09-a1b2c3d
          ports: [{containerPort: 8080}]
          startupProbe:
            httpGet: {path: /healthz/started, port: 8080}
            periodSeconds: 5
            failureThreshold: 24
          readinessProbe:
            httpGet: {path: /healthz/ready, port: 8080}
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet: {path: /healthz/live, port: 8080}
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec: {command: ["sh", "-c", "sleep 15"]}
```

`maxUnavailable: 0` keeps full capacity during the roll. `minReadySeconds` catches processes that pass one check and then crash. The preStop sleep lets the load balancer stop sending traffic. The grace period must exceed the sleep plus your longest request.

Health checks have their own failure modes. A February 2026 commenter warned that no component can be trusted to remove itself from traffic. Stale routes, memory pressure or a read-only filesystem can wedge a client or load balancer. An external controller should be able to pull a bad endpoint. Another commenter noted that an open connection proves nothing about health. A server can hang with the connection still up. [HN on why health checks need an outside controller](https://news.ycombinator.com/item?id=47148173) · [HN on connections that hide a hung server](https://news.ycombinator.com/item?id=47132619)

Put a retry cap and a total time cap on any health wait in a deploy script. A May 2025 commenter noted that curl can retry with a deadline on its own. Kubernetes is not required for any of this. A May 2026 commenter ran Docker Compose with versioned images and health checks. Their rollback was a redeploy of the last known-good image and config. [HN on health check timeouts](https://news.ycombinator.com/item?id=44102913) · [HN on Compose with versioned images and health checks](https://news.ycombinator.com/item?id=48023286)

### Debugging walkthrough: a burst of 502s on every deploy

Symptom: each rolling deploy produces 30 to 60 seconds of 502 or 503 errors at the load balancer. The new version is healthy afterwards.

1. Check the timing. If the errors start when old Pods terminate, the problem is draining. If they start when new Pods join, the problem is readiness.
2. For draining, compare the load balancer deregistration delay with the preStop sleep. The sleep must cover the time the load balancer needs to stop routing. Add the lame duck behavior from above.
3. For joining, look for a readiness endpoint that returns success before caches, connection pools or config are loaded. Readiness should check what the first real request needs.
4. Look for keep-alive connections pinned to dying Pods. Send `Connection: close` during lame duck.
5. Check `maxUnavailable`. A value above zero at peak can overload the remaining Pods.

## Blue/green deployments

Blue/green runs the new version as a complete second environment. Traffic moves in one switch. The old environment stays warm for a fast switch back. The trouble lives in shared state. An April 2026 thread showed the trap. Kamal started a new container, checked its health and then stopped the old one. During the overlap both containers opened the same SQLite files. A commenter pointed out that SQLite WAL mode relies on shared memory that is unlikely to work across containers. [HN on blue/green with shared SQLite files](https://news.ycombinator.com/item?id=47676525)

Whole-system blue/green has a second problem. A November 2024 commenter objected to flipping 20 services at once through ingress changes. A global switch throws away gradual exposure. [HN on flipping a whole system at once](https://news.ycombinator.com/item?id=42073763)

The handbook's recommendation: use blue/green per service on small fleets. Keep databases and queues outside the blue and green stacks. Make both versions compatible with the shared schema.

## Canary and progressive delivery

A canary sends a small share of real traffic to the new version. A 2019 commenter gave the most careful definition in the dataset. A canary is a controlled experiment. It compares a known-good version X with an unknown version X' behind the same load balancer. The same commenter argued that canaries are not alerts. If a canary fires when nothing changed, the experiment is broken. [HN on canaries as controlled experiments](https://news.ycombinator.com/item?id=18918267) · [HN on why canaries are not steady-state alerts](https://news.ycombinator.com/item?id=18916871)

Progressive delivery is a canary in steps with a check between each step. Practitioners argue about the step shape. A 2019 commenter wanted a continual canary that grows one task at a time and halts on any significant difference. A former Google engineer replied that this had been tried. In practice it did no better than staged steps such as 0.1 percent, then 1 percent, then 10 percent. Mild regressions can run at 10 percent for a while without harm. Catastrophic regressions show up at the smallest step. [HN on continual canarying](https://news.ycombinator.com/item?id=19394713) · [HN on why staged canaries work as well](https://news.ycombinator.com/item?id=19395852)

Bake time is the other dial. A 2018 commenter ran canaries on a CDN with more than 30,000 servers. Their canaries ran long enough to see a full day and night cycle in several regions. Slow canaries also block the next release. Their team kept new features off by default to ship code fast. A September 2025 commenter listed bake time as normal release engineering. An April 2025 commenter said large apps often ramp over hours or days. [HN on day and night cycles for canaries](https://news.ycombinator.com/item?id=16202207) · [HN on bake time](https://news.ycombinator.com/item?id=45292230) · [HN on multi-day ramps](https://news.ycombinator.com/item?id=43748042)

Canaries have known blind spots:

- **Low-frequency, high-impact bugs.** An October 2025 commenter built a canary framework at Airtable. A broken dialog that only enterprise admins see never moved any metric. [HN on bugs canaries miss](https://news.ycombinator.com/item?id=45762067)
- **Unrepresentative cohorts.** Canarying on free-tier users is less representative. A November 2025 commenter described a cohort-based canary on a small stable slice of traffic. [HN on cohort-based canaries](https://news.ycombinator.com/item?id=45868305)
- **Load effects.** Bugs that only appear under full load pass a small canary.
- **Workloads where no request may fail.** A May 2026 commenter who worked on Netflix reliability suggested shadow execution for trading. Every request runs through both stacks and the results are compared. [HN on shadow execution](https://news.ycombinator.com/item?id=48078603)
- **Velocity ceiling.** An August 2026 commenter noted that canary duration caps deploy frequency. [HN on canary speed limits](https://news.ycombinator.com/item?id=49229449)

## Automated canary analysis: a small decision script

Automated canary analysis removes the human from the "does this look fine?" call. Argo Rollouts and Flagger run the analysis on Kubernetes. As of the snapshot their GitHub release pages showed Argo Rollouts v1.10.2 and Flagger v1.45.0. The core logic is small enough to write and test yourself. Doing so teaches you what thresholds mean for your traffic. [Argo Rollouts analysis docs](https://argoproj.github.io/argo-rollouts/features/analysis/) · [Argo Rollouts releases](https://github.com/argoproj/argo-rollouts/releases) · [Flagger releases](https://github.com/fluxcd/flagger/releases)

The script below compares a canary with its baseline over the same window. It returns one of three verdicts. WAIT means the canary has not seen enough traffic yet. ROLLBACK means a real regression. PROMOTE means the next step may proceed. The error check uses a two-proportion z test plus an absolute floor. The floor stops tiny error rates from producing scary ratios. The latency check ignores very fast endpoints where noise dominates.

```python
#!/usr/bin/env python3
"""Compare a canary against a baseline and print PROMOTE, WAIT or ROLLBACK.
Exit codes: 0 promote, 10 wait for more data, 20 roll back."""
import json
import math
import sys

MIN_REQUESTS = 2000          # below this the canary has not seen enough traffic
MAX_ERROR_DELTA = 0.002      # tolerate up to +0.2 percentage points of errors
Z_CRITICAL = 3.0             # one-sided z score needed to call a real regression
MAX_LATENCY_RATIO = 1.20     # canary p99 may be at most 20 percent slower
LATENCY_FLOOR_MS = 5.0       # ignore ratio noise on very fast endpoints


def error_z_score(b_req, b_err, c_req, c_err):
    pooled = (b_err + c_err) / float(b_req + c_req)
    se = math.sqrt(pooled * (1 - pooled) * (1.0 / b_req + 1.0 / c_req))
    if se == 0:
        return 0.0
    return (c_err / float(c_req) - b_err / float(b_req)) / se


def judge(m):
    b, c = m["baseline"], m["canary"]
    reasons = []
    if c["requests"] < MIN_REQUESTS or b["requests"] < MIN_REQUESTS:
        return "WAIT", ["only %d canary requests so far" % c["requests"]]
    b_rate = b["errors"] / float(b["requests"])
    c_rate = c["errors"] / float(c["requests"])
    z = error_z_score(b["requests"], b["errors"], c["requests"], c["errors"])
    if c_rate - b_rate > MAX_ERROR_DELTA and z > Z_CRITICAL:
        reasons.append("error rate %.3f%% vs %.3f%% (z=%.1f)"
                       % (c_rate * 100, b_rate * 100, z))
    if c["p99_ms"] > LATENCY_FLOOR_MS and c["p99_ms"] > b["p99_ms"] * MAX_LATENCY_RATIO:
        reasons.append("p99 %.0fms vs %.0fms" % (c["p99_ms"], b["p99_ms"]))
    if c.get("crashes", 0) > b.get("crashes", 0):
        reasons.append("%d crashes vs %d" % (c["crashes"], b.get("crashes", 0)))
    if reasons:
        return "ROLLBACK", reasons
    return "PROMOTE", ["error rate %.3f%% vs %.3f%%" % (c_rate * 100, b_rate * 100)]


if __name__ == "__main__":
    data = json.load(open(sys.argv[1]) if len(sys.argv) > 1 else sys.stdin)
    verdict, why = judge(data)
    print(verdict + ": " + "; ".join(why))
    sys.exit({"PROMOTE": 0, "WAIT": 10, "ROLLBACK": 20}[verdict])
```

Results on sample metrics. The baseline in every case served 48,000 requests with 96 errors and a p99 of 180 ms.

| Canary sample | Verdict | Why |
|---|---|---|
| 5,200 requests, 11 errors, p99 190 ms | PROMOTE | 0.21% vs 0.20% errors, latency within 20% |
| 5,200 requests, 16 errors, p99 180 ms | PROMOTE | 0.31% is within the 0.2 point floor |
| 5,200 requests, 64 errors, p99 185 ms | ROLLBACK | 1.23% vs 0.20% errors, z = 12.9 |
| 5,200 requests, 12 errors, p99 260 ms | ROLLBACK | p99 44% slower |
| 900 requests, 5 errors | WAIT | not enough traffic yet |
| 5,200 requests, 10 errors, 3 crashes | ROLLBACK | crashes on canary only |

A pipeline step walks the canary through traffic weights. `set_canary_weight`, `fetch_metrics` and `promote_canary` stand in for your load balancer or mesh API.

```bash
#!/usr/bin/env bash
set -euo pipefail
STEPS="1 5 25 50 100"
BAKE_SECONDS="${BAKE_SECONDS:-600}"
MAX_WAITS=6

for weight in $STEPS; do
  set_canary_weight "$weight"
  waits=0
  while :; do
    sleep "$BAKE_SECONDS"
    fetch_metrics > canary-metrics.json
    set +e; python3 canary_judge.py canary-metrics.json; verdict=$?; set -e
    case "$verdict" in
      0) break ;;
      10) waits=$((waits + 1))
          if [ "$waits" -ge "$MAX_WAITS" ]; then
            echo "not enough traffic at ${weight}%; halting" >&2
            set_canary_weight 0; exit 1
          fi ;;
      *) echo "rolling back at ${weight}%" >&2
         set_canary_weight 0; exit 1 ;;
    esac
  done
done
promote_canary
```

The same plan in Argo Rollouts looks like this. The Prometheus address is an example.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: checkout
spec:
  strategy:
    canary:
      steps:
        - setWeight: 5
        - pause: {duration: 10m}
        - analysis:
            templates: [{templateName: checkout-error-rate}]
        - setWeight: 25
        - pause: {duration: 20m}
        - setWeight: 50
        - pause: {duration: 20m}
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: checkout-error-rate
spec:
  metrics:
    - name: error-rate
      interval: 2m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.005
      provider:
        prometheus:
          address: http://prometheus.example.internal:9090
          query: |
            sum(rate(http_requests_total{app="checkout",role="canary",code=~"5.."}[2m]))
            /
            sum(rate(http_requests_total{app="checkout",role="canary"}[2m]))
```

The Argo template checks an absolute error rate on the canary only. The script compares against the baseline. A baseline comparison ignores incidents that hit both versions. An absolute check is simpler but halts rollouts during unrelated outages. Argo Rollouts also sits on top of a traffic provider. A March 2025 commenter noted that ALB draining problems remain. [HN on Argo Rollouts and target deregistration](https://news.ycombinator.com/item?id=43331239)

## Rollback versus roll forward

A rollback returns to the previous version. A roll forward ships a fix on top. Most of the HN record favors rollback as the default. Google's SRE writing says rollbacks are normal. The releasing team rolls back first and investigates second. An August 2023 commenter quoted that principle. A 2022 commenter described a policy change on an Amazon team. Ad hoc fixes in place wasted time and caused new problems. The team moved to rolling back by default. Post-deploy fixes that were not rollbacks needed VP approval. [HN quoting Google on rollbacks being normal](https://news.ycombinator.com/item?id=37287644) · [HN on an Amazon team's rollback policy](https://news.ycombinator.com/item?id=30019168)

The December 2025 Cloudflare outage revived the debate. Cloudflare was rolling out a larger WAF body buffer through its gradual system. An internal test tool did not support the new size. The team turned the tool off through a separate global configuration system. That system propagates to the whole fleet within seconds. The change hit a latent Lua bug and produced HTTP 500s. One commenter called it a failure of "when in doubt, roll back". Another replied that the two changes touched different components. Mitigating one exposed an unrelated bug in the other. A roll forward is often the practical choice in that situation. [Cloudflare on the December 5, 2025 outage](https://blog.cloudflare.com/5-december-2025-outage/) · [HN on choosing a global push over rollback](https://news.ycombinator.com/item?id=46162868) · [HN on why the two changes were different](https://news.ycombinator.com/item?id=46164625)

Two replies in that thread give the best rules. The first: build systems where rollback is the right answer 95 percent of the time. An incident lead should be able to ask "can you roll back?" and get a confident yes. The second: a roll forward should replace the deployment you chose not to roll back. A roll forward should not be a parallel change through a faster and riskier channel. [HN on making rollback the default](https://news.ycombinator.com/item?id=46163695) · [HN on roll forward as a replacement deploy](https://news.ycombinator.com/item?id=46163909)

Rollback itself carries risk:

- **An unpracticed rollback is a gamble.** A December 2025 commenter said rollback is reliable only when the process is well understood. A November 2025 commenter warned that rollback features built before you know the real failure modes can cause metastable failures of their own. [HN on unpracticed rollback](https://news.ycombinator.com/item?id=46163364) · [HN on speculative rollback features](https://news.ycombinator.com/item?id=45973962)
- **Fast rollbacks stress the platform.** A 2022 commenter noted that a fast rollback hits registries, control planes and cold caches together. They suggested rehearsing big rollbacks weekly in dev. A June 2025 commenter said even panic rollbacks go slowly at Google Cloud. A 40 minute outage beats a 4 hour one caused by overload. [HN on practicing fast rollbacks](https://news.ycombinator.com/item?id=33340795) · [HN on slow panic rollbacks](https://news.ycombinator.com/item?id=44276338)
- **Rollback should not depend on CI.** An August 2026 commenter argued that the rollback path must be a low-dependency tool. CI comes back once the system is stable. [HN on rollback outside CI](https://news.ycombinator.com/item?id=49131273)
- **State does not roll back.** A 2018 commenter listed firewall rules, DNS, firmware and directory changes. Each one moves the system away from the last known-good state. Database schemas are the biggest case. Chapter 10 covers them. [HN on state that rollback cannot undo](https://news.ycombinator.com/item?id=16344381)

A 2019 commenter warned against treating a rollback as a team failure in the retrospective. A rollback made through a clear decision process is a success. [HN on framing rollback as success](https://news.ycombinator.com/item?id=21435261)

The handbook's recommendation: write the rollback command into the deploy runbook before the deploy. Rehearse rollback on a schedule. Allow roll forward only when three things hold. The fix is small and already reviewed. The rollback is unsafe for a known reason such as a schema change. The fix goes through the same gradual path as any other deploy.

## Blast radius: cells, waves and config pushes

Gradual deploys protect you only if every change takes the gradual path. The most damaging outages of 2024 to 2026 came from changes that skipped it.

- **CrowdStrike, July 2024.** An August 2024 commenter noted that the faulty content update skipped the staged rollout that customers had configured. A commenter who ships agents to servers they do not own described the opposite discipline. They roll out very slowly with metrics and automatic rollback. They also let host owners decide when to update. [HN on the update bypassing staged rollout](https://news.ycombinator.com/item?id=41218953) · [HN on slow rollout for software on other people's servers](https://news.ycombinator.com/item?id=41063265)
- **Google Cloud, June 2025.** A quota policy change was written to a database. Replication carried the change to every region within seconds. A Google Cloud engineer noted that binaries and config files roll out region by region over days. A former Google SRE said most global Google outages came from a fast global config push. [Google Cloud incident report](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW) · [HN on config by database replication](https://news.ycombinator.com/item?id=44276338) · [HN on bespoke global config systems](https://news.ycombinator.com/item?id=44276237)
- **Cloudflare, November 2025.** A permissions change made a database query return duplicate rows. The Bot Management feature file doubled in size. The file went to the whole network quickly. A commenter who led incident response at a large company called the rapid global push the core problem. Gradual rollout would have given a clear signal to roll back. Another commenter asked whether that rollout speed was needed. A few minutes of automated canary would have bought a lot of safety. [Cloudflare on the November 18, 2025 outage](https://blog.cloudflare.com/18-november-2025-outage/) · [HN on rapid config propagation](https://news.ycombinator.com/item?id=45976044) · [HN on a few minutes of canary](https://news.ycombinator.com/item?id=45978832)

The lesson is the same each time. Configuration and data pushes are deploys. They need waves, bake time and automatic halts. Chapter 26 tells these stories in full.

Cells limit damage when a bad change gets through anyway. A cell is an independent copy of the stack serving a slice of customers. A November 2025 commenter imagined Cloudflare with cells and every other fact unchanged. The failure would still happen. The damage would stay contained. They compared cells to fire codes. Fires still start. Whole cities no longer burn. A November 2025 commenter described the normal practice at large companies. Deploys go cell by cell or canary by canary. Alarm thresholds stop the propagation and trigger rollback. [HN on cells containing the Cloudflare failure](https://news.ycombinator.com/item?id=45974785) · [HN on cellular deployments with alarms](https://news.ycombinator.com/item?id=45807692)

A worked wave plan for a service with 12 cells in 4 regions. This is the handbook's synthesis, not a sourced claim.

| Wave | Target | Bake time | Halt condition |
|---|---|---|---|
| 0 | One instance in an internal cell | 15 min | Any crash or error delta |
| 1 | One full cell with low-risk customers | 1 hour | Canary script returns ROLLBACK |
| 2 | One cell per region | 2 hours | Same, plus SLO burn rate alert |
| 3 | Half the remaining cells | 4 hours | Same |
| 4 | All cells | n/a | Normal alerting |

Emergency fixes may compress the bake times but should not skip waves. A config channel that cannot do waves needs strict validation and a last-known-good copy on every node.

## Where practitioners disagree

**Rollback first or roll forward.** Rollback by default suits frequent small deploys with a tested rollback path and backward-compatible data. Roll forward suits cases where the old version has its own known bug or a data change makes the old code unsafe. A 2025 commenter added another case. For a deployment that has been out a while, rolling back can just grow the delta for the next deploy. [HN on when rollback just grows the delta](https://news.ycombinator.com/item?id=44245232)

**Canary or feature flag as the safety mechanism.** An August 2026 commenter deploys to more than 40 availability zones. A rollback there takes hours by design. A flag flip takes two minutes. For them the flag is the faster lever. A May 2026 commenter who had worked at Shopify argued the other way. A 5 percent canary soak makes errors traceable to a deploy. A flag flipped by another team is much harder to find. Flags suit large fleets with slow deploys. Canaries suit teams where many groups share a service. [HN on flags being faster than rollback](https://news.ycombinator.com/item?id=49230972) · [HN on canaries being easier to trace](https://news.ycombinator.com/item?id=48292231)

**Slow and safe or fast and global.** Security and anti-abuse systems need fast propagation. A July 2024 commenter argued for automated canarying that still finishes in minutes. Deploy to 1,000 machines, wait a minute, then 10,000. Halt automatically on bad metrics. Another commenter noted that canaries on customer machines are hard to read. A machine may go offline for normal maintenance. A reply held that the vendor still owns the canary. Fast channels are reasonable when they have automated canaries and instant revert. A fast channel without those is a single point of failure. [HN on minute-scale automated canaries](https://news.ycombinator.com/item?id=41013520) · [HN on why customer-machine canaries are hard to read](https://news.ycombinator.com/item?id=41036106) · [HN on vendor-owned canaries](https://news.ycombinator.com/item?id=41038521)

## Checklist

- Two versions can run side by side against the same database and queues.
- Readiness, liveness and startup probes check different things. Readiness reflects real dependencies.
- Shutdown fails readiness first, drains, and only then stops the process.
- Every deploy, config push and data push goes through waves with bake time.
- An automated check decides promote, wait or roll back. The thresholds were tested on sample data.
- The rollback command is written down, does not depend on CI, and was rehearsed this quarter.
- A roll forward goes through the same gradual path as any deploy.
- Cells or regions bound the blast radius of a change that slips through.
- Postmortems ask why a bad change reached more than one wave. See [Incident response and postmortems](25-incident-response-and-postmortems.md).
