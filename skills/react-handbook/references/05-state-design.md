# State design: where each piece of state should live

[Back to the guide](index.md)

Most "state management" arguments are really arguments about where a value should live. A filter text box, a list of orders from the server, the current tab and the signed-in user are all state. They have different owners, lifetimes and sharing needs. Putting all of them in one tool is how teams end up with either a global store full of server data or forty `useState` calls synced by Effects.

This chapter gives a taxonomy, shows the built-in tools for each kind of state, then explains when Redux Toolkit, Zustand, Jotai or MobX earn their place. It closes with the signals debate. Server data caching is covered in depth in [Data fetching and server state](06-data-fetching-and-server-state.md). Form state is covered in [Forms and Actions](07-forms-and-actions.md).

## The taxonomy

Classify every value before you pick a tool. The categories below are the handbook's synthesis of the React docs and the practitioner positions cited in this chapter.

| Kind | Owner | Example | Default tool |
|---|---|---|---|
| Local | One component | Is the menu open? | `useState` |
| Derived | Nobody. Computed from other state or props | Filtered list, total price | A variable during render |
| Lifted | Closest common parent | Selected row shared by a list and a detail pane | `useState` in the parent, passed down |
| Reducer | One component with complex transitions | Checkout steps, editor modes | `useReducer` |
| URL | The address bar | Filters, sort, page, selected tab on a shareable screen | Router search params |
| Server cache | The server. The client holds a copy | Orders, profile, permissions | TanStack Query, SWR, RTK Query or router loaders |
| Global client | The app session | Theme, editor document, multi-step wizard spanning routes | Context for rare changes. A store for frequent ones |
| Form | The form until submit | Field values, validation errors | Uncontrolled inputs with Actions, or a form library |

The table has an order. Try each row's tool before moving down. A January 2025 commenter described a stack that follows this order closely. URL parameters hold app state. TanStack Query holds server state. Hooks hold local and reusable state. They reported never needing Redux or Zustand with that split. A June 2026 commenter answered the question "how do I choose" with the built-in minimum: `useState` for local state and context plus `useReducer` for shared state. [HN on URL, query cache and hooks](https://news.ycombinator.com/item?id=42860217) · [HN on the built-in default](https://news.ycombinator.com/item?id=48602113)

## Derived state: compute, do not copy

The most common state bug in React code is a second piece of state that mirrors a value React could compute. The usual shape is an Effect that watches one value and sets another:

```tsx
export function ProductListSynced({ products }: { products: Product[] }) {
  const [query, setQuery] = useState('');
  const [visible, setVisible] = useState<Product[]>(products);
  useEffect(() => {
    setVisible(products.filter((p) => p.name.toLowerCase().includes(query.toLowerCase())));
  }, [products, query]);
  return <ProductListView query={query} onQuery={setQuery} visible={visible} />;
}
```

This component renders twice for every keystroke. The first render shows the stale list. The Effect then corrects it. If a parent refetches `products`, the same lag appears. The fix removes state:

```tsx
export function ProductList({ products }: { products: Product[] }) {
  const [query, setQuery] = useState('');
  const visible = products.filter((p) => p.name.toLowerCase().includes(query.toLowerCase()));
  return <ProductListView query={query} onQuery={setQuery} visible={visible} />;
}
```

If the computation is expensive, memoize it. With the React Compiler enabled the compiler usually does this for you. Without it, use `useMemo`. Do not reintroduce state. The React docs cover this case at length. [react.dev on you might not need an Effect](https://react.dev/learn/you-might-not-need-an-effect) · [react.dev on choosing the state structure](https://react.dev/learn/choosing-the-state-structure)

Derived state has one hard case. Sometimes a value starts as a copy of a prop and then the user edits it. An April 2025 commenter hit this. Their form value had to update when another value changed, but user actions could also change it. Computing it inline did not work because it was not a pure function of one source. They concluded `useReducer` fit better. That is the right instinct. When a value has several writers, model the writers as events. Resetting such a value from outside is a separate problem. A `key` on the component is the reliable reset. [Component design](04-component-design.md) discusses the trade-off. [HN on state with several writers](https://news.ycombinator.com/item?id=43617742)

## Lifting state and keeping it close

When two siblings need the same value, move the state to their closest common parent and pass it down. Lift only as far as needed. State that lives at the root re-renders the root on every change. State that lives next to its readers re-renders only them. [react.dev on sharing state between components](https://react.dev/learn/sharing-state-between-components)

Colocation also helps deletion. When a feature is removed, its state should leave with its components. State that was hoisted into a global store "just in case" tends to outlive the feature.

## Reducers for state with rules

Use `useReducer` when the next state depends on the previous state and on which event happened, and when some transitions are illegal. A checkout flow is a good example. Model each step as a variant of a discriminated union. Each variant carries only the data valid for that step:

```ts
export type CheckoutState =
  | { step: 'cart'; items: string[] }
  | { step: 'address'; items: string[] }
  | { step: 'payment'; items: string[]; address: string }
  | { step: 'submitting'; items: string[]; address: string }
  | { step: 'done'; orderId: string }
  | { step: 'failed'; items: string[]; address: string; error: string };

export function checkoutReducer(state: CheckoutState, event: CheckoutEvent): CheckoutState {
  switch (state.step) {
    case 'cart':
      return event.type === 'proceed' && state.items.length > 0 ? { step: 'address', items: state.items } : state;
    case 'address':
      return event.type === 'addressEntered' && event.address.trim() !== ''
        ? { step: 'payment', items: state.items, address: event.address.trim() }
        : state;
    case 'payment':
      return event.type === 'submit' ? { ...state, step: 'submitting' } : state;
    case 'submitting':
      if (event.type === 'succeeded') return { step: 'done', orderId: event.orderId };
      if (event.type === 'rejected') return { ...state, step: 'failed', error: event.error };
      return state; // a second submit while submitting is ignored
    case 'failed':
      return event.type === 'retry' ? { step: 'payment', items: state.items, address: state.address } : state;
    case 'done':
      return state;
  }
}
```

The reducer is a pure function. Its tests need no React. The tested copy replays event lists with `Array.prototype.reduce` and checks three things. The happy path ends in `done`. A double submit is ignored and a failure can be retried. An empty cart cannot proceed. Bugs like a double charge from a double click are now impossible by construction. The `submitting` state ignores `submit`.

A June 2025 commenter argued that most UIs benefit from being modeled as finite state machines. They valued XState but found the learning curve hard to sell to a team. A reply from the same thread pushed back. In practice most reducer-shaped state turns out to be a boolean or a fetch status. A server cache library handles fetch status better. Both are right about different code. Use a reducer or a state machine library where transitions have rules. Do not use one for a toggle. [HN on modeling UI as state machines](https://news.ycombinator.com/item?id=44150802) · [HN on when reducers are overkill](https://news.ycombinator.com/item?id=44151022) · [react.dev on useReducer](https://react.dev/reference/react/useReducer)

## URL state

The URL is the only state container the user can bookmark, share and navigate with the Back button. Filters, sort order, pagination, a selected record and a selected tab on a screen people link to all belong there. A November 2025 commenter described teaching a colleague that values already in the URL need no React state at all. A dissenting commenter in the same thread argued that the URL is for location and that stuffing it with state surprises users. The two views meet at a useful test. Put a value in the URL when a user would expect a copied link to reproduce it. Keep it out when the link would be wrong to reproduce it, such as an open confirmation dialog. [HN on using the URL instead of state](https://news.ycombinator.com/item?id=45799722) · [HN on the URL as location](https://news.ycombinator.com/item?id=45795105)

With a router, use its search parameter API. React Router, TanStack Router and Next.js all provide one. TanStack Router can validate search params with a schema. See [React Router and Remix](13-react-router-and-remix.md) and [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md). Without a router, a small hook over `useSyncExternalStore` is enough:

```ts
const listeners = new Set<() => void>();
function notify() {
  listeners.forEach((l) => l());
}

function subscribe(listener: () => void) {
  listeners.add(listener);
  window.addEventListener('popstate', listener); // back and forward buttons
  return () => {
    listeners.delete(listener);
    window.removeEventListener('popstate', listener);
  };
}

export function useSearchParam(name: string, fallback = ''): [string, (value: string, mode?: 'push' | 'replace') => void] {
  const value = useSyncExternalStore(
    subscribe,
    () => new URLSearchParams(window.location.search).get(name) ?? fallback,
    () => fallback, // server render has no window
  );

  const setValue = useCallback(
    (next: string, mode: 'push' | 'replace' = 'replace') => {
      const url = new URL(window.location.href);
      if (next === fallback) url.searchParams.delete(name);
      else url.searchParams.set(name, next);
      if (mode === 'push') window.history.pushState(null, '', url);
      else window.history.replaceState(null, '', url);
      notify(); // pushState and replaceState do not fire popstate
    },
    [name, fallback],
  );

  return [value, setValue];
}
```

Two details matter. `pushState` and `replaceState` do not fire `popstate`. The hook therefore notifies its own listeners. The snapshot is a string. Strings compare by value, which keeps `useSyncExternalStore` stable. The tests read an initial value from the URL, write a new one, then simulate Back and check that the component follows.

Choose `replace` for keystrokes in a search box and `push` for deliberate navigation such as changing a tab. Otherwise the Back button walks through every typed letter. A July 2025 commenter recommended nuqs for this problem in React. It handles parsing, serialization and throttling of URL updates. Those are the parts a hand-written hook gets wrong first. [HN on nuqs](https://news.ycombinator.com/item?id=44730358) · [nuqs](https://nuqs.dev/) · [react.dev on useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)

## Server state is a cache, not client state

Data that the server owns is not your state. You hold a copy that can go stale. Treating it as a cache changes the design. You need deduplication, background refresh, invalidation after mutations and error and loading status per request. A June 2025 commenter who had built RxJS-heavy state layers said separating server state and caching from client state was a huge simplification. Another commenter in the same thread summarized a common modern split: TanStack Query for anything involving I/O and an atom library for the rest. [HN on separating server state](https://news.ycombinator.com/item?id=44151246) · [HN on TanStack Query plus Jotai](https://news.ycombinator.com/item?id=44150742)

Once server data moves to a cache, the remaining client state is usually small. That is the main reason many teams that adopted a query library found they no longer needed a global store. [Data fetching and server state](06-data-fetching-and-server-state.md) covers the libraries, invalidation and the disagreement over whether a state library should hold server data at all.

## Context and its re-render cost

Context is the built-in way to share a value across a subtree. Its cost model is simple. When a provider's value changes by `Object.is`, every component that reads that context re-renders. Components that do not read it are unaffected, even if they sit inside the provider.

A June 2025 thread showed how often this is misunderstood. One commenter claimed context re-renders everything from where it was created. A reply showed a provider that holds state and renders `children`. When the provider's state changes, the provider re-renders, but `children` is the same element created by the parent and React skips it. Only consumers re-render. Another commenter added perspective. A React re-render is cheaper than people assume. Painting the DOM is the expensive part. A wasted render of an unchanged subtree often costs nothing measurable. [HN on what context re-renders](https://news.ycombinator.com/item?id=44153944) · [HN on re-render cost](https://news.ycombinator.com/item?id=44152695)

The cost becomes real in two situations. The first is a value that changes often, such as a cursor position. The second is a large number of consumers that only need part of the value. The common mistake is one context that carries state and actions together:

```tsx
const CartContext = createContext<{ state: CartState; add: (sku: string) => void } | null>(null);

export function SingleCartProvider({ children }: { children: ReactNode }) {
  const [state, setState] = useState<CartState>({ skus: [] });
  const add = (sku: string) => setState((s) => cartReducer(s, { type: 'add', sku }));
  return <CartContext value={{ state, add }}>{children}</CartContext>;
}
```

Every "Add to cart" button on the page reads this context only for `add`. Each still re-renders whenever the cart changes. Split the context by rate of change. `dispatch` from `useReducer` is stable for the life of the component. Put it in its own context:

```tsx
const CartStateContext = createContext<CartState | null>(null);
const CartDispatchContext = createContext<Dispatch<CartAction> | null>(null);

export function SplitCartProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(cartReducer, { skus: [] });
  return (
    <CartDispatchContext value={dispatch}>
      <CartStateContext value={state}>{children}</CartStateContext>
    </CartDispatchContext>
  );
}
```

The tested copy counts renders of an add button under each provider. With one context the button renders twice after a click. With split contexts it renders once, at mount. React's docs show the same pattern. [react.dev on scaling up with reducer and context](https://react.dev/learn/scaling-up-with-reducer-and-context)

The React Compiler helps with half of this problem. It memoizes the `{ state, add }` object. The object is then recreated only when `state` changes. The compiler cannot stop a consumer from re-rendering when the value it reads actually changed. React has no built-in context selector. A December 2025 commenter noted that a `useContextSelector` proposal was deprioritized by the core team. When consumers need fine-grained subscriptions to a frequently changing value, use an external store with selectors. [HN on useContextSelector](https://news.ycombinator.com/item?id=46241244) · [React Compiler and memoization](20-react-compiler-and-memoization.md)

## External stores and the libraries

Every popular React store uses the same mechanism underneath. The state lives outside React. Components subscribe with a selector. A component re-renders only when its selected slice changes. Here is the core in about twenty-five lines, tested:

```ts
export function createStore<T>(initial: T) {
  let state = initial;
  const listeners = new Set<() => void>();
  return {
    getState: () => state,
    setState(update: (prev: T) => T) {
      const next = update(state);
      if (Object.is(next, state)) return;
      state = next;
      listeners.forEach((l) => l());
    },
    subscribe(listener: () => void) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}

export function useStore<T, S>(store: Store<T>, selector: (state: T) => S): S {
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),
    () => selector(store.getState()),
  );
}
```

The test updates two unrelated fields and confirms the zoom label does not re-render. It then updates zoom and confirms one re-render. Use a real library in production. Libraries add middleware, devtools, persistence and server rendering support. Knowing the core helps you debug them.

The library examples below are illustrations and were not run in this handbook's test project.

**Redux Toolkit.** A December 2025 comment from the Redux maintainer pointed out that Redux is still the most widely used React state library. They put Redux Toolkit at about 30 million npm downloads a month. They also acknowledged that Zustand had become very popular and that React Query had become the default for fetching. A January 2026 commenter answered complaints about chained Redux actions. Well-structured Redux is maintainable. Redux Toolkit is the batteries-included way to write it. Many bad Redux codebases are simply old. A February 2026 commenter gave the history. Before hooks, stable context and query libraries, Redux and MobX filled gaps that no longer exist for many apps. [HN from the Redux maintainer](https://news.ycombinator.com/item?id=46153414) · [HN on well-structured Redux](https://news.ycombinator.com/item?id=46672729) · [HN on why Redux once made more sense](https://news.ycombinator.com/item?id=47032119) · [Redux Toolkit on why RTK is Redux today](https://redux-toolkit.js.org/introduction/why-rtk-is-redux-today)

```ts
const cartSlice = createSlice({
  name: 'cart',
  initialState: { skus: [] as string[] },
  reducers: {
    added(state, action: PayloadAction<string>) {
      state.skus.push(action.payload); // Immer makes this an immutable update
    },
  },
});
export const store = configureStore({ reducer: { cart: cartSlice.reducer } });
// In a component: const count = useSelector((s: RootState) => s.cart.skus.length);
```

Redux is reasonable when you want every state change as a serializable, logged event. It fits when time-travel debugging or a large team's need for one enforced pattern outweighs ceremony. It also fits when you already use RTK Query for server state.

**Zustand.** A hook-shaped store with selectors and little ceremony. The June 2025 commenter who called re-renders cheap also called Zustand the simplest efficient option. A January 2026 commenter found a real limitation. Initializing a Zustand store from props or other hook state before the first render requires wrapping it in React context. That brings back the boilerplate they had hoped to avoid. [HN on Zustand as the simplest store](https://news.ycombinator.com/item?id=44152695) · [HN on initializing Zustand from props](https://news.ycombinator.com/item?id=46694913) · [Zustand docs](https://zustand.docs.pmnd.rs/learn/getting-started/introduction)

```ts
const useEditor = create<{ zoom: number; setZoom: (z: number) => void }>()((set) => ({
  zoom: 1,
  setZoom: (zoom) => set({ zoom }),
}));
const zoom = useEditor((s) => s.zoom);
```

Zustand is reasonable for app-wide client state that changes often and is read in many places. Examples include an editor's selection, a media player's state and a layout's panel sizes.

**Jotai.** State as small atoms that compose. Derived atoms recompute when their inputs change. A June 2025 commenter reported no scaling problems with Jotai on very large apps. They contrasted it with Redux coupling and its difficulty with values that are not plain JSON, such as `Map` and `Set`. In the same thread another commenter had just inherited a Jotai codebase with more than 200 atoms and was struggling to follow it. A June 2026 commenter described a hybrid. Page-level context provides Jotai atoms that wrap Immer-managed objects. A small action layer reads and writes atoms. Components contain no `useEffect` for state transitions. [HN on Jotai at scale](https://news.ycombinator.com/item?id=44151022) · [HN on inheriting 200 atoms](https://news.ycombinator.com/item?id=44151246) · [HN on context plus Jotai atoms](https://news.ycombinator.com/item?id=48562139) · [Jotai docs](https://jotai.org/docs/introduction)

```ts
const zoomAtom = atom(1);
const zoomPercentAtom = atom((get) => Math.round(get(zoomAtom) * 100));
// In components: const [zoom, setZoom] = useAtom(zoomAtom); const pct = useAtomValue(zoomPercentAtom);
```

Jotai is reasonable when state is a graph of small independent values with derivations between them. Give atoms a home. Keep them in a module per feature, never in one global file.

**MobX.** Mutable observable objects. Components wrapped in `observer` re-render when the properties they read during render change. An April 2025 commenter called it the holy grail. Components re-render exactly when what they accessed changes. A February 2026 commenter found it much easier than Redux. The June 2025 Jotai advocate disagreed. They found proxy-based systems such as MobX and Valtio too magical and the class-oriented style too all-in. [HN on MobX tracking](https://news.ycombinator.com/item?id=43617077) · [HN on MobX versus Redux](https://news.ycombinator.com/item?id=47031420) · [MobX docs](https://mobx.js.org/README.html)

MobX is reasonable for domain models with many interrelated mutable objects, such as a diagram editor, when the team is comfortable with observable classes.

**Whichever you pick, the failure is usually usage.** A March 2025 commenter observed that React performance problems usually come from using the store badly. Components subscribe too broadly or too many components subscribe. [HN on store misuse causing re-renders](https://news.ycombinator.com/item?id=43358315)

## Decision tests for client state

- Is the value derived? Compute it. Stop.
- Is it read by one component? `useState` or `useReducer` in that component.
- Is it read by a few nearby components? Lift it.
- Should a copied link reproduce it? URL.
- Does the server own it? A query cache. See [chapter 06](06-data-fetching-and-server-state.md).
- Is it app-wide and does it change rarely? Context with a stable value.
- Is it app-wide, does it change often, and do many components read slices of it? An external store with selectors. Pick Zustand for one store with slices. Pick Jotai for many small derived values. Pick Redux Toolkit for logged events and strict conventions. Pick MobX for a mutable object graph.
- Does it have legal and illegal transitions? A reducer. Use a state machine library if the transitions span many screens or need visualization.

The handbook's recommendation: adopt at most one global client store per app. Write down which kinds of state are allowed in it. Server data should not be on that list.

## The signals debate

Most frameworks other than React now use signals. A signal is a reactive value that records which computations read it. When the signal changes, only those computations rerun. Solid, Preact Signals, Vue's reactivity, Svelte 5 runes and Angular signals all work this way. React's model is different. A state change re-runs the component function. React compares the resulting elements and commits the differences.

Critics see React as the outlier. A June 2025 commenter said React was being dragged reluctantly toward signals because they undercut its virtual DOM model. A September 2025 commenter called React's model inverted relative to every other major framework and blamed it for most hooks footguns. A February 2026 commenter explained the practical benefit in Vue. An update does not rerun whole components, which means less manual work with memoization. [HN on React resisting signals](https://news.ycombinator.com/item?id=44151162) · [HN on React's inverted model](https://news.ycombinator.com/item?id=45253310) · [HN on Vue signals and optimization](https://news.ycombinator.com/item?id=47002526)

Defenders argue the bottleneck is elsewhere. A September 2025 commenter pointed out that virtual DOM overhead exists but is rarely the bottleneck. Waterfall fetching and excessive revalidation are more likely culprits. React addresses those with Server Components and the compiler. [HN on where React's bottlenecks are](https://news.ycombinator.com/item?id=45253521)

Signals are not a standard yet. The TC39 signals proposal is at Stage 1. [TC39 signals proposal](https://github.com/tc39/proposal-signals)

Our synthesis has three parts. First, inside React you can already get signal-like granularity where it pays. External stores with selectors, Jotai atoms, MobX observers and Preact Signals' React integration all limit re-renders to the components that read a changed value. Second, the React Compiler removes most of the manual memoization that made React's model expensive to write. It does not change the model. Third, if fine-grained updates are central to your product, for example a canvas editor or a trading screen with thousands of live cells, measure before committing. [React and its alternatives](27-react-and-its-alternatives.md) discusses when a signals framework is the better choice for a whole app.

## Failure walkthrough: the dashboard that froze

A team moves a dashboard's filter state from context into a small external store to stop re-renders. The first deploy hangs the page. The console shows "The result of getSnapshot should be cached to avoid an infinite loop". Then it shows "Maximum update depth exceeded". The handbook reproduced both messages with React 19.3 and the `createStore` example above.

**Diagnose.** The new hook was `useStore(store, (s) => ({ status: s.status, sort: s.sort }))`. The selector builds a new object on every call. `useSyncExternalStore` calls the snapshot function and compares results with `Object.is`. Two fresh objects are never equal. React concludes the store changed during render, re-renders and calls the selector again. The loop never settles.

**Fix.** Select primitives or existing references:

```ts
const status = useStore(store, (s) => s.status);
const sort = useStore(store, (s) => s.sort);
```

Libraries offer helpers for selecting several fields at once. Zustand's `useShallow` compares the selected object shallowly. Redux's `useSelector` accepts an equality function. [Zustand on useShallow](https://zustand.docs.pmnd.rs/learn/guides/prevent-rerenders-with-use-shallow)

**Prevent.** Add a lint rule or a code review item for selectors that return object or array literals. Add a test that mounts each screen once. The loop fails on the first render. Any smoke test catches it.

## Failure walkthrough: the keystroke that re-rendered the page

A settings page puts all form fields and the save action in one context. Typing in any field feels sluggish on low-end laptops. The React DevTools Profiler shows every field component committing on every keystroke. Each commit is small. There are 140 of them.

**Diagnose.** The context value is `{ values, setField, save }`, created fresh in the provider on each render. Every field reads the context for `setField` and its own value. A change to one value changes the object. All 140 consumers re-render.

**Fix in order of effort.** First, stop putting form fields in shared state at all. Uncontrolled inputs with a form Action, or React Hook Form, keep per-keystroke state in the DOM. A July 2025 commenter described that trade-off. Controlled inputs give one source of truth but re-render on each keypress. React Hook Form makes the uncontrolled approach manageable. If shared state is required, split the context so the setter lives in a stable context. If each field still needs its own value from shared state, move to a store with per-field selectors. [HN on controlled versus uncontrolled inputs](https://news.ycombinator.com/item?id=44739011) · [Forms and Actions](07-forms-and-actions.md)

**Measure after.** Record the same typing session in the Profiler before and after. The goal is one field commit per keystroke. [Debugging](19-debugging.md) explains the Profiler workflow.

## Review checklist

- Is any state a copy of something computable from props or other state? Delete it and compute.
- Is any Effect's only job to set state from other state? Replace it with a computation or an event handler.
- Does every piece of state live at the lowest common owner of its readers?
- Would a user expect a copied link to reproduce this filter, sort or tab? Then it belongs in the URL.
- Is server data held in a query cache instead of a client store?
- Do contexts separate values that change often from values that rarely change, such as state from dispatch?
- Do store selectors return primitives or stable references?
- Is there exactly one global client store, with a written rule for what goes in it?
- Do reducers make illegal transitions impossible, and do they have pure unit tests?
