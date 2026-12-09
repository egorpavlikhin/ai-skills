# Server Components: the model, the boundary and when it pays

[Back to the guide](index.md)

## What this chapter covers

React Server Components (RSC) let some components run only on a server or at build time. Their output travels to the browser as a serialized tree. Client Components then fill in the interactive parts. This chapter explains that model in framework-neutral terms. It covers the `'use client'` boundary, what may cross it, how to read data safely, request-scoped caching with `cache` and `cacheSignal`, and rendering `<Context>` directly from a Server Component in React 19.3. It ends with decision tests and an honest look at the criticism.

Framework behavior lives elsewhere. Next.js caching, routing and deployment belong to [Next.js](12-nextjs.md). React Router's RSC support belongs to [React Router and Remix](13-react-router-and-remix.md). TanStack Start, Waku and Vite plugins belong to [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md). Mutations through `'use server'` have their own chapter: [Server Functions](10-server-functions.md). The security incidents around the RSC protocol are in [Security](24-security.md).

The handbook is an independent synthesis. It is not official React material. Where the text gives its own recommendation, it says so.

## The model in one page: two module graphs

An RSC app has two module graphs. The server graph starts at your route or page entry. Every module in it runs on the server. The client graph starts at each module marked with `'use client'`. That module and everything it imports is bundled for the browser. The [react.dev page on 'use client'](https://react.dev/reference/rsc/use-client) describes the directive as a boundary in the module dependency tree. It is not a flag on a single component.

Three consequences follow from that design.

- There is no directive for Server Components. A component is a Server Component when it is reached only through the server graph. The [React 19 release post](https://react.dev/blog/2024/12/05/react-19) calls out the common mistake of thinking `'use server'` marks Server Components. It marks Server Functions.
- A module can appear in both graphs. A `formatDate` helper imported by a server module and by a client module runs in both places. Only the directive decides where the graph splits.
- "Client Component" does not mean "client-side rendered". Client Components still render to HTML on the server during SSR. They then hydrate in the browser.

The naming confuses people. A March 2026 commenter called the labels misleading because they have nothing to do with SSR versus CSR. An October 2025 commenter who otherwise defended Next.js agreed the naming took long debate and still causes friction. The handbook's working vocabulary is simple. "Server Component" means code that never ships to the browser. "Client Component" means code that ships to the browser and may also prerender on the server. [HN on misleading names](https://news.ycombinator.com/item?id=47366341) · [HN on App Router naming](https://news.ycombinator.com/item?id=45758348)

What does the server send? It sends an RSC payload. That payload is a stream of serialized elements, props and references to client modules. The browser runtime turns client references into real components from the client bundle. It also places server-rendered output around them. A December 2025 commenter who contributes to React described Server Components as a componentized backend for frontend. The dependency between a piece of UI and its data becomes an import instead of a `fetch`. An October 2025 commenter framed the same idea from the other side. Web apps are distributed systems running on hostile clients. RSC makes that network boundary explicit in the component tree instead of hiding it. [HN on RSC as BFF](https://news.ycombinator.com/item?id=46139309) · [HN on the network boundary](https://news.ycombinator.com/item?id=45521076)

## What crosses the boundary

Props passed from a Server Component to a Client Component must be serializable. The [react.dev list of serializable types](https://react.dev/reference/rsc/use-client) includes primitives and globally registered symbols. It includes arrays, `Map`, `Set`, typed arrays, `Date`, plain objects, Promises and JSX. Functions may cross only when they are Server Functions. Class instances, null-prototype objects and ordinary functions are rejected.

The format is richer than JSON. An April 2025 commenter liked that `Date` and `Map` round-trip without extra code. That richness is also the reason the protocol needs a careful deserializer. [Security](24-security.md) covers the December 2025 flaws in it. [HN on the serialization format](https://news.ycombinator.com/item?id=43700076)

Treat every value that crosses as public. The payload is embedded in the HTML of the first response. It is fetched again on client navigation. Anyone can read it with "view source" or the network panel. The boundary is a publication step. It is not an internal function call.

JSX is the escape hatch for composition. A Client Component cannot import a Server Component. It can render one that it receives as `children` or as another prop. The server renders that subtree first. The client receives finished output in the slot. This pattern keeps a heavy server-only subtree inside an interactive shell such as a tab panel or a modal.

## Worked example: a profile page with a data access layer

The example shows a team directory. Members see colleagues in their own organization. Admins also see email addresses. Database rows contain a password hash and an MFA secret. Those fields must never reach the browser.

The design follows the "data access layer" approach that the [Next.js data security guide](https://nextjs.org/docs/app/guides/data-security) recommends for new projects. One server-only module reads the session. It queries the database and returns data transfer objects (DTOs). Components never touch the database client. A December 2025 commenter described the same layering in production: components call a DTO layer. The DTO layer calls the ORM. That commenter said the approach removed most API routes. Routes remained only for cases such as large async dropdowns. [HN on a DTO layer](https://news.ycombinator.com/item?id=46240719)

```ts
// dal.ts
import 'server-only';
import { cache } from 'react';
import { db, type UserRow } from './db';
import { getSession } from './session';

export type Viewer = { id: string; orgId: string; role: 'member' | 'admin' };

// One lookup per request, however many components ask for the viewer.
export const getViewer = cache(async (): Promise<Viewer | null> => {
  const session = await getSession();
  if (!session) return null;
  const row = await db.users.findById(session.userId);
  return row ? { id: row.id, orgId: row.orgId, role: row.role } : null;
});

export type ProfileDTO = { id: string; name: string; avatarUrl: string | null; email?: string };

// The only place that decides which user fields leave the server.
export function toProfileDTO(viewer: Viewer, row: UserRow): ProfileDTO {
  const dto: ProfileDTO = { id: row.id, name: row.displayName, avatarUrl: row.avatarUrl };
  const isSelf = viewer.id === row.id;
  const isOrgAdmin = viewer.role === 'admin' && viewer.orgId === row.orgId;
  if (isSelf || isOrgAdmin) dto.email = row.email;
  return dto;
}

export const getProfile = cache(async (userId: string): Promise<ProfileDTO | null> => {
  const viewer = await getViewer();
  if (!viewer) return null;
  const row = await db.users.findById(userId);
  if (!row || row.orgId !== viewer.orgId) return null;
  return toProfileDTO(viewer, row);
});
```

The Server Component reads a DTO and hands it to an interactive card.

```tsx
// ProfilePage.tsx (Server Component: no directive)
export async function ProfilePage({ userId }: { userId: string }) {
  const profile = await getProfile(userId);
  if (!profile) return <p>Not found.</p>;
  return <ProfileCard profile={profile} />; // a DTO, never the raw row
}

// ProfileCard.tsx
'use client';
import { useState } from 'react';
import type { ProfileDTO } from './dal';

export function ProfileCard({ profile }: { profile: ProfileDTO }) {
  const [showEmail, setShowEmail] = useState(false);
  return (
    <section aria-label={`Profile of ${profile.name}`}>
      <h2>{profile.name}</h2>
      {profile.email && (
        <button type="button" onClick={() => setShowEmail((s) => !s)}>
          {showEmail ? profile.email : 'Show email'}
        </button>
      )}
    </section>
  );
}
```

Notice what the design buys. Authorization lives next to the query. The DTO function is the single choke point for field exposure. Unit tests can exercise it without a server. The `type` import in the Client Component pulls no server code into the bundle. TypeScript erases it.

The tested copy of this example adds a small helper called `checkBoundaryProps`. It walks a value and reports anything React would reject at the boundary: functions, class instances and null-prototype objects. It also flags keys such as `passwordHash` and `token`. Run it on every DTO in unit tests. It turns a silent leak into a red test.

```ts
test('a member sees a colleague without email or secrets', async () => {
  setTestSession({ userId: 'u1' });
  const profile = await getProfile('u2');
  expect(profile).toEqual({ id: 'u2', name: 'Bob', avatarUrl: null });
  expect(checkBoundaryProps(profile)).toEqual([]);
});

test('boundary check flags raw rows, functions and class instances', () => {
  class Money { constructor(public cents: number) {} }
  const problems = checkBoundaryProps({ user: ada, onPick: () => {}, price: new Money(5), when: new Date() });
  expect(problems.map((p) => p.path)).toEqual([
    'props.user.passwordHash', 'props.user.mfaSecret', 'props.onPick', 'props.price',
  ]);
});
```

The helper approximates the documented rules. It is not React's own check. React's check happens at render time in the server runtime. Your test runs earlier and catches the secrets that React would happily serialize.

Why not rely on the experimental taint APIs instead? `experimental_taintObjectReference` and `experimental_taintUniqueValue` let you mark an object or a token as forbidden at the boundary. As of React 19.3 both are still available only in the experimental channel. The [react.dev taint reference](https://react.dev/reference/react/experimental_taintObjectReference) says so plainly. Next.js exposes them behind an experimental flag. The 2023 [Next.js security post](https://nextjs.org/blog/security-nextjs-server-components-actions) also notes that taint does not block derived values. A tainted token that is sliced or concatenated passes through. Our synthesis: use DTOs as the control and treat taint as an optional tripwire.

## Request-scoped caching with cache and cacheSignal

[`cache`](https://react.dev/reference/react/cache) memoizes a function for the lifetime of one server request. React clears it for every new request. The typical use is deduplication. Five components call `getViewer()` and the session lookup runs once.

The caveats matter in practice.

- Define the cached function at module level. Each call to `cache(fn)` creates a new cache. Calling `cache` inside a component gives every render its own empty cache.
- Arguments are compared by identity for objects. Pass IDs and other primitives. Two equal objects built in two components are two cache keys.
- Errors are cached too. A transient failure for one argument is rethrown to every caller in the same request.
- `cache` is for Server Components. It does not persist across requests. It is unrelated to a framework's data cache or CDN cache. [Next.js](12-nextjs.md) covers those layers.

React 19.2 added [`cacheSignal`](https://react.dev/reference/react/cacheSignal). It returns an `AbortSignal` that fires when the cache lifetime ends. That happens when rendering completes, is aborted or fails. Pass it to `fetch` and other cancellable work. A slow upstream call then stops when the user navigates away or the render errors.

```ts
const getForecast = cache(async (city: string): Promise<{ summary: string }> => {
  const res = await fetch(`https://weather.example.com/v1/${encodeURIComponent(city)}`, {
    // @types/react declares an empty CacheSignal interface. At runtime the value is an AbortSignal.
    signal: cacheSignal() as AbortSignal | null,
  });
  if (!res.ok) throw new Error(`Forecast failed: ${res.status}`);
  return res.json();
});
```

`cacheSignal()` returns `null` outside rendering. It also returns `null` in Client Components today. The docs warn that this may change. Write code that accepts either value. The type assertion in the example works around the current `@types/react` declaration. Remove it when the types catch up.

## Rendering Context from a Server Component (19.3)

Server Components cannot create or read Context. Before React 19.3 they also could not render a Context provider imported from a client module. Teams wrote a thin `'use client'` wrapper whose only job was to pass a prop into `<UserContext value>`. [React 19.3](https://react.dev/blog/2026/09/09/react-19-3) removes that wrapper. A Server Component can now import a context object from a `'use client'` module and render it directly.

```tsx
// viewer-context.tsx
'use client';
import { createContext, use } from 'react';

export type ViewerDTO = { id: string; name: string; role: 'member' | 'admin' };
export const ViewerContext = createContext<ViewerDTO | null>(null);

export function useViewer(): ViewerDTO {
  const viewer = use(ViewerContext);
  if (!viewer) throw new Error('useViewer must be used inside the signed-in layout');
  return viewer;
}

// SignedInLayout.tsx (Server Component)
export async function SignedInLayout({ children }: { children: ReactNode }) {
  const viewer = await getViewer();
  if (!viewer) return <p>Please sign in.</p>;
  const row = await db.users.findById(viewer.id);
  return (
    <ViewerContext value={{ id: viewer.id, name: row?.displayName ?? '', role: viewer.role }}>
      {children}
    </ViewerContext>
  );
}
```

The `value` crosses the boundary like any other prop. Build it as a small DTO. Do not pass the session object or the database row. Server Components further down still cannot call `useViewer()`. They should call `getViewer()` again. `cache` makes that second call free. [Component design](04-component-design.md) covers Context design in general.

## Keeping server code out of the client graph

The boundary prevents accidents only if the build enforces it. Two small packages do that work. `import 'server-only'` fails the build when a module is reachable from the client graph. `import 'client-only'` does the reverse. A December 2025 commenter on the React team explained that these markers act transitively up the import chain. A database module marked `server-only` cannot leak into a client bundle through some distant helper. Another commenter answered that the check feels like runtime behavior even though it fires at build time. You learn about it from a failed build instead of from the editor. Both points are fair. Put `server-only` at the top of the data access layer, the secrets module and any module that reads private environment variables. [HN on poison pills](https://news.ycombinator.com/item?id=46243214) · [HN on build-time checks](https://news.ycombinator.com/item?id=46273770)

A common failure runs the other way. Developers hit "you're importing a component that needs `useState`" and add `'use client'` at the top of the page. The error goes away. So does every benefit of Server Components on that route. A May 2025 commenter who later removed Next.js from a startup described exactly this drift. Many developers added `'use client'` everywhere to avoid surprises. A 2024 commenter described the security side of the same habit. Marking everything as client code makes the default "expose", and `server-only` helps only where someone remembered to add it. [HN on use client everywhere](https://news.ycombinator.com/item?id=43883821) · [HN on default exposure](https://news.ycombinator.com/item?id=41018420)

The handbook's rule of thumb: push `'use client'` down to leaves. A page stays a Server Component. Buttons, inputs and widgets with state become Client Components. When a whole subtree must be interactive, pass server-rendered parts into it as `children`.

## Debugging walkthrough: three boundary failures

### Failure 1: "Only plain objects can be passed to Client Components"

A developer passes an ORM entity or a `Decimal` price to a Client Component. The server render fails with an error about classes or plain objects. The cause is the serialization rule. Class instances cannot cross.

Fix it at the data layer. Map the entity to a DTO with primitive fields. Convert decimals to strings or integer cents. Avoid a generic `JSON.parse(JSON.stringify(row))` "fix". It silences the error and publishes every column. Add the DTO to `checkBoundaryProps` tests.

### Failure 2: a secret in the page source

A security review finds a password hash in production HTML. Nobody wrote code that renders it. The trail usually looks like this. A Server Component fetched `SELECT *`. It passed `user` to a Client Component that needed only `user.name`. The whole row was serialized into the payload.

Reproduce it. Load the page with JavaScript disabled and search the HTML for a known field name. Then open the network panel and repeat for a client navigation. The payload is fetched separately there. Fix it by narrowing the prop to a DTO. Then add a regression test on the DTO function. If the leaked field was a credential, rotate it. The value is in caches and logs you do not control. [Security](24-security.md) has a CI scan for secret-shaped strings in client output.

### Failure 3: "it works locally but the breakpoint never hits"

Server Components run in the server process, not in the browser. A breakpoint in browser DevTools on a Server Component file never fires. Attach a Node debugger to the framework's dev server instead. Use `console.log` with care. Server logs appear in the terminal. React replays some server logs into the browser console in development. That replay makes it easy to forget where the code actually ran. A December 2025 commenter could not find a way to set breakpoints in RSC code inside Next.js at all. The commenter blamed vendored dependencies and a complex build. Budget time for this when you adopt a framework. Learn its server debugging story before an incident forces you to. [Debugging](19-debugging.md) covers owner stacks and server logs in more depth. [HN on RSC debugging](https://news.ycombinator.com/item?id=46240134)

## When RSC fits and when it does not

The strongest argument for RSC is about waterfalls and bytes. An April 2026 commenter put the waterfall point simply. Without RSC, the browser must download and run the bundle before it can even ask for data. With RSC, the database queries start when the first request arrives. Another April 2026 commenter described a data visualization rendered on the server. Only small interactive pieces shipped to the browser. The charting library never entered the bundle. [HN on starting data work early](https://news.ycombinator.com/item?id=47761961) · [HN on shipping less JavaScript](https://news.ycombinator.com/item?id=47764290)

The skeptics have concrete objections too. In the same April 2026 thread, a commenter asked why work should move from capable laptops and phones to a small cloud instance. The commenter also asked why a formatting change should cost a server round trip. A June 2025 commenter argued that RSC is pure overhead when an organization already runs an API for several clients such as mobile apps and partners. A December 2025 commenter thought RSC suits landing pages, e-commerce and content. That commenter saw little benefit for the "app" part of most products. [HN on server cost](https://news.ycombinator.com/item?id=47761870) · [HN on existing APIs](https://news.ycombinator.com/item?id=44151415) · [HN on over-adoption](https://news.ycombinator.com/item?id=46240602)

An April 2026 commenter offered a placement rule that cuts through much of this. Render HTML where the data lives. Data in a hosted database renders on the server. Data that exists only on the device renders on the client. The handbook turns that idea into decision tests. [HN on rendering where data lives](https://news.ycombinator.com/item?id=47765429)

RSC tends to pay when most of these hold:

1. Most data lives in server-side stores that the web app can query directly.
2. First load and bundle size matter, as on public pages, stores and documentation.
3. Large dependencies render static output: Markdown, syntax highlighting, charts and date libraries.
4. One team owns both the UI and the data access for this app.
5. You can run and operate a Node or edge server, or your host does it for you.

RSC tends to cost more than it returns when most of these hold:

1. The app is a long-lived, highly interactive tool such as an editor, a dashboard with live data or an offline-first app.
2. A separate API already serves several clients. The web app is one consumer among many.
3. You deploy only static files, or your security team will not run a JavaScript server.
4. The team has little server experience and no time to learn a framework's server debugging and caching model.
5. You need framework independence. RSC in practice means choosing a framework or bundler plugin.

Mixed answers are normal. Many apps keep the shell, navigation and read-heavy pages as Server Components. They hand the dense interactive views to a client-side data library such as TanStack Query. [Data fetching and server state](06-data-fetching-and-server-state.md) covers that combination. [Choosing an architecture](11-choosing-an-architecture.md) compares RSC with SPAs, islands and htmx at the app level.

Frameworks also differ in how much of the tree they make server-first. An April 2026 commenter contrasted the Next.js App Router with TanStack Start. Next.js makes the tree server-first and asks you to opt into client code. TanStack Start treats RSC output as data that the client can fetch and cache like any other response. Pick the framework whose default matches your answer to the decision tests. [HN on server-first and isomorphic-first](https://news.ycombinator.com/item?id=47761935)

## The critique, taken seriously

HN criticism of RSC clusters around three themes. Each one has a practical response.

**Complexity of the mental model.** A December 2025 commenter found it hard to look at a file and know where its code runs. That commenter also noted that the model requires a deep serialization RPC layer that stays opaque to developers. This is a real cost. The mitigation is discipline at the boundary. Keep `'use client'` at leaves. Keep data access in one server-only module. Give the team a two-sentence vocabulary for "server" and "client". [HN on where code runs](https://news.ycombinator.com/item?id=46237795)

**Debugging and observability.** Server and client errors surface in different consoles. Server Function calls are harder to read in the network panel than plain JSON endpoints. Plan for server-side tracing from day one. Know how your framework attaches stack traces. [Debugging](19-debugging.md) and [Build and delivery](23-build-and-delivery.md) cover the tooling.

**Coupling to frameworks.** The React docs state that the bundler-facing RSC APIs do not follow semver within 19.x. Frameworks are told to pin an exact React version. In practice you adopt RSC through a framework and accept its release cadence. A May 2026 commenter argued that critics should separate React from RSC and Next.js. That commenter found React with Vite simple and stable. That separation is useful in architecture reviews. "We use React" and "we use RSC" are different commitments with different upgrade risks. [HN on React without RSC](https://news.ycombinator.com/item?id=48275085)

Positive production reports exist as well. A December 2025 commenter who had used React since its first release said RSC removed most of the REST and GraphQL plumbing that used to dominate frontend work. That commenter relied on only a couple of small helper libraries. The pattern in the positive reports is consistent. The authors own the backend and the frontend. Their data sits close to the web server. [HN on avoiding API plumbing](https://news.ycombinator.com/item?id=46239616)

The security record is the most serious critique. The December 2025 flaws were in the deserializer that handles Server Function requests. They affected apps that never wrote a Server Function. The React team's position is that the boundary design is sound and the bugs were in the protocol implementation. Even so, adopting RSC means running a server that parses a complex wire format from anonymous clients. Patch it like you patch any internet-facing parser. [Security](24-security.md) walks through the incident and the response.

Our synthesis: RSC is a strong tool for read-heavy, server-data-heavy web apps owned by one team. It is a poor default for highly interactive tools and for apps that sit behind a shared API. The cost is mostly operational. You take on server debugging, framework coupling and a security surface that needs prompt patching.

## Review checklist

- Can every reviewer say which graph a file belongs to? Is `'use client'` placed at interactive leaves rather than at page roots?
- Does every Server Component read data through a server-only data access layer that returns DTOs?
- Do DTO functions have unit tests that assert the exact output shape and run a boundary check for secret keys?
- Is nothing passed to a Client Component that the user should not read in page source?
- Are `cache` wrappers defined at module level with primitive arguments? Is the team aware that errors are cached for the request?
- Do long upstream calls receive `cacheSignal()` so they stop when the render ends?
- Are Context values rendered from Server Components small DTOs rather than session objects?
- Are `server-only` markers on the data layer, secret readers and private environment access?
- Has the team practiced attaching a debugger to the server process of its framework?
- Did the team apply the decision tests above? Is the reason for choosing or skipping RSC written down?
- Is the RSC runtime (framework and `react-server-dom-*` packages) on the security patch watch list from [Security](24-security.md)?
