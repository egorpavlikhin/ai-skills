# Legacy migration

[Back to the guide](index.md)

This is the only chapter in the handbook that teaches class components and pre-hooks patterns in depth. It exists because most production React code is older than its current team. You need to read class components, legacy context, string refs, mixins, higher-order components and render props. You need to know which of them block an upgrade. You also need a way to retire them without stopping feature work.

The chapter covers six migrations. Class components move to hooks. Legacy context moves to `createContext`. String refs move to ref objects. Mixins, HOCs and render props move to custom hooks. Enzyme moves to React Testing Library. Create React App moves to Vite or a framework. Legacy Redux moves to Redux Toolkit or a server-state cache. A strangler-style plan ties them together.

For the React 19 version bump itself, see [Upgrading to React 19](25-upgrading-to-react-19.md).

## Decision tests: migrate, wrap or leave alone

Class components still work in React 19. React has not announced any plan to remove them. Some legacy patterns inside classes were removed, though. Sort each legacy area into one of three groups.

**Must migrate before React 19.** Legacy context (`contextTypes`, `childContextTypes`, `getChildContext`), string refs, `findDOMNode`, module pattern factories, `createFactory`, and Enzyme tests. These break or lose support on 19.

**Should migrate when touched.** Class components with complex lifecycles. HOC stacks. Render-prop pyramids. `UNSAFE_` lifecycle methods. Hand-written Redux. These work but slow every change near them.

**Can stay.** Small stable class components nobody edits. One error boundary class. A well-tested HOC that adds a single cross-cutting concern.

A January 2024 commenter described the "convert on touch" stance well. Their CRA app still had class components in code that had not changed in years. They planned to spend the extra few minutes converting each one when a real change came along. They noted the app made a lot of money and had no plans to adopt server components. Another commenter in February 2025 pushed back on the idea that old class components work perfectly. React deprecated `componentWillMount` and related methods. The `UNSAFE_` aliases still need work to stay compatible. [HN on converting class components on touch](https://news.ycombinator.com/item?id=39151350) · [HN on UNSAFE_ lifecycles](https://news.ycombinator.com/item?id=43094935)

Two more questions decide the order.

**Does the React Compiler matter to you?** The compiler optimizes function components and hooks. It does not optimize class components. A team that wants the compiler's memoization has a reason to convert hot paths first. See [React Compiler and memoization](20-react-compiler-and-memoization.md).

**Rewrite or strangle?** A full rewrite stops feature delivery and usually overruns. A strangler migration replaces the old system piece by piece behind stable boundaries. Choose the strangler unless the old code has no tests, no owners and no users who depend on its exact behavior.

## Reading a class component

A short primer helps engineers who learned React after 2019.

- `this.state` holds one object. `this.setState(partial)` merges the partial into it. `useState` does not merge. It replaces.
- `this.setState(updater)` takes a function of the previous state. The second argument is a callback that runs after the update commits.
- Methods passed as event handlers need binding. Class fields with arrow functions (`handleClick = () => {}`) do the binding.
- `this.props` and `this.state` always point at the latest values. A function component captures the values of the render that created a closure. Many "stale closure" bugs come from translating `this.props.x` inside a timer without thinking about this difference.
- Lifecycle methods run at fixed points: mount, update and unmount. Effects run after commit when their dependencies change. The mapping is not one to one.

## Lifecycle mapping

The table maps each class feature to its hook equivalent. Read the notes. Several rows have no exact match.

| Class feature | Function component equivalent | Notes |
|---|---|---|
| `constructor` state | `useState(initial)` or `useState(() => compute())` | Lazy initializer for expensive setup |
| Instance fields (`this.timer`) | `useRef` | Refs do not trigger renders |
| `componentDidMount` plus `componentWillUnmount` | `useEffect` with a cleanup | One Effect per concern, not one per lifecycle |
| `componentDidUpdate(prevProps)` comparisons | The Effect's dependency array | The linter checks completeness. Classes had no such check |
| `getDerivedStateFromProps` | Compute during render, or reset with `key` | Usually a sign that the state should not exist |
| `componentWillReceiveProps` | Compute during render, or `useEffectEvent` for side effects | Removed from safe use since 16.3 |
| `shouldComponentUpdate`, `PureComponent` | `memo`, or the React Compiler | Measure first |
| `getSnapshotBeforeUpdate` | `useLayoutEffect` plus a ref | No exact equivalent. Rarely needed |
| `componentDidCatch`, `getDerivedStateFromError` | Keep a class error boundary | No hook equivalent exists in 19.3 |
| `forceUpdate` | `useReducer` counter or `useSyncExternalStore` | Usually hides external mutable state |
| `setState(partial, callback)` | Do the follow-up in the event handler or an Effect | The callback pattern has no direct twin |
| `static contextType` | `use(Context)` | `use` can also run conditionally |

The `componentWillReceiveProps` row draws debate. A July 2025 commenter compared a short `componentWillReceiveProps` check for logging page visits with its hook version. The hook version needs `useEffect` plus `useEffectEvent`. They found the new form more cryptic. Our synthesis: the class version looks simpler because it hides a bug class. It runs on every parent render and must remember to compare every relevant prop. `useEffectEvent` makes the split between "what triggers this" and "what values it reads" explicit. [HN on componentWillReceiveProps versus useEffectEvent](https://news.ycombinator.com/item?id=44717852)

## Worked example: a chat room class becomes a hook

The class below subscribes to a chat room. It shows the classic shape. One concern is spread across three lifecycle methods.

```tsx
type Props = { roomId: string; api: ChatApi };
type State = { messages: string[] };

// Before: a class component that splits one concern across three lifecycle methods.
export class ChatRoomClass extends Component<Props, State> {
  state: State = { messages: [] };
  private connection: Connection | null = null;

  componentDidMount() {
    this.subscribe();
  }

  componentDidUpdate(prevProps: Props) {
    // Easy to forget: compare every prop the subscription reads.
    if (prevProps.roomId !== this.props.roomId || prevProps.api !== this.props.api) {
      this.connection?.disconnect();
      this.setState({ messages: [] });
      this.subscribe();
    }
  }

  componentWillUnmount() {
    this.connection?.disconnect();
  }

  private subscribe() {
    const { api, roomId } = this.props;
    this.connection = api.connect(roomId, (text) => {
      this.setState((s) => ({ messages: [...s.messages, text] }));
    });
  }

  render() {
    return (
      <ul aria-label={`Room ${this.props.roomId}`}>
        {this.state.messages.map((m, i) => <li key={i}>{m}</li>)}
      </ul>
    );
  }
}
```

**Step 1: pin the behavior with a characterization test.** Write the test against the class before you change anything. Assert on what the user sees and on side effects at the boundary. Do not assert on `state`.

```tsx
// The same characterization test runs against the class and the hook version.
describe.each<[string, ComponentType<ChatProps>]>([
  ['class', ChatRoomClass],
  ['hooks', ChatRoom],
])('%s chat room', (_name, Room) => {
  test('switches rooms and cleans up', () => {
    const { api, open, send } = fakeApi();
    const { rerender, unmount } = render(<Room key="a" roomId="a" api={api} />);
    send('a', 'hello');
    expect(screen.getByRole('list', { name: 'Room a' })).toHaveTextContent('hello');

    rerender(<Room key="b" roomId="b" api={api} />);
    expect([...open.keys()]).toEqual(['b']);
    expect(screen.getByRole('list', { name: 'Room b' })).toBeEmptyDOMElement();

    unmount();
    expect(open.size).toBe(0);
  });

  test('survives Strict Mode mount, unmount, mount', () => {
    const { api, open } = fakeApi();
    const { unmount } = render(
      <StrictMode>
        <Room roomId="a" api={api} />
      </StrictMode>,
    );
    expect(open.size).toBe(1);
    unmount();
    expect(open.size).toBe(0);
  });
});
```

The fake API records open connections. The Strict Mode test matters. Strict Mode mounts, unmounts and mounts again in development. A converted component that leaks a connection fails here before it fails in production.

**Step 2: convert.** One Effect owns the whole subscription. The dependency array replaces the hand-written comparison.

```tsx
// After: one Effect owns connect and disconnect for one room.
// The parent passes key={roomId}; each room gets fresh message state.
export function ChatRoom({ roomId, api }: Props) {
  const [messages, setMessages] = useState<string[]>([]);

  useEffect(() => {
    const connection = api.connect(roomId, (text) => {
      setMessages((m) => [...m, text]);
    });
    return () => connection.disconnect();
  }, [roomId, api]);

  return (
    <ul aria-label={`Room ${roomId}`}>
      {messages.map((m, i) => <li key={i}>{m}</li>)}
    </ul>
  );
}
```

The class reset `messages` inside `componentDidUpdate`. The hook version does not. Resetting state when an identity prop changes is the job of `key`. The parent renders `<ChatRoom key={roomId} ... />`. React then treats each room as a new component with fresh state. This removes a whole family of "reset state on prop change" Effects.

**Step 3: run the same test against both.** Both pass. Delete the class in the same pull request that switches the call sites. Keep the test.

Practitioners still argue about which form is clearer. An October 2025 commenter preferred the class version of a resize listener. The method names say when each piece runs. The `useEffect` version needs the reader to know what the returned function and the empty array mean. A September 2025 commenter answered the wider criticism from the other side. Dependency bugs, stale closures and misused lifecycles all existed in classes. They recalled many bugs where a lifecycle method forgot to check one changed prop. An April 2026 commenter made the same point about `componentDidUpdate` in particular. Our synthesis: classes make timing visible and dependencies invisible. Hooks do the reverse. The linter and Strict Mode can check dependencies. Nothing checks a missed comparison in `componentDidUpdate`. [HN on class lifecycles being explicit](https://news.ycombinator.com/item?id=45539497) · [HN on bugs that predate hooks](https://news.ycombinator.com/item?id=45253267) · [HN on componentDidUpdate pitfalls](https://news.ycombinator.com/item?id=47698288)

## Legacy context to createContext

Legacy context used `childContextTypes` and `getChildContext` on the provider. Consumers declared `contextTypes`. React 19 removed it. Code that still uses it fails at runtime.

```tsx
// Before: legacy context. Does not work on React 19.
class ThemeRoot extends React.Component {
  static childContextTypes = { theme: PropTypes.string };
  getChildContext() {
    return { theme: this.props.theme };
  }
  render() {
    return this.props.children;
  }
}
class Badge extends React.Component {
  static contextTypes = { theme: PropTypes.string };
  render() {
    return <span data-theme={this.context.theme}>{this.props.label}</span>;
  }
}
```

Migrate in two steps. Each step ships on its own.

```tsx
export type Theme = 'light' | 'dark';
export const ThemeContext = createContext<Theme>('light');

// The provider replaces getChildContext. In React 19 the context itself is the provider.
export function ThemeRoot({ theme, children }: { theme: Theme; children: ReactNode }) {
  return <ThemeContext value={theme}>{children}</ThemeContext>;
}

// Step 1: keep the class and swap contextTypes for static contextType.
export class LegacyBadge extends Component<{ label: string }> {
  static contextType = ThemeContext;
  declare context: React.ContextType<typeof ThemeContext>;
  render() {
    return <span data-theme={this.context}>{this.props.label}</span>;
  }
}

// Step 2: convert to a function component and read the context with use().
export function Badge({ label }: { label: string }) {
  const theme = use(ThemeContext);
  return <span data-theme={theme}>{label}</span>;
}
```

Step 1 works on React 16.6 and later. It is safe to ship before the React 19 bump. Use `<ThemeContext.Provider value>` on React 18. The bare `<ThemeContext value>` form needs React 19.

Two details trip teams. Legacy context delivered one merged object with many keys. Modern context works best with one context per concern. Split the object. Otherwise every consumer re-renders when any key changes. A class can read only one context through `contextType`. A class that read three legacy keys needs a wrapper or a conversion to a function component. Convert it.

## String refs to ref objects

String refs (`ref="search"` with `this.refs.search`) are gone in React 19. The `replace-string-ref` codemod converts most of them to callback refs. Then convert the class when you touch it.

```tsx
// Before (removed in React 19): <input ref="search" /> and this.refs.search.focus()

// Step 1: a class with a callback ref. This runs on React 19.
export class SearchBoxClass extends Component {
  private input: HTMLInputElement | null = null;
  componentDidMount() {
    this.input?.focus();
  }
  render() {
    return <input aria-label="Search" ref={(node) => { this.input = node; }} />;
  }
}

// Step 2: a function component with useRef.
export function SearchBox() {
  const input = useRef<HTMLInputElement>(null);
  useEffect(() => {
    input.current?.focus();
  }, []);
  return <input aria-label="Search" ref={input} />;
}
```

Note the braces in the callback ref. React 19 treats a returned function as a cleanup. An expression body that returns the node fails type checking.

Parents that reached into a child class instance through a ref need care. A class ref exposed every public method. A function component exposes nothing by default. Pass `ref` as a prop to the DOM node the parent needs. Use `useImperativeHandle` only when the parent truly needs a method such as `focus` or `scrollToRow`. Keep that surface small. [react.dev on useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)

## Mixins, HOCs and render props to custom hooks

React had three ways to share stateful logic before hooks. Each solved the problem in a way that caused a new one.

**Mixins** came from `createReactClass`. A mixin copied methods and lifecycle handlers into a component. Two mixins could define the same method or state key. The component then broke in ways neither mixin author could predict. The React team called mixins harmful in 2016. It moved `createReactClass` out of the core package in 2017. You will still find mixins in code that uses `create-react-class`.

```js
// Before: a mixin. Requires create-react-class.
const WindowWidthMixin = {
  getInitialState() { return { width: window.innerWidth }; },
  componentDidMount() { window.addEventListener('resize', this.onResize); },
  componentWillUnmount() { window.removeEventListener('resize', this.onResize); },
  onResize() { this.setState({ width: window.innerWidth }); },
};
```

**Higher-order components** wrapped a component and injected props. They composed better than mixins. Stacks of them hid where each prop came from. Two HOCs could inject the same prop name. Refs needed forwarding through every layer.

```tsx
// Before: a higher-order component injects a prop.
export type WidthProps = { width: number };

export function withWindowWidth<P extends WidthProps>(Wrapped: ComponentType<P>) {
  return class WithWindowWidth extends Component<Omit<P, keyof WidthProps>, WidthProps> {
    state = { width: window.innerWidth };
    private onResize = () => this.setState({ width: window.innerWidth });
    componentDidMount() {
      window.addEventListener('resize', this.onResize);
    }
    componentWillUnmount() {
      window.removeEventListener('resize', this.onResize);
    }
    render() {
      return <Wrapped {...(this.props as P)} width={this.state.width} />;
    }
  };
}
```

**Render props** passed a function as a child or a prop. They made the data flow visible. They also nested deeply when a component needed three of them.

```tsx
// Before: a render-prop component that shares toggle state.
<Toggle>
  {({ on, toggle }) => (
    <section>
      <button aria-expanded={on} onClick={toggle}>{title}</button>
      {on && children}
    </section>
  )}
</Toggle>
```

**Custom hooks** replace all three. The component calls the hook and names the result. No extra layer appears in the tree.

```tsx
// After: a custom hook for an external value.
function subscribe(onChange: () => void) {
  window.addEventListener('resize', onChange);
  return () => window.removeEventListener('resize', onChange);
}

export function useWindowWidth() {
  return useSyncExternalStore(subscribe, () => window.innerWidth, () => 1024);
}

export function LayoutLabel() {
  const width = useWindowWidth();
  return <p>{width < 640 ? 'Compact layout' : 'Wide layout'}</p>;
}

// After: a custom hook for local state.
export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  return { on, toggle: () => setOn((v) => !v) };
}
```

The window width hook uses `useSyncExternalStore`. The HOC copied the browser value into state. That copy can tear during concurrent rendering. The store hook reads the value directly. It also takes a server snapshot. See [Effects and escape hatches](03-effects-and-escape-hatches.md).

A September 2025 commenter gave the short version of why hooks exist. A custom hook that uses `useState` and `useEffect` is composition. Render props and mixins were not. A February 2025 commenter listed further reasons. Static tools can see which variables a function uses more easily than which instance properties a class uses. Functions also minify better. Logic no longer has to live in one big `componentDidUpdate`. A June 2026 commenter called hooks a kludge. They still judged hooks less cumbersome than HOCs for cross-cutting code. [HN on hooks as composition](https://news.ycombinator.com/item?id=45279619) · [HN on why function components won](https://news.ycombinator.com/item?id=42953730) · [HN on HOCs versus hooks](https://news.ycombinator.com/item?id=48372818)

Not everything about the old patterns was bad. A July 2025 commenter missed the split between "dumb" presentational components and connected containers from the Redux era. Those views had no logic and were easy to test. They saw echoes of the mixin days in how some teams overuse hooks. Our synthesis: keep that split when you convert. Put data access in a custom hook at the top of a screen. Pass plain props to presentational children. Hooks do not force logic into every component. [HN on presentational components](https://news.ycombinator.com/item?id=44723586)

Keep a HOC when it wraps a component without injecting props. `memo` is a HOC. So is a route guard that renders a redirect. Those have no prop collisions and no hidden data.

## Error boundaries: the class you keep

React 19.3 still has no hook for catching render errors. Error boundaries need `getDerivedStateFromError` or `componentDidCatch`. Both are class methods. A March 2025 commenter noted this as a reason classes will not disappear soon. [HN on error boundaries needing classes](https://news.ycombinator.com/item?id=43423862)

Keep one small class, or use the `react-error-boundary` package. Everything else can be a function.

```tsx
type Props = {
  fallback: ReactNode;
  onError?: (error: unknown, info: ErrorInfo) => void;
  children: ReactNode;
};
type State = { failed: boolean };

// Error boundaries still need a class in React 19.
export class ErrorBoundary extends Component<Props, State> {
  state: State = { failed: false };

  static getDerivedStateFromError(): State {
    return { failed: true };
  }

  componentDidCatch(error: unknown, info: ErrorInfo) {
    this.props.onError?.(error, info);
  }

  render() {
    return this.state.failed ? this.props.fallback : this.props.children;
  }
}
```

A lint rule that forbids `extends Component` should allow this one file.

## Enzyme to React Testing Library

Enzyme tested components from the inside. It read `state()`, called instance methods, and found nodes by component name. Shallow rendering stubbed out children. Those tests break whenever the implementation changes, even if the behavior does not. They also break when React changes internals. Enzyme never officially supported React 17 or later.

```js
// Before: Enzyme. Does not run on React 19.
it('shows an error for a bad email', () => {
  const wrapper = shallow(<LoginForm onLogin={jest.fn()} />);
  wrapper.find('input').simulate('change', { target: { value: 'nope' } });
  wrapper.find('form').simulate('submit', { preventDefault() {} });
  expect(wrapper.state('error')).toBe('Enter a valid email');
});
```

```tsx
// After: React Testing Library. Tests what the user sees and does.
test('shows a validation error and does not log in', async () => {
  const onLogin = vi.fn();
  render(<LoginForm onLogin={onLogin} />);
  await userEvent.type(screen.getByLabelText('Email'), 'not-an-email');
  await userEvent.click(screen.getByRole('button', { name: 'Sign in' }));
  expect(screen.getByRole('alert')).toHaveTextContent('Enter a valid email');
  expect(onLogin).not.toHaveBeenCalled();
});
```

The new test survives a conversion of `LoginForm` from class to function. The old one does not. That property makes the test migration a prerequisite for the class migration. Convert the tests first. Then convert the components under their protection.

Some Enzyme tests have no RTL equivalent. A September 2024 commenter migrating more than 150 test files used an LLM with a tuned system prompt. Some tests could not exist in RTL because the two libraries test different things. Those needed human decisions. A June 2024 commenter who converted several hundred tests by hand said it helped that they never used shallow rendering. Our synthesis: delete tests that only assert on internal state when a behavior test covers the same case. Rewrite the rest. Treat each deleted test as a review item. [HN on LLM-assisted Enzyme conversion](https://news.ycombinator.com/item?id=41514936) · [HN on a manual Enzyme migration](https://news.ycombinator.com/item?id=40727670)

Large companies have published results. An April 2025 commenter quoted Airbnb's report of moving about 3,500 test files from Enzyme to RTL in six weeks with LLMs and automation, against an estimate of 1.5 years by hand. In August 2026 Asana reported finishing its Enzyme migration in two weeks with an AI agent. A commenter quoted the post. Asana had started in 2022 and expected roughly five more years at its old pace. They read the delay as a familiar pattern. The work mattered to engineering but never became critical to the business. [HN on Airbnb's Enzyme migration](https://news.ycombinator.com/item?id=43744521) · [HN on Asana's Enzyme migration](https://news.ycombinator.com/item?id=49373102)

The lesson is about scheduling as much as tooling. A migration that runs as background work rarely finishes. Agents can now do the mechanical part fast. Human review, a passing suite, and a clear owner still decide whether the result can be trusted. The [Testing Library migration guide](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme) maps the common Enzyme calls. See [Testing](18-testing.md) for what to test at each level.

## Create React App to Vite or a framework

The React team deprecated Create React App on February 14, 2025. It recommends a framework for new apps. It documents Vite, Parcel and Rsbuild for teams that want a build tool instead. [react.dev on sunsetting CRA](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)

**Decision test.** Choose Vite when the app is a client-rendered SPA behind a login, its routing works, and nobody asks for server rendering. Choose a framework when the app needs server rendering, route-level data loading, or a structured router. Do not combine the build move with a framework adoption. Move to Vite first. Adopt a framework later if you need one. [Choosing an architecture](11-choosing-an-architecture.md) has the longer comparison.

A February 2025 commenter argued Vite is the direct replacement for CRA and that most projects do not need server rendering. Another team in the same thread maintained several CRA apps embedded inside ASP.NET Web Forms pages. Security alerts in old CRA dependencies pushed them to Vite. It worked well. [HN on Vite as the CRA replacement](https://news.ycombinator.com/item?id=43057051) · [HN on CRA apps inside Web Forms](https://news.ycombinator.com/item?id=43056886)

**What changes in the move.**

- `public/index.html` moves to the project root. Its script tag points at your entry module. `%PUBLIC_URL%` becomes a plain absolute path.
- `process.env.REACT_APP_X` becomes `import.meta.env.VITE_X`. Vite only exposes variables with an allowed prefix.
- Jest moves to Vitest, or keeps running with its own Babel config. Vitest reuses the Vite config.
- `setupProxy.js` becomes `server.proxy` in the Vite config.
- SVG imports as components need a plugin such as `vite-plugin-svgr`.
- Packages that only ship CommonJS can fail in the dev server but work in the build. Test both.

An October 2024 commenter listed more differences. The ESLint error overlay disappears unless you add a checker plugin. Typed env vars live in `vite-env.d.ts`. The dev server loads each module as a separate request. [HN on CRA to Vite differences](https://news.ycombinator.com/item?id=41867924)

**Make the first Vite build behave like CRA.** Keep the port, the output folder and the old env prefix. Remove each compatibility setting later in its own change.

```ts
// CRA to Vite. Keep CRA's port and output folder at first.
// Remove each compatibility setting later in its own change.
export default defineConfig({
  plugins: [react()],
  server: { port: 3000 },
  build: { outDir: 'build' },
  // Expose old REACT_APP_ variables during the transition. Rename to VITE_ later.
  envPrefix: ['VITE_', 'REACT_APP_'],
});
```

```ts
// In an app this block lives in src/vite-env.d.ts.
declare global {
  interface ImportMetaEnv {
    readonly VITE_API_URL?: string;
    readonly REACT_APP_API_URL?: string;
  }
}
type ApiEnv = Pick<ImportMetaEnv, 'VITE_API_URL' | 'REACT_APP_API_URL'>;

// One accessor keeps call sites stable while variables are renamed.
export function apiUrl(env: ApiEnv = import.meta.env): string {
  const url = env.VITE_API_URL ?? env.REACT_APP_API_URL;
  if (!url) throw new Error('VITE_API_URL is not set');
  return url;
}
```

Remember that every `VITE_` variable ends up in the client bundle. Never put secrets there. See [Build and delivery](23-build-and-delivery.md).

A risk-averse team in a regulated industry described a strangler version of this move in October 2024. They first configured Vite to behave as close to CRA as possible. Development ran on Vite while production still built with CRA. They then removed the compatibility settings one at a time. They reported minimal code changes. The payoff is large. A March 2026 commenter said a pre-hooks app that took about two minutes to build with `react-scripts` now builds in about a second on Vite 8. [HN on a staged CRA to Vite move](https://news.ycombinator.com/item?id=41867698) · [HN on Vite 8 build times](https://news.ycombinator.com/item?id=47361897)

## Legacy Redux to Redux Toolkit or a server-state cache

Legacy Redux code has a recognizable shape. String constants, action creators, switch reducers with spread copies, `connect` with `mapStateToProps`, and thunks or sagas that fetch data and store `loading`, `error` and `data` flags.

Split the state before you migrate it. Ask of each slice: is this a copy of server data, or is it state the client owns? Server data belongs in a server-state cache such as TanStack Query or RTK Query. Client state such as a draft, a selection or a wizard step can stay in Redux, move to a smaller store, or move into components. [State design](05-state-design.md) and [Data fetching and server state](06-data-fetching-and-server-state.md) cover the choice.

**Client state: move to Redux Toolkit.** `createSlice` generates actions and uses Immer for immutable updates. Keep the old action type strings. Old dispatch sites, middleware and tests keep working during the move.

```ts
// Before: hand-written constants and a switch reducer.
export function legacyTodosReducer(state = initial, action: LegacyAction): TodosState {
  switch (action.type) {
    case ADD_TODO:
      return { ...state, items: [...state.items, action.payload] };
    case TOGGLE_TODO:
      return {
        ...state,
        items: state.items.map((t) => (t.id === action.payload ? { ...t, done: !t.done } : t)),
      };
    default:
      return state;
  }
}

// After: createSlice. The action type strings stay the same.
const todosSlice = createSlice({
  name: 'todos',
  initialState: { items: [], filter: 'all' } as TodosState,
  reducers: {
    add(state, action: PayloadAction<Todo>) {
      state.items.push(action.payload);
    },
    toggle(state, action: PayloadAction<string>) {
      const todo = state.items.find((t) => t.id === action.payload);
      if (todo) todo.done = !todo.done;
    },
  },
});
```

```ts
test('legacy and slice reducers agree on the same action log', () => {
  const log = [add(todo), toggle('1'), toggle('1'), toggle('1')];
  const initial: TodosState = { items: [], filter: 'all' };
  const legacy = log.reduce<TodosState>((s, a) => legacyTodosReducer(s, a as never), initial);
  const modern = log.reduce<TodosState>(todosReducer, initial);
  expect(modern).toEqual(legacy);
});
```

The equivalence test replays one action log through both reducers. Record a real action log from a staging session with the Redux DevTools. Replay it in the test. That gives far better coverage than hand-picked cases. Replace `connect` with `useSelector` and `useDispatch` when you touch each component. The [Redux migration guide](https://redux-toolkit.js.org/usage/migrating-to-modern-redux) covers store setup and typing.

**Server state: move to a cache.** Replace the fetch thunk, the three flags and the `connect` call with a query.

```tsx
// Before: componentDidMount dispatches fetchOrders(), a thunk stores
// { loading, error, data } in Redux, and the component reads it with connect().
// After: the server-state cache owns loading, errors, caching and refetching.
export function Orders({ customerId, fetchOrders }: Props) {
  const { data, error, isPending } = useQuery({
    queryKey: ['orders', customerId],
    queryFn: () => fetchOrders(customerId),
  });

  if (isPending) return <p>Loading orders</p>;
  if (error) return <p role="alert">Could not load orders</p>;
  return (
    <ul aria-label="Orders">
      {data.map((o) => <li key={o.id}>{o.id}: {o.total}</li>)}
    </ul>
  );
}
```

The hard part is not the new code. It is untangling the old chains. A February 2026 commenter could not get a frontier model to replace `useEffect`-triggered Redux dispatches with React Query calls. They already had a good wrapper with many examples. The tangle of Effects was too much. Our synthesis: map the chain by hand first. Write down which Effect dispatches which thunk and which component reads which flag. Then replace one query at a time. [HN on untangling Effect-driven Redux dispatches](https://news.ycombinator.com/item?id=46908356)

Teams already on Redux have a middle path. An October 2023 commenter moved a large app from React Query to RTK Query. Dozens of endpoints had spread definitions and invalidation rules across many files. RTK Query put endpoint definitions, cache invalidation and types in one place. It also kept the Redux DevTools. [HN on RTK Query for many endpoints](https://news.ycombinator.com/item?id=37941364)

## A strangler-style migration plan

The plan below combines the migrations. It assumes a large app with mixed class and function components, Enzyme tests, a CRA build and legacy Redux. It assumes feature work continues throughout.

**Rule 1: freeze the old patterns.** Add lint rules that forbid new class components, new HOCs that inject props, new `connect` calls, new Enzyme imports, and new `process.env.REACT_APP_` reads. Allow existing violations through a baseline file. The baseline may only shrink.

**Rule 2: tests before code.** No component converts until a behavior test covers it. The Enzyme migration therefore leads.

**Rule 3: convert on touch, plus a budget.** Any pull request that changes a legacy component converts it if the change is larger than a one-line fix. Reserve a fixed share of each sprint for conversions that no feature will touch. Without that budget the long tail never ends.

**Rule 4: one boundary at a time.** Pick boundaries that let you delete something. A route, a feature folder, or a Redux slice. Finish a boundary before you start the next one.

**Rule 5: delete the old dependency.** A migration is done when the old package leaves `package.json`. Until then you pay for both.

**Phases.**

1. **Build.** Move CRA to Vite in CRA-compatible mode. Ship. Remove compatibility settings one by one.
2. **Tests.** Move Enzyme to RTL by feature folder. Remove Enzyme.
3. **Blockers for React 19.** Convert legacy context, string refs and `findDOMNode`. Upgrade to React 19 using [Upgrading to React 19](25-upgrading-to-react-19.md).
4. **Data.** Move server data from Redux thunks to a query cache, one endpoint at a time. Shrink the store as each slice empties.
5. **Components.** Convert classes and HOC stacks under test, by route. Keep one error boundary class.
6. **Cleanup.** Remove `react-redux` if the store is gone. Remove `create-react-class`, `prop-types` and HOC utilities.

**Track progress with counts.** Use the same searches each week. Classes remaining. Enzyme files remaining. `connect` calls remaining. Thunks that fetch. Put the numbers on a dashboard the team sees.

The warning signs come from practitioners. A September 2022 commenter warned that piecemeal rewrites can leave three or four incompatible versions of jQuery if no old dependency ever dies. A March 2025 commenter described a codebase with six frontend migrations in flight at once. It went from ExtJS to jQuery, to class components, to MobX components, to function components with context, to React Router v6, and then to Remix. None had finished. They had to know about six frontend technologies at once. [HN on strangler rewrites that never finish](https://news.ycombinator.com/item?id=32890115) · [HN on six unfinished frontend migrations](https://news.ycombinator.com/item?id=43429553)

Our synthesis: limit work in progress. Run at most two migrations at a time. Finish one before starting another.

Assistants change the cost of the mechanical work. A February 2025 commenter took over a React, TypeScript and MobX app from 2019. With ChatGPT's help they moved it to Vite, updated dependencies and converted the remaining class components to hooks in very little time. The class-to-hooks step and the CRA-to-Vite step are now cheap enough to finish. The planning, the tests and the review are not. [HN on modernizing a 2019 React app](https://news.ycombinator.com/item?id=42948592)

## Failure walkthrough: a converted form that loses data

**Symptom.** After converting `AddressForm` from a class to a function, QA reports two bugs. Typing in "City" clears "Street". Switching to another saved address keeps showing the old city.

**Bug 1: merge versus replace.** The class kept every field in `this.state` and called `this.setState({ [name]: value })`. Class `setState` merges. The conversion kept one `useState` object and called `setForm({ [name]: value })`. `useState` replaces. Every keystroke threw away the other fields.

**Fix.** Spread the previous state in an updater, `setForm((f) => ({ ...f, [name]: value }))`. Better still, use `useReducer` for a form with many fields, or let the form's own inputs hold their values with `defaultValue` and read them on submit. [Forms and Actions](07-forms-and-actions.md) covers the uncontrolled approach.

**Bug 2: the missing update path.** The class used `getDerivedStateFromProps` to copy `props.address` into state when the address ID changed. The conversion moved the copy into `useState(props.address)`. An initializer runs only on mount. Switching addresses rendered the same component with new props and old state.

**Fix.** Do not port `getDerivedStateFromProps` into an Effect that copies props into state. Give the form a `key`. `<AddressForm key={address.id} address={address} />` remounts the form for each address. The state then initializes from the right props.

**Why tests missed it.** The old Enzyme tests set state directly with `wrapper.setState`. They never typed into two fields in a row. They never changed the address prop. A characterization test written against the class would have caught both. Write one that types into two fields and then switches the address. Run it against both versions.

**Lesson.** Most conversion bugs come from semantics that differ between classes and hooks. Merging, closure capture, and the missing "on prop change" hook are the usual three. The lifecycle table above flags each one.

## Review checklist

- [ ] Each legacy area is sorted into "must migrate", "migrate on touch" or "can stay".
- [ ] Lint rules block new class components, prop-injecting HOCs, Enzyme imports and `connect` calls. A shrinking baseline tracks the old ones.
- [ ] Every converted component had a behavior test that passed against the old version first.
- [ ] Converted Effects pass under Strict Mode. Subscriptions clean up.
- [ ] State that reset on prop change uses `key`, not an Effect that copies props.
- [ ] Converted object state uses updaters or `useReducer`. Nothing relies on `setState` merging.
- [ ] Legacy context is gone. Each concern has its own `createContext`.
- [ ] No string refs remain. Imperative handles expose only the methods parents need.
- [ ] One error boundary class remains. It is allowed by the lint rule.
- [ ] No test imports Enzyme. Deleted tests were reviewed against behavior coverage.
- [ ] The build runs on Vite or a framework. No `react-scripts`. No secrets in `VITE_` variables.
- [ ] Server data lives in a query cache. Redux holds only client state, written with Redux Toolkit.
- [ ] Each finished migration removed its old package from `package.json`.
- [ ] No more than two migrations are in progress at once. Each has an owner and a weekly count.
