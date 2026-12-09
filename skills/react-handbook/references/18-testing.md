# Testing React applications

[Back to the guide](index.md)

## Decide what a test is for before you pick a tool

A React test earns its place when it catches a failure that a user or an operator would notice. Every other reason is weaker. A suite that breaks on every refactor teaches the team to update snapshots without reading them. A suite that never fails teaches the team nothing. Start each new test by naming the failure it exists to catch. Then pick the cheapest level that still contains the code responsible for that failure.

React makes the level question harder than it is in backend code. A component mixes rendering, state, effects, network access and browser APIs in one function. A 2025 commenter described React Testing Library as sound in principle and then explained why it gets hard in practice. Once effects, hooks and DOM side effects are woven into component logic, isolating any one of them becomes very difficult. A 2026 discussion of the term "unit test" made the same point from the other side. The tests that Testing Library encourages are integration tests of a component tree. Calling them unit tests muddies the conversation about what each layer should cover. [HN on effects making components hard to test](https://news.ycombinator.com/item?id=45618558) · [HN on Testing Library and unit testing terminology](https://news.ycombinator.com/item?id=47912642)

The handbook uses four levels in this chapter:

| Level | What runs | Typical tool | Catches |
|---|---|---|---|
| Logic | Plain functions, reducers, schemas | Vitest | Wrong calculations, invalid transitions, parsing |
| Component | A component tree in a simulated DOM | Vitest, jsdom, React Testing Library, MSW | Wrong output for given state, broken interactions, error and loading states |
| Browser component | One component in a real browser | Playwright component tests, Vitest browser mode | Layout, focus, real events, CSS-dependent behavior |
| End to end | The deployed app with a real server | Playwright | Routing, auth, server integration, deployment configuration |

Our synthesis: move logic out of components when it has many cases. Test the logic directly at the first level. Test each screen's behavior at the component level with a mocked network. Keep a small number of end-to-end journeys for the paths that make money or prevent harm. A 2025 commenter who writes Svelte and React made the first point concretely. Business logic tested as a hook or a plain module is easy. Trouble starts when state, effects and rendering are tangled in one component. A 2025 comment on model design added that pure models are testable without simulating button presses. UI tests that inspect pixels are fragile because the UI changes quickly. [HN on testing logic as a hook](https://news.ycombinator.com/item?id=43093457) · [HN on pure models and testability](https://news.ycombinator.com/item?id=45155140)

## The unit versus integration debate for UI

Hacker News has argued about this for a decade. The positions are clearer than the arguments suggest.

One camp writes few component tests. A 2024 Ask HN thread asked whether any React test framework was worth it. Several practitioners answered that they unit test utility functions and API helpers and then cover the frontend with Playwright or Puppeteer in a real browser. Another reply described the same split: unit tests for utilities, end-to-end tests for flows, and React Testing Library only for the few components with real internal logic such as tree pickers. A 2025 commenter on a small, experienced team went further. They prefer a majority of end-to-end and UI tests because nothing else tells them the app works. [HN on skipping component tests](https://news.ycombinator.com/item?id=40468382) · [HN on reserving RTL for complex components](https://news.ycombinator.com/item?id=40473189) · [HN on preferring end-to-end tests](https://news.ycombinator.com/item?id=42702066)

The other camp follows the "mostly integration" advice. One 2024 reply reported about 90 percent coverage from around 100 Testing Library integration tests that act as a user would. [HN on mostly integration tests](https://news.ycombinator.com/item?id=40479170)

The disagreement resolves once you look at the conditions behind each answer:

- End-to-end heavy suites work when the app is small, the team is small and the backend is cheap to stand up. They fail when the suite grows past a few minutes or depends on shared environments. A January 2025 commenter called UI test code the biggest nightmare in frontend work because web UIs accumulate jank. Slow APIs, websockets and invisible elements all produce false failures. [HN on UI test jank](https://news.ycombinator.com/item?id=42649055)
- Component-level suites work when the network is mocked at a stable boundary and queries follow the accessibility tree. They fail when tests reach into implementation details or mock every module.
- A 2025 reply in a testing thread drew a useful line. A test that fakes the API and the database offline is a hermetic frontend test. It is not an end-to-end test, and naming it honestly keeps the team from believing the deployment path is covered. [HN on hermetic tests versus end to end](https://news.ycombinator.com/item?id=45539848)

Decision tests:

- Does the behavior depend on server state, auth cookies or routing configuration? Cover it end to end.
- Does it depend on component state, loading and error branches, or form handling? Cover it at the component level with MSW.
- Does it depend on layout, scrolling, focus traps or real pointer events? Cover it in a real browser.
- Is it a calculation with many cases? Extract it and test it as plain logic.

## React Testing Library principles

React Testing Library renders components into a DOM and gives you queries that find elements the way a user or an assistive technology would. Its guiding principle is that a test should resemble the way the software is used. The [Testing Library guiding principles](https://testing-library.com/docs/guiding-principles) and the [query priority guide](https://testing-library.com/docs/queries/about) are short and worth reading in full.

Query priority in practice:

1. `getByRole` with a `name`. This covers buttons, links, headings, form controls, lists, alerts and dialogs. It fails when the element has no accessible name. That failure is a real accessibility bug.
2. `getByLabelText` for form fields.
3. `getByText` for non-interactive content.
4. `getByTestId` as a last resort, for elements that have no role or text a user would recognize.

A June 2025 commenter put the benefit plainly. A test that clicks "Enable Frobzinator" survives refactors that would break a test that clicks the seventh button. When someone removes the accessible name, the test fails and points at the cause. A 2025 critic called the library's black-box approach dogmatic and noted that UI copy rarely stays stable for long. Both are right. The handbook's recommendation is to query by role and accessible name, and to keep user-facing strings in one place when they change often. Use a regular expression for the stable part of a long label. [HN on accessibility-tree selectors](https://news.ycombinator.com/item?id=44316003) · [HN on RTL being dogmatic about copy](https://news.ycombinator.com/item?id=43093275)

Three query families behave differently:

- `getBy*` throws when nothing matches. Use it for elements that must exist now.
- `queryBy*` returns `null`. Use it only to assert absence.
- `findBy*` returns a promise and retries until the element appears or a timeout passes. Use it for anything that appears after an async step.

Use `@testing-library/user-event` for interactions. Call `userEvent.setup()` once per test and await every call. It dispatches the full sequence of events a browser would send for a click or a keystroke. `fireEvent` dispatches a single synthetic event and skips focus and keyboard behavior.

A 2024 commenter warned about the most expensive failure in this style. Many of their team's tests passed when they should have failed. Flipping the condition or breaking the component did not turn them red. The cause is usually an assertion that never runs, a `queryBy` where a `getBy` was needed, or a `findBy` that is never awaited. Before you commit a new test, break the code it protects and watch the test fail. [HN on tests that pass when they should fail](https://news.ycombinator.com/item?id=40729174)

## Vitest setup

Vitest runs tests through Vite's transform pipeline. It reuses your Vite config, so aliases and JSX settings match the app. A 2025 commenter said Vitest "just works" and paves over TypeScript configuration problems that made Jest collapse under its own weight. Another 2025 thread described ESM-only packages such as MSW and faker dropping Jest support, with Vitest as the usual way out. Vitest is not always faster. A July 2026 commenter measured it at 1.5 to 2 times slower than Jest on a very large codebase with a circular module graph. Measure before you migrate a big suite for speed alone. [HN on Vitest working out of the box](https://news.ycombinator.com/item?id=44783969) · [HN on ESM-only packages leaving Jest](https://news.ycombinator.com/item?id=45528172) · [HN on Vitest being slower on one codebase](https://news.ycombinator.com/item?id=48763437)

A minimal setup for React component tests:

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./setup.ts'],
  },
});
```

```ts
// setup.ts
import '@testing-library/jest-dom/vitest';
```

React Testing Library unmounts rendered trees after each test when globals are enabled. It also sets `IS_REACT_ACT_ENVIRONMENT` for you. If you call React's `act` without the library, set that flag yourself. Chapter 19 shows a case where that matters.

jsdom is a simulation. It has no layout, no real focus rendering and incomplete support for some browser APIs. Tests that depend on element sizes, `IntersectionObserver` behavior or CSS will either need stubs or a real browser. Vitest's [browser mode](https://vitest.dev/guide/browser/) runs the same test files in a real browser through a Playwright or WebdriverIO provider. Consider it for component suites that keep hitting jsdom gaps.

## `act` and async utilities

React batches updates and runs effects after commit. `act` tells React to flush all of that before your assertions run. The [react.dev page on act](https://react.dev/reference/react/act) recommends the async form, `await act(async () => ...)`. React Testing Library already wraps `render`, user-event calls and its async helpers in `act`. Most tests never call `act` directly.

You still need it in three cases:

- You resolve a promise that the component is waiting on. Wrap the resolution in `await act(async () => ...)` so React processes the resulting updates.
- You advance fake timers. Wrap `vi.advanceTimersByTime` in `act`.
- You render with `createRoot` or `hydrateRoot` yourself, as chapter 19 does for error reporting and hydration.

A 2025 commenter remembered the pre-17 era when test code never knew whether callbacks had settled. They blamed hours of wasted time on that, together with slow suites. Today the rule is simpler. Await every user-event call. Use `findBy*` for things that appear later. Wrap manual promise resolution and timer advancement in `act`. When you see the warning that an update "was not wrapped in act", something changed state after the test stopped waiting. Find that async step and await it. Do not silence the warning. [HN on the cost of unsettled callbacks](https://news.ycombinator.com/item?id=43597847)

A hook test with fake timers:

```ts
import { act, renderHook } from '@testing-library/react';
import { useDebouncedValue } from './useDebouncedValue';

beforeEach(() => vi.useFakeTimers());
afterEach(() => vi.useRealTimers());

test('publishes only the last value after the delay', async () => {
  const { result, rerender } = renderHook(({ query }) => useDebouncedValue(query, 300), {
    initialProps: { query: 'b' },
  });

  rerender({ query: 'bo' });
  rerender({ query: 'boi' });
  await act(async () => vi.advanceTimersByTime(299));
  expect(result.current).toBe('b');

  await act(async () => vi.advanceTimersByTime(1));
  expect(result.current).toBe('boi');
});
```

The hook itself is a plain `useEffect` with a `setTimeout` and a cleanup. The test checks the boundary at 299 and 300 milliseconds. Boundary checks catch off-by-one errors that "wait a bit and see" tests miss.

## Worked example: testing an Action with `useOptimistic`

React 19 Actions move async mutation into a function passed to a form's `action` prop. `useOptimistic` shows a provisional result while the Action runs. Chapter 7 covers the API in depth. Here the focus is how to test it.

The component below adds a note. It shows the note at once with a "saving" marker. It keeps the note when the save succeeds. It removes the note and shows an alert when the save fails.

```tsx
import { startTransition, useOptimistic, useState } from 'react';

export type Note = { id: string; text: string; pending?: boolean };
export type SaveNote = (text: string) => Promise<Note>;

export function NoteComposer({ initialNotes, saveNote }: { initialNotes: Note[]; saveNote: SaveNote }) {
  const [notes, setNotes] = useState(initialNotes);
  const [error, setError] = useState<string | null>(null);
  const [optimisticNotes, addOptimisticNote] = useOptimistic(
    notes,
    (current: Note[], text: string) => [
      ...current,
      { id: `pending-${current.length}`, text, pending: true },
    ],
  );

  async function addNote(formData: FormData) {
    const text = String(formData.get('text') ?? '').trim();
    if (!text) return;
    setError(null);
    addOptimisticNote(text);
    try {
      const saved = await saveNote(text);
      startTransition(() => setNotes((current) => [...current, saved]));
    } catch {
      setError('Could not save the note. Try again.');
    }
  }

  return (
    <section aria-labelledby="notes-heading">
      <h2 id="notes-heading">Notes</h2>
      <ul>
        {optimisticNotes.map((note) => (
          <li key={note.id} aria-busy={note.pending ? true : undefined}>
            {note.text}
            {note.pending ? ' (saving…)' : ''}
          </li>
        ))}
      </ul>
      <form action={addNote}>
        <label htmlFor="note-text">New note</label>
        <input id="note-text" name="text" />
        <button type="submit">Add note</button>
      </form>
      {error && <p role="alert">{error}</p>}
    </section>
  );
}
```

The save function is a prop. In production it is a Server Function or a fetch wrapper. In the test it returns a promise that the test controls. That control is the key technique. A mock that resolves immediately hides the pending state. A real timer makes the test slow and flaky. A deferred promise lets the test assert the pending state, then resolve or reject at a moment it chooses.

```ts
export function deferred<T>() {
  let resolve!: (value: T) => void;
  let reject!: (reason: unknown) => void;
  const promise = new Promise<T>((res, rej) => {
    resolve = res;
    reject = rej;
  });
  return { promise, resolve, reject };
}
```

```tsx
test('shows the note while it saves and keeps it once the server confirms', async () => {
  const user = userEvent.setup();
  const save = deferred<Note>();
  const saveNote = vi.fn(() => save.promise);
  render(<NoteComposer initialNotes={[]} saveNote={saveNote} />);

  await user.type(screen.getByLabelText('New note'), 'Call the plumber');
  await user.click(screen.getByRole('button', { name: 'Add note' }));

  expect(await screen.findByRole('listitem')).toHaveTextContent('Call the plumber (saving…)');
  expect(saveNote).toHaveBeenCalledWith('Call the plumber');

  await act(async () => save.resolve({ id: 'n1', text: 'Call the plumber' }));

  expect(screen.getByRole('listitem')).toHaveTextContent(/^Call the plumber$/);
  expect(screen.getByLabelText('New note')).toHaveValue('');
  expect(screen.queryByRole('alert')).not.toBeInTheDocument();
});

test('rolls the optimistic note back and explains the failure', async () => {
  const user = userEvent.setup();
  const save = deferred<Note>();
  render(<NoteComposer initialNotes={[]} saveNote={() => save.promise} />);

  await user.type(screen.getByLabelText('New note'), 'Order parts');
  await user.click(screen.getByRole('button', { name: 'Add note' }));
  expect(await screen.findByRole('listitem')).toHaveTextContent('saving');

  await act(async () => save.reject(new Error('503')));

  expect(screen.queryByRole('listitem')).not.toBeInTheDocument();
  expect(screen.getByRole('alert')).toHaveTextContent('Could not save the note');
});
```

A failure from the first draft of this test is worth sharing. The draft asserted that the input was empty right after the click. The assertion failed. React resets an uncontrolled form after its Action completes. The reset does not happen when the submit starts. The field still holds the text while the save is pending. The corrected test checks the empty field after the promise resolves. This matches what a user sees: the text stays in the box until the save finishes. Write the assertion order to follow the user's timeline, and let the failing assertion teach you the real timeline when your model is wrong.

Two more rules for Action tests:

- Settle every deferred promise you create. A test that ends with an Action still pending can leave state behind and produce confusing results in later tests.
- Test the Server Function separately. The component test proves the UI reacts correctly to success and failure. The function's validation and authorization need their own tests at the logic or server level. Chapter 10 covers that boundary.

## Worked example: Suspense, error boundaries and MSW

Data loading has three states that users see: loading, success and failure. Most bugs live in the last one. Mock Service Worker (MSW) intercepts requests at the network layer. Your component's real fetch code runs. Only the response is fake. That means a test exercises URL building, headers, status handling and JSON parsing.

The component uses TanStack Query's `useSuspenseQuery`, a Suspense boundary for loading and an error boundary for failure. React still requires a class to implement an error boundary. Most codebases use the `react-error-boundary` package instead of writing that class. A 2025 commenter pointed out this is one of the last places where class components remain unavoidable. Chapter 26 shows the class form for teams that maintain their own. [HN on error boundaries needing classes](https://news.ycombinator.com/item?id=43423862)

```tsx
import { Suspense } from 'react';
import { useQueryErrorResetBoundary, useSuspenseQuery } from '@tanstack/react-query';
import { ErrorBoundary } from 'react-error-boundary';

export type Ticket = { id: number; title: string };
export const TICKETS_URL = 'https://api.example.test/tickets';

export async function fetchTickets(): Promise<Ticket[]> {
  const response = await fetch(TICKETS_URL);
  if (!response.ok) throw new Error(`Tickets request failed with ${response.status}`);
  return (await response.json()) as Ticket[];
}

function TicketList() {
  const { data } = useSuspenseQuery({ queryKey: ['tickets'], queryFn: fetchTickets });
  if (data.length === 0) return <p>No open tickets.</p>;
  return (
    <ul aria-label="Tickets">
      {data.map((ticket) => (
        <li key={ticket.id}>{ticket.title}</li>
      ))}
    </ul>
  );
}

export function TicketBoard() {
  const { reset } = useQueryErrorResetBoundary();
  return (
    <ErrorBoundary
      onReset={reset}
      fallbackRender={({ resetErrorBoundary }) => (
        <div role="alert">
          <p>Tickets failed to load.</p>
          <button onClick={resetErrorBoundary}>Retry</button>
        </div>
      )}
    >
      <Suspense fallback={<p>Loading tickets…</p>}>
        <TicketList />
      </Suspense>
    </ErrorBoundary>
  );
}
```

The test file sets up one MSW server with a default handler. Individual tests override it with `server.use`. A `{ once: true }` handler answers one request and then falls back to the default. That models "fail once, succeed on retry" without counters.

```tsx
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get(TICKETS_URL, () =>
    HttpResponse.json([
      { id: 1, title: 'Replace boiler valve' },
      { id: 2, title: 'Inspect roof' },
    ]),
  ),
);

beforeAll(() => server.listen({ onUnhandledFrame: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

function renderBoard() {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={client}>
      <TicketBoard />
    </QueryClientProvider>,
  );
}

test('shows the empty state', async () => {
  server.use(http.get(TICKETS_URL, () => HttpResponse.json([])));
  renderBoard();
  expect(await screen.findByText('No open tickets.')).toBeInTheDocument();
});

test('recovers from a server error when the user retries', async () => {
  const consoleError = vi.spyOn(console, 'error').mockImplementation(() => {});
  server.use(http.get(TICKETS_URL, () => new HttpResponse(null, { status: 500 }), { once: true }));
  const user = userEvent.setup();
  renderBoard();

  expect(await screen.findByRole('alert')).toHaveTextContent('Tickets failed to load.');
  await user.click(screen.getByRole('button', { name: 'Retry' }));
  expect(await screen.findByText('Inspect roof')).toBeInTheDocument();
  consoleError.mockRestore();
});
```

Details that matter:

- Create a new `QueryClient` per test. A shared client caches data between tests and hides failures.
- Turn retries off in tests. TanStack Query retries failed queries three times by default. A test for the error state would otherwise wait for every retry.
- Make unhandled requests fail the test. MSW 3 renamed this option to `onUnhandledFrame`. Older guides use `onUnhandledRequest`. A request with no handler usually means the code called a URL you did not expect.
- React reports errors caught by a boundary through `console.error` by default. The spy keeps the output clean in the one test that expects an error. Do not install a global console silencer. It hides real warnings.
- Check the [MSW Node integration guide](https://mswjs.io/docs/integrations/node) when you upgrade. The library's import paths and option names changed between majors.

The same handlers can run in the browser during development. That lets designers and developers see the error state without breaking a real server.

A 2026 commenter warned that AI assistants reach for `vi.mock` far too readily. Module mocks replace your own code with fakes. The test then checks that the fake behaves like the fake. Prefer MSW for network boundaries and plain props or context for other dependencies. Reserve module mocks for code you truly cannot control, such as a third-party SDK that opens sockets on import. [HN on overusing module mocks](https://news.ycombinator.com/item?id=48697131)

## Snapshot tests

Snapshot tests store rendered output and fail when it changes. The debate about them is old and still unresolved. A July 2025 critic called a snapshot a codified "trust me" with no statement of what it asserts. They had never seen a team that did not update snapshots on every small change. A reply defended them. A diff of changed UI or API output is useful, and approving fifty identical CSS changes is quick. A third commenter described the outcome they see: after the fourth identical failure they stop reading and regenerate. A January 2025 reply argued that the problem is granularity. Snapshot only the relevant fragment, and a failure will mean something broke. [HN on snapshots as unstated assertions](https://news.ycombinator.com/item?id=44482708) · [HN defending snapshot diffs](https://news.ycombinator.com/item?id=44483027) · [HN on regenerating snapshots without reading](https://news.ycombinator.com/item?id=44511396) · [HN on narrow snapshots](https://news.ycombinator.com/item?id=42625155)

The handbook's recommendation:

- Never snapshot a whole page or a large component. Nobody reviews those diffs.
- Snapshot small, stable fragments where the exact output is the contract. Good examples are a serialized API payload, a generated query string or the accessible structure of a list.
- Prefer inline snapshots. The expected output then sits in the test and reviewers see it.
- Consider snapshotting the accessibility tree instead of HTML. A 2025 commenter suggested snapshotting the semantic tree instead of pixels. Playwright's [ARIA snapshots](https://playwright.dev/docs/aria-snapshots) do exactly that. Class name churn does not break them. [HN on semantic tree snapshots](https://news.ycombinator.com/item?id=44297449)

A narrow inline snapshot from the ticket test:

```tsx
test('shows a loading state and then the tickets', async () => {
  renderBoard();
  expect(screen.getByText('Loading tickets…')).toBeInTheDocument();
  const list = await screen.findByRole('list', { name: 'Tickets' });
  expect(list).toMatchInlineSnapshot(`
    <ul
      aria-label="Tickets"
    >
      <li>
        Replace boiler valve
      </li>
      <li>
        Inspect roof
      </li>
    </ul>
  `);
});
```

Visual regression testing is a different tool. It compares screenshots in a real browser. It catches CSS regressions that no DOM assertion will. Run it in a pinned browser and operating system image. A 2026 commenter noted that pixel comparisons were flaky across machines because fonts and rendering differ. [HN on flaky visual diffs](https://news.ycombinator.com/item?id=50016569)

## Playwright for components and end-to-end journeys

### Component tests in a real browser

Recent Playwright releases changed the component testing model. The experimental `@playwright/experimental-ct-react` package is gone. Component tests are now ordinary Playwright tests that use a built-in `mount` fixture. Your own dev server serves a small gallery page. The gallery renders "stories". A story is a named export that puts a component into one scenario. The [Playwright component testing guide](https://playwright.dev/docs/test-components) explains the gallery contract. If you still use the experimental package, the guide says to stay on Playwright 1.62 until you migrate.

The design has a consequence for tests. Callbacks no longer cross from Node.js into the browser. The story owns the fake server and any recorded state. The test only interacts and asserts.

```tsx
// NoteComposer.story.tsx
import { useState } from 'react';
import { NoteComposer, type Note } from './NoteComposer';

export const SavesAfterDelay = ({ delayMs = 200 }: { delayMs?: number }) => {
  const [sent, setSent] = useState<string[]>([]);
  const saveNote = async (text: string): Promise<Note> => {
    setSent((previous) => [...previous, text]);
    await new Promise((resolve) => setTimeout(resolve, delayMs));
    return { id: crypto.randomUUID(), text };
  };
  return (
    <>
      <NoteComposer initialNotes={[]} saveNote={saveNote} />
      <form hidden>
        <input data-testid="sent" readOnly value={JSON.stringify(sent)} />
      </form>
    </>
  );
};

export const AlwaysFails = () => (
  <NoteComposer
    initialNotes={[{ id: 'n1', text: 'Existing note' }]}
    saveNote={async () => {
      throw new Error('503');
    }}
  />
);
```

```ts
// note-composer.spec.ts
import { test, expect } from '@playwright/test';
import type { SavesAfterDelay } from './NoteComposer.story';

test('a saved note survives the round trip', async ({ mount }) => {
  const component = await mount<typeof SavesAfterDelay>('NoteComposer/SavesAfterDelay', {
    delayMs: 300,
  });
  await component.getByLabel('New note').fill('Check smoke alarms');
  await component.getByRole('button', { name: 'Add note' }).click();

  await expect(component.getByRole('listitem')).toHaveText('Check smoke alarms (saving…)');
  await expect(component.getByRole('listitem')).toHaveText('Check smoke alarms');
  await expect(component.getByTestId('sent')).toHaveValue('["Check smoke alarms"]');
});

test('a failed save keeps the existing list intact', async ({ mount }) => {
  const component = await mount('NoteComposer/AlwaysFails');
  await component.getByLabel('New note').fill('Will fail');
  await component.getByRole('button', { name: 'Add note' }).click();

  await expect(component.getByRole('alert')).toContainText('Could not save');
  await expect(component.getByRole('list')).toMatchAriaSnapshot(`
    - list:
      - listitem: Existing note
  `);
});
```

Playwright's assertions retry until they pass or time out. That makes them a good fit for optimistic UI, where the text changes twice. The hidden input records what the story's fake server received. That replaces a mock function spy, which cannot cross the process boundary.

Use browser component tests for the cases jsdom cannot model: focus traps in dialogs, scroll containers, drag and drop, and anything that reads layout. A 2025 commenter used Playwright together with Testing Library for component and mocked-flow tests. A 2025 Svelte thread recommended Storybook plus browser testing over snapshots and fake DOMs for a legacy app. Both reflect the same shift toward real browsers that a 2024 commenter called the next frontier after jsdom. [HN on Playwright with RTL](https://news.ycombinator.com/item?id=46379128) · [HN on Storybook and browser tests](https://news.ycombinator.com/item?id=43099797) · [HN on moving off jsdom](https://news.ycombinator.com/item?id=40727670)

### End-to-end journeys

Keep end-to-end tests few and valuable. Each one should map to a journey whose failure would page someone.

```ts
import { test, expect } from '@playwright/test';

test('a technician closes a job and the office sees it', async ({ page }) => {
  await page.goto('/jobs/1042');
  await page.getByRole('button', { name: 'Mark job complete' }).click();
  await page.getByLabel('Completion notes').fill('Replaced valve. Tested pressure.');
  await page.getByRole('button', { name: 'Submit' }).click();

  await expect(page.getByRole('status')).toHaveText('Job 1042 completed');

  await page.goto('/office/jobs?status=completed');
  await expect(page.getByRole('row', { name: /1042/ })).toBeVisible();
});
```

Rules that keep end-to-end suites healthy:

- Seed data through an API or a fixture script. Never depend on data left by another test.
- Use role and label locators. They double as an accessibility check.
- Never use fixed sleeps. Wait for a visible outcome.
- Record traces on retry. A trace shows the DOM, network and console at each step. It turns a flaky failure into a diagnosis.
- Run the suite against a production build. Development builds behave differently, as chapter 19 explains for Strict Mode.

## Testing Server Components and Server Functions

React Testing Library does not render async Server Components. The handbook's recommendation is to keep them thin. Move data access into functions that you test as plain logic. Test the client components they render at the component level. Cover the full server render with Playwright against a running app. Server Functions are endpoints. Test their validation and authorization as functions with direct calls. Chapter 9 and chapter 10 explain why those checks belong inside each function.

## Debugging walkthrough: a flaky test in CI

Symptom: `TicketBoard` tests pass locally and fail one run in twenty on CI with "Unable to find role alert".

1. Read the failure output. Testing Library prints the DOM at the moment of failure. It shows the ticket list. The error branch never rendered.
2. Suspect shared state. The test file created one `QueryClient` at module scope. A previous test cached a successful response. The CI job runs tests in shuffled order. Whenever the error test ran after a success test, it read cached data and never sent a request.
3. Confirm with MSW. Add `server.events.on('request:start', ...)` logging. The failing run shows no request for the error test.
4. Fix by creating the client inside `renderBoard`. Add `onUnhandledFrame: 'error'` so a future unexpected request also fails loudly.
5. Prove the fix. Run the file with `--sequence.shuffle` several times. Then break the error branch in the component and confirm the test goes red.

The same pattern explains most flaky React tests: shared caches, unawaited async steps, real timers and leaking global handlers.

## Review checklist

- Each test names the failure it catches. Logic with many cases is tested outside components.
- Queries use role and accessible name first. Test IDs are rare and justified.
- Every user-event call is awaited. Async appearance uses `findBy*`. Manual promise resolution and timer advancement sit inside `act`.
- Action tests control the server call with a deferred promise and cover success, failure and rollback.
- Network is mocked with MSW at the HTTP boundary. Unhandled requests fail the test. Module mocks are rare.
- Each test gets a fresh query client and fresh handlers.
- Error boundary and Suspense fallbacks have at least one test each.
- Snapshots are small, inline and reviewed. Large DOM snapshots are deleted.
- Browser component tests cover layout, focus and real events that jsdom cannot.
- End-to-end tests cover a short list of critical journeys against a production build, with traces on retry.
- Every new test was seen failing once against broken code.
