# Styling React applications

[Back to the guide](index.md)

## What this chapter decides

Styling choices look cosmetic. They are not. The styling approach decides how CSS reaches the browser. It decides whether styles exist before JavaScript runs, and whether the server can stream HTML that already looks right. It also decides how a design system is shared and how much of your component library you own.

This chapter covers six families of approach. They are plain CSS with CSS Modules, Tailwind CSS v4, runtime CSS-in-JS, zero-runtime CSS-in-TypeScript, React 19's built-in `<link>` and `<style>` handling, and copy-in component kits such as shadcn/ui on top of headless primitives. Each one fits under stated conditions. The decision tests near the end turn those conditions into questions you can answer about your own project.

Accessibility of the components you style is covered in [Accessibility](16-accessibility.md). Typing variant props is covered in [TypeScript](17-typescript.md). Bundle and CSS delivery costs come back in [Performance](21-performance.md) and [Build and delivery](23-build-and-delivery.md).

## The constraint that changed the field

For most of React's history the styling debate was about authoring ergonomics. Server rendering changed the question. A style that is generated while a component renders only exists after that component runs. On a client-only single-page app that cost is small. On a server that streams HTML in chunks, the server must also collect those generated styles and flush them in the right order. With React Server Components, some components never run in the browser at all.

A January 2026 commenter argued that Tailwind's rise tracked this shift more than any love of utility classes. Libraries such as MUI's original styling engine, styled-components and Emotion generate styles at runtime. That works in a pure SPA but adds friction for SSR, streaming and first paint. Build-time CSS removes the coupling between rendering and styling. [HN on build-time styling and SSR](https://news.ycombinator.com/item?id=46572662)

The React team says the same thing in its own docs. The `useInsertionEffect` reference states that runtime `<style>` injection makes the browser recalculate styles more often and can be slow at the wrong point in the lifecycle. The recommendation is static CSS files for static styles and inline styles for dynamic values. [react.dev on useInsertionEffect](https://react.dev/reference/react/useInsertionEffect)

Large teams have acted on that advice. In November 2026 GitHub reported a three-year migration of github.com from CSS-in-JS to CSS Modules. The team measured 55% less server rendering time and 25% faster component initialization in its Primer design system. Linear published a migration from styled-components to StyleX in 2026. Its stated trigger was a performance regression after the React 18 upgrade, where concurrent rendering and runtime style injection interacted badly. [InfoQ on GitHub's CSS Modules migration](https://www.infoq.com/news/2026/11/github-css-migration/) · [Linear on moving to StyleX](https://linear.app/now/styling-linear-for-the-future-stylex)

Not everyone accepts the performance argument. An October 2025 commenter ran a large SPA with server rendering and CSS-in-JS and reported good Core Web Vitals. That is a fair data point. Runtime styling cost scales with the number of styled components rendered per interaction and with how often their dynamic props change. A dashboard with a few hundred styled nodes may never notice. A page that mounts thousands of styled rows on every filter change will. [HN on a fast SPA with CSS-in-JS](https://news.ycombinator.com/item?id=45767214)

Our synthesis: for new React 19 work, prefer styling that compiles to static CSS files. Treat runtime CSS-in-JS as something you keep and contain in existing code, not something you choose for a new codebase.

## CSS Modules: the low-risk default

A CSS Module is an ordinary CSS file whose class names the bundler rewrites to unique names. Vite, Next.js, webpack, Turbopack, Parcel, esbuild and Rspack all support the `*.module.css` convention without extra setup. The CSS inside is just CSS. It supports pseudo-classes, media queries, container queries and everything else the platform adds. [Vite on CSS Modules](https://vite.dev/guide/features#css-modules)

CSS Modules solve one problem well. Class names in plain CSS are global. Any file can change what a class means for every other file. Teams first answered that with naming conventions such as BEM. CSS Modules enforce the same isolation at build time. Native `@scope` may eventually do the same in the browser.

Several 2026 commenters who left Tailwind landed on CSS Modules. One wrote in May 2026 that modules are the simpler answer to the cascade problem. Modules avoid long class attributes. They also keep normal DevTools workflows, where you can edit a rule live and see every element it affects. [HN on CSS Modules and DevTools](https://news.ycombinator.com/item?id=48161514)

CSS Modules have a limit you should know. Isolation applies to selectors. Inherited properties such as `color`, `font` and `line-height` still cascade from parents into children. A 2025 commenter noted that modules gloss over this. A component that looks right in Storybook can look wrong inside a parent that sets `color`. Set the inherited properties a component depends on, or read them from custom properties on purpose. [HN on inheritance through CSS Modules](https://news.ycombinator.com/item?id=43238130)

### Worked example: a button with a closed variant API

The component below exposes `variant` and `size` as props. It does not accept `className`. That is a deliberate choice for a design-system primitive. Callers who need spacing around the button wrap it in a layout element. Callers who need a new look ask for a new variant.

```css
/* Button.module.css */
.button {
  font: inherit;
  padding: 0.5rem 1rem;
  border-radius: var(--radius-control, 6px);
  border: 1px solid transparent;
}
.primary {
  background: var(--color-accent);
  color: var(--color-on-accent);
}
.secondary {
  background: transparent;
  border-color: var(--color-border);
  color: var(--color-text);
}
.small {
  padding: 0.25rem 0.5rem;
}
/* State comes from the DOM, not from a prop. */
.button:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}
.button[aria-disabled='true'] {
  opacity: 0.6;
  cursor: not-allowed;
}
```

```tsx
import type { ComponentProps } from 'react';
import styles from './Button.module.css';

type Variant = 'primary' | 'secondary';
type Size = 'medium' | 'small';

type ButtonProps = Omit<ComponentProps<'button'>, 'className'> & {
  variant?: Variant;
  size?: Size;
};

export function Button({ variant = 'primary', size = 'medium', type = 'button', ...rest }: ButtonProps) {
  const className = [styles.button, styles[variant], size === 'small' ? styles.small : undefined]
    .filter(Boolean)
    .join(' ');
  return <button type={type} className={className} data-variant={variant} {...rest} />;
}
```

Three details matter. Interaction states such as `:focus-visible` and `[aria-disabled='true']` are selected from the DOM. The component does not need an `isFocused` prop. Colors come from custom properties. A theme can change them at any ancestor without touching the component. And `type` defaults to `button`. That default prevents an accidental form submit. Vite and Next.js ship the `*.module.css` type declaration. A standalone project needs a one-line `declare module` file.

## Tailwind CSS v4

Tailwind generates single-purpose classes from the class names it finds in your source files. Version 4.0 shipped in January 2025. It moved configuration from a JavaScript file into CSS through an `@theme` block. It also exposed every design token as a native CSS custom property and adopted cascade layers, `@property` and `color-mix()`. The current 4.x line targets Chrome 111, Safari 16.4 and Firefox 128. Teams that must support older browsers should stay on v3.4 or choose another approach. [Tailwind on v4.0](https://tailwindcss.com/blog/tailwindcss-v4) · [Tailwind browser compatibility](https://tailwindcss.com/docs/compatibility)

The move to native variables won over some critics. A January 2025 commenter who had opposed Tailwind praised v4 for letting plain CSS files read the theme through variables. That makes a mixed codebase practical. Most components can use utilities while one complex widget uses a normal stylesheet against the same tokens. [HN on v4 theme variables](https://news.ycombinator.com/item?id=42800286)

```css
/* app.css */
@import 'tailwindcss';

@theme {
  --color-accent: oklch(0.55 0.15 250);
  --color-on-accent: oklch(0.98 0 0);
  --color-border: oklch(0.85 0 0);
  --radius-control: 6px;
}

/* Tokens that switch at runtime (dark mode, per-tenant brand) need `inline`
   or a reference to a variable that you redefine under a selector. */
@theme inline {
  --color-fg: var(--fg);
  --color-muted: var(--muted);
}
:root { --fg: oklch(0.2 0 0); --muted: oklch(0.95 0 0); }
.dark { --fg: oklch(0.95 0 0); --muted: oklch(0.25 0 0); }
```

The `inline` keyword is where upgrades go wrong. An April 2026 commenter lost two days to it. Without `inline`, a token that points at another variable is resolved in the wrong place. Dark mode then stops flipping with no error. The official upgrade tool did not catch the pattern for them. When you migrate from v3, test theme switching by hand before you ship. [HN on the @theme inline gotcha](https://news.ycombinator.com/item?id=47875495)

### The debate, reduced to conditions

Tailwind threads on HN run to hundreds of comments. Most of the heat is about taste. The technical claims are fewer and they repeat.

The case for Tailwind rests on locality and shared vocabulary. A January 2025 commenter listed the benefits as no class naming, styles visible in the markup, one naming standard across the team, no dead CSS to clean up, media queries inline, and no risk of breaking another page by editing a class. A May 2026 commenter with twenty years of CSS said global class names had been a constant pain on teams. [HN on Tailwind benefits](https://news.ycombinator.com/item?id=42802381) · [HN on global class pain](https://news.ycombinator.com/item?id=48164351)

The case against rests on readability, semantics and drift. A January 2025 commenter quoted a single class attribute from the Tailwind homepage that ran to a dozen pseudo-element utilities. A May 2026 commenter who teaches accessible markup argued that Tailwind invites authors to think in boxes first and meaning second. An August 2026 commenter put the team-scale risk plainly. Tailwind trades cascade complexity for design drift across teams. [HN on long class strings](https://news.ycombinator.com/item?id=42802640) · [HN on markup order](https://news.ycombinator.com/item?id=48160046) · [HN on design drift](https://news.ycombinator.com/item?id=49143437)

A middle view showed up in both camps. A July 2025 commenter concluded that people like Tailwind for its design system more than for its syntax. A May 2026 commenter said the thing worth sharing across components is variables, not styles. Both points suggest the same practice. Put the tokens in one place and keep component styles local. Tailwind, CSS Modules and zero-runtime tools can all do that. [HN on Tailwind as a design system](https://news.ycombinator.com/item?id=44649680) · [HN on sharing variables](https://news.ycombinator.com/item?id=48162330)

The handbook's recommendation: Tailwind is reasonable when the team agrees to three rules. Components wrap repeated utility sets so the same twenty classes do not appear in fifty places. Tokens live in `@theme`, and arbitrary values such as `p-[13px]` need a reason in review. Semantic elements come before utilities.

### Class conflicts and `tailwind-merge`

Tailwind has one sharp edge that matters for component APIs. When an element carries `text-red-500 text-green-500`, the winner is whichever rule appears later in the generated stylesheet. The order in the attribute does not matter. An August 2026 commenter called this the place where Tailwind's locality promise breaks. Components that accept a `className` override then need `tailwind-merge` at runtime to drop the losing class. [HN on cascade order and tailwind-merge](https://news.ycombinator.com/item?id=49142403)

A reply in the same thread argued you rarely need the merge step. Outside callers should change layout through a wrapper or a named variant. Internal styles should not be overridable piecemeal. The `class-variance-authority` library is a common way to turn variant props into class strings. [HN on avoiding tailwind-merge](https://news.ycombinator.com/item?id=49142735)

The same idea works without any library. A typed map of complete class strings keeps the Tailwind scanner happy and gives callers a closed set of choices.

```tsx
import type { ComponentProps } from 'react';

// Complete literal strings. The scanner reads source text, so never build `bg-${color}-600`.
const base =
  'inline-flex items-center gap-2 rounded-md font-medium focus-visible:outline-2 focus-visible:outline-offset-2 aria-disabled:opacity-60';

const variants = {
  primary: 'bg-accent text-on-accent hover:bg-accent/90',
  secondary: 'border border-border bg-transparent text-fg hover:bg-muted',
  danger: 'bg-red-600 text-white hover:bg-red-700',
} satisfies Record<string, string>;

const sizes = {
  md: 'h-9 px-4 text-sm',
  sm: 'h-7 px-2 text-xs',
} satisfies Record<string, string>;

export type TwButtonProps = Omit<ComponentProps<'button'>, 'className'> & {
  variant?: keyof typeof variants;
  size?: keyof typeof sizes;
};

export function twButtonClasses(variant: keyof typeof variants = 'primary', size: keyof typeof sizes = 'md') {
  return `${base} ${variants[variant]} ${sizes[size]}`;
}

export function TwButton({ variant, size, type = 'button', ...rest }: TwButtonProps) {
  return <button type={type} className={twButtonClasses(variant, size)} {...rest} />;
}
```

`satisfies` checks that every entry is a string. It keeps the literal keys for `keyof typeof variants`. If you must accept `className`, merge it with `tailwind-merge` in exactly one helper. Do not concatenate strings in each component.

### Tailwind as a dependency

Tailwind Labs laid off most of its engineering team in January 2026 after AI tools cut traffic to its paid templates. In September 2026 the company announced it was joining Shopify. Shopify said it would keep the framework maintained. For a team choosing Tailwind, the practical lesson is about exit cost. A codebase with utilities in every component is expensive to move off. Keeping utilities behind your own components limits the blast radius. [Tailwind on joining Shopify](https://tailwindcss.com/blog/tailwind-is-joining-shopify)

## Runtime CSS-in-JS and Server Components

Runtime CSS-in-JS means libraries such as styled-components and Emotion that turn style objects or template literals into CSS while components render. For years these libraries depended on React context for theming and style collection. Server Components have no context. styled-components used context heavily and needed a new design to work in RSC.

styled-components entered maintenance mode in March 2025. The maintainer's note cited the missing context API in RSC and the ecosystem's move away from runtime styling. A September 2025 commenter who maintains a performance fork explained a lesser-known reason for the library's popularity. Library authors could ship components that imported their own styles from JavaScript without telling users how to load CSS. Modern bundlers now load CSS imported from packages well. React 19 also gives framework authors native stylesheet support. [styled-components maintenance note](https://opencollective.com/styled-components/updates/thank-you) · [HN on why styled-components spread](https://news.ycombinator.com/item?id=45220853)

The story did not end there. styled-components 6.4 shipped in April 2026 with Server Component support through inline `<style>` tags and a plugin for child-index selectors. A v7 alpha followed in May 2026 that routes server component styles through the same registry as client components. So "CSS-in-JS cannot work with RSC" is no longer accurate. The cost model is what remains. Styles are still computed at render time on the client for client components. Streaming still requires the library to collect and flush styles in the right order. [styled-components 6.4 release](https://github.com/styled-components/styled-components/releases/tag/styled-components%406.4.0) · [styled-components v7 alpha](https://styled-components.com/docs/v7)

The September 2025 fork author's own conclusion was that the end state is to remove runtime styling. Their company was moving to vanilla-extract and used the fork to buy time for a large refactor. Another commenter on the same thread recommended skipping the fork and moving to a CSS-in-TypeScript tool that emits plain CSS files. They pointed to typed design tokens as a benefit beyond speed. [HN on the end state for styled-components](https://news.ycombinator.com/item?id=45220753) · [HN on CSS in TypeScript at build time](https://news.ycombinator.com/item?id=45219803)

### Migration path for an existing styled-components codebase

1. Measure first. Record a performance profile of a heavy interaction such as filtering a long table. Note the time spent in style insertion. If it is small, upgrade to the latest 6.x and stop.
2. Freeze growth. New components use the target approach. A lint rule can block new `styled.` calls.
3. Move tokens out of the JavaScript theme object into CSS custom properties. Both the old and the new styling can then read the same tokens. Dark mode becomes a class on `<html>` instead of a React context value.
4. Convert leaf components first. Leaves have the most instances and the fewest dependants.
5. Move layout and page shells last. Server Components would start there. The page shells are therefore the last blocker to RSC adoption.

## Zero-runtime CSS-in-TypeScript

vanilla-extract, Panda CSS, StyleX and Linaria let you author styles in TypeScript and compile them to static CSS at build time. You keep type-checked tokens and co-location. You lose nothing at runtime except a class name lookup. A July 2025 commenter preferred these tools to Tailwind because components keep readable style definitions with less abstraction. [HN on vanilla-extract and Panda](https://news.ycombinator.com/item?id=44649680) · [vanilla-extract](https://vanilla-extract.style/) · [Panda CSS](https://panda-css.com/)

The costs are tooling and portability. Each tool needs a bundler plugin. Each one has rules about what may be dynamic. StyleX, for example, compiles only statically analyzable style objects. Linear's write-up describes lint rules it added to keep engineers inside those rules. Before you commit, check that your bundler and your framework's dev server are supported. Run the dev server with hot reload on a real page before you migrate anything. Plugin gaps show up there first.

## React 19 stylesheet support

React 19 can render `<link rel="stylesheet">` and `<style>` anywhere in the tree. When you add a `precedence` prop, React hoists the element into `<head>`, orders it among other stylesheets with the same precedence scheme, and removes duplicates by `href`. For external stylesheets React also waits for the file to load before it reveals content that depends on it. That applies during client rendering, Suspense reveals and server streaming. [react.dev on link](https://react.dev/reference/react-dom/components/link) · [react.dev on style](https://react.dev/reference/react-dom/components/style)

```tsx
const pinCss = `
.job-pin { width: 24px; height: 24px; border-radius: 50%; background: var(--pin-color); }
.job-pin[data-urgent='true'] { outline: 3px solid var(--color-danger); }
`;

export function JobPin({ urgent, color }: { urgent: boolean; color: string }) {
  return (
    <>
      {/* Rendered by every pin, inserted into <head> once. */}
      <style href="job-pin" precedence="components">
        {pinCss}
      </style>
      <span className="job-pin" data-urgent={urgent} style={{ '--pin-color': color }} />
    </>
  );
}

export function JobMap({ children }: { children: ReactNode }) {
  return (
    <section aria-label="Job map">
      <link rel="stylesheet" href="/styles/map-base.css" precedence="base" />
      {children}
    </section>
  );
}
```

The tested copy renders three pins and checks that `<head>` holds exactly one `<style data-href="job-pin">`. The `--pin-color` custom property is passed through `style`. That needs a small module augmentation of `CSSProperties`, shown in [TypeScript](17-typescript.md).

Use this feature for three cases. A rarely used widget, such as a map or a rich text editor, can ship its CSS only on routes that render it. A library can ship components that bring their own stylesheet without asking users to configure anything. A Server Component can declare its CSS next to its markup. React then guarantees the stylesheet arrives before the streamed content.

Do not use it as a general styling system. React ignores prop changes on a hoisted `<style>` after the first render and may leave it in the DOM after unmount. Dynamic values belong in custom properties or inline styles, not in regenerated stylesheet text.

## Design systems, copy-in kits and headless primitives

A design system is three layers. Tokens define color, spacing, type and radius. Behavior defines focus, keyboard handling, ARIA state and positioning for overlays. Presentation applies tokens to that behavior. Each library family covers a different subset.

| Option | Tokens | Behavior | Presentation | You own the code |
|---|---|---|---|---|
| MUI, Mantine, Chakra | Yes | Yes | Yes | No |
| shadcn/ui | Tailwind theme | From Base UI, Radix or React Aria | Yes | Yes, copied in |
| Radix Primitives, Base UI, React Aria Components, Ariakit | No | Yes | No | No |
| Hand-built | You | You | You | Yes |

### shadcn/ui and the copy-in model

shadcn/ui is not installed as a dependency. A CLI copies component source into your repository. You edit those files like your own code. In July 2026 shadcn/ui made Base UI the default primitive layer for new projects. Base UI comes from the creators of Radix, Floating UI and Material UI. Radix remains supported, and a React Aria variant arrived the same month. The announcement repeated the project's own advice. Switching component libraries in a production app is rarely worth it. [shadcn/ui on Base UI as the default](https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default)

HN split on whether copying beats depending. A July 2026 commenter asked why boring apps would copy code instead of using a library such as Mantine. They noted that upgrades now need an AI agent where a version bump used to suffice. A reply described the opposite failure. A MUI 4 to 5 upgrade needed a React upgrade the team was not ready for. Copied components avoid that lock-step. Their own codebase now mixes components on Radix, Base UI and no dependency at all. [HN on copy-in versus a library](https://news.ycombinator.com/item?id=48791684) · [HN on dependency lock-step](https://news.ycombinator.com/item?id=48792889)

Another July 2026 commenter raised an organizational point. A well-known library is an authority you can point designers to when a requested pattern does not exist. A homegrown kit invites everyone to add features. [HN on libraries as authority](https://news.ycombinator.com/item?id=48792695)

The January 2026 "overcomplexity of the shadcn radio button" thread showed the cost side. Critics counted files and dependencies behind a component that renders like a native radio. Defenders said custom styling, animation and consistent focus behavior across browsers have real complexity. Native radios cannot be fully styled without hiding them. [HN on the cost of shadcn components](https://news.ycombinator.com/item?id=46689332) · [HN on inherent control complexity](https://news.ycombinator.com/item?id=46689990)

### Choosing a headless layer

All four mainstream headless libraries handle focus management, keyboard interaction and ARIA wiring for overlays, menus, listboxes and comboboxes. The differences are in API shape and in strictness.

- **React Aria Components** from Adobe follow the ARIA practices closely. They ship hooks as well as components. Adobe has published its testing of the combobox across four screen readers and four browsers. A January 2026 commenter said React Aria made a WCAG 2.1 project much easier. Choose React Aria when compliance is a hard requirement. [HN on React Aria for WCAG work](https://news.ycombinator.com/item?id=46691400) · [React Aria](https://react-aria.adobe.com/)
- **Base UI** is the newer project from the same people. Its API stays close to Radix on purpose. It is now the shadcn/ui default. Choose it for new shadcn-based work. [Base UI](https://base-ui.com/)
- **Radix Primitives** remain widely deployed and stable. Keep them in existing code. A July 2026 commenter preferred React Aria over Base UI partly to step off the cycle of community switching. [HN on React Aria versus Base UI](https://news.ycombinator.com/item?id=48792173)
- **Ariakit** is smaller and lower level. It suits teams that want primitives for composite widgets without a large API surface. [Ariakit](https://ariakit.org/)

Whatever you pick, keep it behind your own component names. `<Dialog>` in your app should import from `@/components/ui/dialog`, never from the primitive package directly. That indirection is what made the Radix to Base UI move optional instead of forced.

## Debugging walkthrough: styles flash, then settle

**Symptom.** After moving a page to streaming SSR, users report a flash of unstyled content on a slow connection. The header renders correctly. A product grid below a Suspense boundary appears unstyled for a fraction of a second, then snaps into place.

**Step 1. Find which CSS arrives late.** Throttle the network in DevTools and record a performance trace. In the Network panel, sort by start time. The grid's stylesheet starts loading after the grid's HTML chunk has already arrived.

**Step 2. Find who inserts it.** Search for the grid's class names. They come from a component that imports a runtime CSS-in-JS `styled` call. The library inserts the rules during client hydration of that boundary, not during the server stream.

**Step 3. Choose the fix by constraint.**
- If the grid CSS is static, move it to a CSS Module. The framework emits a `<link>` in the document head and the stream is styled from the first byte.
- If the grid is a lazily loaded feature, render `<link rel="stylesheet" href=... precedence="default" />` inside the grid component. React will hold the Suspense reveal until the file loads.
- If you must keep the library for now, follow its SSR registry setup for your framework. That collects styles on the server and flushes them with each chunk.

**Step 4. Verify.** Repeat the throttled trace. The grid should never paint without its styles. Add the throttled trace check to the release checklist for pages that stream.

## Decision tests

Answer these in order. Stop at the first strong answer.

1. **Do you use Server Components or stream HTML?** If yes, rule out new runtime CSS-in-JS. Choose CSS Modules, Tailwind or a zero-runtime tool.
2. **Must you support browsers older than Safari 16.4 or Chrome 111?** If yes, rule out Tailwind v4. Use v3.4, CSS Modules or a zero-runtime tool.
3. **Is a WCAG audit or the European Accessibility Act in scope?** If yes, build interactive components on React Aria, Base UI, Radix or Ariakit. Do not hand-roll comboboxes, menus or dialogs.
4. **Will designers ask for one-off variations often?** If yes, prefer a copy-in kit or your own components on a headless layer. A closed styled library fights you.
5. **Is your team small and are you shipping fast?** A full library such as Mantine or MUI gives the most per hour. Accept that its upgrade schedule becomes yours.
6. **Do several teams share one design system?** Put tokens in CSS custom properties first. Pick any compile-time styling approach second. Enforce closed variant APIs on shared primitives.
7. **Do you have a large runtime CSS-in-JS codebase?** Profile before you migrate. Upgrade if style insertion is not visible in profiles. Migrate leaf components first if it is.

## Review checklist

- New code produces static CSS at build time. Runtime style injection exists only in legacy components with an owner and a plan.
- Design tokens are CSS custom properties defined in one place. Dark mode and theming switch variables, not class sets.
- Shared primitives expose `variant` and `size` props. They do not accept arbitrary `className` overrides, or they merge them in one helper.
- Tailwind class names are complete literal strings. No template-built class names.
- Tailwind v4 migrations were tested for runtime theme switching, including `@theme inline` tokens.
- Interactive widgets use a headless library or native elements, wrapped behind app-owned component names.
- Feature-specific CSS for lazily loaded routes uses `<link precedence>` or the framework's CSS handling. Nothing paints unstyled under a throttled network trace.
- Components set or deliberately inherit `color`, `font` and `line-height`. They look right inside any parent.
