# Case study: from manual SSH deploys to measured delivery

[Back to the guide](index.md)

This chapter follows one service from manual SSH deploys to a measured, reversible pipeline. Each stage shows the change, its cost, what went wrong and the measurement. The company and the numbers are fictional. The failure modes come from practitioners on Hacker News (HN). The scripts and config were tested in a scratch environment. Read [Continuous delivery and environments](07-continuous-delivery-and-environments.md) for the theory behind promotion. Read [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) for the wider menu of rollout patterns. Read [When not to use Kubernetes](18-when-not-to-use-kubernetes.md) for why this team stayed on one virtual machine (VM).

## The service and the starting point

Larkspur Travel runs a booking API. Partner websites call it to hold rooms, confirm bookings and cancel them. Four developers own it. One of them also handles operations on Tuesdays and whenever something breaks. The whole production estate is one VM. Nginx terminates TLS and proxies to a Python application server managed by systemd. PostgreSQL runs on the same VM. A nightly `pg_dump` goes to object storage.

A deploy meant an SSH session, `git pull`, a dependency install, migrations by hand and a restart. Releases went out on quiet Thursday evenings. Nobody recorded what went out or when.

This setup is not foolish. A January 2026 commenter keeps a tiny internal site on a single Ansible job that runs `git pull`. For that site the dumb option was right. A July 2024 commenter listed what the approach costs once customers depend on it: downtime on restart, interpreter drift, skipped tests and manual rollback under pressure. Larkspur had hit every item in the previous quarter. [HN on a dumb deploy that was enough](https://news.ycombinator.com/item?id=46575404) · [HN on what SSH and rsync deploys cost](https://news.ycombinator.com/item?id=40941790)

The handbook's recommendation: decide by consequences, not by fashion. If an hour of downtime costs nothing and one person deploys, keep the manual path and write it down. Larkspur had partners with contracts. That changed the answer.

## Stage 0: measure before changing anything

**The change.** The team reconstructed eight weeks of history. Git gave commit times. The on-call chat log and the partner support inbox gave deploy times and incidents. From then on every deploy appended one row to a CSV file. The columns were deploy time, oldest commit time, Git SHA, environment, outcome, restore time and whether the deploy was planned.

DORA now describes five software delivery metrics on [dora.dev](https://dora.dev/guides/dora-metrics/). The throughput metrics are change lead time, deployment frequency and failed deployment recovery time. The instability metrics are change fail rate and deployment rework rate. Older material calls the first one "lead time for changes" and the fourth one "change failure rate". A rework deploy is an unplanned deploy made because of a production incident. The script below computes all five from the CSV file. It runs with the Python standard library.

```python
#!/usr/bin/env python3
"""Compute DORA-style delivery metrics from deploys.csv.

Columns: deployed_at,commit_at,sha,env,outcome,restored_at,planned
outcome is ok or failed. planned is yes or no (no means an unplanned fix after an incident).
"""
import csv
import sys
from datetime import datetime
from statistics import median

def ts(s):
    return datetime.fromisoformat(s) if s else None

rows = [r for r in csv.DictReader(open(sys.argv[1])) if r["env"] == "production"]
if not rows:
    sys.exit("no production deploys")

first = min(ts(r["deployed_at"]) for r in rows)
last = max(ts(r["deployed_at"]) for r in rows)
weeks = max((last - first).days / 7, 1)

lead_h = [(ts(r["deployed_at"]) - ts(r["commit_at"])).total_seconds() / 3600 for r in rows]
failed = [r for r in rows if r["outcome"] == "failed"]
recover_min = [(ts(r["restored_at"]) - ts(r["deployed_at"])).total_seconds() / 60
               for r in failed if r["restored_at"]]
rework = [r for r in rows if r["planned"] == "no"]

print(f"deployments:                 {len(rows)} over {weeks:.1f} weeks")
print(f"deployment frequency:        {len(rows) / weeks:.1f} per week")
print(f"change lead time (median):   {median(lead_h):.1f} h")
print(f"change fail rate:            {100 * len(failed) / len(rows):.0f}%")
if recover_min:
    print(f"failed deployment recovery:  {median(recover_min):.0f} min (median)")
print(f"deployment rework rate:      {100 * len(rework) / len(rows):.0f}%")
```

**The cost.** Two developer days. Most of it went into defining failure. The rule: a deploy failed if anyone rolled it back, hotfixed it or apologised to a partner within 24 hours.

**What went wrong.** The first version counted staging deploys too. The filter on `env` exists because of that mistake. A second problem was social. One developer asked whether the numbers would appear in performance reviews. A January 2024 commenter warned that teams game these metrics once managers use them to evaluate people. A February 2024 commenter explained why the set has a failure measure at all. Without it a team can raise deployment frequency by shipping broken code faster. Larkspur agreed to show the numbers only at the team level and only as trends. [HN on DORA metrics being gamed](https://news.ycombinator.com/item?id=39123967) · [HN on why change failure rate balances speed](https://news.ycombinator.com/item?id=39484461)

**The measurement.** The baseline over eight weeks was 1.1 production deploys per week. Median change lead time was 5.8 days. Change fail rate was 31 percent. Median failed deployment recovery time was 95 minutes. Deployment rework rate was 28 percent. The team had no availability number at all. The access log existed, but nobody had ever summarised it. A May 2026 commenter described the same blindness while migrating a small shop. Without metrics they could run `top` during an incident but could not look at anything after the fact. [HN on a small shop with zero observability](https://news.ycombinator.com/item?id=48265359)

## Stage 1: one command, release directories and an atomic switch

**The change.** The deploy became a script. Each build unpacks into its own directory. A symlink named `current` points at the live release. The switch is a rename. The filesystem performs a rename atomically. Rollback means pointing the symlink back. A December 2025 commenter called this pattern one of the most elegant they had seen. Deploying files is safe. Switching is atomic per machine. Rollback is trivial. A November 2026 commenter gave the general rule: every deploy should be a single command, whatever tool sits underneath. [HN on per-release folders and a symlink](https://news.ycombinator.com/item?id=46294758) · [HN on one-command deploys](https://news.ycombinator.com/item?id=50661405)

```bash
#!/usr/bin/env bash
# deploy-v1.sh <artifact.tar.gz>: unpack a release and switch the symlink.
set -euo pipefail

ARTIFACT=${1:?usage: deploy-v1.sh <artifact.tar.gz>}
APP_ROOT=${APP_ROOT:-/srv/booking}
DRY_RUN=${DRY_RUN:-0}
KEEP=${KEEP:-5}

run() { if [ "$DRY_RUN" = 1 ]; then echo "DRY: $*"; else "$@"; fi; }

name=$(basename "$ARTIFACT" .tar.gz)
release="$APP_ROOT/releases/$name"

run mkdir -p "$release"
run tar -xzf "$ARTIFACT" -C "$release"
run ln -sfn "$release" "$APP_ROOT/current.new"
run mv -T "$APP_ROOT/current.new" "$APP_ROOT/current"   # rename is atomic
run systemctl restart booking
run sh -c "echo \"$(date -u +%FT%TZ) $name\" >> $APP_ROOT/deploys.log"

# keep the last $KEEP deployed releases and never the live one
keep=$(awk '{print $2}' "$APP_ROOT/deploys.log" 2>/dev/null | tail -n "$KEEP")
live=$(basename "$(readlink "$APP_ROOT/current" || true)")
for dir in "$APP_ROOT"/releases/*; do
  n=$(basename "$dir")
  if [ "$n" != "$live" ] && ! grep -qxF "$n" <<<"$keep"; then run rm -rf "$dir"; fi
done
```

`DRY_RUN=1` prints every command instead of running it. Run it that way on a new machine first.

**The cost.** Three days, including a build step that vendors dependencies into the tarball. The server no longer installs anything at deploy time.

**What went wrong.** The first draft pruned old releases with `ls -t`. That flag sorts by modification time. `tar` restores the modification time stored in the archive. A rebuilt older commit could therefore look newer than the live release. In testing the pruning loop deleted the directory that `current` pointed to. The fixed version decides from the deploy log and never touches the live target. The restart was still a restart. Partners saw about four seconds of connection errors per deploy.

**The measurement.** Deployment frequency rose to 2.4 per week within a month. Recovery time fell to a median of 12 minutes because rollback was now one command. Change fail rate barely moved. The same untested code was going out, only faster.

## Stage 2: continuous integration that calls the same scripts

**The change.** The team added a GitHub Actions workflow. The workflow does very little itself. It calls `ci/test.sh` and `ci/build.sh`. Developers run the same scripts on their laptops. An October 2025 commenter recommended this split. Keep the real build logic in portable scripts. Keep the CI-specific file thin. Then a hotfix can still ship when the CI vendor has an outage. Migrating to another vendor stays cheap. [HN on portable scripts under a thin pipeline](https://news.ycombinator.com/item?id=45624145)

The full workflow appears in the next stage. The test job starts a PostgreSQL service container. Migration tests run against a real database engine instead of SQLite. Actions are pinned to full commit SHAs with the version in a comment. [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md) explains why tags are not enough.

**The cost.** One week. Half of it went into removing the tests' dependence on a local `.env` file.

**What went wrong.** Two tests depended on wall clock time near midnight UTC. They failed on most evening runs. The team quarantined them and fixed them within the week. [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md) covers that routine.

**The measurement.** Change fail rate dropped from 31 to 19 percent over six weeks. Median change lead time fell to 2.1 days as people merged smaller changes.

## Stage 3: build once and promote the same artifact

**The change.** The build job produces one tarball named after the commit. It also writes a SHA-256 checksum. Staging and production both deploy that exact file. Production waits for staging to succeed and for a human approval on the `production` environment. A June 2025 commenter found building once and pulling the result much faster than building on the server. It also guarantees the server runs what was tested. [HN on building once and pulling during deploys](https://news.ycombinator.com/item?id=44314483)

```yaml
name: booking-api
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: ci-only-password
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s --health-retries 10
    env:
      DATABASE_URL: postgresql://postgres:ci-only-password@localhost:5432/postgres
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: "3.12"
          cache: pip
      - run: ./ci/test.sh   # the same script developers run locally

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - run: ./ci/build.sh "booking-${GITHUB_SHA::12}"   # writes dist/<name>.tar.gz and .sha256
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: release
          path: dist/
          retention-days: 30

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    concurrency: deploy-staging
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: release
          path: dist/
      - run: ./ci/ship.sh staging.example.internal dist/booking-${GITHUB_SHA::12}.tar.gz
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production   # required reviewer set in repository settings
    concurrency: deploy-production
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: release
          path: dist/
      - run: ./ci/ship.sh booking.example.com dist/booking-${GITHUB_SHA::12}.tar.gz
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
```

The ship script checks the checksum before it copies anything. It then runs the deploy and the post-deploy watch from Stage 4 on the target host.

```bash
#!/usr/bin/env bash
# ci/ship.sh <host> <artifact>: verify the checksum, copy the artifact, run deploy.sh and the watch.
set -euo pipefail
HOST=${1:?host}; ART=${2:?artifact}; DRY_RUN=${DRY_RUN:-0}
run() { if [ "$DRY_RUN" = 1 ]; then echo "DRY: $*"; else "$@"; fi; }

(cd "$(dirname "$ART")" && sha256sum -c "$(basename "$ART").sha256")   # ship the bytes we tested
key=$(mktemp); trap 'rm -f "$key"' EXIT
printf '%s\n' "${DEPLOY_SSH_KEY:?missing}" > "$key"; chmod 600 "$key"
ssh_opts=(-i "$key" -o StrictHostKeyChecking=yes)

run scp "${ssh_opts[@]}" "$ART" "deploy@$HOST:/srv/booking/incoming/"
off=0
[ "$DRY_RUN" = 1 ] || off=$(ssh "${ssh_opts[@]}" "deploy@$HOST" "stat -c %s /var/log/nginx/booking.access.log")
run ssh "${ssh_opts[@]}" "deploy@$HOST" "/srv/booking/bin/deploy.sh /srv/booking/incoming/$(basename "$ART")"
run ssh "${ssh_opts[@]}" "deploy@$HOST" "/srv/booking/bin/watch.sh $off"
```

`StrictHostKeyChecking=yes` needs the host keys in a committed `known_hosts` file. The `deploy` user on the VM may run only the deploy and watch scripts through `sudo` rules. The SSH key in the secret cannot open a general shell as root.

**The cost.** Four days, mostly for a staging VM built from the same Ansible role as production.

**What went wrong.** One release passed staging and failed in production on a payment timeout that only production configured. Promotion guarantees identical code. It does not guarantee identical configuration. [Configuration and secrets](15-configuration-and-secrets.md) covers how to keep those differences small and visible.

**The measurement.** Change lead time fell to a median of 9 hours. The approval wait was most of that time. Deployment frequency reached 5 per week.

## Stage 4: health checks, blue and green on one VM, automated rollback

**The change.** The service now runs as two systemd instances on ports 8001 and 8002. The team calls them blue and green. Nginx includes a symlinked upstream file that names the live port. A deploy starts the idle color, waits for its readiness check and then switches nginx. The old color keeps running. Rollback is another symlink switch and an nginx reload. A November 2024 commenter runs a small company on the same idea. A script copies the artifact and restarts the service. A load balancer health check decides which VMs get traffic. [HN on a script and a health check instead of Kubernetes](https://news.ycombinator.com/item?id=42253328)

```bash
#!/usr/bin/env bash
# deploy.sh <artifact.tar.gz>: blue/green deploy of the booking API on one VM.
# Starts the idle color, health-checks it, then points nginx at it.
set -euo pipefail

ARTIFACT=${1:?usage: deploy.sh <artifact.tar.gz>}
APP_ROOT=${APP_ROOT:-/srv/booking}
DRY_RUN=${DRY_RUN:-0}
HEALTH_TRIES=${HEALTH_TRIES:-30}

run() { if [ "$DRY_RUN" = 1 ]; then echo "DRY: $*"; else "$@"; fi; }

live=$(cat "$APP_ROOT/live_color" 2>/dev/null || echo blue)
if [ "$live" = blue ]; then idle=green; port=8002; else idle=blue; port=8001; fi
release="$APP_ROOT/releases/$(basename "$ARTIFACT" .tar.gz)"

run mkdir -p "$release"
run tar -xzf "$ARTIFACT" -C "$release"
run ln -sfn "$release" "$APP_ROOT/$idle"
run systemctl restart "booking@$idle"

healthy=0
for _ in $(seq "$HEALTH_TRIES"); do
  if [ "$DRY_RUN" = 1 ] || curl -fsS --max-time 2 "http://127.0.0.1:$port/readyz" >/dev/null; then
    healthy=1; break
  fi
  sleep 2
done
if [ "$healthy" != 1 ]; then
  echo "FAIL: $idle did not become ready; $live stays live" >&2
  run systemctl stop "booking@$idle"
  exit 1
fi

run ln -sfn "$APP_ROOT/nginx/upstream-$idle.conf" "$APP_ROOT/nginx/upstream-live.conf"
run systemctl reload nginx
if [ "$DRY_RUN" != 1 ]; then echo "$idle" > "$APP_ROOT/live_color"; fi
echo "live: $idle ($release); previous: $live (still running for rollback)"
```

A readiness check alone cannot catch a release that starts cleanly and then fails real requests. The watch script runs five minutes after the switch. It reads only the access log lines written since the switch. If more than 2 percent of requests returned a 5xx status, it switches nginx back. The readiness check on the previous color came after the failure walkthrough below.

```bash
#!/usr/bin/env bash
# watch.sh <log-offset>: after a switch, watch new nginx log lines and roll back on a 5xx spike.
set -euo pipefail

OFFSET=${1:?usage: watch.sh <byte offset of access log before the switch>}
APP_ROOT=${APP_ROOT:-/srv/booking}
LOG=${LOG:-/var/log/nginx/booking.access.log}
WINDOW_S=${WINDOW_S:-300}
MAX_5XX_PCT=${MAX_5XX_PCT:-2}
MIN_REQUESTS=${MIN_REQUESTS:-200}
DRY_RUN=${DRY_RUN:-0}

run() { if [ "$DRY_RUN" = 1 ]; then echo "DRY: $*"; else "$@"; fi; }

sleep "$WINDOW_S"
# log_format puts the status code in field 9 (combined format)
read -r total bad < <(tail -c +"$((OFFSET + 1))" "$LOG" |
  awk '{ n++; if ($9 >= 500) b++ } END { print n + 0, b + 0 }')

echo "requests=$total 5xx=$bad"
if [ "$total" -lt "$MIN_REQUESTS" ]; then
  echo "too little traffic to judge; extend the watch or check by hand" >&2
  exit 2
fi
if [ $((bad * 100)) -gt $((total * MAX_5XX_PCT)) ]; then
  live=$(cat "$APP_ROOT/live_color")
  prev=$([ "$live" = blue ] && echo green || echo blue)
  prev_port=$([ "$prev" = blue ] && echo 8001 || echo 8002)
  if [ "$DRY_RUN" != 1 ] && ! curl -fsS --max-time 2 "http://127.0.0.1:$prev_port/readyz" >/dev/null; then
    echo "PAGE: 5xx above ${MAX_5XX_PCT}% and $prev is not ready; not switching" >&2
    exit 3
  fi
  echo "ROLLBACK: 5xx above ${MAX_5XX_PCT}%; switching back to $prev" >&2
  run ln -sfn "$APP_ROOT/nginx/upstream-$prev.conf" "$APP_ROOT/nginx/upstream-live.conf"
  run systemctl reload nginx
  if [ "$DRY_RUN" != 1 ]; then echo "$prev" > "$APP_ROOT/live_color"; fi
  exit 1
fi
echo "release holds"
```

The minimum request count matters. At 3 a.m. one error among twenty requests is 5 percent and means nothing. The script then exits with code 2. The pipeline marks the deploy as unverified instead of guessing.

**The cost.** Two weeks. The second instance doubled memory use. The VM went up one size.

**What went wrong.** The first readiness endpoint returned 200 as soon as the web framework loaded. It never touched the database. One release had a broken connection pool setting. It passed readiness and failed every booking request. The watch caught it after five minutes. That was five minutes of failed bookings. The team then made readiness run one cheap query through the pool. Next they overcorrected. Readiness began calling the payment provider. A provider slowdown then failed readiness on both colors and blocked every deploy for an afternoon. A March 2025 commenter described the split that works. Liveness says only that the process is not wedged. Readiness says the instance can serve traffic now. Readiness checks the service's own dependencies and nothing it cannot control. [HN on liveness versus readiness](https://news.ycombinator.com/item?id=43326437)

The team also wanted a synthetic booking after each deploy. An August 2024 commenter listed the problems with test payments in production: whose card pays, who cancels and whether fraud detection blocks it. Larkspur settled for a synthetic hold and release on a test property. That path exercises the booking logic without taking money. [HN on testing payments after a deploy](https://news.ycombinator.com/item?id=41179763)

**The measurement.** Median failed deployment recovery time fell to 6 minutes. The watch window plus one reload is most of that. Three of the next four failed deploys rolled back without a human. A July 2024 commenter who ships an agent to many servers describes the same principle at larger scale. Roll out slowly. Watch metrics. Roll back automatically when they move. [HN on slow rollout with automatic rollback](https://news.ycombinator.com/item?id=41063265)

## Stage 5: expand and contract migrations

Blue and green made the database the hard part. During a switch the old code and the new code run against the same schema. Each migration must work with both. A June 2024 commenter made the general point. Several versions run at once during any release. Expand and contract is how every change survives that overlap. A November 2025 commenter calls the pattern a migration sandwich. One migration file is not the whole change. [HN on expand and contract with versions running at once](https://news.ycombinator.com/item?id=40826093) · [HN on the migration sandwich](https://news.ycombinator.com/item?id=45875531)

**The change.** Larkspur needed phone numbers in a normalised format for SMS confirmations. The old column held whatever partners sent. The change shipped in four deploys over two weeks.

```sql
-- Deploy 1 (expand). Adding a nullable column is a catalog change in PostgreSQL.
SET lock_timeout = '3s';
ALTER TABLE bookings ADD COLUMN guest_phone_e164 text;

-- Deploy 2: the application writes both columns. A job backfills in small batches.
UPDATE bookings
SET guest_phone_e164 = regexp_replace(guest_phone, '[^0-9+]', '', 'g')
WHERE id IN (
  SELECT id FROM bookings
  WHERE guest_phone_e164 IS NULL AND guest_phone IS NOT NULL
  ORDER BY id LIMIT 5000
);

-- Deploy 3: the application reads only guest_phone_e164.
-- Deploy 4 (contract), at least one release later:
SET lock_timeout = '3s';
ALTER TABLE bookings DROP COLUMN guest_phone;
```

Migrations now run as a pipeline step before the deploy. Only expand migrations run automatically. Contract migrations need a second approval. [Database migrations during deploys](10-database-migrations-during-deploys.md) covers the ordering rules in depth.

**The cost.** A schema change now takes two to four deploys. That is affordable only because deploys are cheap.

**What went wrong.** The first expand migration ran without `lock_timeout`. A partner's reporting query held a long transaction on `bookings`. The `ALTER TABLE` queued for an exclusive lock behind that query. Every booking query then queued behind the `ALTER TABLE`. The API stalled for four minutes. An April 2024 commenter described exactly this trap. Even an instant DDL statement can block all traffic while it waits for its lock. With `lock_timeout` the migration fails fast. The pipeline retries it after a pause. [HN on lock_timeout for migrations](https://news.ycombinator.com/item?id=40194973)

**The measurement.** Change fail rate on deploys with migrations fell from roughly one in three to zero over the following quarter. The sample was small. Eleven deploys carried migrations.

## Stage 6: feature flags in the database

**The change.** Deploy and release became separate events. New behaviour ships dark behind a flag. A product owner turns it on for some partner accounts and then for everyone. The flag store is one table in the application database. Each flag has an owner and an expiry date.

```python
"""Feature flags in the application database: one table, one cached read, a kill switch."""
import time

SCHEMA = """CREATE TABLE IF NOT EXISTS feature_flags (
  name        TEXT PRIMARY KEY,
  enabled     BOOLEAN NOT NULL DEFAULT FALSE,
  percent     INTEGER NOT NULL DEFAULT 0 CHECK (percent BETWEEN 0 AND 100),
  owner       TEXT NOT NULL,
  expires_on  DATE NOT NULL
)"""

class Flags:
    def __init__(self, conn, ttl_s=10):
        self.conn, self.ttl_s, self._cache, self._at = conn, ttl_s, {}, 0.0

    def _load(self):
        rows = self.conn.execute("SELECT name, enabled, percent FROM feature_flags").fetchall()
        self._cache, self._at = {n: (bool(e), p) for n, e, p in rows}, time.monotonic()

    def on(self, name, account_id=0):
        if time.monotonic() - self._at >= self.ttl_s:
            try:
                self._load()
            except Exception:
                pass  # keep the last known values if the database blips
        enabled, percent = self._cache.get(name, (False, 0))  # unknown flag means off
        return enabled and (percent >= 100 or account_id % 100 < percent)
```

A February 2025 commenter explained why a database table beats environment variables for this job. One flag flip takes effect for every request at a clear point in time. A config file rolled across a fleet sits in a mixed state for a while. The same commenter pointed out that config changes cause many production incidents. Config is harder to test than code. That is why each flag row is a reviewed change. A weekly report lists flags past their expiry date. [HN on flags in the database](https://news.ycombinator.com/item?id=42910106)

**The cost.** Three days for the table, the admin page and the expiry report. The ongoing cost is cleanup. [Feature flags](09-feature-flags.md) covers flag debt.

**What went wrong.** The first version read the table on every call. A flag check inside a search loop added hundreds of queries per request. The ten-second cache fixed that at the price of a ten-second delay on every flip.

**The measurement.** Two of the next five incidents ended with a flag flip instead of a rollback. Recovery took under a minute both times. Deployment rework rate fell because fewer incidents needed an unplanned deploy.

## Stage 7: an SLO and alerts that follow it

**The change.** The team wrote one service level objective (SLO). 99.5 percent of booking API requests succeed over 28 days. The service level indicator (SLI) comes from the application's request counter. Two burn rate alerts follow the multiwindow pattern described in [SLOs and error budgets](23-slos-and-error-budgets.md). A fast burn pages. A slow burn opens a ticket.

```yaml
groups:
  - name: booking-slo
    rules:
      # SLI: share of booking API requests that did not fail on the server side
      - record: booking:error_ratio:rate5m
        expr: |
          sum(rate(http_requests_total{job="booking",code=~"5.."}[5m]))
          / sum(rate(http_requests_total{job="booking"}[5m]))
      - record: booking:error_ratio:rate30m
        expr: |
          sum(rate(http_requests_total{job="booking",code=~"5.."}[30m]))
          / sum(rate(http_requests_total{job="booking"}[30m]))
      - record: booking:error_ratio:rate1h
        expr: |
          sum(rate(http_requests_total{job="booking",code=~"5.."}[1h]))
          / sum(rate(http_requests_total{job="booking"}[1h]))
      - record: booking:error_ratio:rate6h
        expr: |
          sum(rate(http_requests_total{job="booking",code=~"5.."}[6h]))
          / sum(rate(http_requests_total{job="booking"}[6h]))

      # SLO 99.5% over 28 days, so the error budget is 0.5%.
      # Page when the budget burns 14.4x too fast (2% of the budget in 1h).
      - alert: BookingErrorBudgetFastBurn
        expr: |
          booking:error_ratio:rate1h > (14.4 * 0.005)
          and booking:error_ratio:rate5m > (14.4 * 0.005)
        labels:
          severity: page
        annotations:
          summary: "Booking API is burning its error budget 14x too fast"
          runbook: "https://wiki.example.internal/runbooks/booking-errors"
      # Ticket when it burns 6x too fast over 6h (5% of the budget).
      - alert: BookingErrorBudgetSlowBurn
        expr: |
          booking:error_ratio:rate6h > (6 * 0.005)
          and booking:error_ratio:rate30m > (6 * 0.005)
        labels:
          severity: ticket
        annotations:
          summary: "Booking API error budget is draining steadily"
          runbook: "https://wiki.example.internal/runbooks/booking-errors"

      # Silence is not health: page if Prometheus cannot scrape the API at all.
      - alert: BookingMetricsAbsent
        expr: absent(up{job="booking"} == 1)
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "No healthy scrape of the booking API for 10 minutes"
```

A May 2026 commenter recommended this order. Start from an SLO on what users feel. Use the error budget to decide which alerts deserve to exist. Build dashboards to answer the questions those alerts raise. Another May 2026 commenter drew the paging line plainly. A failing database health check at 3 a.m. should wake someone. One odd 500 from a form edge case can wait for Monday. [HN on starting from an SLO](https://news.ycombinator.com/item?id=47999210) · [HN on what deserves a 3 a.m. page](https://news.ycombinator.com/item?id=48280000)

**The cost.** One week, plus a small monitoring VM running Prometheus and Alertmanager. The on-call rotation became formal. Four people rotate weekly. [On-call](24-on-call.md) covers how to make that sustainable.

**What went wrong.** The first SLO counted 4xx responses as failures. One partner's broken integration then paged the team twice in a night for a problem Larkspur could not fix. The SLI now counts only 5xx responses.

**The measurement.** The first full 28-day window showed 99.81 percent availability. Pages fell to about one per week. Most were real.

## Stage 8: the measured result

Six months after Stage 0 the team reran the script.

| Metric | Baseline | After six months |
|---|---|---|
| Deployment frequency | 1.1 per week | 9.4 per week |
| Change lead time (median) | 5.8 days | 4.5 hours |
| Change fail rate | 31% | 8% |
| Failed deployment recovery time (median) | 95 minutes | 6 minutes |
| Deployment rework rate | 28% | 6% |
| Availability (28 days) | unknown | 99.81% |

The total cost was about nine developer weeks over six months plus two small VMs. Stage 4 gave the largest single gain. Automated rollback turned most failures into short blips. Stages 2 and 5 cut change fail rate the most. A December 2024 commenter argued that release approval meetings exist because a team lacks automated testing and rollback. Larkspur's experience matched that. The Thursday evening release slot disappeared without anyone deciding to cancel it. [HN on why slow deployments create meetings](https://news.ycombinator.com/item?id=42485277)

A March 2024 commenter offered a check on these numbers. Counting fixes is a usable stand-in for counting failures. Larkspur compared its hand-labelled failures with "fix" and "revert" commits made within a day of a deploy. The monthly counts stayed within one of each other. [HN on measuring change fail rate through fixes](https://news.ycombinator.com/item?id=39744934)

## Failure walkthrough: the rollback that switched to a dead color

In month five a deploy went to green. Four minutes later the watch saw a 5xx spike and switched nginx back to blue. Blue returned 502 on every request. The pager fired eight minutes later.

`systemctl status booking@blue` showed that blue had stopped two days earlier. A routine VM package update had restarted services. The blue unit was not enabled to start at boot. Only the live color had been restarted by hand afterwards. The rollback target had been dead for two days. Nothing checked it.

Recovery took three commands: start blue, wait for `/readyz`, reload nginx. Both units are now enabled at boot. The watch script checks the previous color's readiness before switching back. If that color is not ready, the script pages instead. A rollback path you never exercise decays like a backup you never restore. [Disaster recovery and backups](27-disaster-recovery-and-backups.md) makes the same point about restores.

## Where practitioners disagree

**One VM or a platform.** A January 2026 commenter argued that small shops should put the monolith on a managed container platform and pay the bill. A November 2024 commenter moved to Kubernetes because watching hand-built deploys was eating their real job. Readiness probes and rolling updates came for free. An October 2026 exchange split the same way. One side wanted declarative Compose files with health checks and restart policies. The other said systemd already restarts services. Containers only add a layer to maintain. A VM with scripts is reasonable when the team is small, the traffic fits one machine and someone owns the scripts. A platform wins when no one wants that ownership or when the service needs several machines. [HN on small shops and container platforms](https://news.ycombinator.com/item?id=46762846) · [HN on Kubernetes taking deploy toil away](https://news.ycombinator.com/item?id=42253935) · [HN on declarative Compose](https://news.ycombinator.com/item?id=50113122) · [HN on systemd being enough](https://news.ycombinator.com/item?id=50114365)

**How much automation a small service needs.** An October 2024 commenter argued that a service on a handful of machines rarely repays a full self-healing setup. Build a solid pipeline and decent monitoring first. An August 2026 commenter reported that automatic PostgreSQL failover caused more downtime than years of manual failover. Larkspur automated the application rollback. It kept database failover manual and practised it quarterly. Automate the reversible step you run every week. Keep a rehearsed manual step for the rare one. [HN on scale and self-healing](https://news.ycombinator.com/item?id=41930339) · [HN on automated failover causing downtime](https://news.ycombinator.com/item?id=49382527)

**Friday deploys.** The same October 2024 commenter would never deploy on a Friday afternoon. A March 2024 commenter called that rule a symptom of a weak deploy process. Larkspur banned Friday afternoon deploys until automatic rollback had worked several times. Then it lifted the ban. [HN on fixing the deploy process instead of banning Fridays](https://news.ycombinator.com/item?id=39630376)

## Checklist

- Measure a baseline before changing anything. Use dora.dev's current metric names. Report trends at team level only.
- Make every deploy one command with a dry-run mode.
- Unpack releases into versioned directories. Switch with an atomic rename. Never prune the live release.
- Keep pipeline files thin. Put build and test logic in scripts that run locally.
- Build once. Verify a checksum. Promote the same artifact through every environment.
- Separate liveness from readiness. Readiness checks your own dependencies only.
- Watch real traffic after each switch. Roll back automatically. Refuse to judge on too little traffic.
- Check that the rollback target is alive before you need it.
- Use expand and contract for every schema change. Set `lock_timeout`. Run contract steps a release later.
- Give every feature flag an owner and an expiry date.
- Write one SLO on what users feel. Page on fast burn. Ticket on slow burn. Alert when metrics go missing.
