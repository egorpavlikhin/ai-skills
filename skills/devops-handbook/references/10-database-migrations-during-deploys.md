# Database migrations during deploys

[Back to the guide](index.md)

Code rolls back in minutes. Data does not. A schema change is the part of a deploy most likely to block a rollback. A schema change can also lock a busy table or corrupt data while two code versions run side by side. This chapter covers expand and contract with a full worked example. It covers the order of migrations relative to code deploys, online schema change tools, lock timeouts in PostgreSQL and backfills. It closes with why down migrations rarely help. Read it with [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) for the mixed-version window. See [Feature flags](09-feature-flags.md) for gating reads and writes. See [Disaster recovery and backups](27-disaster-recovery-and-backups.md) for the real undo button.

## The core rule: two versions share one schema

During any rolling, canary or blue/green deploy, old and new code run at the same time against one database. A rollback brings the old code back after the new schema is in place. Every schema change must therefore work with version N and version N+1 of the code.

A September 2026 commenter argued that most migration bugs come from this mismatch, not from bad DDL. Examples include dropping something a running version still uses. Another is backfilling a column before every server writes it. The worst case is one server that missed the deploy or came back from the dead. Their fix was a capabilities table in the database. Code compared the table with its own requirements. Code that lacked a capability the database required refused to write. [HN on migration bugs from mismatched application behavior](https://news.ycombinator.com/item?id=49856873)

A reply gave a rule of thumb. No more than two software versions may share a database at once. That rule pushes cross-service sharing behind an API. An API handles many client versions better than a schema does. Another reply disagreed. Views, triggers and duplicate tables can version a schema just as an API is versioned. [HN on two versions per database](https://news.ycombinator.com/item?id=49858221) · [HN on versioning inside the database](https://news.ycombinator.com/item?id=49859217)

The rule is old. A 2017 commenter described it clearly. Add the new column in its own deploy without touching code. Deploy code that uses the new column while still writing the old one. A rollback of that code leaves no data missing. Drop the old column only after you are comfortable. [HN on separate deploys for schema and code](https://news.ycombinator.com/item?id=13801584)

## Expand and contract

Expand and contract is the name for that sequence. Martin Fowler calls the general pattern parallel change. Expand the schema so both shapes exist. Migrate code and data. Contract by removing the old shape. [Fowler on parallel change](https://martinfowler.com/bliki/ParallelChange.html)

A November 2025 commenter teaches the pattern as a "migration sandwich". One migration file is a slice of bread, not a sandwich. The work is only done when all the layers are in place. Another commenter in that thread had used it across thousands of database servers. A third said the key insight was to treat data migration as eventually consistent. Do not attempt a stop-the-world transformation. Expect the steps to span several deploys. [HN on the migration sandwich](https://news.ycombinator.com/item?id=45875531) · [HN on expand and contract across a large fleet](https://news.ycombinator.com/item?id=45876095) · [HN on eventually consistent data migration](https://news.ycombinator.com/item?id=45876534)

A January 2026 commenter gave the smallest version: drop a field. First make the column optional. Then remove the field from code. Then drop the column. The change takes three deploys instead of one. They noted the alternative. If one second of downtime at midnight on Sunday is acceptable, keep it simple. [HN on a three-stage field removal](https://news.ycombinator.com/item?id=46794532)

## Worked example: renaming a column with zero downtime

Goal: rename `accounts.username` to `accounts.handle`. Keep a unique index. End with `handle` required. Never take the table offline. An in-place `RENAME COLUMN` breaks every running server that still uses the old name.

| Step | Change | Code version running | Rollback from this step |
|---|---|---|---|
| 1 | Migration: add nullable `handle` | v1 (reads and writes `username`) | Drop the empty column, or leave it |
| 2 | Deploy v2: write both columns, read `username` | v1 and v2 mixed, then v2 | Deploy v1. `handle` is ignored. |
| 3 | Backfill `handle` in batches. Verify. | v2 only | Nothing to undo. Rerun is safe. |
| 4 | Migration: unique index and NOT NULL on `handle` | v2 | Drop the index and constraint |
| 5 | Deploy v3: read `handle`, still write both | v2 and v3 mixed, then v3 | Deploy v2. Both columns are current. |
| 6 | Migration: make `username` nullable. Deploy v4: stop writing `username`. | v3 and v4 mixed, then v4 | Deploy v3. Backfill `username` first. |
| 7 | Contract: drop `username` and its index | v4 | Restore from backup only |

Step 3 must not start until every server runs v2. A v1 server still running would update `username` without `handle`. The verification query catches that drift. Step 7 must wait until the rollback window for v3 has passed. Steps 2, 5 and 6 can hide behind a feature flag. A 2017 commenter described that variant. Ship dual-write code behind a flag. Ramp the flag. Remove the flag and the old path. [HN on dual writes behind a flag](https://news.ycombinator.com/item?id=13555053)

The portable SQL below ran in SQLite 3.35.5 through Python's `sqlite3` module. Each statement is also valid PostgreSQL. Production on PostgreSQL needs the locking changes in the next block.

```sql
-- Starting schema
CREATE TABLE accounts (
  id         INTEGER PRIMARY KEY,
  username   TEXT NOT NULL,
  created_at TEXT NOT NULL
);
CREATE UNIQUE INDEX accounts_username_key ON accounts (username);

-- Migration 1 (expand). Safe while code v1 is running.
ALTER TABLE accounts ADD COLUMN handle TEXT;

-- Step 3 verification. Must return 0 before migration 4.
SELECT COUNT(*) FROM accounts
WHERE handle IS NULL OR handle <> username;

-- Migration 4. Run only after the verification returns 0.
CREATE UNIQUE INDEX accounts_handle_key ON accounts (handle);

-- Migration 7 (contract). Run only after no deployed version uses username.
DROP INDEX accounts_username_key;
ALTER TABLE accounts DROP COLUMN username;
```

The test simulated the mixed fleet. It inserted 2,000 rows as v1. It applied migration 1. It then interleaved v1 and v2 writes and renames. Mid-deploy, 2,001 rows still had a null `handle`. The backfill filled them. A second backfill run touched 0 rows. Verification returned 0. After migration 4 a duplicate `handle` failed on the unique index. After the contract step the table held `id`, `created_at` and `handle`. A negative test backfilled first and then applied one late v1 rename. Verification returned 1. The ordering rule exists to prevent this drift.

The PostgreSQL version of the risky steps follows. It was not tested in this handbook's sandbox. Check each statement against the docs for your PostgreSQL version.

```sql
-- PostgreSQL only. NOT TESTED here.
SET lock_timeout = '3s';

-- Migration 1
ALTER TABLE accounts ADD COLUMN handle text;

-- Migration 4. CONCURRENTLY cannot run inside a transaction block.
CREATE UNIQUE INDEX CONCURRENTLY accounts_handle_key ON accounts (handle);
ALTER TABLE accounts ADD CONSTRAINT accounts_handle_present
  CHECK (handle IS NOT NULL) NOT VALID;
ALTER TABLE accounts VALIDATE CONSTRAINT accounts_handle_present;
ALTER TABLE accounts ALTER COLUMN handle SET NOT NULL;
ALTER TABLE accounts DROP CONSTRAINT accounts_handle_present;

-- Migration 6, before v4 stops writing username
ALTER TABLE accounts ALTER COLUMN username DROP NOT NULL;

-- Migration 7
DROP INDEX CONCURRENTLY accounts_username_key;
ALTER TABLE accounts DROP COLUMN username;
```

The `NOT VALID` then `VALIDATE` pair avoids a long exclusive lock. The PostgreSQL docs say `SET NOT NULL` skips the full table scan when a valid CHECK constraint already proves no nulls. The current docs also allow `NOT VALID` on not-null constraints directly. Use that form only if your version supports it. A failed `CREATE INDEX CONCURRENTLY` leaves an invalid index behind. Drop it before you retry. [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)

## Migration ordering relative to code deploys

| Change | Run the migration | Why |
|---|---|---|
| Add a table or nullable column | Before the code that uses it | Old code ignores it |
| Add an index | Before the code that needs it | New queries are slow without it |
| Add NOT NULL, unique or foreign key | After backfill and after every writer populates it | Old writers would violate it |
| Rename a column or table | Never in place. Expand and contract. | Running code uses the old name |
| Change a column type | New column plus backfill | In-place change can rewrite the table |
| Drop a column or table | After no deployed version reads or writes it. Wait out the rollback window. | Rollback would bring back a reader |
| Large data rewrite | Separate job, not a migration | Migrations should be short and lock-light |

Where the migration runs matters too. A July 2026 thread debated running migrations at app startup. One commenter said startup migrations make sense for SQLite tied to one app. The original poster refined their own claim. The real rule is to avoid backward-breaking schema changes. Running migrations as a separate step is one way to enforce that rule. A 2021 commenter put it more strongly. Code version 1 runs on schema version 1. Schema version 2 must not break code version 1. They had seen many startup migrations lock a 200 GB database for hours. [HN on startup migrations for SQLite](https://news.ycombinator.com/item?id=49095239) · [HN on the real principle](https://news.ycombinator.com/item?id=49095390) · [HN on migrations separate from deploys](https://news.ycombinator.com/item?id=28840856)

The handbook's recommendation: run migrations as their own pipeline job before the deploy job. One runner holds a migration lock. Expand migrations run before the code deploy. Contract migrations ship in a later release, never in the same pipeline run as the code that stops using the column.

## Lock timeouts in PostgreSQL

Most `ALTER TABLE` statements in modern PostgreSQL finish in milliseconds. Adding a column with no default or a non-volatile default does not rewrite the table. The danger is the lock queue. An `ALTER TABLE` needs an `ACCESS EXCLUSIVE` lock. If a long transaction holds any lock on the table, the `ALTER` waits. Every new query on that table queues behind the waiting `ALTER`. A millisecond change becomes a full outage for that table.

A 2024 commenter described the trap and the fix. Even a quick drop of a foreign key can hit a lock conflict on a busy database. Use `lock_timeout`. The migration then fails after the timeout instead of blocking all other queries. A September 2026 commenter agreed. A lock timeout plus retry saved them more than any clever tool. [HN on lock_timeout for production migrations](https://news.ycombinator.com/item?id=40194973) · [HN on lock queuing behind ADD COLUMN](https://news.ycombinator.com/item?id=49854576)

The PostgreSQL docs define `lock_timeout` as the limit on waiting for any one lock. Zero, the default, disables it. The docs advise against setting it globally in `postgresql.conf`. Set it per session in the migration runner. [PostgreSQL client connection defaults](https://www.postgresql.org/docs/current/runtime-config-client.html)

A retry wrapper for the migration runner. The script was tested with a stub `psql` that failed twice on a lock timeout. It retried twice and succeeded. A syntax error exited at once without a retry. It was not run against a real database.

```bash
#!/usr/bin/env bash
# Run one DDL file. Retry only when it gave up waiting for a lock.
set -euo pipefail
file="$1"
for attempt in $(seq 1 10); do
  if out=$(psql "$DATABASE_URL" -v ON_ERROR_STOP=1 \
             -c "SET lock_timeout = '3s'" -f "$file" 2>&1); then
    echo "$out"; exit 0
  fi
  if ! grep -q 'canceling statement due to lock timeout' <<<"$out"; then
    echo "$out" >&2; exit 1
  fi
  echo "attempt $attempt hit lock_timeout; retrying" >&2
  sleep $(( attempt * 5 + RANDOM % 5 ))
done
echo "gave up after 10 attempts" >&2; exit 1
```

Static rules only go so far. A September 2026 thread reviewed a browser-based migration checker. The author had led the Postgres platform team at Cloudflare. They said most developers want one answer: safe or not safe. A reply noted that safety depends on database state, not just the statement. A type change is a no-op or a full rewrite depending on the old type. Another reply said the real question is table size. A rewrite is fine on a 10 MB table and an outage on a 10 TB one. A third said they trust only a dry run against a replica. [HN on a migration safety checker](https://news.ycombinator.com/item?id=49854800) · [HN on state-dependent safety](https://news.ycombinator.com/item?id=49855537) · [HN on table size deciding safety](https://news.ycombinator.com/item?id=49857080) · [HN on testing against a replica](https://news.ycombinator.com/item?id=49860437)

### Failure walkthrough: a one-line migration takes the site down

Symptom: a deploy runs `ALTER TABLE orders ADD COLUMN note text`. The statement should take milliseconds. Requests touching `orders` hang. Connection pools fill. The site returns errors within a minute.

1. Look for the blocker, not the migration. In PostgreSQL, `pg_stat_activity` with `pg_blocking_pids(pid)` shows who waits on whom. Expect a long transaction, a stuck report query or an idle-in-transaction session holding a lock on `orders`.
2. Decide fast. Cancel the migration session if you can. The queue behind it drains at once. Kill the blocker only if you know what it is.
3. Rerun the migration with `lock_timeout` set and the retry wrapper above.
4. Afterwards, set `idle_in_transaction_session_timeout` for application roles. Move long reports to a replica. Add `lock_timeout` to the migration runner for every statement.

A 2024 commenter named the general enemy. Long-running queries block zero-downtime migrations. You either kill and roll back the query or wait for it. [HN on long-running queries blocking migrations](https://news.ycombinator.com/item?id=39049447)

```sql
-- PostgreSQL only. NOT TESTED here. Who is blocking whom right now?
SELECT pid,
       pg_blocking_pids(pid) AS blocked_by,
       now() - xact_start    AS xact_age,
       state,
       left(query, 60)       AS query
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY xact_start;
```

## Online schema change tools

Some changes rewrite the table no matter how you write them. Online schema change tools build a shadow copy, keep it in sync and swap it in.

| Tool | Database | Method | Status at the snapshot | Watch out for |
|---|---|---|---|---|
| gh-ost | MySQL | Reads the binlog instead of using triggers | v1.1.11, August 2026. Repository active. | The docs say foreign keys and triggers are not supported |
| pt-online-schema-change | MySQL | Trigger-based copy | Percona Toolkit 3.7.x tags on GitHub | Trigger overhead. The docs offer `--alter-foreign-keys-method` for foreign keys. |
| Vitess online DDL | MySQL on Vitess | VReplication | Recommended over gh-ost within Vitess | Requires Vitess |
| pg_repack | PostgreSQL | Rebuilds a table or index online to remove bloat | Tag ver_1.5.3. Repository active. | Not a general ALTER tool. Brief exclusive locks at start and end. Needs a primary key or unique index and about double the disk. |
| pgroll | PostgreSQL | Serves old and new schema versions through views | v0.16.3, September 2026 | Constrains which migrations you can express |

Sources: [gh-ost releases](https://github.com/github/gh-ost/releases) · [gh-ost requirements and limitations](https://github.com/github/gh-ost/blob/master/doc/requirements-and-limitations.md) · [pt-online-schema-change docs](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html) · [pg_repack docs](https://reorg.github.io/pg_repack/) · [pgroll repository](https://github.com/xataio/pgroll)

The HN record adds context. A 2023 commenter rejected foreign keys because gh-ost cannot handle them. A reply listed alternatives. MySQL instant DDL handles adding and dropping columns. pt-online-schema-change handles foreign keys. A Vitess maintainer said VReplication can throttle, pause, resume and revert a migration. It also resumes after a failover. [HN on foreign keys blocking gh-ost](https://news.ycombinator.com/item?id=37819060) · [HN on MySQL alternatives to gh-ost](https://news.ycombinator.com/item?id=37821090) · [HN on Vitess VReplication](https://news.ycombinator.com/item?id=41984817)

A February 2025 commenter compared the two databases. PostgreSQL's transactional DDL is great until a big table needs a rewrite. Then the table locks until the rewrite is done. MySQL's native DDL is weaker. Its external tooling grew stronger as a result. A 2025 commenter warned that trigger-based tools take locks of their own to set up. They can fail or disrupt a table under thousands of writes per second. A 2024 commenter questioned pgroll's generality. Most migrations are easy and pgroll handles those well. Some reshapes do not fit a view and a pair of triggers. [HN comparing PostgreSQL and MySQL migration tooling](https://news.ycombinator.com/item?id=43079279) · [HN on limits of trigger-based tools](https://news.ycombinator.com/item?id=44996057) · [HN on pgroll's constraints](https://news.ycombinator.com/item?id=42397301)

The handbook's recommendation: on PostgreSQL, reach first for the cheap paths. Use add-column, `CONCURRENTLY` index builds and `NOT VALID` constraints. Use a new column plus backfill for type changes. Use pg_repack for bloat. Consider pgroll when many teams need multi-version schemas. On MySQL, use instant DDL where it applies. Use gh-ost when you have no foreign keys and pt-online-schema-change when you do.

## Backfills

A backfill copies or computes data for existing rows. Treat a backfill as a job, not a migration. A 2024 commenter split migrations into two kinds. Schema migrations are usually fast. Data migrations take seconds or days depending on volume. Splitting them shortens any maintenance window. [HN on schema versus data migrations](https://news.ycombinator.com/item?id=41609829)

Rules for a safe backfill:

- Start only after every running writer populates the new column. Otherwise the backfill races live writes.
- Walk the table in primary key order with small batches. Commit after each batch.
- Make each batch idempotent. A rerun after a crash must be safe.
- Throttle. Pause between batches and back off on replica lag.
- Verify with a query that must return zero before you add constraints.

The backfill from the worked example, tested on SQLite with 2,001 rows:

```python
import time

BATCH = 500


def backfill(conn, pause_s=0.0):
    """Copy username into handle in primary key order. Safe to rerun."""
    last_id, total = 0, 0
    while True:
        rows = conn.execute(
            "SELECT id FROM accounts WHERE id > ? ORDER BY id LIMIT ?",
            (last_id, BATCH)).fetchall()
        if not rows:
            return total
        lo, hi = rows[0][0], rows[-1][0]
        cur = conn.execute(
            "UPDATE accounts SET handle = username "
            "WHERE id BETWEEN ? AND ? AND handle IS NULL", (lo, hi))
        conn.commit()                 # one short transaction per batch
        total += cur.rowcount
        last_id = hi
        time.sleep(pause_s)           # throttle; check replica lag here in production
```

A 2019 commenter laid out a nine-step plan to replace a foreign key column. Each step listed its rollback. Two steps said "you can't roll this back": the backfill and making the old column nullable. That honesty is the point. Know which steps are one-way before you start. [HN on a nine-step column replacement with rollback notes](https://news.ycombinator.com/item?id=20525172)

## Why down migrations rarely help

Most migration frameworks support a down direction. Practitioners rarely trust it. A 2024 commenter said every shop they worked in treated down migrations as a trap. Down migrations ignore data loss. Their advice was to always roll forward. If history must change, restore a backup. A November 2024 commenter put it bluntly. A production schema change cannot be undone. [HN on down migrations as a trap](https://news.ycombinator.com/item?id=39055710) · [HN on irreversible production migrations](https://news.ycombinator.com/item?id=42154994)

A Prisma maintainer explained in 2021 why the tool shipped without down migrations. A down migration "just works" only if several things hold. The up migration was reversible and dropped nothing the old code used. The up migration finished and did not fail halfway. The down migration was tested. The data set is small enough that the rollback does not lock tables for hours. [HN on preconditions for down migrations](https://news.ycombinator.com/item?id=26891344)

Older voices agree. A 2015 commenter had never needed a down migration in years of Rails work. They noted that down migrations usually ran only on one developer's machine. A 2023 commenter said rollbacks work for easy changes and fail for hard ones like dropping a field. Get comfortable with forward-only migrations. A 2019 commenter's team stopped writing down migrations and takes a backup before each up migration instead. A 2024 commenter described a 30-page internal paper. The paper explained why their system could not do automatic rollbacks. [HN on never needing a down migration](https://news.ycombinator.com/item?id=10150534) · [HN on forward-only migrations](https://news.ycombinator.com/item?id=37727533) · [HN on backups instead of down migrations](https://news.ycombinator.com/item?id=19882449) · [HN on a 30-page case against automatic rollback](https://news.ycombinator.com/item?id=41367341)

Expand and contract changes the question. A code rollback no longer needs a schema rollback. The schema already supports both versions. A 2024 commenter's tool supports downgrades but refuses to drop non-empty tables or columns. Their software runs correctly on a newer schema. Old and new versions can run side by side. [HN on code that tolerates a newer schema](https://news.ycombinator.com/item?id=39056845)

## Where practitioners disagree

**Write rollback scripts or go forward only.** Some practitioners want a rollback script for every migration. A 2021 commenter paired every schema migration with one. A 2020 commenter argued the fix for irreversible migrations is to stop writing them. Forward-only suits teams that follow expand and contract and take backups before contract steps. Rollback scripts suit teams whose expand steps are small and reversible. They also suit shops where ops must undo changes without a new build. A rollback script for a contract step is a fiction. Restore from backup instead. [HN on a rollback script per migration](https://news.ycombinator.com/item?id=28840856) · [HN on not writing irreversible migrations](https://news.ycombinator.com/item?id=24160210)

**Zero downtime or a short window.** A December 2024 thread reviewed a library that panics when the schema differs from the code. One commenter called the resulting scheduled downtime unacceptable for any business they had worked at. Another commenter in the thread said most applications do not need zero-downtime deploys. A short maintenance window is reasonable for internal tools and regional products with quiet hours. Zero downtime is reasonable when users are global or the business cannot pause. The cost is three deploys instead of one. [HN on zero downtime as a requirement](https://news.ycombinator.com/item?id=42284474) · [HN on most apps not needing zero downtime](https://news.ycombinator.com/item?id=42285276)

**Migration tool or hand-written steps.** A September 2026 commenter argued that linters give too little assurance. Their tool serves old and new schemas during a rollout and handles backfills. A December 2024 sqitch user said a tool that only runs SQL files knows nothing about the resulting schema. They saw live validation in pgroll as a win. Another commenter in that thread said such tools handle the easy nine in ten migrations well. The hard tenth needs hand-written steps. Automation suits many teams making routine changes. Hand-written steps suit unusual reshapes and teams with database expertise. [HN on a zero-downtime migration tool](https://news.ycombinator.com/item?id=49856504) · [HN on tools that only run SQL files](https://news.ycombinator.com/item?id=42396893) · [HN on the easy nine in ten](https://news.ycombinator.com/item?id=42397301)

## Checklist

- Every migration works with the code version before and after it.
- Renames and type changes use expand and contract. Nothing is renamed in place.
- Migrations run as their own pipeline job with `lock_timeout` set and a retry on lock timeout only.
- Index builds use `CONCURRENTLY` on PostgreSQL. Constraints use `NOT VALID` then `VALIDATE`.
- Backfills start after all writers write the new column. Backfills run in small idempotent batches with throttling.
- A verification query returns zero before constraints are added.
- Contract steps ship in a later release than the code that stopped using the old shape.
- A fresh backup exists before any contract step. Restore has been tested. See chapter 27.
- Large rewrites use an online schema change tool chosen for your database.
- Long transactions and idle-in-transaction sessions have timeouts for application roles.
