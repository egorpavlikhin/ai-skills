# Upgrading to React 19

[Back to the guide](index.md)

This chapter is a field guide for moving a production app from React 18 to React 19. It covers the staged path through 18.3, the removed APIs, the build and type changes, library checks, error reporting, and the later 19.1 to 19.3 releases. It ends with a worked plan for a mid-size app and a rollback plan.

Most React 19 breaking changes remove APIs that were deprecated for years. Teams that already write function components with hooks often find that their own code needs little work. The risk sits elsewhere. It sits in dependencies that reach into React internals, in test suites built on removed utilities, in TypeScript types, and in error reporting that relied on re-thrown errors. Plan the upgrade around those four areas.

Class components, legacy context, string refs and Enzyme migrations get full treatment in [Legacy migration](26-legacy-migration.md). This chapter only says when you must deal with them.

## What changed, in one table

React 19.0 shipped on December 5, 2024. The [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide) lists every breaking change. The table groups them by the action they need.

| Change | Status in 19 | Action |
|---|---|---|
| `ReactDOM.render`, `hydrate`, `unmountComponentAtNode` | Removed | Move to `createRoot`, `hydrateRoot` and `root.unmount()` |
| `ReactDOM.findDOMNode` | Removed | Use DOM refs |
| `propTypes` on any component | Checks removed and silently ignored | Use TypeScript or a runtime schema at boundaries |
| `defaultProps` on function components | Removed | Use default parameters. Classes keep `defaultProps` |
| Legacy context (`contextTypes`, `getChildContext`) | Removed | Use `createContext` |
| String refs (`ref="input"`) | Removed | Use callback refs or `useRef` |
| Module pattern factories and `createFactory` | Removed | Use plain function components and JSX |
| `react-dom/test-utils` | Removed except `act` | Import `act` from `react` |
| `react-test-renderer/shallow` | Removed | Install `react-shallow-renderer` or move to Testing Library |
| `react-test-renderer` | Deprecated | Move to Testing Library |
| UMD builds | No longer published | Load from an ESM CDN or bundle |
| Old JSX transform | Required to be the new one | Set `jsx: react-jsx` or the automatic runtime |
| Render errors | No longer re-thrown | Configure `onCaughtError` and `onUncaughtError` |
| `element.ref` | Deprecated | Read `element.props.ref` |
| `javascript:` URLs in `src` and `href` | Now an error | Remove them |

The table also hides one structural fact. Almost every fix in the "Action" column also works on React 18.3. That fact drives the staged plan later in this chapter.

## Decision tests

Answer these questions before you open a branch.

**Are you on 18.2 or older?** Move to 18.3 first. React 18.3 is identical to 18.2 except for new deprecation warnings. Each warning maps to something React 19 removes or changes.

**Do you still have class components that use legacy context, string refs or `findDOMNode`?** Those break at runtime in 19. Fix them on 18.3. Chapter 26 shows the migrations.

**Do you run React Server Components?** Then the version line matters for security. The December 2025 RSC vulnerabilities were fixed in specific patch releases on each 19.x line. Pin to a patched version from day one. See [Security](24-security.md).

**Does any dependency declare `peerDependencies: { react: "^18" }`?** List those packages. Each one needs a release that supports 19, a replacement, or a documented override.

**Is the app React Native?** React Native ties the React version to its own release train. Upgrade React Native and let it pick React. Do not bump React alone.

**Is a framework major also due?** Do not stack a Next.js or React Router major on the same release as React 19. Sequence them.

Practitioners who stacked upgrades report the cost. A May 2025 commenter running large Next.js apps listed Next 14 to 15, the App Router, React 18 to 19, ESLint 8 to 9 and Tailwind 3 to 4 in one year. They called the combination a nightmare. The Tailwind step hurt most, which they had not expected. [HN on stacked frontend upgrades](https://news.ycombinator.com/item?id=44031721)

## Stage 0: take an inventory

Start with facts. Find out which React versions your lockfile resolves and which code uses removed APIs.

```bash
# Which packages pull React, and at which version?
npm ls react react-dom @types/react

# Removed or deprecated APIs in your own code
rg -n "ReactDOM\.render|from 'react-dom'.*\brender\b|hydrate\(|unmountComponentAtNode|findDOMNode" src
rg -n "\.propTypes\s*=|\.defaultProps\s*=|contextTypes|childContextTypes|getChildContext" src
rg -n "ref=\"[A-Za-z]|this\.refs\." src
rg -n "react-dom/test-utils|react-test-renderer|from 'enzyme'" src test
rg -n "createFactory|SECRET_INTERNALS|__CLIENT_INTERNALS" src node_modules --glob '!**/*.map'
```

Record the counts in the upgrade ticket. Counts make progress visible. They also show whether the work fits in one sprint.

The last search matters most for libraries. React renamed its internal export for 19. The new name tells library authors that users cannot upgrade if they depend on it. A November 2025 commenter noted the rename from the joking original to a name that warns users directly. Any hit for these strings inside `node_modules` marks a library that may break on upgrade. [HN on the renamed React internals](https://news.ycombinator.com/item?id=45974932)

## Stage 1: React 18.3 and a quiet console

Install `react@18.3.1` and `react-dom@18.3.1`. Version 18.3.1 also exports `act` from `react`. That export lets you fix test imports before the major bump.

React 18.3 warns for `findDOMNode`, legacy context and string refs even outside Strict Mode. It warns for `defaultProps` on function components, for spreading `key`, for `unmountComponentAtNode`, and for `act` from `test-utils`. The [React changelog](https://github.com/facebook/react/blob/main/CHANGELOG.md) lists each warning.

A 2024 commenter described this as the React habit worth copying. A point release ships breaking-change warnings and an upgrade guide months before the major. Scripted codemods follow. They noted this is rare in the JavaScript ecosystem. [HN on the 18.3 warning release](https://news.ycombinator.com/item?id=40710887)

Warnings only help if someone reads them. Test suites hide them. Add a guard that collects React's `console.error` output during tests. Fail the suite or print a report.

```ts
// Collect React warnings during a test.
// A suite that passes while React prints deprecation warnings hides upgrade work.
export function collectReactWarnings() {
  const messages: string[] = [];
  const spy = vi.spyOn(console, 'error').mockImplementation((...args: unknown[]) => {
    messages.push(args.map(String).join(' '));
  });
  return { messages, restore: () => spy.mockRestore() };
}
```

```tsx
test('clean code produces no warnings', () => {
  const guard = collectReactWarnings();
  render(<List items={['a', 'b']} keyed />);
  guard.restore();
  expect(guard.messages).toEqual([]);
});
```

Our synthesis: run the guard in report mode first. Save the list of warning messages and their component stacks to a file in CI. Sort by count. Fix the noisiest first. Switch the guard to failing mode once the list is empty. New code then cannot add deprecated patterns while the upgrade is in flight.

Ship 18.3 to production and let it soak for one release cycle. React 18.3 changes no behavior. A regression at this stage points at your own fixes.

## Stage 2: the build and the JSX transform

React 19 requires the JSX transform introduced in 2020. The new transform imports `jsx` from `react/jsx-runtime`. It no longer calls `React.createElement`. React 19 relies on it for `ref` as a prop and for faster JSX. Without it, React logs a warning about an outdated JSX transform.

Most current toolchains already use it. Check three places.

- TypeScript: `"jsx": "react-jsx"` in `tsconfig.json`. The old value `"react"` uses the classic transform.
- Babel: `@babel/preset-react` with `runtime: "automatic"`.
- Old bundled dependencies: a library compiled years ago may still ship `React.createElement` calls. Those keep working. The warning names "one of its dependencies" when the culprit is a package.

The [new JSX transform announcement](https://legacy.reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html) has manual steps for old setups.

React 19 also stops publishing UMD builds. Pages that load React from a `<script>` tag must switch to an ESM CDN or a bundler. Internal tools and embedded widgets are the usual places where this hides. Search your HTML templates and CMS snippets for `react.production.min.js`.

Create React App is a special case. The React team deprecated CRA on February 14, 2025. A February 2025 commenter who pushed for that deprecation said React 19 broke CRA and that the breakage started the public debate. If your app still builds with `react-scripts`, move the build first. Chapter 26 covers the CRA move. [HN on React 19 and CRA](https://news.ycombinator.com/item?id=43052075) · [react.dev on sunsetting CRA](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)

## Stage 3: codemods, and what they leave behind

The React team and Codemod published a recipe that runs the common replacements in one command. The TypeScript changes have their own codemod.

```bash
# Runtime API replacements: render to createRoot, string refs, act import,
# useFormState to useActionState, propTypes to TypeScript
npx codemod@latest react/19/migration-recipe

# Type changes: ref callback returns, useRef argument, scoped JSX namespace
npx types-react-codemod@latest preset-19 ./src
```

The [react-codemod repository](https://github.com/reactjs/react-codemod) and the [types-react-codemod repository](https://github.com/eps1lon/types-react-codemod) list each transform.

Run each codemod on a clean branch. Commit its output alone. Review the diff by transform, not by file. A codemod that touches 400 files in one way is easy to review. The same 400 files mixed with hand edits are not.

Codemods do not rewrite legacy context or touch dependencies.

Teams now often reach for a coding assistant instead. Results vary. A May 2025 commenter said Claude in Cursor got very confused during a React 19 upgrade even with the guide in context. It also pushed irrelevant dependencies. A January 2026 reviewer spotted `forwardRef` in a fresh React 19 codebase and read it as a sign of assistant-written code. Our synthesis: run the deterministic codemods first. Give the assistant narrow tasks with a test that must pass. Review every diff for patterns that predate 19. [HN on an assistant-led React 19 upgrade](https://news.ycombinator.com/item?id=44035902) · [HN on forwardRef in React 19 code](https://news.ycombinator.com/item?id=46558387)

`forwardRef` still works in 19.3. The [forwardRef reference](https://react.dev/reference/react/forwardRef) says it will be deprecated in a future release. New code should take `ref` as a prop.

## Stage 4: removed APIs, one at a time

### Root APIs

Replace `ReactDOM.render` with `createRoot`. Replace `hydrate` with `hydrateRoot`. Replace `unmountComponentAtNode` with `root.unmount()`. These APIs have existed since React 18. Code that still uses the old root APIs runs in React 17 mode on 18. It has never had automatic batching or concurrent features. Expect a few behavior surprises at this step. They are React 18 surprises that were deferred.

### findDOMNode

`findDOMNode` returned the first DOM node of a class component. It broke abstraction and only ever returned one node. Replace it with a ref on the element you need. If the component does not expose a ref, React 19.3 offers Fragment refs. A `<Fragment ref>` gives a `FragmentInstance` that can focus, observe and measure the fragment's children. See [Effects and escape hatches](03-effects-and-escape-hatches.md).

Libraries are the usual source of `findDOMNode`. Old transition, tooltip and drag-and-drop packages relied on it. The failure walkthrough below follows one such case.

### propTypes and defaultProps

React 19 removes the `propTypes` checks. Code that sets them keeps running. The checks silently stop. If a team relied on `propTypes` as runtime validation for data from an API, that validation is gone. Move it to a schema at the boundary. Zod at the fetch layer is the common choice. See [TypeScript](17-typescript.md).

Function components lose `defaultProps`. Use default parameters.

```tsx
// Before (React 18): Heading.defaultProps = { level: 2, text: 'Untitled' };
// React 19 ignores defaultProps on function components. Use default parameters.
type HeadingProps = { text?: string; level?: 1 | 2 | 3 };

export function Heading({ text = 'Untitled', level = 2 }: HeadingProps) {
  const Tag = `h${level}` as const;
  return <Tag>{text}</Tag>;
}
```

### Test utilities

`act` moves to `react`. The other `react-dom/test-utils` helpers are gone. `react-test-renderer` is deprecated and now renders concurrently. The shallow renderer moved to its own package.

Enzyme is the hard case. Enzyme never shipped official support for React 17 or later. A June 2024 commenter said a community adapter worked for thousands of test files on React 18. They added that a React 19 adapter would be a whole new task. Slack converted more than 15,000 Enzyme tests to React Testing Library as part of its React 18 update. If your suite runs on Enzyme, the test migration is the critical path of the React 19 upgrade. Start it first. [HN on Enzyme adapters for React 19](https://news.ycombinator.com/item?id=40728956) · [HN on Slack's Enzyme conversion](https://news.ycombinator.com/item?id=40728246) · [Testing Library migration guide](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme)

### Legacy context and string refs

Both live only in class components. Both are easy to convert mechanically. The string ref codemod handles most string refs. Legacy context needs a hand conversion to `createContext`. Chapter 26 shows both.

## Stage 5: TypeScript changes

The React 19 types remove deprecated types and tighten several others. Upgrade `@types/react` and `@types/react-dom` together with the runtime. Run `types-react-codemod`. Then fix what remains by hand.

```tsx
// 1. useRef needs an argument. All RefObjects are mutable now.
const timer = useRef<number | null>(null);
timer.current = 1; // allowed in React 19 types

// 2. Ref callbacks may return a cleanup function.
// Before: <div ref={(current) => (lastNode = current)} />
<div
  ref={(current) => {
    onNode(current);
    return () => onNode(null);
  }}
/>;

// 3. useReducer infers from the reducer. Do not pass React.Reducer<S, A>.
const [state, dispatch] = useReducer(reducer, { count: 0 });

// 4. The global JSX namespace is gone. Augment React's JSX namespace.
declare module 'react' {
  namespace JSX {
    interface IntrinsicElements {
      'status-badge': { tone: 'ok' | 'warn'; children?: ReactNode };
    }
  }
}
```

The ref callback change catches many teams. An arrow function with an expression body returns the assigned value. React 19 treats a returned function as cleanup. TypeScript now rejects any other return value. Add braces.

`ReactElement` props now default to `unknown` instead of `any`. Code that inspects `child.props` inside `Children.map` stops compiling. The fix is either a type argument or an explicit cast. Treat each cast as a review flag. Element introspection is fragile. It often signals a component API that should take data props instead of children.

Custom elements need the scoped JSX augmentation shown above. The upgrade guide ties the module name to your `jsx` setting. Verify the augmentation with one element before you change fifty. More type detail lives in [TypeScript](17-typescript.md).

## Stage 6: error handling and reporting

React 18 caught render errors and re-threw them. In development it also logged them. Many error-reporting setups depended on the re-throw reaching `window.onerror`. React 19 stops re-throwing. Uncaught errors go to `window.reportError`. Errors caught by an error boundary go to `console.error`.

The new root options give you explicit hooks.

```tsx
export type ErrorKind = 'caught' | 'uncaught' | 'recoverable';
export type Reporter = (kind: ErrorKind, error: unknown, componentStack?: string) => void;

// React 19 no longer re-throws render errors.
// Pass reporting hooks to the root instead of relying on window.onerror.
export function createAppRoot(container: HTMLElement, report: Reporter): Root {
  return createRoot(container, {
    onCaughtError(error, info) {
      report('caught', error, info.componentStack);
    },
    onUncaughtError(error, info) {
      report('uncaught', error, info.componentStack);
    },
    onRecoverableError(error, info) {
      report('recoverable', error, info.componentStack);
    },
  });
}
```

```tsx
test('caught render errors reach onCaughtError', async () => {
  const report = vi.fn<Reporter>();
  const container = document.createElement('div');
  const root = await act(async () =>
    mount(
      container,
      <ErrorBoundary fallback={<p>Something went wrong</p>}>
        <Broken />
      </ErrorBoundary>,
      report,
    ),
  );
  expect(container.textContent).toBe('Something went wrong');
  expect(report).toHaveBeenCalledWith('caught', expect.any(Error), expect.any(String));
  act(() => root.unmount());
});
```

Two practical notes. First, update your error-reporting SDK before or with React 19. Check that the SDK version you install documents support for these root options. Check also that the SDK does not patch `console.error`. Otherwise caught errors get reported twice. Second, `act` in tests still surfaces uncaught errors to the test. A test that expects an uncaught error must assert that `act` throws.

`onRecoverableError` no longer receives `errorInfo.digest`. Hydration mismatch reports change shape. Update dashboards that group by that field. [createRoot reference](https://react.dev/reference/react-dom/client/createRoot) · [hydrateRoot reference](https://react.dev/reference/react-dom/client/hydrateRoot)

## Stage 7: behavior to check in QA

Some changes are not removals. They change timing or output. Unit tests rarely catch them.

**Suspense commits fallbacks sooner.** When a component suspends, React 19 commits the nearest fallback immediately. It then renders the suspended siblings to warm their requests. Before 19, React rendered the siblings first. Screens with several lazy siblings may flash a fallback where they did not before. An earlier release candidate dropped the sibling rendering entirely. A June 2024 commenter argued that the change reaching that stage showed the team had lost sight of SPA users. The React team added the sibling pre-warming before the stable release. [HN on the React 19 Suspense change](https://news.ycombinator.com/item?id=40710829)

**Strict Mode changed.** During the development double render, `useMemo` and `useCallback` reuse the first result. Ref callbacks now run twice on initial mount in Strict Mode. Code that counted ref calls or allocated resources in ref callbacks will show it. React 19.3 also double-invokes Effects during hydration under Strict Mode. Server-rendered apps that only tested client roots may see new development-only effects.

**`useId` output changed twice.** React 19.1 changed the format from `:r123:` to `«r123»`. React 19.2 changed the prefix to `_r_`. The new IDs are valid in CSS selectors and view transition names. Snapshot tests and any CSS or test selector that matched the old shape will fail. Do not select on generated IDs.

**Transitions in `popstate` are synchronous.** Back-button navigation in client routers may render differently. Test back and forward on your main flows.

## Library compatibility

The library audit decides the schedule. Your own code is usually ready before your dependencies are.

Build a table with one row per dependency that touches React. Record the current version, the first version that supports React 19, the peer range it declares, and whether it uses internals. Group rows into four buckets: ready, upgrade needed, replacement needed, and abandoned.

Peer dependency ranges cause noise before they cause bugs. npm refuses to install when a peer range excludes React 19. A May 2025 commenter who liked shadcn/ui still needed `--legacy-peer-deps` because of React 19. That flag hides every peer conflict, not just the one you checked. Our synthesis: prefer a targeted `overrides` entry in `package.json` for the one package that lags. Add a comment with a link to the upstream issue. Delete the override when the package catches up. [HN on legacy peer deps with React 19](https://news.ycombinator.com/item?id=43908036)

Large vendor SDKs are often the slowest. A May 2026 commenter said Clerk's libraries were the biggest pain every time their team upgraded React. They blamed transitive dependencies and conflicting Stripe library versions. Auth, payments and analytics SDKs bundle their own UI. Check them early. Ask the vendor for a date if no release exists. [HN on vendor SDKs during React upgrades](https://news.ycombinator.com/item?id=48039548)

What to test for each risky library:

- Does it render at all? Mount its main component in a smoke test on React 19.
- Does it read `element.ref`? React 19 warns on access. A warning in the console during the smoke test points at this.
- Does it call `findDOMNode`? The call throws in 19.
- Does it use `defaultProps` on function components? Its defaults silently disappear. Check visible defaults such as sizes and labels.
- Does it ship its own copy of React? Duplicate React instances break hooks. `npm ls react` shows them.

## Worked upgrade plan for a mid-size app

Here is a plan for an assumed app. It is a client-rendered SPA built with Vite and TypeScript. It has about 150,000 lines of TypeScript and 900 components. Forty components are classes. Twelve of those use string refs and three use legacy context. Tests run on Vitest. About 250 older test files use Enzyme. The app uses Redux, a third-party component library, a date picker, a rich text editor, and an error-reporting SDK. Three engineers can spend half their time on the upgrade.

The plan keeps one rule. Every change that also works on React 18.3 lands on 18.3 first. The final version bump then becomes a small pull request. That pull request is also the rollback unit.

**Week 1: inventory and 18.3.**

1. Run the Stage 0 searches. File one ticket per category with counts.
2. Bump to `react@18.3.1`, `react-dom@18.3.1`. Ship it.
3. Add the warning collector in report mode. Publish the warning list as a CI artifact.
4. Build the library table. Open issues upstream for any package without React 19 support.

**Weeks 2 to 4: tests first.**

5. Start the Enzyme migration. Convert by feature folder. Keep the old and new tests side by side until the new ones pass. Delete the Enzyme file in the same pull request that adds its replacement.
6. Replace `react-dom/test-utils` imports with `act` from `react`. Run the act codemod.
7. Drop `react-test-renderer` snapshot tests that duplicate Testing Library coverage. Convert the rest.

**Weeks 2 to 5: app code on 18.3, in parallel.**

8. Run the runtime codemods. Commit each transform separately.
9. Convert the three legacy context providers to `createContext`. Convert the twelve string-ref classes to callback refs.
10. Replace `defaultProps` on function components with default parameters.
11. Replace `findDOMNode` calls in your code. Upgrade or replace libraries that call it.
12. Add `onCaughtError` and `onUncaughtError` reporting through the SDK. Confirm on 18.3 that reports still arrive. The options are ignored there. The goal is that the code path exists before the switch.
13. Switch the warning collector to failing mode once the list is empty.

**Week 6: the bump.**

14. One pull request: `react`, `react-dom`, `@types/react`, `@types/react-dom` to the current 19.x. Run `types-react-codemod`. Fix remaining type errors. Nothing else goes in this pull request.
15. Run the full test suite and the smoke tests for each risky library.
16. Run a manual QA pass on Suspense screens, back-button navigation, and any screen that uses generated IDs.

**Week 7: staged rollout.**

17. Deploy the 19 build to internal users and staff accounts first.
18. Roll out to a fraction of users if your hosting supports it. A SPA can serve two builds behind a cookie or a CDN rule. Watch the uncaught error rate, the caught error rate, and Core Web Vitals for each build.
19. Go to full traffic after a quiet week.

**Week 8 and later: adopt features.**

20. Only now start using 19-only APIs. The next section lists them in a safe order.

The plan is deliberately serial at the bump. Everything before step 14 is reversible without touching React. Everything after step 19 depends on 19. Step 14 is the hinge.

## Rollback plan

A React upgrade has no data migration. Rollback is a code and dependency question. It stays cheap only if you design for it.

**What makes rollback cheap.**

- The version bump pull request contains only package versions, the lockfile, and type fixes. Reverting it restores 18.3.
- All runtime fixes already ran on 18.3 in production. Reverting the bump does not revert them.
- No 19-only API is used yet. `ref` as a prop on a function component, `<Context value>` as a provider, `use`, `useActionState`, `useOptimistic`, `useFormStatus`, and form `action` functions all fail on 18. Keep them out until the soak ends.
- Type fixes that the codemod made are compatible with `@types/react@18` in almost all cases. Braces on ref callbacks and an argument to `useRef` are fine on 18.

**Triggers.** Write them down before the rollout. Examples:

- Uncaught error rate on the 19 build above twice the 18.3 baseline for one hour.
- Any crash in checkout, sign-in or another revenue path that reproduces on 19 and not on 18.3.
- A vendor SDK that fails to load on 19 with no fix in sight.

**Procedure.**

1. Route all traffic back to the 18.3 build at the CDN or feature flag. This takes minutes and needs no deploy.
2. Revert the bump pull request on the main branch. Merge with the normal review.
3. Keep the failing case as a test. Fix it on 18.3 if possible. Otherwise fix it on a branch with the bump applied.
4. Reapply the bump as a new pull request. Do not revert the revert. A fresh pull request gets a fresh review and fresh CI.

**What you cannot roll back.** Once teams start adopting 19-only APIs, the rollback path gets longer every week. Set a date when the 18.3 build is retired. After that date, a 19 regression gets a forward fix.

## Adopting 19.x features incrementally

Adopt features in an order that keeps risk low and value high. Our synthesis follows.

**1. `ref` as a prop.** New components take `ref` directly. Convert `forwardRef` wrappers when you touch them. There is no rush.

```tsx
// Before: const TextInput = forwardRef<HTMLInputElement, Props>((props, ref) => ...)
// After: ref is an ordinary prop on function components in React 19.
type TextInputProps = ComponentProps<'input'> & { label: string };

export function TextInput({ label, id, ref, ...rest }: TextInputProps) {
  const inputId = id ?? label.toLowerCase().replace(/\s+/g, '-');
  return (
    <p>
      <label htmlFor={inputId}>{label}</label>
      <input id={inputId} ref={ref} {...rest} />
    </p>
  );
}
```

**2. `<Context value>` as provider.** Swap `<ThemeContext.Provider>` for `<ThemeContext>` file by file. `Context.Provider` still works.

**3. Actions in one form.** Pick a form with manual `isSubmitting` state and error state. Move it to `useActionState`. Measure the lines removed and the bugs fixed. Use that form as the team's reference.

```tsx
export function SaveName({ save }: { save: SaveFn }) {
  const [result, submit, isPending] = useActionState<SaveResult | null, FormData>(
    async (_previous, formData) => {
      const name = String(formData.get('name') ?? '').trim();
      if (!name) return { ok: false, error: 'Name is required' };
      try {
        await save(name);
        return { ok: true, saved: name };
      } catch {
        return { ok: false, error: 'Could not save. Try again.' };
      }
    },
    null,
  );

  return (
    <form action={submit}>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" defaultValue={result?.ok ? result.saved : ''} />
      <button disabled={isPending}>{isPending ? 'Saving' : 'Save'}</button>
      {result && !result.ok && <p role="alert">{result.error}</p>}
      {result?.ok && <p role="status">Saved {result.saved}</p>}
    </form>
  );
}
```

React resets uncontrolled form fields after a successful action. The `defaultValue` above keeps the saved name visible after the reset. Teams that move forms to Actions hit this reset early. [Forms and Actions](07-forms-and-actions.md) covers it in depth.

**4. React Compiler.** The compiler works on React 17 and later. It is not tied to the 19 upgrade. Our recommendation is still to run it after the 19 upgrade has settled. Turning both on in one release makes failures hard to attribute. Enable the compiler-powered lint rules in `eslint-plugin-react-hooks` first. Fix or exclude the flagged files. Then enable the compiler for one directory.

Recent reports are positive. A June 2026 commenter said the lints flag code the compiler cannot optimize and the compiler leaves that code alone. Incompatible libraries are flagged and excluded. They moved a performance-sensitive project from Preact to React with the compiler and found it faster. Another June 2026 commenter had run the compiler for about a year on a large ecommerce and media site with no major bugs attributed to it. [HN on React Compiler lints and exclusions](https://news.ycombinator.com/item?id=48475554) · [HN on a year of React Compiler in production](https://news.ycombinator.com/item?id=48474089) · [react.dev on incremental compiler adoption](https://react.dev/learn/react-compiler/incremental-adoption)

Details live in [React Compiler and memoization](20-react-compiler-and-memoization.md).

## Upgrade notes for 19.1, 19.2 and 19.3

Minor releases follow semver. They still change output that tests and tooling depend on. Read each release post before you bump.

**React 19.1 (March 2025).** Adds Owner Stacks and `captureOwnerStack` for development builds. Changes the `useId` format to `«r123»`. Owner Stacks help a lot during the upgrade itself. They show which component rendered the one that warns. See [Debugging](19-debugging.md).

**React 19.2 (October 1, 2025).** Adds `<Activity>`, `useEffectEvent`, `cacheSignal`, Performance Tracks and Partial Pre-rendering. Changes the `useId` prefix again, to `_r_`. Batches Suspense reveals during streaming SSR for a short time. Server-rendered pages may reveal content in larger steps. `eslint-plugin-react-hooks` v6 ships alongside 19.2. It uses flat config in its `recommended` preset. Projects on the legacy ESLint config must switch to `recommended-legacy`. Read the [React 19.2 post](https://react.dev/blog/2025/10/01/react-19-2).

**React 19.3 (September 9, 2026).** Adds `<ViewTransition>`, `addTransitionType`, Fragment refs, `use(browser())`, Trusted Types support, and direct `<Context>` rendering in Server Components. Several notable changes affect upgrades:

- Transitions now render independently. A slow transition no longer holds up an unrelated one. Code that accidentally depended on two transitions committing together can now show an intermediate state.
- Strict Mode double-invokes Effects during hydration. Effects that are not idempotent show up in development on server-rendered pages.
- React warns in development when `use` appears to have been called conditionally in a way that unblocked a component.
- React fires `onReset` after it resets a form following a Server Action.
- `defaultValue` on `type="number"` inputs now behaves like other inputs.

Read the [React 19.3 post](https://react.dev/blog/2026/09/09/react-19-3) and the changelog before you bump. Run the warning collector again after each minor. New development warnings are the cheapest signal you will get.

## Security patches are part of the upgrade

On December 3, 2025, React disclosed a critical remote code execution flaw in React Server Components, CVE-2025-55182. Fixes landed in 19.0.1, 19.1.2 and 19.2.1. Follow-up denial-of-service and source exposure issues followed on December 11, 2025. Some of those first fixes were incomplete. Later patches on each line closed them. Apps that do not use a server or an RSC-capable bundler were not affected.

This changes upgrade policy for RSC users. Staying on an old minor is no longer a neutral choice. Each 19.x line receives backported fixes for a time. You still need to take patch releases quickly. A January 2026 commenter, a junior developer at a small company, found a mining script on their server. They believed the attacker used the Next.js RCE they had forgotten to patch. Our synthesis: treat React and framework patch releases like operating system patches. Automate the update pull request. Keep the test suite fast enough to merge it the same day. [HN on an unpatched RSC server](https://news.ycombinator.com/item?id=46634639) · [react.dev on CVE-2025-55182](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)

React Native apps face a similar clock for a different reason. A September 2025 commenter who maintains a large React Native app said the platform supports only two major versions back. Dependencies follow the same window. New OS releases then expose bugs in old versions. Staying put is not an option on that platform. [HN on React Native's support window](https://news.ycombinator.com/item?id=45268757)

[Security](24-security.md) covers the vulnerabilities in detail.

## Failure walkthrough: a blank modal after the bump

**Symptom.** The 19 build passes CI. Staff users report that the "Edit customer" modal opens as an empty grey overlay. No error toast appears. The error dashboard shows a new uncaught error: `findDOMNode is not a function`.

**First question: why did CI pass?** The modal comes from an old transition library. Unit tests mock the modal component. No smoke test mounts the real one. The library audit marked the package "probably fine" because its peer range allowed `>=16.8`.

**Diagnosis.**

1. Reproduce locally on the 19 branch. The overlay renders. The content does not.
2. Read the component stack in the error report. It ends inside the library's `Transition` component.
3. Search the package source in `node_modules` for `findDOMNode`. One hit, in the transition wrapper.
4. Check upstream. A newer major removed `findDOMNode`. It requires a `nodeRef` prop instead.

**Fix.** Upgrade the library. Pass a `nodeRef` created with `useRef` at each call site. Add a smoke test that mounts the real modal with no mocks. Add `findDOMNode` to the Stage 0 search over `node_modules`. Mark every library hit as a blocker in the audit table.

**Second symptom, same release.** The error dashboard shows fewer render errors on the 19 build than on 18.3. That looks like good news. It is not. The SDK had relied on re-thrown errors reaching `window.onerror`. Errors caught by boundaries now go to `console.error`. The SDK never saw them.

**Fix.** Upgrade the SDK to a version with React 19 support. Wire `onCaughtError` and `onUncaughtError` through it. Compare error counts per build for a week. A drop in errors right after an upgrade is a signal to check the reporter before you celebrate.

**Lesson.** The plan above puts the reporter wiring and the library smoke tests before the bump. Both incidents came from skipping those steps.

## Review checklist

- [ ] The app ran on 18.3.1 in production with zero React deprecation warnings in tests.
- [ ] The build uses the new JSX transform. No page loads React from a UMD script.
- [ ] Codemods ran in separate commits. Each transform was reviewed on its own.
- [ ] No `ReactDOM.render`, `hydrate`, `unmountComponentAtNode` or `findDOMNode` remains in app code or dependencies.
- [ ] No function component uses `defaultProps`. Runtime validation that relied on `propTypes` moved to schemas.
- [ ] No test imports `react-dom/test-utils`. Enzyme and `react-test-renderer` are gone or have a dated plan.
- [ ] `@types/react` matches the runtime major. Ref callbacks use block bodies. `useRef` always has an argument.
- [ ] Error reporting uses `onCaughtError` and `onUncaughtError`. Error counts per build were compared after rollout.
- [ ] Every dependency that touches React has a row in the audit table. Overrides have comments and issue links.
- [ ] The version bump pull request contains only versions, the lockfile and type fixes.
- [ ] Rollback triggers and the procedure were written down before rollout.
- [ ] No 19-only API shipped before the soak period ended.
- [ ] RSC apps run a patched 19.x release. Patch updates merge within days.
- [ ] Each later minor got its own pull request, a read of the release post, and a fresh warning report.
