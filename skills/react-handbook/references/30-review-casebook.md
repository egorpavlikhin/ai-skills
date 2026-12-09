# Review casebook: nine worked React reviews

[Back to the guide](index.md)

This chapter is a set of worked code reviews. Each case shows a short excerpt as it arrived in a pull request. Then it lists the reviewer's findings and the reasoning behind them. It ends with a corrected version. The excerpts are small on purpose. Real pull requests hide the same problems inside larger diffs.

The corrected versions were run against React 19.3 in a scratch project with Vitest and React Testing Library. Where a case makes a behavioral claim, a test backs it. Examples are a render count, a lost input value or a compiled output. Server-only cases were type-checked against local stubs.

The findings use three labels.

- **Blocker.** The change is wrong, unsafe or inaccessible. It does not merge as is.
- **Should fix.** The change works but will cost the team later. Fix it in this pull request unless there is a reason not to.
- **Nit.** Style or naming. The author may ignore it.

A 2024 commenter described a team habit worth copying. A new `useEffect` in a pull request triggers a closer review. Juniors learned to ask how to do something without an effect before opening the pull request. That kind of shared expectation does more than any single review. The handbook's recommendation is to write the team's review rules down and link each one to a case like those below. [HN on scrutinizing new effects in review](https://news.ycombinator.com/item?id=38996452)

## Case 1: an effect that copies props into state

### The excerpt

```tsx
export function JobPickerBefore({ jobs, region }: { jobs: Job[]; region: string }) {
  const [visible, setVisible] = useState<Job[]>([]);
  const [selectedId, setSelectedId] = useState<string | null>(null);

  useEffect(() => {
    setVisible(jobs.filter((j) => j.region === region));
    setSelectedId(null); // reset the selection when the region changes
  }, [jobs, region]);

  return <JobList jobs={visible} selectedId={selectedId} onSelect={setSelectedId} />;
}
```

### Findings

1. **Should fix.** `visible` is derived from props. Storing it in state means the first render shows an empty list. The effect then triggers a second render with the real list. The test counts two renders for one mount.
2. **Should fix.** The selection reset runs after the new region has already rendered once with the old selection. For one frame the UI can show a job selected that is not in the list.
3. **Nit.** The comment explains what the effect does. It should explain why a reset is needed at all.

### Reasoning

Effects synchronize with systems outside React. Filtering an array is not outside React. The React docs page "You Might Not Need an Effect" covers both patterns in this excerpt. A 2025 commenter summarized it. When state depends on other state, compute it inline. When state must reset because a prop changed, there are better tools than an effect. A 2025 commenter saw a component render 15 times on initial load because of cascading effects. The team lacked a clear way to unwind them. This excerpt is how such cascades start. [HN on computing derived state inline](https://news.ycombinator.com/item?id=43616644) · [HN on cascading effects](https://news.ycombinator.com/item?id=44716537) · [react.dev on You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

The reset has a cleaner tool. A `key` tells React that a different region is a different picker. React then discards the old state with the old instance. [react.dev on preserving and resetting state](https://react.dev/learn/preserving-and-resetting-state)

### The corrected version

```tsx
export function JobPicker({ jobs, region }: { jobs: Job[]; region: string }) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const visible = jobs.filter((j) => j.region === region);
  return <JobList jobs={visible} selectedId={selectedId} onSelect={setSelectedId} />;
}

// At the call site:
<JobPicker key={region} jobs={jobs} region={region} />
```

The test confirms one render on mount and a cleared selection after the region changes. If the filter were expensive, React Compiler would cache it. Without the compiler, wrap it in `useMemo`. The compute stays in render either way.

One caution for large refactors. A 2026 commenter asked an AI coding agent to replace this pattern across a big codebase. Most changes were correct. Some placed the new computation after code that already used the value. That produced undefined references. A mechanical refactor of effects needs the same tests as a hand refactor. [HN on an automated effect refactor](https://news.ycombinator.com/item?id=47373241)

## Case 2: one context for the whole board

### The excerpt

```tsx
const BoardContext = createContext<{ state: Board; dispatch: Dispatch<Action> } | null>(null);

export function BoardProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, { jobs: [], filter: '' });
  return <BoardContext value={{ state, dispatch }}>{children}</BoardContext>;
}

export function AddJobButton() {
  const { dispatch } = use(BoardContext)!;
  return <button onClick={() => dispatch({ type: 'add', title: 'New job' })}>Add job</button>;
}
```

### Findings

1. **Should fix.** The context value is a new object on every render. Every consumer re-renders on every state change, including consumers that only need `dispatch`. The test types four characters into the filter. It counts five renders of the button: one mount and four keystrokes.
2. **Should fix.** Fast-changing state, the filter text, shares a context with slow-changing state, the job list. Each keystroke re-renders every job card that reads the context.
3. **Nit.** The non-null assertion hides a missing provider. A small hook that throws a clear error is kinder to the next developer.

### Reasoning

Context propagates by value identity. Any consumer of a context re-renders when its value changes. Wrapping `useContext` in a custom hook that picks one field does not stop that. A 2024 commenter thought it might. Another 2024 commenter clarified the limit. A picker hook only helps the components further down, if it returns a stable reference. The consuming component itself still re-renders. [HN on picker hooks and context re-renders](https://news.ycombinator.com/item?id=42349005)

Two calibrations keep this from becoming dogma. A 2025 commenter pointed out that the provider re-rendering does not re-render `children` passed in from above. Only consumers re-render. Another 2025 commenter argued that re-renders are cheaper than people assume. DOM work dominates, not the render call. Both are true. This case is still a "should fix" because the board has hundreds of cards. A 2025 developer of a game site saw the cost directly. A global context plus a reducer re-rendered the whole page on every streamed update. [HN on providers and children](https://news.ycombinator.com/item?id=44153944) · [HN on the real cost of re-renders](https://news.ycombinator.com/item?id=44152695) · [HN on a global context re-rendering a page](https://news.ycombinator.com/item?id=45684278)

### The corrected version

```tsx
const BoardStateContext = createContext<Board | null>(null);
const BoardDispatchContext = createContext<Dispatch<Action> | null>(null);

export function BoardProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, { jobs: [], filter: '' });
  return (
    <BoardDispatchContext value={dispatch}>
      <BoardStateContext value={state}>{children}</BoardStateContext>
    </BoardDispatchContext>
  );
}

export function AddJobButton() {
  const dispatch = use(BoardDispatchContext)!;
  return <button onClick={() => dispatch({ type: 'add', title: 'New job' })}>Add job</button>;
}
```

`dispatch` from `useReducer` never changes identity. The dispatch context never notifies its consumers. The test now counts one render of the button across the same four keystrokes. If many components need different slices of a large, fast-changing state, the next step is a store with selectors. Options include Zustand or `useSyncExternalStore` over a small store. Move the filter text into local state or the URL when only one subtree reads it. [State design](05-state-design.md) covers the options.

## Case 3: index keys in an editable list

### The excerpt

```tsx
{parts.map((p, i) => (
  <PartRow key={i} part={p} onRemove={() => setParts((ps) => ps.filter((x) => x.id !== p.id))} />
))}
```

`PartRow` keeps the quantity the technician types in local state.

### Findings

1. **Blocker.** Removing a row shifts every later row's index. React keeps state by position and key. The state from the removed row's position moves to the next part. The test types "4" into the Valve row and removes the Gasket row above it. The Valve row then shows "1", the Gasket row's old quantity. On a parts order that is a wrong delivery.
2. **Nit.** The parts already have stable ids. The index was never needed.

### Reasoning

A key is identity. When the key is the index, identity follows position, not data. That is harmless for a static list with no state in its rows. It is wrong for any list that reorders, inserts or removes and whose rows hold state. The state may be React state, an uncontrolled input or focus. A 2025 commenter showed the inverse use of the same rule. Changing a key on purpose is a clean way to reset a component, as in case 1. [HN on key as a reset](https://news.ycombinator.com/item?id=44812101) · [Rendering model](02-rendering-model.md)

### The corrected version

```tsx
{parts.map((p) => (
  <PartRow key={p.id} part={p} onRemove={() => setParts((ps) => ps.filter((x) => x.id !== p.id))} />
))}
```

If the data has no id, create one when the item enters client state, for example with `crypto.randomUUID()`. Do not generate it during render. A new key on each render remounts every row each time.

## Case 4: a Server Function that returns the database row

### The excerpt

```ts
'use server';
export async function getTechnician(id: string) {
  return db.technician.findUnique({ where: { id } });
}
```

A Client Component calls it to show a profile card.

### Findings

1. **Blocker.** No authentication. Anyone who can load the app's JavaScript can call this function with any id. The function is a public POST endpoint.
2. **Blocker.** No tenant check. A signed-in user of one customer can read technicians of another.
3. **Blocker.** The return value is the full row. It includes the home address, phone number, hourly rate and password hash. Everything returned is serialized to the browser.
4. **Should fix.** The argument type is `string`, but nothing checks it at runtime. TypeScript does not validate network input.

### Reasoning

A member of the Next.js team wrote in 2025 that Server Actions should be treated as public API endpoints. Newer builds make them harder to find. They do not make authorization optional. A 2026 commenter described a related leak path in the same framework. Configuration shared between server and client was rendered into the page as JSON. Secrets taken from environment variables ended up in HTML source. The common thread is that serialization to the client is silent. Review must ask what crosses the boundary. [HN on treating Server Actions as public endpoints](https://news.ycombinator.com/item?id=42794723) · [HN on secrets rendered into page config](https://news.ycombinator.com/item?id=47854145) · [Server Functions](10-server-functions.md)

### The corrected version

```ts
'use server';
import { z } from 'zod';

export type TechnicianCard = { id: string; displayName: string; skills: string[]; onShift: boolean };
const Id = z.string().min(1).max(64);

export async function getTechnician(rawId: unknown): Promise<TechnicianCard | null> {
  const user = await requireUser(); // throws when signed out
  const id = Id.parse(rawId);
  const t = await db.technician.findUnique({ where: { id } });
  if (!t || t.tenantId !== user.tenantId) return null;
  if (user.role === 'technician' && t.id !== user.id) return null;
  return { id: t.id, displayName: t.displayName, skills: t.skills, onShift: t.onShift };
}
```

The explicit return type is part of the fix. A later change that returns the row fails type checking. The same rule holds for a function that only reads. "Read-only" does not mean "safe to expose".

## Case 5: a form with no pending or error state

### The excerpt

```tsx
export function ReportIssueForm() {
  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const text = new FormData(e.currentTarget).get('text');
    await fetch('/api/issues', { method: 'POST', body: JSON.stringify({ text }) });
    e.currentTarget.reset();
  }
  return (
    <form onSubmit={onSubmit}>
      <label htmlFor="issue">Issue</label>
      <textarea id="issue" name="text" />
      <button>Report issue</button>
    </form>
  );
}
```

### Findings

1. **Blocker.** Nothing happens visibly while the request runs. On a slow link users tap again and create duplicates.
2. **Blocker.** A failed request is silent. A network error rejects the promise and nothing catches it. A 500 response resolves normally and the code treats it as success. The user gets no message in either case.
3. **Blocker.** `e.currentTarget` is read after an `await`. React sets `currentTarget` to null once the handler returns. The reset line throws on every path that reaches it. A scratch test confirmed the null value.
4. **Should fix.** Empty input is sent to the server.

### Reasoning

A 2024 commenter described the user side of finding 1. On a slow connection, an app created two entries because a tap looked failed after a long wait. React 19 Actions give a form a pending state, an ordered queue of submissions and a place to put the result. Some practitioners find the API awkward. A 2025 commenter called the design of `useActionState` questionable. It still covers this case with little code. A form library is a fine alternative if the team already uses one. The non-negotiable part is the behavior: a disabled button, a visible error and kept input. [HN on duplicate entries over a slow link](https://news.ycombinator.com/item?id=41743405) · [HN on the design of useActionState](https://news.ycombinator.com/item?id=44206258) · [Forms and Actions](07-forms-and-actions.md)

### The corrected version

```tsx
export function ReportIssueForm({ send }: { send: (text: string) => Promise<{ ok: boolean; error?: string }> }) {
  const [state, action] = useActionState(
    async (_prev: State, data: FormData): Promise<State> => {
      const text = String(data.get('text') ?? '').trim();
      if (text.length === 0) return { error: 'Describe the issue.', savedAt: null };
      try {
        const res = await send(text);
        return res.ok
          ? { error: null, savedAt: new Date().toISOString() }
          : { error: res.error ?? 'Could not save. Try again.', savedAt: null };
      } catch {
        return { error: 'No connection. Your text is still here. Try again.', savedAt: null };
      }
    },
    { error: null, savedAt: null },
  );

  return (
    <form action={action}>
      <label htmlFor="issue">Issue</label>
      <textarea id="issue" name="text" />
      <Submit />
      {state.error && <p role="alert">{state.error}</p>}
      <p role="status">{state.savedAt ? 'Issue reported.' : ''}</p>
    </form>
  );
}

function Submit() {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{pending ? 'Sending…' : 'Report issue'}</button>;
}
```

The error message promises that the text is still there. React resets an Action form after the Action finishes. To keep that promise, return the text in the state and use it as the field's `defaultValue`. The [case study](28-case-study-field-service-app.md) shows that pattern in full. The test here covers the pending button and the network error.

## Case 6: a clickable div as a toggle

### The excerpt

```tsx
<div className={on ? 'toggle on' : 'toggle'} onClick={() => setOn(!on)}>
  <span className="knob" />
</div>
```

### Findings

1. **Blocker.** The control cannot receive keyboard focus. Keyboard users cannot reach or operate it.
2. **Blocker.** It has no role and no name. A screen reader announces nothing useful. The visual state lives only in a class name.
3. **Should fix.** The label "Available for urgent jobs" sits in a separate element with no programmatic link.

### Reasoning

A 2026 commenter explained why this keeps happening in JS-heavy apps. A clickable `div` is as easy to write as a `button`. With the `div`, developers forget keyboard handling and roles. A 2024 commenter defended clickable `div` elements for cases where link behavior is unwanted. That argument concerns navigation. For a toggle the right native element is a `button`, which brings focus, Enter and Space for free. The same pattern applies to bigger widgets. A 2025 commenter reviewing a modal manager listed what it missed: returning focus to the trigger, `aria-haspopup` and Escape handling. That is why headless libraries ask for a trigger component. [HN on clickable divs in JS-heavy apps](https://news.ycombinator.com/item?id=48477294) · [HN defending clickable divs](https://news.ycombinator.com/item?id=42283664) · [HN on accessible modal triggers](https://news.ycombinator.com/item?id=44466578)

### The corrected version

```tsx
export function AvailabilitySwitch({ on, onChange }: { on: boolean; onChange: (next: boolean) => void }) {
  return (
    <button
      type="button"
      role="switch"
      aria-checked={on}
      className={on ? 'toggle on' : 'toggle'}
      onClick={() => onChange(!on)}
    >
      <span className="knob" aria-hidden="true" />
      Available for urgent jobs
    </button>
  );
}
```

The test finds the control by role and name. It reaches it with Tab and toggles it with Space and Enter. Those queries double as an accessibility check. If the markup regresses, the test fails. [WAI-ARIA APG on the switch pattern](https://www.w3.org/WAI/ARIA/apg/patterns/switch/) · [Accessibility](16-accessibility.md)

## Case 7: a flaky Suspense test

### The excerpt

```tsx
it('shows the notes', async () => {
  let resolve!: (n: Note[]) => void;
  const notes = new Promise<Note[]>((r) => (resolve = r));
  render(<JobNotes notes={notes} />);
  resolve([{ id: 'n1', text: 'Dog in the yard' }]);
  expect(await screen.findByRole('list', { name: 'Job notes' })).toHaveTextContent('Dog in the yard');
});
```

`JobNotes` reads the promise with `use()` under a Suspense boundary.

### Findings

1. **Blocker.** This test fails. It times out with the fallback still on screen. Tests in this shape often pass by luck when something else in the test happens to flush React's work. Writing this chapter reproduced the failure on the first run.
2. **Should fix.** React prints a warning that names the cause. A component suspended inside an `act` scope, but the `act` call was not awaited. The test ignored the warning.

### Reasoning

React Testing Library wraps `render` in `act`. When a component suspends, React schedules the retry inside the `act` queue. A synchronous `act` does not wait for that work. `findBy` polls the DOM, but nothing tells React to retry the render. The fix is to await `act` around the render and around the resolution. React then flushes the suspended work before the assertions run.

Flaky UI tests usually have one of three causes. A test races real time. A test depends on work it did not wait for. A test shares state with another test. A 2025 commenter warned that end-to-end suites drift toward slow and flaky until fixing them eats the team's time. The same drift happens one level down when component tests rely on timing luck. Another 2025 commenter disliked Testing Library's text queries because copy changes. They still valued that the tests pin the interface instead of the implementation. That is why the fix keeps the role query. [HN on slow and flaky e2e suites](https://news.ycombinator.com/item?id=43357291) · [HN on Testing Library's black-box style](https://news.ycombinator.com/item?id=43093275) · [Testing Library on async methods](https://testing-library.com/docs/dom-testing-library/api-async/)

### The corrected version

```tsx
it('shows the fallback, then the notes', async () => {
  let resolve!: (n: Note[]) => void;
  const notes = new Promise<Note[]>((r) => (resolve = r));

  await act(async () => {
    render(<JobNotes notes={notes} />);
  });
  expect(screen.getByText('Loading notes…')).toBeInTheDocument();

  await act(async () => resolve([{ id: 'n1', text: 'Dog in the yard' }]));

  expect(screen.getByRole('list', { name: 'Job notes' })).toHaveTextContent('Dog in the yard');
  expect(screen.queryByText('Loading notes…')).not.toBeInTheDocument();
});
```

The corrected test also checks the fallback. Controlling the promise makes "before data" and "after data" explicit steps. The test no longer guesses at timing. Treat `act` warnings as test failures in CI. A `console.error` spy that fails the test is enough. [Testing](18-testing.md) covers async patterns in depth.

## Case 8: hand-written memoization in a compiled codebase

### The excerpt

The project enabled React Compiler six months ago. This pull request adds a new component.

```tsx
export const JobTableBefore = memo(function JobTableBefore({ rows }: { rows: Row[] }) {
  const [minPriority, setMinPriority] = useState(0);
  const visible = useMemo(() => rows.filter((r) => r.priority >= minPriority), [rows, minPriority]);
  const raise = useCallback(() => setMinPriority((p) => p + 1), []);
  const label = useMemo(() => `${visible.length} jobs`, [visible.length]);
  return (
    <div>
      <button onClick={raise}>Raise threshold</button>
      <p>{label}</p>
    </div>
  );
});
```

### Findings

1. **Should fix.** In new code under the compiler, `memo`, `useMemo` and `useCallback` here add noise without benefit. The compiler caches the filter, the callback and the JSX on its own.
2. **Nit.** Memoizing a template string is never worth a hook. That holds even without the compiler.
3. **Not a finding.** Leave existing memoization in older files alone unless tests cover them. The React team gives the same advice.

### Reasoning

The React Compiler 1.0 post gives clear guidance. For new code, rely on the compiler. Use `useMemo` and `useCallback` only where you need precise control. One example is a memoized value used as an effect dependency, where the effect must not fire again without a real change. For existing code, either keep the memoization or test carefully before removing it. Removing it can change the compiled output.

The scratch test compiles this file with `babel-plugin-react-compiler` 1.0. It checks that the plain version gets its own cache slots. It renders both versions and confirms they behave the same.

Practitioner reports match this. A 2026 commenter removed all `memo`, `useMemo` and `useCallback` calls from a moderately large app and hit no issues. Another 2026 commenter found the compiler's memoization more granular than what people write by hand. They switched a performance-sensitive project from Preact to React with the compiler and saw better performance. A 2024 commenter noticed that the compiler does not insert `useMemo` calls. It writes a per-component cache with explicit checks. That explains why the output looks unlike hand-written code. A 2025 commenter had already given up most manual memoization before the compiler arrived. They used `useMemo` only for tables. [HN on removing manual memoization](https://news.ycombinator.com/item?id=48474937) · [HN on compiler granularity in practice](https://news.ycombinator.com/item?id=48475554) · [HN on the compiler's cache structure](https://news.ycombinator.com/item?id=41407110) · [HN on rarely needing useMemo](https://news.ycombinator.com/item?id=44720332)

### The corrected version

```tsx
export function JobTable({ rows }: { rows: Row[] }) {
  const [minPriority, setMinPriority] = useState(0);
  const visible = rows.filter((r) => r.priority >= minPriority);
  return (
    <div>
      <button onClick={() => setMinPriority((p) => p + 1)}>Raise threshold</button>
      <p>{visible.length} jobs</p>
    </div>
  );
}
```

The reviewer should also check the opposite risk. Does the component read anything mutable during render that the compiler will treat as constant? [Tabletop exercises](29-tabletop-exercises.md) has an exercise where that assumption broke a units setting. [React Compiler and memoization](20-react-compiler-and-memoization.md) covers adoption.

## Case 9: a Server Component hands a whole row to a Client Component

### The excerpt

```tsx
// TechnicianPage.tsx (Server Component)
export async function TechnicianPage({ id }: { id: string }) {
  const row = await db.technician.findUnique({ where: { id } });
  if (!row) return <p>Not found</p>;
  return <ProfileCard technician={row} />; // ProfileCard is a 'use client' component
}
```

### Findings

1. **Blocker.** Every prop passed to a Client Component is serialized into the page payload. The browser receives the full row, including fields the card never displays. "The card only shows the name" does not matter. The data is in the network response.
2. **Should fix.** The page does not check that the viewer may see this technician. The fix belongs in the data access function, not only in the page.

### Reasoning

Server Components make it easy to forget where the boundary sits. The `'use client'` directive lives in another file. The JSX looks the same on both sides. A 2024 commenter explained why build guards alone do not solve this. `server-only` protects modules someone tagged. Nothing stops a tagged module's data from flowing out through props. Review must look at every prop that crosses into a client file. [HN on the limits of server-only](https://news.ycombinator.com/item?id=41018420) · [Server Components](09-server-components.md)

### The corrected version

```tsx
export async function TechnicianPage({ id }: { id: string }) {
  const row = await db.technician.findUnique({ where: { id } });
  if (!row) return <p>Not found</p>;
  return <ProfileCard name={row.displayName} skills={row.skills} />;
}
```

Better still, read through a data access function that applies the viewer's permissions and returns a DTO. Use the same function as case 4. React's experimental taint APIs can mark an object or value as one that must never reach the client. Treat taint as a backstop, not the primary control. The primary control is narrow props and DTOs.

## Patterns across the cases

Three habits catch most of these problems before review.

1. **Ask what crosses a boundary.** Props into a client file, return values from Server Functions and config rendered into HTML all leave the server. Cases 4 and 9 are the same mistake in two forms.
2. **Ask whether state is derived.** If a value can be computed from props or other state, compute it. Cases 1 and 2 both store or broadcast more state than the UI needs.
3. **Ask what the user sees while waiting and after failing.** Cases 5 and 7 are the same gap on two sides: one in the product, one in the test.

## Writing the review comment

A finding helps only if the author can act on it. The comments below show the same finding from case 3 written two ways.

A weak comment reads "Don't use index as key." The author may know the rule and still not see why it matters here. They may also reply that the list never reorders, which is true today.

A strong comment has four parts. It names the observable failure. It gives a way to reproduce it. It names the fix. It states the label. For case 3 it could read like this. "Blocker: removing a part shifts the typed quantities to the wrong rows. To reproduce, type 4 for Valve, then remove Gasket. Valve shows 1. Use `key={p.id}`. The parts already have ids." The author can check that claim in a minute. They do not need to trust the reviewer.

The same structure works for the other cases.

- **Case 2.** "Should fix: typing in the filter re-renders every card and the Add button. React DevTools' highlight updates show it. Split dispatch into its own context. The button then never re-renders."
- **Case 4.** "Blocker: this function returns the full technician row to any caller, including the password hash. It is callable without signing in. Check the session and tenant. Return a `TechnicianCard`."
- **Case 7.** "Blocker: this test times out in CI. React's warning in the log names the cause. Await `act` around the render and the resolve."

Write the failure in user terms where you can. "A keyboard user cannot reach this toggle" lands better than "missing tabindex". The user-level statement also stops the author from fixing the symptom only. Adding `tabIndex={0}` to the `div` in case 6 would make it focusable. It would still lack a role, a name, a state and Space key handling.

## When the author disagrees

Disagreement in review is normal. Many React rules have real exceptions. Settle it with evidence, not authority. Three questions usually resolve it.

1. **Can we demonstrate the failure?** A failing test ends most debates. Cases 1, 2, 3 and 7 each came with one.
2. **What does it cost to fix now versus later?** Case 2 costs ten lines now. After fifty consumers depend on the combined context, it costs a refactor.
3. **Is the rule protecting this code or other code?** Case 8's memoization does no harm here. Removing it keeps the codebase consistent, so new code does not teach the next author an outdated pattern. That is why it is "should fix" and not "blocker".

If the evidence is unclear, the author's call stands for "should fix" and "nit" findings. Record the disagreement in the pull request. A "blocker" needs agreement or a second reviewer.

## Review checklist

- Does any new effect synchronize with something outside React? If not, compute in render or handle the event directly.
- Does any context mix fast-changing and slow-changing values? Does any consumer read more than it needs?
- Does every list with stateful rows use a stable id as its key?
- Does every Server Function authenticate, check the tenant, parse `unknown` input and return a typed DTO?
- Does every prop passed from a Server Component to a Client Component contain only data the viewer may see?
- Does every form show pending state, show errors in an alert and keep the user's input on failure?
- Is every interactive element a native control, or a control with the correct role, name, state and keyboard behavior?
- Do async tests control their data and await `act`? Do `act` warnings fail CI?
- In compiled code, is new manual memoization justified by an effect dependency or a measured need?
- Does any compiled component read mutable module state during render?
