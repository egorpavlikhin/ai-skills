# Kubernetes in practice

[Back to the guide](index.md)

This chapter is for teams that already run Kubernetes or have decided to. It covers the parts that cause most day-to-day pain. These are resource requests and limits, the upgrade treadmill, Helm and Kustomize, operators, the Gateway API and the choice between managed and self-run clusters. Whether you should run Kubernetes at all is the subject of [When not to use Kubernetes](18-when-not-to-use-kubernetes.md). The images you deploy are covered in [Containers and images](16-containers-and-images.md). Git-driven delivery to clusters is covered in [GitOps](14-gitops.md).

## The shape of a working cluster

A bare cluster runs containers. It does not yet run a product. A June 2026 commenter who moved a 30-engineer startup onto Kubernetes listed what came next. A managed cluster still needed an ingress controller, cert-manager and external DNS before the first service was reachable. Each controller needed its own upgrades. They would not choose Kubernetes again. [HN on what a managed cluster still needs](https://news.ycombinator.com/item?id=48548137)

Plan the add-ons as part of the platform from day one. A minimal production set looks like this:

| Concern | Typical component | Owner question to answer |
|---|---|---|
| Traffic entry | A Gateway API implementation or an ingress controller | Who upgrades the controller and tracks its CVEs? |
| TLS certificates | cert-manager or the cloud's certificate service | What alerts fire before a certificate expires? |
| DNS records | external-dns or manual records | Can a bad manifest delete a production DNS record? |
| Secrets | External secrets operator or sealed secrets | See [Configuration and secrets](15-configuration-and-secrets.md) |
| Metrics and logs | Prometheus or a hosted agent, a log shipper | See [Observability](21-observability-logs-metrics-traces.md) |
| Autoscaling | Horizontal Pod Autoscaler, a node autoscaler | What is the maximum node count and who pays for it? |
| Policy | Pod Security admission, an admission policy engine | Which rules block a deploy and which only warn? |

Every row is software with its own release cadence. Count the rows before you promise a small team that Kubernetes will save time.

## Requests and limits

Requests and limits are the most misunderstood fields in a pod spec. They do different jobs.

- **Requests** tell the scheduler how much CPU and memory to reserve on a node. The scheduler places a pod only where the requests fit. On cgroup v2 nodes, CPU requests also set the relative CPU weight the kernel gives the container under contention.
- **Limits** are enforced at run time. A memory limit is a hard ceiling. Crossing it gets the container killed with `OOMKilled`. A CPU limit is a quota per scheduling period. A container that uses its quota early in the period sleeps until the next period starts. That sleep is CPU throttling.

The combination sets the pod's quality of service class. Requests equal to limits for every container give the `Guaranteed` class. The kubelet evicts `Guaranteed` pods last under node memory pressure. Requests lower than limits give `Burstable`. No requests at all give `BestEffort`. A 2024 commenter stressed that skipping limits for a critical process changes its eviction ranking and its OOM score. [HN on QoS classes](https://news.ycombinator.com/item?id=40856762)

### Memory: set the limit equal to the request

Memory cannot be reclaimed from a process the way CPU time can. A pod that uses more memory than it requested can push the node into pressure. Then the kubelet evicts something else. A May 2026 commenter gave the rule most practitioners land on. Set a memory limit equal to the memory request. [HN on memory limits equal to requests](https://news.ycombinator.com/item?id=48233698)

Size the request from measurement. A 2025 commenter described the usual reality. Teams copy requests and limits from a template. They raise the memory limit after each `OOMKilled` until the kills stop. Nobody revisits overprovisioned values. [HN on copied resource values](https://news.ycombinator.com/item?id=42667198) Another commenter warned against reading every gap between request and usage as waste. Requests are placement hints. Limits are enforcement. Neither should be tuned to average usage. [HN on what requests and limits are for](https://news.ycombinator.com/item?id=46257467)

Runtimes need to know their memory ceiling. A November 2026 commenter listed JVM defaults that surprise teams on Kubernetes. The default heap is a fraction of container memory. That fraction changes with container size. They found that small containers with many replicas did worse than fewer larger ones, even with the same total CPU and memory. [HN on JVM tuning on Kubernetes](https://news.ycombinator.com/item?id=50579926) Set the heap explicitly with `-XX:MaxRAMPercentage` or a fixed `-Xmx`. Leave headroom for off-heap memory, threads and native buffers.

### CPU: the limits debate

CPU limits are the longest-running argument in Kubernetes operations. The two camps both have real evidence.

The no-limits camp says throttling hurts more than it protects. A pod with a 1-core limit can be throttled while the node has idle cores. Short bursts of work hit the quota and stall. Tail latency suffers. A 2024 commenter put the trade plainly. Requests alone let an application burst when CPU is free. The kernel still enforces fair shares when CPU is saturated. Throttling under limits can wreck p95 latency on a box with spare CPU. [HN on CPU requests without limits](https://news.ycombinator.com/item?id=41693746)

The limits camp says noisy neighbors are real. The same 2024 commenter noted the other side. Without limits, one process can take every spare core. A latency-sensitive app that requested 2 cores then sees uneven CPU share. They suggested CPU pinning through the kubelet's static CPU manager for such apps. Pinning requires the `Guaranteed` class. Another 2024 commenter argued that bin packing only works safely when users state limits. Without them, contention or a larger bill follows. [HN on limits and bin packing](https://news.ycombinator.com/item?id=40857130)

Runtimes add a twist. Go 1.25 and later set `GOMAXPROCS` from the cgroup CPU limit on Linux. The Go 1.25 release notes state that the runtime ignores CPU requests. A Go service with no CPU limit sees every core on the node. It may start more parallel work than its request covers. A JVM with a 1-core limit still starts parallel GC and pool threads. Those threads burn the quota fast. Set the runtime's parallelism explicitly when you drop CPU limits. Set it to match the limit when you keep them.

The handbook's recommendation, with conditions:

| Situation | CPU request | CPU limit | Why |
|---|---|---|---|
| Typical web service on a team-owned cluster | Measured p95 usage | None | Bursts use idle CPU. Requests still guarantee a share. |
| Multi-tenant cluster with untrusted or unknown workloads | Measured | Set, generous | Protects tenants from each other. Accept some throttling. |
| Latency-critical service such as a cache or matching engine | Whole cores | Equal to request | `Guaranteed` QoS. Use the static CPU manager for pinned cores. |
| Batch jobs | Low | None or high | Let batch soak up idle CPU. Use a lower PriorityClass so serving pods win. |
| Chargeback by team | Measured | Optional | Bill on requests. Limits are not needed for showback. |

Whatever you pick, measure throttling. The cAdvisor metrics `container_cpu_cfs_throttled_periods_total` and `container_cpu_cfs_periods_total` give the throttled fraction. A service that is throttled in more than a few percent of periods while its node has idle CPU is a candidate for a higher limit or none.

Resizing used to mean a pod restart. In-place resize of container CPU and memory is stable since Kubernetes 1.35, according to the Kubernetes docs.

### Debugging walkthrough: p99 latency doubled after a move to Kubernetes

A team moves a Node.js API from VMs to Kubernetes. Average latency is fine. p99 doubled. CPU usage graphs show 40 percent of the limit. A 2024 thread had a similar case. A site went from 3 seconds to 12 seconds per page after a move to Kubernetes. The reply blamed the CPU limit before the network. [HN on a slow site after a Kubernetes move](https://news.ycombinator.com/item?id=39168858)

1. **Check throttling, not usage.** Query the throttled fraction for the container. A value of 30 percent means the process sleeps in almost a third of periods.
2. **Look at bursts.** Garbage collection, TLS handshakes and JSON serialization of large responses come in bursts. A 500 millicore limit gives 50 ms of CPU time per 100 ms period. A 60 ms burst always stalls.
3. **Check runtime parallelism.** Node's libuv thread pool and the V8 garbage collector use extra threads. Each thread draws from the same quota.
4. **Fix one variable.** Remove the CPU limit in staging. Or raise the limit to two cores. Rerun the load test. Compare p99 and the throttled fraction.
5. **Write the result into the service template.**

## Upgrades and the release cadence

Kubernetes ships a minor release roughly three times a year. As of the snapshot in December 2026, kubernetes.io lists 1.37 as the latest minor release. The project maintains the three most recent minors: 1.37, 1.36 and 1.35. Each minor gets about one year of patch support. The [releases page](https://kubernetes.io/releases/) has the current dates. Managed providers publish their own support windows. Check those too.

The version skew policy sets the order of an upgrade. Upgrade the control plane one minor version at a time. The kubelet may lag the API server by up to three minor versions. That gap lets you upgrade nodes less often than the control plane. It does not let you skip control plane minors.

Practitioners differ on how painful this is. A June 2026 commenter upgraded every quarter. They checked manifests against the new version with an AI assistant. They upgraded staging and then production a week later. They described it as minutes of work per quarter. [HN on a quarterly upgrade routine](https://news.ycombinator.com/item?id=48548542) A December 2025 commenter saw major upgrades on any flavor of Kubernetes as a science experiment. Teams then freeze on their first version and hope. [HN on upgrade pain](https://news.ycombinator.com/item?id=46150237) A reply in the same thread disagreed about where the churn comes from. The core API changes slowly. The add-ons are where teams get stuck. [HN on add-ons as the churn source](https://news.ycombinator.com/item?id=45924354)

The difference between the quarterly-upgrade team and the frozen team is usually the add-on count and the test path. An upgrade runbook that works:

1. **Read the deprecation and removal notes** for the target minor. Run a deprecated API scanner such as pluto or kubent against your manifests and live cluster.
2. **Upgrade the add-ons first** to versions that support both the current and target minor.
3. **Upgrade a non-production cluster** built from the same IaC.
4. **Check PodDisruptionBudgets.** A PDB with `maxUnavailable: 0` blocks node drains forever. A single-replica deployment with a PDB does the same.
5. **Upgrade the control plane** one minor. Watch API server error rates and admission webhook latency. A webhook that times out can block every deploy.
6. **Roll the nodes** in small batches or by replacing node groups.
7. **Schedule the next upgrade now.** Teams fall behind when upgrades are events rather than routine.

A 2025 commenter weighed Canonical's 12-year Kubernetes LTS offer. They understood the demand. They still argued that teams should invest in a regular upgrade process instead. [HN on long-term support versus regular upgrades](https://news.ycombinator.com/item?id=43014301)

## Helm versus Kustomize

Both tools produce Kubernetes manifests. They take opposite approaches.

**Helm** is a template engine plus a package manager. A chart has Go templates and a `values.yaml`. Helm tracks releases in the cluster. It supports install hooks and rollback to a previous release. Helm 4 is current. As of the snapshot, the Helm docs list version 4.3.1 alongside a maintained 3.22 line. The Helm 4 overview lists Wasm-based plugins, kstatus-based waiting, install by OCI digest and server-side apply for new releases. Releases created by Helm 3 keep client-side apply after an upgrade to Helm 4 unless you pass `--server-side`.

**Kustomize** patches plain YAML. A base holds real manifests. Overlays per environment change replicas, images and resources. No template language exists. `kubectl apply -k` runs Kustomize without a separate install.

The 2025 Helm 4 release thread was mostly complaints. One commenter named the core problem. A chart consumer can only change what the chart author exposed as a value. Public charts therefore grow huge values files to cover every case. [HN on chart customization limits](https://news.ycombinator.com/item?id=45903212) Another planned to leave DevOps work over Helm. Their reasons were forking charts to add one override and debugging half-finished upgrades. [HN on Helm fatigue](https://news.ycombinator.com/item?id=45913757) A third commenter defended in-house charts. Their charts were plain templates with a few parameters. They worked well. [HN on simple in-house charts](https://news.ycombinator.com/item?id=45903060) A fourth summarized the split. Helm earns its place as a package manager with hooks. Teams that only need per-environment differences are better served by Kustomize or jsonnet. [HN on Helm as a package manager](https://news.ycombinator.com/item?id=45913363)

A practical split that many teams reach:

- Use Helm to **consume** third-party software that ships as a chart. Pin the chart version and keep your values file short.
- Use Kustomize or a small chart to **deploy your own services**.
- Render everything in CI with `helm template` or `kubectl kustomize`. Review the rendered diff, not the template diff. [GitOps](14-gitops.md) covers rendered-manifest repositories.

### Worked example: a small chart and a Kustomize overlay

A chart for your own service should stay boring. The deployment template below references the image by digest. It keeps the resource block in values. It sets a safe rolling update.

```yaml
# templates/deployment.yaml (excerpt)
spec:
  replicas: {{ .Values.replicas }}
  strategy:
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      securityContext:
        runAsNonRoot: true
      containers:
        - name: app
          image: "{{ .Values.image.repository }}@{{ .Values.image.digest }}"
          readinessProbe:
            httpGet: { path: /healthz/ready, port: http }
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

```yaml
# values.yaml
image:
  repository: registry.example.com/orders-api
  digest: sha256:0000000000000000000000000000000000000000000000000000000000000000
replicas: 3
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    memory: 256Mi   # no CPU limit: see the requests and limits section
```

Lint and render the chart in CI before any deploy:

```bash
helm lint charts/orders-api
helm template orders charts/orders-api -f env/production.yaml > rendered/production.yaml
```

The same service with Kustomize keeps a plain base and a thin overlay:

```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: orders-prod
resources:
  - ../../base
images:
  - name: registry.example.com/orders-api
    digest: sha256:1111111111111111111111111111111111111111111111111111111111111111
patches:
  - target:
      kind: Deployment
      name: orders
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 6
```

The `images` field replaces the tag-substitution script that many teams write. An April 2026 commenter joked that every Kubernetes setup still ends up with a small `deploy.sh` that rewrites the image tag with sed. [HN on the deploy.sh that never dies](https://news.ycombinator.com/item?id=47912164) Let CI set the digest with `kustomize edit set image` and commit it. The commit becomes your deploy record.

## Operators

An operator is a controller plus custom resources. It encodes the operational knowledge for one piece of software. Databases are the common case. A 2024 commenter put the value well. Most of the pain of databases on Kubernetes is day-two work: backups, failover, scaling, upgrades. Operators move that knowledge into code. [HN on day-two operations in operators](https://news.ycombinator.com/item?id=41414531)

CloudNativePG gets strong reviews. A June 2026 commenter called it a monster in the good sense. They ran a startup's Postgres on k3s with it. [HN on CloudNativePG in a small cluster](https://news.ycombinator.com/item?id=48548673) The failure modes are worth knowing before you rely on it. A December 2025 commenter had a primary disk fail. CloudNativePG promoted a replica. Several queries still failed during the switch. They concluded a connection pooler and retry-safe transactions were still needed. [HN on a CloudNativePG failover](https://news.ycombinator.com/item?id=46345373) A May 2026 commenter warned about WAL archiving. Without careful limits the WAL volume fills and the database stops. [HN on WAL volumes filling](https://news.ycombinator.com/item?id=47987464)

Decision tests before you adopt an operator:

- Who maintains the operator? How fast do they ship fixes?
- Does the operator's upgrade path support your Kubernetes upgrade cadence?
- Can you restore a backup to a fresh cluster without the operator running? Test this. [Disaster recovery and backups](27-disaster-recovery-and-backups.md) explains why.
- What happens to running instances if the operator pod crashes? Most operators leave workloads running. Verify yours.
- Would a managed database cost less than the engineering time to run the operator well?

Operators make sense when you must run the software in-cluster. Common reasons are data residency, on-premises hardware or cost at large scale. They make less sense when a managed service in the same cloud is available and affordable.

## Ingress, the Gateway API and the ingress-nginx retirement

The Ingress API routes HTTP traffic into a cluster. Each controller extends it with its own annotations. The Kubernetes docs describe the Ingress API as frozen. New features go into the Gateway API. The Gateway API splits roles. Platform teams own `Gateway` resources. Application teams own `HTTPRoute` resources.

The community ingress-nginx controller was the default choice for years. In November 2025 SIG Network and the Security Response Committee announced its retirement. Best-effort maintenance ran until March 2026. After that the project gets no releases, bug fixes or security patches. Existing installs keep working. The [retirement post](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) recommends migrating to the Gateway API or another Ingress controller.

The security history explains the urgency. In 2025 a research team reported a chain of ingress-nginx vulnerabilities. A commenter pointed at the timeline in which several proposed fixes were bypassed within days. [HN on the 2025 ingress-nginx fix bypasses](https://news.ycombinator.com/item?id=43468622) In March 2026 another CVE allowed configuration injection through the rewrite-target annotation. The default install could read every Secret in the cluster. [HN on CVE-2026-3288](https://news.ycombinator.com/item?id=47331791) In November 2026 a commenter noted that teams still on ingress-nginx would not get patches for a new nginx remote code execution bug. [HN on unpatched ingress-nginx in late 2026](https://news.ycombinator.com/item?id=50549563)

Practitioners split on the migration path. One November 2025 commenter found the Gateway API a big improvement without much more complexity. NGINX and HAProxy both ship Gateway controllers. [HN on moving to the Gateway API](https://news.ycombinator.com/item?id=45924450) Another pointed out that Gateway API had been generally available for only two years. At the time some managed platforms still recommended Ingress. [HN on Gateway API maturity](https://news.ycombinator.com/item?id=45924468)

A migration plan:

1. **Inventory annotations.** List every `nginx.ingress.kubernetes.io/*` annotation in use. Rewrites, auth snippets and custom config snippets are the hard ones.
2. **Choose a target.** The Gateway API with a maintained implementation is the long-term path. Another Ingress controller is a faster bridge if many annotations have no Gateway equivalent.
3. **Convert.** The Kubernetes project's ingress2gateway tool has reached 1.0. It converts many Ingress resources. Review its output by hand.
4. **Run both in parallel.** Point a test hostname at the new path. Compare responses, headers and latency.
5. **Cut over DNS per hostname.** Keep the old controller until traffic drains. Then remove it.

A minimal `HTTPRoute` for the service above:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: orders
  namespace: orders-prod
spec:
  parentRefs:
    - name: public-gw
      namespace: gateway-system
  hostnames:
    - "orders.example.com"
  rules:
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - name: orders
          port: 80
```

## Managed versus self-run

Running the control plane yourself is a different job from running workloads on a managed one. A 2025 commenter drew the line sharply. Managed Kubernetes on a hyperscaler is easy mode. Bare metal means micromanaging extra layers to reach the same baseline. [HN on managed as easy mode](https://news.ycombinator.com/item?id=44293440) A 2024 commenter told a small team the same thing. Do not build a cluster from scratch below datacenter scale. Use the provider's managed offering. [HN on using managed clusters](https://news.ycombinator.com/item?id=42252872)

Self-run clusters fail in ways managed ones rarely do. A 2024 commenter described a self-managed cluster crash that took three days to rebuild. Expiring certificates were their worst memory. They kept CI, the secret store and DNS outside the cluster to avoid a chicken-and-egg loop. [HN on a self-managed cluster crash](https://news.ycombinator.com/item?id=39281408) Self-running can still work at scale for a small team. A November 2025 commenter ran about 1,000 nodes across six clusters mostly alone. [HN on one person running 1,000 nodes](https://news.ycombinator.com/item?id=45925155)

| Factor | Managed control plane | Self-run |
|---|---|---|
| Control plane availability and etcd backups | Provider | You |
| Upgrade mechanics | One API call or console action | Your tooling, often per node |
| Upgrade timing | Provider deadlines push you | You choose, until patches stop |
| Cost | Control plane fee plus nodes | Nodes plus engineer time |
| Fits | Cloud workloads, small platform teams | On-premises hardware, air-gapped sites, very large fleets |

The handbook's recommendation: start managed whenever you run in a public cloud. Self-run only when hardware location, regulation or fleet size forces it. Then budget an engineer who owns the cluster lifecycle. Keep the things you need to rebuild a cluster outside of it.

## Where practitioners disagree

**CPU limits.** Drop them for team-owned services when you trust the workloads. The same applies when latency matters more than strict isolation and you watch node saturation. Keep them on shared multi-tenant clusters. Keep them where a runaway pod could starve others. Keep them where you need `Guaranteed` QoS for pinned cores.

**Helm versus Kustomize for your own services.** Helm fits when you publish software for others to install. It also fits when you need install hooks or many near-identical services from one chart. Kustomize fits when a few environments differ in a few fields. It also suits teams who want reviewers to read plain YAML.

**Fast upgrades versus long support.** Quarterly upgrades fit teams with few add-ons, a production-like staging cluster and automated tests. Extended support fits regulated environments with long change windows. It also fits clusters that run vendor software certified on one version. Extended support buys time. It does not remove the eventual jump.

**Databases in the cluster.** In-cluster operators fit on-premises platforms and teams with database expertise. They also fit large fleets where managed database pricing dominates. Managed databases fit most cloud teams. Their cost is lower than the engineer time to match their backup and failover track record.

## Checklist

- [ ] Every container has CPU and memory requests based on measurement.
- [ ] Memory limits equal memory requests unless you have a documented reason.
- [ ] The CPU limit policy is written down per workload class. Throttling is graphed and alerted.
- [ ] Runtime parallelism such as GOMAXPROCS or JVM GC threads matches the CPU policy.
- [ ] The cluster runs a supported minor version. The next upgrade date is on the calendar.
- [ ] A deprecated API scan runs in CI against rendered manifests.
- [ ] PodDisruptionBudgets allow at least one pod to be evicted.
- [ ] Third-party charts are pinned by version. Rendered manifests are reviewed in pull requests.
- [ ] Images are referenced by digest in manifests.
- [ ] Each operator has a tested restore path that does not depend on the operator.
- [ ] No cluster still runs the retired ingress-nginx controller. A Gateway API migration has an owner.
- [ ] CI, the secret store and DNS needed to rebuild the cluster live outside it.
