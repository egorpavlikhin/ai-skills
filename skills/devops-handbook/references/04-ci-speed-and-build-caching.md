# CI speed and build caching

[Back to the guide](index.md)

Slow CI taxes every change. A developer waits, switches context and comes back cold. Coding agents make the tax larger. They push more often and they wait on CI in a loop. This chapter covers measuring CI time, cache design, Docker layer caching, remote caches, Bazel and test sharding by measured duration. It includes two small scripts you can run today. Pipeline structure is in [CI pipeline design](03-ci-pipeline-design.md). Flaky tests waste CI time through retries. They are covered in [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md). Affected-target builds in large repositories are in [Monorepos and polyrepos](06-monorepos-and-polyrepos.md).

## Why CI speed became urgent again

Two Hacker News (HN) threads from late 2026 show the shift. In September 2026 a product company wrote that AI coding had made CI their bottleneck. A commenter quoted the post: their test suites had almost quadrupled since the start of the year. In December 2026 a post titled "Subminute CI" described getting CI to finish in under a minute. Both threads drew practitioners who had done the same work. One December 2026 commenter cut CI from 11 minutes to 70 seconds and called it their best investment. Another, in September 2026, keeps thousands of tests under two minutes. They add parallelism whenever CI time passes three minutes. [HN on cutting CI from 11 minutes to 70 seconds](https://news.ycombinator.com/item?id=50733564) · [HN on a three-minute ceiling](https://news.ycombinator.com/item?id=49795448)

Not everyone accepted the framing. A September 2026 commenter suspected that much of the new CI load was useless tests. Agents generate checks of built-ins and trivial behavior. Reviewers skip over test files. A December 2026 commenter blamed slow CI on poorly written tests in general. End-to-end tests stand in for unit tests. Random inputs run a thousand times on every build. [HN quoting the quadrupled test suites](https://news.ycombinator.com/item?id=49796480) · [HN on agent-generated test bloat](https://news.ycombinator.com/item?id=49795270) · [HN on slow tests as the root cause](https://news.ycombinator.com/item?id=50734324)

The handbook's synthesis: speed work has two halves. One half makes the machinery fast. The other half deletes or rewrites tests that cost more than they catch. Do both. Machinery work alone lets the suite grow until it is slow again.

## Measure before you optimize

You cannot fix what you have not measured. The useful numbers are few.

| Metric | Definition | Why it matters |
|---|---|---|
| Wall time | first job queued to last required job finished | what the developer actually waits for |
| Queue time | job queued to job started | runner shortage looks like slow tests |
| Critical path | the longest chain of dependent jobs | only work on this chain shortens wall time |
| P50 and P90 wall time | median and 90th percentile across runs | P90 shows the bad days people remember |
| Cache hit rate | restored or reused results divided by lookups | a falling rate is the earliest warning |
| Retry rate | jobs rerun divided by jobs run | retries hide flakiness and double cost |

A December 2026 exchange shows why the percentile matters. The "Subminute CI" authors reported the median of their critical path time. One reader worried that a median hides a run that takes an hour. An author replied that their runs vary little. P50, P90 and P95 often land on the same number. Another reader pointed out that affected-project builds in a monorepo break that assumption. A change to one project runs a few unit tests. A change to another runs thousands of end-to-end tests. [HN questioning the median](https://news.ycombinator.com/item?id=50734921) · [HN on why the authors used P50](https://news.ycombinator.com/item?id=50735599) · [HN on variance with affected projects](https://news.ycombinator.com/item?id=50740063)

The handbook's recommendation: report P50 and P90 together. If they diverge, find out why before optimizing the median.

### Worked example: a timing report from exported job data

Most CI systems export job timing through an API. GitHub Actions has a jobs endpoint per workflow run. GitLab has a pipeline jobs endpoint. Export one row per job with five columns. The script below reads that CSV. It prints wall time percentiles across runs. It then prints queue and run time per job.

```python
#!/usr/bin/env python3
"""Summarize CI wall time, queue time and slow jobs from a CSV export.

CSV columns: run_id,job,queued_at,started_at,finished_at (ISO 8601 UTC).
"""
import csv, statistics, sys
from collections import defaultdict
from datetime import datetime

def ts(s):
    return datetime.fromisoformat(s.replace("Z", "+00:00"))

def pct(values, p):
    values = sorted(values)
    k = max(0, min(len(values) - 1, round(p / 100 * len(values)) - 1))
    return values[k]

runs, jobs = defaultdict(list), defaultdict(list)
with open(sys.argv[1], newline="") as fh:
    for r in csv.DictReader(fh):
        q, s, f = ts(r["queued_at"]), ts(r["started_at"]), ts(r["finished_at"])
        runs[r["run_id"]].append((q, s, f))
        jobs[r["job"]].append(((s - q).total_seconds(), (f - s).total_seconds()))

wall = [(max(f for _, _, f in v) - min(q for q, _, _ in v)).total_seconds() / 60 for v in runs.values()]
print(f"runs={len(wall)} wall p50={pct(wall, 50):.1f}m p90={pct(wall, 90):.1f}m max={max(wall):.1f}m")
print(f"{'job':<16}{'wait p50':>10}{'run p50':>10}{'run p90':>10}")
for name, v in sorted(jobs.items(), key=lambda kv: -statistics.median(x[1] for x in kv[1])):
    w, d = [x[0] for x in v], [x[1] for x in v]
    print(f"{name:<16}{pct(w, 50):>9.0f}s{pct(d, 50):>9.0f}s{pct(d, 90):>9.0f}s")
```

On a sample of 40 synthetic runs the output looked like this:

```text
runs=40 wall p50=12.3m p90=21.8m max=25.9m
job               wait p50   run p50   run p90
test                   12s      537s     1103s
docker-build           10s      177s      187s
lint                   12s       59s       68s
```

Read it top down. The P90 wall time is almost twice the median. The test job explains the gap. Its P90 is double its P50. In this sample one run in nine hit a slow path. The lint job is cheap and does not matter. The image build is steady. The next step is to open the slow test runs and ask what differs. Common answers are a cold cache, a retried flaky test, a noisy neighbor on a shared runner or a test that waits on a network call.

Queue time deserves its own look. If wait P50 climbs during working hours, you are short of runners. Faster tests will not fix that. Add capacity or cap concurrency per branch.

## Where CI time goes

The table lists the usual time sinks in rough order of how often they dominate.

| Time sink | Symptom | First fix |
|---|---|---|
| Dependency download | every job spends minutes in `npm ci`, `pip install` or `cargo fetch` | cache the package manager store keyed on the lockfile |
| Cold compilation | builds recompile unchanged code | fine-grained compiler cache or a build system with a remote cache |
| Docker image builds | every layer rebuilds after a small change | reorder the Dockerfile and export the layer cache |
| One long test job | wall time equals the slowest job | shard by measured duration |
| Slow or wasteful tests | suite grows faster than the code | delete low-value tests and push work down to unit level |
| Queue time | jobs wait for runners | more runners or fewer concurrent pipelines |
| Retries | the same job runs twice | fix flakes, see [Flaky tests and merge queues](05-flaky-tests-and-merge-queues.md) |
| Slow hardware | everything is uniformly slow | bigger runners or a persistent host with a warm cache |

Hardware is often the cheapest fix. The September 2026 post moved its workloads to third-party runners with faster CPUs, faster storage and better cache infrastructure. A commenter was not surprised. They found GitHub Actions convenient but slow. Another commenter got CI flows under 60 seconds with self-hosted runners and Podman. They used Docker images as a content-addressable cache. [HN on faster third-party runners](https://news.ycombinator.com/item?id=49792988) · [HN on 60-second CI with self-hosted runners](https://news.ycombinator.com/item?id=49795626)

## Designing caches that stay correct

A cache trades correctness risk for speed. A stale or poisoned entry produces a build that passed for the wrong reason. Design each cache around three questions. What is the key? Who may write? How does it expire?

**Keys.** Key a dependency cache on the hash of the lockfile plus the operating system and tool version. Key a build cache on the hash of the inputs. Never key on the branch name alone. A branch name says nothing about content.

**Restore order.** Restore the exact key first. Fall back to a prefix such as the same lockfile on main. A fallback restore must never skip a step. It only gives the step a head start.

**Writers.** Let trusted branches write the shared cache. Let pull requests read it and write only to their own scope. A December 2026 commenter warned that caching in CI is hard to get right when you cannot trust all code that starts a run. Poisoned entries are easy to create. A May 2026 commenter described the same risk in GitHub Actions. A pipeline with read-only permissions could still write to the cache. [HN on poisoned CI caches](https://news.ycombinator.com/item?id=50734247) · [HN on cache writes in read-only pipelines](https://news.ycombinator.com/item?id=48111423) · [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md)

**Size and expiry.** A cache that grows without bound becomes slower than no cache. A December 2026 commenter with a large Rust codebase described the trap. A popular action tars the whole Cargo registry and target folder. The archive bloats to tens or hundreds of gigabytes. Every run downloads and uploads all of it. They switched to sccache. It caches each compilation unit and fetches only what it needs. It still has costs. A cache miss adds latency because the key is known only after hashing. Absolute paths in keys cause misses between runs. [HN on Rust CI caching with sccache](https://news.ycombinator.com/item?id=50738626)

GitHub Actions now bills cache storage. As of the December 2026 snapshot, the billing docs list a 10 GB cache allowance per repository. Usage above that costs $0.07 per GB per month, measured by hourly peak. A March 2025 commenter who builds a runner product listed the old hard 10 GB limit among the platform's footguns. [GitHub Actions billing docs](https://docs.github.com/en/billing/concepts/product-billing/github-actions) · [HN on GitHub cache limits](https://news.ycombinator.com/item?id=43420180)

### Pass-through package caches

A January 2025 commenter asked why CI downloads the internet on every build. Java shops used to run a local Maven proxy. A fresh container then generated almost no outside traffic. Modern jobs start a fresh VM, pull a base image, install system packages and install project packages. None of it is cached. [HN on download-everything CI](https://news.ycombinator.com/item?id=42850828)

The handbook's recommendation: run a pull-through proxy for each package ecosystem you use. Registries such as Artifactory, Nexus and the open source proxies for npm and PyPI all work. The proxy cuts download time. It also keeps builds working when an upstream registry is slow or down. It gives you one place to apply the release-age cooldowns described in [Supply chain security](28-supply-chain-security.md).

## Docker layer caching

A Dockerfile is a chain of layers. A change to any layer invalidates every layer after it. Order the file from least to most frequently changed.

```dockerfile
FROM python:3.13-slim AS deps
WORKDIR /app
COPY requirements.lock .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.lock

FROM deps AS app
COPY src/ ./src/
CMD ["python", "-m", "src.main"]
```

The dependency layer changes only when the lockfile changes. The source copy comes last. The `--mount=type=cache` line keeps pip's download cache on the builder between builds. That mount does not survive a fresh CI runner. Fresh runners need the layer cache exported to somewhere persistent.

BuildKit can export the layer cache to a registry, to the GitHub Actions cache or to local disk. The registry backend works with any CI system. The workflow below reads the branch cache and the main cache. It writes back to the branch cache. The `mode=max` setting exports intermediate stages too. Without it the `deps` stage would not be cached.

```yaml
jobs:
  image:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - uses: docker/setup-buildx-action@v4
      - uses: docker/build-push-action@v7
        with:
          context: .
          push: false
          tags: app:ci
          cache-from: |
            type=registry,ref=registry.example.com/app:buildcache-${{ github.head_ref || github.ref_name }}
            type=registry,ref=registry.example.com/app:buildcache-main
          cache-to: type=registry,ref=registry.example.com/app:buildcache-${{ github.head_ref || github.ref_name }},mode=max
```

The Docker docs warn about the GitHub Actions cache backend. It calls the GitHub cache API for lookups. Heavy builds can hit that API's rate limit. [Docker docs on the GitHub Actions cache backend](https://docs.docker.com/build/cache/backends/gha/)

Practitioners report that remote layer caches are fragile for complex builds. An August 2025 commenter pushed images over 10 GB with machine learning dependencies. They could not share the cache between release branches. They found the builder's own disk state far more reliable than any combination of `--cache-to` and `--cache-from` flags. An April 2024 commenter noted that CircleCI moved its layer cache from detachable disks to object storage after concurrency problems. The pattern still holds. [HN on unreliable remote layer caches](https://news.ycombinator.com/item?id=44926198) · [HN on CircleCI's layer cache redesign](https://news.ycombinator.com/item?id=39958764)

The handbook's synthesis: export the layer cache to a registry when runners are ephemeral. Switch to a persistent builder when images are large or builds are complex. A persistent builder can be a self-hosted machine or a managed remote builder. [Containers and images](16-containers-and-images.md) covers Dockerfile practice in depth.

## Remote caches, remote execution and Bazel

A remote cache stores build outputs keyed by a hash of their inputs. Any machine with the same inputs can download the output instead of building it. Remote execution goes further. It sends the build actions to a farm of workers. Bazel, Buck2, Pants and similar build systems support both. JavaScript monorepo tools such as Nx and Turborepo offer a remote cache at the package level. Compiler wrappers such as sccache and ccache cache individual compilations.

### What the remote cache really costs

A remote cache moves work from CPU to network and disk. A September 2026 commenter who ran Nx and Turborepo found the bottleneck was usually network and disk I/O. Compute was rarely the limit. A cached output must still be fetched, written to disk and read by the next step. They argued that one to two minutes is a good result for a large TypeScript monorepo. That commenter was replying to a claim that Bazel gets builds to about ten seconds with a warm cache. A third commenter asked what the real cache hit rate is over a week of development. They warned that "with a warm cache" does heavy lifting. [HN on Bazel with a warm cache](https://news.ycombinator.com/item?id=49792341) · [HN on network-bound remote caches](https://news.ycombinator.com/item?id=49793137) · [HN on real cache hit rates](https://news.ycombinator.com/item?id=49793399)

The handbook's recommendation: measure the hit rate per day before and after you adopt a remote cache. Also measure the cold build. Developers hit cold builds after dependency upgrades and toolchain changes.

### When Bazel pays off

Bazel draws the most polarized comments in this chapter. The cost is real. A July 2025 commenter spent seven years rolling out and maintaining Bazel at a large company. The three rollouts they knew best each took about two person-decades. They put the break-even at 50 to 100 engineers. An October 2025 commenter said two to three full-time engineers can scale Bazel indefinitely. Without that team they would not use it beyond one small team. A December 2025 commenter gave up on Bazel in a polyglot repository. Upgrades across languages and Bazel versions cost too much. They now glue standard tools together with mise and just. [HN on Bazel rollout cost](https://news.ycombinator.com/item?id=44588646) · [HN on staffing a Bazel team](https://news.ycombinator.com/item?id=45561920) · [HN on leaving Bazel in a polyglot repo](https://news.ycombinator.com/item?id=46382993)

The benefit is also real. A December 2024 commenter migrated about twenty developers to Bazel alone, as a side duty. They used the remote cache but not remote execution. Build times fell 92%. A December 2026 commenter argued that the hard part of Bazel is the initial setup. After that, adding code is easier and less fragile than CMake. [HN on a small team's Bazel migration](https://news.ycombinator.com/item?id=42372176) · [HN comparing Bazel and CMake](https://news.ycombinator.com/item?id=50769442)

A Dagger founder warned in September 2026 against tying all of CI to one build tool. The bet requires that Bazel builds and tests everything and that the whole team adopts it forever. They found Bazel much stronger at building than at running tests. [HN against tying CI to one build tool](https://news.ycombinator.com/item?id=49822094)

### Decision table for build caching

| Situation | Reasonable choice |
|---|---|
| One language, one service, builds under five minutes | package manager cache keyed on the lockfile |
| Compiled language, slow rebuilds, no build system change wanted | sccache or ccache with a shared backend |
| JavaScript or TypeScript monorepo | Nx or Turborepo remote cache, measured by hit rate |
| Polyglot monorepo over about 50 engineers with build staff | Bazel or Buck2 with a remote cache |
| Large native builds where one machine is too slow | remote execution or distributed compilation |
| Container-heavy pipeline on ephemeral runners | registry layer cache, then a persistent builder if still slow |

## Test sharding by measured duration

Sharding splits the test suite across parallel jobs. Wall time becomes the duration of the slowest shard. Equal file counts do not give equal shards. A November 2026 commenter made the point about Playwright. Playwright shards by file unless tests run fully parallel. One slow file can dominate a shard. They advised tracking the longest shard over time rather than the median. They also saw CPU throttling in Kubernetes cause timeouts that looked like flaky tests. [HN on balancing Playwright shards](https://news.ycombinator.com/item?id=50559125) · [Playwright docs on sharding](https://playwright.dev/docs/test-sharding)

A September 2026 commenter wanted Vitest to balance shards by test duration instead of by file. The script below does that for any runner that accepts a list of files. [HN on duration-based balancing](https://news.ycombinator.com/item?id=49792429)

### Worked example: a shard splitter

The splitter reads a JSON map of test file to seconds from earlier runs. Files without history get the median weight. It sorts files longest first. It assigns each file to the lightest shard so far. This greedy method is simple and close to optimal for test suites. It is deterministic. Every shard computes the same split and picks its own slice.

```python
#!/usr/bin/env python3
"""Split test files into N shards by historical duration.

Usage: shard_split.py TIMINGS_JSON SHARD_INDEX SHARD_COUNT FILE [FILE ...]
TIMINGS_JSON maps test file -> seconds from earlier runs.
Prints the files for SHARD_INDEX (1-based), one per line.
"""
import json, statistics, sys

def split(files, timings, count):
    known = [timings[f] for f in files if f in timings]
    default = statistics.median(known) if known else 1.0  # new files get a typical weight
    weighted = sorted(((timings.get(f, default), f) for f in files),
                      key=lambda x: (-x[0], x[1]))          # longest first, stable by name
    shards = [[0.0, []] for _ in range(count)]
    for secs, f in weighted:
        target = min(shards, key=lambda s: s[0])            # greedy: lightest shard gets next file
        target[0] += secs
        target[1].append(f)
    return shards

def main(argv):
    path, index, count, files = argv[1], int(argv[2]), int(argv[3]), argv[4:]
    with open(path) as fh:
        timings = json.load(fh)
    shards = split(sorted(set(files)), timings, count)
    for i, (secs, _) in enumerate(shards, 1):
        print(f"shard {i}: {secs:.1f}s", file=sys.stderr)
    print("\n".join(shards[index - 1][1]))

if __name__ == "__main__":
    main(sys.argv)
```

On a sample of nine files over four shards the splitter produced shards of 410, 315, 308 and 322 seconds. The largest file alone takes 410 seconds. No split can beat that. A naive round-robin split of the same files produced a slowest shard of 658 seconds. The new file without history landed on a light shard with the median weight.

The CI side runs the splitter in each matrix job:

```yaml
jobs:
  test:
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        shard: [1, 2, 3, 4]
    steps:
      - uses: actions/checkout@v7
      - run: |
          files=$(python ci/shard_split.py ci/timings.json ${{ matrix.shard }} 4 $(git ls-files 'tests/test_*.py'))
          pytest $files --junitxml=reports/shard-${{ matrix.shard }}.xml
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: junit-${{ matrix.shard }}
          path: reports/
```

Refresh `timings.json` from the JUnit reports on main once a day. A scheduled job can sum the `time` attribute per file and commit the result. Check the merged report too. The November 2026 commenter compared the total test count in the merged report with the runner's own test list on the same commit. A mismatch means a shard silently dropped tests.

Sharding only helps if tests are independent. A December 2026 commenter who has run fast suites for fifteen years listed the rules. Tests must not depend on each other. Use random data to avoid primary key collisions. Skip cleanup between tests. Run in parallel on machines with plenty of CPU and memory. Treat the flakiness that parallelism exposes as real bugs. [HN on rules for parallel test suites](https://news.ycombinator.com/item?id=50742063)

## Where practitioners disagree

**Bazel versus standard tools.** Bazel is reasonable when the repository is large, polyglot and staffed with people who own the build. Standard tools plus a compiler cache are reasonable for one team or one language. The September 2026 warning applies to both. Keep CI able to run things the build system does not model.

**One big persistent box versus elastic runners.** A persistent box keeps warm caches and costs a fixed amount. It runs out of memory under bursts. A December 2026 commenter replaced GitHub Actions for a 75,000-test pytest suite with an old 22-core workstation. Elastic runners absorb bursts and isolate jobs. They start cold unless you export caches. [HN on a local workstation for 75,000 tests](https://news.ycombinator.com/item?id=50734424)

**Run all tests versus run affected tests.** Running everything is simple and catches surprising coupling. Running affected tests scales. It requires an accurate dependency graph. Without one it silently skips tests that should run. [Monorepos and polyrepos](06-monorepos-and-polyrepos.md) covers affected-target builds.

**Speed up the tests versus speed up the machines.** Faster machines are quick to buy. Faster tests last longer. Start with machines if the suite is reasonable. Start with the tests if the suite doubled in a year.

## Debugging walkthrough: the cache that stopped hitting

This walkthrough is the handbook's composite example. A team notices that P50 wall time rose from 6 to 14 minutes over two weeks. Nothing obvious changed.

1. **Check queue time first.** Wait P50 is flat. Runner capacity is not the cause.
2. **Find the job that grew.** The timing report shows the build job doubled. Tests are unchanged.
3. **Read the cache step logs.** The restore step reports a miss on most runs. It falls back to an older prefix.
4. **Diff the cache key inputs.** The key includes a hash of the lockfile and the toolchain version. A recent change set the toolchain version from a floating tag. The tag resolves to a new patch release every few days. Each new patch changes the key.
5. **Pin the toolchain.** Set an exact version in the tool version file. Hit rate recovers within a day.
6. **Add an alert.** Export the hit rate as a metric. Alert when the seven-day average falls below its usual band.

The same pattern appears with absolute paths in keys, timestamps embedded in generated files and environment variables that change per run. In each case the fix is to remove the varying input from the key or from the build.

## Checklist

- You export job timings and review P50 and P90 wall time each month.
- Queue time is tracked apart from run time.
- Every cache has a content-based key, a known writer and an expiry.
- Pull requests read shared caches but cannot write them.
- A pull-through package proxy serves dependencies.
- Dockerfiles order layers from stable to volatile. The layer cache persists between runs.
- Cache hit rate is a metric with an alert.
- Tests are sharded by measured duration and the merged report is checked for missing tests.
- Build system choices match team size and staffing, not fashion.
- Test suite growth is reviewed. Low-value tests get deleted.
