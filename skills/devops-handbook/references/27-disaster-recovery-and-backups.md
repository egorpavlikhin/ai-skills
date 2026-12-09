# Disaster recovery and backups

[Back to the guide](index.md)

This chapter covers what you can afford to lose and how to keep copies that survive real disasters. It also covers how to prove a restore works before you need it. It turns recovery point objective (RPO) and recovery time objective (RTO) into a tiering table. It then covers backup layout, immutable copies, ransomware, a runnable restore drill and multi-region costs. Read [Incident response and postmortems](25-incident-response-and-postmortems.md) for running the recovery itself. Read [Learning from public outages](26-learning-from-public-outages.md) for more postmortems. Read [Tabletop exercises](33-tabletop-exercises.md) to rehearse the scenarios here.

## Start from what you would lose

RPO is the amount of data you accept losing, measured in time. RTO is how long you accept being down. A nightly backup gives an RPO of up to 24 hours. A database that streams its write-ahead log (WAL) to object storage every minute gives an RPO of about a minute. RTO is a different number. It covers finding, copying, replaying, checking and switching traffic. A 2025 commenter added a third term, recovery consistency, for whether separate stores come back to the same moment. [HN on RPO, RTO and recovery consistency](https://news.ycombinator.com/item?id=44620786)

Replication and backup solve different problems. Replication copies every change to another machine within seconds. It protects you from a dead disk or a dead host. It also copies a bad `DELETE` within seconds. A December 2024 commenter put the split simply: redundancy fixes hardware problems and backups fix human ones. [HN on replication versus backups](https://news.ycombinator.com/item?id=42380743)

Ask the business for the numbers. Then test the answer against money. A 2025 commenter observed that companies declare RPOs in minutes and turn out to be fine with weeks. Another commenter said most businesses settle for multiple availability zones (AZs) once they see the price of more. The data itself still had to survive a catastrophe. [HN on declared versus real recovery needs](https://news.ycombinator.com/item?id=44629670) · [HN on multi-AZ being enough for most](https://news.ycombinator.com/item?id=45645749)

## A worked tiering table

The handbook's recommendation: tier your data stores, not your services. A service often depends on three stores with different needs. Here is a worked example for a mid-sized SaaS product.

| Tier | Example store | RPO | RTO | Mechanism | Restore test |
|---|---|---|---|---|---|
| 0 | Orders and billing database | 1 minute | 1 hour | Streaming replica for failover. Base backups plus WAL archive to object storage in another account. Object lock on the archive. | Weekly automated restore. Quarterly full drill with timing. |
| 1 | User uploads in object storage | 15 minutes | 4 hours | Versioning. Replication to a second region and account. Object lock on the copy. | Monthly sample restore of random objects. |
| 1 | Terraform and OpenTofu state, secrets store | 1 hour | 4 hours | Versioned bucket. Daily export to a separate account. | Quarterly restore into a scratch account. |
| 2 | Analytics warehouse | 24 hours | 3 days | Nightly snapshot. Raw event files kept for 30 days to rebuild. | Twice a year. |
| 3 | Search index, caches, CI runners | Not backed up | 1 day | Rebuilt from tier 0 and 1 data or from code. | Rebuild once a year and time it. |

Three details come from practice. First, derivable data needs no backup. It still needs a rebuild time inside the RTO. A July 2026 commenter's company backs up only Postgres and object storage. Everything else is rebuilt from those two. [HN on backing up only what cannot be derived](https://news.ycombinator.com/item?id=48987918)

Second, the archive mechanism sets the real RPO. WAL archiving ships a segment only when the segment fills or a timeout fires. A 2026 commenter pointed out that streaming the WAL shrinks that dead time. [HN on WAL archiving dead time](https://news.ycombinator.com/item?id=47920769)

Third, several stores must restore to the same moment. A 2025 commenter described the AWS goal as restoring every store to one common timestamp in one operation. In August 2026 a PlanetScale engineer applied the same idea to sharded Postgres. Shard backups finish at different times. A restore to one shared timestamp ties them together. [HN on restoring all stores to one point in time](https://news.ycombinator.com/item?id=44517573) · [HN on point-in-time restore across shards](https://news.ycombinator.com/item?id=49161874)

## Backup design: 3-2-1 and what replaced it

The classic rule is 3-2-1. Keep three copies of the data on two kinds of media with one copy offsite. A 2026 commenter clarified that production counts as one of the three. A newer variant, 3-2-1-1-0, adds one immutable copy and zero errors in restore tests. [HN on how 3-2-1 counts copies](https://news.ycombinator.com/item?id=49294793) · [HN on the 3-2-1-1-0 variant](https://news.ycombinator.com/item?id=43392959)

Copies fail together when they share something. An October 2025 commenter called these dimensions. Two copies in one building share space. A replica shares time with its primary. Two copies in one provider share administrative control. One unpaid bill or one automated ban takes both. [HN on backups failing together across dimensions](https://news.ycombinator.com/item?id=45488923)

The handbook's synthesis, not a sourced claim: for each tier 0 and tier 1 store, list what the copies share. Check at least these five:

- **Location.** Same rack, building, region or country.
- **Time.** Does a delete or corruption reach every copy within minutes?
- **Credentials.** Can one key or one admin role delete every copy?
- **Account and provider.** Can one account closure remove every copy?
- **Software.** Does one backup tool or format hold every copy?

The recent incidents each broke one of these lines.

**Same volume.** In April 2026 a company reported that an AI coding agent deleted a staging volume with a token it found. The token was not scoped to staging. The production database went too. So did the backups stored with the volume. Commenters disagreed about blame. Most agreed that one API call should never be able to delete a volume and its backups together. [HN on backups stored inside the volume](https://news.ycombinator.com/item?id=47913236) · [HN on separate calls for deleting backups](https://news.ycombinator.com/item?id=47914189) · [HN on backups in an independent store](https://news.ycombinator.com/item?id=47921480)

**Same provider.** In May 2024 Google Cloud deleted UniSuper's VMware Engine private cloud. Google's postmortem says an operator left one parameter blank in an internal tool. The blank defaulted to a fixed one-year term. The system deleted the private cloud at the end of that term without any notice to the customer. Backups in Google Cloud Storage in the same region survived. UniSuper also held backups with another provider through third-party software. Both helped the restore. HN threads argued for weeks over which copy mattered more. Either way, the copy at another provider turned a disaster into an outage. [Google Cloud on the UniSuper incident](https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident) · [HN on backups at another provider](https://news.ycombinator.com/item?id=40313301) · [HN on what the primary sources actually say](https://news.ycombinator.com/item?id=40526417)

**Same account.** In August 2025 a developer reported that AWS closed a ten-year-old account and deleted everything in it. The author had multi-region copies inside that one account. Commenters called the setup one basket. The author answered that the provider itself was the failure. Both statements can be true. [HN on one provider as one basket](https://news.ycombinator.com/item?id=44772263) · [HN on the author's reply](https://news.ycombinator.com/item?id=44774574)

**Same building.** In September 2025 a fire at a Korean government data center destroyed the G-Drive storage system. Reports said the system held 858 TB. The system kept no external backup. A commenter priced the same data in cold object storage at under $1,000 a month. [HN on the G-Drive having no external backup](https://news.ycombinator.com/item?id=45484718) · [HN on what offsite storage would have cost](https://news.ycombinator.com/item?id=45483858)

**Same tool.** In April 2026 the maintainer of pgBackRest announced that the project would stop. Users started comparing WAL-G and Barman. Funding arrived in May. As of the snapshot the README lists release 2.60.1 from November 2026. The lesson stands. Your backup format is a dependency. Keep a second, simpler copy that a different tool can read, such as a periodic `pg_dump`. [HN on pgBackRest stopping](https://news.ycombinator.com/item?id=47920372) · [pgBackRest README](https://github.com/pgbackrest/pgbackrest)

## Immutable and object-locked copies

An immutable copy cannot be changed or deleted until a date you set. Object storage offers this as object lock. On S3 there are two modes. In governance mode users with a special permission can still delete or shorten retention. In compliance mode nobody can, the root user included. AWS documents only one early exit for compliance mode: delete the whole account. [AWS on S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

A default retention rule on the backup bucket looks like this. Apply it with `aws s3api put-object-lock-configuration` on a bucket created with object lock enabled.

```json
{
  "ObjectLockEnabled": "Enabled",
  "Rule": {
    "DefaultRetention": { "Mode": "COMPLIANCE", "Days": 35 }
  }
}
```

Pick the retention from your detection time, not from habit. Start in governance mode while you tune retention. A compliance lock set to 3,650 days by mistake cannot be undone. Compliance mode also collides with deletion requests. A 2025 commenter noted that scrubbing one user from every backup is too expensive. Decide the policy with your privacy team before you lock anything for years. [HN on deletion requests versus backups](https://news.ycombinator.com/item?id=44380684)

Lock duration has a subtle failure. Deduplicating backup tools reuse old chunks in new snapshots. A 2025 commenter found tools that lock a chunk for 90 days on first upload and never extend the lock. Old chunks that new snapshots still use become deletable. Check that your tool refreshes those locks. [HN on locks that are never extended](https://news.ycombinator.com/item?id=43392841)

Without object storage, you can get a similar effect from the server side. Restic can talk to an append-only endpoint. One provider described forcing `rclone serve restic --stdio --append-only` through an SSH `authorized_keys` command. Another commenter used `zfs allow` to let a backup user create snapshots but not destroy them. A pull design goes further. Production then holds no credential for the backup store at all. [HN on append-only restic over SSH](https://news.ycombinator.com/item?id=44212849) · [HN on ZFS delegated snapshot rights](https://news.ycombinator.com/item?id=44762795) · [HN on pull-based backups](https://news.ycombinator.com/item?id=48982075)

## Ransomware changes the threat model

A disk failure is random. An attacker is not. Ransomware operators find the backup system before they encrypt anything. A 2024 commenter noted that attackers wait two weeks or more. They then delete cloud backups with credentials found on the host. [HN on what ransomware does to backups](https://news.ycombinator.com/item?id=41199398)

Two properties matter most. First, keep retention longer than the attacker's dwell time. A July 2026 commenter described attackers who corrupted old records slowly. They read the victim's wiki to learn how long to wait until every backup was tainted. Second, separate credentials. No production host should hold a key that can delete a backup. [HN on attackers waiting out retention](https://news.ycombinator.com/item?id=48990299)

The July 2026 attack on Romania's land registry shows both. The attacker wiped the systems and claimed to have deleted the backups. The backups that sat on the same reachable network were gone. An offline copy survived. The agency is rebuilding its network from scratch. A commenter warned that the offline copy was probably days old. Another commenter recalled a ransomware attack on Slovakia's land register in January 2025. That registry needed months to restore from backups and paper files. [HN on the offline copy that saved the registry](https://news.ycombinator.com/item?id=48978985) · [HN on reachable backups not being backups](https://news.ycombinator.com/item?id=48981656) · [HN on the Slovak land register attack](https://news.ycombinator.com/item?id=48979589)

The handbook's recommendation for a ransomware runbook:

1. Restore into a clean network and a clean account. Do not restore onto hosts the attacker controlled.
2. Restore from a point before the earliest known intrusion. You will need logs to find that point. See [Observability: logs, metrics, traces](21-observability-logs-metrics-traces.md).
3. Rotate every credential before you reconnect anything. See [Configuration and secrets](15-configuration-and-secrets.md).
4. Rebuild hosts from code instead of cleaning them. Infrastructure as code (IaC) makes the rebuild fast. See [Infrastructure as code tools](12-infrastructure-as-code-tools.md).

## Restore testing: an untested backup is a hope

The GitLab outage of January 31, 2017 is still the standard lesson. An engineer meant to wipe the data directory on a broken secondary database. The command ran on the primary. About 300 GB was gone in a second or two. None of the backup methods worked as expected. The nightly `pg_dump` job used Postgres 9.2 binaries against a 9.6 database. It failed on every run. The failure emails were rejected by the receiving server. The S3 bucket was empty. Recovery used an LVM snapshot that an engineer had taken by hand six hours earlier for staging. GitLab lost about six hours of database changes: roughly 5,000 projects, 5,000 comments and 700 new users. [GitLab postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) · [HN on the five methods that failed](https://news.ycombinator.com/item?id=13537436) · [HN on the empty S3 bucket](https://news.ycombinator.com/item?id=13537307)

Silent failure is the common thread. An August 2026 commenter had a daily `pg_dump` cron job that worked until the disk filled. After that the dumps were truncated halfway. `psql` happily replayed a truncated dump until the last broken line. Their fix was a job that checks for the dump's completion marker. [HN on truncated dumps](https://news.ycombinator.com/item?id=49466530)

A restore command that succeeds is still not proof. A September 2026 commenter pushed back on the idea that AI agents now make backup testing cheap. The current version of the application has to work with the restored data. The only check is to use the data. [HN on testing with the application, not the restore command](https://news.ycombinator.com/item?id=49576319)

The cheapest way is to make restores part of normal work. One commenter refreshes a lower environment from production backups every week. Another runs the same backups through an anonymizer into the test environment. A November 2026 commenter built data extraction jobs on top of yesterday's restore. Each run proves that yesterday's backup restores. [HN on weekly environment refreshes from backups](https://news.ycombinator.com/item?id=49734650) · [HN on anonymized restores for test](https://news.ycombinator.com/item?id=49740378) · [HN on extraction from restores as a continuous test](https://news.ycombinator.com/item?id=50699626)

Measure restore time as well as success. A November 2026 commenter warned about a dashboard that counts only finished drills. Nine restores finish in an hour. The tenth is abandoned after four hours. The dashboard shows a perfect one hour restore. The tenth run is the one that answers your RTO question. Download speed is a hidden cost. A 2025 sysadmin judged cloud restores too slow for their customers after a fire. [HN on the restore test that never finished](https://news.ycombinator.com/item?id=50664387) · [HN on slow restores from cloud backup](https://news.ycombinator.com/item?id=45486379)

### A runnable restore drill

The script below backs up a SQLite database with the online backup API. It writes a manifest at backup time. A later run restores the copy into a scratch directory and checks four things:

1. The restored file matches the checksum recorded at backup time.
2. SQLite's `integrity_check` passes.
3. The newest business row was younger than the RPO when the backup ran.
4. Row counts and a hash of every row match the manifest.

The pattern carries over to Postgres or MySQL. Swap the backup call for your real tool. Swap the copy for your real restore. Keep the four checks.

```python
#!/usr/bin/env python3
"""usage: restore_check.py backup <live.db> <backup-dir>
          restore_check.py verify <backup-dir> <scratch-dir> <rpo-seconds>"""
import hashlib, json, shutil, sqlite3, sys, time
from pathlib import Path

FRESHNESS_SQL = "select max(created_at) from orders"  # newest business row

def sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            h.update(chunk)
    return h.hexdigest()

def rows_digest(db):
    con = sqlite3.connect(f"file:{db}?mode=ro", uri=True)
    h, counts = hashlib.sha256(), {}
    for (t,) in con.execute("select name from sqlite_master where type='table' "
                            "and name not like 'sqlite_%' order by name"):
        rows = con.execute(f'select * from "{t}" order by rowid').fetchall()
        counts[t] = len(rows)
        h.update(t.encode())
        for r in rows:
            h.update(repr(r).encode())
    con.close()
    return h.hexdigest(), counts

def backup(live, out_dir):
    out_dir.mkdir(parents=True, exist_ok=True)
    dest = out_dir / "backup.db"
    src, dst = sqlite3.connect(live), sqlite3.connect(dest)
    with dst:
        src.backup(dst)  # consistent even while writers run
    src.close(); dst.close()
    digest, counts = rows_digest(dest)
    m = {"sha256": sha256(dest), "rows_sha256": digest,
         "counts": counts, "taken_at": int(time.time())}
    (out_dir / "manifest.json").write_text(json.dumps(m, indent=2))
    return m

def verify(backup_dir, scratch, rpo_s):
    m = json.loads((backup_dir / "manifest.json").read_text())
    scratch.mkdir(parents=True, exist_ok=True)
    db = scratch / "restored.db"
    shutil.copyfile(backup_dir / "backup.db", db)  # stand-in for the real restore
    fails = []
    if sha256(db) != m["sha256"]:
        fails.append("file checksum differs from manifest")
    try:
        con = sqlite3.connect(db)
        ok = con.execute("pragma integrity_check").fetchone()[0]
        newest = con.execute(FRESHNESS_SQL).fetchone()[0]
        con.close()
        if ok != "ok":
            fails.append(f"integrity_check: {ok}")
        if newest is None or m["taken_at"] - newest > rpo_s:
            fails.append(f"newest row is older than the RPO ({rpo_s}s) at backup time")
        digest, counts = rows_digest(db)
        if counts != m["counts"]:
            fails.append(f"row counts {counts} differ from manifest {m['counts']}")
        elif digest != m["rows_sha256"]:
            fails.append("row contents differ from manifest")
    except sqlite3.DatabaseError as e:
        fails.append(f"cannot read restored database: {e}")
    return fails

if __name__ == "__main__":
    if sys.argv[1] == "backup":
        print(json.dumps(backup(Path(sys.argv[2]), Path(sys.argv[3]))))
        sys.exit(0)
    fails = verify(Path(sys.argv[2]), Path(sys.argv[3]), int(sys.argv[4]))
    for f in fails:
        print("FAIL:", f)
    print("PASS" if not fails else "RESTORE NOT TRUSTED")
    sys.exit(1 if fails else 0)
```

The script was tested on a database with 5,300 rows. A clean backup passed. A single flipped byte failed three checks. A half-truncated file failed the checksum and would not open. A backup whose newest order was two hours old failed a 15 minute RPO.

Run the verify step from a scheduler separate from the backup host. Store the manifest beside the backup in the locked bucket. Alert when the job fails or stays silent for two intervals. A drill that stopped running looks exactly like a drill that passes. See [Alert design](22-alert-design.md) for heartbeat alerts.

## Multi-region and multi-provider trade-offs

Backups in another region are cheap. Running the service in another region is not. The options climb in cost and drill effort:

| Pattern | Typical RTO | Data loss | What it costs |
|---|---|---|---|
| Backups copied to another region and account | Hours to days | Up to the backup interval | Storage and transfer only |
| Pilot light: data replicated, compute defined in IaC but off | 1 to 4 hours | Seconds to minutes | Replica cost plus regular failover drills |
| Warm standby at reduced size | Minutes | Seconds | A second running stack |
| Active-active | Near zero | Near zero with synchronous writes | Double cost plus consistency work in the application |

Only synchronous replication reaches zero data loss. A September 2026 commenter made the point plainly. Without a remote acknowledgement for each write, losing the site loses data. The same commenter recalled Google's 2023 Paris flood. Every zone in that region went dark. Customers were told to restore from backups elsewhere. [HN on synchronous writes and the Paris flood](https://news.ycombinator.com/item?id=49736998)

Region failure is real. In September 2026 AWS said it could not restore some data from Middle East facilities struck by Iran. A commenter noted that all three data centers behind the Bahrain region sat in one small area under one government. Another noted that EBS volumes were never promised to survive a site loss. Backing them up is the customer's job. [HN on one region in one small area](https://news.ycombinator.com/item?id=49724182) · [HN on what AWS promised for each storage type](https://news.ycombinator.com/item?id=49733497)

Distance rules come from older disasters. Before 9/11 many financial firms kept recovery sites three to five miles from their offices. Afterward the industry adopted a 50 mile rule. Data residency laws push the other way. A September 2026 commenter argued that one-country storage keeps every copy inside that country's risks. [HN on the post 9/11 distance rule](https://news.ycombinator.com/item?id=45488588) · [HN on residency rules and regional disasters](https://news.ycombinator.com/item?id=49733167)

Your failover plan also depends on the control plane. During the AWS us-east-1 outage of October 20, 2025 one team had a multi-region application ready. They could not fail over. Their AWS sign-in lived only in us-east-1. The region recovered before they got root credentials out of the vault. [HN on being locked out of the failover](https://news.ycombinator.com/item?id=45643848)

Many teams rationally choose a smaller goal. A 2025 commenter's company copies data and database backups into a second cloud. They skipped cross-cloud high availability on purpose. They chose RPO over RTO. Another commenter asked how many companies compare hot failover with simply being down six hours a year. [HN on chasing RPO over RTO](https://news.ycombinator.com/item?id=46081031) · [HN on paying for downtime instead](https://news.ycombinator.com/item?id=45646510)

The handbook's recommendation: every team should hold tier 0 data in a second account at minimum. Run compute in a second region only when the RTO in your tiering table demands it. Drill that region at least twice a year. A standby that has never served traffic is a guess. See [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) for cell designs that shrink the blast radius instead.

## Where practitioners disagree

**Push or pull.** Pull designs keep backup credentials off production hosts. They also add a server to patch and monitor. A middle ground is soft-offline. Sources push to a drop zone. The backup system pulls from it. Neither end can reach the other. Push is fine when the target provably refuses deletes. [HN on soft-offline backups](https://news.ycombinator.com/item?id=42701453)

**Offline media or object lock.** One September 2026 commenter argued that immutable storage is software. Software can eventually be defeated by a remote attacker. A monthly copy to a disk in a drawer cannot. A reply countered that an attacker rarely compromises you and your storage provider at once. Offline media wins for small critical data when someone really does the monthly swap. Object lock wins otherwise. [HN on deferred offline copies](https://news.ycombinator.com/item?id=49546354) · [HN on object lock as the practical answer](https://news.ycombinator.com/item?id=49546550)

**Restore cadence.** Some commenters want a daily restore of everything. A December 2024 commenter called that infeasible beyond toy projects. Consumer products can hold hundreds of terabytes. Daily restores suit small databases. Large estates should run daily integrity checks, weekly partial restores and a quarterly full restore with a stopwatch. [HN on daily restores being infeasible at scale](https://news.ycombinator.com/item?id=42367152)

**Build or buy.** A 2025 commenter who builds backup software repeated a saying from their field. Teams should not build their own backup and disaster recovery tooling. Homegrown scripts suit a few databases with a clear owner. Buy when you have many systems or a short RTO. Test restores either way. [HN on not building your own backup system](https://news.ycombinator.com/item?id=44620042)

## Failure walkthrough: the production volume is gone

Here is a walkthrough built from the April 2026 incident. The handbook's synthesis, not a sourced timeline.

**Minute 0.** Database errors page the on-call engineer. The volume and its provider backups are gone. Declare an incident and name an incident commander. Freeze every agent and pipeline that touches infrastructure. The token that deleted the volume is still valid.

**Minute 15.** Revoke and rotate the token. List every credential that could reach production. See [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md).

**Minute 30.** Find the newest independent copy. If you followed the tiering table, a base backup and WAL archive sit in another account under object lock. If you did not, look for scraps. Lower environment refreshes and analytics exports count. GitLab recovered from a snapshot taken for staging.

**Hour 1.** Restore into a new volume. Replay the WAL to a point just before the delete. Run the four drill checks before you send traffic. Compare row counts with the last known metrics.

**Hour 2.** Point the application at the restored database. Record the data loss window and tell customers.

**After.** The postmortem asks why one token could delete production. It also asks why the backups shared the volume's lifecycle. Move backups to an account that production identities cannot reach. Turn on deletion protection for every tier 0 resource. A commenter noted that clearing the AWS flag takes a separate API call. [HN on deletion protection](https://news.ycombinator.com/item?id=47912924)

## Checklist

- Every data store has a tier, an RPO, an RTO and an owner.
- Derivable stores have a timed rebuild procedure instead of a backup.
- Tier 0 and tier 1 copies differ in location, time, credentials, account and tool.
- At least one copy is immutable with retention longer than your detection time.
- No production host or CI job holds a credential that can delete backups.
- Deletion protection is on for every tier 0 database, volume and bucket.
- An automated restore verifies checksum, integrity, freshness and row contents.
- The restore job alerts on failure and on silence.
- Restore duration is measured, including the runs that never finished.
- A full drill with a stopwatch runs at least quarterly for tier 0.
- Failover does not depend on a control plane in the failed region.
- A ransomware runbook restores into a clean account before the first intrusion.
