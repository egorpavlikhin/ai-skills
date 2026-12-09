# React 19 in 2026: releases, governance and a reading map

[Back to the guide](index.md)

## How to use this chapter

This chapter orients you before the deeper chapters. It answers four questions. Which React release are you on? What did each 19.x release change for application code? Who governs React now? Which chapter covers each feature in depth?

The chapter keeps feature detail short. Each section points to the chapter that owns the topic. Read this chapter once when you join a React codebase or plan an upgrade. Come back to the reading map at the end when you need a specific feature.

The handbook is an independent synthesis. It draws on the official React release posts and reference docs. It also draws on Hacker News (HN) discussions from practitioners. It is not official React or Meta material. When the text gives a recommendation of its own, it says so.

## The release timeline at a glance

| Date | Release | What it changed for application code |
|---|---|---|
| December 5, 2024 | React 19.0 | Actions and form `action`, `useActionState`, `useFormStatus`, `useOptimistic`, `use()`, ref as a prop, ref cleanup functions, `<Context>` as provider, document metadata and stylesheet support, stable Server Components and Server Functions, removal of long-deprecated APIs |
| February 14, 2025 | Create React App deprecated | New apps should start from a framework or a build tool such as Vite |
| March 28, 2025 | React 19.1 | Owner Stacks for debugging, Suspense and hydration fixes, a new `useId` format |
| October 1, 2025 | React 19.2 | `<Activity>`, `useEffectEvent`, `cacheSignal`, Performance Tracks, Partial Pre-rendering, batched Suspense reveals during streaming SSR, eslint-plugin-react-hooks v6 |
| October 7, 2025 | React Compiler 1.0 | Automatic memoization at build time, compiler-powered lint rules, compiler-enabled starter templates |
| December 3 and 11, 2025 | Security releases | Fixes for the critical RSC remote code execution flaw and follow-up denial of service and source exposure flaws |
| February 24, 2026 | React Foundation launch | React and React Native move from Meta to an independent foundation hosted by the Linux Foundation |
| September 9, 2026 | React 19.3 | `<ViewTransition>`, `addTransitionType`, Fragment refs, `use(browser())`, Trusted Types, `<Context>` rendered directly in Server Components, independent Transitions, Strict Mode effects during hydration |

The current npm version at the time of writing is react 19.3.1. The compiler package is babel-plugin-react-compiler 1.0.0. [react.dev on React 19](https://react.dev/blog/2024/12/05/react-19) · [GitHub on the 19.1.0 release](https://github.com/facebook/react/releases/tag/v19.1.0) · [react.dev on React 19.2](https://react.dev/blog/2025/10/01/react-19-2) · [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

One date needs care. The GitHub release for 19.1.0 is dated March 28, 2025. The later 19.2 post refers to 19.1 as a June release. Use the npm and GitHub date when you reason about dependency ages.

## React 19.0: the new baseline

React 19.0 is the floor for everything else in this handbook. Several of its changes affect almost every component you write.

**Actions.** An Action is an async function that React runs inside a Transition. React tracks its pending state, its errors and its optimistic updates. Forms accept a function in `action`. Buttons accept one in `formAction`. The hooks `useActionState`, `useFormStatus` and `useOptimistic` build on that model. [Forms and Actions](07-forms-and-actions.md) owns the details.

**`use()`.** The `use` API reads a promise or a context during render. Unlike hooks, it may appear after an early return or inside a condition. It suspends while a promise is pending. [Data fetching and server state](06-data-fetching-and-server-state.md) and [Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) explain where the promise should come from.

**Refs got simpler.** Function components receive `ref` as an ordinary prop. `forwardRef` still works but is no longer needed for new code. Ref callbacks may return a cleanup function. [Effects and escape hatches](03-effects-and-escape-hatches.md) covers both.

**Context got shorter.** You render `<ThemeContext value={theme}>` directly. `<ThemeContext.Provider>` still works. [Component design](04-component-design.md) covers context in depth.

**Document metadata and resources.** Components may render `<title>`, `<meta>` and `<link>` tags. React hoists them into the document head. Stylesheets with a `precedence` attribute load before the content that needs them.

**Server Components and Server Functions became stable** for frameworks that implement them. The React APIs are stable. The bundler integration is still framework territory. [Server Components](09-server-components.md) and [Server Functions](10-server-functions.md) own these topics.

**Removals.** React 19 removed `propTypes` checks, `defaultProps` on function components, string refs, legacy context, `ReactDOM.render` and `ReactDOM.hydrate`. TypeScript types changed with them. [Upgrading to React 19](25-upgrading-to-react-19.md) walks through the codemods. [Legacy migration](26-legacy-migration.md) covers the class-era patterns. [react.dev on the React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)

HN reactions at release were mixed. A December 2024 commenter called Actions and the new form hooks likely complexity traps. The same commenter welcomed ref as a prop and `<Context>` as a provider as clear quality-of-life gains. Another commenter in that thread read the shorter provider syntax as a sign that the API was being trimmed down. [HN on Actions as complexity](https://news.ycombinator.com/item?id=42353298) · [HN on the provider shorthand](https://news.ycombinator.com/item?id=42333933)

Our synthesis: treat ref as a prop and `<Context value>` as the default style for all new code. Adopt Actions where you have forms or mutations with pending states. Do not rewrite working forms only to use Actions.

## React 19.1: better debugging and Suspense fixes

React 19.1 changed little for everyday application code. Its biggest addition is Owner Stacks. An Owner Stack lists the components that rendered a given component. It differs from the parent chain in the DOM. The `captureOwnerStack` API returns it in development builds only. Error overlays use it to point at the component that passed the bad props.

The release also improved Suspense boundaries on the client, on the server and during hydration. It changed the `useId` output format to make IDs valid CSS selectors. [Debugging](19-debugging.md) explains how to use Owner Stacks during an investigation. [GitHub on the 19.1.0 release](https://github.com/facebook/react/releases/tag/v19.1.0)

## React 19.2: Activity, Effect Events and profiling

React 19.2 added more application-facing APIs than any release since 19.0.

**`<Activity>`** hides part of the tree without unmounting its state. A hidden Activity unmounts its effects and defers its updates. It keeps the component state and the DOM state. Typical uses are tabs, back navigation and prerendering likely next screens. [Component design](04-component-design.md) covers keeping state. [Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) covers prerendering.

**`useEffectEvent`** separates an event fired from an effect from the effect's dependencies. The effect stops resubscribing when a value it only reads in the event changes. [Effects and escape hatches](03-effects-and-escape-hatches.md) owns this hook.

**`cacheSignal`** tells server code when a `cache()` lifetime ends. Use it to abort work for a render that finished or failed. It applies to Server Components only.

**Performance Tracks** add React tracks to the Chrome DevTools performance panel. One track shows scheduler priorities. Another shows component render and effect work. A February 2026 HN commenter pointed out this addition when an article claimed React lacked timing information in its profiler. [HN on Performance Tracks](https://news.ycombinator.com/item?id=47031482) · [react.dev on React 19.2](https://react.dev/blog/2025/10/01/react-19-2)

**Partial Pre-rendering** lets a server prerender the static shell of a page and resume the dynamic parts later. Frameworks use the new `prerender` and `resume` APIs. Most application teams meet the feature through their framework.

**Batched Suspense reveals in streaming SSR** changed a visible behavior. Server-rendered boundaries now reveal in short batches to match client rendering. React stops batching when the page load approaches the Largest Contentful Paint threshold.

**eslint-plugin-react-hooks v6** ships flat config in its recommended preset. It also offers rules powered by the compiler. Teams on the legacy config switch to `recommended-legacy`.

**The `useId` prefix changed again**, from `«r»` to `_r_`. Snapshot tests that contain generated IDs will change.

## React Compiler 1.0

React Compiler 1.0 shipped on October 7, 2025. It is a build-time tool. It analyzes components and hooks and inserts memoization automatically. It can memoize code after a conditional return. Manual `useMemo` cannot do that. The compiler works with React 17 and later when you add a runtime package for versions before 19. Expo SDK 54 enables it by default. The Vite and Next.js starter templates offer compiler-enabled options. [react.dev on React Compiler 1.0](https://react.dev/blog/2025/10/07/react-compiler-1) · [react.dev on the React Compiler](https://react.dev/learn/react-compiler)

The compiler relies on the Rules of React. Components must be pure during render. Hooks must be called unconditionally. The lint rules flag code that breaks those rules. The compiler skips such code instead of miscompiling it.

HN practitioners in 2026 mostly reported good results. A June 2026 commenter said a moderately large app compiled in under a second with Vite 8. That commenter had removed every manual `memo`, `useMemo` and `useCallback` without problems. Another June 2026 commenter credited three things. Lints flag code the compiler cannot optimize. Non-compliant files can be excluded. Known incompatible libraries are skipped automatically. A skeptic in the same thread worried that hidden memoization would make performance regressions hard to find. [HN on removing manual memoization](https://news.ycombinator.com/item?id=48474937) · [HN on compiler lints and exclusions](https://news.ycombinator.com/item?id=48475554) · [HN on hidden memoization concerns](https://news.ycombinator.com/item?id=48475233)

The compiler moved off Babel during 2026. HN threads in June and September 2026 discussed a Rust port and its native integration in Vite. A September 2026 commenter welcomed dropping Babel from the build after dropping webpack years earlier. [HN on removing Babel from the pipeline](https://news.ycombinator.com/item?id=49572685) · [React Compiler and memoization](20-react-compiler-and-memoization.md)

Our synthesis: enable the compiler on new projects. Roll it out to existing projects behind the lint rules first. Keep manual memoization where a third-party library depends on stable identities until you have tests that prove otherwise.

## The RSC security releases

On December 3, 2025, the React team disclosed CVE-2025-55182. The flaw allowed unauthenticated remote code execution through the payload decoder used by Server Function endpoints. Apps that supported Server Components could be exposed even without any Server Functions of their own. The affected packages were `react-server-dom-webpack`, `react-server-dom-parcel` and `react-server-dom-turbopack`. Fixes landed in 19.0.1, 19.1.2 and 19.2.1. [react.dev on the critical RSC vulnerability](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)

On December 11, 2025, the team disclosed denial of service and source code exposure flaws found while researchers probed the first patch. The post was updated in January 2026 with another denial of service CVE. The complete fixes are 19.0.4, 19.1.5 and 19.2.4. Earlier patch versions are incomplete. Client-only apps without a React server were never affected. [react.dev on the follow-up vulnerabilities](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components)

The HN reaction focused on the RSC model itself. A December 2025 commenter described the flaw as the worst case that critics had predicted since Server Functions appeared. The server had resolved client-supplied module and export names into callable code. Another December 2025 commenter argued that server rendering had been over-adopted. That commenter saw clear value for landing pages and commerce. The same commenter saw little value for logged-in dashboards where a one-time bundle load is acceptable. [HN on the RCE mechanism](https://news.ycombinator.com/item?id=46138157) · [HN on RSC over-adoption](https://news.ycombinator.com/item?id=46240602)

[Security](24-security.md) owns the incident analysis. [Choosing an architecture](11-choosing-an-architecture.md) owns the question of when RSC fits.

## The React Foundation

React announced its intent to form a foundation in October 2025. The React Foundation launched on February 24, 2026. React, React Native and JSX are now owned by the foundation. The Linux Foundation hosts it. Eight platinum members founded it: Amazon, Callstack, Expo, Huawei, Meta, Microsoft, Software Mansion and Vercel. A board with one representative per member governs the foundation. Technical direction stays with the maintainers. A provisional leadership council is defining the technical governance structure. [react.dev on the React Foundation launch](https://react.dev/blog/2026/02/24/the-react-foundation) · [react.dev on the foundation announcement](https://react.dev/blog/2025/10/07/introducing-the-react-foundation)

For application teams the practical effect is small so far. Package names, licenses and release practices are unchanged. Repositories and infrastructure are moving to the foundation over time.

The October 2025 HN thread was more about direction than governance. One commenter welcomed a clear future for React. That commenter had maintained a ClojureScript app on React for ten years with little rewriting. Another commenter blamed Vercel's influence for the growth in server-side complexity. A third commenter listed the concepts a React developer must now know. The list ran from state and effects to Activity, transitions, Server Components and the compiler. The commenter concluded that the API was small but the concept count was not. [HN on long-term stability](https://news.ycombinator.com/item?id=45525656) · [HN on Vercel and RSC complexity](https://news.ycombinator.com/item?id=45525530) · [HN on the concept count](https://news.ycombinator.com/item?id=45527678)

## Create React App is gone

The React team deprecated Create React App on February 14, 2025. CRA had no active maintainers. New installs print a deprecation warning. The team published one more CRA version that works with React 19. The recommended paths are a framework or a build tool such as Vite, Parcel or Rsbuild. Every recommended framework supports client-side rendering and static hosting. [react.dev on sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)

HN agreed on the migration target. Several February 2025 commenters said Vite is the direct replacement for most CRA apps. One team had several CRA apps embedded inside ASP.NET Web Forms pages. They switched to Vite after years of vulnerable transitive packages. Commenters disagreed with the framework-first framing. One cited a survey result that most React developers build single-page apps. [HN on Vite as the replacement](https://news.ycombinator.com/item?id=43057051) · [HN on a CRA to Vite migration](https://news.ycombinator.com/item?id=43056886) · [HN on SPA usage](https://news.ycombinator.com/item?id=43059098)

Our synthesis: a client-only SPA on Vite remains a first-class React architecture in 2026. Pick a framework when you need server rendering, routing integrated with data loading, or Server Components. [Legacy migration](26-legacy-migration.md) covers moving off CRA. [Choosing an architecture](11-choosing-an-architecture.md) gives the decision tests.

## React 19.3: animation, Fragment refs and independent Transitions

React 19.3 shipped on September 9, 2026. It made two experimental APIs stable and added several smaller features. [react.dev on React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

**`<ViewTransition>` and `addTransitionType`** animate elements as they enter, exit, update or move between places. Only updates inside a Transition animate. Urgent updates stay instant. [Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) covers patterns and pitfalls.

**Fragment refs** give you a `FragmentInstance` for the DOM children of a `<Fragment>`. You can add listeners, move focus, observe visibility and scroll a group of nodes without a wrapper element. [Effects and escape hatches](03-effects-and-escape-hatches.md) has a tested example.

**`use(browser())`** from `react-dom` opts a component out of server rendering. On the server the nearest Suspense fallback renders. On the client the component renders normally after hydration. It replaces the "mounted" state flag set in an effect.

**Trusted Types support** stops React from coercing typed values to strings before DOM sinks. Sites that enforce Trusted Types through Content Security Policy now work with React. [Security](24-security.md) covers the setup.

**`<Context>` in Server Components** removes the need for client provider wrappers that only pass a value through. [Server Components](09-server-components.md) covers it.

**Behavior changes** matter for existing apps. Transitions now render independently. A slow Transition no longer holds up unrelated Transitions. Strict Mode now double-invokes effects during hydration, matching client-rendered roots. Resize event updates batch until the next frame. [The rendering model](02-rendering-model.md) explains independent Transitions. [Debugging](19-debugging.md) explains what the new Strict Mode behavior surfaces.

HN discussion of 19.3 was thin at the time of writing. A September 2026 comment about AI hallucinations used a question about the Fragment refs API as its example. Expect AI assistants to be unreliable on 19.3 details for a while. Check the reference docs.

## What practitioners said about the 19.x direction

The HN record from 2025 and 2026 splits along a clear line. Practitioners who use React as a client-side view library mostly praise it. Practitioners who meet React through server-first frameworks are more critical.

**Praise.** A May 2026 commenter in a thread titled "Does anybody like React?" separated React from Next.js and RSC. That commenter found React with Vite pleasant and usually clear about how to achieve a goal. A December 2025 commenter called the core rendering model the reason React cannot be unseated. A January 2026 commenter answered a critique of rerender costs. A rerender is not a repaint, that commenter noted. React usually stays fast unless a component does expensive work during render. A May 2026 commenter recommended trying the compiler because it removes most manual memoization boilerplate. [HN on React with Vite](https://news.ycombinator.com/item?id=48275085) · [HN on the core model](https://news.ycombinator.com/item?id=46144180) · [HN on rerender costs](https://news.ycombinator.com/item?id=46670961) · [HN on trying the compiler](https://news.ycombinator.com/item?id=48274676)

**Criticism.** The most common complaint targets effects. A May 2026 commenter said hooks had not worked out. That commenter argued that the intended role of `useEffect` changed without clear communication. A January 2026 commenter called `useDeferredValue` and `useEffectEvent` workarounds for a weak lifecycle design. A different May 2026 commenter put it bluntly. Raw React is fine, but the server components, state libraries and routers layered on top add overhead. [HN on hooks and effects](https://news.ycombinator.com/item?id=48275605) · [HN on niche hooks](https://news.ycombinator.com/item?id=46667992) · [HN on the layers around React](https://news.ycombinator.com/item?id=48275415)

**A new signal from AI tooling.** By 2026 many React codebases contain AI-generated code. A January 2026 commenter treated `forwardRef` in a fresh React 19 project as a sign of an assistant trained on older code. That observation generalizes. Generated code often follows React 17 and 18 habits. Review it against 19.x idioms. [HN on forwardRef as a tell](https://news.ycombinator.com/item?id=46558387)

Our synthesis: both camps describe real conditions. A client-heavy app with a small team gets most of React's value from components, state, Actions and the compiler. A content site with strict load budgets may benefit from Server Components. That same site pays in operational complexity and a new security surface. Choose per product. Do not choose per trend.

## Decision tests for 19.x features

Use these tests when you plan work on an existing codebase.

1. **Are you below 19.0?** Upgrade first. Every later chapter assumes 19.x. See [Upgrading to React 19](25-upgrading-to-react-19.md).
2. **Do you run Server Components or Server Functions in production?** Confirm that `react-server-dom-*` is at 19.0.4, 19.1.5, 19.2.4 or later. If not, stop and patch.
3. **Do you still use CRA?** Plan a move to Vite or a framework. CRA receives no further fixes.
4. **Do you have forms with hand-written pending and error state?** Consider Actions for new forms. Migrate old ones when you touch them.
5. **Do you have many `useMemo` and `useCallback` calls?** Turn on the compiler lint rules first. Fix the violations. Then enable the compiler.
6. **Do you hide tabs or panels with conditional rendering and lose their state?** Evaluate `<Activity>`.
7. **Do you have effects with suppressed dependency lint warnings?** Look for Effect Events and for effects that should not exist. See [Effects and escape hatches](03-effects-and-escape-hatches.md).
8. **Do you add wrapper `<div>` elements only to hold a ref?** On 19.3, consider a Fragment ref.
9. **Do you set a "mounted" flag in an effect to skip server rendering?** On 19.3, consider `use(browser())`.

## Worked example: one component in 19.x idioms

The following form saves a display name. It uses four 19.0 idioms. The context renders as its own provider. The input receives `ref` as a plain prop. `use` reads the context. `useActionState` owns pending state and the result. The example is small on purpose. [Forms and Actions](07-forms-and-actions.md) treats forms in depth.

```tsx
import { createContext, use, useActionState, type Ref } from 'react';

export type SaveName = (name: string) => Promise<{ ok: true } | { ok: false; error: string }>;

export const ApiContext = createContext<SaveName | null>(null);

type State = { message: string | null; error: string | null };

export function NameInput({ ref, defaultValue }: { ref?: Ref<HTMLInputElement>; defaultValue: string }) {
  return <input ref={ref} name="name" aria-label="Display name" defaultValue={defaultValue} />;
}

export function ProfileName({ initialName }: { initialName: string }) {
  const saveName = use(ApiContext);
  if (!saveName) throw new Error('ProfileName needs an ApiContext value');

  const [state, formAction, isPending] = useActionState<State, FormData>(
    async (_previous, formData) => {
      const name = String(formData.get('name') ?? '').trim();
      if (!name) return { message: null, error: 'Name is required' };
      const result = await saveName(name);
      return result.ok ? { message: `Saved ${name}`, error: null } : { message: null, error: result.error };
    },
    { message: null, error: null },
  );

  return (
    <form action={formAction}>
      <NameInput defaultValue={initialName} />
      <button disabled={isPending}>{isPending ? 'Saving' : 'Save'}</button>
      {state.error && <p role="alert">{state.error}</p>}
      {state.message && <p role="status">{state.message}</p>}
    </form>
  );
}
```

A test renders the form inside `<ApiContext value={saveName}>`. It types a name and submits. It then asserts on the status message and on the call to the fake API. A second test submits an empty name and checks that the API was never called.

```tsx
test('saves through the Action and reports the result', async () => {
  const saveName: SaveName = vi.fn(async () => ({ ok: true as const }));
  render(
    <ApiContext value={saveName}>
      <ProfileName initialName="Ada" />
    </ApiContext>,
  );
  const input = screen.getByLabelText('Display name');
  await userEvent.clear(input);
  await userEvent.type(input, 'Grace');
  await userEvent.click(screen.getByRole('button', { name: 'Save' }));
  expect(await screen.findByRole('status')).toHaveTextContent('Saved Grace');
  expect(saveName).toHaveBeenCalledWith('Grace');
});
```

Compare this with the React 18 version of the same form. That version needed `forwardRef` around the input. It needed `ApiContext.Provider`. It needed three `useState` calls for pending, error and message. It needed an `onSubmit` handler that called `preventDefault`. The 19.x version has fewer moving parts. Its main cost is a new concept: the Action. The Action runs inside a Transition. Its state updates follow Transition rules. [The rendering model](02-rendering-model.md) explains those rules.

## Failure walkthrough: an upgrade that kept the old habits

A team upgraded a CRA app to React 19.2 and Vite in one sprint. The tests passed. Three weeks later they found these problems during a review.

**Symptom one.** New components still used `forwardRef` and `Context.Provider`. An AI assistant had generated them from older examples. Nothing broke. The code was simply longer than needed and mixed two styles. The fix was a lint rule and a codemod pass. The team also added a short "React 19 idioms" note to the repository's agent instructions.

**Symptom two.** A dashboard flickered on first load. It displayed a total of zero before the real total appeared. The cause was a chain of effects that copied props into state. React 19 did not cause this bug. The old app had the same flicker. A redesign had moved the total above the fold and made the stale frame visible. [Effects and escape hatches](03-effects-and-escape-hatches.md) walks through the same refactor.

**Symptom three.** Snapshot tests failed on every run after the upgrade. The `useId` format had changed twice between 19.0 and 19.2. The fix was to stop asserting on generated IDs. Tests now query by role and label instead.

**Symptom four.** The app used a framework template with Server Components for its marketing pages. That template pinned `react-server-dom-webpack` to an early 19.2 patch. The December 2025 advisories applied. The team upgraded to the fixed versions and added a dependency check to CI. [Dependencies and supply chain](22-dependencies-and-supply-chain.md) covers that control.

The lesson: an upgrade that compiles is not the same as an upgrade that adopts the release. Budget a review pass for idioms, Strict Mode findings and security advisories.

## Where to read next

| If you need to | Read |
|---|---|
| Understand render, commit, keys, batching and transitions | [The rendering model](02-rendering-model.md) |
| Remove unnecessary effects or use `useEffectEvent`, refs and Fragment refs | [Effects and escape hatches](03-effects-and-escape-hatches.md) |
| Design components, context, custom hooks and `<Activity>` | [Component design](04-component-design.md) |
| Decide where state lives and which state library fits | [State design](05-state-design.md) |
| Fetch and cache server data | [Data fetching and server state](06-data-fetching-and-server-state.md) |
| Build forms with Actions and `useActionState` | [Forms and Actions](07-forms-and-actions.md) |
| Use Suspense, streaming, `<ViewTransition>` and `use(browser())` | [Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) |
| Adopt Server Components | [Server Components](09-server-components.md) |
| Write safe Server Functions | [Server Functions](10-server-functions.md) |
| Choose between an SPA, a framework, an MPA or islands | [Choosing an architecture](11-choosing-an-architecture.md) |
| Work with Next.js | [Next.js](12-nextjs.md) |
| Work with React Router or Remix | [React Router and Remix](13-react-router-and-remix.md) |
| Build a Vite SPA or use TanStack, Waku, Astro or Expo | [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md) |
| Pick a styling approach | [Styling](15-styling.md) |
| Make the UI accessible | [Accessibility](16-accessibility.md) |
| Type components, refs and Actions | [TypeScript](17-typescript.md) |
| Test components, Actions and Suspense | [Testing](18-testing.md) |
| Use DevTools, Performance Tracks and Owner Stacks | [Debugging](19-debugging.md) |
| Adopt the React Compiler | [React Compiler and memoization](20-react-compiler-and-memoization.md) |
| Measure and fix performance | [Performance](21-performance.md) |
| Control npm risk | [Dependencies and supply chain](22-dependencies-and-supply-chain.md) |
| Build and deploy | [Build and delivery](23-build-and-delivery.md) |
| Secure the app, including RSC advisories and Trusted Types | [Security](24-security.md) |
| Upgrade from React 18 | [Upgrading to React 19](25-upgrading-to-react-19.md) |
| Migrate class components or CRA | [Legacy migration](26-legacy-migration.md) |
| Compare React with Solid, Svelte, Vue, Angular or htmx | [React and its alternatives](27-react-and-its-alternatives.md) |
| See a full project from requirements to release | [Case study: field service app](28-case-study-field-service-app.md) |
| Practise incident response | [Tabletop exercises](29-tabletop-exercises.md) |
| Practise design and code review | [Review casebook](30-review-casebook.md) |

## Review checklist

- The app runs React 19.x. The team knows which minor version and why.
- Any `react-server-dom-*` package is at a fully patched version.
- CRA is gone or scheduled for removal.
- New code uses ref as a prop and `<Context value>`. A lint rule or review note enforces both.
- eslint-plugin-react-hooks is on v6 or later with the recommended preset.
- The compiler is enabled, or the team has a dated plan and a reason to wait.
- Strict Mode wraps the root in development.
- Tests query by role and label. They do not assert on `useId` output.
- AI-generated React code is reviewed against 19.x idioms before merge.
- The team knows which chapter of this handbook owns each feature it plans to adopt.
