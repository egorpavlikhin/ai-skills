# When not to use Kubernetes

[Back to the guide](index.md)

Kubernetes is the default answer to "where do containers run" in many organizations. It is not the only good answer. This chapter gives the simpler options and the conditions under which each one wins. It lays out the conditions that justify Kubernetes. It ends with a worked single-VM setup: a systemd unit, a reverse proxy and a deploy script with rollback and a dry-run mode. The argument between "just use Kubernetes" and "you do not need it" runs through the whole chapter. Both sides are right under different conditions. [Kubernetes in practice](17-kubernetes-in-practice.md) covers running a cluster well once you choose one. [PaaS versus self-managed](19-paas-versus-self-managed.md) covers hosted platforms. [Leaving the cloud](20-leaving-the-cloud.md) covers the hardware side.

## The argument in one paragraph each

**The case against.** Kubernetes brings a control plane, an overlay network, a config language and an add-on ecosystem. Each needs upgrades. A 2024 commenter worked at two companies that deployed with shell scripts and plain Docker commands. One served over a billion requests a day from two PHP services. Both had on-demand test environments in minutes. Their current employer was months into a Kubernetes migration with one shared test environment and three-hour feedback. [HN on shell-script deploys at scale](https://news.ycombinator.com/item?id=42227960) In a 2024 thread about leaving Kubernetes, a commenter reported that the platform had cost them more than a million dollars in DevOps time and cloud spend. They moved to Cloud Run. [HN on leaving Kubernetes for Cloud Run](https://news.ycombinator.com/item?id=42042366)

**The case for.** Every team that deploys services rebuilds the same pieces: rollout, health checks, config, secrets, service discovery, TLS and scaling. Kubernetes gives those pieces a shared vocabulary. An April 2026 commenter put the strongest form of the argument. The win is not that Kubernetes makes the best choice for each concern. The win is that the choices are made and agreed upon. A whole ecosystem of tools, people and knowledge already speaks that language. [HN on Kubernetes as agreed-upon choices](https://news.ycombinator.com/item?id=47912267) A 2024 devops engineer at a 100-developer company added the platform view. With clusters, CI templates and curated charts already in place, a one-off VM was more work than the paved path. [HN on the paved path at a large org](https://news.ycombinator.com/item?id=39810132)

Both arguments are true. The question is which situation you are in.

## The options

From least to most moving parts:

1. **A single VM or bare-metal server with systemd.** One host. Binaries or containers run as systemd services. A reverse proxy in front. Backups and a second host for recovery.
2. **Docker Compose or Podman with Quadlet on one host.** The same shape with containers. Compose gives one declarative file. Quadlet hands each container to systemd.
3. **A deploy tool over SSH to a few hosts.** Kamal, Dokku or similar. They build or pull an image, start it next to the old one, check health and switch traffic.
4. **A lightweight multi-host orchestrator.** Docker Swarm, Nomad or newer Compose-based tools. They schedule containers across a handful of machines.
5. **A managed container service.** AWS ECS with Fargate, Google Cloud Run, Azure Container Apps. You hand over an image and a few settings. The provider runs the scheduler.
6. **Lightweight Kubernetes** such as k3s on a few nodes. The full API with a smaller footprint.
7. **Managed Kubernetes** such as EKS, GKE or AKS.

A 2024 commenter laid out almost the same ladder. Docker for one container. Compose for several on one node. Swarm across nodes. Nomad for more than containers. k3s or k0s for Kubernetes with less pain. [HN on the container orchestration ladder](https://news.ycombinator.com/item?id=39814863)

## Decision table

| Condition | Single VM with systemd or Compose | SSH deploy tool (Kamal and similar) | Managed containers (ECS, Cloud Run) | Kubernetes |
|---|---|---|---|---|
| Services to run | 1 to 5 | 1 to 15 | Any | 10 or more, or many teams |
| Hosts | 1, plus a standby | 2 to 10 | None to manage | 3 or more nodes |
| Team operating it | Developers, part time | Developers, part time | Developers | A platform owner, at least part time |
| Zero-downtime deploys | Two instances behind a proxy | Built in | Built in | Built in |
| Autoscaling on load | No | Manual | Yes | Yes |
| Third-party software shipped as Helm charts or operators | Poor fit | Poor fit | Poor fit | Good fit |
| Runs on premises or air-gapped | Yes | Yes | No | Yes, with effort |
| Cloud lock-in | Low | Low | High | Low to medium |
| Platform team and golden path already exist | Duplicates effort | Duplicates effort | Depends | Good fit |

Read the table by rows that apply to you. If most of your marks fall in the left two columns, start there. One mark in the Kubernetes column rarely justifies the move. Several usually do.

### Conditions that justify Kubernetes

A 2024 commenter gave a checklist of questions in a thread about simpler deploys. Do you need load balancing and TLS rotation? Horizontal scaling? High availability and disaster recovery? Full staging stacks on demand? Off-the-shelf software installed from Helm charts? DNS integration? Their view was that many yes answers leave no better option. [HN on questions that point to Kubernetes](https://news.ycombinator.com/item?id=42231318) Another commenter reframed the question. Kubernetes is a tool for building a computer cluster. If one machine gives you all the compute you need and you do not need redundancy, you may not need a cluster. [HN on Kubernetes as a cluster tool](https://news.ycombinator.com/item?id=42252842)

The handbook's synthesis of conditions that justify Kubernetes:

- **Many teams deploy independently** and need one shared interface for deploys, config and access control. This is the strongest reason. It is organizational, not technical.
- **A platform team exists or is funded.** Someone owns upgrades, add-ons and the golden path. See [Platform engineering](30-platform-engineering.md).
- **Workloads need scheduling across many nodes**: batch jobs, GPU pools, bin packing to cut cost.
- **You run vendor software delivered as charts or operators.** Fighting the delivery format costs more than adopting it.
- **You must run the same platform on premises and in one or more clouds.** Managed container services do not travel.
- **Hiring.** A June 2026 commenter noted that Kubernetes skills make it easy to replace an SRE. The new person can read the cluster state on day one. [HN on hiring for Kubernetes](https://news.ycombinator.com/item?id=48548542)

### Conditions that point away from it

- **One to a few services, one team, steady load.** A single server handles more than most people expect. A 2024 commenter had several front-page HN projects on small droplets with no trouble. [HN on small servers handling front-page traffic](https://news.ycombinator.com/item?id=39809732)
- **No one owns the platform.** A 2024 commenter joked that easy Kubernetes needs only two or three dedicated full-time engineers. [HN on Kubernetes staffing](https://news.ycombinator.com/item?id=42233109) A December 2025 commenter ran on premises with no Kubernetes experience on the team. Experts told them to plan for two full-time people. They ran Docker Swarm on five servers instead. [HN on Swarm for an on-premises team](https://news.ycombinator.com/item?id=46149117)
- **Small hardware budgets.** A 2025 commenter who ran Kubernetes clusters at work could not fit it on a $10 VPS with one shared vCPU and 2 GB of RAM. Their side projects stayed on Compose. [HN on Kubernetes on a small VPS](https://news.ycombinator.com/item?id=43899840)
- **You are on one cloud and want containers without a cluster.** Managed container services cover most stateless web workloads. A 2025 commenter called the move from Kubernetes to ECS the best decision their team had made. Another had run ECS for years at several companies with almost no trouble. [HN on moving to ECS](https://news.ycombinator.com/item?id=42833617) · [HN on ECS just working](https://news.ycombinator.com/item?id=43324920)

Even the managed services have a cost. A 2025 commenter could not see why ECS, let alone EKS, would be easier than a few Linux boxes for a team without platform staff. [HN on a few Linux boxes](https://news.ycombinator.com/item?id=43055141)

## Option notes

**systemd alone.** systemd already restarts crashed processes, starts services at boot, captures logs in journald and applies sandboxing. A 2025 commenter ran hobby projects as single binaries under systemd with no containers. CI built the binaries. A script downloaded and swapped them. A second script rolled back. [HN on systemd with single binaries](https://news.ycombinator.com/item?id=43900595) A May 2026 commenter had run Go binaries under systemd in production for over ten years. Their Docker-based setups failed now and then. [HN on ten years of systemd deploys](https://news.ycombinator.com/item?id=48021686)

**Docker Compose.** A May 2026 commenter had used Compose in production since 2015. That included large companies. They never traced a failure to Compose itself. [HN on Compose in production](https://news.ycombinator.com/item?id=48021307) The gap is rolling deploys. Another commenter in the same thread wanted two replicas and zero downtime without Swarm. The networking got involved enough that they would use Kubernetes instead. [HN on rolling deploys with Compose](https://news.ycombinator.com/item?id=48021460) A sharper reply called Compose fine only for toy cases. Their questions were fair. What happens when a deploy fails halfway? What happens when the host upgrade does not come back? [HN on Compose failure handling](https://news.ycombinator.com/item?id=48023090) The worked example below answers those questions for a single host.

**Podman with Quadlet.** Each container becomes a systemd unit. A 2025 commenter ran a whole home lab this way and kept finding Kubernetes variants not worth the extra hassle. [HN on Quadlet in a home lab](https://news.ycombinator.com/item?id=43900809) See [Containers and images](16-containers-and-images.md) for rootless trade-offs.

**SSH deploy tools.** Kamal starts the new container, health-checks it and then stops the old one. That overlap has a trap. An April 2026 thread dissected a data loss report. Both containers had the same SQLite files open during the switch. A commenter traced the problem to WAL shared memory across containers. A reply later found that WAL works across container boundaries. The lesson stands either way. Blue-green on one host means two versions touch the same state at once. [HN on overlapping containers and SQLite](https://news.ycombinator.com/item?id=47676525) · [HN on WAL across containers](https://news.ycombinator.com/item?id=47676854) A 2025 commenter left Coolify because deploys killed in-flight requests. They named Kamal and Dokku as the alternatives. [HN on zero-downtime deploys in self-hosted PaaS](https://news.ycombinator.com/item?id=43589794)

**Docker Swarm and Nomad.** Swarm keeps Compose syntax across nodes. A June 2026 commenter recommended it as the simple option most people overlook. [HN on Docker Swarm](https://news.ycombinator.com/item?id=48553311) Nomad has a mixed record. A June 2026 commenter lost interest after HashiCorp's license change. [HN on the Nomad license change](https://news.ycombinator.com/item?id=48548257) Another had run hundreds of Nomad, Consul and Vault clusters. A starter production deployment needed 12 VMs across three Raft clusters. Upgrades often broke and needed manual fixes. [HN on running Nomad in production](https://news.ycombinator.com/item?id=48550320)

**The gap in the middle.** A 2024 commenter saw a gap between Compose and Kubernetes. They wanted an opinionated tool with less than Kubernetes and a little more than Compose. [HN on the gap between Compose and Kubernetes](https://news.ycombinator.com/item?id=42230273) New tools keep trying to fill that gap. Judge them on upgrade history and on who maintains them.

## Worked example: one VM, two instances, safe deploys

This setup runs a stateless HTTP service on one Linux VM. It gives zero-downtime deploys, automatic rollback on a failed health check and a dry-run mode. The database lives elsewhere. Use a managed database or a separate host with its own backups. See [Disaster recovery and backups](27-disaster-recovery-and-backups.md).

Layout on the host:

```text
/opt/orders-api/
  releases/1.4.1/orders-api
  releases/1.4.2/orders-api
  current -> releases/1.4.2
/etc/orders-api/env          # config and secrets, mode 0600, owned by root
/etc/systemd/system/orders-api@.service
```

### The systemd unit

A template unit runs one instance per port. Two instances let you restart one while the other serves traffic.

```ini
# /etc/systemd/system/orders-api@.service
[Unit]
Description=orders-api instance on port %i
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
User=orders
Group=orders
WorkingDirectory=/opt/orders-api/current
EnvironmentFile=/etc/orders-api/env
Environment=PORT=%i
ExecStart=/opt/orders-api/current/orders-api
Restart=on-failure
RestartSec=2
TimeoutStopSec=30
MemoryMax=512M
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
StateDirectory=orders-api
LogsDirectory=orders-api

[Install]
WantedBy=multi-user.target
```

Enable both instances once with `systemctl enable --now orders-api@8081 orders-api@8082`. The service must exit cleanly on SIGTERM within `TimeoutStopSec`. It should stop accepting new connections and finish in-flight requests first. `MemoryMax` gives you the same protection as a container memory limit. The hardening lines give most of the isolation a container would. `systemd-analyze security orders-api@8081` scores the result.

### The reverse proxy

Caddy fronts both instances, terminates TLS with automatic certificates and skips an instance that fails its health check:

```text
orders.example.com {
    reverse_proxy 127.0.0.1:8081 127.0.0.1:8082 {
        health_uri /healthz/ready
        health_interval 2s
        lb_try_duration 5s
    }
}
```

`lb_try_duration` makes Caddy retry a request on the other instance while one restarts. nginx or HAProxy work the same way with their own health check settings.

### The deploy script

CI builds the artifact once, uploads it with a checksum and calls this script on the host over SSH. The script fetches the release, verifies it and switches a symlink atomically. It restarts one instance at a time. If an instance fails its health check, it points the symlink back and restarts everything on the previous release. `--dry-run` prints every command without running it.

```bash
#!/usr/bin/env bash
# Deploy one release of orders-api to this VM. Usage: deploy.sh <version> [--dry-run]
set -euo pipefail

APP=orders-api
BASE=${BASE:-/opt/$APP}
ARTIFACTS=${ARTIFACTS:-https://artifacts.example.internal/$APP}
INSTANCES=${INSTANCES:-"8081 8082"}
KEEP=${KEEP:-5}

VERSION=${1:?usage: deploy.sh <version> [--dry-run]}
DRY_RUN=0; [[ ${2:-} == "--dry-run" ]] && DRY_RUN=1

run() { if (( DRY_RUN )); then echo "DRY-RUN: $*"; else "$@"; fi; }
log() { echo "[$(date -u +%H:%M:%S)] $*"; }

healthy() {  # healthy <port>: wait up to 30 s for the readiness endpoint
  (( DRY_RUN )) && { echo "DRY-RUN: wait for http://127.0.0.1:$1/healthz/ready"; return 0; }
  for _ in $(seq 1 30); do
    curl -fsS --max-time 2 "http://127.0.0.1:$1/healthz/ready" >/dev/null 2>&1 && return 0
    sleep "${HEALTH_SLEEP:-1}"
  done
  return 1
}

switch_to() {  # atomically point "current" at a release directory
  run ln -sfn "$1" "$BASE/current.new"
  run mv -T "$BASE/current.new" "$BASE/current"
}

RELEASE="$BASE/releases/$VERSION"
PREVIOUS=$(readlink "$BASE/current" 2>/dev/null || true)

if [[ "$PREVIOUS" == "$RELEASE" ]]; then
  log "$VERSION is already current. Nothing to do."; exit 0
fi

log "Fetching $VERSION"
if [[ ! -d "$RELEASE" ]]; then
  run mkdir -p "$RELEASE"
  run curl -fsSL -o "$RELEASE/$APP.tar.gz" "$ARTIFACTS/$VERSION/$APP.tar.gz"
  run curl -fsSL -o "$RELEASE/$APP.tar.gz.sha256" "$ARTIFACTS/$VERSION/$APP.tar.gz.sha256"
  if (( ! DRY_RUN )); then
    (cd "$RELEASE" && sha256sum -c "$APP.tar.gz.sha256")
  fi
  run tar -xzf "$RELEASE/$APP.tar.gz" -C "$RELEASE"
fi

log "Switching current: ${PREVIOUS:-none} -> $RELEASE"
switch_to "$RELEASE"

for port in $INSTANCES; do
  log "Restarting $APP@$port"
  run systemctl restart "$APP@$port"
  if ! healthy "$port"; then
    log "$APP@$port failed its health check. Rolling back."
    if [[ -n "$PREVIOUS" ]]; then
      switch_to "$PREVIOUS"
      for p in $INSTANCES; do run systemctl restart "$APP@$p"; done
    fi
    exit 1
  fi
done

log "Pruning old releases, keeping $KEEP"
if (( ! DRY_RUN )); then
  ls -1dt "$BASE"/releases/*/ | tail -n +"$((KEEP + 1))" | while read -r old; do
    [[ "${old%/}" == "$RELEASE" ]] || rm -rf -- "$old"
  done
fi
log "Deployed $VERSION"
```

Design notes:

- **One artifact, many hosts.** CI builds once and the script only fetches. The same checksum reaches staging and production. [Continuous delivery and environments](07-continuous-delivery-and-environments.md) explains build once, promote many.
- **Atomic switch.** `ln -sfn` to a temporary name followed by `mv -T` replaces the symlink in one rename. A crash mid-deploy never leaves `current` missing.
- **Rollback is a symlink flip.** The previous release stays on disk. A manual rollback is `deploy.sh 1.4.1`. The script sees the directory and skips the download.
- **Health gates each instance.** The second instance restarts only after the first is ready. A bad release takes down one instance at most. The proxy routes around it.
- **Schema changes are separate.** The script does not run migrations. Run them as their own step with the expand and contract pattern from [Database migrations during deploys](10-database-migrations-during-deploys.md). Then a code rollback is always safe.

The handbook tested this script in a scratch sandbox with stubbed `curl` and `systemctl`. The tests covered the dry run, first deploy, upgrade, the no-op redeploy, rollback after a failed health check, a checksum mismatch and pruning. Test your own copy the same way before you trust it. Swap the commands it calls for stubs on `PATH` and point `BASE` at a temp directory.

Call it from CI after the build:

```bash
ssh deploy@orders-1.example.internal "sudo /usr/local/bin/deploy.sh ${VERSION} --dry-run"
ssh deploy@orders-1.example.internal "sudo /usr/local/bin/deploy.sh ${VERSION}"
```

Give the deploy user a sudoers rule for this one script and nothing else.

### Debugging walkthrough: the deploy rolls back every time

A new release passes CI. On the host the script reports a failed health check on port 8081 and rolls back. Work through it in order.

1. **Read the unit's own logs.** Run `journalctl -u orders-api@8081 --since "10 min ago"`. A stack trace at startup usually names the cause. Missing config keys are the most common one.
2. **Check the unit state.** `systemctl status orders-api@8081` shows whether the process crashed, is restarting or hit the start limit. The start limit in the unit stops a crash loop after five tries in five minutes. Run `systemctl reset-failed` after you fix the cause.
3. **Check the sandbox.** `ProtectSystem=strict` makes the filesystem read-only except for listed paths. A release that writes a cache file to its own directory fails here. Move the write to the state directory or a temp path.
4. **Run the binary by hand as the service user.** Use `systemd-run --uid=orders --property=EnvironmentFile=/etc/orders-api/env` with the new binary path. You get the same user and environment without touching `current`.
5. **Check the health endpoint itself.** A readiness check that calls the database fails when the database is slow. Decide whether readiness should depend on it. A dependency outage should not block every deploy.

Fix forward with a new version. The script already left the old release serving.

### Failure walkthrough: the host does not come back

The answer to "what if the box dies" is a second box and a rebuild path, not a cluster. Prepare these before you need them:

1. **Rebuild from code.** The VM comes from infrastructure as code (IaC) and a provisioning script. Run the script on a fresh VM every month to prove it still works. [Infrastructure as code tools](12-infrastructure-as-code-tools.md) covers the options.
2. **Keep a standby.** A second VM in another zone with the same release deployed. Point DNS or a cloud load balancer at both. The proxy health check on each host covers process failure. The load balancer covers host failure.
3. **Keep state off the host.** Sessions in the database or a cache service. Uploads in object storage. The VM becomes disposable.
4. **Patch with a reboot plan.** Unattended security updates plus a weekly reboot window. Drain the host from the load balancer first. Deploy to the standby before you reboot the primary.

With two hosts you need to deploy to both. Run the script on each in turn. Remove the host from the load balancer before you start and add it back after. At that point a deploy tool such as Kamal may be less code than your own loop. At five or more hosts with several services, revisit the decision table.

## Counting the real cost

Compare options by recurring work, not by setup effort. Setup happens once. Upgrades, patching and on-call happen every month. This is the handbook's synthesis, not a sourced claim. Treat the list as a template for your own estimate.

- **Single VM.** OS patching and reboots. Caddy automates certificate renewal. Rebuild drills. A few hours a month for a small service.
- **SSH deploy tool on a few hosts.** The same per host. Add the tool's own upgrades and its proxy.
- **Managed containers.** Almost no host work. The cost moves to the cloud bill and to provider limits. Cold starts, request timeouts and per-request pricing need checking against your traffic.
- **Managed Kubernetes.** Control plane upgrades about three times a year. Node image updates. Every add-on from the table in [Kubernetes in practice](17-kubernetes-in-practice.md) on its own cadence. Part of an engineer at minimum.
- **Self-run Kubernetes.** All of the above plus etcd, certificates and the control plane itself.

Then add the cost of not having a feature. Downtime during deploys has a price. So does a manual scale-up during a traffic spike. Write both numbers next to the platform cost before you decide.

## Migration paths in both directions

**From a VM to Kubernetes.** Containerize first and run the container under systemd or Compose on the same VM. Add health endpoints and graceful shutdown. Move config into environment variables. Each step pays off on the VM too. When you move, the manifest is short. The hard parts are already done.

**From Kubernetes to something simpler.** List what the cluster does for you today: certificates, DNS, secrets, cron jobs, autoscaling, log shipping. Each line needs a replacement before you leave. A 2025 commenter who wanted Kubernetes on a small VPS ended up rebuilding cron, routing and deploys by hand. [HN on rebuilding Kubernetes features by hand](https://news.ycombinator.com/item?id=43899840) Move the stateless services first. Leave operators and stateful workloads for last. Often they move to managed services instead.

## Where practitioners disagree

**"Just use managed Kubernetes" versus "just use a VM".** Managed Kubernetes is reasonable when the organization already runs it and has a golden path. It also fits when several teams deploy independently, or when you expect to need autoscaling and vendor charts soon. A VM is reasonable for one team with a few services and steady load. It also fits when no one would own cluster upgrades and the budget is tight. Neither choice is permanent. The VM path above keeps the migration to Kubernetes cheap.

**k3s on a few nodes versus Compose on one.** A December 2025 commenter found small k3s clusters so easy they saw no reason to look elsewhere. [HN on k3s for small setups](https://news.ycombinator.com/item?id=46144768) That view fits people who already know Kubernetes well. Compose or systemd fits teams who do not. It also fits when the host has under 4 GB of RAM or when one host is all you need.

**Managed container services versus portability.** ECS and Cloud Run fit teams on one cloud who want the least operations work. Kubernetes or plain VMs fit teams who must run in more than one place. They also fit when a provider's pricing or limits might push you out later.

## Checklist

- [ ] You wrote down which rows of the decision table apply to you and why.
- [ ] Someone owns the platform you chose, by name.
- [ ] Services expose readiness endpoints and shut down cleanly on SIGTERM.
- [ ] Deploys fetch a prebuilt artifact with a checksum. The host never builds.
- [ ] Rollback is one command and was tested in the last month.
- [ ] Each host runs at least two instances behind a health-checking proxy, or you accept downtime per deploy in writing.
- [ ] State lives off the application host.
- [ ] A fresh host can be built from code. The rebuild was tested recently.
- [ ] Unit files use systemd sandboxing and memory limits.
- [ ] The conditions that would make you revisit the choice are listed with numbers.
