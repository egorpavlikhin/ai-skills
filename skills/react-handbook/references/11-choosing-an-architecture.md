# Choosing an architecture

[Back to the guide](index.md)

## What this chapter decides

This chapter helps you pick the shape of a React application before you pick its libraries. The shape decides where HTML is produced. It decides which code runs on a server and which code ships to the browser. It also decides who carries a pager when the server misbehaves. Those choices are expensive to reverse. Library choices inside one shape are cheap by comparison.

The options covered here are a client single-page app (SPA), a server-first app built on React Server Components (RSC), a server-rendered app with route loaders, a multi-page site with islands of React, server-rendered HTML with small enhancements in the style of htmx, and an embedded widget. The chapter does not teach the RSC model itself. Read [Server Components](09-server-components.md) and [Server Functions](10-server-functions.md) for that. Framework specifics live in [Next.js](12-nextjs.md), [React Router and Remix](13-react-router-and-remix.md) and [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md). The question of whether to use React at all belongs to [React and its alternatives](27-react-and-its-alternatives.md).

Hacker News disagreement on this topic was loud through 2025 and 2026. Most of it is two groups describing different products. A team that builds a stateful dashboard and a team that builds a product catalog will both be right about their own case. The aim here is to name the conditions under which each position holds. Then you can test your project against those conditions instead of against the loudest comment.

## The options on one page

| Shape | Who renders first HTML | JavaScript shipped | Runtime server for UI | Typical tools in late 2026 |
|---|---|---|---|---|
| Client SPA | Browser | Whole app, split by route | None. Static files on a CDN | Vite, TanStack Router or React Router, TanStack Query |
| Server-first RSC | Server on each request or at build | Client Components only | Node or an adapter platform | Next.js App Router, React Router RSC, TanStack Start with RSC, Waku |
| SSR with loaders | Server, then hydration of the whole route | Whole route tree | Node or an edge runtime | React Router framework mode, TanStack Start |
| Static site with islands | Build step | Only the islands you mark | None for static pages | Astro with React islands |
| Server HTML plus sprinkles | Your existing backend | Small scripts, htmx, or a few React islands | Your existing backend | Rails, Django, Laravel, ASP.NET with htmx or React islands |
| Embedded widget | Browser, inside a host page | One self-contained bundle | None for the UI | Vite library build, shadow DOM |

Two facts from the official docs frame the table. First, react.dev recommends a framework for new apps. The same page notes that the listed frameworks can also produce a client-only SPA or a static site deployed without a server. Second, react.dev keeps a separate guide for building from scratch with a bundler such as Vite. Neither page forces a server on you. [react.dev on creating a React app](https://react.dev/learn/creating-a-react-app) · [react.dev on building from scratch](https://react.dev/learn/build-a-react-app-from-scratch)

## The disagreement, stated fairly

### The strongest case for a client SPA

The best SPA argument is about session length. A July 2025 commenter put it plainly. An SPA is worth its upfront bundle when users stay in the app for a long time. The first load is large. After that every interaction is a small data request. The bundle sits in the browser cache across visits. Page transitions are a side benefit and not the point. [HN on SPAs and long sessions](https://news.ycombinator.com/item?id=44688842)

A second argument is about state that does not map to pages. Another July 2025 comment listed nested tabs, modals, linked selects that load options on demand, and charts that refetch as the user filters. It also noted that access control was easier to enforce at the API than in mixed server HTML. A third commenter described a React SPA of more than 500 components across about 30 views. The bundle was large. The customers used fast machines on fast networks and the bundle was cached after the first visit. The team valued a clean split between frontend and backend roles. [HN on complex client state](https://news.ycombinator.com/item?id=44689915) · [HN on a large SPA with cached bundles](https://news.ycombinator.com/item?id=44698194)

The operational argument may matter most. A static SPA has no UI server. It deploys to a bucket and a CDN. The backend can be any language. A September 2025 commenter who ran a SaaS on Next.js for four and a half years said the product never needed server rendering. The marketing site was static and the app was client rendered. The team was moving the app to a client router. A June 2025 commenter recommended Vite, a static host and TanStack Query against any backend. That commenter had run the setup for more than ten years. [HN on a SaaS that never needed SSR](https://news.ycombinator.com/item?id=45102103) · [HN on Vite plus static hosting](https://news.ycombinator.com/item?id=44262956)

### The strongest case for server-first React

The best RSC argument is not about first paint. A December 2025 comment described Server Components as a backend for frontend split into components. Each piece of UI declares the server work that prepares its data. The link is an import rather than a fetch to a hand-designed endpoint. The view model and the storage model can differ without a REST or GraphQL layer in between. Another December 2025 commenter said RSC was the first stack that let them skip designing endpoints by default. That had been the main source of frontend overhead before. [HN on RSC as a component BFF](https://news.ycombinator.com/item?id=46139309) · [HN on skipping API design with RSC](https://news.ycombinator.com/item?id=46239616)

Bundle cost is the second argument. An April 2026 commenter rendered a data visualization on the server with a heavy charting library. Only the small interactive parts shipped to the browser. The page looked like ordinary component nesting. An October 2025 reply made the escape hatch point. A `'use client'` boundary lets any subtree behave like classic React. The server-first default does not trap a page in server rendering. [HN on server-rendered visualization](https://news.ycombinator.com/item?id=47764290) · [HN on sliding back to client components](https://news.ycombinator.com/item?id=45524242)

A third argument is location. An April 2026 commenter said they render HTML wherever the data lives. Data in a hosted database gets rendered on the server. Data that only exists on the device gets rendered in the browser. The same commenter did not think RSC reduced complexity in practice. The heuristic still holds without RSC. [HN on rendering near the data](https://news.ycombinator.com/item?id=47765429)

### The strongest case for HTML first

The HTML-first camp says most products are documents and forms. A May 2025 commenter argued that first paint and search ranking still favor markup from the server. Rails with Turbo, htmx, Phoenix LiveView and RSC all start from that baseline. Many dashboards and CRUD apps do not need a client router or a global store. A July 2025 reply to an anti-SPA essay agreed on a narrower point. Marketing sites, blogs and landing pages should not be SPAs. [HN on SSR as the baseline](https://news.ycombinator.com/item?id=43881502) · [HN on SPAs and marketing sites](https://news.ycombinator.com/item?id=44690468)

Astro gives this camp a React-friendly tool. Astro renders every component to HTML at build time by default. A component becomes interactive only when you add a `client:*` directive. A June 2025 commenter who moved from Next.js to Astro said it used React the way it was meant to be used. React became an interactive layer on top of HTML. In April 2026 another developer moved landing pages from Next.js to Astro. The static pages had cost more to host than the app database. Cloudflare announced in January 2026 that it was acquiring Astro. [Astro on islands](https://docs.astro.build/en/concepts/islands/) · [HN on moving from Next.js to Astro](https://news.ycombinator.com/item?id=44256250) · [HN on moving landing pages to Astro](https://news.ycombinator.com/item?id=47687544) · [Astro on joining Cloudflare](https://astro.build/blog/joining-cloudflare/)

### What the htmx debate actually shows

htmx 4.0 shipped in 2026 and the threads around it repeat a stable pattern. An August 2026 commenter called Django, Postgres, htmx and Alpine a strong default when you are not sure you need React. The same thread had a team moving from htmx to React. That commenter said htmx has many good lanes. Building something that behaves like an SPA is not one of them. [htmx](https://htmx.org/) · [HN on Django with htmx as a default](https://news.ycombinator.com/item?id=49482074) · [HN on htmx and SPA-like apps](https://news.ycombinator.com/item?id=49485092)

The most useful comment in that thread came from a consultant who builds line-of-business apps. Every project grew. A typical request was to reorder and hide columns in every table with preferences saved per table. Requests like that cut across pages. The consultant chose a full client framework up front to avoid a rewrite when scope grew. A December 2025 developer reported a different pressure. After a year on Flask, htmx and Alpine, they rewrote the frontend in React with TanStack Query and generated API hooks. Their coding assistants handled the React patterns far better than the htmx glue. [HN on scope growth in business apps](https://news.ycombinator.com/item?id=49487279) · [HN on the LLM cost of htmx glue](https://news.ycombinator.com/item?id=46315756)

### Where the sides really differ

Read together, the threads disagree on six conditions. Most arguments go away once you know them for your project.

1. **Who must see the first HTML.** Crawlers, link unfurlers and first-time visitors on slow phones need server HTML. Logged-in staff on office machines do not.
2. **Session length.** Long sessions amortize a large bundle. Short visits pay the full cost each time.
3. **Where the state lives.** State that lives in a database favors server rendering. State that lives on the device favors client rendering. Collaborative real-time state favors a client with a socket.
4. **How much the UI behaves like a tool.** Canvases, editors and live grids want a client runtime. Documents and forms do not.
5. **Who runs the server.** Server rendering in React means a JavaScript runtime in production. Someone must patch it, scale it and debug it at 3 a.m.
6. **How fast scope will grow.** A product with a fixed roadmap can stay minimal. A consultancy product that customers keep extending needs headroom.

Our synthesis: the first and fifth conditions decide more cases than any other. If nobody outside the login needs HTML and nobody wants to run Node, the SPA wins by default. If public pages must rank and the team already runs Node well, a server-rendering framework wins by default. The remaining conditions adjust the choice inside those two branches.

## Next.js or Vite plus a router

This is the most common concrete form of the decision in 2026. The two options differ in what they assume about your server.

Next.js App Router assumes a server-first model. Server Components are the default. Data fetching, caching and mutation APIs are built around that default. You gain streaming, partial prerendering and colocated server data. You also take on a runtime to operate and a caching model to learn. [Next.js](12-nextjs.md) covers those costs in detail. A September 2025 commenter gave a narrow fit test. The full Next.js stack fits a global consumer product where edge latency matters. It fits a team willing to pay a premium host. It fits a product with no background job processing that would push hosting elsewhere. Outside those conditions the commenter recommended a Vite SPA or classic server rendering. [HN on when Next.js fits](https://news.ycombinator.com/item?id=45100515)

Vite plus a client router assumes nothing about your server. TanStack Router and React Router in data mode both give typed or loader-based routes with code splitting. TanStack Query handles server state. The API lives wherever your team already writes APIs. A September 2025 reply in the same thread said to write the API in a backend framework suited to it and keep the frontend in TypeScript. [HN on decoupled SPAs](https://news.ycombinator.com/item?id=45100840) · [TanStack Router](https://tanstack.com/router/latest) · [React Router modes](https://reactrouter.com/start/modes)

The middle ground matters. React Router framework mode and TanStack Start give server rendering with explicit route loaders. They do not make the whole tree server-first. Both can render some routes on the server and leave others client-only. Railway moved its dashboard, canvas and marketing site off Next.js in April 2026 for this reason. The product was overwhelmingly client side with websockets everywhere. The team kept server rendering for marketing pages, the changelog and careers. Everything else stayed client rendered. Railway had been on the Pages Router with webpack. An April 2026 commenter argued that much of the reported build speedup came from leaving webpack rather than Next.js. [Railway on leaving Next.js](https://blog.railway.com/p/moving-railways-frontend-off-nextjs) · [HN on webpack versus Turbopack build times](https://news.ycombinator.com/item?id=47687892)

Next.js can also act as an SPA shell through static export. That path has limits. Dynamic routes need `generateStaticParams` at build time. Proxy, Server Actions, rewrites, image optimization with the default loader and ISR are unsupported. Cache Components are not yet supported with static export. A July 2025 commenter gave up on a static Next.js build inside a Capacitor app for this reason. Others work around the limit with query parameters instead of path segments. The option works when the route list is known or query strings are acceptable. [Next.js on static exports](https://nextjs.org/docs/app/guides/static-exports) · [HN on static export and dynamic paths](https://news.ycombinator.com/item?id=44509380)

## Context by context

### Auth-gated dashboards

Most internal tools and B2B SaaS screens sit behind a login. Search engines never index them. Users stay for long sessions on reasonable hardware. Data is per user and changes often. Each fact points toward a client SPA with a server-state cache. Server rendering buys little here. A server render of a per-user dashboard cannot be shared through a CDN. A client render with a cached bundle and a skeleton screen is often just as fast after the first visit.

RSC becomes reasonable for a dashboard in two cases. One is a team that already operates Node and wants to skip API design for many read-heavy screens. The other is a dashboard that leans on heavy libraries for rendering that can run on the server, such as charts, Markdown or syntax highlighting. In both cases measure the navigation latency. Each server round trip on navigation is a cost that a client cache avoids. Next.js 16.3 added Instant Navigations and Partial Prefetching to address that cost. Treat the improvement as something to verify on your own screens. [Next.js 16.3 release notes](https://nextjs.org/blog/next-16-3)

### Content and marketing sites

Content sites invert every dashboard fact. Visitors arrive from search with cold caches. They read one or two pages. Crawlers and social unfurlers need full HTML. Most pages are the same for every visitor. A static build with islands fits this best. Astro is the common React-compatible choice. Next.js with prerendered routes is also reasonable when the site shares components and a team with a Next.js app.

Keep marketing and product apart when their needs differ. Several teams in 2026 ran a static marketing site and a client-rendered app on separate deployments. A shared design system package kept them consistent. An April 2026 commenter consolidated a Next.js landing site and a TanStack Router SPA into a single TanStack Start app. That is also reasonable when one team owns both and the framework can mix static and client routes. [HN on consolidating landing and app](https://news.ycombinator.com/item?id=47687001)

### Offline-capable apps

Offline use is the clearest case for a client app. The code and the data must already be on the device when the network disappears. Server Components and server HTML cannot render without a server. Build a client app with a service worker for the shell. Store working data in IndexedDB. Queue mutations with idempotency keys and replay them on reconnect. A framework can still prerender public pages around the app. The offline screens themselves must work from the client bundle alone. Decide early whether conflicts resolve by last write wins or by merging. That decision drives the data model more than the UI library does. [Data fetching and server state](06-data-fetching-and-server-state.md) covers the cache side.

### Embedded widgets

A widget runs inside a page you do not control. The host may run another React version or none. The host CSS will leak into your markup unless you isolate it. Ship one bundle that includes React. Mount it into a shadow root. Expose a small imperative API for mount, update and unmount. Never rely on globals from the host page. Keep the bundle small. React DOM is the bulk of it. Preact with its compatibility layer is a common substitution when size matters more than full React parity. Test that substitution with your real components. Server rendering is irrelevant here. The host page already rendered.

```tsx
// widget.tsx: host pages call mountFeedbackWidget from a script tag.
type WidgetProps = { apiBase: string; productId: string };

function FeedbackWidget({ apiBase, productId }: WidgetProps) {
  const [sent, setSent] = useState(false);
  async function send(formData: FormData) {
    await fetch(`${apiBase}/feedback`, {
      method: 'POST',
      body: JSON.stringify({ productId, text: formData.get('text') }),
      headers: { 'content-type': 'application/json' },
    });
    setSent(true);
  }
  if (sent) return <p role="status">Thanks for the feedback.</p>;
  return (
    <form action={send}>
      <label htmlFor="fb-text">Feedback</label>
      <textarea id="fb-text" name="text" required />
      <button>Send</button>
    </form>
  );
}

const CSS = `:host { all: initial; font: 14px system-ui, sans-serif; } form { display: grid; gap: 8px; }`;

export function mountFeedbackWidget(host: HTMLElement, props: WidgetProps) {
  const shadow = host.shadowRoot ?? host.attachShadow({ mode: 'open' });
  const style = document.createElement('style');
  style.textContent = CSS;
  const container = document.createElement('div');
  shadow.replaceChildren(style, container);
  const root = createRoot(container);
  root.render(<FeedbackWidget {...props} />);
  return {
    update(next: WidgetProps) { root.render(<FeedbackWidget {...next} />); },
    unmount() { root.unmount(); shadow.replaceChildren(); },
  };
}
```

The `id` on the textarea is safe because each shadow root has its own ID scope. Two widgets on one host page do not collide. The `:host { all: initial }` rule stops inherited host styles such as font size and color from reaching the widget. The test for this example checks that the textarea is absent from the light DOM and that submission calls the API. Portals for menus and dialogs need care in a shadow root. Point them at a container inside the shadow root rather than `document.body`. Otherwise they render outside your styles.

### Teams with or without Node on the server

Server rendering in React needs a JavaScript runtime. That is true for RSC, for loader frameworks and for plain SSR. If your backend is Java, .NET, Python, Go or Ruby, adding Node means a second runtime to deploy, monitor and patch. The December 2025 RSC remote code execution vulnerability showed the cost of that runtime surface. Teams that ran React only in the browser were not exposed to it. See [Security](24-security.md) for the incident and its follow-ups.

A team without Node has three good options. The first is a static SPA against the existing API. The second is server HTML from the existing backend with React islands or htmx where needed. The third is a static site generator for public pages. A static generator needs Node only at build time. An October 2025 commenter kept client-only apps on Vite with a router and left the server side to Spring Boot or FastAPI. Node had never felt natural to that team on the server. [HN on Vite with a Java or Python backend](https://news.ycombinator.com/item?id=45756345)

A team that already runs Node well has more room. A server-rendering framework is then an ordinary service. The question becomes whether its rendering model fits the product. That question is the rest of this chapter.

## Decision worksheet

Answer each question for the product as it will look in eighteen months. Write the answer and one sentence of evidence. A design review should challenge the evidence rather than the conclusion.

| # | Question | Answer pushes toward |
|---|---|---|
| 1 | Which pages must return useful HTML without running JavaScript? | Any public page: server or static HTML for those pages |
| 2 | What share of screens sit behind a login? | Most: client rendering is cheap and safe |
| 3 | How long is a typical session? | Long: SPA bundle amortizes. Short: ship less JS |
| 4 | Where does the state of record live? | Database: render near it. Device: render on device |
| 5 | Is the UI a document, a form, or a tool? | Tool: client runtime. Document: HTML first |
| 6 | Must it work offline? | Yes: client app with a service worker |
| 7 | Does it run inside other people's pages? | Yes: embedded widget in a shadow root |
| 8 | Who will operate a Node runtime in production? | Nobody: no runtime server rendering |
| 9 | Does a backend already render HTML? | Yes: add islands or htmx before adding a framework |
| 10 | How likely is scope growth into tool-like features? | High: keep headroom for a client runtime |
| 11 | What do your coding assistants generate reliably? | Favor mainstream patterns the team can review |
| 12 | What must be true for you to reverse this choice? | Write it down now |

The worksheet also exists as a small typed function. Use it to make assumptions explicit in a design document. The function is a conversation starter and not an oracle.

```ts
export type Answers = {
  publicPagesNeedSeo: boolean;
  authGatedShare: 'none' | 'some' | 'most';
  sessionLength: 'short' | 'long';
  interactivity: 'documents' | 'forms' | 'rich-client';
  offlineRequired: boolean;
  embeddedInThirdPartyPages: boolean;
  teamRunsNodeInProduction: boolean;
  existingServerRendersHtml: boolean;
};

export type Architecture =
  | 'static-or-islands' | 'server-html-plus-sprinkles' | 'vite-spa'
  | 'rsc-framework' | 'ssr-framework-loaders' | 'embedded-widget';

export function recommend(a: Answers): { primary: Architecture; alsoConsider: Architecture[]; reasons: string[] } {
  const reasons: string[] = [];
  if (a.embeddedInThirdPartyPages) {
    reasons.push('The UI runs inside pages you do not control. Ship one isolated bundle.');
    return { primary: 'embedded-widget', alsoConsider: [], reasons };
  }
  if (a.offlineRequired) {
    reasons.push('Offline use needs the code and data on the device. A client app is the base.');
    return { primary: 'vite-spa', alsoConsider: a.publicPagesNeedSeo ? ['static-or-islands'] : [], reasons };
  }
  if (a.interactivity === 'documents' && a.authGatedShare === 'none') {
    reasons.push('Content with little interaction. HTML first, JavaScript only where needed.');
    return { primary: 'static-or-islands', alsoConsider: ['rsc-framework'], reasons };
  }
  if (a.existingServerRendersHtml && a.interactivity !== 'rich-client') {
    reasons.push('A backend already renders HTML. Add interactivity where it is missing.');
    return { primary: 'server-html-plus-sprinkles', alsoConsider: ['vite-spa'], reasons };
  }
  if (a.authGatedShare === 'most' && !a.publicPagesNeedSeo) {
    reasons.push('Most screens sit behind login. Search engines never see them.');
    if (a.sessionLength === 'long') reasons.push('Long sessions amortize the initial bundle.');
    return { primary: 'vite-spa', alsoConsider: a.teamRunsNodeInProduction ? ['ssr-framework-loaders'] : [], reasons };
  }
  if (!a.teamRunsNodeInProduction) {
    reasons.push('Nobody will run a JavaScript server. Keep the frontend static.');
    return {
      primary: a.publicPagesNeedSeo ? 'static-or-islands' : 'vite-spa',
      alsoConsider: a.publicPagesNeedSeo ? ['vite-spa'] : [],
      reasons,
    };
  }
  reasons.push('Public pages need server HTML and the team will operate a Node runtime.');
  if (a.interactivity === 'rich-client') {
    reasons.push('Heavy client state favors explicit loaders over server-first rendering.');
    return { primary: 'ssr-framework-loaders', alsoConsider: ['rsc-framework'], reasons };
  }
  return { primary: 'rsc-framework', alsoConsider: ['ssr-framework-loaders'], reasons };
}
```

The order of the checks encodes priorities. Embedding and offline are hard constraints. They come first because no other answer can override them. Existing server HTML comes before the SPA branch because adding islands to a working backend is the cheapest change. The tests pin both worked decisions below. They also pin one counterfactual: the same catalog with no Node owner stays static.

## Worked decision 1: a dispatch console for field service

**Context.** A company schedules technicians for equipment repair. Dispatchers work an eight-hour shift in one browser tab. The console shows a map, a drag-and-drop schedule grid and a live job feed over a websocket. Every screen requires login. The backend is a .NET API owned by a separate team. The frontend team has four people. Nobody runs Node in production today. The technicians' mobile app is out of scope here. [The field service case study](28-case-study-field-service-app.md) follows a related app end to end.

**Answers.** No public pages need HTML. All screens are gated. Sessions are long. The UI is a tool with heavy client state. Offline is not required for dispatchers. No embedding. No Node owner. No server-rendered HTML exists.

**Decision.** A Vite SPA with TanStack Router and TanStack Query. The API stays in .NET. The build deploys to a CDN with immutable hashed assets and a short-lived `index.html`. The login page is part of the SPA. The marketing site already exists elsewhere and is unaffected.

**Alternatives rejected.** Next.js was rejected on condition five. It would add a Node service for no audience that needs server HTML. The team would also need to learn a caching model for data that is live and per user. htmx was rejected on condition four. The schedule grid and map share selection state that does not map to HTML fragments.

**What would reverse it.** A public job status page for end customers with a shareable link. That page should be server-rendered for unfurling. The team would then build that one page in the existing .NET backend or on a static host. The SPA would not change.

**Risks to manage.** Initial bundle size on the dispatcher machines. Route-level code splitting keeps the map library out of the login route. Stale data after a long idle period. TanStack Query refetches on window focus and the websocket invalidates jobs by ID. Version skew after a deploy. Hashed chunks stay on the CDN for a week so an open tab can still lazy-load routes from the old build.

## Worked decision 2: a public parts catalog with ordering

**Context.** A distributor sells 80,000 spare parts. Buyers find parts through search engines and part numbers. Product pages must load fast on mobile networks and unfurl in chat apps. Logged-in buyers see contract prices and can place orders. The company has a Node team that already runs two Node services with on-call rotation. Catalog data changes a few times a day. Prices for logged-in buyers vary per contract.

**Answers.** Public pages must return full HTML. Some screens are gated. Sessions are short for anonymous visitors and moderate for buyers. The UI is mostly documents and forms. No offline need. No embedding. A Node owner exists. No server-rendered HTML exists today.

**Decision.** A server-first framework with Server Components. Next.js App Router with Cache Components is the default candidate because it is the most documented RSC implementation. Product content is cached and tagged per part. Contract prices render at request time inside a Suspense boundary. The cart uses Client Components with Actions. Search results stream. The quantity picker and the part comparison table are the only heavy client islands.

**Alternatives considered.** Astro with React islands fits the anonymous catalog very well. It fits the logged-in pricing and ordering less well. A static build of 80,000 pages also needs a strategy for incremental rebuilds. React Router framework mode or TanStack Start are reasonable second choices. Choose one of them if the team prefers explicit loaders and wants to avoid the Next.js caching model. A Vite SPA was rejected on condition one. Product pages would need prerendering anyway.

**What would reverse it.** Discovering that the team cannot operate the framework's runtime at the needed reliability. A second trigger is upgrade churn that consumes more than a sprint per quarter. [Next.js](12-nextjs.md) lists the signals to watch.

**Risks to manage.** Per-user data leaking into a shared cache. Contract prices must never be read inside a cached scope. Authorization must happen in the data layer and in every Server Function. Read [Server Functions](10-server-functions.md) and [Security](24-security.md) before launch.

## Adding React to server-rendered HTML

Many teams in the "server HTML plus sprinkles" row already have a backend that renders pages. They need a few interactive widgets. Full framework adoption is not required. Mount React into marked elements and leave the rest of the page to the server.

```tsx
import { createRoot, type Root } from 'react-dom/client';
import type { ComponentType } from 'react';

// Server HTML marks interactive spots:
// <div data-island="QuantityPicker" data-props='{"sku":"A1","max":5}'></div>
export type IslandRegistry = Record<string, ComponentType<any>>;

export function mountIslands(scope: ParentNode, registry: IslandRegistry): () => void {
  const roots: Root[] = [];
  for (const el of scope.querySelectorAll<HTMLElement>('[data-island]')) {
    if (el.dataset.mounted === 'true') continue; // a rescan after an htmx swap must not double-mount
    const name = el.dataset.island!;
    const Component = registry[name];
    if (!Component) {
      console.warn(`No island registered for "${name}"`);
      continue;
    }
    const props = el.dataset.props ? JSON.parse(el.dataset.props) : {};
    const root = createRoot(el);
    root.render(<Component {...props} />);
    el.dataset.mounted = 'true';
    roots.push(root);
  }
  return () => {
    for (const root of roots) root.unmount();
  };
}
```

Each island is a separate React root. Islands do not share context. Share state through the URL, through a small store module or through form fields that the server reads on submit. The quantity picker in the tested example writes a hidden input. The server-rendered form submits the value with no client-side API call. Escape JSON in `data-props` on the server with your template engine's attribute escaping. Never interpolate user text into the attribute raw.

The guard on `data-mounted` matters when htmx or Turbo swaps part of the page. Call `mountIslands` on the swapped fragment after each swap. Unmount roots whose elements were removed. Otherwise their effects and subscriptions keep running against detached DOM.

## Failure walkthrough: reversing the wrong choice

Wrong architecture choices rarely fail on day one. They fail as friction that accumulates. Here are the two common failures and their recovery paths.

**The SPA that needed public HTML.** A team ships a dashboard as a Vite SPA. A year later sales wants public share links for reports. The links must unfurl in Slack with a title and a preview image. The SPA returns an empty shell to the unfurler. The cheap fix is a tiny server route that renders only the meta tags for share URLs. That route can live in the existing backend. The SPA keeps working for humans. If many public pages appear, move only those routes to a framework. React Router framework mode and TanStack Start can render chosen routes on the server and leave the rest client-only. A full rewrite is rarely needed.

**The server-first app that fought client state.** A team builds a collaborative editor on the App Router because it was the default template. Navigations remount client trees. Websocket state is lost. Server and client caches disagree after mutations. An October 2025 thread about a year on the App Router described this pain in detail. A commenter there agreed that remounting after Server Component loads was the most frustrating part. A March 2026 team write-up reported runaway memory in production and local dev startups of ten seconds or more. That team migrated with a strangler pattern. A reverse proxy routed one dashboard at a time to the new TanStack Start app. The highest-friction screens moved first. [HN on remounts after Server Component loads](https://news.ycombinator.com/item?id=45756271) · [HN on a strangler migration off Next.js](https://news.ycombinator.com/item?id=47217979)

The recovery steps are the same in both directions.

1. Identify the routes that suffer. Do not migrate routes that work.
2. Put a reverse proxy in front with path-based routing. Both apps share the domain and the session cookie.
3. Extract shared UI into a package that both apps import. Keep framework imports out of it.
4. Move one route group at a time. Measure the metric that motivated the move.
5. Stop when the pain stops. A permanent hybrid is a valid end state.

Railway reported shipping its full move in two pull requests with zero downtime. That speed depended on an overwhelmingly client-side app with few server features to replace. A server-heavy app takes longer. [Railway on leaving Next.js](https://blog.railway.com/p/moving-railways-frontend-off-nextjs)

## The coding assistant factor

By 2026 many teams write a large share of frontend code with coding assistants. That changes the decision in two ways. First, mainstream patterns get better generated code. The December 2025 htmx developer above switched to React for that reason. Second, fast-moving APIs get worse generated code. Models trained on older Next.js versions still emit synchronous `cookies()` calls that current Next.js rejects. [Next.js](12-nextjs.md) covers that drift. Our synthesis: favor an architecture whose core APIs were stable before your assistant's training cutoff. Review generated code for the boundaries that matter most. Those are server and client boundaries, cache scopes and authorization checks.

## Review checklist

- The design document answers the twelve worksheet questions with evidence.
- Every public page that needs HTML without JavaScript is listed. The chosen shape renders those pages on a server or at build time.
- A named person or team owns any production JavaScript runtime the design adds.
- The choice of SPA, RSC framework, loader framework, islands or server HTML is justified by conditions, not by popularity.
- Per-user data never flows into a shared cache. The design names where authorization runs.
- Offline requirements, if any, are met by client code alone.
- Embedded widgets mount into a shadow root and expose mount, update and unmount.
- Islands in server HTML guard against double mounting and unmount on removal.
- Marketing and product apps are split, or the single framework can mix static and client routes.
- The document states what evidence would reverse the decision and how a migration would proceed route by route.
