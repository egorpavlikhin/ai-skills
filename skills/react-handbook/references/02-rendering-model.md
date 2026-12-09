# The rendering model: render, commit, identity and scheduling

[Back to the guide](index.md)

## Why the model matters

Most React bugs that look mysterious come from one of four misunderstandings. A developer expects state to change in the middle of a handler. A developer expects a component to keep its state when its identity changed. A developer writes a render function that is not pure. A developer expects every update to have the same priority. This chapter covers each of those ideas in turn. It ends with the scheduling tools that React 18 introduced and React 19.3 refined.

The chapter uses plain React 19 code without the compiler. The compiler changes how often components re-render. It does not change the rules described here. [React Compiler and memoization](20-react-compiler-and-memoization.md) covers what it adds.

## Trigger, render, commit

React does its work in three steps. [react.dev on render and commit](https://react.dev/learn/render-and-commit)

**Trigger.** Something requests an update. The initial `root.render` call is one trigger. A state setter call is another. A context value change is a third.

**Render.** React calls your component functions to compute what the UI should look like. On the first render it calls the root component. On later renders it calls the component whose state changed. It then calls every component below that one unless something lets it skip a subtree. Rendering produces a description of the UI. It does not touch the DOM.

**Commit.** React compares the new description with the previous one. It applies the minimum set of DOM changes. Then the browser paints. After the commit React runs layout effects and then passive effects.

Two practical facts follow from this model.

First, a re-render is not a DOM update. React may call a component and then find nothing to change. A January 2026 HN commenter made the same point in a performance debate. The whole page can re-render on every keystroke without visible cost, that commenter wrote. The exception is a component that does expensive work during render. [HN on rerender costs](https://news.ycombinator.com/item?id=46670961)

Second, React does not re-render the entire app on each change. A December 2025 HN commenter claimed it did. Another commenter corrected the claim. React starts from the component that owns the changed state and works downward. It skips subtrees it can prove unchanged. The compiler adds more of those skips automatically. [HN on the full-tree claim](https://news.ycombinator.com/item?id=46437571) · [HN on rendering only below the update](https://news.ycombinator.com/item?id=46441051) · [HN on reconciliation scope](https://news.ycombinator.com/item?id=46442703)

## Each render is a snapshot

A component function runs with a fixed set of props and state. Event handlers created during that render close over those fixed values. Calling a setter does not change the variable you already hold. The setter queues an update for the next render. [react.dev on state as a snapshot](https://react.dev/learn/state-as-a-snapshot)

```tsx
export function ScoreButtons() {
  const [count, setCount] = useState(0);
  return (
    <>
      <p>Score {count}</p>
      <button
        onClick={() => {
          setCount(count + 1);
          setCount(count + 1);
          setCount(count + 1);
        }}
      >
        Add three (snapshot)
      </button>
      <button
        onClick={() => {
          setCount((c) => c + 1);
          setCount((c) => c + 1);
          setCount((c) => c + 1);
        }}
      >
        Add three (updater)
      </button>
    </>
  );
}
```

The first button adds one. All three calls read the same `count` from the snapshot. Each call asks for `0 + 1`. The second button adds three. Each updater function receives the result of the previous one. The tested copy clicks both buttons and asserts on scores of 1 and then 4.

A December 2024 HN commenter explained the same thing to a skeptic. The skeptic said `setName(x)` and `name = x` differ only in syntax. The commenter showed a handler that logs the state before and after a setter call. Both logs print the old value. [HN on setState and the snapshot](https://news.ycombinator.com/item?id=42446775)

Use an updater function when the next state depends on the previous state. Use a plain value when it does not. The rule matters most in async code. An `await` can separate the read from the write by seconds.

## Batching

React groups state updates from the same event into one render. Since React 18 the grouping happens everywhere. Updates inside promises, timeouts and native event listeners batch the same way as updates inside React event handlers. [react.dev on queueing state updates](https://react.dev/learn/queueing-a-series-of-state-updates)

Batching has two consequences you will notice.

1. You never see a half-updated UI from a single handler. Ten setter calls produce one render and one commit.
2. You cannot read the DOM right after a setter and expect the new value. The DOM changes at commit time.

`flushSync` from `react-dom` forces React to apply an update synchronously. Use it when you must measure or scroll the DOM right after a state change and cannot restructure the code. An example is scrolling a newly added list item into view inside the same handler. Treat `flushSync` as an escape hatch. It defeats batching and can hurt performance. [react.dev on flushSync](https://react.dev/reference/react-dom/flushSync)

React 19.3 extended batching to resize events. Updates triggered by `resize` now batch until the next frame. Code that sets state on every resize event now renders less often. [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

## Reconciliation and identity

During reconciliation React matches each element in the new tree with an element in the old tree. A match keeps the component instance and its state. A mismatch destroys the old instance and creates a new one.

React matches elements by three things.

1. **Position among siblings.** The second child of a `<div>` matches the second child of the same `<div>` in the previous render.
2. **Type.** A `<SearchBox>` at a position matches only a `<SearchBox>` at that position. A `<div>` or a different component type there is a new instance.
3. **Key.** When siblings carry keys, React matches by key instead of position.

State belongs to the position in the tree, not to the component function or the JSX variable. Render the same component at the same position and it keeps its state. Change the type or the key and the state is gone. [react.dev on preserving and resetting state](https://react.dev/learn/preserving-and-resetting-state)

Hooks follow the same idea one level down. React identifies each hook in a component by its call order. That is why hooks may not appear inside conditions. A 2024 HN commenter described components as coroutines and hooks as their yield points. Hooks are keyed by index, that commenter noted. Manual keys would have invited a different class of bugs. [HN on hooks keyed by order](https://news.ycombinator.com/item?id=41694581)

This identity model is the reason React can update a long, scrolling list without losing scroll position or input state. A July 2026 commenter in a thread about replacing React with htmx raised this point. Swapping server HTML mid-scroll reset the scroll position. React's reconciliation preserved the existing DOM nodes. A March 2026 commenter built a state continuity layer for AI-generated interfaces on the same idea. That design matched fields by stable semantic keys when an agent regenerated the layout. [HN on DOM preservation during updates](https://news.ycombinator.com/item?id=49072923) · [HN on identity for regenerated UIs](https://news.ycombinator.com/item?id=47308912)

## Keys

Keys tell React which item is which across renders. React uses keys only among siblings. Two lists in different parents may reuse the same keys. [react.dev on rendering lists](https://react.dev/learn/rendering-lists)

Rules for good keys:

- **Stable.** The same item gets the same key on every render. Database IDs and natural identifiers work well.
- **Unique among siblings.** Duplicate keys make React drop or merge items.
- **Not generated during render.** `key={Math.random()}` or `key={crypto.randomUUID()}` inside the map gives every item a new identity on every render. Every row remounts every time.
- **Not the array index, when order can change.** An index key is stable only while the list never reorders, filters, inserts or removes. It also must hold no per-item state.

An October 2025 HN commenter listed index keys among React's quiet failure modes. That commenter saw an input clear after a key changed from a stable value to an index. The list in that comment also included stale closures and effect loops. The commenter argued that these bugs hide behind abstractions where Backbone's bugs had been visible. [HN on index keys and hidden failures](https://news.ycombinator.com/item?id=45704560)

### Keys as a reset switch

A key is also the cleanest way to reset a subtree. Change the key and React discards the old instance with all its state. [react.dev on resetting state with a key](https://react.dev/learn/preserving-and-resetting-state)

```tsx
export function CustomerPanel({ customers }: { customers: Customer[] }) {
  const [selectedId, setSelectedId] = useState(customers[0].id);
  const selected = customers.find((c) => c.id === selectedId) ?? customers[0];
  return (
    <>
      {customers.map((c) => (
        <button key={c.id} onClick={() => setSelectedId(c.id)}>
          {c.name}
        </button>
      ))}
      <CustomerNotes key={selected.id} customer={selected} />
    </>
  );
}
```

`CustomerNotes` holds a draft in local state. Without the key, switching customers would carry the draft across. With the key, each customer gets a fresh editor. The tested copy types a note for one customer and switches to another. The test asserts that the second editor is empty. It then switches back and asserts that the first draft is gone too. That last assertion documents the cost. A reset discards everything. Lift the draft into a map keyed by customer ID if users expect drafts to survive.

HN practitioners discussed this trade-off in a May 2025 thread about a proposed dependency array for `useState`. One commenter called remounting the correct default. A fresh instance clears uncontrolled inputs and open popovers. Another commenter preferred keys for most resets. A third commenter noted a blind spot in hook-based alternatives. A derived-state hook resets only when its input changes. A reset back to the same value needs either a key on the parent or a version counter. An August 2025 commenter promoted keys as a soft reset that avoids an effect entirely. [HN on remounting as the default](https://news.ycombinator.com/item?id=44142879) · [HN on preferring keys](https://news.ycombinator.com/item?id=44141619) · [HN on the reset blind spot](https://news.ycombinator.com/item?id=44139855) · [HN on key as a soft reset](https://news.ycombinator.com/item?id=44812101)

Our synthesis: reach for a key when the whole subtree should start over. Reach for lifted state when part of it must survive. Avoid the effect that watches a prop and resets local state. [Effects and escape hatches](03-effects-and-escape-hatches.md) explains why that effect causes an extra render with stale UI.

## Debugging walkthrough: the note that moved to the wrong recipient

A field service app lets a dispatcher compose a message to several recipients. Each recipient row has a free-text note. Support reports a dangerous bug. A dispatcher typed "call first" on one row and removed a different recipient. The note then appeared on the wrong person.

**Step 1: reproduce with the smallest list.** Two recipients are enough. Type a note on the first row. Remove the first row. The second row now shows the note.

**Step 2: look at what holds the note.** The note lives in `useState` inside `RecipientRow`. It is not in the parent's list. The parent removes the right item from its array. The data is correct. The display is wrong. That gap points at identity rather than data.

**Step 3: read the keys.**

```tsx
function RecipientRow({ recipient, onRemove }: { recipient: Recipient; onRemove: () => void }) {
  const [note, setNote] = useState('');
  return (
    <li>
      <span>{recipient.email}</span>
      <input aria-label={`Note for ${recipient.email}`} value={note} onChange={(e) => setNote(e.target.value)} />
      <button onClick={onRemove}>Remove {recipient.email}</button>
    </li>
  );
}

export function RecipientList({ initial }: { initial: Recipient[] }) {
  const [recipients, setRecipients] = useState(initial);
  const remove = (id: string) => setRecipients((rs) => rs.filter((r) => r.id !== id));
  return (
    <ul>
      {recipients.map((r, index) => (
        <RecipientRow key={index} recipient={r} onRemove={() => remove(r.id)} />
      ))}
    </ul>
  );
}
```

Before removal the rows have keys 0 and 1. After removal the remaining row has key 0. React matches the new key 0 with the old key 0. It keeps that instance and its note state. It passes the second recipient's props into it. It unmounts the instance with key 1. The note stays with the slot, not with the person.

**Step 4: confirm in DevTools.** In React DevTools select the remaining row before and after the removal. The component keeps its state across the removal. Its `recipient` prop changes underneath it. That combination confirms an identity mismatch.

**Step 5: fix the key.** Use `key={r.id}`. The remaining recipient now matches its own old instance. React unmounts the removed recipient's instance along with its note.

**Step 6: lock it with a test.** The tested copy adds a `keyBy` prop that switches between the two keys. It renders the list both ways. The index-key test asserts that the note moves onto the wrong recipient. The ID-key test asserts that the remaining recipient's note is empty. Keep only the ID-key test in a real suite. The index-key test exists here to prove the diagnosis.

```tsx
test('stable id keys keep each note with its recipient', async () => {
  render(<RecipientList initial={people} keyBy="id" />);
  await userEvent.type(screen.getByLabelText('Note for ana@example.com'), 'call first');
  await userEvent.click(screen.getByRole('button', { name: 'Remove ana@example.com' }));
  expect(screen.getByLabelText('Note for bo@example.com')).toHaveValue('');
});
```

**Step 7: search for siblings of the bug.** Grep for `key={index}`, `key={i}` and `key={idx}`. Check each list for reordering, filtering or per-row state. Enable a lint rule that flags array index keys, such as `react/no-array-index-key` from eslint-plugin-react. Allow an exception comment for lists that are truly static.

## A second identity bug: components defined during render

A component defined inside another component is a new function on every render. React sees a new type at the same position. It unmounts the old instance and mounts a new one.

```tsx
export function ToolbarBuggy() {
  const [query, setQuery] = useState('');
  function SearchBox() {
    return <input aria-label="Search" value={query} onChange={(e) => setQuery(e.target.value)} />;
  }
  return (
    <div>
      <SearchBox />
      <p>Results for {query || 'everything'}</p>
    </div>
  );
}
```

Each keystroke updates `query`. The toolbar re-renders and creates a new `SearchBox` function. React replaces the input element. Focus is lost after one character. The tested copy asserts that the original input node is gone after one keystroke. It also asserts that the new input does not have focus.

The fix moves `SearchBox` to module scope and passes `query` and `onChange` as props. The type is now stable. The same input node survives every keystroke.

A February 2026 HN commenter described the broader version of this problem. Remounting a component destroys its state. In an app with many effects and unstable identities, remounts happen more often than developers expect. The compiler and the lint rules catch some of these patterns. Code review should still look for component definitions inside other components. [HN on remounts losing state](https://news.ycombinator.com/item?id=47082171)

## Purity

React assumes that rendering is pure. Given the same props, state and context, a component returns the same JSX. It changes nothing that existed before the render started. [react.dev on keeping components pure](https://react.dev/learn/keeping-components-pure) · [react.dev on the Rules of React](https://react.dev/reference/rules)

Purity is what lets React render a component more than once, pause a render, throw a render away and try again later. Concurrent rendering, Suspense, Transitions, `<Activity>` and the compiler all depend on it.

What a render may do:

- Read props, state and context.
- Compute derived values.
- Create and mutate objects that it created during this render.

What a render may not do:

- Mutate props, state or objects shared across renders.
- Write to a ref that other code reads, except for lazy initialization.
- Start network requests, set timers or subscribe to events.
- Call state setters of other components.

A May 2026 HN commenter observed that Immer exists in React codebases mainly to satisfy this purity rule. Immer lets developers write code that looks like mutation while producing new objects. [HN on Immer and purity](https://news.ycombinator.com/item?id=48082199)

## Strict Mode

`<StrictMode>` adds development-only checks that make impurity visible. It renders each component twice. It runs each effect's setup, cleanup and setup again on mount. It also calls each ref callback twice on mount. Production builds skip all of this. [react.dev on StrictMode](https://react.dev/reference/react/StrictMode)

```tsx
const seen: string[] = [];
export function AuditTrailImpure({ lines }: { lines: Line[] }) {
  for (const line of lines) seen.push(line.sku);
  return <p>Audit entries {seen.length}</p>;
}
```

With two lines and Strict Mode, this component reports four entries. The double render pushed each SKU twice. In production it reports two on the first render. It then drifts upward on every later render. Strict Mode did not create the bug. It made the bug show up on the first render instead of the hundredth. The pure version computes `lines.map(...)` inside the render and reports two every time. Both behaviors are pinned in the tested copy.

A 2024 HN debate about Strict Mode framed the trade-off well. One commenter called double rendering bad magic. Another replied that calling a function twice is the only general way to detect a side effect. React's contract allows any component to render twice. The development check enforces that contract. [HN on double rendering as magic](https://news.ycombinator.com/item?id=41689623) · [HN on why React renders twice](https://news.ycombinator.com/item?id=41696171)

React 19 changed Strict Mode in two ways. During the double render, `useMemo` and `useCallback` reuse the result from the first call. Ref callbacks are double-invoked on mount. The extra call simulates a mounted component that is replaced by a Suspense fallback and then shown again. React 19.3 added one more check. Strict Mode now double-invokes effects during hydration too. Server-rendered apps that passed Strict Mode before 19.3 may see new effect bugs after the upgrade. [react.dev on the React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide) · [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

Our synthesis: enable Strict Mode at the root of every app in development. Treat a Strict Mode finding as a real bug. Do not remove Strict Mode to make a symptom go away. [Debugging](19-debugging.md) shows how to trace a double-invocation finding to its cause.

## Concurrent rendering and Transitions

Since React 18, rendering can be interrupted. React can pause a render to handle a more urgent update. It can then resume or restart the paused render. Purity makes this safe. A render that never commits leaves no trace.

React decides priority by how you trigger the update.

- **Urgent updates** come from direct input such as typing, clicking and pressing keys. React renders them without interruption.
- **Transition updates** are marked with `startTransition` or come from an Action. React renders them in the background. An urgent update interrupts them.

```tsx
export function JobTabs({ renderHistory }: { renderHistory: () => ReactNode }) {
  const [tab, setTab] = useState<Tab>('summary');
  const [isPending, startTransition] = useTransition();
  return (
    <>
      <div role="tablist">
        {(['summary', 'history'] as const).map((t) => (
          <button key={t} role="tab" aria-selected={tab === t} onClick={() => startTransition(() => setTab(t))}>
            {t}
          </button>
        ))}
        {isPending && <span role="status">Loading tab</span>}
      </div>
      <section role="tabpanel">{tab === 'summary' ? <p>Job summary</p> : renderHistory()}</section>
    </>
  );
}
```

If the history tab is slow to render, the tab buttons stay responsive. A user who clicks history and then summary does not wait for history to finish. `isPending` drives a small indicator while the background render runs. [react.dev on useTransition](https://react.dev/reference/react/useTransition)

Rules for Transitions:

- Only wrap state updates you own. You need access to the setter.
- Do not use a Transition to control a text input. The input must update urgently.
- The function passed to `startTransition` runs immediately. Updates scheduled later by `setTimeout` are not part of the Transition.
- In React 19 the function may be async. Updates after an `await` are not marked as part of the Transition. Wrap them in another `startTransition`. The docs list this as a known limitation.
- `startTransition` does not make slow code faster. It lets React keep the UI responsive while the slow render runs.

HN commenters disagree on what Transitions say about React. An October 2025 commenter called `useTransition` manual scheduling that other frameworks do not need. That commenter also noted that `useOptimistic` improves perceived speed and not raw speed. Another commenter in the same thread replied that React can be fast with the right tools, though learning them takes work. Both are right under different conditions. Fine-grained reactive frameworks avoid many large renders in the first place. React lets you keep a simple top-down model and mark the expensive updates explicitly. [HN on useTransition as manual scheduling](https://news.ycombinator.com/item?id=45734508) · [HN on React being fast enough](https://news.ycombinator.com/item?id=45731201)

## useDeferredValue

`useDeferredValue` solves the case where you do not own the setter. It also fits when the slow part is a child that receives a prop. You pass a value. During an urgent render the hook returns the previous value. React then schedules a background render with the new value. [react.dev on useDeferredValue](https://react.dev/reference/react/useDeferredValue)

```tsx
const PartList = memo(function PartList({ parts, query }: { parts: Part[]; query: string }) {
  const q = query.toLowerCase();
  const visible = parts.filter((p) => p.name.toLowerCase().includes(q));
  return (
    <ul aria-label="Parts">
      {visible.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
});

export function PartSearch({ parts }: { parts: Part[] }) {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;
  return (
    <>
      <input aria-label="Find part" value={query} onChange={(e) => setQuery(e.target.value)} />
      <div style={{ opacity: isStale ? 0.6 : 1 }} aria-busy={isStale}>
        <PartList parts={parts} query={deferredQuery} />
      </div>
    </>
  );
}
```

The mechanics have three parts.

1. The keystroke triggers an urgent render. `query` is new. `deferredQuery` is still old. `PartList` receives the same props as before. `memo` lets React skip it. The input updates at once.
2. React then renders in the background with the new `deferredQuery`. `PartList` does its expensive filtering in this render.
3. If the user types again, React abandons the background render and starts over with the newest value. The list catches up when typing pauses.

The `memo` wrapper is essential without the compiler. Without it, the urgent render would re-render `PartList` anyway and the deferral would buy nothing. With the compiler enabled, the compiler usually provides the same skip.

Other details matter in practice:

- Pass primitives or objects created outside render. A new object on every render defeats the comparison.
- There is no fixed delay. The background render starts as soon as the urgent one commits.
- If the background render suspends, the user keeps seeing the old content instead of a fallback.
- React 19 added an `initialValue` argument. The first render uses it and then renders the real value in the background.
- Inside a Transition the hook returns the new value directly. The update is already deferred.

A December 2025 HN commenter described a real use. A team maintained a rich text editor with a small live preview. Rendering the preview on every keystroke caused visible lag. Passing the editor state through `useDeferredValue` moved the preview into a Transition. Typing stayed responsive. A January 2026 commenter dismissed `useDeferredValue` as a niche hook that nobody remembers. The editor case shows where the niche is. Use it when one expensive view follows fast input. [HN on deferring an editor preview](https://news.ycombinator.com/item?id=46321588) · [HN on niche hooks](https://news.ycombinator.com/item?id=46667992)

## React 19.3: Transitions render independently

Before 19.3, React batched all pending Transitions into one render. A slow Transition held up every other Transition behind it. Picture a slow route navigation and a quick filter change started a moment apart. The filter result waited for the navigation to finish rendering.

React 19.3 renders Transitions independently. A slow Transition no longer delays unrelated ones. Each commits when its own render completes. [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

The change has three practical effects.

1. **Faster feedback for unrelated work.** Background updates from different parts of the UI stop blocking each other. Apps with several independent panels gain the most.
2. **New intermediate states.** Two Transitions that used to commit together may now commit separately. Code that relied on them landing in the same frame may show a combination the user never saw before. If two updates must appear together, put them in the same `startTransition` call.
3. **Documentation lag.** At the time of writing, the `useTransition` reference page still says React batches multiple ongoing Transitions together. Trust the 19.3 release notes for 19.3 and later. Check the reference page again when it changes.

Test suites rarely catch problems from this change. Tests usually trigger one Transition at a time. Review the screens where two background updates can overlap. One example is a navigation that starts while a filter recomputes. Another is two Actions submitted from the same page.

## Decision tests

1. **Does the next state depend on the previous one?** Use an updater function.
2. **Must you read the DOM right after a state change in the same handler?** Restructure first. Use `flushSync` only if restructuring fails.
3. **Does a list ever reorder, filter, insert or remove items?** Use stable IDs as keys.
4. **Should a subtree start fresh when an entity changes?** Give it a key derived from the entity's ID.
5. **Should part of the subtree's state survive that change?** Lift that part out of the subtree.
6. **Is a component defined inside another component?** Move it to module scope.
7. **Does a render write to anything that existed before it started?** Move the write into an event handler or an effect.
8. **Is a slow render caused by an update you trigger?** Wrap the update in `startTransition`.
9. **Is a slow render caused by a value you receive?** Use `useDeferredValue`. Make sure the slow child can skip the urgent render through `memo` or the compiler.
10. **Must two background updates appear together on 19.3?** Start them in one Transition.

## Review checklist

- `<StrictMode>` wraps the app root in development. No one removed it to silence a symptom.
- No list uses an array index as a key unless the list is static and holds no per-item state.
- No key is generated during render.
- No component is defined inside another component.
- Reset-on-change logic uses a key, not an effect that watches a prop.
- Render functions do not mutate shared data, start requests or subscribe to events.
- Handlers that update state from the previous value use updater functions.
- `flushSync` calls are rare and each one has a comment explaining why.
- Transitions never control text input values.
- State updates after an `await` inside a Transition are wrapped in another `startTransition`.
- `useDeferredValue` receives primitives or stable objects. The slow child can skip the urgent render.
- Screens where Transitions can overlap were reviewed after the 19.3 upgrade.
