# Suspense, Transitions and streaming

[Back to the guide](index.md)

## What this chapter covers

This chapter is about loading states as a design tool. It covers where to put `<Suspense>` boundaries and how Transitions keep a screen stable during navigation. It also covers error containment and streaming HTML from the server. It also covers four newer tools. `<Activity>` (19.2) pre-renders hidden UI. Partial Pre-rendering (19.2) splits a page into a static prelude and a dynamic resume. `<ViewTransition>` and `addTransitionType` (19.3) animate Transitions. `use(browser())` (19.3) marks a component as browser-only.

The render and commit model, Transition priorities and `useDeferredValue` are in [the rendering model](02-rendering-model.md). Where promises come from and how they are cached is in [data fetching and server state](06-data-fetching-and-server-state.md). `<Activity>` as a way to keep component state is in [component design](04-component-design.md). Server Components are in [Server Components](09-server-components.md). Error reporting hooks such as `onCaughtError` are in [debugging](19-debugging.md).

## The mental model: a boundary is a designed loading state

A `<Suspense>` boundary says one thing. "If anything below me is not ready, show this fallback instead." Everything inside the boundary appears together. Nothing inside it appears in a half-loaded state.

That decouples two concerns. Data can arrive in any order and at any speed. The user sees only the stages you designed. A June 2025 commenter on a progressive JSON discussion made this point. React does not show holes for pending promises. It shows the closest declared loading state. Without any boundary, React waits for the whole page. Adding a boundary opts that region into appearing on its own. [HN on intentionally designed loading states](https://news.ycombinator.com/item?id=44149410)

Not everyone likes this model. A January 2026 commenter said Suspense helps with async work but wanted intermediate states to be explicit in each component. That preference is reasonable for a component that must show partial data, such as a table that renders rows while more pages load. Use a pending flag in the component for that case. Use Suspense when a region is either ready or not. [HN on preferring explicit intermediate states](https://news.ycombinator.com/item?id=46672816)

### What can suspend

In React 19 these things trigger the nearest boundary:

- `use(promise)` on a promise that is still pending.
- A `lazy()` component whose code has not loaded.
- Data APIs of Suspense-enabled frameworks and libraries. Examples are router loaders, Server Components and TanStack Query's suspense hooks.
- `use(browser())` during server rendering (19.3).
- Images, fonts and stylesheets inside a `<ViewTransition>` (19.3).

The promise passed to `use` must be stable across renders. React may throw away a render and try again. If the component creates a new promise on each attempt, it suspends forever. Cache the promise outside the component or receive it from a loader, a parent or a framework. A December 2024 commenter found this out while trying to build a custom suspending hook. The docs forbid promises created during render. That rules out the naive "fetch inside the hook" design. A December 2025 commenter added history. Suspense originally worked by throwing a promise. React kept that mechanism private because it was easy to misuse. `use()` is the public and supported form. [HN on triggering Suspense yourself](https://news.ycombinator.com/item?id=42333241) · [HN on thrown promises](https://news.ycombinator.com/item?id=46126313) · [react.dev on use](https://react.dev/reference/react/use)

## Placing boundaries

Each boundary should wrap a region that is useful on its own. A product page has a title and a price that the user needs at once. It also has reviews that can come later. Put the title and price outside the boundary and the reviews inside one. A boundary around every component produces a "popcorn" page where small pieces appear one by one. A single boundary around the whole page makes the fastest content wait for the slowest.

### Decision tests for a boundary

- **Would the user act on this region alone?** Give it its own boundary. A sidebar of filters qualifies. A single table cell does not.
- **Does the fallback match the final layout?** Size the skeleton like the content. A fallback that changes height causes layout shift when the content arrives.
- **Is the data for the inner boundary independent?** If the inner region needs the outer region's result to start its own request, you have a waterfall. Nesting boundaries does not fix that. Start both requests earlier.
- **Is this an existing screen being updated?** Use a Transition for the update. Do not rely on the boundary. The next section explains why.

### Waterfalls

Suspense shows what is ready. It does not decide when requests start. When a component fetches only after its parent has rendered, each level adds a round trip. A November 2026 commenter compared React to a framework that detects waterfalls in its async graph. They noted that React Suspense still suffers from them. A June 2024 commenter described the hard case. A loader prefetches the first query. The second query needs a key from the first result. The transformation logic then lives in both the loader and the component. [HN on Suspense waterfalls](https://news.ycombinator.com/item?id=50543875) · [HN on dependent queries and loaders](https://news.ycombinator.com/item?id=40679666)

The practical fixes are boring. Start independent requests in a router loader or a Server Component. Preload on intent, such as pointer enter on a link. Return dependent data from one endpoint when the dependency is fixed. [Data fetching and server state](06-data-fetching-and-server-state.md) walks through a waterfall in detail.

React 19 changed one related behavior. When a component suspends, React now commits the fallback first. It then renders the suspended siblings in the background to "pre-warm" their lazy requests. Earlier versions rendered the siblings before committing the fallback. The React 19 release candidate had stopped rendering suspended siblings at all. Sibling components that fetched on render would have become a waterfall. The final release added the pre-warming render instead. [react.dev on the React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)

### The 300 ms reveal throttle

React reveals suspended content at most once every 300 ms, measured from the previous reveal. Boundaries that become ready inside that window are revealed together. The goal is fewer layout jumps. The side effect is a delay. A request that resolves in 100 ms after a recent reveal can still wait until the window closes. An October 2026 commenter on an article about a hidden 300 ms delay linked the GitHub issue that discusses it. A November 2026 reply noted that the issue had been open for two years. If a fast interaction feels slow and the profile shows idle time before the reveal, suspect this throttle. The fix is usually to avoid suspending at all. Keep showing the old value with a Transition or `useDeferredValue`. Then the reveal throttle does not apply. [react.dev on Suspense](https://react.dev/reference/react/Suspense) · [HN on the throttle issue](https://news.ycombinator.com/item?id=50290825) · [HN on the issue's age](https://news.ycombinator.com/item?id=50452761) · [GitHub issue on FALLBACK_THROTTLE_MS](https://github.com/react/react/issues/31819)

React 19.2 added a related change for server rendering. Streaming SSR used to replace each fallback the moment its content arrived. Now React batches server-rendered reveals for a short time. Client and server reveals behave the same. React stops batching when total load time approaches the 2.5 second LCP threshold. [react.dev on React 19.2](https://react.dev/blog/2025/10/01/react-19-2)

## Transitions for navigation

A boundary that already shows content treats a new suspension differently depending on the update. A normal update hides the content and shows the fallback again. An update inside `startTransition` or driven by `useDeferredValue` keeps the old content on screen. React renders the new screen in the background and swaps when it is ready. A boundary that is new in the Transition still shows its fallback right away. Only already-revealed content is protected.

That is why navigation belongs in a Transition. Clicking a tab should not replace the current panel with a skeleton for 150 ms. The user should see the current panel and a subtle pending indicator until the next panel is ready. Most routers with Suspense support wrap navigations in a Transition for you. Check your router's docs before adding your own.

An October 2025 commenter described `useTransition` as manual scheduling. Other frameworks do not ask you to mark updates as low priority. The criticism is fair as a description. The payoff is control over what the user sees while work is pending. Few other UI models expose that control. [HN on useTransition as manual scheduling](https://news.ycombinator.com/item?id=45734508)

React 19.3 renders unrelated Transitions independently. A slow Transition no longer holds back a fast one. [The rendering model](02-rendering-model.md) covers that change and the priority model behind it.

## Worked example: an order page with tabs

The example has three tabs. Summary and History read data through `use()`. History can fail and must be retryable. Notes hold a draft that must survive switching tabs. The data layer returns one promise per key. A failed promise is dropped from the cache so a retry starts a new request.

```tsx
export function createOrderResources(api: OrderApi) {
  const cache = new Map<string, Promise<unknown>>();

  function read<T>(key: string, load: () => Promise<T>): Promise<T> {
    let promise = cache.get(key) as Promise<T> | undefined;
    if (!promise) {
      promise = load();
      cache.set(key, promise);
      // Drop failed entries so an error boundary retry starts a new request.
      promise.catch(() => cache.delete(key));
    }
    return promise;
  }

  return {
    summary: (id: string) => read(`summary:${id}`, () => api.summary(id)),
    history: (id: string) => read(`history:${id}`, () => api.history(id)),
    invalidate: (id: string) => {
      cache.delete(`summary:${id}`);
      cache.delete(`history:${id}`);
    },
  };
}
```

In production you would use TanStack Query, SWR or your router's loader cache instead of a `Map`. The contract is the same. The same key returns the same promise until it is invalidated.

```tsx
export function OrderPage({ orderId, resources }: { orderId: string; resources: OrderResources }) {
  const [tab, setTab] = useState<Tab>('summary');
  const [isPending, startTransition] = useTransition();

  function select(next: Tab) {
    // A Transition keeps the current panel on screen while the next one loads.
    startTransition(() => setTab(next));
  }

  return (
    <section aria-busy={isPending}>
      <nav aria-label="Order sections">
        {tabs.map((t) => (
          <button key={t} aria-pressed={tab === t} onClick={() => select(t)}>
            {t}
          </button>
        ))}
      </nav>

      <Suspense fallback={<PanelSkeleton />}>
        {tab === 'summary' && <Summary orderId={orderId} resources={resources} />}
        {tab === 'history' && (
          <ErrorBoundary FallbackComponent={PanelError} resetKeys={[orderId]}>
            <History orderId={orderId} resources={resources} />
          </ErrorBoundary>
        )}
      </Suspense>

      {/* Notes keep their draft while hidden. Their Effects unmount while hidden. */}
      <Activity mode={tab === 'notes' ? 'visible' : 'hidden'}>
        <Notes orderId={orderId} />
      </Activity>
    </section>
  );
}

export function History({ orderId, resources }: { orderId: string; resources: OrderResources }) {
  const events = use(resources.history(orderId));
  return (
    <ol aria-label="History">
      {events.map((e) => (
        <li key={e.at}>{e.text}</li>
      ))}
    </ol>
  );
}

function PanelError({ resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert">
      <p>Could not load this section.</p>
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  );
}
```

`Summary` follows the same pattern as `History`. `Notes` holds a `useState` draft. It registers a `beforeunload` warning in an Effect while the draft is not empty.

The tests for this page check five behaviors. These are the ones worth keeping in a real suite:

1. The first load shows the skeleton and then the summary.
2. Clicking History keeps the summary visible and sets `aria-busy="true"`. No skeleton appears. When the history promise resolves, the panel swaps and `aria-busy` returns to `false`.
3. A rejected history promise shows the `role="alert"` panel. Retry starts a new request and shows the result.
4. A draft typed into Notes survives a trip to another tab. The `beforeunload` listener is removed while Notes is hidden.
5. A hidden `<Activity>` around `History` starts the history request before the user opens the tab.

One testing detail matters for every Suspense test. Wrap renders and interactions that suspend in `await act(...)`. A plain `user.click` that suspends inside a synchronous `act` scope can leave React waiting. React warns about that case in the console. [Testing](18-testing.md) has more on testing Suspense.

## Error boundaries

Suspense handles "not ready yet". An error boundary handles "failed". The two are usually placed together.

React 19 still has no hook for catching render errors. An error boundary is a class component that implements `getDerivedStateFromError`. A March 2025 commenter pointed out that this keeps a class in every modern React app. This handbook teaches class components only in [legacy migration](26-legacy-migration.md). Use the small `react-error-boundary` package in application code. It wraps the class and gives you `FallbackComponent`, `resetErrorBoundary` and `resetKeys`. [HN on error boundaries requiring classes](https://news.ycombinator.com/item?id=43423862) · [react.dev on catching rendering errors](https://react.dev/reference/react/Component) · [react-error-boundary on GitHub](https://github.com/bvaughn/react-error-boundary)

### Placement

When a component throws during render, React unmounts the tree up to the nearest error boundary. Without any boundary, that is the root and the page goes blank. A June 2024 commenter explained that React chose this on purpose. Leaving a broken tree on screen caused worse bugs. A reply in the same thread looked at a build tool's homepage. One chart crashed and took down the whole page. A boundary around the chart would have contained it. [HN on unmounting to the nearest boundary](https://news.ycombinator.com/item?id=40771951) · [HN on wrapping a crashing chart](https://news.ycombinator.com/item?id=40762043)

Put a boundary around each independently failing region. A good default is one per route, one per panel that fetches its own data and one around each third-party widget. Keep a root boundary as a last resort. Report caught errors through `onCaughtError` on the root. Report the rest through `onUncaughtError`. [Debugging](19-debugging.md) covers both.

The order of `Suspense` and `ErrorBoundary` decides what a retry looks like. In the example, the error boundary sits inside the Suspense boundary. A retry re-renders `History`. `History` suspends on a new promise and the shared skeleton appears. If the error boundary sits outside, a failure replaces the whole Suspense region including its fallback. Pick the order that matches the design.

### Retry needs a new promise

A retry only helps if it asks for new data. The example drops rejected promises from the cache. Without that line, the retry would read the same rejected promise and fail again instantly. TanStack Query's `QueryErrorResetBoundary` exists for the same reason.

### Errors during server rendering

During streaming SSR, an error inside a Suspense boundary does not fail the response. The server sends the fallback and reports the error to `onError`. The client then tries to render that boundary itself. An error outside every boundary is a shell error. It goes to `onShellError` and you still control the status code.

Errors before hydration are the hardest to see. A September 2025 commenter adopting TanStack Start found the server output fine but nothing interactive. An error thrown during a data preload had stopped hydration. No error was logged. Pass `onRecoverableError`, `onCaughtError` and `onUncaughtError` to `hydrateRoot` from day one. Also log the server renderer's `onError`. [HN on a silent hydration failure](https://news.ycombinator.com/item?id=45114309) · [react.dev on hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)

## Activity: pre-rendering the next screen

`<Activity mode="hidden">` hides its children with `display: none`, destroys their Effects and keeps their state. Hidden children still render at low priority when their props change. [Component design](04-component-design.md) covers using it to keep panel state. This chapter cares about the other use, pre-rendering. [react.dev on Activity](https://react.dev/reference/react/Activity)

A hidden Activity renders its subtree in the background. Components inside that call `use()` start their requests. Lazy components start loading their code. When the user opens the tab, the data is often already there. The fifth test in the example checks this. It renders `History` inside a hidden Activity and asserts the history API was called.

Pre-render only what the user is likely to open next. Each hidden tree holds memory and does render work. A list of fifty hidden tabs is fifty trees. For a link to another route, a lighter option is to start the data request on pointer enter and leave rendering for later.

Hidden Effects are gone. A hidden component should not expect its subscriptions to run. If a hidden panel must keep receiving data, keep that subscription in a parent that stays visible.

## Streaming SSR

Streaming server rendering sends HTML in two phases. The shell is everything outside Suspense boundaries. React sends it as soon as it is ready, with fallbacks in place of pending regions. When each pending region finishes, React streams its HTML with a small inline script. The script swaps it into place. On the client, hydration is selective. React hydrates boundaries as their code arrives. It prioritizes a boundary the user is interacting with.

```tsx
export function streamProduct(
  res: Writable & { statusCode?: number; setHeader?(name: string, value: string): void },
  reviews: Promise<Review[]>,
  log: Log,
  timeoutMs = 5_000,
) {
  let failed = false;
  const { pipe, abort } = renderToPipeableStream(<ProductApp reviews={reviews} />, {
    bootstrapScripts: ['/assets/client.js'],
    onShellReady() {
      // The shell is everything outside the Suspense boundaries.
      res.statusCode = failed ? 500 : 200;
      res.setHeader?.('Content-Type', 'text/html; charset=utf-8');
      pipe(res);
    },
    onShellError(error) {
      // Nothing was sent yet. A real status code is still possible.
      res.statusCode = 500;
      res.end('<h1>Something went wrong</h1>');
      log('shell-error', error);
    },
    onError(error) {
      // Errors inside a boundary. The client retries that boundary.
      failed = true;
      log('boundary-error', error);
    },
    onBrowserBailout(error) {
      log('browser-bailout', (error as Error).cause);
    },
  });
  // Stop waiting on slow data. Pending boundaries finish in the browser.
  const timer = setTimeout(() => abort(browser('Server render timed out.')), timeoutMs);
  res.on('close', () => clearTimeout(timer));
}
```

The test for this function pipes into a collecting stream. It checks that the first chunks contain the product title and both fallbacks. It checks that the reviews arrive in a later chunk. A second test lets the timeout fire. Both pending boundaries are reported through `onBrowserBailout` and left for the browser.

Some operational notes:

- **Status codes.** Once `pipe` runs, headers are sent. An error inside a boundary after that point cannot change the status. Decide what needs a 404 or a redirect before the shell is ready. Fetch that data outside any boundary.
- **Node streams in Node.** React 19.2 added Web Streams APIs for Node. The React team still recommends the Node stream APIs in Node. They are faster there. Web Streams also skip compression by default. That can quietly cancel the benefit of streaming. [react.dev on React 19.2](https://react.dev/blog/2025/10/01/react-19-2) · [react.dev on renderToPipeableStream](https://react.dev/reference/react-dom/server/renderToPipeableStream)
- **Proxies and buffering.** Some proxies and CDNs buffer the whole response. Streaming then looks like a slow full render. Check with `curl --no-buffer` against the deployed URL. Compare that with the origin.
- **Timeouts.** Always abort eventually. Abort with `browser()` as the reason (19.3). React then leaves pending boundaries for the client instead of reporting them as errors.

### When streaming pays off

A January 2026 commenter summed up the case for SSR with streaming. Static HTML chunks arrive at once. JavaScript hydrates later. Interactive parts get priority. Another commenter in the same thread countered that a well-built SPA can load data in parallel with its JavaScript. It does not have to wait for the bundle. Both are right. Streaming helps most when the server is close to the data and some content is slow. It helps least when the page is mostly interactive client state. A September 2025 commenter called streaming SSR with selective hydration a niche optimization. They argued many teams adopt it by default without needing it. [HN on streaming and selective hydration](https://news.ycombinator.com/item?id=46492574) · [HN on loading data in parallel with JS](https://news.ycombinator.com/item?id=46494275) · [HN on streaming SSR as a niche](https://news.ycombinator.com/item?id=45105626)

Our synthesis: stream when the first meaningful paint depends on data that the server can fetch faster than the browser. Measure LCP before and after. [Choosing an architecture](11-choosing-an-architecture.md) has the wider decision.

## Browser-only components with `use(browser())`

Some components cannot render meaningfully on the server. Examples are a draft in `localStorage`, the visitor's time zone or a canvas. The old workaround was a `mounted` state set in an Effect, or a `typeof window` check. The first costs an extra render. The second risks a hydration mismatch.

React 19.3 adds `browser()` in `react-dom`. Calling `use(browser())` suspends during server rendering. The server sends the nearest Suspense fallback. In the browser, the call returns at once and the component renders normally after hydration.

```tsx
function LocalDelivery() {
  use(browser('Delivery estimate needs the visitor time zone.'));
  const zone = Intl.DateTimeFormat().resolvedOptions().timeZone;
  return <p>Delivers by Friday ({zone})</p>;
}
```

The rules are short. The call must sit inside a `<Suspense>` boundary or the server render fails. It must be in a Client Component. Like any `use` call, it may be conditional. That lets a component render on the server when it has initial data and defer otherwise. The optional reason string shows up as the `cause` of the error passed to `onBrowserBailout`. That callback does not fire `onError`. It is the place to count how much of a page is deferred to the browser. [react.dev on browser](https://react.dev/reference/react-dom/browser) · [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

Do not use `browser()` to hide a hydration mismatch you do not understand. Find the mismatch first. [Debugging](19-debugging.md) covers hydration errors.

## Partial Pre-rendering and resume

Partial Pre-rendering (PPR) splits a page into a static prelude and dynamic holes. At build time or on a schedule, `prerender` renders the page with an `AbortController`. You abort once the static parts are done. React returns the `prelude` HTML and a `postponed` state. At request time you serve the prelude from a CDN. You then call `resume` with the same tree and the postponed state. `resume` streams only the missing parts.

```tsx
const controller = new AbortController();
setTimeout(() => controller.abort(), 10);
const { prelude, postponed } = await prerender(<ProductApp reviews={pending} />, {
  signal: controller.signal,
  onError: () => {},
});
// Store the prelude on the CDN and the postponed state next to it.

// Per request:
const stream = await resume(<ProductApp reviews={fresh} />, postponed!);
```

The test confirms three facts. The prelude contains the title and the reviews fallback. The postponed state survives a JSON round trip. The resumed stream contains the reviews but not the title. The tree passed to `resume` must match the one passed to `prerender`. Treat the postponed state like a build artifact. Version it with the deployment. `resumeAndPrerender` turns the pair into a complete static page for SSG. Node has stream variants of each API. [react.dev on prerender](https://react.dev/reference/react-dom/static/prerender) · [react.dev on resume](https://react.dev/reference/react-dom/server/resume)

Few teams call these APIs directly. Frameworks wrap them. A September 2025 commenter explained that Next.js combines Server Components, PPR, edge servers and streaming to chase performance. They added that a plain SSR edge function goes a long way. An October 2025 commenter called PPR a reinvention of the wheel. Edge-side includes did something similar years ago. Our synthesis: PPR pays off for pages with a large static frame and a small per-user region served from a CDN. For an authenticated dashboard where almost everything is per-user, it adds a build artifact and little else. [HN on Next.js performance machinery](https://news.ycombinator.com/item?id=45100650) · [HN on PPR as a reinvention](https://news.ycombinator.com/item?id=45765167) · [Next.js](12-nextjs.md)

## View Transitions (19.3)

`<ViewTransition>` animates elements when a Transition changes them. It uses the browser's View Transition API. React picks the animation from what changed. A ViewTransition that mounts gets `enter`. One that unmounts gets `exit`. One whose content changes gets `update`. A named pair that moves between places gets `share`. Plain `setState` updates do not animate. Only updates inside `startTransition`, Suspense reveals and `useDeferredValue` do. [react.dev on ViewTransition](https://react.dev/reference/react/ViewTransition)

`addTransitionType` labels a Transition with its cause. The same state change can then animate differently. A carousel moving forward and backward is the classic case.

```tsx
export function PhotoCarousel({ photos }: { photos: Photo[] }) {
  const [index, setIndex] = useState(0);
  const photo = photos[index];

  function go(step: 1 | -1) {
    startTransition(() => {
      // The type tells <ViewTransition> which direction to animate.
      addTransitionType(step === 1 ? 'next' : 'previous');
      setIndex((i) => (i + step + photos.length) % photos.length);
    });
  }

  return (
    <figure>
      <ViewTransition
        key={photo.id}
        enter={{ next: 'slide-from-right', previous: 'slide-from-left', default: 'none' }}
        exit={{ next: 'slide-to-left', previous: 'slide-to-right', default: 'none' }}
      >
        <img src={photo.src} alt={photo.alt} width={640} height={400} />
      </ViewTransition>
      <figcaption>
        <button onClick={() => go(-1)}>Previous</button>
        {index + 1} / {photos.length}
        <button onClick={() => go(1)}>Next</button>
      </figcaption>
    </figure>
  );
}
```

The class names map to CSS animations on the `::view-transition-*` pseudo-elements. React also adds each type as a browser view transition type. CSS can then match it with `:active-view-transition-type(next)`. [react.dev on addTransitionType](https://react.dev/reference/react/addTransitionType)

The test runs in jsdom. jsdom has no `startViewTransition`. Navigation still works there. React applies the update without animating. Browsers without the API behave the same way. Keep it that way. Never put state changes inside animation callbacks.

### Animating Suspense

Wrap a Suspense boundary in `<ViewTransition>` to animate the swap from fallback to content. The React 19.3 post gives three principles that match our experience. Fallbacks should appear at once without animation. The fallback-to-content swap may animate. Content that never suspended should appear without animation. In code, that means `update="auto"` and `default="none"` on the ViewTransition. Inside a ViewTransition, images and fonts can also trigger Suspense while they load. That replaces the flicker of late images with one coordinated reveal. Use it for hero content. Do not use it for every thumbnail. [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

## Failure walkthroughs

### The skeleton that flashed on every tab click

**Symptom.** Users of an order page report that every tab click blanks the panel to a skeleton for a moment. On a fast connection it looks like flicker. On a slow one it looks like the app forgot its state.

**Investigation.** The tab handler calls `setTab(next)` directly. The Suspense boundary already shows the Summary. A normal update that suspends hides already-revealed content and shows the fallback again. React Performance Tracks show the update on the Blocking track instead of the Transition track. [Debugging](19-debugging.md) covers the tracks.

**Fix.** Wrap the update in `startTransition` and expose `isPending`. The test that guards this asserts that the old panel stays visible and no `role="status"` skeleton appears after the click.

### The spinner that never went away

**Symptom.** A new detail page shows its fallback forever. No network request seems to hang. The browser tab burns CPU.

**Investigation.** The component calls `use(fetch(url).then((r) => r.json()))`. Each render creates a new promise. React suspends, the promise resolves and React retries. The retry creates another new promise and suspends again.

**Fix.** Move the promise into a cache keyed by URL, a router loader or a query library. The rule to add to review: no promise passed to `use()` may be created in the same render that reads it.

### The page that was fast in development and slow in production

**Symptom.** Streaming works on a laptop. In production the whole page arrives at once after two seconds.

**Investigation.** `curl --no-buffer` against the origin shows the shell after 150 ms. The same request through the CDN shows nothing until the end. The CDN buffers HTML responses for compression.

**Fix.** Configure the CDN or proxy to stream HTML for the SSR routes. Confirm with the same `curl` comparison. If the platform cannot stream, PPR with a CDN-served prelude may be the better fit.

## Decision tests

- **Is this region useful without the rest of the page?** Give it a boundary. Otherwise keep it in its parent's boundary.
- **Is this an update to a screen the user already sees?** Use a Transition. Reserve fallbacks for first loads and new regions.
- **Does the component need the previous value while new data loads?** Use `useDeferredValue` instead of suspending. This also sidesteps the 300 ms reveal throttle.
- **Can this region fail on its own?** Give it an error boundary with a retry that starts a new request.
- **Is the next screen predictable and cheap?** Pre-render it in a hidden `<Activity>`. If it is expensive, preload only its data.
- **Does the server fetch the first meaningful content faster than the browser?** Stream it. If not, a static shell plus client fetching may be simpler.
- **Is most of the page identical for every visitor?** Consider PPR through your framework.
- **Can the component produce meaningful HTML on the server?** If not, use `use(browser())` inside a boundary.

A September 2026 commenter described the payoff when these decisions line up in Next.js. Static parts load once and stay. Suspense-wrapped regions show placeholders and reload only when you trigger them. The same shape is reachable with React Router or a custom server. The boundaries and Transitions do the work, not the framework. [HN on Suspense used appropriately](https://news.ycombinator.com/item?id=49823289)

## Review checklist

- Every promise passed to `use()` comes from a cache, a loader, a parent or a framework. None is created in the reading render.
- Each boundary wraps a region that is useful alone. Fallbacks match the final layout's size.
- Tab switches, filters and route changes run in a Transition. The UI shows `isPending` somewhere visible.
- Independent requests start before the components that read them render. No boundary hides a request waterfall.
- Each independently failing region has an error boundary. Retry starts a new request.
- `hydrateRoot` has `onRecoverableError`, `onCaughtError` and `onUncaughtError`. The server logs `onError` and `onBrowserBailout`.
- Streaming SSR aborts after a timeout with `browser()` as the reason. Status codes are decided before the shell is sent.
- The deployed path streams. This is verified with `curl --no-buffer` through the CDN.
- Hidden `<Activity>` trees are limited to likely next screens. Nothing hidden depends on its Effects running.
- `<ViewTransition>` animates only Transition updates. Fallbacks do not animate. The UI works without the View Transition API.
- Tests wrap suspending renders and interactions in `await act(...)`.
