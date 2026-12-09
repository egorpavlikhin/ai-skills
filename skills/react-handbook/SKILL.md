---
name: react-handbook
description: Practical React 19 engineering guidance. It cites 575 Hacker News comments, mostly from 2025 and 2026, chosen from 117,519 candidates, and checks version-sensitive claims against react.dev and framework docs. Use when designing, reviewing or debugging React components, state, effects, data fetching and server-state caches, forms with Actions (useActionState, useOptimistic, useFormStatus), Suspense and streaming, Server Components and Server Functions, Next.js, React Router or Vite SPAs, styling, accessibility, TypeScript types, tests with React Testing Library, Vitest or Playwright, hydration errors, the React Compiler and memoization, performance, npm supply-chain risk, builds and deploys, React security, upgrading to React 19, or migrating class components and Create React App.
---

# React handbook

This skill holds a handbook of 30 chapters in `references/`. It centers on React 19.3 and current practice. Each chapter gives decision tests, worked examples and a review checklist. Each claim links to the Hacker News comment or the documentation it comes from.

## How to use this skill

1. Find the chapter that matches the task in the table below. Read only that chapter first.
2. Read a second chapter only when the first chapter points to it or the task crosses a boundary.
3. When you review code, use the checklist at the end of the chapter. For worked review findings, read `references/30-review-casebook.md`.
4. Write new code with React 19 idioms: function components, ref as a prop, `<Context value>` and Actions. Use class components and legacy APIs only when you migrate old code with `references/26-legacy-migration.md`.
5. Verify version-specific behavior against current documentation. The chapters describe React 19.3, Next.js 16 and React Router v8 as of December 2026.
6. Treat a Hacker News comment as one practitioner's report. A comment does not show industry consensus.

For reading paths across several chapters, read `references/index.md`.

## Chapters

| Task | Chapter |
| --- | --- |
| What changed in React 19.0 to 19.3 and the Compiler | `references/01-react-19-overview.md` |
| Render and commit, keys, purity, Strict Mode, transitions | `references/02-rendering-model.md` |
| Effects, `useEffectEvent`, refs, Fragment refs, external stores | `references/03-effects-and-escape-hatches.md` |
| Composition, context, custom hooks, headless components, `<Activity>` | `references/04-component-design.md` |
| Where state lives, reducers, URL state, state libraries, signals | `references/05-state-design.md` |
| Data fetching, TanStack Query, loaders, `use()`, cache invalidation | `references/06-data-fetching-and-server-state.md` |
| Forms, Actions, `useActionState`, `useOptimistic`, validation | `references/07-forms-and-actions.md` |
| Suspense, streaming SSR, error boundaries, `<ViewTransition>` | `references/08-suspense-transitions-and-streaming.md` |
| Server Components, `'use client'` boundaries, serialization | `references/09-server-components.md` |
| Server Functions, `'use server'`, authorization, revalidation | `references/10-server-functions.md` |
| RSC or SPA, Next.js or Vite plus a router, islands | `references/11-choosing-an-architecture.md` |
| Next.js App Router, caching, proxy, self-hosting | `references/12-nextjs.md` |
| React Router modes, loaders and actions, Remix | `references/13-react-router-and-remix.md` |
| Vite SPAs, TanStack Router and Start, Astro, React Native | `references/14-vite-spas-tanstack-and-other-frameworks.md` |
| CSS Modules, Tailwind, CSS-in-JS, design systems, shadcn/ui | `references/15-styling.md` |
| Semantic HTML, focus, accessible forms, accessibility tests | `references/16-accessibility.md` |
| Props, refs, generics and React 19 type changes | `references/17-typescript.md` |
| React Testing Library, Vitest, MSW, Playwright | `references/18-testing.md` |
| DevTools, Profiler, hydration errors, error reporting | `references/19-debugging.md` |
| React Compiler, `memo`, `useMemo`, `useCallback` | `references/20-react-compiler-and-memoization.md` |
| Measuring, re-renders, virtualization, bundle size, INP | `references/21-performance.md` |
| npm supply-chain risk, lockfiles, release-age gates | `references/22-dependencies-and-supply-chain.md` |
| Bundlers, environment variables, hosting, deploy skew | `references/23-build-and-delivery.md` |
| XSS, Trusted Types, Server Function exposure, RSC CVEs | `references/24-security.md` |
| React 18 to 19 upgrade, codemods, rollback | `references/25-upgrading-to-react-19.md` |
| Class components to hooks, legacy context, Enzyme, CRA | `references/26-legacy-migration.md` |
| React compared with Preact, Solid, Svelte, Vue and htmx | `references/27-react-and-its-alternatives.md` |
| One application from requirements to release | `references/28-case-study-field-service-app.md` |
| Incident and recovery exercises | `references/29-tabletop-exercises.md` |
| Worked design and code review cases | `references/30-review-casebook.md` |
