# React and its alternatives

[Back to the guide](index.md)

React is the default front-end choice for most new projects in 2026. Defaults deserve scrutiny. This chapter asks when React fits, when a smaller or different tool fits better, and how much the answer has changed now that coding agents write a large share of front-end code. It covers Preact, Solid, Svelte 5, Vue, Angular, htmx, vanilla JavaScript with web components, the argument that language models make React the permanent default, and the "React fatigue" debate that ran through Hacker News in 2025 and 2026.

The scope is the choice of UI framework for an application or a part of one. The architecture choice between a client SPA, Server Components, a multi-page app and islands is covered in [Choosing an architecture](11-choosing-an-architecture.md). The two decisions interact. Read both before committing a new product.

This chapter tries to be fair. Each framework below has a group of experienced practitioners who chose it deliberately and report good results. Each also has reported failure modes. The evidence is practitioner testimony, not controlled studies. Treat each citation as one team's experience.

## What React gives you

Strip away frameworks and fashion. React offers four things.

1. **A rendering model.** UI is a function of state. You describe the output for the current state. React works out the DOM changes.
2. **Components as functions with JSX.** Conditionals and loops are plain JavaScript. Composition is a function call.
3. **The largest ecosystem.** Component libraries, headless primitives, data libraries, testing tools, routers and meta-frameworks exist in more variety for React than for anything else.
4. **The largest labor pool and body of examples.** More developers know React. More example code exists. That second point now matters for coding agents too.

The rendering model's value is easiest to see in the problems it removes. A November 2026 commenter described an e-commerce cart. A button shows the cart total. A pop-up lists items. Twenty different "Add to cart" buttons appear across promotional pages. Removing an item from the pop-up must update the right button's color, label and ARIA state. With imperative code each of those is a separate place to keep in sync. With a state-driven framework there is one source of truth. Every large app without a framework ends up building some version of that mechanism by hand. [HN on state synchronization as the core benefit](https://news.ycombinator.com/item?id=50328562)

Note what React does not give you. It does not choose a router, a data layer, a styling approach or a server. Those choices are where much of the reported pain lives. A May 2026 commenter in the "Does anybody like React?" thread pushed back on complaints about Server Components security issues and Next.js hosting. They argued neither is React. React with Vite was, in their experience, a pleasant and stable combination. Keep that separation in mind when reading criticism. Many complaints about "React" are complaints about one meta-framework. [HN separating React from Next.js and RSC](https://news.ycombinator.com/item?id=48275085) · [Next.js](12-nextjs.md)

## The fatigue debate

Three large threads frame the debate. "React is winning by default and slowing innovation" ran in September 2025. "Does anybody like React?" ran in May 2026. "Is AI causing a repeat of frontend's lost decade?" also ran in May 2026. The complaints sort into four groups.

**It does not scale down.** A September 2025 commenter who mostly inherited simple React sites found that a sign-in page needs JSX, hooks, a build step and a deployment pipeline. Vue and Alpine, by contrast, document a script tag from a CDN as a supported starting point. [HN on React not scaling down](https://news.ycombinator.com/item?id=45258004)

**It does not scale up to real-time work without escape hatches.** A September 2025 commenter called performance poor for real-time UI. They noted that tools such as tldraw and Framer drive the DOM directly and sync with React only occasionally. [HN on real-time work and escape hatches](https://news.ycombinator.com/item?id=45260205)

**Hooks were a costly abstraction.** A May 2026 commenter said hooks had not worked out. They singled out `useEffect`, whose recommended use changed after release. They also argued that "hooks" groups unrelated APIs under one name. [HN on hooks not working out](https://news.ycombinator.com/item?id=48275605)

**The ecosystem churns.** Routers, meta-frameworks and data patterns change faster than React itself. [React Router and Remix](13-react-router-and-remix.md) and [Next.js](12-nextjs.md) document specific cases.

The defense is also consistent. A September 2025 commenter argued that no alternative is three times better than React, and that only a gap that large moves an ecosystem default. Another said React wins because it is good, and that the real risk is the Next.js and Vercel layer on top. If that layer falters, teams can fall back to React on Vite. An October 2026 commenter who considers Svelte and Solid technically superior still credited React's documentation, teaching material and community effort for its position. [State design](05-state-design.md) covers the related argument about where React's performance bottlenecks really are. [HN on the 3x threshold](https://news.ycombinator.com/item?id=45257439) · [HN on React winning because it is good](https://news.ycombinator.com/item?id=45254981) · [HN on React's non-technical advantages](https://news.ycombinator.com/item?id=49950852)

Our synthesis: the fatigue is real but mostly about the layers around React and about using React for work that does not need it. Very little of it concerns React's core API since 19.0. The React Compiler has removed most hand-written memoization. Actions have removed much hand-written form plumbing. The decision tests later in this chapter aim at the second problem: React used where a lighter tool would do.

## The alternatives

### Preact

Preact offers a React-like API in a much smaller runtime. `preact/compat` maps React imports to Preact for most libraries. Preact's docs list the main differences. Preact uses native DOM events instead of a synthetic event system. Some form events differ unless you use the compat layer. Compatibility is measured against the current and previous React majors. [Preact on differences to React](https://preactjs.com/guide/v10/differences-to-react/)

A January 2026 commenter noted the gap between library size and real app size. React and React DOM are small next to what a commercially pressured app grows into. Switching to Preact saves the framework bytes but not the rest. [HN on library size versus app size](https://news.ycombinator.com/item?id=46694445)

Preact fits embeddable widgets, pages with strict byte budgets and teams that want React knowledge to transfer. Check support for newer React features before relying on them. Server Components and Actions are React features first.

### Solid

Solid uses JSX and components that look like React components, but each component function runs once. Signals track which expressions read which values. Only those expressions update. There is no virtual DOM diff. The November 2026 Solid 2.0 discussion praised its handling of async values inside the signal graph. [HN on Solid 2.0's async graph](https://news.ycombinator.com/item?id=50538943) · [Solid](https://www.solidjs.com/)

Solid fits teams that like JSX and want fine-grained updates without memoization. The ecosystem is much smaller. Expect to build or wrap more components yourself. Headless libraries such as Zag provide some framework-agnostic primitives.

### Svelte 5

Svelte compiles components. Svelte 5 replaced implicit reactivity with runes: `$state`, `$derived`, `$effect` and `$props`. Runes made reactivity explicit and usable outside components in `.svelte.ts` files. A February 2025 commenter who was initially skeptical changed their mind after writing reactive logic in plain modules and testing it with Vitest. Other commenters in 2025 found runes awkward inside TypeScript classes. [HN on testable runes](https://news.ycombinator.com/item?id=43092257) · [Svelte on runes](https://svelte.dev/docs/svelte/what-are-runes)

An October 2026 commenter compared Svelte and Vue after shipping both. They found Svelte less polished than Vue day to day. They found SvelteKit's server rendering far better than Nuxt's. They also noted that adoption is much lower than Vue's. [HN comparing SvelteKit and Nuxt](https://news.ycombinator.com/item?id=49928750)

Svelte fits small teams that value concise components and good SSR defaults and can accept a smaller hiring pool.

### Vue

Vue uses proxy-based reactivity, single-file components with templates, and an official router and store (Pinia). A September 2025 commenter called Vue the best choice for complex applications. They cited stability, Pinia and VueUse, documentation they rated above React's, and independence from any single company. They also cited the Vapor compile mode, which skips the virtual DOM. A February 2026 commenter said Vue integrates better with web components and non-framework code than React. Most non-React libraries need a React wrapper. The October 2026 SvelteKit comparison is the main caution. Vue's SSR story depends on Nuxt, and that commenter regretted every Nuxt project. [HN on Vue for complex apps](https://news.ycombinator.com/item?id=45259651) · [HN on Vue interop](https://news.ycombinator.com/item?id=47002526) · [Vue on reactivity in depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)

Vue fits teams that prefer templates, want official answers for routing and state, and want to adopt a framework progressively on server-rendered pages.

### Angular

Angular is a full framework with dependency injection, a router, forms and an HTTP client in one package. Modern Angular uses signals for reactivity and standalone components. Zoneless change detection is the default since Angular v21. The current major at the time of writing is v22. [Angular on signals](https://angular.dev/guide/signals) · [Angular on zoneless](https://angular.dev/guide/zoneless)

A December 2025 commenter found modern Angular much simpler than before. Signals cover most reactivity and Observables can be ignored for most work. The single dependency removes debates about state libraries. A May 2026 commenter who had been burned by Zone.js argued that Angular's templates are as complex as JSX and less type-safe. [HN on modern Angular](https://news.ycombinator.com/item?id=46314903) · [HN on Zone.js and templates](https://news.ycombinator.com/item?id=48282514)

Angular fits large organizations that want one opinionated stack, many teams with shared conventions, and developers coming from Java or .NET.

### htmx and hypermedia

htmx returns HTML fragments from the server and swaps them into the page. Interactivity comes from attributes. State lives on the server. The htmx project's own essay on when to use hypermedia is candid. It recommends hypermedia for text-and-image heavy apps with CRUD-style interactions and recommends against it for apps with many dynamic interdependencies, offline use or very high-frequency updates. [htmx on when to use hypermedia](https://htmx.org/essays/when-to-use-hypermedia/)

The positive reports are strong where the fit is right. A January 2026 commenter rewrote React pages in a Rails app to Turbo and Stimulus. Code shrank, performance improved and feature maintenance time dropped. An April 2026 commenter moved off React to htmx after concluding that most of their app's state was really server state. [HN on a Rails rewrite off React](https://news.ycombinator.com/item?id=46465860) · [HN on server state and htmx](https://news.ycombinator.com/item?id=47697266)

The negative reports cluster around growing interactivity. An August 2026 commenter's team was moving from htmx to React. They said htmx is the wrong tool for an app that is an SPA in all but name. A reply described line-of-business apps that always grow features like user-reorderable table columns remembered per table. Cross-cutting features like that are much simpler with a client framework. A July 2026 commenter described a concrete problem. Replacing list contents mid-scroll reset the scroll position. [HN on moving from htmx to React](https://news.ycombinator.com/item?id=49485092) · [HN on line-of-business apps growing](https://news.ycombinator.com/item?id=49487279) · [HN on scroll position with htmx swaps](https://news.ycombinator.com/item?id=49072923)

htmx fits server-rendered apps where most screens are forms, tables and detail pages, especially when the back end is not JavaScript.

### Vanilla JavaScript and web components

Custom elements work in every framework and in plain HTML. That makes them a good distribution format. React 19 added full custom element support. On the client, React assigns props as properties when the element defines a matching property. Otherwise React sets attributes. [react.dev on React 19](https://react.dev/blog/2024/12/05/react-19) · [MDN on web components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)

The tested example below defines a framework-free `rating-stars` element and uses it from React 19. React passes `value` as a number property and listens for the element's `ratechange` event through an `onratechange` prop:

```tsx
export class RatingStars extends HTMLElement {
  #value = 0;
  get value() {
    return this.#value;
  }
  set value(v: number) {
    this.#value = v;
    this.render();
  }
  connectedCallback() {
    this.render();
  }
  private render() {
    this.replaceChildren(
      ...[1, 2, 3, 4, 5].map((n) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.textContent = n <= this.#value ? '★' : '☆';
        b.setAttribute('aria-label', `${n} stars`);
        b.setAttribute('aria-pressed', String(n === this.#value));
        b.onclick = () => {
          this.value = n;
          this.dispatchEvent(new CustomEvent('ratechange', { detail: n, bubbles: true }));
        };
        return b;
      }),
    );
  }
}
customElements.define('rating-stars', RatingStars);

export function ReviewForm() {
  const [rating, setRating] = useState(3);
  return (
    <form>
      <rating-stars value={rating} onratechange={(e) => setRating(e.detail)} />
      <p>Your rating: {rating}</p>
    </form>
  );
}
```

TypeScript needs a JSX declaration for the element. The tested copy includes one. Notice how much the element does by hand. It rebuilds its buttons on every change and wires each handler itself. That is the cost a framework removes.

An October 2026 thread on "using the platform" collected the objections. One commenter listed HTML built in strings with manual escaping and an XSS risk, update logic that duplicates the template, and no reconciliation. Others in the thread blamed Shadow DOM for problems with styling, querying and slots. Another commenter reported that web components became pleasant once they dropped Shadow DOM, worked in the light DOM and relied on event delegation. [HN on vanilla web component costs](https://news.ycombinator.com/item?id=49951397) · [HN on light DOM web components](https://news.ycombinator.com/item?id=49984131)

Web components fit leaf widgets shared across frameworks and design system primitives consumed by several stacks. Vanilla JavaScript fits small enhancements on server-rendered pages. Neither fits a large stateful app without a library such as Lit on top. [Lit](https://lit.dev/)

## The LLM-era default argument

The argument runs as follows. Coding agents write better React than anything else because they saw more of it. Teams that use agents therefore get more done in React. More React code gets written, and the next models know React even better. The default becomes permanent.

There is evidence for the first step. A November 2026 commenter tried vanilla JavaScript with an LLM. The defect rate rose quickly and the model spent its time navigating its own mess. They returned to React. Pure transforms are easy for humans and models alike. React's core API is also stable, which keeps a model from mixing old and new APIs. They excluded the router ecosystem from that stability claim. Another commenter found vibe coding with htmx miserable compared with React using the same model. [HN on LLMs and vanilla JavaScript](https://news.ycombinator.com/item?id=50326819) · [HN on htmx with an LLM](https://news.ycombinator.com/item?id=50328661)

The evidence against a React monopoly is just as concrete. A different November 2026 commenter found SvelteKit faster to build with than htmx or React using current models. In the same thread a commenter pointed out that the pure HTML and JavaScript version in the article under discussion did worse than the framework versions. That finding favors frameworks in general, not React in particular. A February 2025 commenter got a less popular library, Alpine, working well by putting examples and instructions in project rules. [HN on SvelteKit with LLMs](https://news.ycombinator.com/item?id=50327319) · [HN on the pure HTML result](https://news.ycombinator.com/item?id=50329649) · [HN on project rules for a smaller library](https://news.ycombinator.com/item?id=43048317)

The bias problem is also documented. A January 2026 commenter looked at a finance calculator site whose author let the model pick the stack. The model chose Next.js with server rendering, a trend-driven choice that an experienced developer would not recommend for static calculators. A June 2026 commenter observed that models pick whatever is most present in their training data and recommend React with Next.js even when it is a poor fit. A November 2026 commenter added a switching cost argument. Reviewing an agent's work in an unfamiliar framework degrades your ability to catch its mistakes. [HN on trend-chasing stack choices](https://news.ycombinator.com/item?id=46678886) · [HN on training-data bias](https://news.ycombinator.com/item?id=48710724) · [HN on reviewing agent work](https://news.ycombinator.com/item?id=50339476)

Our synthesis has four points.

1. Agents reduce the cost of any mainstream framework. They do not erase the differences between frameworks. Vue, Svelte and Angular all have enough public code to be workable.
2. API stability matters more than popularity. An agent trained on two incompatible versions of an API produces mixtures of both. React's core has been stable since hooks. Some meta-framework APIs have not been.
3. Do not let the agent choose the architecture. Decide SPA versus server-rendered versus islands yourself using [Choosing an architecture](11-choosing-an-architecture.md). Then tell the agent.
4. Your team's review ability is the binding constraint. Choose the framework your reviewers can read fluently.

## Decision tests

Answer these in order. Stop at the first decisive answer.

1. **Is the product mostly documents with small interactive parts?** Examples are a marketing site, docs, a blog or a store catalog. Use server rendering or a static site with islands. Use React only for the islands if your team already knows it. See the worked example below.
2. **Are most screens forms, tables and detail pages backed by a non-JavaScript server, with a team that owns that server?** htmx or a similar hypermedia tool is a strong option. Plan an escape hatch for the one screen that grows spreadsheet-like features.
3. **Does the app hold substantial client state that many components read and change?** Editors, dashboards with cross-filtering and offline-capable apps qualify. Use a component framework. Any of React, Vue, Svelte, Solid or Angular can work.
4. **Do thousands of values update many times per second?** Trading screens, collaborative canvases and live telemetry qualify. Prototype the hot path first. Fine-grained signal frameworks need less tuning here. React works with an external store and imperative rendering for the hottest parts.
5. **Is the team already fluent in one framework?** That fluency usually outweighs any technical difference between mainstream frameworks. Switching costs months.
6. **Do you need native mobile from the same team?** React Native gives React the strongest story. [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md) touches on Expo.
7. **Does the organization want one opinionated stack across many teams?** Angular's integrated approach is a reasonable fit. React needs an internal platform team to make the same choices.
8. **Is the byte budget strict, such as a third-party embed?** Use Preact, Svelte, Solid or vanilla JavaScript.

If none of these is decisive, choose React with Vite and a router. The hiring pool, ecosystem and agent support are real advantages. Revisit the choice when a test above becomes decisive.

## Worked example: one interactive part on a server-rendered page

A product page is rendered by a Django back end. It needs one interactive price calculator. Shipping a React SPA for the whole page would delay the content and duplicate the server's templates. Writing the calculator in vanilla JavaScript means hand-written DOM updates. The middle path is an island. The server renders a placeholder with props in a data attribute. A small script mounts React only there:

```tsx
export function mountIslands(registry: Record<string, ComponentType<any>>, scope: ParentNode = document): Root[] {
  const roots: Root[] = [];
  scope.querySelectorAll<HTMLElement>('[data-island]').forEach((el) => {
    const Component = registry[el.dataset.island!];
    if (!Component) {
      console.warn(`No island registered for "${el.dataset.island}"`);
      return;
    }
    const props = el.dataset.props ? JSON.parse(el.dataset.props) : {};
    const root = createRoot(el);
    root.render(<Component {...props} />);
    roots.push(root);
  });
  return roots;
}
```

The server template contains `<div data-island="PriceCalculator" data-props='{"base":120}'></div>`. The test renders that markup, mounts the island, changes the quantity to 3 and checks for a total of 360. Escape the JSON properly in the server template. A product name with a quote in it will otherwise break the attribute.

The same pattern scales to a handful of islands. Beyond that, a framework designed for islands, such as Astro, handles code splitting and hydration timing for you. [Choosing an architecture](11-choosing-an-architecture.md) covers that step.

## Failure walkthrough: the internal tool that grew a spreadsheet

A team builds an internal order management tool with server-rendered templates and htmx. It works well for a year. Then operations asks for an orders grid with column reordering, hidden columns, inline editing and per-user saved layouts. The team implements it with fragment swaps. Each interaction round-trips to the server. Scroll position resets when a row updates. Saved layouts require server state for what is really view preference. Bugs pile up in the grid while the rest of the app stays healthy.

**Diagnose.** One screen crossed the line described in decision test 3. The grid holds client state that many parts read and change. The rest of the app did not cross that line. The mistake would be to conclude the whole app chose wrongly.

**Recover.** Do not rewrite the app. Turn the grid into an island. Mount a React component on the grid page only, with a headless table library for column state and local storage for layout preferences. Keep the server endpoints the grid already uses. Its edits become `fetch` calls to the same handlers. The rest of the app stays on htmx. Measure the grid's interaction latency before and after. Write down the rule the team will use next time: a screen with interdependent client state gets an island from the start.

**Reverse case.** The mirror failure is common too. A team builds a content site as a React SPA. Search traffic and first-load performance suffer. The recovery is server rendering or static generation for the content routes, with islands for interactive parts. [Performance](21-performance.md) covers how to measure the before and after.

## Migration paths

- **React to Preact.** Alias `react` and `react-dom` to `preact/compat` in the bundler. Run the full test suite. Check every dependency that relies on React internals or newer React features.
- **Partial adoption of any framework.** Mount the new framework in islands. Share state through the URL, the server or custom events. Avoid two frameworks sharing one in-memory store.
- **Leaving React.** Move leaf widgets first, behind web components if several stacks must use them. Move whole routes next. Keep shared design tokens in CSS so both stacks render consistently during the transition.
- **Remix 3's departure from React** is a case study in a framework team leaving React. [React Router and Remix](13-react-router-and-remix.md) covers it.

## Review checklist

- Did the team classify the product with the decision tests above and write down the result?
- Is the framework choice separate from the meta-framework and hosting choices?
- Do the people who will review agent-written code read this framework fluently?
- Is there a plan for the one screen that will need more interactivity than the rest?
- If the app is mostly content, is JavaScript limited to islands?
- If the app uses htmx, are scroll position, focus and history behavior tested on fragment swaps?
- If web components are involved, are they typed for TSX and tested with React 19's property and event handling?
- Is the agent told the chosen stack and architecture, rather than choosing them?
