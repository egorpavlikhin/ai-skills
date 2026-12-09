# Performance

[Back to the guide](index.md)

## What this chapter covers

This chapter is about finding and fixing slowness that users feel. It starts with measurement in the field and in the lab. It then covers the costs that show up most in React apps: re-renders, long lists, JavaScript size, hydration, images and fonts. It ends with a full investigation of a slow search box, from field data to a verified fix.

Tool mechanics for React DevTools, the Profiler and React Performance Tracks are in [debugging](19-debugging.md). Automatic memoization is in [React Compiler and memoization](20-react-compiler-and-memoization.md). Transitions and `useDeferredValue` are in [the rendering model](02-rendering-model.md). Streaming and Suspense are in [Suspense, Transitions and streaming](08-suspense-transitions-and-streaming.md). Build tooling and CDN caching are in [build and delivery](23-build-and-delivery.md).

## Measure first

Most React performance debates on HN are framework arguments without a measurement. The useful comments start from a symptom. A February 2026 thread on JavaScript-heavy sites showed both sides. One commenter argued that bundle size is rarely the main cause of slowness. Images, video and slow database queries usually dominate. Another replied that JavaScript downloads at a higher priority than images. JavaScript is also the main thing blocking the main thread. Both can be true on different pages. Only a measurement tells you which page you have. [HN on bundles versus images and queries](https://news.ycombinator.com/item?id=47030518) · [HN on JavaScript priority and the main thread](https://news.ycombinator.com/item?id=47032761)

Who the users are matters as much as what you measure. An October 2025 commenter shipped a multi-megabyte bundle to business users who stay in the app all day. Nobody complained about the slow first load. They cared about speed once inside. An April 2026 commenter pointed to research on the performance inequality gap. Cheap Android phones remain far slower than developer laptops. A public storefront and an internal tool need different budgets. [HN on users who tolerate a slow first load](https://news.ycombinator.com/item?id=45763371) · [HN on the performance inequality gap](https://news.ycombinator.com/item?id=47762340)

Our synthesis: decide the budget from the audience. Then measure in this order.

1. **Field data.** Core Web Vitals from real users, segmented by route and device class.
2. **A reproduction.** A lab trace of the slow interaction or load on throttled hardware.
3. **React-level attribution.** Performance Tracks, the DevTools Profiler or `<Profiler>` to find which components and updates spend the time.
4. **A fix and the same measurements again.**

## Core Web Vitals for React apps

Three metrics matter for most React apps. Google evaluates each at the 75th percentile of page loads. [web.dev on Web Vitals](https://web.dev/articles/vitals)

| Metric | What it measures | Good | Poor |
|---|---|---|---|
| LCP (Largest Contentful Paint) | When the main content appears | 2.5 s or less | over 4 s |
| INP (Interaction to Next Paint) | The slowest typical interaction, from input to the next frame | 200 ms or less | over 500 ms |
| CLS (Cumulative Layout Shift) | How much content moves unexpectedly | 0.1 or less | over 0.25 |

INP is the metric React code influences most directly. It splits into three phases. Input delay is time before your handler runs, usually because the main thread is busy. Processing is your event handlers plus the React render and commit they trigger. Presentation delay is the browser's style, layout and paint work afterward. Each phase points to a different fix. A long input delay suggests other work is hogging the main thread. Hydration, timers and third-party scripts are common culprits. A long processing time points at React rendering. A long presentation delay points at DOM size and CSS. [web.dev on INP](https://web.dev/articles/inp) · [web.dev on optimizing INP](https://web.dev/articles/optimize-inp)

The `web-vitals` library reports these metrics from real users. Its attribution build tells you which element and which phase caused a bad INP.

```ts
import { onCLS, onINP, onLCP, type MetricWithAttribution } from 'web-vitals/attribution';

export function reportWebVitals(endpoint: string, route: () => string) {
  const send = (metric: MetricWithAttribution) => {
    const beacon: VitalsBeacon = {
      name: metric.name,
      value: Math.round(metric.value),
      rating: metric.rating,
      route: route(),
    };
    if (metric.name === 'INP') {
      const a = metric.attribution;
      beacon.target = a.interactionTarget;
      beacon.inputDelay = Math.round(a.inputDelay);
      beacon.processing = Math.round(a.processingDuration);
      beacon.presentation = Math.round(a.presentationDelay);
    }
    navigator.sendBeacon(endpoint, JSON.stringify(beacon));
  };
  onINP(send);
  onLCP(send);
  onCLS(send);
}
```

Send the route with every beacon. A single global INP number hides which screen is slow. In a single-page app, report the route that was active during the interaction, not the landing route. [web-vitals on GitHub](https://github.com/GoogleChrome/web-vitals)

A July 2025 commenter from Preply described an INP project on their two most important pages. They mixed one-line fixes with large refactors, including a move to Server Components and the App Router. They reported both successes and failures along the way. The shape of that story is typical. INP work is a series of measured experiments. It is rarely one big switch. [HN on Preply's INP project](https://news.ycombinator.com/item?id=44498012)

## The React-level tools

Three tools attribute time to React work. [Debugging](19-debugging.md) explains how to operate each one.

- **React Performance Tracks** (19.2) add a Scheduler track and a Components track to the browser's Performance panel. The Scheduler track shows each update by priority: Blocking, Transition, Suspense and Idle. It shows each update's render, commit and Effect phases. It also flags cascading updates, where an update scheduled during render throws away work. The Components track is a flame graph of component render and Effect durations. In development you can click an entry to see which props changed. The tracks are on by default in development builds. In production you need the profiling build. Alias `react-dom/client` to `react-dom/profiling` in the bundler. [react.dev on React Performance Tracks](https://react.dev/reference/dev-tools/react-performance-tracks)
- **The React DevTools Profiler** records commits and shows why each component rendered.
- **The `<Profiler>` component** reports `actualDuration` for a subtree on every commit. Use it to log slow commits from production profiling builds, or to assert render behavior in tests. [react.dev on Profiler](https://react.dev/reference/react/Profiler)

```tsx
<Profiler id="search" onRender={(_id, phase, actualDuration) => commits.push({ phase, actualDuration })}>
  <CustomerSearch customers={customers} />
</Profiler>
```

Always profile a production or profiling build for timing. Development builds run extra checks and double-invoke components in Strict Mode. Their absolute numbers mislead. Use development builds for "why did this render" questions. Use profiling builds for "how long did it take".

## What a re-render costs

A re-render is a call to your component function followed by a diff. It is not a DOM update. Only the commit touches the DOM. It touches only what changed. A June 2025 commenter made this point. Painting the DOM is the expensive part. A context change that re-renders a component without changing the page is usually invisible, even on a low-end device. A January 2026 commenter added a test anyone can run. Throttle the CPU 10x in DevTools and type into an input. A whole-site re-render from a text input is rarely noticeable unless a component does something expensive during render. [HN on renders versus paints](https://news.ycombinator.com/item?id=44152695) · [HN on throttled re-render cost](https://news.ycombinator.com/item?id=46670961)

Re-renders become a problem in three situations:

- **The render is expensive.** A filter over thousands of items, a chart computed during render or thousands of rows created per keystroke.
- **The render cascades.** An Effect sets state. The new render runs another Effect. A July 2025 commenter saw components re-render 15 times on initial load because of chained `useEffect` calls. Performance Tracks flag these as cascading updates. [HN on cascading Effects](https://news.ycombinator.com/item?id=44716537)
- **A frequent update reaches a large tree.** A global context or store updated by a stream or a timer re-renders everything that reads it. An October 2025 commenter guessed that a global context and reducer were re-rendering their whole page on each streamed update. They admitted they had not profiled it. That is the right order of suspicion. Confirm it with the Profiler before refactoring. [HN on a global context under streaming updates](https://news.ycombinator.com/item?id=45684278)

Fix re-render problems in this order. Each step is cheaper and safer than the next.

1. **Colocate state.** Move state into the smallest component that needs it. A note field with its own state does not re-render the list next to it.
2. **Lift content up as children.** A component that receives `children` does not re-render them when its own state changes.
3. **Split contexts and use selectors.** Keep fast-changing values out of broad contexts. Use a store with selector subscriptions for high-frequency data. [State design](05-state-design.md) covers the options.
4. **Let the compiler memoize.** Or use `memo` and `useMemo` by hand without it. [React Compiler and memoization](20-react-compiler-and-memoization.md) shows how compiled scope boundaries can still re-render more than you expect.
5. **Defer the expensive part.** Use `useDeferredValue` or a Transition so typing stays urgent and the heavy view catches up.

An August 2025 commenter's diagnosis of a slow app applies to most of these cases. Large, tangled components made a click take 1.3 seconds to show feedback. The library was not the cause. Restructuring was the fix. [HN on tangled components](https://news.ycombinator.com/item?id=45043659)

## Lists and virtualization

Long lists cost more in the browser than in React. Every row is DOM nodes to create, style, lay out and keep in memory. An August 2026 commenter put it plainly. The browser usually starts choking on high element counts before React does. A July 2026 commenter shipped a large list without virtualization because "computers are fast". It turned out they were not and it did matter. [HN on browsers choking on element counts](https://news.ycombinator.com/item?id=49154064) · [HN on skipping virtualization](https://news.ycombinator.com/item?id=48889841)

Virtualization renders only the rows in the viewport plus a small overscan. The math for fixed-height rows is short:

```ts
export function virtualWindow(opts: {
  count: number;
  rowHeight: number;
  viewportHeight: number;
  scrollTop: number;
  overscan?: number;
}): VirtualWindow {
  const { count, rowHeight, viewportHeight, scrollTop, overscan = 5 } = opts;
  const first = Math.floor(scrollTop / rowHeight);
  const visibleCount = Math.ceil(viewportHeight / rowHeight);
  const start = Math.max(0, first - overscan);
  const end = Math.min(count, first + visibleCount + overscan);
  return { start, end, offsetTop: start * rowHeight, totalHeight: count * rowHeight };
}
```

The test renders 5,000 customers and finds 15 list items in the DOM. It sets `scrollTop` to row 1,000 and fires a scroll event. Row 1,000 is then in the DOM and row 0 is gone.

Use this hand-rolled version only to understand the technique. Real lists have variable row heights, dynamic content, sticky headers and keyboard navigation. Use a maintained library such as TanStack Virtual for those. [TanStack Virtual](https://tanstack.com/virtual/latest)

Virtualization has costs to weigh:

- **Find in page breaks.** Rows outside the window are not in the DOM. A March 2025 commenter explained that GitHub's React code viewer virtualizes aggressively. Native browser search misses most of a large file as a result. Provide your own search if users need it. [HN on virtualization breaking find in page](https://news.ycombinator.com/item?id=43380909)
- **Variable sizes and search get hard.** An August 2026 commenter noted that homogeneous lists are easy. Differently sized elements and search run into platform limits that React cannot solve. [HN on virtualization limits](https://news.ycombinator.com/item?id=49155270)
- **Accessibility needs care.** Screen readers see only rendered rows. Set `aria-rowcount` and `aria-rowindex` on grids. Keep focus stable while scrolling.

For lists of a few hundred moderately complex rows, try CSS first. `content-visibility: auto` with `contain-intrinsic-size` lets the browser skip layout and paint for off-screen rows. The rows stay in the DOM. Find in page keeps working.

## Bundle size and code splitting

JavaScript costs twice. It must download and it must be parsed and executed on the main thread. On slow phones the second cost often dominates.

### Find out what you ship

Run a bundle analyzer on the production build. Vite's Rollup-compatible analyzers and the Next.js bundle analyzer both work. Look for three things:

- **One dependency far larger than its job.** A February 2026 commenter with a near-instant client-heavy app called out a 2.5 MB authentication library. A single dependency can outweigh the entire app. [HN on a heavy auth library](https://news.ycombinator.com/item?id=47033093)
- **Duplicate copies** of the same library at different versions.
- **Code for routes the user has not visited** in the entry chunk.

Set a budget per route for compressed JavaScript and fail CI when a change exceeds it. [Dependencies and supply chain](22-dependencies-and-supply-chain.md) covers dependency budgets.

### Split by route, preload on intent

Route-level splitting gives the biggest win for the least code. Most routers do it automatically in framework mode. By hand, use `lazy()` with a Suspense boundary. Reuse the same import function to preload when the user shows intent.

```tsx
// One import function, used both by lazy() and by the preload on intent.
const loadReports = () => import('./ReportsPage');
const ReportsPage = lazy(loadReports);

export function AppShell() {
  const [page, setPage] = useState<'home' | 'reports'>('home');
  const [isPending, startTransition] = useTransition();

  return (
    <>
      <nav>
        <button
          onPointerEnter={loadReports}
          onFocus={loadReports}
          onClick={() => startTransition(() => setPage('reports'))}
        >
          Reports{isPending ? '…' : ''}
        </button>
      </nav>
      {page === 'home' ? (
        <h1>Home</h1>
      ) : (
        <Suspense fallback={<p role="status">Loading reports…</p>}>
          <ReportsPage />
        </Suspense>
      )}
    </>
  );
}
```

The Transition keeps Home visible while the chunk loads. The pointer and focus handlers start the download before the click. The browser caches the module. Calling `loadReports` twice costs nothing. [react.dev on lazy](https://react.dev/reference/react/lazy)

Split below the route only for heavy, rarely used components. Good candidates are a rich text editor, a chart library or a map. Every split adds a request and a loading state.

### Keep heavy code on the server

Server Components can keep large libraries out of the client bundle. An April 2026 commenter rendered a complex visualization on the server. Only small interactive pieces went to the client. The charting library never shipped to the browser. That works when the output is mostly static markup. It does not help when the library is what makes the UI interactive. [HN on server-rendered visualization](https://news.ycombinator.com/item?id=47764290) · [Server Components](09-server-components.md)

## Streaming and hydration cost

Server rendering moves the first paint earlier. It does not remove client work. Hydration downloads the JavaScript for every interactive component on the page, runs it and attaches handlers. It also parses any serialized data the page needs. An August 2026 commenter had profiled many sites on slow Android devices. The bottleneck was parsing JavaScript and large JSON blobs needed to hydrate pages that did not need to be one big React app. A February 2026 commenter measured a product page. It sent 26 KB of HTML, scripts and hydration data to show about 100 bytes of content. [HN on hydration on slow phones](https://news.ycombinator.com/item?id=49168625) · [HN on hydration payload size](https://news.ycombinator.com/item?id=47193312)

Ways to reduce hydration cost:

- **Send less interactive code.** Keep static parts as Server Components or plain HTML. Only client components hydrate.
- **Send less data.** Pass the fields a client component renders, not whole records. Serialized props are part of the HTML.
- **Stream with Suspense boundaries.** React hydrates boundaries independently and prioritizes the one the user interacts with. Below-the-fold regions do not block the header from becoming interactive.
- **Defer browser-only widgets.** `use(browser())` keeps them out of the server HTML and out of the hydration pass. See [Suspense, Transitions and streaming](08-suspense-transitions-and-streaming.md).

Server rendering is not always a win. The same February 2026 commenter with the near-instant app kept all relevant data locally in IndexedDB. For their local-first design, hydration slowed things down and added complexity. Our synthesis: SSR and streaming pay off for content that must appear before the JavaScript arrives. For an app that is unusable until its client state loads, a lean client shell with good caching may be faster. [HN on hydration in a local-first app](https://news.ycombinator.com/item?id=47033093) · [Choosing an architecture](11-choosing-an-architecture.md)

## Images and fonts

Images usually decide LCP. Fonts and late-loading images usually decide CLS.

- **Give every image its dimensions.** Set `width` and `height` or an aspect ratio. The browser reserves the space and nothing jumps. An October 2026 commenter credited Next.js for teaching them this habit. Declaring image sizes up front drastically reduced layout jumps. [HN on declaring image sizes](https://news.ycombinator.com/item?id=50030473)
- **Prioritize the LCP image.** Do not lazy-load it. Add `fetchPriority="high"` on the `<img>`. Lazy-load images below the fold with `loading="lazy"`.
- **Serve responsive, modern formats.** Use `srcSet` and `sizes` with AVIF or WebP from an image CDN or the framework's image component.
- **Preload critical resources from components.** React 19 exposes `preload`, `preinit`, `preconnect` and `prefetchDNS` from `react-dom`. A component can call `preload(heroUrl, { as: 'image' })` during render. React hoists the hint into the document head, including during SSR. [react.dev on preload](https://react.dev/reference/react-dom/preload)
- **Control font swaps.** Self-host fonts, preload the one or two used above the fold and set `font-display`. Use `size-adjust` on the fallback face so the swap does not shift text.
- **Coordinate when it matters.** In 19.3, images and fonts inside a `<ViewTransition>` can suspend until they load. That avoids a hero that paints in pieces. Use it sparingly. It trades a later reveal for a cleaner one.

## Investigation walkthrough: the search box that lagged

This walkthrough follows a support tool that lists customers. It is a composite of the patterns above. The timings are illustrative. The code is the tested example for this chapter.

### 1. The field data

The route `/customers` has a p75 INP of 450 ms on mid-range Android devices. Desktop is at 90 ms. The INP attribution beacons point at `input[aria-label="Search customers"]`. Processing time is about 380 ms. Input delay and presentation delay are small. The problem is the work triggered by each keystroke, not a busy main thread before it.

### 2. A reproduction

Load the page in a production profiling build. Enable 4x CPU throttling in the Performance panel and record typing "4999" into the search box. Each keystroke produces a long task of around 350 ms. React Performance Tracks show each keystroke as one Blocking update. The Components track shows nearly all the time under `Results`. The input, `Results` and a 5,000-item list all render in the same urgent render.

The first version of the component looked like this:

```tsx
function CustomerSearch({ customers }: { customers: Customer[] }) {
  const [query, setQuery] = useState('');
  const matches = customers.filter((c) => c.name.toLowerCase().includes(query.toLowerCase()));
  return (
    <>
      <input aria-label="Search customers" value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {matches.map((c) => (
          <li key={c.id}>{c.name} · {c.city}</li>
        ))}
      </ul>
    </>
  );
}
```

### 3. Form a hypothesis per phase

Three costs stack up in each keystroke:

- Filtering 5,000 strings. This is cheap. The trace shows under 5 ms.
- Creating and diffing up to 5,000 `<li>` elements. This is moderate.
- Committing thousands of DOM changes, then style and layout. This is the largest cost. It shows as a large commit.

The filter is not the problem. Memoizing it alone would not help. The DOM size is the problem. So is doing all of it in the urgent update.

### 4. The fixes

```tsx
export function CustomerSearch({ customers }: { customers: Customer[] }) {
  const [query, setQuery] = useState('');
  // The input updates at once. The list catches up in a background render.
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div>
      <input aria-label="Search customers" value={query} onChange={(e) => setQuery(e.target.value)} />
      <div style={{ opacity: isStale ? 0.6 : 1 }}>
        <Results customers={customers} query={deferredQuery} />
      </div>
    </div>
  );
}

// memo lets the urgent keystroke render skip this subtree entirely.
// With React Compiler enabled, the compiler gives the same skip.
const Results = memo(function Results({ customers, query }: { customers: Customer[]; query: string }) {
  const q = query.trim().toLowerCase();
  const matches = q ? customers.filter((c) => c.name.toLowerCase().includes(q)) : customers;
  return (
    <>
      <p role="status">{matches.length} customers</p>
      <VirtualList
        count={matches.length}
        renderRow={(i) => (
          <>
            {matches[i].name} · {matches[i].city}
          </>
        )}
      />
    </>
  );
});
```

Two changes do the work. Virtualization cuts the DOM from up to 5,000 rows to about 15. That removes most of the commit and layout cost. `useDeferredValue` splits each keystroke in two. An urgent render updates only the input. `Results` receives the old query in that render and skips. A background render then updates the list. The background render is interruptible. Fast typing abandons stale list renders instead of queueing them. The `memo` wrapper makes the skip possible. Without it, the urgent render would re-render `Results` anyway. [react.dev on useDeferredValue](https://react.dev/reference/react/useDeferredValue)

The tests check the behavior that matters. The DOM holds 15 rows out of 5,000. Scrolling moves the window. The input shows "4999" right away and the status settles on "1 customers". A `<Profiler>` test confirms the subtree commits more than once during typing, with the mount first.

### 5. Verify

Record the same trace under the same throttling. Each keystroke is now a short Blocking update for the input, followed by a Transition-priority render for the list. The longest task drops below 50 ms. After release, the field p75 INP on Android for `/customers` falls under 200 ms. Keep the beacons running. A later change that adds a heavy cell renderer will show up in the same dashboard.

### What did not need doing

The team considered moving search to the server, adding a Web Worker and rewriting the list in a different framework. The measurements made all three unnecessary. A September 2026 commenter argued that React used naively scales very badly. They said memoization and similar care are needed to keep it competitive. The walkthrough supports a narrower version of that claim. Naive code that renders 5,000 rows per keystroke is slow in any framework. React gives you the tools to fix it, but you have to measure to know which tool. [HN on naive React scaling](https://news.ycombinator.com/item?id=49551887)

### A note on blaming the framework

Not every slow React page is slow because of React. An August 2025 thread blamed React for GitHub's slowness on Safari. One commenter observed that the fixes linked in the thread were CSS performance fixes. Read the trace before assigning blame. Style recalculation and layout show up as their own entries in the Performance panel. [HN on CSS fixes for a slow page](https://news.ycombinator.com/item?id=45040882)

## Decision tests

- **Do you have field data per route?** If not, add `web-vitals` reporting before any optimization work.
- **Is INP poor?** Check the phase. Long input delay means the main thread is busy before your handler. Long processing means React or handler work. Long presentation means DOM size and CSS.
- **Does a list render more than a few hundred complex rows?** Virtualize it, or try `content-visibility` if find in page matters.
- **Does typing feel slow next to an expensive view?** Colocate the state first. Then defer the view with `useDeferredValue` and make sure it can skip urgent renders.
- **Is LCP poor?** Find the LCP element. Usually it is an image that is lazy-loaded, unprioritized or blocked behind JavaScript.
- **Is the entry bundle large?** Split by route. Look for one oversized dependency before micro-optimizing.
- **Is hydration slow on phones?** Reduce client components and serialized props before adding infrastructure.
- **Is the fix big and the measured gain small?** Stop. A June 2026 commenter on how Linear stays fast noted that none of its techniques were new. Bundle splitting, preloading and optimistic updates have been around for a decade. The difference was rigor in applying them at every layer. [HN on Linear's rigor](https://news.ycombinator.com/item?id=48442010)

## Review checklist

- Web Vitals are reported from real users with the route and device class. INP beacons include attribution.
- Every performance change links a trace or field data before and after.
- Timing is measured on a production or profiling build, never on a development build.
- No Effect chain sets state that triggers another Effect on mount. Performance Tracks show no cascading updates on hot paths.
- Fast-changing state lives close to where it is used. High-frequency values are not in broad contexts.
- Lists over a few hundred rows are virtualized or use `content-visibility`. Virtualized lists provide search if users need it.
- Routes are code-split. Heavy optional components are lazy-loaded with preload on intent.
- A bundle budget runs in CI. Large dependencies have a written justification.
- Client components receive only the fields they render.
- The LCP image is not lazy-loaded and has `fetchPriority="high"`. All images have dimensions.
- Fonts are self-hosted or preconnected, use `font-display` and have a size-adjusted fallback.
