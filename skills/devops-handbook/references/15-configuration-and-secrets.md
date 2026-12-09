# Configuration and secrets

[Back to the guide](index.md)

This chapter covers how a service gets its settings and its credentials. It separates configuration from secrets and traces how environment variables leak. It compares secret stores, SOPS and the External Secrets Operator. It ends with a rotation runbook and a section on dynamic configuration. Most credential leaks in the HN record from 2024 to 2026 were not clever attacks. They were long-lived secrets that sat in the wrong place for years. For pipeline credentials see [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md). For secrets in a GitOps repository see [GitOps](14-gitops.md). For runtime flags see [Feature flags](09-feature-flags.md).

## Configuration and secrets are different things

Configuration is any value that changes between deploys of the same build. Examples are a port, a log level and a timeout. A secret is a value that grants access. Examples are a database password, an API key and a signing key. The two travel through the same channels. They should not get the same treatment.

The difference shows up in four questions:

| Question | Configuration | Secret |
|---|---|---|
| Who may read it? | Anyone who can read the code | Only the workload that uses it, plus a few operators |
| Can it sit in git in plain text? | Yes | Never |
| What happens if it leaks? | Nothing, or an attacker learns your topology | An attacker acts as your service |
| What does a change need? | A review and a deploy or a reload | A rotation with an overlap window and a revocation |

The handbook's recommendation: keep configuration in the repository and review it like code. Keep secrets out of the repository. Configuration holds only a reference to each secret, such as `prod/orders/db`. The value lives in a secret store. You can then diff configuration freely. Every secret gets one owner and one audit trail.

A 2024 thread on the Twelve-Factor config rule shows the boundary. One commenter argued that the platform should resolve values and hand the app plain environment variables or files. The app should never call a configuration SDK. The article's author replied that dynamic behavior on top of environment variables grows into a custom configuration system. The two positions fit different values. Static settings fit the first model. Values that change per request or per tenant fit the second. [HN on injecting config from the platform](https://news.ycombinator.com/item?id=41294090) · [HN on dynamic config outgrowing env vars](https://news.ycombinator.com/item?id=41294833)

## Environment variables and their leak paths

Environment variables are the default way to hand a value to a process. The Twelve-Factor App made them the standard for configuration. The HN debate is about secrets in the environment, not configuration.

A `.env` file and an environment variable are two different things. A 2024 commenter called the application-parsed `.env` file one of the worst ideas in modern development. A shell entrypoint can fetch values at start and export them. The deployment system sets values for each environment anyway. An app that also reads a `.env` file now has two sources of configuration. Another 2024 commenter made the same split. Most complaints about environment variables are really complaints about plain-text files on disk. [HN on .env versus the environment](https://news.ycombinator.com/item?id=41769138) · [HN on .env files not being env vars](https://news.ycombinator.com/item?id=41769302)

The environment still leaks in many ways. The HN record lists these paths:

- **Same-user processes.** On Linux any process of the same user can read another process's environment. On a developer laptop that includes editor plugins and coding agents. An October 2025 commenter called unsandboxed LLM agents an exfiltration dream for this reason. A February 2026 commenter noted the weak point of wrapper tools. They fetch secrets from a store and then inject them into the environment. The values end up readable in `/proc` anyway. [HN on env vars and same-user processes](https://news.ycombinator.com/item?id=45570736) · [HN on wrappers that still use the environment](https://news.ycombinator.com/item?id=47193070)
- **Child processes.** Every subprocess inherits the full environment by default. A shell-out to an image converter gets your database password.
- **Logs and error reports.** An August 2026 commenter gave the example of an error logging library that attaches the whole process environment to every event. A 2024 commenter listed `phpinfo` pages, Sentry events and JVM dumps as common leak paths. [HN on logging libraries dumping the environment](https://news.ycombinator.com/item?id=49481247) · [HN on env vars in crash dumps](https://news.ycombinator.com/item?id=40792016)
- **Image build history.** A September 2026 report described an automated pentest that found a GitHub token with admin rights in Docker build history. A reply noted that build arguments land in image metadata. Build secrets avoid that. [HN on a token found in Docker build history](https://news.ycombinator.com/item?id=49717393) · [HN on build secrets versus build arguments](https://news.ycombinator.com/item?id=49716931)
- **Reads short of code execution.** An August 2026 commenter noted that many exploits read a server's environment without full code execution. Most services use their secrets once at startup. The secrets still sit there for every later request. [HN on the environment as an exploit target](https://news.ycombinator.com/item?id=49482470)
- **Coding agents.** A May 2026 commenter warned that an agent will read a `.env` file to check a setting and send it to the model provider. That commenter urged teams to rotate any secret stored on disk or in logs. [HN on agents reading .env files](https://news.ycombinator.com/item?id=48193806)

Not everyone agrees that these paths make the environment a bad channel. The disagreement section below gives the conditions for each side.

## Secret zero and workload identity

Every secret store needs a credential to open it. This is the "secret zero" problem. A 2024 commenter mocked advice that keeps secrets out of the environment but puts the vault token there. [HN on the vault token problem](https://news.ycombinator.com/item?id=41769302)

Workload identity removes secret zero in most cloud setups. The platform vouches for the workload. AWS uses IAM roles for instances and pods. Google Cloud and Azure have equivalents. Kubernetes issues service account tokens with an audience and an expiry. The store trusts the platform's signed statement instead of a shared password. An August 2026 commenter pointed to this pattern as the real fix. A vault plus a workload identity keeps the secret out of a plain-text trace. [HN on vault plus workload identity](https://news.ycombinator.com/item?id=49481369)

An April 2026 commenter described the GKE version. Use Workload Identity Federation with tight IAM on Secret Manager. Load each secret lazily and retry on a permission error to pick up rotated values. For apps you cannot change, encrypt etcd and use Kubernetes Secrets. [HN on workload identity in GKE](https://news.ycombinator.com/item?id=47908920)

## Choosing a secret store

Every option below stores secrets encrypted with access control and an audit log. They differ in who runs them and what they can generate.

| Store | Good fit | Watch for |
|---|---|---|
| Cloud secret manager (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault) | One cloud, workload identity available, small platform team | Per-secret pricing, a different API per cloud |
| HashiCorp Vault | Dynamic credentials, PKI, many clouds, a team that will run it | BSL license, enterprise features behind a paid tier |
| OpenBao | Vault features under an open source license, self-hosted | Smaller contributor base, divergence from Vault over time |
| SOPS files in git | Small teams, GitOps, few secrets, no server to run | Key offboarding, no per-secret access log |
| Password manager CLI (1Password and similar) | Developer machines and small teams | Broad CLI access to unrelated vaults |

An October 2025 operations engineer warned about application-side integration. An app that calls a specific vault API is locked to that vault. Vault uptime becomes a hard dependency for every restart. The alternatives cost something too. Templating secrets into config files is error-prone. File mounts in containers are easy to get wrong. [HN on vault lock-in](https://news.ycombinator.com/item?id=45571370)

The handbook's recommendation: keep the application ignorant of the store. Have the platform deliver secrets as files under a fixed path such as `/run/secrets/<name>`. A sidecar, a CSI driver, the External Secrets Operator or systemd credentials can all deliver files. The application reads a file. You can switch stores without touching application code.

### Vault and OpenBao

HashiCorp moved Vault to the Business Source License in 2023. The Linux Foundation community then forked it as OpenBao. As of the snapshot the latest OpenBao release on GitHub is v2.7.3 from November 2026. [OpenBao releases](https://github.com/openbao/openbao/releases)

A May 2025 thread shows the trade-off. One commenter worried that OpenBao leaned heavily on one developer. Another gave conditions for the choice. Pay for Vault if you want vendor support. Otherwise either works with the same maintenance load. Avoid OpenBao-only features if you want the option to switch back. A December 2024 commenter praised OpenBao features that Vault lacked, such as transactions and paginated lists. [HN on OpenBao contributor concentration](https://news.ycombinator.com/item?id=44133909) · [HN on choosing Vault or OpenBao](https://news.ycombinator.com/item?id=44135441) · [HN on OpenBao transactions](https://news.ycombinator.com/item?id=42298991)

Security fixes do not always flow between a project and its fork. In August 2025 researchers disclosed a batch of Vault vulnerabilities without telling OpenBao. An OpenBao maintainer mapped the advisories by hand and found eight that applied. If you run a fork, watch both projects' advisories. [HN on Vault advisories and OpenBao](https://news.ycombinator.com/item?id=44825676)

### Encrypted files with SOPS

SOPS encrypts the values in a YAML, JSON, ENV or INI file and leaves the keys readable. The file can live in git. Diffs show which key changed. SOPS supports age, PGP and the cloud KMS services. It is a CNCF Sandbox project. As of the snapshot its latest release is v3.13.3. [SOPS on GitHub](https://github.com/getsops/sops)

A `.sops.yaml` file at the repository root picks keys by path:

```yaml
creation_rules:
  - path_regex: secrets/production/.*\.yaml$
    encrypted_regex: ^(data|stringData)$
    kms: arn:aws:kms:eu-west-1:111122223333:key/00000000-0000-0000-0000-000000000000
    age: age1exampleexampleexampleexampleexampleexampleexampleexample0
  - path_regex: secrets/dev/.*\.yaml$
    age: >-
      age1exampleexampleexampleexampleexampleexampleexampleexample0,
      age1examplesecondkeyexamplesecondkeyexamplesecondkeyexample00
```

Production files use a KMS key. Access then follows cloud IAM and shows up in the cloud audit log. The age key is a break-glass recipient kept offline. Developers decrypt only the dev files. `sops exec-env` runs a command with the decrypted values in its environment. A September 2026 commenter uses that workflow to keep plain `.env` files off disk. A January 2026 commenter warned that it is not foolproof. An editor crash can leave a decrypted temporary file behind. [HN on sops exec-env for local work](https://news.ycombinator.com/item?id=49757541) · [HN on the limits of sops exec-env](https://news.ycombinator.com/item?id=46674263)

Encrypted files in git have a structural weakness. Removing a person's key does not stop them decrypting old commits. A 2024 commenter explained the effect with git-crypt. Every revocation forces a rotation of every secret. A December 2025 commenter added two more problems for in-repo vaults. History shows only that the blob changed. One forgotten encryption step forces a full rotation. A third commenter put it bluntly in 2024. Do not store secrets in git at all. [HN on git-crypt offboarding](https://news.ycombinator.com/item?id=42252243) · [HN on in-repo vault problems](https://news.ycombinator.com/item?id=46192656) · [HN against secrets in git](https://news.ycombinator.com/item?id=41755582)

A February 2026 commenter offered a middle path tied to the threat model. List what you fear first. Plain text on disk, no access control, no rotation and no audit trail are separate problems. SOPS with age fixes plain text on disk. Reading from a secret manager in code fixes more of the list. [HN on matching the tool to the threat model](https://news.ycombinator.com/item?id=47137514)

The handbook's recommendation: SOPS fits when the team is small and every reader is trusted with every secret. It also fits when the KMS key gives you IAM-based access control. Move to a store once you need per-secret access, per-read audit or dynamic credentials.

### External Secrets Operator

The External Secrets Operator (ESO) syncs values from an external store into Kubernetes Secrets. It reached v1.0 in November 2025 with a promise of stable semantic versioning. As of the snapshot the latest release is v2.15.0. [HN on ESO 1.0](https://news.ycombinator.com/item?id=45845574) · [ESO releases](https://github.com/external-secrets/external-secrets/releases)

An `ExternalSecret` names the remote key. The Deployment mounts the resulting Secret as a file:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: orders-db
  namespace: orders
spec:
  refreshInterval: 15m
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager
  target:
    name: orders-db
  data:
    - secretKey: password
      remoteRef:
        key: prod/orders/db
        property: password
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
  namespace: orders
spec:
  selector:
    matchLabels: {app: orders}
  template:
    metadata:
      labels: {app: orders}
    spec:
      containers:
        - name: app
          image: registry.example.com/orders@sha256:0000000000000000000000000000000000000000000000000000000000000000
          volumeMounts:
            - name: db
              mountPath: /run/secrets/db
              readOnly: true
      volumes:
        - name: db
          secret:
            secretName: orders-db
```

Two details matter. The operator authenticates to the store through workload identity. Kubernetes updates mounted Secret files in place unless the mount uses `subPath`. Environment variables from a Secret change only on restart. A homelab commenter in October 2025 chose ESO with 1Password over SOPS to save effort. [HN on ESO with 1Password](https://news.ycombinator.com/item?id=45508531)

## Dynamic credentials

The best secret expires before an attacker can use it. Vault and OpenBao can create a database user on request and drop it when the lease ends. A 2024 commenter described the goal for service accounts. Nobody should know the password. The store generates a temporary account and deletes it on expiry. [HN on service accounts nobody knows](https://news.ycombinator.com/item?id=41421814)

An April 2026 commenter went further after the Vercel breach. Tie every credential a CI build needs to a lease that ends with the build. Exfiltration then becomes close to useless. The same commenter listed the costs. The store holds powerful secrets that mint other secrets. Dynamic PostgreSQL users took years to get right. Many applications handle short-lived certificates badly. [HN on per-build leases and their costs](https://news.ycombinator.com/item?id=47856333)

Use dynamic credentials where the client library reconnects cleanly. Start with CI jobs and batch jobs. Move long-running services later after you test reconnect behavior.

## Rotation

Storage is the easy part. Rotation is where teams fail. An October 2026 commenter found a five-year-old `.env` file in a contractor's public repository. The production database credentials in it still worked. A 2023 commenter inherited secrets in git that a previous team had later encrypted with SOPS. Nobody rotated the values. Old commits still held every secret. [HN on a five-year-old credential that still worked](https://news.ycombinator.com/item?id=50299110) · [HN on rotating secrets found in git history](https://news.ycombinator.com/item?id=34445153)

The same 2023 commenter named the core difficulty. Many systems accept only one key at a time. Rotation then needs careful coordination with a blue/green deploy. A July 2025 commenter added a second point. A secret store cannot revoke anything. Revocation belongs to the system that issued the credential. [HN on revocation living in the issuing system](https://news.ycombinator.com/item?id=44640999)

### Design for two keys

Make every consumer accept two credentials at once. The example below verifies webhook signatures with the current key or the previous key. It reads both from mounted files and rereads them when they change. Rotation needs no restart.

```python
import hashlib
import hmac
import os


class KeyRing:
    def __init__(self, current_path, previous_path):
        self.paths = (current_path, previous_path)
        self._stamp = None
        self._keys = []

    def keys(self):
        stamp = tuple(os.stat(p).st_mtime_ns if os.path.exists(p) else 0 for p in self.paths)
        if stamp != self._stamp:
            self._keys = [open(p, "rb").read().strip() for p in self.paths if os.path.exists(p)]
            self._stamp = stamp
        return self._keys

    def sign(self, body):
        return hmac.new(self.keys()[0], body, hashlib.sha256).hexdigest()

    def verify(self, body, signature):
        for i, key in enumerate(self.keys()):
            if hmac.compare_digest(hmac.new(key, body, hashlib.sha256).hexdigest(), signature):
                return "current" if i == 0 else "previous"
        return None
```

The `verify` result names the key that matched. Emit it as a metric to see when traffic stops using the previous key. Databases follow the same pattern with two users.

### Worked runbook: rotating a database password

This runbook rotates the `orders` service's PostgreSQL password with no downtime. The service reads `/run/secrets/db/password`. ESO refreshes the file from the secret store.

1. **Prepare.** Confirm the service rereads the file and reconnects on authentication failure. Find every consumer through the store's audit log, a code search, CI variables and old cron hosts. The consumer you forget is the one that breaks.
2. **Create the second credential.** Create `orders_app_b` with the same grants as `orders_app_a`. Do not touch the old user.
3. **Publish the new value.** Write the new user and password to the store. Wait one refresh interval. Check that the mounted file changed in one pod.
4. **Roll consumers.** Restart or reload the service gradually. Watch connection errors and the per-user connection count in `pg_stat_activity`. Traffic should move from `orders_app_a` to `orders_app_b`.
5. **Wait for the stragglers.** Keep the old user for a fixed window such as 24 hours. Alert on any login by `orders_app_a`. A login in the window reveals a consumer you missed in step 1.
6. **Revoke.** Disable `orders_app_a` with `ALTER ROLE ... NOLOGIN`. Watch for errors for one more day. Drop the role after that.
7. **Record.** Note the date, the consumers found and the time taken. A rotation you rehearse quarterly is one you can do in an hour during an incident.

Rollback is simple until step 6. Point the store back at the old user. After step 6 re-enable login on the old role.

### Rotation after a leak

A leak changes the order. Revoke first and accept the outage. The 2025 and 2026 npm worms added one exception. A May 2026 commenter on the TanStack compromise warned that the payload installed a watcher on the infected machine. The watcher polled GitHub with the stolen token. Revocation triggered a command that wiped the home directory. An August 2026 analysis of the Keyv compromise gave the same advice. Remove the token monitor first. Rotate after that. [HN on a dead-man switch tied to token revocation](https://news.ycombinator.com/item?id=48101454) · [HN on removing persistence before rotating](https://news.ycombinator.com/item?id=49171909)

The handbook's recommendation for a leaked credential on a developer machine: isolate the machine from the network. Image it for forensics. Rotate from a different clean machine. Treat every credential the machine could reach as exposed. That includes cloud CLIs, package registry tokens, SSH keys and the browser session store. [Tabletop exercises](33-tabletop-exercises.md) walks through a credential leak in CI.

## Dynamic configuration

Some configuration must change without a deploy. Examples are rate limits, timeouts and kill switches. A May 2026 commenter drew the line between feature flags and dynamic configuration. A temporary feature flag gates whether code runs. A dynamic config tunes values at runtime and lives much longer. Flags are usually built on top of a dynamic config system. [HN on flags versus dynamic config](https://news.ycombinator.com/item?id=48296342)

Dynamic configuration skips the safety net of the deploy pipeline. A February 2025 commenter called config changes a notorious cause of incidents. Unit tests rarely cover them. Flag changes should also be atomic. Two backend nodes should not serve different values during a rollout. [HN on config changes causing incidents](https://news.ycombinator.com/item?id=42901415)

Cloudflare's outages in late 2025 show the scale of the risk. On November 18, 2025 a generated configuration file doubled in size and crashed the proxy worldwide. On December 5, 2025 a global configuration change took down part of the network again. A November 2025 commenter accepted that global configuration speeds up attack response. Every global push then needs strong validation and fast rollback. A December 2025 commenter read the timeline. Alerts fired two minutes after full propagation. The revert came 21 minutes later. [HN on validating global config pushes](https://news.ycombinator.com/item?id=45974333) · [HN on the December 5 timeline](https://news.ycombinator.com/item?id=46164846) · [Learning from public outages](26-learning-from-public-outages.md)

The handbook's recommendation for a dynamic config system:

- **Validate on write and on read.** Reject a value that fails schema checks at the API. Have the consumer reject a value it cannot parse. The consumer then keeps the last good value instead of crashing.
- **Stage the rollout.** Push to one cell or one percent first. Watch error rates. Then widen. The guidance in [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md) applies to config as much as to code.
- **Version every change.** Store who changed what and when. Make rollback a single action that restores the previous version.
- **Correlate.** Put each config change on the same timeline as deploys and alerts.
- **Keep secrets out.** Many services and people can read a dynamic config store. Store references to secrets there, never the values.

## Where practitioners disagree

**Environment variables for secrets.** One camp says the environment leaks through logs, children and `/proc`. A February 2026 commenter took the other side. Files on disk, command-line arguments and databases are worse or equally exposed. An October 2025 reply added that other processes cannot see a container's environment. Use the environment when the process runs alone in a container and error reporting scrubs it. Use mounted files when the host runs other code as the same user. Developer laptops and shared VMs are the obvious cases. Never pass secrets as build arguments. [HN defending env vars for secrets](https://news.ycombinator.com/item?id=47150718) · [HN on env vars inside containers](https://news.ycombinator.com/item?id=45571334)

**Encrypted secrets in git.** SOPS users value review, diffs and no server to run. Critics point to offboarding and history. SOPS fits a small trusted team with KMS-backed keys. A store fits larger teams or regulated data. [HN on in-repo vault problems](https://news.ycombinator.com/item?id=46192656) · [HN against secrets in git](https://news.ycombinator.com/item?id=41755582)

**Vault or a cloud manager.** Vault and OpenBao give dynamic secrets and one API across clouds. They also add a critical service your team must run. A single-cloud team with workload identity rarely needs them. A multi-cloud team that wants dynamic database users usually does. [HN on vault lock-in](https://news.ycombinator.com/item?id=45571370)

## Failure walkthrough: the secret that came back

A team moves its API keys from a `.env` file into a cloud secret manager. Three months later a scanner flags a live payment key in a public fork of an old internal tool.

The provider's dashboard shows the key is two years old. The team had copied the old values into the store without rotating them. Moving a secret is not rotating it. Every value that ever sat in a file, a chat message or a commit stays exposed until it changes.

Next comes scope. The store's audit log shows only the payments service reads the key. The provider's logs show no calls from unfamiliar addresses. The team rotates with the two-key pattern above and revokes the old key after a day.

The lasting fixes are cheap. Every migration into a store now includes a rotation. A weekly job lists secrets older than their rotation period. Secret scanning runs on every push and on the organization's forks.

## Checklist

- Configuration lives in git. Secrets live in a store. Configuration holds references to secrets only.
- Secrets reach the app as mounted files or through workload identity. No build arguments. No secrets in images.
- Error reporting and logging scrub the environment and known secret fields.
- Workload identity authenticates the app to the store. No static cloud keys in pods or CI.
- Every consumer accepts two credentials during rotation and reports which one matched.
- Every secret has an owner, a rotation period and a last-rotated date.
- Rotation runbooks exist for each credential type. Each one has been rehearsed in the last quarter.
- Migrating a secret into a store includes rotating it.
- Leak response removes persistence first, then rotates from a clean machine.
- Dynamic config changes are validated, staged, versioned and visible on the incident timeline.
