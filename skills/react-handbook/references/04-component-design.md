# Component design: composition, context, hooks and headless parts

[Back to the guide](index.md)

A component is an API. Its props are the parameters, its children are a slot, and its behavior is the contract other people build on. Most React codebases do not fail because of one bad algorithm. They fail because component contracts grow by accretion until nobody can change one without breaking three screens. This chapter covers the tools React gives you to keep those contracts small: composition with `children` and element props, context rendered as `<Context value>`, custom hooks, headless and compound components, and `<Activity>` for keeping hidden UI alive.

State placement gets its own chapter in [State design](05-state-design.md). Rendering identity and keys are covered in [The rendering model](02-rendering-model.md). This chapter focuses on the shape of the components themselves.

## Props, children and slots

Props come in three useful kinds. Data props carry values the component renders or computes from, such as `order` or `status`. Callback props report events upward, such as `onRefund`. Element props accept rendered UI from the caller, such as `children`, `aside` or `actions`. The third kind is what makes React composition work. A parent that accepts a `ReactNode` does not need to know what the caller will put there.

Element props also solve most prop drilling. Suppose a page loads the current user and a deeply nested avatar needs it. Threading `user` through four layouts that never read it creates coupling. If the page instead renders `<Layout sidebar={<UserMenu user={user} />}>`, the layouts receive finished elements and stay ignorant of users. The data travels one hop. A September 2025 commenter described the failure mode when teams skip this step: prop drilling becomes tedious, a state library arrives, then memoization spreads to keep re-renders down. Another commenter in the same thread said context ended their prop drilling problems and that they never needed a state library. A November 2026 commenter took the opposite view. They preferred explicit prop drilling over context because context behaves like a global variable. These positions are less opposed than they look. Explicit props are the right default. Element props remove most of the pain. Context is for values that are truly ambient to a subtree. [HN on prop drilling leading to state libraries](https://news.ycombinator.com/item?id=45255166) · [HN on context ending prop drilling](https://news.ycombinator.com/item?id=45258040) · [HN on prop drilling over context](https://news.ycombinator.com/item?id=50332889)

The React docs teach the same move under "passing JSX as children" and in the context guide's advice to try passing children before reaching for context. [react.dev on passing data deeply with context](https://react.dev/learn/passing-data-deeply-with-context) · [react.dev on passing props](https://react.dev/learn/passing-props-to-a-component)

An October 2025 commenter who had used Backbone, Angular 1 and Ember before React named composition as the reason React won. Nesting one Backbone view in another required managing DOM lifecycles by hand. Nesting React components is a function call. That advantage is easy to waste. A component that accepts eighteen configuration props has stopped composing. [HN on composition versus Backbone](https://news.ycombinator.com/item?id=45704636)

## Worked redesign: the over-propped order card

The following component started as a small card on an orders page. Each new screen added a flag. After a year it looked like this:

```tsx
type OrderCardBeforeProps = {
  title: string;
  subtitle?: string;
  showStatus?: boolean;
  status?: 'open' | 'shipped' | 'cancelled';
  showCustomer?: boolean;
  customerName?: string;
  customerAvatarUrl?: string;
  showActions?: boolean;
  primaryActionLabel?: string;
  onPrimaryAction?: () => void;
  secondaryActionLabel?: string;
  onSecondaryAction?: () => void;
  isCompact?: boolean;
  footerNote?: string;
};

export function OrderCardBefore(props: OrderCardBeforeProps) {
  return (
    <article className={props.isCompact ? 'card card--compact' : 'card'}>
      <header>
        <h3>{props.title}</h3>
        {props.subtitle && !props.isCompact && <p>{props.subtitle}</p>}
        {props.showStatus && props.status && <span className={`badge badge--${props.status}`}>{props.status}</span>}
      </header>
      {props.showCustomer && (
        <div className="customer">
          {props.customerAvatarUrl && <img src={props.customerAvatarUrl} alt="" />}
          {props.customerName}
        </div>
      )}
      {props.showActions && (
        <footer>
          {props.primaryActionLabel && <button onClick={props.onPrimaryAction}>{props.primaryActionLabel}</button>}
          {props.secondaryActionLabel && <button onClick={props.onSecondaryAction}>{props.secondaryActionLabel}</button>}
          {props.footerNote && <small>{props.footerNote}</small>}
        </footer>
      )}
    </article>
  );
}
```

Read the type before the body. It shows four symptoms that recur in review.

1. **Paired props.** `showStatus` and `status` travel together. So do `primaryActionLabel` and `onPrimaryAction`. The type allows `showStatus` without `status`, which renders nothing and fails silently.
2. **Booleans that select layout.** `isCompact` changes which other props matter. `subtitle` is ignored in compact mode. The type cannot say that.
3. **Fixed slot counts.** The card supports exactly two buttons. The third screen that needs a link instead of a button will add `primaryActionHref`.
4. **Flattened domain data.** `customerName` and `customerAvatarUrl` are fields of an order's customer. The card forces every caller to unpack them.

The redesign separates layout from content. The shell owns structure and spacing. Small leaf components own one piece of meaning each. A domain component assembles the common case.

```tsx
type Status = 'open' | 'shipped' | 'cancelled';

export function Card({ compact = false, children }: { compact?: boolean; children: ReactNode }) {
  return <article className={compact ? 'card card--compact' : 'card'}>{children}</article>;
}

export function CardHeader({ title, aside }: { title: ReactNode; aside?: ReactNode }) {
  return (
    <header className="card__header">
      <h3>{title}</h3>
      {aside}
    </header>
  );
}

export function CardFooter({ children }: { children: ReactNode }) {
  return <footer className="card__footer">{children}</footer>;
}

export function StatusBadge({ status }: { status: Status }) {
  return <span className={`badge badge--${status}`}>{status}</span>;
}

export function CustomerLine({ name, avatarUrl }: { name: string; avatarUrl?: string }) {
  return (
    <div className="customer">
      {avatarUrl && <img src={avatarUrl} alt="" />}
      {name}
    </div>
  );
}

export type Order = { id: string; number: string; status: Status; customer: { name: string; avatarUrl?: string } };

export function OrderCard({ order, actions }: { order: Order; actions?: ReactNode }) {
  return (
    <Card>
      <CardHeader title={`Order ${order.number}`} aside={<StatusBadge status={order.status} />} />
      <CustomerLine name={order.customer.name} avatarUrl={order.customer.avatarUrl} />
      {actions && <CardFooter>{actions}</CardFooter>}
    </Card>
  );
}
```

The common screen now passes two props: `<OrderCard order={order} actions={<button onClick={refund}>Refund</button>} />`. The unusual screen that wants a compact card with a note and no customer composes the parts directly:

```tsx
<Card compact>
  <CardHeader title="Order 1042" aside={<StatusBadge status="open" />} />
  <CardFooter>
    <small>Awaiting stock</small>
  </CardFooter>
</Card>
```

No flag was added for that screen. The type of every part is honest. `StatusBadge` cannot exist without a status. The footer accepts any number of actions of any kind. The tested copy of this example checks that the common case renders its heading and fires its action, and that the composed case renders no button.

Do the migration in small steps. Extract the leaf components first and use them inside the old component. Ship that. Then add `OrderCard` with the new contract and migrate callers one screen at a time. Delete `OrderCardBefore` when the last caller moves. Each step is a pure refactor that a reviewer can check by eye. A codemod is rarely worth it for fewer than about thirty call sites.

The handbook's recommendation: treat a third boolean prop on a component as a design review trigger. Ask whether the booleans select between layouts. If so, export the parts. Ask whether pairs of props travel together. If so, replace them with one element prop or one object.

## Decision tests: prop, element, context or hook

Use these questions in order when a new need arrives.

- **Does the component compute something from the value?** Pass it as a data prop.
- **Does the component only place the value somewhere?** Pass a rendered element. The component should not know what it is.
- **Do many components at different depths need the same value, and does it change rarely?** Theme, locale, the current user and a design system's density setting qualify. Use context.
- **Do several components need the same behavior but different markup?** Extract a custom hook. The hook owns state and handlers. Each component owns its markup.
- **Do several parts of one widget need shared state?** Tabs, menus, accordions and comboboxes qualify. Build a compound component whose parts share context.
- **Does the caller need full control over markup and styling while you guarantee accessibility?** Use or build a headless component.
- **Does hidden UI need to keep its state?** Use `<Activity>` or lift the state. See the section below for which one.

## Context: dependency injection for a subtree

Since React 19 you render the context object itself as the provider. `<ThemeContext value="dark">` replaces `<ThemeContext.Provider value="dark">`. The React 19 release post says new code can use `<Context>` and that `<Context.Provider>` will be deprecated in a future version. React 19.3 also lets Server Components render a context imported from a `'use client'` module directly, without a wrapper component whose only job was to pass a prop through. [react.dev on React 19](https://react.dev/blog/2024/12/05/react-19) · [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3) · [react.dev on createContext](https://react.dev/reference/react/createContext)

Context is best understood as dependency injection scoped to a subtree. A provider makes a value available. Any descendant can read it with `useContext` or with `use`, which can also run inside a condition. Every consumer re-renders when the provided value changes by `Object.is`. That last rule drives the performance guidance in [State design](05-state-design.md). The short version: keep context values stable and split values that change at different rates.

Give every context a hook that refuses to run outside its provider. A `null` default plus a throwing hook turns a silent bug into a clear error at the exact call site:

```tsx
const TabsContext = createContext<TabsContextValue | null>(null);

function useTabsContext(component: string): TabsContextValue {
  const ctx = use(TabsContext);
  if (ctx === null) {
    throw new Error(`<${component}> must be rendered inside <Tabs>.`);
  }
  return ctx;
}
```

A January 2026 commenter raised a real friction point. When a provider's initial value depends on other hooks, you need a wrapper component to call those hooks first. They compared this unfavorably with Vue's Pinia, where a store definition can call other composables directly. The wrapper is the React idiom. Write one provider component per context that calls the hooks it needs and renders `<Context value>`. Keep that provider small. If the provider grows a reducer, effects and derived values, it has become a store. Read [State design](05-state-design.md) before going further. [HN on context initialization friction](https://news.ycombinator.com/item?id=46683809)

Context is the wrong tool for values that change on every keystroke or animation frame. It is also the wrong tool for passing data one or two levels down. Explicit props are easier to trace and to test.

## Custom hooks are the unit of reuse

A custom hook shares logic. It does not share state. Each component that calls `useDisclosure()` gets its own `open` value. If two components must see the same value, the state belongs in a common parent, a context or a store. This distinction trips up new React developers more often than any other hook rule. [react.dev on reusing logic with custom hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)

A July 2025 commenter described the most common shape of a hard React component: twenty `useState` calls followed by twenty `useEffect` calls. Their rule was strict. Built-in hooks never appear directly in component bodies. Every concern gets a named custom hook such as `useMobileView` or `useInteractionLogging`. The component then reads like a list of capabilities followed by markup. A September 2025 reply in another thread made the historical point. Hooks exist because they compose and render props and mixins did not. [HN on wrapping hooks in custom hooks](https://news.ycombinator.com/item?id=44722491) · [HN on hooks as composition](https://news.ycombinator.com/item?id=45279619)

Not everyone agrees the composition is clean. A commenter in the same September 2025 thread argued that composition with hooks breaks down in non-toy codebases because of lifecycles. A November 2026 commenter compared hooks to colored async functions. A hook can only be called from a component or another hook, and only unconditionally. Their example was a text-to-speech player that could not be loaded conditionally. Both observations are accurate. The practical response is to keep hooks narrow. A hook that wraps one external system or one piece of state machine is easy to reason about. A hook that coordinates five effects has the same problems as the component it came from. When something must load conditionally, put the condition in which component renders. Hooks then run unconditionally inside that component. [HN on hooks and lifecycles](https://news.ycombinator.com/item?id=45262852) · [HN on hooks as colored functions](https://news.ycombinator.com/item?id=50538943)

Use these tests before extracting a hook.

- If the code calls no hooks, write a plain function. `formatPrice` is not `useFormatPrice`.
- If the code subscribes to something outside React, the hook should wrap `useSyncExternalStore` or an Effect with cleanup. [Effects and escape hatches](03-effects-and-escape-hatches.md) covers both.
- If the hook returns more than about five things, it is probably two hooks.
- Name the hook for what it provides, not how it works. `useOrderFilters` ages better than `useOrderFiltersReducer`.

The React Compiler and its ESLint rules check the Rules of Hooks and purity. They flag hooks that break them instead of silently miscompiling. [React Compiler and memoization](20-react-compiler-and-memoization.md) explains the lint setup.

## Headless components

A headless component provides behavior, state and accessibility wiring without markup or styles. The caller renders everything visible. Prop getters are the usual interface. The hook returns functions that produce the props each element needs:

```ts
export function useDisclosure({ defaultOpen = false }: { defaultOpen?: boolean } = {}) {
  const [open, setOpen] = useState(defaultOpen);
  const panelId = useId();

  return {
    open,
    setOpen,
    getButtonProps: () => ({
      type: 'button' as const,
      'aria-expanded': open,
      'aria-controls': panelId,
      onClick: () => setOpen((o) => !o),
    }),
    getPanelProps: () => ({ id: panelId, hidden: !open }),
  };
}

export function FaqItem({ question, children }: { question: string; children: ReactNode }) {
  const { getButtonProps, getPanelProps } = useDisclosure();
  return (
    <div className="faq">
      <h3>
        <button {...getButtonProps()} className="faq__question">{question}</button>
      </h3>
      <div {...getPanelProps()} className="faq__answer">{children}</div>
    </div>
  );
}
```

The test for this example checks `aria-expanded` before and after a click and checks that the panel becomes visible. That test is the point of headless design. The behavior and its accessibility contract are tested once. Every visual variant inherits them.

Render props did not disappear with hooks. A July 2025 commenter pointed to TanStack Form and React Aria, both of which still use render props where the caller needs per-render access to internal state. Prefer a hook when the caller renders one thing. Prefer a render prop or a compound component when the library must control where the caller's markup goes. [HN on render props in 2025](https://news.ycombinator.com/item?id=44566957)

Build accessible primitives yourself only when no library fits. The hard parts are focus management, keyboard support and screen reader announcements. A July 2025 commenter reviewing a headless modal manager listed what it missed. The trigger needs `aria-haspopup`. Focus must return to the trigger on close. Escape must close the dialog without conflicting with nested popovers that also listen for Escape. They noted that Radix requires a trigger component for exactly this reason. [HN on accessible modal requirements](https://news.ycombinator.com/item?id=44466578)

Library choice matters and opinions shift. A January 2026 thread criticized the shadcn/ui radio button as overcomplicated. One defender replied that the complexity buys accessibility in a codebase already committed to React. Another commenter preferred React Aria's radio group because it renders a real `input`. A February 2026 commenter recommended Base UI or React Aria over Radix. In July 2026 shadcn/ui switched its default primitives to Base UI. One commenter in that thread pointed out that Zag provides framework-agnostic primitives for teams outside React. An April 2025 commenter counted headless UI libraries among the React ecosystem's liabilities in fast-moving projects because of churn. [HN defending Radix for accessibility](https://news.ycombinator.com/item?id=46689959) · [HN preferring React Aria](https://news.ycombinator.com/item?id=46690569) · [HN recommending Base UI or React Aria](https://news.ycombinator.com/item?id=46956364) · [HN on the shadcn/ui switch to Base UI](https://news.ycombinator.com/item?id=48793008) · [HN on headless libraries as a liability](https://news.ycombinator.com/item?id=43829690)

Our synthesis: pick one primitives library for the whole app. Wrap each primitive once in your design system's component. Application code imports only your wrappers. A later switch from one library to another then touches the wrapper layer instead of every screen. [Styling](15-styling.md) and [Accessibility](16-accessibility.md) go deeper. [React Aria](https://react-spectrum.adobe.com/react-aria/) · [Base UI](https://base-ui.com/) · [Radix Primitives](https://www.radix-ui.com/primitives) · [TanStack Table](https://tanstack.com/table/latest)

## Compound components

A compound component is a set of parts that share hidden state through context. The caller arranges the parts. The parts coordinate among themselves. Tabs are the standard example:

```tsx
<Tabs defaultValue="draft">
  <TabList label="Message">
    <Tab value="draft">Draft</Tab>
    <Tab value="preview">Preview</Tab>
    <Tab value="history">History</Tab>
  </TabList>
  <TabPanel value="draft">
    <label>Body <textarea /></label>
  </TabPanel>
  <TabPanel value="preview">Preview text</TabPanel>
  <TabPanel value="history">No history</TabPanel>
</Tabs>
```

The root holds the selected value and supports both modes. It is uncontrolled with `defaultValue`. It is controlled when the caller passes `value` and `onValueChange`. `useId` gives stable ids that link each tab to its panel through `aria-controls` and `aria-labelledby`:

```tsx
export function Tabs({ defaultValue, value, onValueChange, children }: TabsProps) {
  const [uncontrolled, setUncontrolled] = useState(defaultValue);
  const selected = value ?? uncontrolled;
  const baseId = useId();

  function select(next: string) {
    if (value === undefined) setUncontrolled(next);
    onValueChange?.(next);
  }

  return (
    <TabsContext value={{ selected, select, idFor: (part, v) => `${baseId}-${part}-${v}` }}>
      {children}
    </TabsContext>
  );
}

export function Tab({ value, children }: { value: string; children: ReactNode }) {
  const { selected, select, idFor } = useTabsContext('Tab');
  const isSelected = selected === value;
  return (
    <button
      type="button"
      role="tab"
      id={idFor('tab', value)}
      aria-selected={isSelected}
      aria-controls={idFor('panel', value)}
      tabIndex={isSelected ? 0 : -1}
      data-value={value}
      onClick={() => select(value)}
    >
      {children}
    </button>
  );
}
```

The tab list handles arrow keys, Home and End. It moves focus and selection together, which the WAI-ARIA pattern calls automatic activation. The tested copy checks that Left wraps from the first tab to the last and that Home returns to the first.

Two older techniques deserve a warning. `Children.map` with `cloneElement` lets a parent inject props into its direct children. It breaks as soon as a caller wraps a child in a fragment or another component. The React docs file `cloneElement` under legacy APIs and warn that it leads to fragile code. The same page suggests alternatives. Context reaches the parts at any depth. Prefer it. [react.dev on cloneElement](https://react.dev/reference/react/cloneElement)

Keep the context value small. The tabs context carries a string, a function and an id helper. The value object is recreated on each render of `Tabs`. That only matters if `Tabs` re-renders often while its parts are expensive. When it does matter, the React Compiler memoizes the object automatically. Without the compiler, wrap it in `useMemo`.

## Keeping hidden UI alive with `<Activity>`

React 19.2 added `<Activity>`. It replaces conditional rendering when hidden UI should keep its state. In `hidden` mode React hides the children with `display: none` and destroys their Effects. React keeps their state and DOM. Updates inside the hidden tree run at low priority. When the boundary becomes `visible` again, React restores the children with their previous state and re-creates their Effects. A hidden boundary can also pre-render content the user is likely to open next. [react.dev on Activity](https://react.dev/reference/react/Activity) · [react.dev on React 19.2](https://react.dev/blog/2025/10/01/react-19-2)

The tab panel in the example supports both behaviors:

```tsx
export function TabPanel({ value, inactive = 'keep', children }: TabPanelProps) {
  const { selected, idFor } = useTabsContext('TabPanel');
  const isSelected = selected === value;
  const panel = (
    <div role="tabpanel" id={idFor('panel', value)} aria-labelledby={idFor('tab', value)} tabIndex={0}>
      {children}
    </div>
  );
  if (inactive === 'unmount') return isSelected ? panel : null;
  return <Activity mode={isSelected ? 'visible' : 'hidden'}>{panel}</Activity>;
}
```

The tests type "Hello" into the draft, switch to Preview and switch back. With `inactive="keep"` the textarea still holds "Hello". With `inactive="unmount"` it is empty. The test also confirms that the hidden textarea leaves the accessibility tree while hidden.

Choose among three options.

- **Unmount** when the hidden UI is cheap to rebuild and its state should reset. A search dialog that opens fresh each time is a good fit.
- **Lift the state** when the state matters to other parts of the app or must survive navigation and reloads. A draft that must survive a page refresh belongs in storage or on the server. Activity will not help with that.
- **Use `<Activity>`** when the state is local and private to the hidden UI and losing it would annoy the user. Scroll position, a half-typed comment, an expanded tree and a video's playback position all qualify.

Activity has costs. Hidden trees hold memory. A screen with fifty hidden tabs holds fifty trees. Hidden trees still render at low priority when their props change. Most importantly, hidden DOM is not destroyed. Any side effect that lives in the DOM itself continues.

Keys interact with all of this. A component's state lives at its position in the tree. Changing its `key` resets it. A May 2025 commenter who built a `useDerivedState` hook found that resetting state from outside is the hard part. Their conclusion was that a `key` on the outside, or an explicit version counter, is often the honest answer. An October 2025 commenter described the opposite pain. A framework remounted their whole page on navigation and discarded state they wanted to keep. Know which of the two you want before you choose between `key`, `<Activity>` and lifting. [HN on resetting state with key](https://news.ycombinator.com/item?id=44139855) · [HN on unwanted remounts losing state](https://news.ycombinator.com/item?id=45756271) · [react.dev on preserving and resetting state](https://react.dev/learn/preserving-and-resetting-state)

[Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) covers Activity as a pre-rendering tool for navigation.

## Failure walkthrough: the video that kept playing

A team ships a course player with three tabs: Video, Notes and Transcript. Users complained that switching to Notes restarted the video from zero. A developer wraps each panel in `<Activity>` and the restart problem disappears. Two days later a support ticket arrives. Audio keeps playing after the user switches to Notes.

**Diagnose.** The video panel used to unmount. Unmounting removed the `<video>` element, and the browser stopped playback. With Activity the element stays in the DOM under `display: none`. Hiding an element does not pause media. The component had no Effect to clean up because unmounting had always done the work implicitly. The Activity documentation describes this exact case.

**Fix.** Add an Effect whose cleanup pauses the media. Activity destroys Effects when it hides a tree. The cleanup therefore runs at the moment of hiding:

```tsx
function VideoPanel({ src }: { src: string }) {
  const ref = useRef<HTMLVideoElement>(null);
  useLayoutEffect(() => {
    const video = ref.current;
    return () => video?.pause();
  }, []);
  return <video ref={ref} src={src} controls playsInline />;
}
```

The docs use `useLayoutEffect` here. Its cleanup runs synchronously when the tree hides. Audio then stops in the same frame as the visual change. The tested copy switches the boundary from `visible` to `hidden`. It asserts that `pause` ran once and that the `<video>` element is still in the DOM.

**Prevent.** Search the codebase for elements whose side effects live in the DOM. Look for `<video>`, `<audio>`, `<iframe>`, elements with running CSS animations and anything that holds a WebSocket or timer through a ref. Each needs explicit cleanup before it goes inside a hidden Activity. Add a test that switches tabs and asserts the media element received `pause`. The general rule is that a component which cleans up after itself in an Effect is safe to hide. A component that relied on unmount for cleanup is not.

## Failure walkthrough: the compound component that rendered nothing

A developer moves `<TabPanel>` elements into a separate `MessagePanels` component to shorten a file. They render `MessagePanels` next to `<Tabs>` instead of inside it. With a context default of `{ selected: '' }`, nothing throws. No panel matches the empty selection. The screen shows tabs with no content. The bug reaches staging because no test covers that screen.

The fix is the throwing hook shown earlier. With a `null` default and the guard, the same mistake fails on the first render with "`<TabPanel>` must be rendered inside `<Tabs>`." The tested copy includes a test for that message. Give every compound component this guard. Never give a compound context a usable default value. A usable default hides wiring mistakes.

## Review checklist

- Does any component have three or more boolean props that select layout? Consider exporting parts.
- Do props travel in pairs? Replace each pair with an element prop or an object.
- Is a value threaded through components that never read it? Pass a rendered element instead, or use context if the value is ambient.
- Is context rendered as `<Context value>` and not `<Context.Provider>` in new code?
- Does every context have a `null` default and a hook that throws outside the provider?
- Does each custom hook do one job? Could a plain function replace it?
- Are headless primitives wrapped once in the design system instead of imported directly by screens?
- Do compound components use context rather than `cloneElement`?
- For each `<Activity>`, has someone checked the hidden tree for DOM side effects such as media, iframes and timers?
- Is the choice between unmounting, lifting and Activity deliberate and documented in the component?
