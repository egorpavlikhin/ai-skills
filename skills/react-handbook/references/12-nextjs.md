# Next.js in practice

[Back to the guide](index.md)

## When this chapter applies

Read this chapter after you have chosen a server-first React architecture and picked Next.js. [Choosing an architecture](11-choosing-an-architecture.md) covers that decision. This chapter covers the App Router as it stands in December 2026 with Next.js 16.5. It explains layouts and boundaries, the caching model and how it changed across four major versions, proxy (formerly middleware), Turbopack, hosting choices and upgrade churn. It ends with the signals that tell you to leave.

The RSC model itself is in [Server Components](09-server-components.md). Mutations and their security rules are in [Server Functions](10-server-functions.md). Security depth, including the March 2025 middleware bypass and the December 2025 RSC remote code execution, is in [Security](24-security.md). This chapter links there instead of repeating it.

Hacker News sentiment about Next.js was mostly negative in 2025 and 2026. The complaints are specific and worth reading. So are the replies from people who run Next.js happily. A September 2025 thread titled "Next.js is infuriating" drew more than 500 comments. In the same thread a Next.js maintainer acknowledged the middleware papercuts and pointed to fixes. An October 2025 commenter who had used Next.js for years without regret still agreed that it demands a deeper understanding than its marketing suggests. Treat both as data. [HN on the middleware papercuts](https://news.ycombinator.com/item?id=45100460) · [HN from a satisfied Next.js developer](https://news.ycombinator.com/item?id=45758348)

## Version timeline

| Version | Released | Changes that matter for an App Router codebase |
|---|---|---|
| 13 | Oct 2022 | `app` directory in beta. Layouts, Server Components, streaming. Turbopack alpha. |
| 13.4 | May 2023 | App Router stable. Server Actions alpha. |
| 14 | Oct 2023 | Server Actions stable. Partial Prerendering preview. |
| 15 | Oct 2024 | Async request APIs (`await cookies()`, `await params`). `fetch`, GET Route Handlers and page segments in the client router cache are no longer cached by default. React 19. Turbopack for dev stable. |
| 15.2.3 | Mar 2025 | Security fix for middleware authorization bypass. See [Security](24-security.md). |
| 15.5 | Aug 2025 | Node.js runtime for middleware stable. Turbopack builds beta. `next lint` deprecated. |
| 16 | Oct 2025 | Cache Components and `'use cache'`. `proxy.ts` replaces `middleware.ts`. Turbopack default for dev and build. Sync `params` and `cookies()` access removed. `revalidateTag` takes a profile. New `updateTag` and `refresh`. Build Adapters API alpha. Node 20.9 minimum. |
| 16.2 | Mar 2026 | Stable Adapter API with a shared test suite. |
| 16.3 | Aug 2026 | Instant Navigations and Partial Prefetching (opt-in). Dev server uses up to 90% less memory in long sessions. |
| 16.4 | Oct 2026 | Cache Components recommended for every app and on by default in `create-next-app`. Planned default for Next.js 17. React 19.3. |
| 16.5 | Dec 2026 | Faster Turbopack builds. `'use cache: remote'` entries survive deployments when code is unchanged. Experimental Go Route Handlers. |

Sources: [Next.js 15](https://nextjs.org/blog/next-15) · [Next.js 15.5](https://nextjs.org/blog/next-15-5) · [Next.js 16](https://nextjs.org/blog/next-16) · [Next.js 16.2 adapters post](https://nextjs.org/blog/nextjs-across-platforms) · [Next.js 16.3](https://nextjs.org/blog/next-16-3) · [Next.js 16.4](https://nextjs.org/blog/next-16-4) · [Next.js 16.5](https://nextjs.org/blog/next-16-5)

The table shows the core problem of upgrade planning. Caching semantics changed in 15, again in 16 and again in 16.4. A codebase that started on 13.4 has lived through three caching models. Expect a mix of all three in any large App Router app you inherit.

## The App Router mental model

### Segments, layouts and pages

Each folder under `app` is a route segment. A `page.tsx` makes the segment addressable. A `layout.tsx` wraps every page below it. Layouts persist across navigations between their children. They keep state and do not re-render. `loading.tsx` becomes a Suspense fallback for the segment. `error.tsx` becomes an error boundary. `not-found.tsx` handles `notFound()`. [Next.js on layouts and pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)

The persistence of layouts is a feature for navigation. It is a trap for authorization. A layout that checks the session runs on the first request. It does not run again when the user navigates between child pages. The Next.js authentication guide says so directly. It also warns that a layout cannot stop nested segments or Server Actions from being reached. Put checks in the data access layer and in each Server Function. [Next.js on layouts and auth checks](https://nextjs.org/docs/app/guides/authentication)

### Server and client are rendering roles, not machines

Every component under `app` is a Server Component unless a `'use client'` directive marks a module boundary. A Client Component still renders on the server for the initial HTML. It then hydrates in the browser. Everything that a `'use client'` module imports also becomes client code. A September 2025 commenter called this the single most misunderstood rule. You cannot find all client code by searching for the directive. [HN on what use client means](https://news.ycombinator.com/item?id=45115418)

An October 2025 commenter listed the initialisms a new developer must learn, such as RSC, SSR, PPR and SSG. The same commenter said the hosting integrations broke basic expectations about `fetch` and redirects. Another September 2025 commenter said the docs explain what exists but not where each API executes or what its pitfalls are. Our synthesis: write a one-page map for your codebase. List which modules are server-only, which are client and which run in proxy. Enforce it with the `server-only` package in data modules. A build error then catches a server module imported into client code. [HN on the initialism problem](https://news.ycombinator.com/item?id=45757225) · [HN on missing execution context in the docs](https://news.ycombinator.com/item?id=45101395)

### Async request APIs

Since Next.js 15, `params`, `searchParams`, `cookies()`, `headers()` and `draftMode()` return promises. Next.js 16 removed the synchronous fallback. Code generated from older examples still calls `cookies().get(...)` without `await`. An April 2026 commenter saw coding assistants make this mistake repeatedly. Next.js 16.3 started shipping version-matched docs for agents to reduce such drift. Add a lint rule or a codemod run to your upgrade checklist. Do not rely on the assistant to know the version. [HN on assistants using stale Next.js APIs](https://news.ycombinator.com/item?id=47687667) · [Next.js 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)

## The caching model and how it changed

### Next.js 13 and 14: implicit caching

The first App Router releases cached aggressively by default. `fetch` results went into a persistent data cache unless you opted out. Static routes went into a full route cache. The browser kept a router cache of visited and prefetched segments. Each layer had its own invalidation rules. Developers met the defaults as stale data in production and fresh data in development. `unstable_cache` covered non-fetch data. Its name told teams it was not finished.

### Next.js 15: uncached by default

Next.js 15 reversed the defaults. `fetch` requests, GET Route Handlers and page segments in the client router cache stopped being cached unless you opted in. Shared layout data and back and forward navigation kept their cached behavior. The release notes said the change came from user feedback about the earlier heuristics. Upgrading a 14 app to 15 therefore increased load on data sources that had silently relied on the cache. Measure database and API traffic before and after that upgrade. [Next.js 15 on caching semantics](https://nextjs.org/blog/next-15)

### Next.js 16: Cache Components

Next.js 16 introduced Cache Components behind the `cacheComponents` flag. With the flag on, all dynamic code runs at request time by default. You mark what may be cached with the `'use cache'` directive on a function, a component or a whole file. The compiler builds a cache key from the function identity, its serialized arguments, any captured closure variables and a hash of the code. `cacheLife` sets how long an entry lives. `cacheTag` attaches tags for invalidation. The release also folded the earlier experimental PPR flag into this model. [Next.js on use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache) · [Next.js on cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife) · [Next.js on cacheTag](https://nextjs.org/docs/app/api-reference/functions/cacheTag)

Invalidation also changed. `revalidateTag(tag, profile)` now needs a second argument and gives stale-while-revalidate behavior. The next reader gets the cached value while a refresh runs in the background. `updateTag(tag)` works only inside Server Actions and gives read-your-writes. The user who saved sees the new value in the same response. `refresh()` re-renders uncached data without touching the cache. [Next.js on revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) · [Next.js on updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag) · [Next.js on refresh](https://nextjs.org/docs/app/api-reference/functions/refresh)

### Next.js 16.3 to 16.5: the model becomes the default

Next.js 16.3 added Partial Prefetching and a set of tools called Instant Navigations. The release notes admitted that Server Components had made navigations feel slow. They also called the earlier caching model implicit and confusing. Next.js 16.4 then recommended Cache Components for every app. New apps from `create-next-app` have it enabled. The 16.4 notes say it will be the default in Next.js 17. Next.js 16.5 let `'use cache: remote'` entries carry over between deployments when the code and its dependencies are unchanged. Before 16.5 every deployment effectively emptied those caches. [Next.js 16.3](https://nextjs.org/blog/next-16-3) · [Next.js 16.4](https://nextjs.org/blog/next-16-4) · [Next.js 16.5](https://nextjs.org/blog/next-16-5)

HN reactions to this arc were mixed. A March 2026 team write-up said debugging opaque cache directives had become a second job before they left. An October 2026 commenter in the 16.4 thread said they no longer had a coherent model of what the framework did. Sometimes the cause was caching and sometimes a small code change silently turned a route dynamic. In the same thread another developer found function-level `'use cache'` handy for relieving a scaling bottleneck quickly. Our synthesis: the 16.x model is easier to reason about than the 13 and 14 model because it is explicit. It is still a distributed cache with keys, lifetimes and tags. Teams need the same discipline they would apply to Redis. [HN on cache directives as a second job](https://news.ycombinator.com/item?id=47217979) · [HN on losing the mental model](https://news.ycombinator.com/item?id=50030062) · [HN on function-level use cache](https://news.ycombinator.com/item?id=50030334)

### Worked example: a product page with a cached shell

The example below is a catalog product page under Cache Components. Product content is shared by all visitors and cached for hours. Stock is uncached and streams in behind Suspense. Editors change the price through a Server Action.

```ts
// lib/products.ts
import 'server-only';
import { cacheLife, cacheTag } from 'next/cache';
import { db } from './db';

export const productTag = (id: string) => `product-${id}`;

// Shared by every visitor. Never read cookies or headers in here.
export async function getProduct(id: string) {
  'use cache';
  cacheLife('hours');
  cacheTag(productTag(id));
  return db.product.find(id);
}

// Uncached on purpose. Stock changes too often to share.
export async function getStock(id: string) {
  return db.stock.count(id);
}
```

```tsx
// app/products/[id]/page.tsx
type Props = { params: Promise<{ id: string }> };

export default async function ProductPage({ params }: Props) {
  const { id } = await params;
  const product = await getProduct(id);
  if (!product) notFound();
  return (
    <article>
      <h1>{product.name}</h1>
      <p>{(product.priceCents / 100).toFixed(2)} EUR</p>
      <Suspense fallback={<p>Checking stock…</p>}>
        <Stock id={id} />
      </Suspense>
      <EditPriceForm productId={id} priceCents={product.priceCents} />
    </article>
  );
}

async function Stock({ id }: { id: string }) {
  const count = await getStock(id);
  return <p>{count} in stock</p>;
}
```

```ts
// app/products/actions.ts
'use server';
import { updateTag } from 'next/cache';
import { z } from 'zod';

const PriceInput = z.object({
  productId: z.string().min(1),
  price: z.coerce.number().positive().max(100_000),
});

export type PriceState = { error?: string; savedAt?: string };

export async function updatePrice(_prev: PriceState, formData: FormData): Promise<PriceState> {
  await requireEditor(); // A Server Function is a public endpoint. Check here, not in the layout.
  const parsed = PriceInput.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { error: 'Enter a price between 0 and 100000.' };
  const { productId, price } = parsed.data;
  await db.product.update(productId, { priceCents: Math.round(price * 100) });
  updateTag(productTag(productId)); // read-your-writes for the editor who just saved
  return { savedAt: new Date().toISOString() };
}
```

The form is an ordinary Client Component with `useActionState`. [Forms and Actions](07-forms-and-actions.md) covers that hook. The data access helpers use React `cache` to deduplicate the session lookup within one request.

```ts
// lib/dal.ts
import 'server-only';
import { cache } from 'react';
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';

export const verifySession = cache(async (): Promise<Session> => {
  const token = (await cookies()).get('session')?.value;
  const session = token ? await db.session.find(token) : null;
  if (!session) redirect('/login');
  return session;
});

export async function requireEditor(): Promise<Session> {
  const session = await verifySession();
  if (session.role !== 'editor') throw new Error('Forbidden');
  return session;
}
```

Three rules keep this example correct.

1. Nothing inside a `'use cache'` scope reads cookies, headers or the session. Read them outside and pass the values in as arguments. The values then become part of the key.
2. Every mutation that changes cached data names the tags it invalidates. Use `updateTag` when the actor must see the change at once. Use `revalidateTag(tag, 'max')` when eventual consistency is acceptable, such as a nightly import.
3. Authorization runs in the action and in the data layer. It never depends on a layout or on proxy.

## Debugging walkthrough: the price that would not change

**Symptom.** An editor saves a new price. The form reports success. The page still shows the old price. A second refresh shows the new price. Other users see the old price for a few minutes.

**Step 1: find the cache scope.** Search for `'use cache'` and `cacheTag` around the product read. In this case `getProduct` was cached with `cacheLife('hours')` and tagged correctly.

**Step 2: find the invalidation.** The action called `revalidateTag(productTag(id), 'max')`. That call marks the entry stale. The next read still returns the stale value while a refresh runs in the background. The editor's own request was that next read. The behavior is documented. It is just the wrong choice for an interactive edit.

**Step 3: fix and verify.** Replace the call with `updateTag(productTag(id))` inside the action. The entry expires and the same request reads fresh data. Add a Playwright test that saves a price and asserts the new value on the page without a reload. Next.js 16.3 also added a Playwright helper for navigation tests.

**A second variant.** In another app the cache never hit. Database load did not drop after adding `'use cache'`. The cached function received the whole request context object, including a timestamp. Every call produced a new key. The fix was to pass only the product ID and the locale. Log cache keys or hit rates in staging before you trust a cache in production. Arguments are part of the key whether you meant them to be or not.

**A third variant.** A cached product card rendered a "Your price" line. The developer moved the session read into a helper that the cached component called. With Cache Components enabled, reading cookies inside a cached scope fails at build or render time. That failure is the framework protecting you. Do not work around it. Use `'use cache: private'` only for the compliance cases the docs describe. Otherwise render the per-user line outside the cached scope.

## Proxy, formerly middleware

Next.js 16 renamed `middleware.ts` to `proxy.ts` and the exported function to `proxy`. The logic is unchanged. Proxy runs on the Node.js runtime and the runtime cannot be configured. The old `middleware.ts` file still works for Edge runtime use cases. It is deprecated and slated for removal. [Next.js 16 on proxy.ts](https://nextjs.org/blog/next-16) · [Next.js proxy reference](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)

The rename reflects a lesson. In September 2025 a Next.js maintainer said that in hindsight they would have named it routing middleware. It is a hook that intercepts the routing phase and that specialized hosts can push to the CDN edge. It was never an Express-style middleware chain. Developers who treated it as one put logging, database calls and authorization there. Those uses broke on the restricted Edge runtime. The authorization uses also became a security problem in March 2025 when a crafted header could skip middleware entirely. [Security](24-security.md) covers that bypass. [HN on the middleware naming](https://news.ycombinator.com/item?id=45100460)

Keep proxy small and optimistic. Good uses are redirects, locale negotiation, rewrites, header injection and a cheap cookie presence check that sends anonymous users to login. Bad uses are database queries, full session validation and anything whose failure would expose data. Extract the decision into a pure function so it can be unit tested without Next.js.

```ts
// lib/routing.ts
export type RouteDecision =
  | { kind: 'next' }
  | { kind: 'redirect'; location: string }
  | { kind: 'rewrite-locale'; locale: string };

const SUPPORTED_LOCALES = ['en', 'de', 'fr'] as const;
const PUBLIC_PREFIXES = ['/login', '/signup', '/_next', '/favicon.ico'];

export function decideRoute(url: URL, hasSessionCookie: boolean, acceptLanguage: string | null): RouteDecision {
  const path = url.pathname;
  if (PUBLIC_PREFIXES.some((prefix) => path === prefix || path.startsWith(prefix + '/'))) {
    return { kind: 'next' };
  }
  // An optimistic check only. The data access layer verifies the session again.
  const isAppPath = path === '/app' || path.startsWith('/app/');
  if (isAppPath && !hasSessionCookie) {
    const login = new URL('/login', url);
    login.searchParams.set('next', path + url.search);
    return { kind: 'redirect', location: login.toString() };
  }
  if (path === '/') {
    const preferred = (acceptLanguage ?? '').split(',')[0]?.trim().slice(0, 2).toLowerCase();
    const locale = SUPPORTED_LOCALES.find((l) => l === preferred);
    if (locale && locale !== 'en') return { kind: 'rewrite-locale', locale };
  }
  return { kind: 'next' };
}
```

```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';
import { decideRoute } from './lib/routing';

export function proxy(request: NextRequest) {
  const decision = decideRoute(
    request.nextUrl,
    request.cookies.get('session') !== undefined,
    request.headers.get('accept-language'),
  );
  switch (decision.kind) {
    case 'redirect':
      return NextResponse.redirect(decision.location);
    case 'rewrite-locale':
      return NextResponse.redirect(new URL(`/${decision.locale}`, request.nextUrl));
    default:
      return NextResponse.next();
  }
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|.*\\.png$).*)'],
};
```

The first draft of `decideRoute` used `path.startsWith('/app')`. A unit test caught that `/application` matched the protected prefix. Prefix bugs like this one are common in proxy code. A missed prefix in the other direction leaves a route unprotected by the optimistic check. That gap is harmless only because the data layer checks again. Test both directions.

## Turbopack and the dev loop

Turbopack became the default bundler for `next dev` and `next build` in Next.js 16. The release claimed two to five times faster production builds and up to ten times faster Fast Refresh. `next dev --webpack` and `next build --webpack` remain for apps with custom webpack setups. Next.js 16 also stopped running ESLint during `next build`. In April 2026 a Next.js team member explained that change on HN. It was a Next 16 decision independent of Turbopack. Run your linter as a separate CI step. [Next.js 16 on Turbopack](https://nextjs.org/blog/next-16) · [HN on ESLint leaving next build](https://news.ycombinator.com/item?id=47711410)

Developer experience reports on HN were the harshest category of complaint. A February 2026 commenter on a very large production app had upgraded to a faster laptop to bring route compiles down from several minutes to under a minute. Hot refresh still took five to ten seconds. An April 2026 team saw the Next.js dev server reach three to four gigabytes after a few page clicks. The same app under Vite stayed below one gigabyte. A January 2026 developer could not import a WASM binary and its glue code through Turbopack. They copied the file into `public` with a script instead. [HN on compile times in a large app](https://news.ycombinator.com/item?id=47145371) · [HN on dev server memory](https://news.ycombinator.com/item?id=47762980) · [HN on Turbopack and WASM imports](https://news.ycombinator.com/item?id=46761534)

There is a counterweight. An April 2026 commenter halved production build times by moving from webpack to Turbopack on Next.js 16. That commenter argued that Railway's large speedup came from leaving webpack, not from leaving Next.js. Railway had indeed been on the Pages Router with webpack. Another April 2026 developer moved a 200-page Pages Router app with Turbopack to Vite and TanStack Router. Builds went from two and a half minutes to 25 seconds. Dev-mode end-to-end tests became usable. Both numbers are real. They measure different starting points. Next.js 16.3 cut dev memory by up to 90% in long sessions and added a persistent build cache. Next.js 16.5 reported about four times faster cold compiles on Vercel's own dashboard. [HN on Turbopack halving builds](https://news.ycombinator.com/item?id=47687892) · [HN on a 200-page migration to Vite](https://news.ycombinator.com/item?id=47698094) · [Next.js 16.3](https://nextjs.org/blog/next-16-3) · [Next.js 16.5](https://nextjs.org/blog/next-16-5)

Our synthesis: measure before you migrate. Record cold dev start, first compile of your heaviest route, hot refresh time, peak dev memory and CI build time. Upgrade to the latest 16.x with Turbopack and its file system cache. Measure again. Leave only if the numbers stay unacceptable. Check custom webpack loaders, WASM imports and Babel plugins early. Those are the usual blockers.

## Hosting: Vercel, self-hosting and adapters

### What `next start` gives you

A single `next start` process on any Node host runs every App Router feature. A January 2026 commenter had run a production SaaS on Railway for years without problems. That commenter argued that the hard part was never serverful hosting. The hard part was reproducing Vercel's serverless behavior on other platforms. A June 2025 team ran Next.js on AWS Lambda through OpenNext and praised its maintainers. [HN on serverful Next.js hosting](https://news.ycombinator.com/item?id=46652550) · [HN on OpenNext on Lambda](https://news.ycombinator.com/item?id=44262044)

### What changes with more than one instance

Scaling out is where self-hosting gets real. The Next.js self-hosting guide lists the requirements. Each item is a production incident if missed.

- **Shared cache.** The default cache is in memory per instance. Two instances serve two different versions of a cached page. Configure `'use cache: remote'` with a cache handler, or `cacheHandler` for the older ISR cache. Use a shared store such as Redis.
- **Tag invalidation across instances.** `updateTag` on instance A must expire the entry that instance B serves. Your cache handler must propagate tags.
- **Server Actions encryption key.** Set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` at build time. The key is embedded in the build. Builds from separate pipeline runs must share one key.
- **Deployment ID.** Set `deploymentId` so clients and servers detect version skew during rolling deploys. Old tabs then reload instead of calling actions that no longer exist.
- **Streaming through the proxy.** Disable response buffering in Nginx or your load balancer. Otherwise Suspense boundaries arrive all at once.

[Next.js self-hosting guide](https://nextjs.org/docs/app/guides/self-hosting) · [Next.js on use cache: remote](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)

A March 2025 comment explains why some hosts lagged. A shared multi-tenant cache is cheap for one app with one Redis instance. It is expensive for a platform hosting hundreds of thousands of apps. A January 2026 commenter saw that coupling between caching features and the platform as the real form of lock-in. [HN on multi-tenant cache cost](https://news.ycombinator.com/item?id=43495423) · [HN on caching as lock-in](https://news.ycombinator.com/item?id=46649829)

### A standalone container

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone', // self-contained server in .next/standalone
  cacheComponents: true,
  deploymentId: process.env.DEPLOYMENT_ID, // same value on every instance of one release
};

export default nextConfig;
```

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY . .
ARG DEPLOYMENT_ID
ARG NEXT_SERVER_ACTIONS_ENCRYPTION_KEY
ENV DEPLOYMENT_ID=$DEPLOYMENT_ID NEXT_SERVER_ACTIONS_ENCRYPTION_KEY=$NEXT_SERVER_ACTIONS_ENCRYPTION_KEY
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Pass the encryption key as a build secret in real pipelines rather than a build argument. Build arguments can leak into image history. Copy `.next/static` and `public` explicitly. The standalone output does not include them. Serve `/_next/static` from a CDN with immutable caching once the container works. [Next.js on output](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) · [Build and delivery](23-build-and-delivery.md)

### Adapters and OpenNext

Next.js 16.2 shipped a stable Adapter API in March 2026. A build now emits a typed, versioned description of routes, prerenders, assets, runtimes and caching rules. Adapters map that description onto a platform. Vercel's own adapter uses the same public contract. Verified adapters must be open source and pass the shared test suite. The announcement credited OpenNext with proving the approach on AWS and later on Cloudflare and Netlify. Prefer a verified adapter over a hand-rolled serverless setup. Check the feature matrix in the deployment docs for the features you use. [Next.js across platforms](https://nextjs.org/blog/nextjs-across-platforms) · [OpenNext](https://opennext.js.org/) · [Next.js on deploying](https://nextjs.org/docs/app/getting-started/deploying)

In February 2026 Cloudflare published vinext, a Next.js API reimplementation on Vite. A Cloudflare engineer said on HN that full parity was a non-goal and that the project was early. Another commenter noted that most of vinext was plain Vite and its React plugins. Treat vinext as evidence that the Next.js API surface can live on Vite. Do not treat it as a drop-in replacement for production without your own test suite. [HN on vinext parity](https://news.ycombinator.com/item?id=47146581) · [HN on vinext being mostly Vite](https://news.ycombinator.com/item?id=47143791)

## Upgrade churn

Next.js ships a minor release roughly every two months. Security releases come more often. A November 2026 Next.js post counted 6 advisories in 2024, 14 in 2025 and 51 in 2026 up to that date. The post said AI tools had made old bugs cheap to find. Most of the 2026 findings were in code at least a year old. Current `next dev` warns when the installed version has a known vulnerability. Budget for upgrades as recurring work. [Next.js on AI and security advisories](https://nextjs.org/blog/how-were-using-ai-to-make-nextjs-more-secure)

A practical cadence for a production team:

1. **Patch releases within days.** Subscribe to the Next.js security advisories and the React security posts. RSC vulnerabilities affect Next.js through its bundled React. See [Security](24-security.md).
2. **Minor releases within a month.** Read the release notes for behavior changes. Run `next upgrade` or the codemods. Run the full end-to-end suite.
3. **Major releases after the first patch.** Read the upgrade guide end to end. Expect removals of deprecated APIs. Next.js 16 removed AMP, `next lint`, runtime config, sync request APIs and the PPR flag in one release.
4. **Flags before defaults.** Turn on the next major's defaults in a branch while you are still on the current major. For 16.x that means `cacheComponents` and `partialPrefetching`. Next.js 17 is expected to make Cache Components the default.

### Traps in the 15 to 16 upgrade

The Next.js 16 release notes list the breaking changes. These are the ones that most often surface after the codemod has run.

- **Parallel routes need `default.js`.** Every parallel route slot now requires an explicit `default.js`. Builds fail without one. Return `null` or call `notFound()` to keep the old behavior.
- **Image defaults changed.** `images.minimumCacheTTL` went from 60 seconds to 4 hours. `images.qualities` now defaults to `[75]`. Local images with query strings need `images.localPatterns`. Optimization of local IP addresses is blocked unless you opt in.
- **Edge middleware stays on the old file.** Proxy runs only on Node.js. An app that depends on Edge middleware must keep `middleware.ts` for now and plan for its removal.
- **Lint no longer runs in the build.** CI that relied on `next build` to fail on lint errors now passes silently. Add an explicit lint job.
- **Runtime config is gone.** `serverRuntimeConfig` and `publicRuntimeConfig` were removed. Move values to environment variables and review which ones reach the client bundle.
- **Node 20.9 is the minimum.** Update base images and CI runners first.

Run the upgrade on a branch with production traffic replayed against it where you can. Compare error rates and response sizes before you merge. [Next.js 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)

### Staying on the Pages Router

An October 2026 commenter observed that a large share of developers still used the Pages Router years after the App Router shipped. The Pages Router remains supported. Staying on it is a legitimate choice for an app that does not need Server Components. A September 2025 SaaS developer had stayed on the Pages Router for four and a half years and said it removed most of the complexity. Migrate to the App Router only for a concrete feature you need. [HN on Pages Router usage](https://news.ycombinator.com/item?id=50030240) · [HN on staying on the Pages Router](https://news.ycombinator.com/item?id=45102103)

## When to leave, and when not to

Leaving a framework costs months. Staying in the wrong one costs more. Use evidence rather than sentiment.

**Signals that justify a move.**

- The product is mostly client state. You use few server features. Railway's dashboard is the example. Its server-first primitives went unused and the team built its own layout abstractions on top. [Railway on leaving Next.js](https://blog.railway.com/p/moving-railways-frontend-off-nextjs)
- Measured dev and build times stay unacceptable after upgrading to current Turbopack with caching.
- Upgrades regularly consume more than a sprint per quarter. You cannot keep up with security patches.
- The hosting model you need is not served by a verified adapter. The workaround is a custom fork.
- Production memory growth or latency cannot be explained after profiling. A March 2026 team write-up reported pods killed for memory in Kubernetes before its move. Profile first. Some of these cases turn out to be application leaks.

**Signals that do not justify a move.**

- HN sentiment. Many teams run Next.js without trouble and do not post about it.
- A caching bug you have not yet traced. The 16.x model is explicit enough to debug. Do that before rewriting.
- A preference for another router's API. That is a reason for the next project rather than this one.

**Where teams went.** For client-heavy apps, Vite with TanStack Router or React Router in data mode. For apps that still need server rendering, React Router framework mode or TanStack Start. TanStack Start announced React Server Components support in April 2026. Content sites often moved to Astro. Chapters [13](13-react-router-and-remix.md) and [14](14-vite-spas-tanstack-and-other-frameworks.md) cover those targets.

**What you give up.** List the Next.js features you use before you plan the move. Typical items are image optimization, ISR and tag revalidation, the Metadata API, font optimization, Server Actions with their encryption and Partial Prerendering. Each needs a replacement or a decision to drop it. The migration itself should follow the route-by-route strangler pattern in [Choosing an architecture](11-choosing-an-architecture.md). A reverse proxy splits traffic by path. Shared UI lives in a framework-free package. The hardest screens move first.

## Review checklist

- `server-only` guards every data module. A map of server, client and proxy code exists for the codebase.
- No authorization depends on a layout or on proxy. Every Server Function and data read checks access itself.
- Every `'use cache'` scope takes only the arguments that define its key. None reads cookies, headers or the session.
- Every mutation names the tags it invalidates. Interactive edits use `updateTag`. Background jobs use `revalidateTag` with a profile.
- `cacheComponents` is on, or the team has a dated plan to enable it before Next.js 17.
- Proxy logic lives in a pure function with unit tests for prefix edge cases.
- Self-hosted deployments with more than one instance configure a shared cache handler, a stable Server Actions encryption key and a `deploymentId`. The proxy in front does not buffer streams.
- Dev and build metrics are recorded per release. Regressions are investigated before blaming the framework.
- Security advisories for Next.js and React have an owner and a patch window.
- The team can state which Next.js features it depends on and what would replace each if it left.
