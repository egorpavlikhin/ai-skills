# The React engineering handbook

This handbook turns practitioner discussions on Hacker News into worked designs, failure analyses, test cases and migration plans for React. It centers on React 19 and current practice. That means Actions and forms, Server Components and Server Functions, the React Compiler, ref as a prop, `<Activity>`, `useEffectEvent` and the React 19.3 additions. Older patterns such as class components appear only in the migration chapter.

Start with the volume that matches the decision you face. The foundation chapters give the shortest route through the model. The casebooks show how several decisions interact during a real project or incident.

Each chapter cites individual Hacker News comments by permalink. A comment is one practitioner's report and not a consensus. Version-sensitive claims link to official documentation. Where a chapter gives a recommendation that no single source makes, the chapter marks it as the handbook's synthesis. This handbook is an independent work. It is not official React, Meta or React Foundation material.

## Snapshot

- Source: the Hugging Face dataset `adhikasp/hackernews` at revision `9370e02299cd6246991e68296afff499106468bc`.
- Latest comment in the snapshot: 2026-12-08 21:29 UTC.
- React version at the snapshot: 19.3 (released September 9, 2026). React Compiler 1.0.

## Volume I | Foundations

- [@01-react-19-overview.md](01-react-19-overview.md) — What React 19.0 to 19.3 and the Compiler changed, and where each feature is covered.
- [@02-rendering-model.md](02-rendering-model.md) — Render and commit, reconciliation, keys, purity, Strict Mode, batching and transitions.
- [@03-effects-and-escape-hatches.md](03-effects-and-escape-hatches.md) — Effects and when not to use them, `useEffectEvent`, refs, Fragment refs and external stores.
- [@04-component-design.md](04-component-design.md) — Composition, context, custom hooks, headless and compound components, `<Activity>`.
- [@05-state-design.md](05-state-design.md) — Local, derived, reducer and URL state, context costs, state libraries and signals.

## Volume II | Data, forms and async UI

- [@06-data-fetching-and-server-state.md](06-data-fetching-and-server-state.md) — Fetching, TanStack Query and other caches, router loaders, `use()` and invalidation.
- [@07-forms-and-actions.md](07-forms-and-actions.md) — Actions, `useActionState`, `useFormStatus`, `useOptimistic`, validation and progressive enhancement.
- [@08-suspense-transitions-and-streaming.md](08-suspense-transitions-and-streaming.md) — Suspense boundaries, streaming, error boundaries, `<ViewTransition>` and pre-rendering.

## Volume III | Server Components and frameworks

- [@09-server-components.md](09-server-components.md) — The Server Components model, client boundaries, serialization and caching.
- [@10-server-functions.md](10-server-functions.md) — Server Functions as public endpoints, validation, authorization and revalidation.
- [@11-choosing-an-architecture.md](11-choosing-an-architecture.md) — Server Components or a client SPA, Next.js or Vite plus a router, islands and server HTML.
- [@12-nextjs.md](12-nextjs.md) — The App Router, the caching model across versions, proxy, self-hosting and upgrade churn.
- [@13-react-router-and-remix.md](13-react-router-and-remix.md) — React Router v8 modes, loaders and actions, framework mode, and the Remix history.
- [@14-vite-spas-tanstack-and-other-frameworks.md](14-vite-spas-tanstack-and-other-frameworks.md) — Vite SPAs, TanStack Router and Start, Waku, Astro islands and React Native.

## Volume IV | UI quality and types

- [@15-styling.md](15-styling.md) — CSS Modules, Tailwind, CSS-in-JS and Server Components, design systems and headless kits.
- [@16-accessibility.md](16-accessibility.md) — Semantic HTML, focus management, accessible forms, live regions and accessibility tests.
- [@17-typescript.md](17-typescript.md) — Props, refs, generics, discriminated unions, typed Actions and React 19 type changes.

## Volume V | Testing, debugging and performance

- [@18-testing.md](18-testing.md) — React Testing Library, Vitest, MSW and Playwright, and what to test at which level.
- [@19-debugging.md](19-debugging.md) — DevTools, the Profiler, Performance Tracks, hydration errors and error reporting.
- [@20-react-compiler-and-memoization.md](20-react-compiler-and-memoization.md) — What the Compiler does, manual memoization after the Compiler, and adoption.
- [@21-performance.md](21-performance.md) — Measurement, re-render costs, virtualization, bundle size, streaming and INP.

## Volume VI | Dependencies, delivery and security

- [@22-dependencies-and-supply-chain.md](22-dependencies-and-supply-chain.md) — npm supply-chain risk, install scripts, lockfiles, release-age gates and a response runbook.
- [@23-build-and-delivery.md](23-build-and-delivery.md) — Vite and other bundlers, environment variables, hosting, CDN caching and deploy skew.
- [@24-security.md](24-security.md) — XSS sinks, Trusted Types, Server Function exposure and the 2025 Server Components vulnerabilities.

## Volume VII | Modernization and platform choices

- [@25-upgrading-to-react-19.md](25-upgrading-to-react-19.md) — A staged React 18 to 19 upgrade with codemods, type changes and rollback.
- [@26-legacy-migration.md](26-legacy-migration.md) — Class components to hooks, legacy context, HOCs and render props, Enzyme and CRA migration.
- [@27-react-and-its-alternatives.md](27-react-and-its-alternatives.md) — When React fits, and how Preact, Solid, Svelte, Vue and htmx compare.

## Volume VIII | Casebooks

- [@28-case-study-field-service-app.md](28-case-study-field-service-app.md) — One field-service application from requirements to release and its first incident.
- [@29-tabletop-exercises.md](29-tabletop-exercises.md) — Incident and recovery exercises for React teams.
- [@30-review-casebook.md](30-review-casebook.md) — Worked design and code review cases.

## Reading paths

### Start a new React application

1. [@11-choosing-an-architecture.md](11-choosing-an-architecture.md) to pick a rendering model and framework.
2. [@01-react-19-overview.md](01-react-19-overview.md) for the current feature set.
3. The framework chapter you chose: [@12-nextjs.md](12-nextjs.md), [@13-react-router-and-remix.md](13-react-router-and-remix.md) or [@14-vite-spas-tanstack-and-other-frameworks.md](14-vite-spas-tanstack-and-other-frameworks.md).
4. [@06-data-fetching-and-server-state.md](06-data-fetching-and-server-state.md) and [@07-forms-and-actions.md](07-forms-and-actions.md).
5. [@22-dependencies-and-supply-chain.md](22-dependencies-and-supply-chain.md) and [@23-build-and-delivery.md](23-build-and-delivery.md) before the first release.

### Upgrade an existing application to React 19

1. [@25-upgrading-to-react-19.md](25-upgrading-to-react-19.md) for the staged plan.
2. [@26-legacy-migration.md](26-legacy-migration.md) when the code still has class components, legacy context or CRA.
3. [@20-react-compiler-and-memoization.md](20-react-compiler-and-memoization.md) to adopt the Compiler after the upgrade.
4. [@18-testing.md](18-testing.md) to build the safety net first.

### Fix a slow screen

1. [@19-debugging.md](19-debugging.md) to profile and find the cause.
2. [@21-performance.md](21-performance.md) for the fix that matches the cause.
3. [@20-react-compiler-and-memoization.md](20-react-compiler-and-memoization.md) when the cause is re-rendering.
4. [@02-rendering-model.md](02-rendering-model.md) when the profile does not match your mental model.

### Build or review a form

1. [@07-forms-and-actions.md](07-forms-and-actions.md) for Actions, pending state and validation.
2. [@10-server-functions.md](10-server-functions.md) when the form posts to a Server Function.
3. [@16-accessibility.md](16-accessibility.md) for labels, errors and focus.
4. [@30-review-casebook.md](30-review-casebook.md) for worked review findings.

### Adopt Server Components

1. [@09-server-components.md](09-server-components.md) for the model and the client boundary.
2. [@10-server-functions.md](10-server-functions.md) and [@24-security.md](24-security.md) before you expose a mutation.
3. [@08-suspense-transitions-and-streaming.md](08-suspense-transitions-and-streaming.md) for loading states and streaming.
4. [@12-nextjs.md](12-nextjs.md) or [@13-react-router-and-remix.md](13-react-router-and-remix.md) for the framework details.

### Fix a hydration error

1. [@19-debugging.md](19-debugging.md) for the diagnosis walkthrough.
2. [@08-suspense-transitions-and-streaming.md](08-suspense-transitions-and-streaming.md) for `use(browser())` and client-only content.
3. [@29-tabletop-exercises.md](29-tabletop-exercises.md) for the production hydration exercise.

### Choose state management

1. [@05-state-design.md](05-state-design.md) for the state taxonomy and library choice.
2. [@06-data-fetching-and-server-state.md](06-data-fetching-and-server-state.md) for server data that does not belong in a client store.
3. [@04-component-design.md](04-component-design.md) for context and composition.

### Respond to a security advisory or a compromised package

1. [@24-security.md](24-security.md) for the React-specific risks and the incident walkthrough.
2. [@22-dependencies-and-supply-chain.md](22-dependencies-and-supply-chain.md) for the dependency runbook.
3. [@29-tabletop-exercises.md](29-tabletop-exercises.md) to rehearse the response.

### Write tests for a React feature

1. [@18-testing.md](18-testing.md) for the levels and tools.
2. [@16-accessibility.md](16-accessibility.md) for role-based queries and accessibility checks.
3. [@28-case-study-field-service-app.md](28-case-study-field-service-app.md) for a complete test plan.
