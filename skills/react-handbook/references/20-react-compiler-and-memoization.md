# React Compiler and memoization

[Back to the guide](index.md)

## What this chapter covers

React Compiler 1.0 shipped on October 7, 2025. It is a build-time tool that adds memoization to components and hooks. This chapter explains what it does and what it leaves alone. It covers how it changes the role of `memo`, `useMemo` and `useCallback`, the Rules of React it relies on and the ESLint rules that enforce them. It then shows a worked example that compiles a component in a test and checks the output. The last sections cover diagnosing bailouts, incremental adoption and the 2026 move to a Rust implementation with native Vite support.

The rendering model the compiler optimizes is in [the rendering model](02-rendering-model.md). Measuring whether any of this matters for your app is in [performance](21-performance.md). DevTools mechanics are in [debugging](19-debugging.md).

## What the compiler does

React re-renders a component when its state changes or its parent re-renders. By default every child of a re-rendered component renders too. It does not matter whether the child's props changed. Manual memoization stops that cascade. `memo` skips a child whose props are equal by reference. `useMemo` and `useCallback` keep those props equal by reference across renders.

The compiler does the same job automatically. It parses each component and hook, lowers it into its own intermediate representation and tracks which values depend on which inputs. It then groups computations into "reactive scopes". Each scope is guarded by a check on its inputs. The compiled code keeps a per-component cache array. A scope whose inputs are unchanged returns the cached value instead of running again. That includes JSX elements. When a parent re-renders but a child element is returned from cache, React sees the same element and skips the child. [react.dev on React Compiler](https://react.dev/learn/react-compiler/introduction) · [react.dev on React Compiler 1.0](https://react.dev/blog/2025/10/07/react-compiler-1)

The output for a tiny list looks like this. The original source has no hooks for memoization.

```tsx
import { c as _c } from 'react/compiler-runtime';
export function List(t0) {
  const $ = _c(7);
  const { items, filter } = t0;
  let t1;
  if ($[0] !== filter || $[1] !== items) {
    // ...filter and map run only when items or filter change
    $[0] = filter;
    $[1] = items;
    $[2] = t1;
  } else {
    t1 = $[2];
  }
  // ...the <ul> element is cached on t1
}
```

Two properties set the compiler apart from hand-written memoization. It can memoize after an early return and inside conditions, where hooks cannot go. It also memoizes at a finer grain than most people would write by hand. A March 2026 commenter claimed the compiler removes the virtual DOM. Another corrected them. It does not. React still renders, diffs and commits. The compiler only lets React skip work it can prove is unchanged. [HN on the compiler and the virtual DOM](https://news.ycombinator.com/item?id=47489827)

A February 2026 commenter described the result from another angle. The compiler effectively adds `useMemo` everywhere, even around returned JSX. Memoization becomes the most common operation in the codebase. You just no longer write it by hand. [HN on compiled memoization everywhere](https://news.ycombinator.com/item?id=47033725)

## What the compiler does not do

The compiler is not a general optimizer. Expect none of the following:

- **It does not make a slow computation fast.** A filter over 50,000 rows still runs on the first render and whenever its inputs change.
- **It does not reduce how much you render.** A list of 5,000 DOM rows is still 5,000 rows. Virtualize it. See [performance](21-performance.md).
- **It does not fix network waterfalls, bundle size or hydration cost.**
- **It does not compare by value.** Caches compare inputs by reference. A parent that creates a new array each render still invalidates the child's scopes. That parent needs to be compiled too.
- **It does not compile code that breaks the Rules of React when it can detect the break.** It skips that component and compiles the rest.
- **It does not catch every rule break.** The worked example below shows one that slips through.

## How it changes `memo`, `useMemo` and `useCallback`

Before the compiler, teams argued about memoization constantly. A July 2025 thread on "the useless useCallback" captured both camps. One commenter memoized everything. Their profiling of real apps found no regression from doing so. They noted the compiler takes the same approach with more precision. Another asked why `memo` is not the default. The article's author clarified their real complaint. A hook that only works if its caller memoizes the inputs pushes an invisible burden onto every caller. A latest-value ref or `useEffectEvent` avoids that. [HN on memoizing everything](https://news.ycombinator.com/item?id=44720843) · [HN on memo as a default](https://news.ycombinator.com/item?id=44716932) · [HN on hooks that require memoized inputs](https://news.ycombinator.com/item?id=44720147)

With the compiler enabled, the React team's guidance is short:

- **New code.** Write plain components. Use `useMemo` or `useCallback` only as an escape hatch for precise control. The main case is a value used as an Effect dependency, where you need a guarantee about when the Effect fires.
- **Existing code.** Leave manual memoization in place, or remove it carefully with tests. Removing it can change the compiled output.

Our synthesis on `memo`: it is rarely needed in compiled code. Compiled parents return cached elements. Cached elements give children the same skip. Keep `memo` on components whose parents are not compiled, such as components exported from a library to uncompiled apps.

The `preserve-manual-memoization` lint rule checks that the compiler can keep the guarantees your existing `useMemo` and `useCallback` calls make. Next.js also exposes `enablePreserveExistingMemoizationGuarantees`. Its docs advise setting it explicitly because defaults differ between compiler versions. [react.dev on eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks) · [Next.js on reactCompiler](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)

Practitioners who removed manual memoization in 2026 reported few problems. A June 2026 commenter removed every `useMemo` and `useCallback`. They saw the same runtime performance or better. The cost was a slightly larger bundle and slower builds. Those builds ran on Babel at the time. [HN on removing useMemo and useCallback](https://news.ycombinator.com/item?id=48474213)

## The Rules of React and the ESLint plugin

The compiler is correct only for code that follows the Rules of React. The rules that matter most:

- Components and hooks are pure during render. Same inputs, same output, no side effects.
- Props, state and values passed to hooks are immutable. Never mutate them in place.
- Hooks are called at the top level of components and custom hooks. They are never called conditionally.
- Refs are not read or written during render. Read them in Effects and event handlers.
- `setState` is not called during render except in the documented "adjust state on prop change" pattern.

[react.dev on the Rules of React](https://react.dev/reference/rules)

`eslint-plugin-react-hooks` ships these checks. The `recommended` preset includes the classic `rules-of-hooks` and `exhaustive-deps` rules. It also includes rules powered by the compiler's analysis, such as `purity`, `refs`, `immutability`, `set-state-in-render`, `set-state-in-effect`, `incompatible-library` and `unsupported-syntax`. The lint rules work without the compiler installed. Turn them on first. They find real bugs in uncompiled code too. A rule violation means the compiler will skip that component. It does not break the build. You can fix violations at your own pace. [react.dev on eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks) · [react.dev on the React Compiler installation](https://react.dev/learn/react-compiler/installation)

```js
// eslint.config.js
import reactHooks from 'eslint-plugin-react-hooks';
import { defineConfig } from 'eslint/config';

export default defineConfig([reactHooks.configs.flat.recommended]);
```

The lint is not complete. A June 2026 commenter gave an example where `useMemo` depends on a nested object but reads a deeply nested field. Neither form triggered a lint warning. A reply pointed them to the online compiler playground. The playground shows what any snippet compiles to. It is the fastest way to answer "did this get memoized?". [HN on a dependency case the lint misses](https://news.ycombinator.com/item?id=48477351) · [HN on the compiler playground](https://news.ycombinator.com/item?id=48478908) · [React Compiler playground](https://playground.react.dev/)

## Worked example: compile, compare, measure

The example is an invoice board. It has a search box, a sort toggle, a free-text note and a list of rows. It is written the plain way, with no manual memoization.

```tsx
export function InvoiceBoard({ invoices, onOpen, onRowRender }: BoardProps) {
  const [query, setQuery] = useState('');
  const [newestFirst, setNewestFirst] = useState(true);
  const [note, setNote] = useState('');

  const q = query.trim().toLowerCase();
  const visible = invoices
    .filter((i) => i.customer.toLowerCase().includes(q))
    .toSorted((a, b) => (newestFirst ? b.id.localeCompare(a.id) : a.id.localeCompare(b.id)));
  const total = visible.reduce((sum, i) => sum + i.total, 0);

  return (
    <section>
      <input aria-label="Search" value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => setNewestFirst((v) => !v)}>{newestFirst ? 'Newest first' : 'Oldest first'}</button>
      <textarea aria-label="Note" value={note} onChange={(e) => setNote(e.target.value)} />
      <ul>
        {visible.map((invoice) => (
          <InvoiceRow key={invoice.id} invoice={invoice} onOpen={onOpen} onRender={onRowRender} />
        ))}
      </ul>
      <p>Total: {total}</p>
    </section>
  );
}
```

`InvoiceRow` renders a button and the total. It calls an optional `onRender` prop that exists only so the test can count renders.

The test compiles the source file with `@babel/core` and `babel-plugin-react-compiler` 1.0. It writes the output next to the source and imports it into Vitest. A `logger` option collects the compiler's events.

```ts
export function compileWithReactCompiler(sourcePath: string, options: Record<string, unknown> = {}) {
  const events: CompilerEvent[] = [];
  const source = readFileSync(sourcePath, 'utf8');
  const result = transformSync(source, {
    filename: sourcePath,
    babelrc: false,
    configFile: false,
    parserOpts: { plugins: ['jsx', 'typescript'] },
    plugins: [
      [
        'babel-plugin-react-compiler',
        {
          ...options,
          logger: {
            logEvent(filename: string | null, event: { kind: string; fnName?: string | null; detail?: { reason?: string } }) {
              events.push({ filename, kind: event.kind, fnName: event.fnName, reason: event.detail?.reason });
            },
          },
        },
      ],
    ],
  });
  // ...write result.code to .generated/<name>.compiled.tsx and return it
}
```

Three tests answer three questions.

**Did it compile?** The logger reports `CompileSuccess` for `InvoiceBoard` and `InvoiceRow`. The output imports `react/compiler-runtime`.

**Does it behave the same?** The test renders the original and the compiled board with the same data. It types a search, toggles the sort and clicks a row. It snapshots `innerHTML` after each step. The snapshots are identical. Both versions report the same opened invoice.

**Does it render less?** This is where the example teaches something. The test types three characters into the note and counts row renders. The note has nothing to do with the rows.

```tsx
expect(await rowRendersWhileTypingNote(InvoiceBoard)).toBe(9); // 3 keys x 3 rows
expect(await rowRendersWhileTypingNote(plain.Component)).toBe(9); // still re-renders
expect(await rowRendersWhileTypingNote(hoisted.Component)).toBe(0);
```

The uncompiled board re-renders every row on every keystroke, as expected. The compiled board does too. Reading the compiled output explains why. The compiler built one large reactive scope. It runs from the creation of `visible` to the `visible.map(...)` call inside the JSX. The input, button and textarea elements are created between those two points. They landed in the same scope. That scope depends on `note`. Every keystroke recomputes the scope and creates new row elements.

The hoisted variant builds the rows before any other JSX:

```tsx
const total = visible.reduce((sum, i) => sum + i.total, 0);
const rows = visible.map((invoice) => (
  <InvoiceRow key={invoice.id} invoice={invoice} onOpen={onOpen} onRender={onRowRender} />
));
// ...then <ul>{rows}</ul> in the JSX
```

Now the rows have their own scope, guarded by `invoices`, `query`, `newestFirst` and the two callbacks. Typing in the note renders zero rows.

This result is specific to the compiler version we tested (Babel plugin 1.0.0). Scope construction may change in later versions. The lesson is general. The compiler gives you whatever granularity your code's data flow allows. When a measurement disagrees with your expectation, read the compiled output. The more robust fix is to colocate state. Move the note and its `useState` into its own `NoteField` component. Then typing in it never re-renders the board, with or without a compiler.

## Bailouts and how to diagnose them

When the compiler sees code it cannot safely optimize, it skips that function and leaves the original code. This is called a bailout. The rest of the file still compiles. The same test file compiles a module with four components:

- `RenderCounter` writes `renders.current += 1` during render. The logger reports `CompileError` with the reason "Cannot access refs during render". The component is left uncompiled.
- `LegacyChart` starts with the `'use no memo'` directive. The logger reports `CompileSkip`.
- `ReportQuery` builds an object and passes it to an Effect. It compiles.
- `SortedTags` calls `tags.sort()` on a prop during render. This mutates a prop and breaks the rules. Compiler 1.0 compiled it anyway.

The last one is the dangerous kind. The test shows the consequence:

```tsx
const tags = ['b', 'a'];
// ...render <SortedTags tags={tags} /> and the compiled version side by side
tags.push('c'); // mutation in place: same array identity
plain.rerender(<SortedTags tags={tags} />);
comp.rerender(<CompiledTags tags={tags} />);
expect(plain.container).toHaveTextContent('a, b, c');
expect(comp.container).toHaveTextContent('a, b'); // memoized on identity
```

The uncompiled component shows the new tag. The compiled one shows stale output. Its cache saw the same array reference and returned the old result. Rendering in place-mutated data was always a bug. Without the compiler it happened to work.

### A diagnosis workflow

1. **Find out whether the component compiled.** React DevTools shows a "Memo ✨" badge on compiled components. In CI, run the compiler with a `logger` and fail or warn on `CompileError` events in the directories you care about.
2. **Read the reason.** Compiler errors name the rule. The ESLint plugin reports the same diagnostics in the editor.
3. **For a runtime bug, add `'use no memo'` to the suspect component.** If the bug disappears, the component breaks a rule in a way the compiler did not detect. Then remove all manual memoization from it too. If the bug persists without any memoization, you have found a Rules of React violation. If it only appears with memoization, look for code that depends on memoization for correctness.
4. **Fix the rule break, then remove the directive.** Confirm the badge returns.
5. **If the build itself fails, that is likely a compiler bug.** Make a minimal reproduction and report it.

[react.dev on debugging the compiler](https://react.dev/learn/react-compiler/debugging) · [react.dev on use no memo](https://react.dev/reference/react-compiler/directives/use-no-memo)

The `panicThreshold` option controls whether bailouts fail the build. The default is `'none'`. With `'none'` the compiler skips problem functions quietly. The docs recommend keeping `'none'` for production builds. Use `'all_errors'` temporarily in development to surface every diagnostic. For a CI gate, count `CompileError` events from the logger instead of failing the build. [react.dev on panicThreshold](https://react.dev/reference/react-compiler/panicThreshold)

## Memoization for correctness

The `ReportQuery` test shows the subtle class of problem. The component creates `{ region, pageSize: 50 }` during render and lists it as an Effect dependency.

```tsx
const query = { region, pageSize: 50 };
useEffect(() => {
  onQuery(query);
}, [query, onQuery]);
```

Uncompiled, the object is new on every render. The Effect fires on every render, including one caused by an unrelated `tick` prop. Compiled, the object is cached on `region`. The Effect fires once. The test asserts two calls before compilation and one after.

Here the compiled behavior is the one you wanted. The reverse also happens. Code written to rely on a value being memoized can change behavior when the compiler memoizes differently. The React team calls this out for compiler upgrades. A future version may memoize more or less precisely. An Effect that depends on a memoized value can then fire more or less often. Their advice is to follow the rules and keep end-to-end tests. Without good coverage, pin the compiler to an exact version and upgrade it by hand. [react.dev on React Compiler 1.0](https://react.dev/blog/2025/10/07/react-compiler-1)

The handbook's recommendation: an Effect should not need a guarantee about object identity. Depend on primitives (`region`) instead of objects built during render. Move event-like logic out of Effects with `useEffectEvent`. [Effects and escape hatches](03-effects-and-escape-hatches.md) covers both.

## Incremental adoption

Turning the compiler on for a large app in one step works for some teams. Others need a staged rollout. The docs describe three mechanisms. [react.dev on incremental adoption](https://react.dev/learn/react-compiler/incremental-adoption)

- **Directory overrides.** Babel `overrides` apply the plugin only to some paths. Start with a well-tested feature folder.
- **Annotation mode.** With `compilationMode: 'annotation'`, only functions that start with `'use memo'` compile. This suits a pilot on a few hot components.
- **Runtime gating.** The `gating` option emits both versions and picks one at runtime from a feature flag. This is the tool for an A/B test of real-user metrics.

Next.js exposes the same options under `reactCompiler` in `next.config.ts`. Next.js 16.5 still runs the Babel plugin. It uses an SWC pre-pass to limit which files go through Babel.

### Library compatibility

Libraries that rely on mutable objects and tracking reads during render fight the compiler's assumptions. A November 2024 commenter listed the compiler breaking change-tracking libraries such as MobX among React's recent disruptions. A June 2026 commenter's company tried the compiler and reverted. MobX was incompatible. They also saw no measurable gain on their existing code. Other June 2026 commenters reported the opposite on their apps. One ran it for a year on a large e-commerce and media site with no compiler-attributable bugs. Another reported a large render performance gain on a big network-management UI. [HN on the compiler and MobX](https://news.ycombinator.com/item?id=42028426) · [HN on reverting the compiler](https://news.ycombinator.com/item?id=48475403) · [HN on a year in production](https://news.ycombinator.com/item?id=48474089) · [HN on a large render gain](https://news.ycombinator.com/item?id=48474954)

These reports fit together. The compiler helps most where re-renders were the bottleneck and the code already followed the rules. It helps least where a library already controls re-rendering, as MobX's `observer` does. The `incompatible-library` lint rule flags known incompatible APIs. Keep MobX components out of compilation with a directory override or `'use no memo'`.

An October 2025 commenter mocked `'use no memo'` as a directive for declaring what you are not using. The criticism lands on style. In practice the directive is a temporary marker during investigation. Track each one with a ticket. [HN on the use no memo directive](https://news.ycombinator.com/item?id=45743596)

### A rollout plan

1. Enable `eslint-plugin-react-hooks` with the recommended preset. Fix or suppress violations in the code you will compile first.
2. Pin `babel-plugin-react-compiler` to an exact version.
3. Compile one directory. Run the full end-to-end suite. Compare interaction traces before and after with React Performance Tracks.
4. Watch real-user INP for the affected routes. Use gating if you need a controlled comparison.
5. Widen the directory list. Add a CI step that reports `CompileError` events per directory.
6. Stop adding manual memoization in compiled directories. Remove old memoization only with test coverage.

## The Rust port and native Vite integration

The compiler began as TypeScript running inside Babel. Babel is slow compared with the Rust tools that now dominate JavaScript builds. On March 30, 2026 a React Compiler maintainer opened a pull request porting the compiler to Rust. The description called it experimental. The maintainer set the architecture, testing and verification strategy. AI wrote most of the code. The port keeps the same passes and algorithms. Its public interface is a Rust form of the Babel AST plus scope information. Each integration (Babel, OXC, SWC) converts to and from that form. The pull request merged on June 9, 2026. [GitHub on the Rust port pull request](https://github.com/react/react/pull/36173)

The June 2026 HN thread on the merge split along predictable lines. One commenter worried about a 120,000-line pull request merged after three months with little public discussion. They noted that earlier changes of that size came with RFCs and talks. Another pointed out the real risk. The test suite gets you through a port. The first feature request not covered by a test shows whether anyone understands the code. A third defended the Babel-shaped AST. The PR explained that the compiler can maintain only one conversion into its internal representation. A Babel-like AST was the common denominator. [HN on the size of the merge](https://news.ycombinator.com/item?id=48475262) · [HN on maintaining a ported codebase](https://news.ycombinator.com/item?id=48476832) · [HN on the Babel-shaped AST](https://news.ycombinator.com/item?id=48474266)

The OXC project shipped support for the Rust compiler on August 4, 2026. `@vitejs/plugin-react` 6.1.0 added experimental native compiler support. A September 2026 write-up from a team with about 1,000 files reported the compiler step falling from 14.3 s to 0.81 s. The whole build fell from 22.1 s to 9.3 s. The same write-up listed bailouts the 1.0 Babel compiler had that the Rust version fixed. Conditional logic in `try`/`catch`, reassigned destructured props used in closures and computed object keys now compile. A `throw` inside `try` and logical assignment operators such as `??=` still caused skips at the time. [Master.dev on native React Compiler in Vite](https://blog.master.dev/react-now-rusted-all-the-way-out/)

```ts
// vite.config.ts with the native compiler (experimental; Vite 8+)
// npm install -D oxc-transform-react
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react({ compiler: true })],
});
```

The Babel route on current Vite uses `@rolldown/plugin-babel` with the `reactCompilerPreset` export from `@vitejs/plugin-react`. That is the setup the react.dev installation page documents. [react.dev on the React Compiler installation](https://react.dev/learn/react-compiler/installation)

HN reports on the switch were short and positive. A September 2026 commenter moved a pet project with only the config change. Dev server start went from six seconds to two. Another reported full builds going from about a minute with Babel to under a second with Rsbuild. Someone asked why Next.js still needs the Babel plugin. The answer was that SWC did not support the Rust compiler yet. [HN on a faster dev server](https://news.ycombinator.com/item?id=49570298) · [HN on Rsbuild build times](https://news.ycombinator.com/item?id=49570473) · [HN on Next.js and Babel](https://news.ycombinator.com/item?id=49570403) · [HN on SWC support](https://news.ycombinator.com/item?id=49571076)

One practical point from the September write-up deserves its own rule. Keep the linter and the build on the same compiler version. The author filed a bug about a component that compiled in neither lint nor build. The cause was two different compiler versions. One supported the pattern and the other did not. When lint and build disagree, uncompiled components can reach production without any warning.

## Failure walkthrough: the dashboard that refetched after a compiler upgrade

This walkthrough is constructed. It follows the upgrade risk the React team documents.

**Symptom.** After a routine dependency update, a reporting dashboard sends its query request twice per filter change. Nothing in the app code changed. The lockfile shows `babel-plugin-react-compiler` moved from `^1.0.0` to a newer minor version.

**Investigation.** The request comes from an Effect with `[filters, onLoad]` as dependencies. `filters` is an object built in the parent from three state values and a constant page size. React Performance Tracks show the Effect firing twice per filter change. The second firing follows a parent re-render caused by a loading flag. With the previous compiler version, `filters` was cached in a scope keyed on the three state values. The new version merged scopes differently. `filters` now landed in a scope that also depends on the loading flag. Adding `'use no memo'` to the parent makes the Effect fire on every parent render. The firing count follows the memoization. That confirms memoization is involved.

**Fix.** The Effect relied on object identity for correctness. Rewrite the dependencies as the primitive values `[region, status, period]`. Build the request object inside the Effect. Wrap `onLoad` with `useEffectEvent`. Then pin the compiler with `--save-exact`. Upgrade it only with the end-to-end suite green and a quick trace comparison on the two busiest routes.

## Decision tests

- **Is this a new React 19 project?** Enable the compiler and the recommended lint preset from day one.
- **Does the app use MobX or another library that tracks reads during render?** Exclude those components. Measure before deciding on the rest.
- **Is a component in the compiled set slow?** Check the DevTools badge first. Then read the compiled output in the playground or your build. Re-renders may come from scope granularity, not from a missing compile.
- **Do you need an Effect to fire only on specific changes?** Depend on primitives. Use `useMemo` as an explicit escape hatch only when an object dependency is unavoidable.
- **Is there manual memoization in old code?** Leave it unless tests cover the component.
- **Are lint and build on the same compiler version?** If not, align them before trusting either.
- **Is build time the complaint?** On Vite 8, try the native compiler. On Next.js, the Babel plugin with Next's pre-pass is the supported path.

## Review checklist

- `eslint-plugin-react-hooks` runs with the recommended preset in CI. The compiler-powered rules are on.
- The compiler version is pinned exactly. Upgrades run the end-to-end suite.
- Linter and build use the same compiler version.
- New compiled code has no `useMemo`, `useCallback` or `memo` without a comment explaining the guarantee it provides.
- No Effect depends on an object or array built during render. Effect dependencies are primitives or stable references.
- No component mutates props, state or hook arguments in place. Sorting uses `toSorted` or a copy.
- No ref is read or written during render.
- Every `'use no memo'` has a linked ticket.
- Known incompatible libraries are excluded from compilation by directory or directive.
- A CI step or DevTools check confirms that hot components actually compiled.
- Performance claims for the rollout come from traces and field data, not from the compiler being enabled.
