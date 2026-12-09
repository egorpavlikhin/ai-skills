# Vite SPAs, TanStack and other frameworks

[Back to the guide](index.md)

Not every React app needs a server framework. Many products are dashboards, admin tools and line-of-business apps behind a login. For those, a client-rendered single-page app (SPA) built with Vite is often the simplest thing that works. This chapter shows what a well-built Vite SPA looks like in 2026. It then covers TanStack Router and TanStack Start, Waku, Astro islands with React components, and the parts of React Native and Expo that share React's core model.

[Choosing an architecture](11-choosing-an-architecture.md) has the full decision between server rendering and a client SPA. [React Router and Remix](13-react-router-and-remix.md) covers the other major router. [Build and delivery](23-build-and-delivery.md) covers hosting, caching and deploy skew for the SPA built here.

## When a Vite SPA is the right shape

Create React App was deprecated in February 2025. The react.dev recommendation since then is to start with a framework. Vite and similar build tools are documented as a supported path for teams that want to build from scratch. Practitioners on HN often choose that path deliberately. An October 2026 commenter described Vite with TanStack Router and Query in front of a separate API as simple to reason about and easy to deploy almost anywhere. The same commenter saw SSR and framework caching as mental overhead they did not need. A March 2026 commenter building a static app that calls separate API endpoints found Next.js increasingly focused on SSR and switched away. A 2025 commenter served a statically exported SPA from cheap hosting with a REST API on a small VPS. Bots and crawlers then add no rendering load to the server. [HN on Vite with TanStack Router and Query](https://news.ycombinator.com/item?id=50030404) · [HN on wanting a static app](https://news.ycombinator.com/item?id=47362635) · [HN on static SPAs and cheap hosting](https://news.ycombinator.com/item?id=43495925)

The trade-off is the first load. A classic SPA fetches `index.html`, then JavaScript and CSS, then the user's data. A 2025 commenter pointed out that the first two steps usually come from a CDN and the browser cache on repeat visits. For an app used daily, those steps are close to free. The third step is the one to optimize. [HN on SPA round trips](https://news.ycombinator.com/item?id=43884289)

### Decision tests

The handbook's synthesis. Pick a Vite SPA when most of these hold.

1. Almost every screen sits behind authentication. Search engines never see it.
2. Users return often. Cached bundles matter more than first-visit time.
3. A separate backend already exists or will exist, in any language.
4. The team wants static hosting and no Node server in production.
5. The UI keeps a lot of client state, such as editors, canvases or real-time views.

Pick a server framework instead when public pages need search ranking or social previews, when first-visit speed on slow phones drives revenue, or when the team wants server code and UI in one deployable unit. A hybrid also works well. Put the marketing site on Astro or a pre-rendering framework and keep the app as an SPA on a subdomain or path.

Machine readers are a newer reason to care about server HTML. A March 2026 write-up described pointing an AI agent at three React SPAs. The agent's fetch tool did not run JavaScript. It saw empty HTML shells and no links to follow. A plain-text sitemap helped most. Server-injected HTML and Markdown endpoints helped further. If agents or link previews must read your public content, render that content as HTML. The logged-in app can stay an SPA. [HN on SPAs invisible to agents](https://news.ycombinator.com/item?id=47321700)

## A Vite SPA done well: the skeleton

The worked example is the shell of a field-service app. It has a login page, a jobs list with filters in the URL, and a heavy reports screen. It uses Vite, TanStack Router, TanStack Query and Zod. The same structure works with React Router in data mode. The router choice is discussed after the code.

```text
src/
  main.tsx      bootstrap: query client, session, router
  router.tsx    route tree, auth guard, loaders, search validation
  api.ts        typed HTTP client, cookie session
  reports.tsx   heavy screen, loaded as its own chunk
```

### The API client and the session

The session lives in an HttpOnly cookie. The API sets it at login. The browser attaches it to every request with `credentials: "include"`. JavaScript never sees a token. That removes the most common SPA security mistake. The mistake is a bearer token in `localStorage`, where any injected script can read it. A 2025 commenter observed that an SPA without some backend-for-frontend tends to push teams toward tokens in local storage. Serving the API from the same site, or putting a thin backend-for-frontend in front of it, fixes that. [HN on SPAs and token storage](https://news.ycombinator.com/item?id=43452273)

```ts
export type Job = { id: string; title: string; status: "open" | "done" };
export type User = { id: string; name: string };

export interface Api {
  me(): Promise<User | null>;
  listJobs(query: { status: "open" | "done"; page: number }): Promise<Job[]>;
}

export function createHttpApi(baseUrl: string): Api {
  async function get<T>(path: string): Promise<T> {
    const res = await fetch(`${baseUrl}${path}`, { credentials: "include" });
    if (res.status === 401) throw new UnauthorizedError();
    if (!res.ok) throw new Error(`GET ${path} failed with ${res.status}`);
    return (await res.json()) as T;
  }
  return {
    me: () => get<User>("/me").catch((e) => (e instanceof UnauthorizedError ? null : Promise.reject(e))),
    listJobs: ({ status, page }) => get<Job[]>(`/jobs?status=${status}&page=${page}`),
  };
}

export class UnauthorizedError extends Error {
  constructor() {
    super("Unauthorized");
  }
}
```

Cookie sessions need CSRF protection on the API for state-changing requests. Use `SameSite=Lax` or `Strict` cookies and require a custom header or a CSRF token on writes. [Security](24-security.md) has the details.

### The route tree

```tsx
export type RouterContext = {
  queryClient: QueryClient;
  api: Api;
  user: User | null;
};

export const jobsQuery = (api: Api, search: JobsSearch) =>
  queryOptions({
    queryKey: ["jobs", search],
    queryFn: () => api.listJobs(search),
  });

const rootRoute = createRootRouteWithContext<RouterContext>()({
  component: () => (
    <>
      <nav>
        <Link to="/jobs">Jobs</Link> <Link to="/reports">Reports</Link>
      </nav>
      <Outlet />
    </>
  ),
  notFoundComponent: () => <p>Page not found.</p>,
});

const loginRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/login",
  validateSearch: z.object({ redirect: z.string().optional() }),
  component: function LoginPage() {
    const { redirect: to } = loginRoute.useSearch();
    return <p>Sign in to continue{to ? ` to ${to}` : ""}.</p>;
  },
});

const authedRoute = createRoute({
  getParentRoute: () => rootRoute,
  id: "authed",
  beforeLoad: ({ context, location }) => {
    if (!context.user) {
      throw redirect({ to: "/login", search: { redirect: location.href } });
    }
    return { user: context.user };
  },
});

const jobsSearch = z.object({
  status: z.enum(["open", "done"]).default("open").catch("open"),
  page: z.number().int().min(1).default(1).catch(1),
});
type JobsSearch = z.output<typeof jobsSearch>;

const jobsRoute = createRoute({
  getParentRoute: () => authedRoute,
  path: "/jobs",
  validateSearch: jobsSearch,
  loaderDeps: ({ search }) => search,
  loader: ({ context, deps }) =>
    context.queryClient.ensureQueryData(jobsQuery(context.api, deps)),
  pendingComponent: () => <p>Loading jobs...</p>,
  component: function JobsPage() {
    const search = jobsRoute.useSearch();
    const { api } = jobsRoute.useRouteContext();
    const { data: jobs } = useSuspenseQuery(jobsQuery(api, search));
    return (
      <section>
        <h1>{search.status === "open" ? "Open jobs" : "Finished jobs"}</h1>
        <ul>
          {jobs.map((job) => (
            <li key={job.id}>{job.title}</li>
          ))}
        </ul>
        <Link to="/jobs" search={{ ...search, page: search.page + 1 }}>
          Next page
        </Link>
      </section>
    );
  },
});

const reportsRoute = createRoute({
  getParentRoute: () => authedRoute,
  path: "/reports",
  component: lazyRouteComponent(() => import("./reports")),
});

const routeTree = rootRoute.addChildren([
  loginRoute,
  authedRoute.addChildren([jobsRoute, reportsRoute]),
]);

export function createAppRouter(context: RouterContext, history?: RouterHistory) {
  return createRouter({
    routeTree,
    context,
    history,
    defaultPreload: "intent",
    defaultPreloadStaleTime: 0,
  });
}

declare module "@tanstack/react-router" {
  interface Register {
    router: ReturnType<typeof createAppRouter>;
  }
}
```

Each part of this file answers one of the four SPA concerns.

**Routing and URL state.** The jobs filters live in the search string. `validateSearch` parses them with Zod. `.default()` fills missing values. `.catch()` replaces bad values. A hand-edited URL such as `?status=bogus&page=-3` renders the first page of open jobs instead of crashing. Because the schema defaults make both fields optional on input, `<Link to="/jobs">` type-checks without a `search` prop. The `Register` declaration makes every `Link`, `navigate` and `useSearch` call in the app check paths and search params at compile time. That is TanStack Router's main difference from React Router. A November 2025 commenter chose it for exactly this reason. Route params that should be UUIDs or numbers fail validation instead of reaching the API as arbitrary strings. [HN on validated route params](https://news.ycombinator.com/item?id=46031762)

**Data.** The loader calls `ensureQueryData`. The fetch starts during navigation, before the component renders. The component reads the same query with `useSuspenseQuery`. TanStack Query owns caching, retries and invalidation. Setting `defaultPreloadStaleTime: 0` tells the router not to keep its own cache of loader results on top. With `defaultPreload: "intent"`, hovering a link runs the target route's loader early. By the time the user clicks, the data is often ready. [Data fetching and server state](06-data-fetching-and-server-state.md) explains query keys and invalidation.

**Code splitting.** The reports route loads through `lazyRouteComponent`. Vite emits it as its own chunk. The charting library inside it never loads for users who stay on the jobs page. In a file-based setup, the router's Vite plugin can do this for every route with `autoCodeSplitting: true`. The [code-splitting guide](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting) lists which route options stay in the main chunk. [Performance](21-performance.md) covers how to decide what to split.

**Auth.** The pathless `authed` route guards every child in `beforeLoad`. A signed-out user is redirected to `/login` with the original location in the search string. Guards in `beforeLoad` run before any child loader. The jobs API is never called for a signed-out user. Note that this guard is a user-experience feature. The API must still reject unauthenticated requests. Anyone can call it with `curl`.

### Bootstrapping

```tsx
export async function start(rootElement: HTMLElement, apiBaseUrl: string) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { staleTime: 30_000 } },
  });
  const api = createHttpApi(apiBaseUrl);
  const user = await api.me();
  const router = createAppRouter({ queryClient, api, user });

  createRoot(rootElement).render(
    <StrictMode>
      <QueryClientProvider client={queryClient}>
        <RouterProvider router={router} />
      </QueryClientProvider>
    </StrictMode>,
  );
  return router;
}
```

The session is resolved once before the first render. Every route reads it from context. There is no flash of the login page for signed-in users. A failed `/me` request that is not a 401 rejects `start`. Show a static error page from `index.html` in that case rather than an empty screen.

When the user logs in or out, create the router context again or update it and call `router.invalidate()`. Invalidation reruns `beforeLoad` and loaders with the new user.

### Errors and missing pages

Every SPA needs three failure screens. The root `notFoundComponent` handles unknown paths. A route-level `errorComponent`, or a router-wide `defaultErrorComponent`, handles a loader that throws. A static fallback inside `index.html` handles the case where the JavaScript itself fails to load. Give the error component a "Try again" button that calls `router.invalidate()`. Report the error to your error tracker from the same component. Do not swallow loader errors into empty lists. An empty list after a failed fetch tells the user there are no jobs. A visible error tells them the truth. [Debugging](19-debugging.md) covers React's root error callbacks. [Build and delivery](23-build-and-delivery.md) covers the chunk load failures that follow a deploy.

### What the tests check

The tested copy renders the router with `createMemoryHistory` and a fake API. Three tests cover the contract.

1. A signed-out visit to `/jobs?status=done` lands on `/login`. The `redirect` search param holds the original location. The location already includes the validated default. The value is `/jobs?status=done&page=1`.
2. A visit to `/jobs?status=bogus&page=-3` renders "open job on page 1". The API receives `{ status: "open", page: 1 }`.
3. A visit to `/reports` renders the lazily loaded heading after its chunk resolves.

These tests run in under a second with jsdom. They catch the regressions that matter in an SPA shell: a broken guard, a schema change that lets bad input through, and a lazy import with a wrong path.

### TanStack Router or React Router for the SPA

| Concern | TanStack Router | React Router (data mode) |
|---|---|---|
| Typed paths and links | Built in through route tree inference | Framework mode generates types. Data mode relies on manual generics. |
| Search params | Schema validation, typed reads and writes | `URLSearchParams` strings. Validate yourself. |
| Data loading | Loaders with deps. Designed to sit on TanStack Query. | Loaders, actions and automatic revalidation after mutations |
| Mutations | Your choice. Usually TanStack Query mutations. | `<Form>`, `action` and fetchers built in |
| Code splitting | `lazyRouteComponent` or automatic with the plugin | `lazy` on route objects. Automatic in framework mode. |
| Path to SSR | TanStack Start | Framework mode |

The handbook's recommendation: choose TanStack Router when typed URLs and search-param-heavy screens dominate, and when TanStack Query is already the data layer. Choose React Router data mode when forms and mutations dominate and you want actions with automatic revalidation without adding a mutation library.

## TanStack Start

TanStack Start is the full-stack framework built on TanStack Router. Its release candidate shipped in September 2025. The [1.0 announcement](https://tanstack.com/blog/tanstack-start-1-0) on October 13, 2026 declared it stable. The first stable package line is `@tanstack/react-start` 1.169. Teams moving from the RC should read the migration guide. Some RC-era APIs were renamed.

Start keeps the router's SPA strengths and adds server features route by route. The 1.0 post describes routes that can render on the server, load data on the server without server-rendering the component, or render only on the client. Typed server functions created with `createServerFn` can be called from loaders and event handlers. Middleware can wrap work on both sides of the network. Start runs on Vite and also supports Rsbuild. Server Components support landed in April 2026 and is still marked experimental in the [Server Components guide](https://tanstack.com/start/latest/docs/framework/react/guide/server-components). RSC output in Start is fetched through server functions and route loaders. It does not own the whole component tree.

Practitioner reports in 2026 are mostly migrations from Next.js. An April 2026 team consolidated a Next.js landing page and a separate TanStack Router SPA into one Vite and TanStack Start app. Their app is mostly client-side with real-time state. Fighting server-first assumptions was not worth it. Another team moved a Pages Router app of about 200 pages to Vite and TanStack Router. Builds dropped from two and a half minutes to 25 seconds, and dev compile times became near instant. A third team mid-migration reported the Next.js dev server using 3 to 4 GB after a few page clicks. Vite used under 1 GB. [HN on consolidating into TanStack Start](https://news.ycombinator.com/item?id=47687001) · [HN on build times after leaving Next.js](https://news.ycombinator.com/item?id=47698094) · [HN on dev server memory](https://news.ycombinator.com/item?id=47762980)

A 2025 commenter on the release candidate preferred Start over Next.js and the RSC story. That commenter listed server functions callable from anywhere, middleware and type safety as features missing from Remix. An April 2026 commenter ran several small production apps on Start and praised the defaults. An October 2026 commenter on the 1.0 thread argued that typed, compact frameworks matter more when agents write code. Fewer tokens and stronger type feedback make generated changes safer. [HN on Start versus Remix features](https://news.ycombinator.com/item?id=45359607) · [HN on Start in production](https://news.ycombinator.com/item?id=47761854) · [HN on typed frameworks and agents](https://news.ycombinator.com/item?id=50086585)

Two cautions apply. First, Start is young. Expect fewer deployment adapters and fewer answers to rare questions than Next.js. Second, the TanStack packages suffered an npm supply-chain compromise in May 2026. The postmortem thread discussed CI cache poisoning and the limits of trusted publishing. Pin versions, use a lockfile and apply the controls in [Dependencies and supply chain](22-dependencies-and-supply-chain.md) to every framework you adopt. [HN on the TanStack compromise and CI caches](https://news.ycombinator.com/item?id=48106119)

## Waku

Waku is a minimal React framework built around Server Components. It is maintained by Daishi Kato, the author of Zustand and Jotai. Its [documentation](https://waku.gg/) describes support for server components, Server Functions, static pre-rendering and SSR per layout and page. The npm package is at 1.0.0-rc.6 in December 2026. It has not yet shipped a stable 1.0.

Waku fits two cases. It is a small codebase for learning how RSC works without Next.js conventions. It also suits marketing sites and small full-stack apps that want RSC with little machinery. Waku shares React's RSC wire protocol with every other RSC framework. The December 2025 vulnerability disclosure listed Waku among the affected packages, alongside Next.js, React Router and the Vite and Parcel RSC plugins. A commenter at the time stressed that the flaw sat in React's Flight protocol, not in any one framework. Patch the React packages whatever framework sits on top. [HN on the affected RSC packages](https://news.ycombinator.com/item?id=46136795) · [HN on the Flight protocol flaw](https://news.ycombinator.com/item?id=46145320)

## Astro islands with React components

Astro renders pages to HTML on the server or at build time. It ships no JavaScript by default. A React component inside an Astro page renders to static HTML unless you mark it with a `client:*` directive. The [framework components guide](https://docs.astro.build/en/guides/framework-components/) lists `client:load`, `client:idle`, `client:visible`, `client:media` and `client:only`. Each marked component becomes an island. Its JavaScript and the React runtime load only for that island.

```astro
---
import Layout from "../layouts/Layout.astro";
import PriceCalculator from "../components/PriceCalculator";
import Testimonials from "../components/Testimonials";
---
<Layout title="Pricing">
  <h1>Pricing</h1>
  <!-- Static HTML. No JavaScript ships for this component. -->
  <Testimonials />
  <!-- Hydrates when it scrolls into view. -->
  <PriceCalculator client:visible plans={["basic", "pro"]} />
</Layout>
```

Props passed to an island must be serializable. Functions and class instances do not cross the boundary. Islands do not share React context because each island is its own React root. Share state through a small external store such as nanostores, or through the URL.

Practitioners describe the fit clearly. A January 2026 commenter on Cloudflare's acquisition of Astro liked dropping existing React components into a site with zero JavaScript until a component is explicitly flagged. Another found Astro fine for complex sites but not for an SPA. A sceptical April 2026 commenter could not find a use for React islands on content sites. Another noted that every route still needs an `.astro` file. You cannot route straight to a React component. A 2025 commenter wanted RSC over Astro only to share context between islands. A reply pointed to Astro's documented recipe for sharing state across islands. Another 2025 commenter noted that Astro islands do not nest well. RSC handles nesting of server and client components better. [HN on zero JavaScript until flagged](https://news.ycombinator.com/item?id=46652028) · [HN on Astro beyond blogs](https://news.ycombinator.com/item?id=50239334) · [HN doubting React islands](https://news.ycombinator.com/item?id=47741812) · [HN on Astro routes](https://news.ycombinator.com/item?id=46647467) · [HN on sharing state between islands](https://news.ycombinator.com/item?id=43921678) · [HN on nesting islands](https://news.ycombinator.com/item?id=43945080)

Cloudflare acquired Astro in January 2026. Astro 7 shipped in mid 2026. The npm package is at 7.4 in December 2026. Astro remains framework-agnostic. Treat it as the default for content-heavy public sites with a few interactive React widgets.

## React Native and Expo: the shared core

React Native uses the same React package as the web. Components, hooks, context, Suspense, transitions and Actions behave the same way. What differs is the host. React Native renders native views instead of DOM nodes. There is no `<form>` element and no `action` prop on it. `useActionState`, `useOptimistic`, `useTransition` and `use` all work. They live in `react`, not `react-dom`.

The React Compiler also works on React Native. The [Expo guide](https://docs.expo.dev/guides/react-compiler/) shows that Babel is configured automatically from SDK 54 and that `eslint-config-expo` includes the compiler lint rules from SDK 55. Enable the compiler with the `reactCompiler` experiment flag in the app config. [The React Compiler and memoization](20-react-compiler-and-memoization.md) covers adoption.

The useful unit of sharing between web and native is the hook. Keep business logic and async state in hooks that import only from `react`. Keep rendering in platform files. Here is a favorite toggle with an optimistic update and rollback. Both a web button and a native `Pressable` can call it.

```ts
import { useOptimistic, useState, useTransition } from "react";

export function useFavorite(
  initial: boolean,
  save: (next: boolean) => Promise<void>,
) {
  const [saved, setSaved] = useState(initial);
  const [shown, setShown] = useOptimistic(saved);
  const [pending, startTransition] = useTransition();
  const [error, setError] = useState<string | null>(null);

  function toggle() {
    const next = !shown;
    setError(null);
    startTransition(async () => {
      setShown(next);
      try {
        await save(next);
        startTransition(() => setSaved(next));
      } catch {
        setError("Could not save. Try again.");
      }
    });
  }

  return { favorite: shown, pending, error, toggle };
}
```

The optimistic value shows at once. When the save succeeds, the committed state catches up inside a transition. When it fails, the transition ends and `useOptimistic` drops back to the saved value. The tested copy checks both paths with a web button in jsdom. The native screen is a few lines:

```tsx
function FavoriteButton({ jobId }: { jobId: string }) {
  const { favorite, pending, error, toggle } = useFavorite(false, (next) =>
    api.setFavorite(jobId, next),
  );
  return (
    <Pressable onPress={toggle} accessibilityState={{ selected: favorite, busy: pending }}>
      <Text>{favorite ? "Favorited" : "Favorite"}</Text>
      {error && <Text accessibilityRole="alert">{error}</Text>}
    </Pressable>
  );
}
```

The native snippet was not run. The scratch project has no React Native renderer.

Whether to use React Native at all is a separate question. In September 2026 Shopify announced a move from React Native back to Swift and Kotlin. The HN thread split along familiar lines. One commenter argued that React Native's single source of truth still matters. Nothing yet keeps two native codebases from drifting apart. Another defended web-based stacks for shipping fixes in about an hour, against App Store reviews that now take days. A third expected even a two-platform native app to share business logic in some common layer. The hook-first structure above is that layer. [HN on a single source of truth](https://news.ycombinator.com/item?id=49646769) · [HN on update speed](https://news.ycombinator.com/item?id=49644359) · [HN on shared business logic](https://news.ycombinator.com/item?id=49656507)

## Debugging walkthrough: the redirect loop after session expiry

Users report that the app "flashes and logs me out" after lunch. Some see the login page flicker repeatedly.

**Reproduce.** Sign in. In the API admin tool, expire the session. Click a link to `/jobs?status=done`.

**Observe.** The jobs loader calls the API. The API returns 401. `get` throws `UnauthorizedError`. The route's error component renders "GET /jobs failed". Nothing redirects to login. `beforeLoad` still sees the `user` resolved at startup. The context is stale. In the second variant, someone added a global handler that navigates to `/login` on any 401. The login page itself calls `/me` to check for an existing session. `/me` returns null. That part is fine. A login-page widget also calls a protected endpoint and gets a 401. The global handler navigates to `/login` again. The loop begins.

**Fix.** Treat a 401 as a session event, not a page error.

1. On `UnauthorizedError`, set the context user to null and call `router.invalidate()`. The guard then redirects once with the current location as `redirect`.
2. Never redirect to `/login` from a 401 that happened on `/login`. Make the handler check the current path.
3. Do not call protected endpoints from public routes.
4. After login, navigate to the validated `redirect` value. Accept only same-origin paths that start with `/`. An unvalidated redirect parameter is an open redirect.

**Prevent.** Add a test that starts signed in, makes the fake API return 401 and asserts a single navigation to `/login` with the right `redirect`. Count navigations with a router subscription. More than one is the loop.

## Review checklist

- The app type passes the SPA decision tests, or there is a written reason for the framework.
- The session is an HttpOnly cookie. No tokens in `localStorage`. The API enforces CSRF protection on writes.
- Every protected route sits under one guard. The API enforces auth independently.
- Search params are validated with a schema that has defaults and fallbacks.
- Loaders start fetches. Components read from the query cache. The router does not keep a second cache.
- Heavy screens load as separate chunks. Links preload on intent.
- A 401 clears the session once and redirects once. The post-login redirect accepts only same-origin paths.
- Tests cover the guard, search validation and lazy routes with a memory history.
- TanStack Start, Waku and other young frameworks are pinned. RSC features marked experimental are not on critical paths.
- Astro islands receive only serializable props and share state without React context.
- Shared web and native logic lives in hooks that import only from `react`.
