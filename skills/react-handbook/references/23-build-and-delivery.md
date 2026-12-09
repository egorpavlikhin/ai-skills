# Build and delivery

[Back to the guide](index.md)

A React app is not done when the tests pass. It still has to be bundled, configured for each environment, uploaded, cached and observed. Most production incidents in front-end delivery are not React bugs. They are secrets inlined into bundles, stale `index.html` files, missing chunks after a deploy, and source maps published by accident. This chapter covers the 2026 build tools, environment variables, hosting models, CDN caching, deploy skew between client and server, source maps, monitoring and CI caching. It ends with a release checklist and a deploy-skew failure walkthrough.

The architecture choice that drives much of this comes from [Choosing an architecture](11-choosing-an-architecture.md). Next.js-specific hosting is in [Next.js](12-nextjs.md). Supply-chain controls for the build are in [Dependencies and supply chain](22-dependencies-and-supply-chain.md).

## The build tool landscape in late 2026

Four bundlers matter for React teams.

| Tool | Status in December 2026 | Where it fits |
|---|---|---|
| Vite 8 with Rolldown | Stable since March 2026. Current release 8.4. | Default for SPAs and for frameworks other than Next.js |
| Turbopack | Default bundler in Next.js 16 | Next.js apps only |
| Rspack 2 and Rsbuild | Stable. webpack-compatible API. | Large webpack codebases that want speed without a rewrite |
| webpack 5 | Maintained. Legacy for new work. | Existing apps with custom loaders and plugins that have no replacement |

### Vite 8 and Rolldown

Vite 7 shipped in June 2025. It used esbuild in development and Rollup for production builds. The [Vite 8 announcement](https://vite.dev/blog/announcing-vite8) on March 12, 2026 replaced both with Rolldown, a Rust bundler with Rollup's plugin API. The announcement claims builds 10 to 30 times faster with most plugins working unchanged. Oxc now handles parsing and transforms. A compatibility layer converts existing `esbuild` and `rollupOptions` settings. Vite 8 needs Node 20.19 or 22.12 and later. `@vitejs/plugin-react` v6 shipped with it and no longer depends on Babel. The React Compiler setup changes as a result. [The React Compiler and memoization](20-react-compiler-and-memoization.md) covers that. Rolldown itself reached [1.0 stable in May 2026](https://voidzero.dev/posts/announcing-rolldown-1-0).

Practitioner reports after the release were strongly positive. A March 2026 team saw a production build drop from four minutes to 30 seconds with a near drop-in upgrade. Another used an AI assistant to convert an old webpack project with impenetrable plugin settings into one short Vite config. [HN on a 4 minute to 30 second build](https://news.ycombinator.com/item?id=47361089) · [HN on converting a webpack config](https://news.ycombinator.com/item?id=47361864)

Ownership changed too. Cloudflare [acquired VoidZero](https://blog.cloudflare.com/voidzero-joins-cloudflare), the company behind Vite, Vitest, Rolldown and Oxc, on June 4, 2026. The projects stay MIT-licensed. A commenter on the announcement listed the new map of JavaScript tooling owners: npm with Microsoft, Vite with Cloudflare, Bun with Anthropic, Turbopack with Vercel. None of these changes alters a build today. They do argue for keeping build configuration plain and portable. [HN on tooling ownership](https://news.ycombinator.com/item?id=48401194)

### Turbopack

Turbopack is Vercel's Rust bundler. It became the default for both `next dev` and `next build` in Next.js 16 in October 2025. The [Turbopack reference](https://nextjs.org/docs/app/api-reference/turbopack) documents a `--webpack` flag for apps that need webpack. Teams on Next.js report real gains. An April 2026 commenter halved production build times by moving from webpack to Turbopack on Next 16. [HN on halving builds with Turbopack](https://news.ycombinator.com/item?id=47687892)

The limits are about plugins and coupling. A January 2026 commenter chose against Next.js because Turbopack had no tangible plugin plan. The fallback for any build plugin was webpack mode. Another could not import a WASM binary and its glue code directly. Others noted that Turbopack only serves Next.js. The rest of the ecosystem consolidated on Vite. [HN on Turbopack plugins](https://news.ycombinator.com/item?id=46761392) · [HN on Turbopack and WASM](https://news.ycombinator.com/item?id=46761534) · [HN on Turbopack coupling to Next.js](https://news.ycombinator.com/item?id=46703847)

### Rspack and webpack

[Rspack](https://rspack.rs/) is a Rust bundler with webpack's configuration and plugin API. Rsbuild is its batteries-included wrapper. Rspack 2 cut dependencies hard. An April 2026 commenter noted the dev server went from 192 dependencies to 1. [HN on Rspack 2 dependencies](https://news.ycombinator.com/item?id=47862468)

The handbook's recommendation by starting point:

- New SPA or framework other than Next.js: Vite 8.
- Next.js app: Turbopack. Keep the `--webpack` escape hatch tested until every custom loader has a replacement.
- Large webpack app with custom loaders: Rspack first. It keeps the config shape and most plugins. Move to Vite later if the plugin set allows.
- Small webpack app: move straight to Vite. List every loader and plugin first. Find the Vite equivalent or delete the feature.

## Environment variables and what leaks into bundles

A bundler does not read environment variables at runtime in the browser. It replaces references with literal strings at build time. `import.meta.env.VITE_API_URL` becomes `"https://api.example.com"` in the shipped file. Anything inlined is public. Anyone can read it in DevTools.

Each tool has a public prefix. Vite exposes only variables that start with `VITE_`. The [Vite env guide](https://vite.dev/guide/env-and-mode) warns that these must not hold secrets. Next.js uses `NEXT_PUBLIC_`. The prefix is a convention, not a sandbox. Three failure patterns recur.

1. **A secret with a public prefix.** Someone needs a key in the browser and adds the prefix. A February 2026 commenter listed `NEXT_PUBLIC_` on server-only secrets among the most common patterns in AI-written code. Others were hardcoded keys and fallbacks such as `process.env.SECRET || "sk_live_..."`. [HN on secrets in AI-generated code](https://news.ycombinator.com/item?id=47138876)
2. **Config that serializes more than you think.** An April 2026 commenter described Next.js config shared between client and server being rendered into a JSON blob in the page. Teams put server secrets in that config and the secrets appear in the HTML source. [HN on config serialized into HTML](https://news.ycombinator.com/item?id=47854145)
3. **Nobody checked the artifact.** A December 2025 commenter inherited a React app with a `.env` full of credentials. It was unclear whether the frontend or backend read them. A grep of the built app found the credentials inside the frontend. [HN on finding credentials in a build](https://news.ycombinator.com/item?id=46239075)

### Two guards

The first guard validates the public environment at startup. It also refuses names that look like secrets.

```ts
const ClientEnv = z.object({
  VITE_API_BASE_URL: z.url(),
  VITE_SENTRY_DSN: z.string().optional(),
  VITE_RELEASE: z.string().min(1),
});
export type ClientEnv = z.infer<typeof ClientEnv>;

const SECRET_NAME = /SECRET|PASSWORD|PRIVATE|SERVICE_ROLE|_TOKEN$/i;

export function parseClientEnv(raw: Record<string, unknown>): ClientEnv {
  const suspicious = Object.keys(raw).filter(
    (key) => key.startsWith("VITE_") && SECRET_NAME.test(key),
  );
  if (suspicious.length > 0) {
    throw new Error(
      `These public variables look like secrets: ${suspicious.join(", ")}. ` +
        "Anything with the VITE_ prefix is inlined into the bundle.",
    );
  }
  return ClientEnv.parse(raw);
}
```

Call it once in a small `env.ts` module: `export const env = parseClientEnv(import.meta.env)`. Import `env` everywhere instead of reading `import.meta.env` directly. The schema documents what the client may know. A missing URL fails at startup with a clear message instead of a `fetch("undefined/jobs")` in production.

The second guard scans the built files in CI before upload. Name checks miss a secret stored under an innocent name. Content checks catch it.

```ts
const PATTERNS: Array<[name: string, pattern: RegExp]> = [
  ["Stripe live secret key", /sk_live_[0-9a-zA-Z]{16,}/],
  ["AWS access key id", /AKIA[0-9A-Z]{16}/],
  ["Private key block", /-----BEGIN [A-Z ]*PRIVATE KEY-----/],
  ["GitHub token", /gh[pousr]_[0-9A-Za-z]{36,}/],
  ["Database URL with password", /postgres(ql)?:\/\/[^:\s/]+:[^@\s]+@/],
];

export type Finding = { file: string; rule: string };

export function scanAssets(files: Record<string, string>): Finding[] {
  const findings: Finding[] = [];
  for (const [file, text] of Object.entries(files)) {
    for (const [rule, pattern] of PATTERNS) {
      if (pattern.test(text)) findings.push({ file, rule });
    }
  }
  return findings;
}
```

Feed it every `.js`, `.css`, `.html` and `.map` file in the output directory. Fail the pipeline on any finding. A dedicated scanner such as gitleaks has far more rules. The point is where it runs: on the artifact that will ship, not only on the repository.

### One build, many environments

Build-time inlining means one build per environment. Staging and production artifacts then differ, and the artifact you tested is not the one you ship. For SPAs there is an alternative. Serve a small `/config.json` from each environment and fetch it before rendering. The bundle stays identical across environments. Keep the same rule for its contents. Only public values belong there. Secrets stay on servers.

## Static hosting and SSR hosting

| Concern | Static SPA on a CDN | SSR app on a server or platform |
|---|---|---|
| Runtime | None. Files on object storage behind a CDN. | Node, Bun, Deno or an edge runtime |
| Cost driver | Bandwidth and requests. Mostly cached. | Compute per request plus bandwidth |
| Unknown paths | Rewrite to `index.html` with status 200 | The server renders a 404 page |
| Secrets | None in the deployable | Server environment. Platform secrets store. |
| Deploy skew | Assets only | Assets plus server code, Server Function ids and data shapes |
| Rollback | Point the CDN at the previous `index.html` | Redeploy the previous server image and keep its assets |

A 2024 commenter explained one reason SPAs spread. A well-configured CDN caches the per-deployment JavaScript forever and keeps a short TTL on `index.html`. The only server bandwidth left is the API data. Server-rendered HTML is harder to cache. [HN on SPAs and CDN costs](https://news.ycombinator.com/item?id=42279675)

Platform hosting adds its own risk. In April 2026 Vercel disclosed a security incident. Much of the discussion centred on environment variables stored on deploy platforms. A commenter on the incident traced how short the path was. An OAuth token led to an employee account, then to internal systems, then to customer secrets. Many teams chain Google Workspace, GitHub and a deploy platform that holds secrets. Compromising any link threatens all of them. Mark platform variables as sensitive where the platform supports it. Rotate them after any platform incident. Keep the most valuable secrets in a dedicated secrets manager that the runtime reads, not in the build platform. [HN on the Vercel incident](https://news.ycombinator.com/item?id=47840746)

## CDN caching and hashed assets

Vite and every modern bundler put a content hash in each asset name, such as `index-3f9a1c.js`. A changed file gets a new name. That allows two very different cache policies.

```text
# Netlify and Cloudflare Pages _headers format
/assets/*
  Cache-Control: public, max-age=31536000, immutable

/index.html
  Cache-Control: no-cache

/version.json
  Cache-Control: no-store
```

`no-cache` does not mean "do not store". It means "revalidate before use". The browser keeps `index.html` but asks the server whether it changed on every load. Hashed assets are never revalidated within a year. A 2025 commenter described the same split with a one-week `immutable` header on hashed Next.js assets. Daily users then fetch only API data until the next deploy. [HN on immutable hashed assets](https://news.ycombinator.com/item?id=43893149)

Three mistakes break this scheme.

- **A long TTL on `index.html`.** Users keep loading the old entry point. It references old chunk names. When the old chunks are deleted, the app breaks.
- **Cached 404s.** An August 2026 report on HN showed a site failing with "Failed to fetch dynamically imported module" for a new chunk. The maintainer traced it to some CDN regions that did not have the new files at deploy time. Those regions answered 404. Aggressive caching then kept the 404 alive after the files arrived. Upload assets before switching `index.html`, and set a short TTL or no caching on 404 responses under `/assets/`. [HN on a cached 404 for a new chunk](https://news.ycombinator.com/item?id=49445283)
- **Deleting old assets at deploy.** Open tabs still reference them. Keep at least the previous few releases of `/assets/` in the bucket. Storage is cheap. Broken sessions are not.

For SPA routing, rewrite unknown paths to `/index.html` with a 200 status. Do not rewrite `/assets/*` misses. A missing chunk must return a real 404. Otherwise the browser receives HTML where it expects JavaScript and reports a confusing MIME type or syntax error. The [Vite static deploy guide](https://vite.dev/guide/static-deploy) lists host-specific setups.

## Deploy skew between client and server

Deploy skew happens when a browser runs code from one release while talking to servers or assets from another. A 2025 commenter on RSC-style architectures named it the big unaddressed problem. During a deploy, new clients talk to old servers and old clients talk to new servers. A minimal JSON contract can be kept backward compatible. UI payloads tied to client JavaScript cannot. [HN on version skew in server-driven UI](https://news.ycombinator.com/item?id=43700529)

The symptoms are familiar. A December 2025 bug report on HN showed a React Router app whose `entry.client` chunk got a 404 and fell into the error boundary. The usual advice in such threads is to refresh. Users should never need that advice. [HN on a 404 for a client entry chunk](https://news.ycombinator.com/item?id=46342257)

Skew has three layers.

1. **Assets.** The old `index.html` or an old chunk references files that no longer exist. Fix with retained assets and a reload on chunk failure.
2. **API contracts.** The old client sends a request shape the new server rejects. Fix with additive API changes and a deprecation window of at least one release.
3. **Framework internals.** Server Function ids, RSC payload formats and route manifests change between builds. An old client calls an action id that the new server does not know. Fix with the framework's skew support.

Frameworks now ship skew handling. The [Next.js self-hosting guide](https://nextjs.org/docs/app/guides/self-hosting) describes a `deploymentId`. Assets carry it as a query parameter. Client navigations send it as a header. On a mismatch, Next.js does a full page load instead of a client navigation. Vercel adds [skew protection](https://vercel.com/docs/skew-protection) that routes old clients to old deployments for a while. React Router's changelog records ongoing work on manifest version mismatch recovery. The client reloads the document when the server reports a different build. The SvelteKit 3 release candidate polls for new deployments by default. A September 2026 commenter noted the hourly default and suggested also checking when the tab becomes visible. [HN on SvelteKit version polling](https://news.ycombinator.com/item?id=49298179)

### Skew handling for a Vite SPA

A plain Vite SPA gets none of this for free. Three small pieces cover it. The tested copies run in the chapter's example folder.

First, the build writes a version file and embeds the same id.

```ts
const release = process.env.GIT_SHA ?? "dev";

function versionFile(version: string): Plugin {
  return {
    name: "version-file",
    apply: "build",
    generateBundle() {
      this.emitFile({
        type: "asset",
        fileName: "version.json",
        source: JSON.stringify({ version }),
      });
    },
  };
}

export default defineConfig({
  plugins: [react(), versionFile(release)],
  define: {
    __APP_VERSION__: JSON.stringify(release),
  },
  build: {
    sourcemap: "hidden",
  },
});
```

Second, a failed dynamic import triggers one reload. Vite dispatches `vite:preloadError` on `window` when a dynamic import fails, as the [build guide](https://vite.dev/guide/build#load-error-handling) describes. Calling `preventDefault` stops the error from propagating.

```ts
const KEY = "app:chunk-reload-at";
const WINDOW_MS = 30_000;

export function reloadOnce(
  storage: Pick<Storage, "getItem" | "setItem">,
  reload: () => void,
  now = Date.now(),
): boolean {
  const last = Number(storage.getItem(KEY) ?? 0);
  if (now - last < WINDOW_MS) return false;
  storage.setItem(KEY, String(now));
  reload();
  return true;
}

export function installPreloadErrorHandler(
  target: EventTarget,
  storage: Pick<Storage, "getItem" | "setItem">,
  reload: () => void,
): () => void {
  const onError = (event: Event) => {
    if (reloadOnce(storage, reload)) event.preventDefault();
  };
  target.addEventListener("vite:preloadError", onError);
  return () => target.removeEventListener("vite:preloadError", onError);
}
```

Install it with `installPreloadErrorHandler(window, sessionStorage, () => location.reload())`. The 30-second window matters. If the chunk is missing for a reason other than skew, a naive handler reloads forever. The second failure inside the window falls through to the error boundary. The user then sees an error page instead of a flashing tab.

Third, a version watch turns the next navigation into a document load once the tab is known to be stale.

```ts
export function createVersionWatch(options: {
  current: string;
  fetchVersion: () => Promise<string | null>;
}) {
  let latest: string | null = null;

  async function check(): Promise<boolean> {
    try {
      latest = (await options.fetchVersion()) ?? latest;
    } catch {
      // Offline or a CDN hiccup. Keep the last known answer.
    }
    return isStale();
  }

  function isStale(): boolean {
    return latest !== null && latest !== options.current;
  }

  return { check, isStale };
}

export function hardNavigateWhenStale(
  router: DataRouter,
  watch: { isStale(): boolean },
  assign: (url: string) => void,
): () => void {
  return router.subscribe((state) => {
    const next = state.navigation.location;
    if (state.navigation.state === "loading" && next && watch.isStale()) {
      assign(next.pathname + next.search + next.hash);
    }
  });
}
```

Run `watch.check()` on an interval and on `visibilitychange`. The user is never interrupted mid-task. The next click loads the new release at the page they asked for. The example uses a React Router data router. TanStack Router exposes the same hook point through `router.subscribe("onBeforeNavigate", ...)`. A full reload discards in-memory state such as half-filled forms. Keep important drafts in the URL or in storage if your users keep tabs open for days.

The tests check the reload window, that the handler suppresses only the event it handles, that a stale tab turns the next navigation into `assign("/jobs/2?tab=notes")`, and that a failed version check keeps the last known answer.

## Source maps

Source maps map minified code back to the original files. Error trackers need them to show readable stack traces. Browsers fetch them only when DevTools is open. Publishing them exposes the original source, including comments.

Two 2026 incidents show how easily maps escape. In March 2026 a commenter traced a public source map in a widely used CLI to a bug in Bun's production build. The build emitted maps when the authors expected none. In February 2026 another thread discussed 53 MB of Vite development source maps on a production government endpoint. The commenter called it an auditable compliance failure. [HN on maps emitted by a bundler bug](https://news.ycombinator.com/item?id=47588317) · [HN on dev source maps in production](https://news.ycombinator.com/item?id=47142784)

Practitioners disagree on whether exposure matters. A November 2025 commenter argued that shipping front-end source maps should be the norm, since others could learn from real production code. Another replied that maps are necessary for debugging but should not be public. [HN for public source maps](https://news.ycombinator.com/item?id=46004848) · [HN against public source maps](https://news.ycombinator.com/item?id=45833209)

The handbook's recommendation is a default, not a law. Build with `sourcemap: "hidden"`. Vite then writes `.map` files but leaves the `sourceMappingURL` comment out of the shipped JavaScript. Upload the maps to the error tracker tagged with the release id. Delete them from the output directory before the upload to the CDN. Add a CI check that fails if any `.map` file or `sourceMappingURL` comment reaches the deploy directory. Teams that decide to publish maps should make that a recorded decision. They should also confirm that comments contain nothing sensitive.

## Error and performance monitoring

A front-end release needs three signals.

1. **Errors with release tags.** Initialize the error tracker with the same release id as `version.json`. Every report then names the build that produced it. Wire React's root callbacks `onCaughtError` and `onUncaughtError` into the tracker. [Debugging](19-debugging.md) shows the setup.
2. **Real-user performance.** Collect Core Web Vitals, especially INP and LCP, from real sessions. Lab scores miss slow devices. [Performance](21-performance.md) covers what to measure.
3. **Delivery health.** Count `vite:preloadError` events, reload-once triggers and version mismatches. A spike after a deploy means the asset retention or the CDN rollout is broken.

Hosted Sentry is the common choice. Self-hosting is possible but heavy. A 2025 commenter who had self-hosted Sentry for over ten years put the full feature set at 16 GB of RAM. Another replaced Sentry with GlitchTip by changing the DSN. It covered most of what they used for a fraction of the maintenance. Both are compatible with Sentry's client SDKs. The SDK choice does not lock you into one backend. [HN on self-hosting Sentry](https://news.ycombinator.com/item?id=43726335) · [HN on switching to GlitchTip](https://news.ycombinator.com/item?id=43728899)

Scrub personal data before events leave the browser. Breadcrumbs often capture URLs with tokens, form values and API responses.

## CI build caching

Cache two things in CI. Cache the package store, keyed on the lockfile hash. Cache the bundler's persistent cache, keyed on the lockfile hash plus the bundler config. Vite 8 lists module-level persistent caching among the features Rolldown unlocks. A commenter replying for the Next.js team in March 2026 noted that Turbopack's file system cache shipped in Next 16.1. [HN on Turbopack file system caching](https://news.ycombinator.com/item?id=47225100)

Caches are also an attack surface. The May 2026 TanStack npm compromise involved CI cache poisoning. A commenter on the postmortem quoted the mechanism. GitHub Actions cache scope is per repository and shared between `pull_request_target` runs and pushes to `main`. A run triggered from a pull request could write cache entries that a later release build on `main` restored. [HN on CI cache poisoning](https://news.ycombinator.com/item?id=48106119)

The rules that follow:

- Never restore a cache written by an untrusted pull request into a release build. Use separate cache keys or a separate cache scope for release workflows.
- Release builds start from a clean install with `npm ci` or the equivalent and a verified lockfile.
- Build once. Promote the same artifact from staging to production. Rebuilding for production defeats the testing.
- Keep the build reproducible. The same commit and lockfile must give the same hashes. Non-deterministic builds also break long-term asset caching. Unchanged code gets new names.

## Release checklist

Use this before every production release of a React front end.

1. The lockfile is committed. CI installs with a clean install. Release builds do not restore caches from untrusted runs.
2. The build runs once. The same artifact is promoted from staging.
3. The release id comes from the commit. It is embedded in the bundle, written to `version.json` and sent to the error tracker.
4. The env schema passes. The asset scan finds no secrets.
5. Source maps are uploaded to the error tracker and removed from the deploy directory. No `sourceMappingURL` comment remains.
6. New assets upload before `index.html` changes. Old assets from at least the previous few releases stay in the bucket.
7. `index.html` is served with `no-cache`. Hashed assets are `immutable`. `version.json` is `no-store`. 404s under `/assets/` are not cached.
8. SPA rewrites send unknown routes to `index.html` but never rewrite `/assets/*`.
9. API changes in this release are additive. Removed fields and endpoints wait one more release.
10. The error tracker dashboard is open during rollout. Chunk load errors and version mismatches are watched for 30 minutes.
11. A rollback is one action: repoint `index.html` to the previous release, or redeploy the previous server image. Rollback is rehearsed.

## Failure walkthrough: the Tuesday deploy that broke open tabs

This is a composite of the failures reported above. Use it as a tabletop exercise. More exercises are in [Tabletop exercises](29-tabletop-exercises.md).

**Setup.** A Vite SPA for dispatchers. Users keep the app open all day. The deploy script runs `aws s3 sync dist/ s3://app --delete` and then invalidates the CDN. `index.html` has a five-minute TTL. The reports screen is a lazy route.

**10:02.** The deploy finishes. The `--delete` flag removes every chunk from the previous release.

**10:05.** Error rates jump. The tracker shows "Failed to fetch dynamically imported module: /assets/reports-8c1d.js". All errors come from sessions that started before 10:02. Some users report that the reports tab shows a blank panel. Others report that clicking "Reports" does nothing.

**10:09.** A second wave starts. New sessions also fail. These users get the new `index.html`. Its entry script loads, but one CDN region cached a 404 for a new chunk requested a few seconds before the upload finished.

**Diagnosis.** There are two separate faults. Old tabs reference deleted chunks. That is asset-level skew. New tabs hit a negatively cached 404 in one region. That is a rollout ordering fault.

**Immediate recovery.**

1. Re-upload the previous release's `/assets/` from the last build artifact. Do not delete anything. Old tabs recover on their next navigation.
2. Purge the CDN cache for `/assets/*` in the affected region. New sessions recover.
3. Post a short notice asking users with a blank reports panel to reload once.

**Permanent fixes.**

1. Remove `--delete` from the sync. Add a lifecycle rule that expires assets older than 30 days.
2. Upload `/assets/` first and `index.html` last as a separate step.
3. Set a short or zero TTL on 404 responses under `/assets/`.
4. Install the `vite:preloadError` reload-once handler and the version watch from this chapter.
5. Add a chunk-error-rate alert that compares the 15 minutes after a deploy with the 15 minutes before.

**What the exercise teaches.** Neither fault involved React code. Both came from treating a deploy as replacing files instead of adding a release. The handbook's rule: a front-end deploy adds files and then moves a pointer. It never removes what open tabs might still request.

## Review checklist

- The bundler choice matches the starting point. Custom webpack loaders each have an owner and a replacement plan.
- No secret carries a public prefix. The env schema and the asset scan run in CI.
- One artifact is promoted across environments, or runtime config replaces per-environment builds.
- Cache headers match the table above, including negative caching.
- Old assets survive deploys. Uploads happen in the right order.
- Chunk load failures reload once and then reach an error boundary.
- A version check exists for SPAs. Framework apps configure the framework's skew support.
- Source maps go to the error tracker and not to the CDN.
- Errors and Web Vitals carry the release id.
- CI caches are scoped. Release builds never trust caches written by pull requests.
