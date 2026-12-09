# Debugging React applications

[Back to the guide](index.md)

## Start from the symptom, then pick the tool

React bugs fall into a small number of shapes. Each shape has a tool that answers it fastest. Reaching for the wrong tool is the most common way to lose an afternoon.

| Symptom | First tool | What it tells you |
|---|---|---|
| Wrong value on screen | React DevTools Components tab | Current props, state, hooks and the owner chain |
| Too many renders or a slow interaction | React DevTools Profiler, then Performance Tracks | Which components rendered, why and for how long |
| Console shows "Hydration failed" | The hydration diff in the error, then the server HTML | Which text or attribute differed between server and client |
| Something runs twice in development | Strict Mode knowledge | Whether your code is impure or lacks a cleanup |
| An error in production with a useless stack | Root error handlers plus source maps | The component stack and the release that failed |
| Slow or wrong Server Component output | Server logs and the server tracks | Which await blocked and what data crossed the boundary |

A 2025 commenter described the frustration that pushes people away from debuggers. Source maps work most of the time but fail in strange ways. React's frequent re-renders make breakpoints painful. They went back to console logs. That is a reasonable fallback. The tools in this chapter exist so that you need it less often. [HN on breakpoints and source maps in React](https://news.ycombinator.com/item?id=44312050)

## React DevTools

React DevTools is a browser extension with two panels. The [react.dev page on React Developer Tools](https://react.dev/learn/react-developer-tools) covers installation. It also covers a standalone version for Safari and React Native.

### Components panel

The Components panel shows the React tree, not the DOM tree. Select a component to see its props, state, hooks in call order, context values and the "rendered by" chain. You can edit props and state live. That is often faster than adding a log statement.

Habits that pay off:

- Use the eye icon to jump from a component to its DOM node. Use the picker to go the other way.
- Read hook values in order. A custom hook shows nested hooks. Give important hook values a label with `useDebugValue` when a library exposes many of them.
- Check the "rendered by" list. It is the owner chain. It names the component that created this element, which is often not the parent you expect.
- Turn on "Highlight updates when components render". Interact with the page. Components that flash on every keystroke are candidates for the Profiler.

A 2025 commenter called React DevTools good enough to catch almost every performance issue. Another 2025 commenter pointed out that DevTools already shows props and the component hierarchy, which covers most inspection needs. A 2026 author described the class of bug DevTools cannot see. A component never mounts because something in its import graph throws during module evaluation. DevTools, the Profiler and error boundaries all assume a render happened. For that class, read the browser console and the module stack trace first. [HN on DevTools catching most perf issues](https://news.ycombinator.com/item?id=43398346) · [HN on DevTools for props and hierarchy](https://news.ycombinator.com/item?id=45903432) · [HN on components that never rendered](https://news.ycombinator.com/item?id=48892666)

### Profiler panel

The Profiler records commits while you interact. Each commit shows which components rendered and how long they took. Enable "Record why each component rendered while profiling" in the settings. The Profiler then names the cause: props changed, state changed, hooks changed, or the parent rendered.

A 2025 commenter described a real codebase where the Profiler showed one component rendering 15 times on initial load. The cause was cascading `useEffect` hooks, each setting state that triggered the next. They knew the fix in principle but lacked the experience to unwind it safely. That story is common. The Profiler finds the problem in minutes. Fixing it means replacing effect chains with values derived during render, as chapter 3 explains. [HN on 15 renders from cascading effects](https://news.ycombinator.com/item?id=44716537)

You can measure the same thing in a test with the `<Profiler>` component. The [react.dev page on Profiler](https://react.dev/reference/react/Profiler) documents the `onRender` callback. The test below counts commits for two versions of a filtered list. The first syncs derived state in an Effect. The second derives the list during render.

```tsx
// Cascading update: render, commit, then an Effect sets state and renders again.
export function JobListSyncedInEffect({ jobs, query }: { jobs: Job[]; query: string }) {
  const [visible, setVisible] = useState(jobs);
  useEffect(() => {
    setVisible(jobs.filter((job) => matches(job, query)));
  }, [jobs, query]);
  return <ul>{visible.map((job) => <li key={job.id}>{job.title}</li>)}</ul>;
}

// Derived during render: one pass per change.
export function JobList({ jobs, query }: { jobs: Job[]; query: string }) {
  const visible = jobs.filter((job) => matches(job, query));
  return <ul>{visible.map((job) => <li key={job.id}>{job.title}</li>)}</ul>;
}
```

```tsx
function commitsFor(List: typeof JobList) {
  const phases: string[] = [];
  const onRender: ProfilerOnRenderCallback = (_id, phase) => phases.push(phase);
  render(
    <Profiler id="jobs" onRender={onRender}>
      <List jobs={jobs} query="roof" />
    </Profiler>,
  );
  return phases;
}

test('syncing derived state in an Effect costs an extra commit', () => {
  expect(commitsFor(JobListSyncedInEffect)).toEqual(['mount', 'update']);
});

test('deriving during render commits once', () => {
  expect(commitsFor(JobList)).toEqual(['mount']);
});
```

The Effect version also briefly shows the unfiltered list. A user on a slow device sees a flash. A test like this can guard a hot path against regressions after you fix it. Do not write one for every component.

The `<Profiler>` component adds overhead. React disables it in production builds unless you use the profiling build.

## Performance Tracks (React 19.2)

React 19.2 added custom tracks to the browser's Performance panel. They put React's work on the same timeline as network requests, JavaScript execution and paint. A 2026 commenter replying to a critique of JavaScript-heavy sites noted that the missing timing information had just been added in 19.2. [HN on Performance Tracks closing a gap](https://news.ycombinator.com/item?id=47031482)

The [React Performance Tracks reference](https://react.dev/reference/dev-tools/react-performance-tracks) describes each track. The ones you will use most:

- **Scheduler.** Four subtracks by priority: Blocking, Transition, Suspense and Idle. Each render pass shows its phases: the update that caused it, render, commit and remaining effects. Use this track to confirm that a slow update runs as a Transition and that urgent input stays in the Blocking lane.
- **Cascading updates.** React marks updates scheduled during a render pass. In development builds you can click the entry to see which component scheduled it. This is the timeline view of the effect chain from the previous section.
- **Components.** A flamegraph of component render durations and effect durations. Mount, Unmount, Reconnect and Disconnect markers show tree changes. Reconnect and Disconnect relate to `<Activity>`. In development builds, clicking a render entry shows which props changed.
- **Server Requests and Server Components.** Available in development. The first shows Promises that ended up in a Server Component, grouped so a library call appears as one span. The second shows Server Component render durations and the Promises they awaited.

Availability rules matter for planning. Tracks are on by default in development builds. Profiling builds show only the Scheduler track by default. The Components track then lists only components inside a `<Profiler>`, unless React DevTools is installed. Server tracks exist only in development. To profile a production-like build, alias `react-dom/client` to `react-dom/profiling` in your bundler. Check your framework's documentation first because some frameworks expose a flag for this.

A practical workflow for a slow interaction:

1. Reproduce in a production or profiling build. Development builds are slower and double-render under Strict Mode. They exaggerate some costs and hide others.
2. Record a short Performance profile around one interaction. Throttle the CPU to match your slowest supported device.
3. Find the long task. Look at the Scheduler track to see which lane it ran in and whether it was a cascading update.
4. Open the Components track below it to find the expensive subtree.
5. Switch to the React DevTools Profiler to learn why those components rendered.
6. Fix one cause and record again. Chapter 21 covers the fixes and how to measure INP.

## Owner stacks (React 19.1)

React 19.1 added owner stacks to development builds. An owner stack lists the components that created an element, not every component it sits under. The [captureOwnerStack reference](https://react.dev/reference/react/captureOwnerStack) explains the difference with an example. A component stack for an error deep in a layout includes every wrapper, fragment host and DOM element on the path. The owner stack names only the components whose code produced the failing element. That is usually where the bug is.

`captureOwnerStack()` returns a string in development and `null` in production. It works during render, in Effects, in React event handlers and inside the root error handlers. React's own warnings now include owner stacks. Read them before the component stack.

Use it to enrich a development error overlay or a dev-only report. Do not ship logic that depends on it. Production always gets `null`.

## Error reporting with root options

React 19 changed how errors reach your monitoring. Earlier versions threw caught errors more than once and logged three messages per error. React 19 logs one message with all the information. It also added two root options next to the existing `onRecoverableError`. The [createRoot reference](https://react.dev/reference/react-dom/client/createRoot) and the React 19 upgrade notes describe them:

- `onCaughtError` runs when an error boundary catches an error.
- `onUncaughtError` runs when no boundary catches it. React then unmounts the root.
- `onRecoverableError` runs when React recovers automatically. Hydration mismatches are the most common case.

Each receives the error and an object with `componentStack`. A small module turns them into reports:

```ts
import { captureOwnerStack } from 'react';
import type { RootOptions } from 'react-dom/client';

export type ErrorReport = {
  kind: 'caught' | 'uncaught' | 'recoverable';
  message: string;
  componentStack?: string;
  ownerStack?: string | null;
  release: string;
};

type RootErrorHandlers = Required<
  Pick<RootOptions, 'onCaughtError' | 'onUncaughtError' | 'onRecoverableError'>
>;

function messageOf(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}

export function createErrorHandlers(
  send: (report: ErrorReport) => void,
  release: string,
): RootErrorHandlers {
  const report = (kind: ErrorReport['kind'], error: unknown, componentStack?: string) =>
    send({
      kind,
      message: messageOf(error),
      componentStack,
      // Owner stacks exist only in development builds. Production returns null.
      ownerStack: captureOwnerStack(),
      release,
    });

  return {
    onCaughtError: (error, info) => report('caught', error, info.componentStack),
    onUncaughtError: (error, info) => report('uncaught', error, info.componentStack),
    onRecoverableError: (error, info) => report('recoverable', error, info.componentStack),
  };
}
```

Wire it in at the root: `createRoot(container, createErrorHandlers(sendToMonitoring, RELEASE))`. Use the same handlers with `hydrateRoot` for server-rendered apps. Most monitoring SDKs ship a React integration that does the same thing. Check that yours uses these options on React 19. Older integrations relied on errors being rethrown.

Three notes from testing this module:

- Supplying a handler replaces React's default logging for that kind of error. Call `console.error` yourself in development if you still want console output.
- Inside `act()`, React rethrows uncaught errors to the test and does not call `onUncaughtError`. To test the production path, render outside `act` and wait for the report.
- The component stack in production contains minified names. Upload source maps to your monitoring service and tag every report with the release. Without both, a production stack is close to useless.

```tsx
test('an error caught by a boundary is reported with its component stack', async () => {
  const app = mount(
    <ErrorBoundary fallback={<p role="alert">Invoice unavailable</p>}>
      <InvoicePanel />
    </ErrorBoundary>,
  );
  await act(async () => app.render());

  expect(app.container).toHaveTextContent('Invoice unavailable');
  expect(app.reports[0]).toMatchObject({ kind: 'caught', message: 'Invoice total missing' });
  expect(app.reports[0].componentStack).toMatch(/InvoiceTotal[\s\S]*InvoicePanel/);
  expect(app.reports[0].ownerStack).toContain('InvoicePanel');
});

test('an error with no boundary is reported as uncaught and the root unmounts', async () => {
  // Inside act(), React rethrows uncaught errors to the test instead of calling
  // onUncaughtError. Render outside act() to exercise the production path.
  const flags = globalThis as { IS_REACT_ACT_ENVIRONMENT?: boolean };
  flags.IS_REACT_ACT_ENVIRONMENT = false;
  try {
    const app = mount(<InvoicePanel />);
    app.render();
    await vi.waitFor(() => expect(app.reports.map((r) => r.kind)).toEqual(['uncaught']));
    expect(app.reports[0].componentStack).toContain('InvoiceTotal');
    expect(app.container).toBeEmptyDOMElement();
  } finally {
    flags.IS_REACT_ACT_ENVIRONMENT = true;
  }
});
```

The `mount` helper creates a container and a root with `createErrorHandlers`. It collects reports in an array. `InvoicePanel` renders an `InvoiceTotal` that throws.

A 2026 developer told a Show HN user that they could see the reported error in their monitoring service. It seemed to come from inside React, with no frames from their own code. That is the typical shape of a hydration error or an error thrown while React processes an update. The component stack is the missing piece. Send it with every report. [HN on an error with no app frames](https://news.ycombinator.com/item?id=46726250)

Place error boundaries by blast radius. Wrap each independent region of a page, such as a sidebar widget or a chart, so one failure does not blank the whole screen. Chapter 8 covers boundary placement together with Suspense.

## Strict Mode double invocation and how to read it

Strict Mode runs extra checks in development only. The [StrictMode reference](https://react.dev/reference/react/StrictMode) lists them. React renders components an extra time to find impure rendering. It runs Effects an extra time to find missing cleanups. It runs ref callbacks an extra time to find missing ref cleanups. It also warns about deprecated APIs. None of this happens in production.

Developers have been confused by this since React 18 introduced the Effect check. A 2022 Hacker News post warned that React 18 calls code twice in strict development mode. Replies explained the new check: React unmounts and remounts every component once on first mount and restores the previous state. A 2023 commenter called the old behavior of silencing the second render's console logs a design mistake. React has since changed course. With React DevTools installed, logs from the second render appear dimmed, and a DevTools setting can hide them. [HN PSA on React 18 double calls](https://news.ycombinator.com/item?id=30981983) · [HN on silenced console logs](https://news.ycombinator.com/item?id=35813433)

The defenders' argument still holds. A 2023 commenter explained that a fetch in an Effect runs twice under Strict Mode. Fixing that properly means aborting the stale request. That fix also handles responses that arrive out of order, which happens in production. A 2024 commenter summarized the intent: Strict Mode mounts twice specifically to surface bugs. [HN on Strict Mode exposing fetch races](https://news.ycombinator.com/item?id=34623042) · [HN on Strict Mode finding bugs](https://news.ycombinator.com/item?id=42355619)

React 19 refined the checks. During the double render, `useMemo` and `useCallback` reuse the result of the first call. Ref callbacks are double-invoked on mount. React 19.3 also double-invokes Effects during hydration. Server-rendered roots now get the same Effect check as client-rendered ones. Code that passed in a client-only test may now show a duplicate subscription in a server-rendered page during development.

How to read a double invocation:

| What you see twice | Meaning | Action |
|---|---|---|
| A log line in the component body | The render was run twice | Nothing, unless the render mutates something |
| A list that grows on every render | The render mutates shared data | Make the render pure |
| A subscription, socket or timer created twice | The Effect has no cleanup | Return a cleanup that undoes the setup |
| Two network requests | The Effect fetches without cancellation | Abort in cleanup or move fetching to a data library |
| An analytics event fired twice | Side effect lives in an Effect on mount | Usually acceptable in development. Fire it from the event handler if it represents a user action |

A worked example. A presence widget subscribes to a channel and forgets to unsubscribe:

```tsx
// Bug: the Effect subscribes but never unsubscribes.
export function OnlineCountLeaky({ channel }: { channel: PresenceChannel }) {
  const [online, setOnline] = useState<string[]>([]);
  useEffect(() => {
    channel.subscribe((names) => setOnline(names));
  }, [channel]);
  return <p>{online.length} technicians online</p>;
}

export function OnlineCount({ channel }: { channel: PresenceChannel }) {
  const [online, setOnline] = useState<string[]>([]);
  useEffect(() => {
    const unsubscribe = channel.subscribe((names) => setOnline(names));
    return () => {
      unsubscribe();
    };
  }, [channel]);
  return <p>{online.length} technicians online</p>;
}
```

```tsx
test('Strict Mode turns a missing cleanup into a visible second subscription', () => {
  const channel = createPresenceChannel();
  const { unmount } = render(<OnlineCountLeaky channel={channel} />, { reactStrictMode: true });
  expect(channel.listenerCount).toBe(2);
  unmount();
  expect(channel.listenerCount).toBe(2); // Still listening after the component is gone.
});

test('the fixed component holds one subscription and releases it', () => {
  const channel = createPresenceChannel();
  const { unmount } = render(<OnlineCount channel={channel} />, { reactStrictMode: true });
  expect(channel.listenerCount).toBe(1);

  act(() => channel.publish(['ana', 'li']));
  expect(screen.getByText('2 technicians online')).toBeInTheDocument();

  unmount();
  expect(channel.listenerCount).toBe(0);
});
```

React Testing Library's `reactStrictMode` option runs tests under the same checks. Turn it on globally with `configure({ reactStrictMode: true })` in your setup file. Leaks then fail in CI instead of reaching users. Strict Mode did not create the leak. The leaky component also keeps a dead listener after a real unmount in production. Strict Mode made the bug visible on the first mount.

A subtle trap: some subscription APIs deduplicate listeners. A `Set` or `addEventListener` ignores a second registration of the same function. If the Effect passes a stable function such as a state setter directly, the leak hides from the count. It still leaks on unmount. Test unmount, not only mount.

## Hydration errors

Hydration attaches React to HTML that the server already rendered. React expects the first client render to produce the same output. When it does not, React 19 throws away the mismatched subtree, renders it on the client and reports a recoverable error. The user sees a flash or loses focus. Event handlers on the mismatched part may misbehave until the client render finishes.

A March 2026 Show HN thread showed the user-facing side. A visitor reported that a search button never activated. The author recognized a hydration mismatch they had seen before but had not seen block functionality. They then confirmed that the error was breaking event handling for the language selector. Earlier in the thread they asked the visitor to try a private window with extensions disabled. Browser extensions that inject markup are a known cause of mismatches. A 2025 commenter took a firm line: a hydration error is an application logic error, comparable to undefined behavior. It is not a cosmetic warning. [HN on a hydration error blocking a button](https://news.ycombinator.com/item?id=47311546) · [HN on a mismatch breaking event handling](https://news.ycombinator.com/item?id=47311780) · [HN on checking extensions first](https://news.ycombinator.com/item?id=47311400) · [HN on hydration errors as logic errors](https://news.ycombinator.com/item?id=43603139)

React 19 made these errors much easier to read. React 18 logged several vague warnings per mismatch. React 19 logs one error with a diff. A 2025 commenter who left the App Router listed "inscrutable hydration errors" among their complaints, with the caveat "until recently". A 2024 New York Times engineering discussion described fixing hydration mismatches across millions of articles and tens of thousands of embedded interactives. The scale made safe rollout the main problem. [HN on hydration errors before React 19](https://news.ycombinator.com/item?id=43883654) · [HN on hydration mismatches at the NYT](https://news.ycombinator.com/item?id=40923031)

### Walkthrough: "Updated just now" on the server, "2 minutes ago" in the browser

A job page shows when a record was last updated. The component formats the time relative to the clock:

```tsx
export function formatAgo(updatedAt: number, now: number): string {
  const minutes = Math.floor((now - updatedAt) / 60_000);
  if (minutes < 1) return 'just now';
  return minutes === 1 ? '1 minute ago' : `${minutes} minutes ago`;
}

// Broken: the server and the browser read different clocks during render.
export function LastUpdatedBroken({ updatedAt }: { updatedAt: number }) {
  return <p>Updated {formatAgo(updatedAt, Date.now())}</p>;
}
```

**Step 1. Reproduce.** The bug depends on time passing between server render and hydration. A CDN-cached page makes it appear in production almost every time. A local dev server renders and hydrates within milliseconds and hides it. Reproduce it in a test by rendering with `renderToString` at one fake time and hydrating at another:

```tsx
async function serverThenClient(ui: React.ReactElement) {
  vi.setSystemTime(UPDATED_AT + 30_000); // The server renders 30 seconds after the update.
  const container = document.createElement('div');
  container.innerHTML = renderToString(ui);
  const serverHtml = container.innerHTML;
  document.body.append(container);

  vi.setSystemTime(UPDATED_AT + 150_000); // The browser hydrates two minutes later.
  const onRecoverableError = vi.fn();
  await act(async () => {
    hydrateRoot(container, ui, { onRecoverableError });
  });
  return { serverHtml, container, onRecoverableError };
}
```

**Step 2. Read the error.** React 19.3 reports this message through `onRecoverableError`. The ending is the useful part:

```text
Hydration failed because the server rendered text didn't match the client.
As a result this tree will be regenerated on the client. ...
  <LastUpdatedBroken updatedAt={1796806800000}>
    <p>
+     2 minutes ago
-     just now
```

Lines with `+` show the client value. Lines with `-` show the server value. The tree above them shows where the mismatch sits. The message also lists the usual causes. They are a `typeof window` branch, `Date.now()` or `Math.random()` in render, locale-dependent date formatting, external data that changed without a snapshot, invalid HTML nesting and browser extensions.

**Step 3. Classify the cause.** Ask which input differed between the two renders. Here it is the clock. Other common inputs are the time zone, the locale, `localStorage`, the viewport width and feature detection.

**Step 4. Fix by sharing a snapshot.** The first client render must use the same input as the server. Send the server's reading along with the HTML. Switch to live values after hydration:

```tsx
// Fixed: the first client render reuses the server's clock reading.
// The browser switches to its own clock after hydration.
export function LastUpdated({ updatedAt, renderedAt }: { updatedAt: number; renderedAt: number }) {
  const [now, setNow] = useState(renderedAt);
  useEffect(() => {
    setNow(Date.now());
    const id = setInterval(() => setNow(Date.now()), 60_000);
    return () => clearInterval(id);
  }, []);
  return <p>Updated {formatAgo(updatedAt, now)}</p>;
}
```

The test for the fix asserts that `onRecoverableError` is never called and that the text updates after hydration.

**Step 5. Choose among the other fixes when this one does not fit.**

- Render the value only on the client. Show a placeholder on the server and fill it in an Effect. This suits values that have no meaningful server equivalent, such as the viewport size.
- Format with an explicit time zone and locale on both sides. This suits absolute dates. Pass the user's time zone from a cookie or profile.
- Use `useSyncExternalStore` with a `getServerSnapshot` for browser stores such as `localStorage` or `matchMedia`. Chapter 3 covers the hook.
- Use `suppressHydrationWarning` only on a single element whose text is expected to differ, such as a timestamp you accept as stale. It works one level deep. It hides the error. It does not fix the content.
- Fix invalid nesting such as a `<div>` inside a `<p>`. The browser's HTML parser rearranges that markup before React sees it.

**Step 6. Report it.** Send `onRecoverableError` reports to monitoring with the page route. A spike after a deploy is often the first sign of a mismatch that only appears with real users' locales or extensions.

A 2025 commenter reminded readers that a `'use client'` component still renders on the server first. Hydration rules therefore apply to every client component in a server-rendered app, not only to Server Components. A 2025 commenter on SSR in general called brittle isomorphic code and inevitable hydration mismatches the cost of mixing SSR and CSR. That cost is real. The fixes above keep it bounded. [HN on 'use client' still rendering on the server](https://news.ycombinator.com/item?id=45115418) · [HN on the cost of isomorphic code](https://news.ycombinator.com/item?id=46140649)

## Debugging Server Components

Server Components run on the server. Browser DevTools cannot step through them and the Network tab shows only the serialized payload. A 2025 article on inspecting Server Component activity started from that loss. Its discussion noted that attaching a debugger works but lacks the summaries developers rely on in the Network tab. A 2025 commenter who left Next.js also complained that server actions are hard to inspect in the Network tab. [HN on losing the network tab with RSC](https://news.ycombinator.com/item?id=42802843) · [HN on missing request summaries](https://news.ycombinator.com/item?id=42803126) · [HN on opaque server actions](https://news.ycombinator.com/item?id=43883654)

Techniques that work:

- **Use the server tracks.** In development, the Performance panel shows Server Requests and Server Components tracks. Click a span to see where a Promise was created and what it resolved to. This answers "which await made the page slow".
- **Attach a Node debugger.** Start the dev server with `--inspect` and open the Node DevTools. Breakpoints in Server Components and Server Functions then work. Your framework documentation lists the exact command.
- **Log every data access with a label.** A thin wrapper makes slow awaits visible in server logs and in production traces:

```ts
// Wrap each data access in a Server Component so slow awaits show up in server logs.
// The label names the component and the query. Keep the wrapper in production;
// it costs one timer per call.
export async function timed<T>(label: string, work: () => Promise<T>): Promise<T> {
  const start = performance.now();
  try {
    return await work();
  } finally {
    const ms = Math.round(performance.now() - start);
    console.info(`[server] ${label} ${ms}ms`);
  }
}

// Usage inside an async Server Component:
//   const jobs = await timed('JobsPage listJobs', () => db.jobs.list({ techId }));
```

- **Read the payload.** The RSC payload in the Network tab shows the props passed to each client component. If a client component receives a whole user record when it needs a name, the payload shows it. That is a performance problem and possibly a data exposure. Chapter 24 covers the security side.
- **Check where errors surface.** An error thrown in a Server Component reaches the nearest error boundary in the client tree. Next.js and similar frameworks replace the message in production with a generic one and a digest. Match the digest to the server log entry. Never assume the client sees the real message.
- **Find waterfalls.** Sequential awaits in parent and child Server Components show up as staircase spans on the Server Components track. Start independent work in parallel. Chapter 9 explains the data access patterns.

## Debugging walkthrough: "it works in dev but not in production"

A form submits twice in production. Development shows no problem.

1. Do not blame Strict Mode. Strict Mode runs only in development. A production double submit is real.
2. Check the server logs. The two requests arrive about 300 milliseconds apart with identical bodies. That gap matches a fast double click, not a retry.
3. Throttle the network in the browser to a slow 4G profile and record a Performance profile. The Scheduler track shows two Blocking updates from two click events. The first request is still in flight when the second click lands.
4. Read the component. The submit button never reflects the pending state. On a local machine the request finishes in a few milliseconds and the page moves on before a second click is possible.
5. Fix both ends. Disable the button with `useFormStatus` while the Action is pending, as chapter 7 shows. Send an idempotency key with the request so the server ignores a duplicate. Add a component test that clicks twice while a deferred save is pending and asserts one call.

The general lesson: differences between dev and production usually come from build differences such as minification and environment variables. They also come from conditions that a laptop hides, such as slow networks, real locales and browser extensions. Strict Mode explains only differences in the other direction.

## Review checklist

- The team can name the right first tool for each symptom in the table above.
- React DevTools is installed and "Record why each component rendered" is on when profiling.
- Slow interactions are profiled in a production or profiling build with Performance Tracks.
- Root error handlers report caught, uncaught and recoverable errors with the component stack and the release.
- Source maps are uploaded to monitoring for every release.
- Tests run with `reactStrictMode: true`. Effects that subscribe return a cleanup. Unmount is tested.
- Server-rendered pages have zero recoverable hydration errors in monitoring. Any spike after a deploy is investigated.
- Clock, locale and storage reads in render use a server snapshot, a client-only render or `useSyncExternalStore`.
- `suppressHydrationWarning` appears only on single elements with an explanatory comment.
- Server Component data access is labeled in logs. Waterfalls are checked on the server tracks.
- Server errors are matched to client reports by digest, not by message.
