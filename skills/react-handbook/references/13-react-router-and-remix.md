# React Router and Remix

[Back to the guide](index.md)

React Router is the oldest routing library in the React ecosystem. It is also the framework that Remix became. In late 2026 the project ships as React Router v8, a library and a framework in one package. Remix is now a separate framework that does not use React at all. This chapter explains the three ways to use React Router, how loaders and actions work, what framework mode adds, and how to judge the upgrade churn that many practitioners complain about.

The chapter assumes the data-loading background from [Data fetching and server state](06-data-fetching-and-server-state.md) and the Actions model from [Forms and Actions](07-forms-and-actions.md). For the decision between a framework and a plain SPA, read [Choosing an architecture](11-choosing-an-architecture.md) first.

## Where things stand in December 2026

The history matters because search results and LLM answers mix several eras of APIs.

| Date | Event |
|---|---|
| 2022 | React Router 6.4 adds data routers with `loader`, `action` and `createBrowserRouter`. |
| May 2024 | The Remix team announces that Remix and React Router will merge. |
| November 2024 | React Router v7 ships. Remix v2 features become "framework mode". |
| March 2025 | v7.2 adds automatic splitting of route modules. |
| May 2025 | The "Wake up, Remix" post says the next Remix will not depend on React. A React Server Components preview for React Router ships the same month. |
| June 2025 | React Router moves to an open governance model. |
| September 2025 | Middleware becomes stable in v7.9. RSC framework mode enters preview. |
| April 2026 | Remix 3 beta preview. |
| June 17, 2026 | React Router v8 ships. React Router v6 and Remix v2 reach end of life. |
| August to October 2026 | Remix 3 release candidate, then the 3.0 package on npm. |

React Router v8 is a deliberately small major release. The [v8 changelog](https://reactrouter.com/changelog) lists Node 22.22 or later, React 19.2.7 or later and Vite 7 or later as minimum versions. The package is ESM only. The `react-router-dom` package is gone. Import DOM entry points such as `RouterProvider` and `HydratedRouter` from `react-router/dom` and everything else from `react-router`. Middleware is always on. Route module splitting is a top-level `splitRouteModules` option that defaults to on. The team now plans one major release a year, timed to Node LTS end-of-life dates. The [React Router v8 announcement](https://remix.run/blog/react-router-v8) frames every v8 breaking change as something a v7 app can adopt early through future flags.

The current `react-router` package on npm is 8.5.3. Most of this chapter applies equally to late v7 with all future flags enabled.

## Three modes in one package

React Router offers three [modes](https://reactrouter.com/start/modes). Each mode adds features on top of the previous one.

| Mode | Entry point | What you get | What you own |
|---|---|---|---|
| Declarative | `<BrowserRouter>` and `<Routes>` | URL matching, `<Link>`, `useNavigate`, `useParams` | Data loading, pending UI, code splitting, the build |
| Data | `createBrowserRouter` and `<RouterProvider>` | Everything above plus `loader`, `action`, `useFetcher`, `useNavigation`, revalidation, error boundaries per route | The build, server rendering if any, type safety of params and data |
| Framework | The `@react-router/dev` Vite plugin and `app/routes.ts` | Everything above plus generated route types, route module splitting, SSR, SPA mode, pre-rendering, middleware on the server | The server adapter and the host |

The modes share one router core. A team can move from declarative to data mode in one route tree. A data-mode app can later move to framework mode route by route. The `loader` and `action` functions keep the same shape. They mostly gain generated types.

### Decision tests

Use these tests to pick a mode. They are the handbook's synthesis of the official guidance and the practitioner reports below.

1. Does another library already own data fetching and pending state? A local-first sync engine or a TanStack Query layer with its own suspense boundaries counts. If yes, declarative mode is enough. Adding loaders would create two caches.
2. Is the app a client-only SPA behind a login, served as static files? Data mode gives you loaders, actions and revalidation without a framework build. Framework mode with `ssr: false` is the alternative when you also want generated types and automatic route splitting.
3. Do you need server rendering, server-only code next to routes, or HTTP-level middleware? Use framework mode.
4. Do you need React Server Components today? React Router's RSC APIs still carry the `unstable_` prefix in v8. Use them only if you accept API changes in minor releases.

A Remix v2 user who moved to framework mode described the result in May 2026. The app now needs Express for the server, TypeScript for types and Vite for the build. The commenter found that overhead small and singled out v8 middleware as a highlight. Another 2025 team ran framework mode on Fastify for internal and external apps. That team reported that the router mostly stayed out of the way. Several commenters in a September 2025 thread described framework mode as a plain `Request` to `Response` handler. One found that annoying at first because you build your own server around it. The same commenter later valued the freedom it gives. [HN on migrating Remix 2 to React Router 7](https://news.ycombinator.com/item?id=47969842) · [HN on React Router 7 with Fastify](https://news.ycombinator.com/item?id=45101719) · [HN on framework mode as a request handler](https://news.ycombinator.com/item?id=45100498)

## Loaders and actions in data mode

A loader runs before a route renders. An action runs when a form submits to that route. After every successful action, the router calls the loaders of the matched routes again. That last step is called revalidation. It replaces most manual cache invalidation in a small or medium app. The URL holds the query state. The form holds the input. The loader output is the single source of the page's data.

The worked example is an invoice list with search, creation and a "paid" toggle. The API client is injected. Tests pass a fake.

```tsx
const NewInvoice = z.object({
  customer: z.string().trim().min(1, "Customer is required"),
  amount: z.coerce.number().positive("Amount must be positive"),
});

export function makeListLoader(api: InvoiceApi) {
  return async ({ request }: LoaderFunctionArgs) => {
    const q = new URL(request.url).searchParams.get("q") ?? "";
    return { q, invoices: await api.list(q, request.signal) };
  };
}

export function makeCreateAction(api: InvoiceApi) {
  return async ({ request }: ActionFunctionArgs) => {
    const parsed = NewInvoice.safeParse(
      Object.fromEntries(await request.formData()),
    );
    if (!parsed.success) {
      return data(
        { errors: z.flattenError(parsed.error).fieldErrors },
        { status: 400 },
      );
    }
    await api.create({
      customer: parsed.data.customer,
      amountCents: Math.round(parsed.data.amount * 100),
    });
    return redirect("/invoices");
  };
}

type ListLoader = ReturnType<typeof makeListLoader>;
type CreateAction = ReturnType<typeof makeCreateAction>;

export function invoiceRoutes(api: InvoiceApi): RouteObject[] {
  return [
    {
      path: "/invoices",
      children: [
        { index: true, loader: makeListLoader(api), Component: InvoiceList },
        { path: "new", action: makeCreateAction(api), Component: NewInvoiceForm },
        {
          path: ":id/paid",
          action: async ({ request, params }) => {
            const form = await request.formData();
            await api.setPaid(params.id!, form.get("paid") === "true");
            return { ok: true };
          },
        },
      ],
    },
  ];
}
```

Four details in this code are easy to get wrong.

- The loader forwards `request.signal` to the API. When the user types a new search before the old one finishes, the router aborts the old request. Without the signal the old response still arrives. The router ignores the result, but the server still pays for the query.
- The action returns validation errors with `data(..., { status: 400 })` instead of throwing. A thrown response goes to the nearest error boundary. A returned one stays on the form as action data.
- The success path returns `redirect`. The browser history then holds the list page, not a POST result. Refresh after create does not resubmit.
- The `:id/paid` route has an action and no component. It is a pure mutation endpoint for a fetcher.

The list page reads the loader data and drives search through a plain GET form.

```tsx
function InvoiceList() {
  const { q, invoices } = useLoaderData<ListLoader>();
  const navigation = useNavigation();
  const searching =
    navigation.location?.pathname === "/invoices" &&
    navigation.state === "loading";

  return (
    <main aria-busy={searching}>
      <Form role="search">
        <label>
          Search <input name="q" defaultValue={q} />
        </label>
        <button type="submit">Search</button>
      </Form>
      <ul>
        {invoices.map((invoice) => (
          <li key={invoice.id}>
            {invoice.customer} {(invoice.amountCents / 100).toFixed(2)}
            <PaidToggle invoice={invoice} />
          </li>
        ))}
      </ul>
    </main>
  );
}

function PaidToggle({ invoice }: { invoice: Invoice }) {
  const fetcher = useFetcher();
  const paid = fetcher.formData
    ? fetcher.formData.get("paid") === "true"
    : invoice.paid;

  return (
    <fetcher.Form method="post" action={`/invoices/${invoice.id}/paid`}>
      <input type="hidden" name="paid" value={String(!paid)} />
      <button type="submit" aria-pressed={paid}>
        {invoice.customer} paid
      </button>
    </fetcher.Form>
  );
}
```

The search form has no `method`. It submits as GET and the router turns that into a navigation to `/invoices?q=acme`. The search term lives in the URL. Back and forward buttons work. A shared link reproduces the view. See [State design](05-state-design.md) for why URL state beats component state for filters.

The toggle uses `useFetcher` instead of `<Form>`. A fetcher submits without navigating. The list stays where it is. While the request is in flight, `fetcher.formData` holds the submitted values. The button reads the pending value from it. That gives an optimistic update with no extra state. When the action finishes, the router revalidates the list loader. The server's answer then replaces the optimistic value. If the action throws, the fetcher's form data clears and the button falls back to the loader value. This is the router's equivalent of `useOptimistic` from [Forms and Actions](07-forms-and-actions.md).

The create form shows pending UI with `useNavigation`.

```tsx
function NewInvoiceForm() {
  const result = useActionData<CreateAction>();
  const navigation = useNavigation();
  const errors = result?.errors;

  return (
    <Form method="post">
      <label>
        Customer <input name="customer" />
      </label>
      {errors?.customer && <p role="alert">{errors.customer[0]}</p>}
      <label>
        Amount <input name="amount" inputMode="decimal" />
      </label>
      {errors?.amount && <p role="alert">{errors.amount[0]}</p>}
      <button type="submit" disabled={navigation.state === "submitting"}>
        {navigation.state === "submitting" ? "Saving..." : "Create invoice"}
      </button>
    </Form>
  );
}
```

`useNavigation` is global. It reports the one navigation in progress for the whole router. That is right for a page-level spinner. It is wrong for per-row state. Use one fetcher per row for that, as the toggle does.

The tested copy of this example runs three tests against `createMemoryRouter`. The first types into the search box and checks that the URL becomes `?q=acme` and the loader receives the term and an `AbortSignal`. The second submits an empty form, sees "Customer is required" and confirms the API was not called. It then submits valid input and checks the redirect and the new row. The third holds the `setPaid` promise open. It checks that the button already reads as pressed. It then releases the promise and checks that the list loader ran again. Tests at this level cost little and cover the contract that matters: URL in, data out, mutation, revalidation. [Testing](18-testing.md) covers how far to go beyond that.

### Why loaders won practitioners over

Loaders were not popular at first. A 2025 commenter said the 6.4 data APIs and the later split into library and framework felt like an imposition. After adopting loaders, fetchers and `useMatches` anyway, the same person concluded these were the patterns the app should have used all along. Another 2025 commenter argued that data routers with loaders remove most of the complexity of talking to an API, even before adding a query library. A third pointed out that loaders run in the browser too and give much of the ergonomics people credit to server components. [HN on adopting loaders after 6.4](https://news.ycombinator.com/item?id=43486313) · [HN on loaders cutting API complexity](https://news.ycombinator.com/item?id=44506073) · [HN on client loaders and server components](https://news.ycombinator.com/item?id=45769096)

The Oxide web console is a long-running public example of the pattern. A 2024 comment from that team described a static SPA served from a Rust backend. It pairs React Router loaders with TanStack Query and Zustand. The loaders give navigations a better feel than a typical SPA. [HN on the Oxide console stack](https://news.ycombinator.com/item?id=39457068)

### Loaders and a query cache together

A loader does not cache across navigations by default. If the user goes from the list to an invoice and back, the list loader runs again. For many apps that is fine. For heavy screens, put TanStack Query behind the loader. The loader calls `queryClient.ensureQueryData` to start or reuse the fetch. The component reads the same query with `useSuspenseQuery` or `useQuery`. The action invalidates the query keys it touched. [Data fetching and server state](06-data-fetching-and-server-state.md) works through this pattern and the "state library or server cache" debate. [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md) shows it with TanStack Router.

## Framework mode: route modules and generated types

Framework mode moves the route tree into `app/routes.ts` and gives each route its own module. A route module can export `loader`, `action`, `clientLoader`, `clientAction`, `middleware`, `meta`, `links`, `headers`, `HydrateFallback`, `ErrorBoundary` and a default component. The Vite plugin splits client code from server code. With route module splitting on, the plugin also splits `clientLoader` and the component into separate chunks. That lets the browser start the client loader before the component code arrives.

### Type generation

React Router [generates a type file](https://reactrouter.com/explanation/type-safety) for every route. The generator reads `app/routes.ts`. It writes `.react-router/types/.../+types/<route>.d.ts`. With `rootDirs` in `tsconfig.json`, a route imports `./+types/invoice` as if the file sat next to it. The `Route` namespace then provides `LoaderArgs` with typed `params`, `ComponentProps` with typed `loaderData`, and the rest.

The dev server keeps these files current. CI does not run the dev server. Add `react-router typegen` before `tsc` in CI. Otherwise a renamed param passes locally and fails on the build agent, or the reverse. Recent releases serialize concurrent typegen runs with a lock. A crashed run can leave the lock behind. The changelog notes a 30-second timeout that prints cleanup instructions.

Here is an invoice detail route in framework mode. It checks the session in the loader and the action. It caches the server data in the browser through `clientLoader`.

```tsx
import { data, Form, isRouteErrorResponse, useNavigation } from "react-router";
import type { Route } from "./+types/invoice";
import { getInvoice, markPaid, requireUser } from "../server/invoices.server";

export async function loader({ request, params }: Route.LoaderArgs) {
  const user = await requireUser(request);
  const invoice = await getInvoice(user.orgId, params.id);
  if (!invoice) throw data("Invoice not found", { status: 404 });
  return {
    invoice: {
      id: invoice.id,
      customer: invoice.customer,
      amountCents: invoice.amountCents,
      paid: invoice.paidAt !== null,
    },
  };
}

export async function action({ request, params }: Route.ActionArgs) {
  const user = await requireUser(request);
  const form = await request.formData();
  if (form.get("intent") !== "mark-paid") {
    throw data("Unknown intent", { status: 400 });
  }
  await markPaid(user.orgId, params.id);
  return { ok: true as const };
}

const cache = new Map<string, Awaited<ReturnType<typeof loader>>>();

export async function clientLoader({ params, serverLoader }: Route.ClientLoaderArgs) {
  const hit = cache.get(params.id);
  if (hit) return hit;
  const fresh = await serverLoader();
  cache.set(params.id, fresh);
  return fresh;
}

export async function clientAction({ params, serverAction }: Route.ClientActionArgs) {
  cache.delete(params.id);
  return serverAction();
}

export default function InvoicePage({ loaderData }: Route.ComponentProps) {
  const { invoice } = loaderData;
  const navigation = useNavigation();
  const saving = navigation.formData?.get("intent") === "mark-paid";

  return (
    <article>
      <h1>{invoice.customer}</h1>
      <p>{(invoice.amountCents / 100).toFixed(2)}</p>
      {invoice.paid ? (
        <p>Paid</p>
      ) : (
        <Form method="post">
          <button name="intent" value="mark-paid" disabled={saving}>
            {saving ? "Marking..." : "Mark as paid"}
          </button>
        </Form>
      )}
    </article>
  );
}

export function ErrorBoundary({ error }: Route.ErrorBoundaryProps) {
  if (isRouteErrorResponse(error) && error.status === 404) {
    return <p>This invoice does not exist or belongs to another account.</p>;
  }
  return <p>Something went wrong while loading the invoice.</p>;
}
```

The review points for this module:

- The loader returns a view model, not the database row. Every field in loader data is serialized into the HTML and readable in the browser. Never return a row and trust the component to hide columns.
- The loader and the action each call `requireUser`. An action is a public HTTP endpoint. A user who can load the page is not automatically allowed to post to it. Scope the query by the user's organization in both places. [Security](24-security.md) covers why route-level UI checks are not authorization.
- A missing record throws a 404 response. The route's `ErrorBoundary` renders it. The message does not reveal whether the invoice exists in another account.
- The `intent` field lets one action serve several buttons. Unknown intents fail loudly.
- `clientLoader` runs in the browser on client navigations. It calls `serverLoader()` to fetch the server data over the network. The cache here is deliberately tiny. The debugging walkthrough below shows where it breaks.

The [client data guide](https://reactrouter.com/how-to/client-data) covers two more cases. Set `clientLoader.hydrate = true` and export a `HydrateFallback` when the first render needs browser-only data such as IndexedDB. A route with only a `clientLoader` and a `HydrateFallback` skips server data entirely.

The tested copy of this route type-checks against a hand-written stand-in for the generated `+types` file. It does not run. Framework mode needs the Vite plugin and a server runtime.

### SPA mode and pre-rendering

Setting `ssr: false` in `react-router.config.ts` turns off runtime server rendering. The build still renders the root route into `index.html`. The [SPA guide](https://reactrouter.com/how-to/spa) explains the benefit. The first byte can contain a real application shell instead of an empty `div`. Every route then uses `clientLoader` and `clientAction`. The host must send every unknown path to `index.html`. A `prerender` option renders chosen paths to static HTML at build time. That suits marketing pages in front of an authenticated SPA. [Build and delivery](23-build-and-delivery.md) covers the hosting side.

A 2025 commenter questioned the framework's emphasis on SSR. The argument was that SSR adds little if SEO does not matter. SPA mode is the answer for that case. You keep generated types, automatic splitting and the route module conventions. You give up nothing you would have used. [HN on SSR emphasis in React Router](https://news.ycombinator.com/item?id=43422887)

### Middleware

Middleware became stable in v7.9 and is always on in v8. A route exports a `middleware` array. Each function receives the request and a typed `context`. It can run code before and after the downstream loaders and actions. Typical uses are loading the session once, setting request-scoped values with `createContext`, adding response headers and timing requests. Client middleware runs in the browser around client loaders. The [middleware guide](https://reactrouter.com/how-to/middleware) has the API. Two v8 changes affect custom servers. The `context` argument is always a `RouterContextProvider`. A custom `getLoadContext` must return one instead of a plain object.

Middleware closes a gap practitioners had complained about. A September 2025 commenter recalled that Remix had no middleware and no way to pass request-scoped context from the host server into the app. Logging was hard as a result. That complaint no longer applies to v8. [HN on missing middleware in Remix](https://news.ycombinator.com/item?id=45102796)

Middleware is a convenient place for authentication. Keep authorization next to the data access. A parent route's middleware that checks "is logged in" does not prove that this user may read invoice 42.

### Server code next to client code

Framework mode puts server functions and components in one file. The build removes `loader` and `action` from the client bundle. It cannot remove a server-only import that a component also uses. Name server-only modules with `.server.ts`. The plugin then fails the build when client code imports them. A 2025 commenter who used framework mode with direct database access in loaders reported a steady mental cost. Mixing server and client code in one file works when the team is disciplined. The commenter found the convenience worth less over time. [HN on the mental cost of mixed server code](https://news.ycombinator.com/item?id=45757616)

## React Server Components in React Router

React Router has shipped RSC support since a May 2025 preview. In September 2025 the team previewed RSC framework mode. The [RSC how-to](https://reactrouter.com/how-to/react-server-components) describes support in both data and framework modes on top of `@vitejs/plugin-rsc`. The APIs still carry the `unstable_` prefix in v8.5. The v8 announcement says the team wants to confirm the APIs and expects to stabilize them in a minor release.

The design is additive. A loader can return server-rendered elements. Routes can export a server component. Existing loaders and client components keep working. That differs from the Next.js App Router, where the tree is server-first by default. [Server Components](09-server-components.md) explains the model. [Server Functions](10-server-functions.md) covers the security rules that apply to every RSC framework, including the December 2025 vulnerabilities that also affected React Router's RSC packages.

The handbook's recommendation: treat React Router RSC as a preview for internal tools and experiments. Ship production RSC through a framework that calls it stable, or wait for the stable minor.

## Remix: from framework to merge to a new framework

Remix 1 and 2 were a full-stack framework on top of React Router. Over time Remix became a thin layer. The May 2024 merge announcement made it official. React Router v7 took over the Remix bundler integration and server runtime as "framework mode". Upgrading from Remix v2 to React Router v7 was designed to be non-breaking for apps that had adopted the Remix future flags.

In May 2025 the "Wake up, Remix" post announced a different Remix. It would be a modular toolkit with no critical dependencies, not even React. Work started from a fork of Preact. The beta preview followed in April 2026 and the release candidate in August 2026. The `remix` 3.0 package appeared on npm in October 2026. Its dependency list contains its own component, router, session, data table and middleware packages. React is not among them. The RC post describes a full-stack framework built on web primitives and shipped as a single dependency.

The practical guidance is simple.

- A Remix v2 app should move to React Router framework mode. Remix v2 is end of life. The upgrade is mostly import renames plus the future flags.
- Remix 3 is a different framework with a different component model. Treat it like any non-React framework in [React and its alternatives](27-react-and-its-alternatives.md). Moving a React app to Remix 3 is a rewrite.
- React Router remains React-based. The v8 announcement describes it as the battle-tested choice and commits to supporting the latest React features.

### How practitioners received the split

The reaction on HN was mixed and often sharp. A May 2025 commenter called Remix 3 a full reboot rather than an evolution. The same comment noted that Remix had gained its audience by merging into the React Router repository. A December 2025 commenter argued the naming was backwards. What became React Router v7 should have been Remix v3, and the new framework should have had a new name. Another replied that the merge made sense. Most of Remix was React Router already. Remix had a small fraction of React Router's users. The mode distinction inside one package is easier to explain than a wrapper framework. [HN on Remix 3 as a reboot](https://news.ycombinator.com/item?id=44117849) · [HN on naming after the split](https://news.ycombinator.com/item?id=46113906) · [HN on why the merge made sense](https://news.ycombinator.com/item?id=46122755)

Interest in Remix 3 itself exists. A September 2026 commenter on the release candidate welcomed a swing back to standard web APIs and light progressive enhancement after years of heavy SPAs. A May 2026 commenter clarified that Remix 3 still uses TypeScript and leans on esbuild rather than inventing a bundler. The goal is to stay close to the platform. [HN on Remix 3 and web standards](https://news.ycombinator.com/item?id=49539560) · [HN on Remix 3 tooling](https://news.ycombinator.com/item?id=48019172)

## API churn: what the complaints mean for your app

The most common complaint about React Router on HN is churn. A December 2025 commenter said they gave up on the library after about two major upgrades. Each left a pile of upgrade debt. A May 2026 commenter called the team infamous for breaking changes and listed the sequence from React Router to Remix to Remix 2 to React Router 7 to a new framework. A 2025 commenter choosing a company stack asked colleagues not to suggest React Router at all because it "reinvents itself" every couple of years. Another maintainer of a custom SSR setup found each update painful. That commenter blamed thin docs for new path patterns and hard-to-search versioned docs. [HN on upgrade debt](https://news.ycombinator.com/item?id=46112316) · [HN on breaking changes across names](https://news.ycombinator.com/item?id=48027564) · [HN on React Router reinventing itself](https://news.ycombinator.com/item?id=43482600) · [HN on custom SSR upgrade pain](https://news.ycombinator.com/item?id=46113630)

Others push back with dates. v4 shipped in March 2017. v5 in 2019 had no API changes. v6 arrived in November 2021 and v7 in November 2024. That is a gap of three to four years between real API changes. Another commenter explained why the changes happened. Defining routes as components means the app must render before it knows its routes. Data needs per route require a route config outside rendering. Hooks composed better than render props. [HN on the release timeline](https://news.ycombinator.com/item?id=46115807) · [HN on why the route API changed](https://news.ycombinator.com/item?id=46119578)

Both camps describe real experiences. The pain clusters in three situations.

1. Apps that used internal or undocumented APIs, often in custom SSR setups. Those break on every major.
2. Apps that skipped future flags and jumped two majors at once.
3. Apps that wrapped routing in many custom abstractions. The wrappers encode the old mental model.

v8's process targets the second case directly. Breaking behavior ships first as a `future.v8_*` flag in v7 minors. An app that turns on each flag when it appears has a short v8 upgrade.

The handbook's recommendation for keeping churn cheap:

- Turn on future flags in the minor release that introduces them. Run the test suite. Treat a failing flag as a bug to fix that sprint.
- Keep route modules thin. Put domain logic in plain modules that loaders and actions call. Those modules survive any router change.
- Prefer documented route module exports over internal imports. Anything prefixed `UNSAFE_` or `unstable_` is a liability on the next major.
- Pin the Node version in CI to what the next major will require. v8 needs Node 22.22. A CI image on Node 20 fails before any code change.

Some teams leave for TanStack Router instead. A November 2025 commenter preferred TanStack Router because it validates path and search params at runtime with a schema library. React Router types every param as a string. That is accurate even in framework mode. Generated types tell you which params exist, not their format. Validate them in the loader with Zod or a similar library. A March 2026 commenter reported that a React Router v7 app took longer to build than a similar TanStack Start app and needed more ceremony for API routes. [HN on typed search params](https://news.ycombinator.com/item?id=46031762) · [HN on React Router and TanStack Start builds](https://news.ycombinator.com/item?id=47687257)

## Debugging walkthrough: the invoice that stays unpaid

A support ticket says: "I marked invoice 42 as paid from the list. When I open the invoice it still says unpaid. A refresh fixes it."

**Reproduce.** Open the list. Click the paid toggle for invoice 42. The list updates. Click into invoice 42. The detail page shows "Mark as paid". Refresh. The page shows "Paid".

**Form a hypothesis.** The refresh runs the server loader during the document request. Client navigation runs `clientLoader` first. The detail route's `clientLoader` keeps a module-level cache. The list toggle posts to `/invoices/42/paid`. That is a different route. Its action never touches the detail route's `clientAction`. The cache keeps the old entry.

**Confirm.** Add a log in `clientLoader` that reports cache hits. Repeat the steps. The log shows a hit for invoice 42 after the toggle. The network panel shows no request for the detail data.

**Fix.** Two fixes work. The quick fix moves the cache into a shared module with an `invalidateInvoice(id)` function. Every `clientAction` that mutates an invoice calls it, including the list toggle. The durable fix replaces the hand-rolled cache with TanStack Query. Query keys such as `["invoice", id]` give every mutation a known invalidation target. Revalidation after actions still runs. The query cache simply stops serving stale data.

**Prevent.** Write a test that performs the toggle and then navigates to the detail route in a memory router. Assert the new state. Review every module-level `Map` in route modules. A module-level cache in a framework-mode app can also leak across users if the module runs on the server. `clientLoader` runs only in the browser. This one is safe in that respect. The same `Map` in a server `loader` would share one user's data with the next request.

## Upgrade walkthrough: v7 to v8

A team on React Router 7.14 starts the v8 upgrade. Here is the order that keeps each step small.

1. Upgrade to the last v7 minor. Turn on every `future.v8_*` flag in `react-router.config.ts`. Run typegen, the type checker and the tests. Fix failures with the flags on.
2. Replace `react-router-dom` imports. `RouterProvider` and `HydratedRouter` come from `react-router/dom`. Everything else comes from `react-router`. This step is mechanical and safe to do on v7.
3. Replace `data` with `loaderData` in `meta` functions.
4. Update the CI image to Node 22.22 or later and the app to React 19.2.7 or later. Move Vite to 7 or 8. If the app runs on Cloudflare, replace the removed dev proxy with `@cloudflare/vite-plugin`.
5. If a custom server provides `getLoadContext`, make it return a `RouterContextProvider`. Move values into typed contexts created with `createContext`.
6. Upgrade to v8. Remove the future flags. Set `splitRouteModules` explicitly if the team wants the old single-chunk behavior.

Most failures in step 6 come from step 5. A plain object from `getLoadContext` now fails at runtime. Search for `getLoadContext` and for `context.` reads in loaders before upgrading.

## Review checklist

- The mode matches the data owner. Declarative mode when another library owns data. Data or framework mode when loaders own it.
- Every loader forwards `request.signal` to its fetches.
- Every action validates input with a schema and returns field errors with a 4xx status.
- Every action and loader that touches private data checks the session and scopes the query. Middleware checks are not authorization.
- Loaders return view models. No raw database rows reach loader data.
- Successful mutations redirect or rely on revalidation. No manual refetch after actions.
- Per-row pending and optimistic state uses fetchers. Page-level pending state uses `useNavigation`.
- Search and filter state lives in the URL.
- CI runs `react-router typegen` before the type checker.
- Server-only modules use the `.server.ts` suffix.
- Path and search params are validated with a schema in the loader.
- All current future flags are on. No `UNSAFE_` or `unstable_` imports in production code without a tracking issue.
- RSC APIs are used only where the team accepts unstable APIs.
- Remix v2 apps have a dated plan to move to React Router framework mode.
