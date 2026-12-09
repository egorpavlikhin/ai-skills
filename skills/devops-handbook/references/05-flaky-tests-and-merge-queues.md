# Flaky tests and merge queues

[Back to the guide](index.md)

A flaky test passes and fails on the same code. A broken main branch fails for everyone at once. Both destroy what CI exists to provide. A red result should mean something. This chapter covers finding flaky tests in your own CI history, quarantine, honest and dishonest retries, merge queues and merge trains. It includes a script that finds flaky tests from JUnit XML or a CSV of runs. Pipeline structure is in [CI pipeline design](03-ci-pipeline-design.md). [CI speed and build caching](04-ci-speed-and-build-caching.md) measures what retries cost. Merge queues interact with how you branch, covered in [Branching and trunk-based development](02-branching-and-trunk-based-development.md).

## Why flaky tests matter more than they look

Flakiness compounds. A 2019 Hacker News (HN) commenter did the arithmetic. One test that fails 3% of the time lets the suite pass 97% of the time. Ten such tests drop that to 74%. A hundred drop it to about half. Retrying each failure three times hides the problem until there are about 2,000 flaky tests. That commenter concluded that retries are a legitimate tool when tests are fast. It still made their skin itch. [HN on the arithmetic of flaky tests](https://news.ycombinator.com/item?id=20037216)

The deeper cost is trust. Once developers believe a red build might be noise, they stop reading red builds. The HN record from 2025 and 2026 is full of real bugs that hid behind that belief.

- In January 2026 a commenter fixed a unit test that failed 1% to 2% of builds. The same race caused a production deadlock every five to six months. Fixing the "flaky" test removed their largest source of manual production intervention. [HN on a flaky test that was a production deadlock](https://news.ycombinator.com/item?id=46650067)
- In April 2026 a commenter quoted a security project's account of OpenSSL. CI caught a critical buffer overflow in OpenSSL 3.0.4. The crash only happened on runners with AVX-512 CPUs. The project had learned to tolerate flaky CI. The failures were dismissed as flakiness. [HN quoting the OpenSSL flakiness account](https://news.ycombinator.com/item?id=47773266)
- Also in April 2026 a commenter described several large production incidents. Tests had caught each one more than a month earlier. The failures were written off as flaky. The cause was a load-dependent race that appeared when many isolated tenants ran at once. [HN on production issues dismissed as flakes](https://news.ycombinator.com/item?id=47837206)

A March 2026 exchange put the question sharply. A blog post said a run that passes on retry is proven flaky. A reader asked whether it might instead be a concurrency bug in production code. Another reader said the right habit is to rerun and investigate the original failure while the rerun goes. Was it the test, the pipeline, the network or an expired key? [HN on retries hiding concurrency bugs](https://news.ycombinator.com/item?id=47351347) · [HN on investigating while rerunning](https://news.ycombinator.com/item?id=47351596)

The handbook's position: treat every flaky test as a bug with an unknown location. The bug might be in the test, the code or the infrastructure. A flaky test is never "just flaky".

## Where flakiness comes from

A March 2026 commenter had become their company's specialist in CI flakes against their will. They found that over 90% of flakes were neither unfixable nor mysterious. The single biggest help was recording the order in which tests ran. Rerunning in the same order reproduced most flakes on a laptop. The next biggest help was the time of day and running in UTC. Their common causes were unordered SQL results, tests that assume a particular database ID and time zones. They noted that "flake" usually means a failure mode nobody understands yet. [HN on reproducing flakes by test order](https://news.ycombinator.com/item?id=47352331)

| Cause | Typical symptom | Fix |
|---|---|---|
| Order dependence | fails only after a certain other test | run in random order locally, record order in CI |
| Shared state | fails under parallel runs | isolate data per test, avoid global fixtures |
| Unordered queries | list comparison fails now and then | add `ORDER BY` or compare as sets |
| Hard-coded IDs | expects row 3, gets row 4 | read IDs from the inserted rows |
| Time and time zones | fails near midnight or month end | inject a clock, run CI in UTC and one other zone |
| Async waits | UI or integration test times out | wait for a specific condition, not a fixed sleep |
| Resource limits | timeouts under load | check CPU throttling and memory before retrying |
| Infrastructure | clone fails, image pull fails, VM starved | retry the infrastructure step, not the test |
| Real race in the code | rare failure under load | reproduce with stress runs, fix the code |

Two of these causes deserve a note. An August 2026 commenter traced a browser test that polled for a paint event. The helper returned as soon as one candidate arrived. The final candidate arrived later. The assertion was right and the wait was wrong. A November 2026 commenter found that CPU throttling in Kubernetes caused Playwright timeouts that looked like flaky tests. They advised checking throttling before raising retries. [HN on a wait condition that returned too early](https://news.ycombinator.com/item?id=49150623) · [HN on CPU throttling disguised as flakiness](https://news.ycombinator.com/item?id=50559125)

Infrastructure flakes are real. A March 2026 commenter's GitLab runners sometimes got an HTTP 502 cloning from GitLab itself. An overloaded s390 VM sometimes starved tests of CPU. Retrying an infrastructure step is honest. Retrying the test that ran on it is not. [HN on infrastructure flakes](https://news.ycombinator.com/item?id=47352954)

## Detecting flaky tests from CI history

You do not need a vendor to find flaky tests. You need test results per run with the commit they ran on. The definition is simple. A test is flaky if it both passed and failed on the same commit. A test that fails on every run of a commit is a real failure. A test that passes on some commits and fails on later ones is a regression.

A 2015 Chromium engineer described the same idea on HN. Keep a database of every test result across all time. Mark tests flaky automatically when they fail often. File bugs against owners. They held that a flaky test with a known flake rate is valuable. A change in that rate is itself a signal. [HN on Chromium's flake database](https://news.ycombinator.com/item?id=10279856)

### Worked example: find flaky tests from JUnit XML or CSV

The script reads either a CSV with one row per test result or a directory of JUnit XML reports laid out by commit and run. It prints tests that passed and failed on the same commit. It ignores tests with too few runs. It exits with status 1 when it finds any. A scheduled job can then post the report or open a ticket.

```python
#!/usr/bin/env python3
"""Find flaky tests: tests that both passed and failed on the same commit.

Input is either a CSV (commit,run_id,test,outcome) or a directory laid out as
ROOT/<commit>/<run_id>/*.xml with JUnit XML reports.
"""
import csv, glob, os, sys
import xml.etree.ElementTree as ET
from collections import defaultdict

def from_junit(root):
    for path in glob.glob(os.path.join(root, "*", "*", "*.xml")):
        commit, run_id = path.split(os.sep)[-3:-1]
        for case in ET.parse(path).getroot().iter("testcase"):
            name = f"{case.get('classname', '')}::{case.get('name')}"
            if case.find("skipped") is not None:
                continue
            bad = case.find("failure") is not None or case.find("error") is not None
            yield commit, run_id, name, "fail" if bad else "pass"

def from_csv(path):
    with open(path, newline="") as fh:
        for r in csv.DictReader(fh):
            yield r["commit"], r["run_id"], r["test"], r["outcome"]

def main(src, min_runs=5):
    rows = from_csv(src) if src.endswith(".csv") else from_junit(src)
    seen = defaultdict(lambda: defaultdict(set))   # test -> commit -> outcomes
    runs = defaultdict(int)
    fails = defaultdict(int)
    for commit, _run, test, outcome in rows:
        seen[test][commit].add(outcome)
        runs[test] += 1
        fails[test] += outcome == "fail"
    report = []
    for test, by_commit in seen.items():
        mixed = sum(1 for o in by_commit.values() if o == {"pass", "fail"})
        if mixed and runs[test] >= min_runs:
            report.append((fails[test] / runs[test], mixed, runs[test], test))
    print(f"{'fail rate':>9} {'mixed commits':>13} {'runs':>5}  test")
    for rate, mixed, n, test in sorted(report, reverse=True):
        print(f"{rate:>9.1%} {mixed:>13} {n:>5}  {test}")
    return 1 if report else 0

if __name__ == "__main__":
    sys.exit(main(sys.argv[1], int(sys.argv[2]) if len(sys.argv) > 2 else 5))
```

The test data was synthetic. It had 30 commits with three runs each and five tests. Two tests failed at random. One test was a real regression that started failing on every run from commit 25. The output listed the two random tests and skipped the regression:

```text
fail rate mixed commits  runs  test
     5.6%             5    90  db::test_report_order
     4.4%             4    90  ui::test_upload
```

To feed it, you need more than one run per commit. Three sources give you that. Merge queue runs repeat the checks of the PR on a merged commit. Scheduled nightly runs repeat main. Reruns triggered by developers repeat a failing commit. Store every JUnit report with the commit SHA and run ID. Do not keep only the last attempt. Many CI systems overwrite the first result when a job is retried. That throws away the flake signal.

You can also stress new tests before they merge. A March 2026 commenter wanted every new test run many times so flaky ones never land. A reply noted that a test can pass a thousand times on a laptop and still fail in CI. The answer was to stress in CI, on CI hardware. [HN on stress-testing new tests](https://news.ycombinator.com/item?id=47411089) · [HN on stressing in CI rather than locally](https://news.ycombinator.com/item?id=47416125)

When a test started flaking at some unknown point, bisect with a tool that handles non-determinism. A March 2026 author described a Bayesian git bisect for exactly that case. It works when a test went from slightly flaky to very flaky. [HN on Bayesian bisect for flaky failures](https://news.ycombinator.com/item?id=47558065)

## Quarantine without forgetting

Quarantine moves a known flaky test out of the blocking path. The test still runs. Its result is recorded. It no longer blocks merges. Quarantine is the most argued-about practice in this chapter.

A March 2026 commenter rejected it outright. They held that only a 100% pass rate is acceptable and that every flaky test deserves attention. Another commenter called 100% a fairy tale for money-making applications. A third took a middle line. Their library and thick-client code should be deterministic. A flaky test is rare there. It becomes the top priority the day it appears. They aimed for 100% as the normal state, not as a yearly average. [HN against quarantine](https://news.ycombinator.com/item?id=47411074) · [HN calling 100% a fairy tale](https://news.ycombinator.com/item?id=47411175) · [HN on deterministic code staying green](https://news.ycombinator.com/item?id=47411691) · [HN on 100% as the normal state](https://news.ycombinator.com/item?id=47411856)

Other teams delete. A February 2026 commenter in a thread about flaky end-to-end tests deletes flaky tests unless they guard a crucial business case. They would rather have no test than one that slowly erodes trust. A November 2026 commenter replied to a team whose agent deletes flaky tests it cannot fix. They argued that hermetic tests always allow a root cause by bisecting. [HN on deleting flaky tests](https://news.ycombinator.com/item?id=47014808) · [HN on finding the root cause before deleting](https://news.ycombinator.com/item?id=50530251)

The handbook's synthesis: quarantine is reasonable only with three guards. Each quarantined test has an owner. Each has an expiry date. A quarantined test that reaches its expiry gets fixed or deleted with a written reason. Without these guards quarantine becomes a graveyard. A May 2024 commenter listed quarantine in their checklist with the same caveat. Only quarantine if you will actually address the problem. [HN on quarantine with a fix commitment](https://news.ycombinator.com/item?id=40226548)

### Worked example: a quarantine marker and a non-blocking job

With pytest, register a marker that carries the reason, the owner and the expiry. Other frameworks have equivalents. JUnit 5 has tags. Jest can use a separate config that lists quarantined files.

```toml
[tool.pytest.ini_options]
markers = [
  "quarantine(reason, owner, expires): flaky test held out of the blocking job",
]
```

```python
import pytest

@pytest.mark.quarantine(reason="unordered SELECT", owner="team-billing", expires="2027-01-15")
def test_report_order():
    ...
```

The workflow runs blocking tests in one job and quarantined tests in another. The second job reports but never blocks.

```yaml
name: tests
on:
  pull_request:
  merge_group:
jobs:
  tests:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - run: pytest -m "not quarantine" --junitxml=reports/blocking.xml
  quarantined:
    runs-on: ubuntu-24.04
    continue-on-error: true      # reported, never blocks the merge
    steps:
      - uses: actions/checkout@v7
      - run: pytest -m quarantine --junitxml=reports/quarantine.xml
```

Feed both JUnit reports to the flaky finder. A quarantined test that stops flaking for two weeks can return to the blocking job. Add a small check that fails the build when any marker's `expires` date is in the past. That check keeps the graveyard from growing. The November 2026 commenter quoted earlier gave the same advice in other words. Keep flaky tests in a separate non-blocking job. Do not let a tool quietly remove them.

## Retries: honest and dishonest

Retries are not all equal. The table separates them.

| Retry | Honest when | Dishonest when |
|---|---|---|
| Infrastructure step (clone, pull, download) | the failure is a known transient error | it hides a broken mirror or registry |
| Whole job | a runner died mid-job | it is the default reaction to any red build |
| Single test, automatic | the test is fast and every retry is recorded as a flake | retries are silent and the first failure is discarded |
| Whole suite | never | always |

The cost of a retry depends on the test. A December 2024 commenter quoted Canva's CI write-up. One 20-minute test that flakes and retries up to three times can hold every build for an hour. The commenter was surprised the write-up treated flaky tests as the last item. They would have fixed that first. [HN on a slow flaky test on the critical path](https://news.ycombinator.com/item?id=42452984)

Retries also move the baseline. A July 2024 commenter watched a team retry failing tests five times until they passed. The retry became the new normal. More noise entered. Every tool that read the metrics had to know about the filter. [HN on retries setting a new baseline](https://news.ycombinator.com/item?id=41098517)

The dishonest version can become extreme. A May 2026 commenter inherited a legacy pipeline that already retried tests several times. Main still passed only about 40% of the time. The suite took about 40 minutes. The team had stopped investigating. The commenter set up a coding agent with read access to CI artifacts. It tracked the 30-day pass rate per test. It ranked the worst offenders. It looked for a minimal reproduction overnight. Within a few weeks the pipeline was 20 minutes faster and the pass rate rose by 35%. [HN on an agent fixing a 40% pass rate](https://news.ycombinator.com/item?id=47970174)

The handbook's recommendation: allow automatic retries only for fast tests. Record every retry as a flake event. Alert when the retry rate for any test rises. Never retry a whole suite.

## Keeping main green: the merge skew problem

A pull request passes CI against the main it branched from. Another pull request passes CI against the same main. Both merge. Main breaks. A January 2024 commenter laid out this sequence. They noted that the breakage grows with the number of people. A handful of people can accept an occasional red main. A few dozen people need a merge queue. Another commenter in the same thread said merge queues should be standard and lamented that GitLab puts them in a paid tier. [HN on why merge queues exist](https://news.ycombinator.com/item?id=38893166) · [HN on merge queues as a standard](https://news.ycombinator.com/item?id=38891079)

The idea is old. A September 2025 thread on the origin of merge queues traced it to the "Not Rocket Science" rule. One commenter noted that the rule's author described a system at Cygnus in about 2000. It kept a repository that always passed all tests. Others pointed to Zuul on top of Gerrit in OpenStack, the Chromium commit queue from 2010 and release trains at eBay, PayPal and Yelp. [HN on Not Rocket Science at Cygnus](https://news.ycombinator.com/item?id=45201602) · [HN on Zuul as Gerrit's merge queue](https://news.ycombinator.com/item?id=45200599) · [HN on Yelp and PayPal push trains](https://news.ycombinator.com/item?id=45200897)

### How merge queues and merge trains work

A merge queue tests each change against main plus every change ahead of it in the queue. Only a change whose combined state passes lands on main. GitHub calls this a merge queue. GitLab calls it a merge train. The GitLab docs describe each merge request pipeline running on the combined changes of everything ahead of it. The pipelines run in parallel. As of the December 2026 snapshot, merge trains require the Premium or Ultimate tier. [GitLab docs on merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/)

On GitHub the queue sends a `merge_group` event. Required workflows must listen for it. Otherwise checks never run in the queue. The [CI pipeline design](03-ci-pipeline-design.md) workflow includes that trigger. The GitHub docs list the settings that matter. Build concurrency caps how many groups test at once. Merge limits set the minimum and maximum group size. A status check timeout decides when silence counts as failure. One setting is easy to miss. With "only merge non-failing pull requests" turned off, a pull request that failed can still merge if a later group containing it passes. The docs describe that option as a way to stop intermittent failures from holding up the queue. Jumping a pull request to the head of the queue forces a rebuild of every group in progress. [GitHub docs on managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)

The handbook's recommendation: leave "only merge non-failing pull requests" on until your flake rate is low. Turning it off lets flaky failures through by design. That is a reasonable trade only when you can see the flakes it waves through.

### Speculative queues at scale

Large repositories go further. Uber published SubmitQueue as an open repository. In the August 2026 HN thread one commenter could not see what it added over GitHub's queue. Another answered that it is cleverer about ordering and grouping. GitHub's queue tests in click order. A commenter said the first version came from Uber's self-driving division. A reply recalled builds of about six hours. Batching was necessary to keep up. [HN asking what SubmitQueue adds](https://news.ycombinator.com/item?id=49232285) · [HN on smarter ordering](https://news.ycombinator.com/item?id=49232587) · [HN on SubmitQueue's origin](https://news.ycombinator.com/item?id=49232131) · [HN on six-hour builds forcing batching](https://news.ycombinator.com/item?id=49232765)

Queues do not solve ordering that the code itself requires. A commenter in the same thread pointed at database migrations. One change often must land before another. Speculative ordering cannot discover that. [HN on migrations and queue ordering](https://news.ycombinator.com/item?id=49232567) · [Database migrations during deploys](10-database-migrations-during-deploys.md)

### Merge queue tooling has its own failures

A merge queue is software that writes to main. It can fail in ways that hurt. In April 2026 GitHub resolved a regression in merge queues that used squash or rebase merges. Some pull requests merged incorrectly over about four and a half hours. A commenter's team had about eight commits entirely reverted on their default branch. In November 2026 a commenter reported that "merge when ready" only reached the queue 60% to 70% of the time. A reply said their team moved to an external merge queue. Their P90 time to start a queue entry fell from up to 40 minutes to 16 seconds. [HN on the April 2026 merge queue regression](https://news.ycombinator.com/item?id=47882693) · [HN on unreliable merge-when-ready](https://news.ycombinator.com/item?id=50409274) · [HN on an external merge queue](https://news.ycombinator.com/item?id=50409314)

Building your own is harder than it looks. A March 2026 commenter knew of no maintained open source merge queue. They warned it is not as trivial as it sounds. [HN on the lack of open source merge queues](https://news.ycombinator.com/item?id=47532547)

## Failure walkthrough: commits vanish from main

This walkthrough is the handbook's composite example. It follows the shape of the April 2026 incident.

1. **Symptom.** A developer pulls main and finds a feature they merged yesterday is gone. The pull request shows as merged. The commit is in history. The code is not in the tree.
2. **Scope it.** List commits that landed through the queue during the suspect window. For each one, check that the files it changed still contain its changes on main. A script can compare `git diff <merge-base> <pr-head>` against the same paths on main.
3. **Check the vendor.** Look for an incident on the forge status page that matches the window and merge method.
4. **Freeze the queue.** Pause merges so the damage stops growing. Communicate in the team channel with the window and the affected pull requests.
5. **Restore.** Cherry-pick or revert the bad merge commits. Run the full pipeline on the result. Do not trust the queue to do it while it is the suspect.
6. **Prevent recurrence.** Add a post-merge check that compares each landed change with its pull request head. Alert on mismatch. Consider a merge method with a simpler history while the vendor fix settles.

## Where practitioners disagree

**Zero tolerance versus quarantine.** Zero tolerance is reasonable for deterministic code such as libraries, compilers and client code. It is hard to sustain for large end-to-end suites with real browsers and networks. Quarantine with owners and expiry is the middle path for those suites.

**Strict queue versus auto-revert.** A September 2025 commenter thought merge skew is rare. They would rather invest in tooling that reverts broken commits automatically. A reply argued that a queue keeps main clean so nobody starts work from a broken commit. An August 2026 commenter added that not even Google keeps its monorepo consistently green. They advised keeping trunk mostly green and investing in fast culprit finding and automatic rollback. Choose a strict queue when many people branch from main daily. Choose auto-revert when the suite is too slow to run before every merge. Large repositories often run both. [HN preferring auto-revert](https://news.ycombinator.com/item?id=45202149) · [HN on queues keeping main clean](https://news.ycombinator.com/item?id=45202994) · [HN on mostly-green trunks](https://news.ycombinator.com/item?id=49231886)

**Merge queues at agent scale.** A commenter quoted an October 2026 post from an AI company. The post said a proper merge queue makes little sense when hundreds of changes can merge while tests run. The company invested in post-merge and pre-deploy testing instead. The commenter pointed at that company's busy status page. A September 2026 commenter answered a similar proposal. A merge queue is still CI. Something above the agents has to enforce it. [HN quoting the agent-scale argument](https://news.ycombinator.com/item?id=50077414) · [HN on why a queue still needs CI](https://news.ycombinator.com/item?id=49552774)

**Retry or fix.** A 2024 commenter described staring at the rerun button near a deadline while coworkers refused to believe their tests were flaky. A 2025 commenter on a quality-critical app always retries end-to-end failures in CI. They also run a nightly benchmark that runs every test several times. Tests that fail there leave the blocking set until fixed. Retries are reasonable when the system also measures and fixes. [HN on the rerun button](https://news.ycombinator.com/item?id=42118102) · [HN on retries plus a nightly flake benchmark](https://news.ycombinator.com/item?id=45071974)

## Checklist

- Every test result is stored with commit SHA and run ID, including first attempts before retries.
- A scheduled job finds tests that passed and failed on the same commit.
- Test order and time zone are recorded for every CI run.
- New tests run many times in CI before they merge.
- Quarantined tests have an owner, a reason and an expiry. A check fails on expired markers.
- Retries apply only to fast tests and infrastructure steps. Every retry is counted.
- Required checks listen for `merge_group` or the merge train equivalent.
- "Only merge non-failing pull requests" stays on until flake rates are known and low.
- A post-merge check confirms each landed change matches its pull request.
- Migration ordering is handled by design, not by queue order.
