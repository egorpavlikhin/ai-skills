# Containers and images

[Back to the guide](index.md)

A container image is the artifact most teams deploy today. The image holds your code, its runtime and a slice of an operating system. This chapter covers Dockerfile practice with a worked multi-stage build. It then covers base image choice, image size, tags with digests and rootless runtimes. It ends with registries, rate limits and reproducible builds. Build speed and layer caching in CI get their own treatment in [CI speed and build caching](04-ci-speed-and-build-caching.md). Signing and provenance belong to [Supply chain security](28-supply-chain-security.md). Where the image runs next is the subject of [Kubernetes in practice](17-kubernetes-in-practice.md) and [When not to use Kubernetes](18-when-not-to-use-kubernetes.md).

## What a good image looks like

A good production image holds one application and its runtime needs. Toolchains stay in a build stage. The image runs as a non-root user. Deployments reference it by digest. It rebuilds from pinned inputs. It can be debugged without a shell baked in. The last two traits fight convenience. The rest of the chapter shows how to get them anyway.

## A worked multi-stage Dockerfile

The example below builds a small Go HTTP service. The same shape works for Java, .NET, Rust and Node. Only the build commands change. The build stage has the full toolchain. The final stage has the binary, CA certificates and a non-root user. Nothing else.

```dockerfile
# syntax=docker/dockerfile:1

# Pin base images by digest in real use. Renovate or Dependabot can bump them.
ARG BUILD_IMAGE=golang:1-trixie
ARG RUN_IMAGE=gcr.io/distroless/static-debian13:nonroot

FROM ${BUILD_IMAGE} AS deps
WORKDIR /src
# Copy only the dependency manifests first. This layer stays cached
# until go.mod or go.sum changes.
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

FROM deps AS build
COPY . .
ARG VERSION=dev
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath \
      -ldflags "-s -w -X main.version=${VERSION}" \
      -o /out/orders-api ./cmd/orders-api

FROM build AS test
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go test ./...

FROM ${RUN_IMAGE} AS runtime
COPY --link --from=build /out/orders-api /usr/local/bin/orders-api
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/orders-api"]
```

A matching `.dockerignore` keeps the build context small. A small context also keeps secrets out of the image.

```gitignore
.git
**/*.env
**/node_modules
**/bin
**/obj
coverage/
*.pem
```

Build and test with two targets:

```bash
docker buildx build --target test .
docker buildx build --target runtime \
  --build-arg VERSION="$(git rev-parse --short HEAD)" \
  -t registry.example.com/orders-api:"$(git rev-parse --short HEAD)" --push .
```

Dependency manifests are copied before the source. A change to a `.go` file invalidates the layers after the `COPY . .` line. The `go mod download` layer survives. The same rule applies to `package.json` with `npm ci`, `*.csproj` with `dotnet restore` and `requirements.txt` with `pip install`. A 2026 commenter described a five-level version of the same idea. A pinned distribution base sits at the bottom. A company base with debugging tools comes next. A runtime base and a development image follow. The application image sits on top. [HN on layered base images](https://news.ycombinator.com/item?id=47887644)

Cache mounts keep the module cache and the compiler cache out of the image. They persist between builds on the same builder. On ephemeral CI runners they persist only if you export the cache. [CI speed and build caching](04-ci-speed-and-build-caching.md) covers that part.

`COPY --link` makes the final layer independent of the layers below it. A March 2026 commenter explained the payoff. A base image patch from one Alpine point release to the next can be applied without rebuilding the application layer. With a registry cache the builder may only need to write a new manifest. [HN on COPY --link](https://news.ycombinator.com/item?id=47267467)

`-trimpath` and the fixed `-ldflags` remove local paths and debug symbols. Never pass secrets as build arguments. They end up in image history. Use `RUN --mount=type=secret` for a token that a build step needs.

The distroless `nonroot` tag already defines a non-root user. On Debian or Alpine bases, create one with a fixed UID.

## Base image choice

Base images fall into four families. Each one fits a different situation.

| Base family | Typical compressed size | Shell and package manager | libc | Fits when |
|---|---|---|---|---|
| Full distribution (`debian`, `ubuntu`) | Larger | Yes | glibc | You need many system packages or interactive debugging inside the container |
| Slim distribution (`debian:*-slim`, Ubuntu minimal) | About 30 MB | Yes | glibc | Default choice for interpreted languages and anything that loads native libraries |
| Alpine | A few MB | Yes (`apk`) | musl | Static tools, small utilities, teams that already test against musl |
| Distroless and hardened minimal images | 2 MB for a static base | No shell in the default tag | glibc or none | Static binaries and JVM or Node apps where you control the runtime |

The size column draws on an October 2026 comment. That commenter put Debian slim at about 30 MB compressed and the static distroless base at about 2 MiB. Their point was that small images are not unique to Alpine. A reply listed why teams chose Alpine anyway. Some had no layer cache or slow registry links. Some had policies that flagged every package in a full Ubuntu image. [HN on Alpine and slim sizes](https://news.ycombinator.com/item?id=50292785) · [HN on why teams chose Alpine](https://news.ycombinator.com/item?id=50283591)

### Alpine and musl

Alpine uses musl instead of glibc. Most code does not care. Some code does. The classic failure is DNS. In 2022 a hosting provider reported many customer images with DNS problems on Alpine. They began recommending Debian slim instead. Another commenter in a 2022 thread explained the trigger. Private networking over IPv6 made DNS responses large. Old musl did not fall back to TCP for truncated responses. [HN on Alpine DNS in customer images](https://news.ycombinator.com/item?id=30635160) · [HN on musl and TCP DNS](https://news.ycombinator.com/item?id=30643969)

The musl project added TCP fallback to its stub resolver in musl 1.2.4 in May 2023. Images built on older Alpine releases still carry the old resolver. Other musl differences remain. Prebuilt Python wheels and Node native modules often target glibc first. Thread stack sizes are smaller by default. Memory allocator performance differs. Test on the libc you ship.

The handbook's recommendation: use a slim glibc base for interpreted languages and for anything with native extensions. Use distroless or a static base for compiled static binaries. Choose Alpine only when your team already runs its tests on Alpine.

### Distroless, hardened images and their supply

Distroless images drop the shell and the package manager. An attacker who gets code execution has fewer tools. A 2024 commenter argued that shell-less containers give most of the security value teams buy from expensive products. Kubernetes debug containers cover the debugging gap. A 2025 commenter saw shell-less images as a tax on the team's ability to operate the service. The disagreement section gives conditions for each view. [HN on shell-less production images](https://news.ycombinator.com/item?id=39397545) · [HN on the operational cost of distroless](https://news.ycombinator.com/item?id=44460712)

Hardened minimal images grew out of distroless. A 2024 contributor explained the Chainguard origin story. The team behind Google's distroless built a new package base called Wolfi. Wolfi is glibc based. Their reasons were Debian's release cadence for CVE fixes and how hard distroless was to extend. [HN on Chainguard and Wolfi origins](https://news.ycombinator.com/item?id=39705286)

The free supply of hardened images has shifted several times since 2025.

- In August 2025 Broadcom moved the free Bitnami images to a legacy repository that no longer receives updates. Teams that pulled `bitnami/*` images had to switch to `bitnamilegacy`, pay or rebuild. [HN on the Bitnami change](https://news.ycombinator.com/item?id=45048951)
- In December 2025 Docker made its Hardened Images free. A Docker employee in the thread pointed to VEX statements and attestations shipped with each image. Another commenter found the catalog was not a drop-in swap. Pulls needed a login. Some languages only had development variants at the time. [HN on Docker Hardened Images](https://news.ycombinator.com/item?id=46305233) · [HN on switching to Docker Hardened Images](https://news.ycombinator.com/item?id=46303569)
- In July 2026 a commenter wrote that Chainguard had removed most cloud native applications from its free community repository. [HN on Chainguard community images](https://news.ycombinator.com/item?id=48794792)

A free image catalog is a supplier. Suppliers change terms. Mirror every third-party base image into your own registry. Pin each one by digest. Know how you would rebuild the image if the publisher stopped.

## Image size

Large images pull slowly during scale-out. They cost registry egress. They carry more packages for scanners to flag. A November 2025 thread about shrinking an image from 800 GB to 2 GB drew a dry reply about the registry egress bill. [HN on registry egress for bloated images](https://news.ycombinator.com/item?id=45790852)

Layer sharing helps less than many people expect. A May 2026 commenter argued that layer deduplication rarely works across real images. Each image builds against a different base digest. A `RUN apt-get update` layer rewrites package indexes on top of the base. [HN on layer deduplication](https://news.ycombinator.com/item?id=48108076)

Size rules:

1. Use a multi-stage build. The final stage copies artifacts only.
2. Clean package manager caches in the same `RUN` instruction that installs packages. A later `RUN rm` does not shrink earlier layers.
3. Pin and install only runtime packages. Use `--no-install-recommends` on Debian bases.
4. Keep the build context small with `.dockerignore`.
5. Inspect what you ship. `docker history` and a layer explorer such as dive show which instruction added the weight.

Do not chase the last megabyte. A 40 MB image and a 25 MB image pull in about the same time. A 1.5 GB image with a toolchain does not.

## Tags, digests and the patch flow

A tag is a movable name. A digest is the hash of the image manifest and always means the same bytes. Deploy by digest. Keep tags for humans.

Digests answer "which bytes" but not "who published them". A February 2025 commenter pointed out that a top-level digest can change when an image is copied between repositories. The repository name is part of the manifest in some flows. Digests pick an exact image inside one repository. They do not replace trust in the name. Signatures and provenance fill that gap. [HN on digests and trust across repos](https://news.ycombinator.com/item?id=43129013)

Pinning creates a new job. Someone must bump the pins. A 2025 commenter described the usual failure in teams that do this by hand. They pin versions. They delay fixes. Eventually they turn off the scanner. That commenter saw hardened image subscriptions as the easy way out. [HN on why teams drift on patches](https://news.ycombinator.com/item?id=46304574) A bot is the cheaper way out for most teams. A January 2025 commenter ran Renovate across npm, Kotlin, Docker and GitHub Actions. Minor, patch and digest updates merged automatically once the pipeline was green. [HN on automated digest updates](https://news.ycombinator.com/item?id=42737212)

A workable patch flow has four parts.

1. A bot opens a pull request when a base image digest changes upstream.
2. CI builds the image, runs tests and runs a vulnerability scan on the new image.
3. Digest bumps with a green pipeline merge automatically. Major base image changes need a human.
4. A scheduled job rebuilds every deployed image weekly even when nothing changed upstream. The rebuild picks up OS package fixes that arrived through `apt` or `apk` in the build. The job also proves that the build still works.

Step 4 matters most for services that rarely change. Without it a quiet service ships a year-old OpenSSL.

## Rootless containers and Podman

"Rootless" means two things. The process inside the container runs as a non-root user. The `USER` instruction covers that. Separately, the engine itself can run without root on the host. Rootless Docker and Podman cover that.

Podman runs without a central daemon. Quadlet files let systemd manage Podman containers as ordinary services. [When not to use Kubernetes](18-when-not-to-use-kubernetes.md) shows a systemd based deploy. Podman 6.0 shipped in July 2026.

Switching engines is rarely a pure drop-in. A September 2025 commenter listed the traps. People expect to move from rootful Docker straight to rootless Podman with no changes. Compose support goes through a wrapper or a separate reimplementation. Podman is SELinux first. [HN on Podman migration traps](https://news.ycombinator.com/item?id=45141778)

A November 2026 commenter only hit compatibility problems from SELinux. Volume mounts needed the `:z` suffix to get the right labels. A July 2026 commenter gave up on rootless Podman after a long fight with user ID mapping on a home directory mount. The same command worked under rootful Docker. [HN on SELinux volume labels](https://news.ycombinator.com/item?id=50610038) · [HN on rootless UID mapping](https://news.ycombinator.com/item?id=48767190)

Rootful engines can still isolate workloads well. A July 2026 commenter kept Docker with a root daemon. They deploy Compose files with dropped capabilities, `no-new-privileges` and read-only root filesystems. Another commenter in the same thread recommended `--userns=auto`. That flag runs each container in its own unprivileged user namespace even under rootful Podman. [HN on hardened Compose defaults](https://news.ycombinator.com/item?id=49075405) · [HN on userns=auto](https://news.ycombinator.com/item?id=49075589)

A hardened Compose service looks like this:

```yaml
services:
  orders-api:
    image: registry.example.com/orders-api@sha256:0000000000000000000000000000000000000000000000000000000000000000
    user: "65532:65532"
    read_only: true
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp
    ports:
      - "127.0.0.1:8080:8080"
```

Bind the port to localhost when a reverse proxy on the same host fronts the service. Docker publishes ports through its own firewall rules. A published port can bypass a host firewall you configured separately.

## Registries, mirrors and rate limits

Every image pull depends on a registry. Treat the public registries as an upstream that can throttle you, block you or disappear.

### Docker Hub limits

In February 2025 Docker announced a limit of 10 unauthenticated pulls per hour per IP. CI pull requests from forks have no secrets. Those jobs would fail at random depending on runner IP. New cluster nodes pull many system images at once during autoscaling. [HN on CI and the pull limit](https://news.ycombinator.com/item?id=43125898) · [HN on autoscaling and the pull limit](https://news.ycombinator.com/item?id=43134361)

The limits that took effect differ from that announcement. As of the snapshot, the Docker Hub usage page lists 100 pulls per 6 hours for unauthenticated users. The count is per IPv4 address or per IPv6 /64 subnet. Authenticated Personal accounts get 200 pulls per 6 hours. Pro, Team and Business accounts have no pull rate limit, subject to fair use. Check the [Docker Hub usage page](https://docs.docker.com/docker-hub/usage/) before you size anything around these numbers.

The limit is not the only risk. In April 2026 Docker pulls failed in Spain. Court-ordered IP blocking aimed at football piracy hit shared CDN ranges. The suggested fix was a pull-through cache outside the blocked network. [HN on registry blocking in Spain](https://news.ycombinator.com/item?id=47740390)

### Mirror and promote

The handbook's recommendation: run your own registry or a managed one in your cloud account. Configure it as a pull-through cache for public images. Pull production images only from it. A February 2025 commenter listed the options in order of effort: a pull-through mirror, then a private registry for everything, then IP allowlisting. Another commenter described promotion through an artifact repository. Images become available to test and production only after validation. [HN on rate limit mitigations](https://news.ycombinator.com/item?id=43130548) · [HN on promoting images through a cache](https://news.ycombinator.com/item?id=43127552)

A pull-through cache config for the reference registry:

```yaml
# config.yml for a registry acting as a Docker Hub mirror
version: 0.1
proxy:
  remoteurl: https://registry-1.docker.io
  username: mirror-bot
  # Set REGISTRY_PROXY_PASSWORD from a secret store. Never commit it.
storage:
  filesystem:
    rootdirectory: /var/lib/registry
http:
  addr: :5000
```

Point the Docker daemon at the mirror in `/etc/docker/daemon.json` by adding a `registry-mirrors` entry that lists the mirror address, such as mirror.example.internal. The daemon setting only covers Docker Hub images. Rewrite other image names to point at your registry. Kubernetes nodes use containerd. Configure containerd's registry host files on each node, or rewrite image references in your manifests.

### Failure walkthrough: the image that vanished on reschedule

Here is a failure pattern the Bitnami change made common. A cluster runs a database from a third-party image tag. The publisher moves the tag. Running pods keep their cached image. Weeks later a node is drained for an upgrade. The pod lands on a new node. The pull fails with `ErrImagePull` and then `ImagePullBackOff`. A 2025 commenter predicted that some teams would learn of the change only when a pod moved to a new machine. [HN on delayed pull failures](https://news.ycombinator.com/item?id=45049329)

Recovery steps:

1. Run `kubectl describe pod` and read the events. A 404 or "manifest unknown" means the reference is gone. A 429 means a rate limit. A TLS or timeout error points at the network.
2. Find a node that still has the image. Run `crictl images --digests` on it. Copy the digest.
3. Pull that digest from any node that still has it. Push it into your own registry under a new name.
4. Change the workload to reference your registry by digest. Roll out.
5. After the incident, list every image reference in your cluster. Flag any reference that is not your registry or not a digest.

The step 5 list becomes a standing check in CI. [Supply chain security](28-supply-chain-security.md) extends that check with signatures.

## Reproducible images

A Dockerfile records commands, not results. A January 2025 commenter put it plainly. `apt install nginx` gives you whatever version the mirror has on build day. A build in six months gives you something else. [HN on Dockerfiles and reproducibility](https://news.ycombinator.com/item?id=42704154)

Reproducibility comes in levels. Pick the level your risk needs.

1. **Pinned inputs.** Base images by digest. Language dependencies by lockfile. OS packages by version or by a dated snapshot mirror such as snapshot.debian.org. An April 2026 commenter explained the value of snapshot pinning. Pinning does not make the image secure. It makes the contents known. A snapshot bump becomes a visible code change instead of a silent cache hit. [HN on snapshot pinning](https://news.ycombinator.com/item?id=47874759)
2. **Deterministic timestamps.** BuildKit reads `SOURCE_DATE_EPOCH` as a build argument since BuildKit 0.11. The `rewrite-timestamp=true` exporter option since BuildKit 0.13 also rewrites file timestamps inside layers. The [BuildKit reproducibility doc](https://github.com/moby/buildkit/blob/master/docs/build-repro.md) has the details.
3. **Bit-for-bit identical digests.** Two independent builders produce the same image digest. A December 2025 commenter from the stagex project reported doing this with plain Dockerfiles and Makefiles. The only non-default setting was the containerd image store. That store gives deterministic digests without a registry push. [HN on reproducible builds with vanilla BuildKit](https://news.ycombinator.com/item?id=46321349)

The containerd image store is now the default for fresh installs of Docker Engine 29 and later, as the Docker docs state. A Moby maintainer explained the move in May 2026. The old graph drivers lacked native multi-platform images, OCI artifacts and reproducible pushes to different registries. [HN from a Moby maintainer on the image store](https://news.ycombinator.com/item?id=48030433)

A build command for level 2:

```bash
export SOURCE_DATE_EPOCH="$(git log -1 --format=%ct)"
docker buildx build \
  --build-arg SOURCE_DATE_EPOCH \
  --output type=image,name=registry.example.com/orders-api:"$(git rev-parse --short HEAD)",push=true,rewrite-timestamp=true \
  .
```

Check the result by building twice on two clean builders and comparing digests. Any difference points at an unpinned input or a timestamp.

## Debugging walkthrough: DNS fails only inside the new image

A team moves a Python service from `python:3-slim` to an Alpine based image to cut size. Staging passes. In production a fraction of calls to an internal service fail with name resolution errors. Calls to public hosts work. Narrow it down without a shell in the production image.

1. **Get a shell next to the process.** On Kubernetes, attach an ephemeral container that shares the pod's process namespace: `kubectl debug -it pod/orders-api-7d9f --image=busybox:1 --target=orders-api`. On a plain Docker host, run a tools container in the same network namespace: `docker run --rm -it --network container:orders-api nicolaka/netshoot`. Neither command changes the production image.
2. **Reproduce with the same resolver.** Tools such as `dig` use their own resolver code. The application uses the libc resolver. Use `getent hosts orders-db.example.internal` from inside a container built on the same base.
3. **Compare the response size.** Run `dig +bufsize=512 orders-db.example.internal` from the debug container. A truncated answer with the `tc` flag set means the record needs TCP. An old musl resolver will fail on that record. A glibc resolver retries over TCP.
4. **Decide.** Upgrade to a base with musl 1.2.4 or later. Or return to a slim glibc base. Record the decision next to the Dockerfile.

## Where practitioners disagree

**Distroless versus a debuggable base.** Shell-less images are reasonable when the platform offers ephemeral debug containers or an equivalent. They also fit teams with good logs, metrics and traces who rarely need to exec into a container. A slim base with a shell is reasonable when the team runs on plain hosts without debug container support. It also fits when on-call engineers routinely inspect live processes. The middle path is common. Ship the distroless image and publish a `:debug` variant built from the same stage. Use the debug variant only during incidents.

**Alpine versus slim glibc.** Alpine is reasonable for static binaries, shell utilities and teams who already test on musl. Slim glibc is reasonable for Python, Node and JVM services with native dependencies. It also suits any service where a DNS or allocator surprise would be costly to debug.

**Docker versus Podman.** Podman is reasonable on Red Hat family hosts with SELinux enforcing. It also fits when you want systemd to own container lifecycle through Quadlet, or when no root daemon is a hard requirement. Docker is reasonable when your team depends on Compose features, Docker Desktop workflows or third-party images that assume a root daemon. The OCI image is portable either way.

**BuildKit versus other builders.** A February 2026 commenter gave up on BuildKit caching for multi-stage images in GitHub Actions. They moved to Podman with Buildah. Nix, Bazel with rules_oci and ko skip the Dockerfile entirely. Stay with BuildKit when your Dockerfiles are simple and cache hit rates are good. Consider a different builder when you already use that build system for the code, or when you need hermetic builds. [HN on BuildKit caching in CI](https://news.ycombinator.com/item?id=47170004)

**Pinning digests versus tracking tags.** Pin digests for production and for anything a rollback must reproduce. Track a moving tag for throwaway development containers and CI tool images where you want fixes at once. Pinning fails by staleness. Tracking fails by surprise. An update bot plus a weekly rebuild removes most of the staleness.

## Checklist

- [ ] Every Dockerfile uses multi-stage builds. The final stage holds runtime files only.
- [ ] Dependency manifests are copied and installed before source code.
- [ ] The final image runs as a non-root user with a fixed UID.
- [ ] No secrets in build arguments, `ENV` lines or the build context. `.dockerignore` excludes `.env` and key files.
- [ ] Base images are pinned by digest. A bot opens pull requests to bump them.
- [ ] Deployment config references images by digest from your own registry.
- [ ] A pull-through cache fronts Docker Hub and other public registries.
- [ ] The base image choice is written down with its libc and the reason.
- [ ] A debug path exists for shell-less images: a debug variant or ephemeral debug containers.
- [ ] Containers run with dropped capabilities, `no-new-privileges` and a read-only root filesystem where the app allows.
- [ ] OS packages come from pinned versions or a dated snapshot.
- [ ] Builds set `SOURCE_DATE_EPOCH`. A periodic job rebuilds an old commit and compares digests.
- [ ] A standing CI check flags any image reference that is not from your registry.
