# Effects and escape hatches

[Back to the guide](index.md)

## What effects are for

An effect synchronizes a component with something outside React. Examples are a network connection, a browser API, a third-party widget or a timer. React runs the effect after it commits the render to the DOM. If the effect returns a cleanup function, React runs that function before the next run of the effect and on unmount. [react.dev on synchronizing with effects](https://react.dev/learn/synchronizing-with-effects)

That definition excludes most of what effects get used for in practice. Effects are not a place to compute values. They are not a place to respond to clicks. They are not a lifecycle method that runs "when X changes". The React docs call effects an escape hatch for stepping outside React. [react.dev on useEffect](https://react.dev/reference/react/useEffect)

This chapter starts with the effects you should delete. It then covers the effects you should keep and how to write them safely. The second half covers the other escape hatches: refs, ref as a prop, ref cleanup functions, Fragment refs, `useSyncExternalStore` and `useLayoutEffect`.

## Why unnecessary effects hurt

An effect that sets state causes a second render. The first render commits a stale value to the screen. The effect runs after the commit. It sets the correct value. React renders and commits again. On a fast machine the user may see a flash of the stale value. On a slow one the flash is obvious. If several effects feed each other, the cascade adds one render per link.

Effects also hide control flow. A reader sees a value change in one place. The consequence appears in an effect somewhere else. The dependency array decides when it runs. A missing or unstable dependency changes the behavior silently.

The HN record from 2025 and 2026 shows the cost in production. In September 2025 Cloudflare published a postmortem for a dashboard and API outage. The dashboard's `useEffect` had an object in its dependency array. The object was recreated on every render. The effect called the Tenant Service API on every render instead of once. The extra load coincided with a service deploy and overwhelmed the service. A September 2025 HN commenter used the incident as evidence that `useEffect` is not a simple hook. An August 2026 commenter argued the bug was easy to miss. It crossed services, hid in frontend code and stayed invisible at test traffic levels. [Cloudflare on the September 12, 2025 outage](https://blog.cloudflare.com/deep-dive-into-cloudflares-sept-12-dashboard-and-api-outage/) · [HN on the Cloudflare effect bug](https://news.ycombinator.com/item?id=45259684) · [HN on why the bug slipped through](https://news.ycombinator.com/item?id=49311035)

AI-generated code made the problem more common. A July 2026 commenter said assistants supervised by developers new to React produced excessive effects and memos. That commenter spent months untangling a few weeks of generated code. Another July 2026 commenter saw the same pattern. Values that should be computed were kept in state and synchronized by effects. A February 2026 commenter reported that a frontier model could not replace an effect-driven Redux dispatch chain with React Query calls. The effects were too tangled for the model to follow. [HN on AI-generated effect sprawl](https://news.ycombinator.com/item?id=48817359) · [HN on state that should be computed](https://news.ycombinator.com/item?id=48817464) · [HN on a model failing to untangle effects](https://news.ycombinator.com/item?id=46908356)

## A field guide to effects you can delete

The React docs have a full page on this topic. The table condenses it into the cases reviewers see most. [react.dev on you might not need an effect](https://react.dev/learn/you-might-not-need-an-effect)

| You wrote an effect that | Do this instead |
|---|---|
| Computes a value from props or state and stores it in state | Compute it during render. Use `useMemo` or the compiler if it is expensive. |
| Resets all state when a prop such as an ID changes | Pass that ID as a `key` from the parent. |
| Adjusts part of the state when a prop changes | Derive the value during render. If you must store it, compare with the previous prop during render. |
| Runs logic because the user clicked or submitted | Run the logic in the event handler. |
| Notifies a parent through a callback after local state changes | Call the parent callback in the same handler that sets the state. |
| Passes data up to a parent | Fetch or own the data in the parent and pass it down. |
| Subscribes to an external store and copies values into state | Use `useSyncExternalStore`. |
| Initializes the app once | Run the code at module level or in the entry file. |
| Fetches data for the screen | Use a data library, a router loader or Server Components. Keep an effect only with proper cleanup. |

A March 2026 HN commenter described a large refactor of the first row. The task was to replace `useState` plus `useEffect` pairs with values computed through `useMemo`. An AI assistant made hundreds of mostly correct edits. It also placed some `useMemo` calls after code that used their result. The team fixed those by hand. The lesson for reviewers: this refactor is mechanical but order-sensitive. Run the type checker and the tests after each batch. [HN on an assisted effect refactor](https://news.ycombinator.com/item?id=47373241)

A January 2026 commenter claimed that setting state in an effect costs about the same as setting it in `useState`. The claim is wrong for the visible result. The effect version commits the initial value first and then renders again. The worked example below measures the difference. [HN on effect and state equivalence](https://news.ycombinator.com/item?id=46698503)

## Worked refactor: an invoice panel with five effects

A field service app shows an invoice panel for the selected customer. A technician can enter a discount code and send the invoice. The original component used five effects.

```tsx
type InvoiceProps = { customerId: string; lines: Line[]; postInvoice: PostInvoice };

export function InvoicePanelBefore({ customerId, lines, postInvoice }: InvoiceProps) {
  const [subtotal, setSubtotal] = useState(0);
  const [tax, setTax] = useState(0);
  const [total, setTotal] = useState(0);
  const [discountCode, setDiscountCode] = useState('');
  const [submitRequested, setSubmitRequested] = useState(false);
  const [status, setStatus] = useState<string | null>(null);

  useEffect(() => {
    setSubtotal(lines.reduce((sum, l) => sum + l.qty * l.unitPrice, 0));
  }, [lines]);
  useEffect(() => {
    setTax(Math.round(subtotal * TAX_RATE));
  }, [subtotal]);
  useEffect(() => {
    setTotal(subtotal + tax);
  }, [subtotal, tax]);
  useEffect(() => {
    setDiscountCode('');
    setStatus(null);
  }, [customerId]);
  useEffect(() => {
    if (!submitRequested) return;
    setSubmitRequested(false);
    postInvoice({ customerId, total, discountCode }).then(() => setStatus('Invoice sent'));
  }, [submitRequested, customerId, total, discountCode, postInvoice]);

  return (
    <section>
      <p>Total {total}</p>
      <input aria-label="Discount code" value={discountCode} onChange={(e) => setDiscountCode(e.target.value)} />
      <button onClick={() => setSubmitRequested(true)}>Send invoice</button>
      {status && <p role="status">{status}</p>}
    </section>
  );
}
```

**Diagnose each effect.**

1. The first three effects derive `subtotal`, `tax` and `total`. Each is a pure function of `lines`. They form a chain. A `Profiler` around the panel counted four commits on mount. The screen showed a total of 0, then 0 again, then 600 and finally 660.
2. The fourth effect resets the discount code when the customer changes. For one commit after a customer switch, the old code sits next to the new customer. A technician who clicks fast can send a discount to the wrong customer.
3. The fifth effect is an event disguised as an effect. A flag records that the user clicked. The effect watches the flag. It must list every value it reads as a dependency. If `postInvoice` is an unstable inline function from the parent, the effect reruns more often than intended. Only the early return keeps it from sending twice.

**Refactor.**

```tsx
export function invoiceTotals(lines: Line[]) {
  const subtotal = lines.reduce((sum, l) => sum + l.qty * l.unitPrice, 0);
  const tax = Math.round(subtotal * TAX_RATE);
  return { subtotal, tax, total: subtotal + tax };
}

function InvoiceEditor({ customerId, lines, postInvoice }: InvoiceProps) {
  const [discountCode, setDiscountCode] = useState('');
  const [status, setStatus] = useState<string | null>(null);
  const { total } = invoiceTotals(lines);

  async function handleSend() {
    await postInvoice({ customerId, total, discountCode });
    setStatus('Invoice sent');
  }

  return (
    <section>
      <p>Total {total}</p>
      <input aria-label="Discount code" value={discountCode} onChange={(e) => setDiscountCode(e.target.value)} />
      <button onClick={handleSend}>Send invoice</button>
      {status && <p role="status">{status}</p>}
    </section>
  );
}

export function InvoicePanelAfter(props: InvoiceProps) {
  return <InvoiceEditor key={props.customerId} {...props} />;
}
```

The derived values became a plain function. The function is easy to unit test on its own. The reset became a key on the inner editor. A new customer gets a fresh editor in the same commit. The submit logic moved into the click handler. It reads the values from the render that produced the button. It has no dependency array to get wrong.

**Verify.** The tested copy runs one test suite against both versions with `describe.each`. The suite checks the displayed total and the payload sent to the API. It also checks that the discount code clears when the customer changes. Both versions pass. A separate test wraps each version in a `Profiler`. The refactored version commits once on mount. The original commits four times.

```tsx
describe.each([
  ['before', InvoicePanelBefore as Panel],
  ['after', InvoicePanelAfter as Panel],
])('%s refactor', (_label, Panel) => {
  test('shows the total and sends the invoice with the discount code', async () => {
    const postInvoice = vi.fn<PostInvoice>(async () => {});
    render(<Panel customerId="c1" lines={lines} postInvoice={postInvoice} />);
    expect(screen.getByText('Total 660')).toBeInTheDocument();
    await userEvent.type(screen.getByLabelText('Discount code'), 'SPRING');
    await userEvent.click(screen.getByRole('button', { name: 'Send invoice' }));
    expect(await screen.findByRole('status')).toHaveTextContent('Invoice sent');
    expect(postInvoice).toHaveBeenCalledWith({ customerId: 'c1', total: 660, discountCode: 'SPRING' });
  });
});
```

Running the same behavior tests against both versions is the safest way to do this refactor. Write the tests against the old component first. Refactor. Keep the tests. Delete the old component.

The handbook's recommendation: if `total` were expensive to compute, wrap the call in `useMemo` or rely on the compiler. Do not move it back into state.

## Effects that should stay

Some effects are correct. They connect to something React does not control and they clean up after themselves. Fetching for the visible entity is the classic case when you have no data library.

```tsx
export function JobHeader({ jobId, loadJob }: { jobId: string; loadJob: LoadJob }) {
  const [job, setJob] = useState<Job | null>(null);
  useEffect(() => {
    const controller = new AbortController();
    let ignore = false;
    setJob(null);
    loadJob(jobId, controller.signal).then(
      (result) => {
        if (!ignore) setJob(result);
      },
      () => {},
    );
    return () => {
      ignore = true;
      controller.abort();
    };
  }, [jobId, loadJob]);
  return <h2>{job ? job.title : 'Loading job'}</h2>;
}
```

The cleanup does two jobs. It aborts the request for the old job. It also sets a flag that discards a late answer. The tested copy switches from one job to another. It resolves the second request first and the first request last. The heading still shows the second job. Without the flag, the late answer for the old job would overwrite the screen.

HN practitioners disagree about fetching in effects. An April 2026 commenter called it a widely documented antipattern. Another April 2026 commenter pushed back. Fetching in an effect is not inherently fragile, that commenter wrote. Calling one library the only right way struck that commenter as arrogant. A third April 2026 commenter observed that most apps put too much server data into client state. TanStack Query already solves the hard parts. [HN on fetching in effects as an antipattern](https://news.ycombinator.com/item?id=47698796) · [HN defending fetching in effects](https://news.ycombinator.com/item?id=47823599) · [HN on under-using TanStack Query](https://news.ycombinator.com/item?id=47697266)

Our synthesis: a fetch effect with abort and ignore logic is correct. It is also incomplete. It has no cache, no deduplication, no retry and no shared loading state. Once a second component needs the same data, move to a library or a loader. [Data fetching and server state](06-data-fetching-and-server-state.md) owns that decision.

## Dependencies are not configuration

The dependency array is not a list of things that should trigger the effect. It is a list of every reactive value the effect reads. The lint rule from eslint-plugin-react-hooks checks it. If the effect reruns too often, change the code so that it reads fewer reactive values. Do not edit the list. [react.dev on removing effect dependencies](https://react.dev/learn/removing-effect-dependencies)

Techniques that reduce dependencies honestly:

- **Move objects and functions inside the effect.** An options object created during render is new every time. Created inside the effect, it is not a dependency.
- **Depend on primitives.** Use `options.roomId` instead of `options` when only the ID matters.
- **Use updater functions.** `setItems((prev) => [...prev, item])` removes `items` from the list.
- **Split unrelated work into separate effects.** Each effect then has its own smaller list.
- **Extract event logic into an Effect Event.** See the next section.

The Cloudflare outage is a dependency bug of the first kind. An object rebuilt during render sat in the dependency array. Moving the object inside the effect or depending on its primitive fields would have prevented it. An October 2025 HN commenter listed this exact pattern next to stale closures and index keys. All three are bugs that React's abstractions make hard to see. [HN on recreated objects in dependency arrays](https://news.ycombinator.com/item?id=45704560)

## useEffectEvent

React 19.2 added `useEffectEvent`. It solves a specific problem. An effect sometimes needs to read a value without reacting to it. [react.dev on useEffectEvent](https://react.dev/reference/react/useEffectEvent) · [react.dev on separating events from effects](https://react.dev/learn/separating-events-from-effects)

Consider a dispatch feed that subscribes to messages for one technician. When a message arrives, it plays a chime unless the user muted sound. The subscription should depend on the technician. It should not depend on the mute setting. Toggling mute must not drop and recreate the connection.

```tsx
type DispatchFeedProps = {
  channel: Channel;
  technicianId: string;
  muted: boolean;
  playChime: () => void;
};

export function DispatchFeed({ channel, technicianId, muted, playChime }: DispatchFeedProps) {
  const [messages, setMessages] = useState<JobMessage[]>([]);

  const onMessage = useEffectEvent((m: JobMessage) => {
    setMessages((prev) => [...prev, m]);
    if (!muted) playChime();
  });

  useEffect(() => {
    setMessages([]);
    const unsubscribe = channel.subscribe(technicianId, (m) => onMessage(m));
    return unsubscribe;
  }, [channel, technicianId]);

  return (
    <ul aria-label="Dispatch messages">
      {messages.map((m, i) => (
        <li key={`${m.jobId}-${i}`}>{m.text}</li>
      ))}
    </ul>
  );
}
```

`onMessage` always sees the latest `muted` and `playChime`. It is not a dependency. The tested copy pushes one message, toggles mute and pushes another. It asserts one subscription and one chime. A second test changes the technician and asserts that the old subscription was removed.

Rules for Effect Events:

- Call them only from inside effects or other Effect Events. Never call them during render.
- Do not pass them to other components or hooks.
- Do not list them in dependency arrays. Their identity changes on every render on purpose. An effect that lists one will rerun on every render. That makes the misuse obvious.
- Do not use them to silence the lint rule. Use them only for logic that is truly an event fired from an effect.
- Upgrade eslint-plugin-react-hooks to a version that understands them.
- On 19.3 and later, Effect Events read the latest values inside `memo` and `forwardRef` components too. Earlier versions had a bug there.

The hook drew mixed reactions on HN. A July 2025 commenter had seen many legitimate cases for reading the latest value in an effect. That commenter welcomed the hook after years of being told such cases were mistakes. Another July 2025 commenter noted that a "use latest" ref pattern already gave the same benefit. Critics were blunter. One July 2025 commenter found the hook cryptic compared with old class lifecycle code. An October 2025 commenter called it a band-aid for `useEffect`. [HN on reading latest values](https://news.ycombinator.com/item?id=44721456) · [HN on the use latest pattern](https://news.ycombinator.com/item?id=44723124) · [HN on useEffectEvent as cryptic](https://news.ycombinator.com/item?id=44717852) · [HN on useEffectEvent as a band-aid](https://news.ycombinator.com/item?id=45446896)

Our synthesis: replace hand-written "latest ref" helpers with `useEffectEvent` once you are on 19.2. The built-in hook is checked by the linter. The hand-written ref pattern is not. Keep the number of Effect Events small. A component with many of them usually has effects that should be event handlers.

## Refs

A ref holds a value that survives renders but does not trigger one. Use refs for DOM nodes, timer IDs, the latest instance of a third-party object and other values the UI does not display. [react.dev on useRef](https://react.dev/reference/react/useRef)

Two rules keep refs safe.

1. Do not read or write `ref.current` during render. The one exception is lazy initialization, where you check for `null` and assign once. Reading during render makes the output depend on something React cannot track. The compiler flags this.
2. Read and write refs in event handlers and effects. Those run outside render.

An October 2026 HN commenter described the friction of wrapping imperative libraries. The library hands you an instance to keep. Construction needs a DOM element. Listeners need rebinding when props change. The result is often many effects and memos with sync bugs. The pattern below keeps that code contained. Create the instance in a ref callback or an effect. Keep it in a ref. Push prop changes into it from effects with narrow dependencies. [HN on integrating third-party libraries](https://news.ycombinator.com/item?id=49933471)

## Ref as a prop

In React 19 a function component receives `ref` like any other prop. `forwardRef` is no longer needed. The React team plans to deprecate it in a future version. [react.dev on React 19](https://react.dev/blog/2024/12/05/react-19)

```tsx
export function TextField({
  label,
  ref,
  ...inputProps
}: ComponentProps<'input'> & { label: string; ref?: Ref<HTMLInputElement> }) {
  return (
    <label>
      {label}
      <input ref={ref} {...inputProps} />
    </label>
  );
}

export function SearchPanel() {
  const inputRef = useRef<HTMLInputElement>(null);
  return (
    <>
      <TextField label="Search jobs" ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>Focus search</button>
    </>
  );
}
```

The tested copy clicks the button and asserts that the input has focus. Note where the focus call lives. It is in a click handler, not an effect. A September 2025 HN commenter made the same point in a debate about effects. Focusing an input usually responds to a user action. The event handler is the right place. Effects are for systems React does not manage. [HN on focus in event handlers](https://news.ycombinator.com/item?id=45253849)

HN welcomed the change at release. A December 2024 commenter called ref as a prop one of the best parts of React 19. By 2026, a January commenter treated `forwardRef` in a new React 19 project as a sign of AI-generated code. Assistants trained on older code still produce it. [HN on ref as a prop](https://news.ycombinator.com/item?id=42331806) · [HN on forwardRef as an AI tell](https://news.ycombinator.com/item?id=46558387)

`useImperativeHandle` still works with ref as a prop. Use it when a component must expose a small imperative API such as `focus` or `scrollToRow` instead of its DOM node. [react.dev on useImperativeHandle](https://react.dev/reference/react/useImperativeHandle) · [TypeScript](17-typescript.md) covers the ref types.

## Ref callbacks with cleanup

A ref callback runs when React attaches a DOM node. In React 19 it may return a cleanup function. React calls the cleanup when the node detaches. Before React 19, React called the callback again with `null`. Callbacks that return a cleanup skip the `null` call. [react.dev on ref callbacks](https://react.dev/reference/react-dom/components/common)

```tsx
export function SignaturePad({ onStroke }: { onStroke: (x: number, y: number) => void }) {
  return (
    <canvas
      aria-label="Signature"
      ref={(canvas) => {
        if (!canvas) return;
        const handle = (e: PointerEvent) => onStroke(e.offsetX, e.offsetY);
        canvas.addEventListener('pointermove', handle, { passive: true });
        return () => canvas.removeEventListener('pointermove', handle);
      }}
    />
  );
}
```

The tested copy dispatches a pointer event and checks the handler ran. It then unmounts and asserts that the listener was removed.

Three details matter.

1. **An inline callback is a new function every render.** React calls the old cleanup and the new callback on each render. That is fine for cheap work such as adding a listener. For expensive setup, define the callback with `useCallback` or let the compiler memoize it.
2. **Strict Mode calls ref callbacks twice on mount.** A callback without cleanup will attach two listeners in development. The double call is the signal to add a cleanup.
3. **TypeScript rejects implicit returns.** `ref={(n) => (instance = n)}` now fails type checking. The arrow returns the assignment. TypeScript reads that value as an invalid cleanup. Use a block body.

## Fragment refs

React 19.3 lets you pass a ref to `<Fragment>`. React gives you a `FragmentInstance`. It acts on the Fragment's DOM children as a group. It does not add a wrapper element. [react.dev on Fragment](https://react.dev/reference/react/Fragment)

The instance offers a fixed set of methods:

- `addEventListener`, `removeEventListener` and `dispatchEvent` for first-level children.
- `focus`, `focusLast` and `blur` across nested children, depth-first.
- `observeUsing` and `unobserveUsing` for an `IntersectionObserver` or `ResizeObserver`.
- `getClientRects`, `getRootNode`, `compareDocumentPosition` and `scrollIntoView`.

```tsx
export function ChecklistGroup({ children }: { children: ReactNode }) {
  const [lastFocused, setLastFocused] = useState<string | null>(null);
  return (
    <>
      <Fragment
        ref={(fragment: FragmentInstance | null) => {
          if (!fragment) return;
          const handle = (e: Event) => setLastFocused((e.target as HTMLElement).getAttribute('aria-label'));
          fragment.addEventListener('focusin', handle);
          return () => fragment.removeEventListener('focusin', handle);
        }}
      >
        {children}
      </Fragment>
      <p role="status">{lastFocused ? `Editing ${lastFocused}` : 'Nothing selected'}</p>
    </>
  );
}

export function FocusFirstButton({ children }: { children: ReactNode }) {
  const groupRef = useRef<FragmentInstance>(null);
  return (
    <>
      <button onClick={() => groupRef.current?.focus()}>Start checklist</button>
      <Fragment ref={groupRef}>{children}</Fragment>
    </>
  );
}
```

`ChecklistGroup` reports which field the technician is editing. It works for any children, even components that do not expose a ref. `FocusFirstButton` moves focus to the first focusable child. The tested copy passes a paragraph followed by two inputs. Focus lands on the first input and skips the paragraph.

TypeScript needs one detail. The DOM methods of `FragmentInstance` come from the `react-dom` types. Import `react-dom` somewhere in the program, or add `import type {} from 'react-dom'` to the file.

Use a Fragment ref when a wrapper element would break layout or semantics. Common cases are table rows, grid children and list items. Use it too when you cannot change the child components. Prefer a plain element ref when you control a single root element. The 19.3 release also fixed a listener leak in `FragmentInstance` caused by capture options. Stay on a current patch release.

## useSyncExternalStore

`useSyncExternalStore` subscribes a component to a store outside React. React reads the store during render and stays consistent during concurrent rendering. Different parts of the UI never show different versions of the same store. [react.dev on useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)

```tsx
export function createSyncQueueStore(initial: SyncQueue) {
  let snapshot = initial;
  const listeners = new Set<() => void>();
  return {
    getSnapshot: () => snapshot,
    subscribe(listener: () => void) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
    update(next: Partial<SyncQueue>) {
      snapshot = { ...snapshot, ...next };
      listeners.forEach((l) => l());
    },
  };
}

export function PendingBadge({ store }: { store: SyncQueueStore }) {
  const pending = useSyncExternalStore(store.subscribe, () => store.getSnapshot().pending);
  return <span role="status">{pending === 0 ? 'All synced' : `${pending} waiting`}</span>;
}

function subscribeOnline(callback: () => void) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

export function useOnline() {
  return useSyncExternalStore(subscribeOnline, () => navigator.onLine, () => true);
}
```

The rules are strict.

- **`getSnapshot` must return the same value while the store is unchanged.** React compares snapshots with `Object.is`. A snapshot function that builds a new object each call never matches. React warns that the result should be cached. It then re-renders in a loop until it throws a maximum update depth error. Return a stored object or select a primitive, as `PendingBadge` does.
- **`subscribe` should be stable.** A new function each render makes React resubscribe each render. Define it outside the component or memoize it.
- **Pass a server snapshot for server rendering.** Without the third argument, rendering on the server throws. `useOnline` assumes online on the server.

An October 2026 HN commenter described this trap with third-party libraries. Many library getters return a fresh object on every call. Passed to the hook directly, such a getter causes an infinite render loop. Wrap the getter in your own cache, or select primitive fields. A July 2025 commenter reported fewer than five effects in a sizeable codebase. Every subscription except one polling loop used `useSyncExternalStore`. [HN on snapshot identity](https://news.ycombinator.com/item?id=49933471) · [HN on replacing effects with external stores](https://news.ycombinator.com/item?id=44720332)

Application code rarely needs this hook for its own state. State libraries such as Redux and Zustand use it internally. Reach for it directly for browser APIs and small module-level stores. [State design](05-state-design.md) covers the libraries. React 19.3 fixed a bug where the hook missed store mutations that happened while an `<Activity>` tree was hidden.

## useLayoutEffect

`useLayoutEffect` runs after React updates the DOM and before the browser paints. Use it to measure layout and adjust before the user sees the first frame. Tooltips, popovers and auto-sizing text areas are the usual cases. [react.dev on useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)

```tsx
export function Tooltip({ anchor, children }: { anchor: DOMRect; children: ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);
  const [height, setHeight] = useState(0);
  useLayoutEffect(() => {
    if (ref.current) setHeight(ref.current.getBoundingClientRect().height);
  }, [children]);
  const fitsAbove = anchor.top - height >= 0;
  const top = fitsAbove ? anchor.top - height : anchor.bottom;
  return (
    <div ref={ref} role="tooltip" style={{ position: 'fixed', left: anchor.left, top }}>
      {children}
    </div>
  );
}
```

The first render uses a height of zero. The layout effect measures the real height and sets state. React re-renders synchronously before paint. The user sees only the final position. An April 2026 HN commenter gave this advice to a developer who had built a font-metrics library to predict text height. A layout effect could measure and adjust before repaint without a visible shift. [HN on measuring before paint](https://news.ycombinator.com/item?id=47644076)

Costs to keep in mind:

- Layout effects block paint. Keep them short.
- Layout effects do not run during server rendering. The server HTML shows the unmeasured state. Hide the element until the client measures it, or render it only on the client. On 19.3, `use(browser())` is one way to do that. [Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) covers it.
- jsdom has no layout. Component tests cannot verify positions. Test the positioning math as a pure function. Verify real layout in a browser test. The tooltip example was type-checked but not run for that reason.

## Failure walkthrough: an effect that calls an API on every render

This walkthrough follows the shape of the Cloudflare incident. The details are invented. The props type is `{ orgId: string; loadOrganizations: LoadOrganizations }`.

**Symptom.** After a frontend deploy, the organizations API sees ten times its normal request rate. No single user does anything unusual. The backend team suspects a retry storm.

**Triage.** Request logs show bursts of identical calls from the same browser session within a second. That rules out normal user behavior. It points at code that calls the API from render or from an effect that reruns.

**Find the effect.** The deploy diff contains this change.

```tsx
export function OrgListBuggy({ orgId, loadOrganizations }: OrgListProps) {
  const [orgs, setOrgs] = useState<Org[]>([]);
  const filters = { orgId, includeArchived: false };
  useEffect(() => {
    let ignore = false;
    loadOrganizations(filters).then((result) => {
      if (!ignore) setOrgs(result);
    });
    return () => {
      ignore = true;
    };
  }, [filters, loadOrganizations]);
  return <p>{orgs.length} organizations</p>;
}
```

`filters` is a new object on every render. Every render reruns the effect. Each response stores a new array in state. That state change causes another render. The new render creates another `filters` object. The effect runs again and the cycle repeats for as long as the component is mounted. The cleanup flag does not help. It discards stale responses but cannot stop the next request.

**Fix.** Depend on the primitive and build the object inside the effect.

```tsx
useEffect(() => {
  let ignore = false;
  loadOrganizations({ orgId, includeArchived: false }).then((result) => {
    if (!ignore) setOrgs(result);
  });
  return () => {
    ignore = true;
  };
}, [orgId, loadOrganizations]);
```

The tested copy renders both versions with a fake loader that resolves at once. The buggy version made more than three calls within 50 milliseconds. The fixed version made exactly one. The buggy test cannot use `act` to wait for the work to settle. The loop never settles. The test lets it run briefly on real timers and then unmounts.

A data library would deduplicate the calls even with a bad key. That is another reason to prefer one for server data.

**Prevent.**

1. Keep the exhaustive-deps lint rule on as an error. The rule warns when an object built during render makes an effect's dependencies change on every render. A warning that nobody reads does not stop a deploy.
2. Add a test that renders the component and counts API calls. A count above one fails the build.
3. Add rate alerts on internal APIs per client session. The failure was invisible at test traffic levels.
4. Treat any effect that calls an API without an abort and deduplication strategy as a review finding.

[Tabletop exercises](29-tabletop-exercises.md) turns this incident into a team exercise.

## Decision tests

1. **Does the effect only compute a value?** Delete it. Compute during render.
2. **Does the effect reset state when an ID changes?** Delete it. Use a key.
3. **Does the effect run because the user did something?** Move the logic into the handler.
4. **Does the effect talk to a system outside React?** Keep it. Give it a cleanup.
5. **Does the effect rerun when a value it only reads changes?** Move that read into an Effect Event.
6. **Does the effect copy values from an external store into state?** Replace it with `useSyncExternalStore`.
7. **Does the dependency array contain an object or function created during render?** Move the creation inside the effect or depend on primitives.
8. **Does the component wrap its children in a `<div>` only to attach a ref?** On 19.3, try a Fragment ref.
9. **Does the user see a jump when the component measures itself?** Use `useLayoutEffect`.
10. **Does the effect fetch data that other components also need?** Move to a data library or loader.

## Review checklist

- Every effect synchronizes with something outside React. None only computes or copies values.
- Every effect that subscribes, connects, sets a timer or starts a request returns a cleanup.
- Fetch effects abort stale requests and ignore late responses.
- No `eslint-disable` comment hides a dependency warning.
- No dependency array contains an object or function created during render.
- Effect Events are called only from effects. They are not passed down or listed as dependencies.
- No code reads or writes `ref.current` during render except for lazy initialization.
- New components take `ref` as a prop. No new `forwardRef`.
- Ref callbacks that set up listeners or observers return a cleanup and use a block body.
- `useSyncExternalStore` snapshots are cached or primitive. A server snapshot is provided where the component renders on the server.
- `useLayoutEffect` is used only for measurement before paint.
- Tests run the same behavior suite before and after any effect refactor.
