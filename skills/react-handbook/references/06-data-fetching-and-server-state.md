# Data fetching and server state

[Back to the guide](index.md)

Most React apps spend more code on remote data than on anything else. A list comes from an API. A detail page comes from another endpoint. A form changes a record and three screens must show the change. None of that data belongs to the browser. The server owns it. The browser holds a copy that starts to age the moment it arrives.

This chapter treats that copy as a cache. It covers why fetching inside an Effect breaks in predictable ways and how TanStack Query, SWR and RTK Query fix those problems. It also covers router loaders and `use()` with cached promises. Cache keys, invalidation, prefetching and optimistic cache updates each get a section. The chapter ends with the long running argument about where server data should live and two debugging walkthroughs.

Forms and mutations driven by `<form action>` are in [Forms and Actions](07-forms-and-actions.md). Suspense boundaries and streaming are in [Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md). Fetching inside Server Components is in [Server Components](09-server-components.md). Client state libraries such as Redux Toolkit and Zustand are in [State design](05-state-design.md).

## Server state is a cache

Client state is data the browser owns. Examples are an open menu, a draft in a text box or the selected tab. Nobody else can change it. Server state is different in four ways:

- Someone else can change it at any time. Another user or a background job can edit the record you are showing.
- Reading it is slow and can fail.
- Many components want the same data at the same time.
- Your copy goes stale without any event in the browser telling you.

Those four properties create the real work. You must dedupe requests that several components start at once. You must decide when a copy is too old to show. You must refetch after a mutation and show something sensible while a request is in flight or after it fails. You must also throw away answers that arrive for a question nobody is asking anymore.

A 2023 commenter in the TanStack Query v5 launch thread put the core idea simply. The library is less about fetching and more about caching what was fetched. The first design question is therefore how each entry gets invalidated. [HN on Query as a cache](https://news.ycombinator.com/item?id=37941638)

Our synthesis: write the words "server cache" in design documents instead of "state". The word cache makes people ask the right questions. They ask what the key is. They ask how old an entry may get. They ask what invalidates it.

## Decision tests

Use these tests before choosing a tool for a new screen.

1. **Does the data come from a server you do not control in this render?** If yes, treat it as a cache. Do not copy it into `useState` or a global store as the source of truth.
2. **Does the route know what it needs before rendering?** If the URL alone determines the data, fetch in a router loader or start the request before the component suspends. That removes waterfalls by construction.
3. **Do several components read the same data?** If yes, you need deduplication and a shared cache. A query library or a framework data layer gives you that. A custom hook with an Effect does not.
4. **Does the screen mutate data that other screens show?** If yes, plan the invalidation story first. Choose key shapes that make "everything about project 7" one prefix.
5. **Is the app server rendered with React Server Components?** If yes, much read-only data can be fetched on the server. A client cache is still useful for interactive islands that refetch, paginate or update optimistically.
6. **Is the data realtime or collaborative?** If many users edit the same records and need to see each other's edits within a second, a request-response cache will fight you. Consider a sync engine or a subscription layer.
7. **Is this a one-off widget with a single request and no sharing?** A small Effect with cleanup is acceptable. Keep it local and keep the abort logic.

## Fetching in an Effect

For years the default tutorial fetched data in `useEffect` and stored it in `useState`. React's own guidance has moved away from that. The [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) page lists the problems: races, no caching, no server rendering and waterfalls. An April 2026 commenter called the pattern a widely documented antipattern. A comment in the same thread argued that most apps under-use a query library and hold too much server data as client state. [HN on fetching in useEffect](https://news.ycombinator.com/item?id=47698796) · [HN on server vs client state](https://news.ycombinator.com/item?id=47697266)

The fairest account came from an April 2025 commenter. People fetched in Effects because routers did not offer anything better at the time. Loaders in React Router and Remix and `beforeLoad` in TanStack Router arrived later. [HN on why Effects became the default](https://news.ycombinator.com/item?id=43616763)

### The race

Here is the naive version. It is still the most common code an assistant or a junior developer writes.

```tsx
export function useUserNaive(id: string, fetchUser: FetchUser) {
  const [user, setUser] = useState<User | null>(null);
  useEffect(() => {
    fetchUser(id, new AbortController().signal).then(setUser);
  }, [id, fetchUser]);
  return user;
}
```

Change `id` from 1 to 2 quickly. If the response for user 1 arrives after the response for user 2, the screen shows user 1 under the heading for user 2. A 2024 commenter used this exact case to criticize a widely shared article. The comment pointed readers to a query library instead. [HN on the fetch race](https://news.ycombinator.com/item?id=41031377)

The fix has two parts. The cleanup function aborts the old request and marks its result as unwanted. The result also records which id it belongs to. That record lets the hook derive "loading" without calling `setState` synchronously inside the Effect. The `set-state-in-effect` rule in eslint-plugin-react-hooks flags that synchronous call.

```tsx
type Result = { id: string; user?: User; error?: unknown };

export function useUser(id: string, fetchUser: FetchUser) {
  const [result, setResult] = useState<Result | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    fetchUser(id, controller.signal).then(
      (user) => {
        if (!controller.signal.aborted) setResult({ id, user });
      },
      (error: unknown) => {
        if (!controller.signal.aborted) setResult({ id, error });
      },
    );
    return () => controller.abort();
  }, [id, fetchUser]);

  if (result === null || result.id !== id) return { status: 'loading' } as const;
  if (result.error !== undefined) return { status: 'error', error: result.error } as const;
  return { status: 'success', user: result.user! } as const;
}
```

The tested copy includes a test that resolves the two responses out of order. The naive hook shows the wrong user. The fixed hook shows the right one. The `aborted` check matters even when the fetcher ignores the signal. A fake fetcher in a test or an SDK without abort support can still resolve late.

### The rest of the list

Fixing the race leaves other problems in place.

- **No cache.** Navigate away and back. The hook fetches again and shows a spinner again.
- **No deduplication.** Two components that call `useUser('7')` send two requests.
- **Waterfalls.** A child cannot start its request until the parent has rendered it. The parent may be waiting for its own data first.
- **Strict Mode double fetch.** In development, React mounts, unmounts and remounts each component. The Effect runs twice. Your cleanup must abort the first request. Since 19.3 this also happens during hydration.
- **No retry, no refetch on focus, no stale handling.** You write each of these by hand.

An October 2025 commenter gave the pragmatic version of this advice. An Effect is the right primitive for calling something outside React. For API calls you are better off using a library that already handles the sharp edges. The library itself is built on Effects. [HN on Effects and libraries](https://news.ycombinator.com/item?id=45618345)

**When an Effect is still fine.** One widget, one request, nothing shared and no navigation back to it. An example is a "latest release" badge in a settings page. Keep the abort logic and stop there.

## TanStack Query in practice

TanStack Query (formerly React Query) is the most common client cache in React. Version 5 is current. The library keeps a `QueryClient` with entries addressed by a query key. Components subscribe with `useQuery` or `useSuspenseQuery`. Mutations go through `useMutation`.

Define each query once with `queryOptions`. A component, a loader and a test then share the same key, function and timing.

```ts
export const projectKeys = {
  all: ['projects'] as const,
  lists: () => [...projectKeys.all, 'list'] as const,
  details: () => [...projectKeys.all, 'detail'] as const,
  detail: (id: string) => [...projectKeys.details(), id] as const,
  tasks: (id: string) => [...projectKeys.detail(id), 'tasks'] as const,
};

export const projectQuery = (id: string) =>
  queryOptions({
    queryKey: projectKeys.detail(id),
    queryFn: ({ signal }) => api.getProject(id, signal),
    staleTime: 30_000,
  });

export const tasksQuery = (projectId: string) =>
  queryOptions({
    queryKey: projectKeys.tasks(projectId),
    queryFn: ({ signal }) => api.getTasks(projectId, signal),
    staleTime: 30_000,
  });
```

The `signal` lets the library abort a request when nobody needs it anymore. That closes the race from the previous section without any code in the component.

### Know the defaults

The defaults surprise people more than any API. The [important defaults page](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) is short. Read it before you ship.

- `staleTime` is 0. Every cached entry is stale at once. A stale entry still renders immediately. It also refetches in the background when a new component mounts, when the window regains focus or when the network reconnects.
- `gcTime` is 5 minutes. An entry with no subscribers is dropped after that.
- Failed queries retry three times with backoff before the error shows.

A 2023 commenter warned that the old name `cacheTime` misled people. Most readers assumed it controlled how long data counts as fresh. That job belongs to `staleTime`. Version 5 renamed the option to `gcTime`. The new name says what it does: it controls garbage collection of unused entries. [HN on staleTime and cacheTime](https://news.ycombinator.com/item?id=37941069)

Our synthesis: set a project-wide `staleTime` default between 10 and 60 seconds for typical CRUD data. Override it per query. Use `Infinity` for data that changes only through your own mutations. Turn retries off in tests.

The payoff is real. A July 2026 commenter described pending, error and retry states as things they take for granted with the library. They said those states are where hand-rolled approaches grow fastest. [HN on pending and retry states](https://news.ycombinator.com/item?id=48918039)

## Cache keys

A query key is an array. TanStack Query hashes it deterministically. Object key order does not matter. Array order does. Keys match by prefix when you invalidate or cancel.

Three rules prevent most cache bugs:

1. **Every input to the query function goes into the key.** If the function reads `filters.status`, the key contains the filters. A missing input means two different requests share one entry. The user then sees data for the wrong filter.
2. **Keys are hierarchical.** Put the entity first and the identifier next. Put the sub-resource last. Then `['projects']` reaches every project entry. `['projects', 'detail', '7']` reaches project 7 and its tasks.
3. **One module owns the keys.** A key factory like `projectKeys` above means no component types a key by hand. Typos and shape drift disappear.

Teach the whole team how keys work. Most hand-written workarounds for "the cache did not update" are key mistakes in disguise.

Keys also define the data shape. `useQuery` stores the response. `useInfiniteQuery` stores pages and page params. A March 2026 commenter described an app that confused the two shapes for the same endpoint. TypeScript did not catch it because the types were structurally compatible at the use site. Give infinite queries their own key segment, such as `[...projectKeys.lists(), 'infinite', filters]`. [HN on infinite query shapes](https://news.ycombinator.com/item?id=47354434)

## Invalidation and mutations

After a mutation succeeds, some cached entries no longer match the server. You have three options.

- **Invalidate.** Mark matching entries stale. Active ones refetch at once. This is the default choice. It costs one extra request and it is always correct.
- **Write the response into the cache.** If the mutation returns the updated record, `setQueryData` on the detail key saves a request. Lists still need invalidation. Their order, counts and filters may have changed.
- **Update optimistically.** Write the expected result before the server answers. Roll back on error. Invalidate when the request settles.

Here is an optimistic rename that follows the [optimistic updates guide](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates).

```ts
export function useRenameProject() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, name }: { id: string; name: string }) => api.renameProject(id, name),
    onMutate: async ({ id, name }) => {
      const { queryKey } = projectQuery(id);
      // Stop an in-flight refetch from overwriting the optimistic value.
      await queryClient.cancelQueries({ queryKey });
      const previous = queryClient.getQueryData(queryKey);
      queryClient.setQueryData(queryKey, (old) => (old ? { ...old, name } : old));
      return { previous };
    },
    onError: (_error, { id }, result) => {
      if (result?.previous) queryClient.setQueryData(projectQuery(id).queryKey, result.previous);
    },
    // Returning the promise keeps the mutation pending until the refetch ends.
    onSettled: () => queryClient.invalidateQueries({ queryKey: projectKeys.all }),
  });
}
```

Four details carry the weight. `cancelQueries` stops a background refetch that would overwrite the optimistic value with old data. The snapshot in `previous` powers the rollback. `getQueryData(queryKey)` is typed because the key came from `queryOptions`. Invalidating `projectKeys.all` refreshes the list as well as the detail. The tests for this hook check the optimistic heading, the list refresh after success and the rollback after a rejected request.

For simple cases you can skip cache writes entirely. Render `mutation.variables` as a pending row while `isPending` is true. That approach touches no cache and has no rollback code.

### The critique of client-side invalidation

Not everyone likes this model. A 2024 commenter called it guess-based cache invalidation. Their point was that front-end-only keys force you to repeat business logic in `onMutate` and `onSettled` handlers. They argued for APIs designed to be syncable instead: versioned records, uniform CRUD and patches as mutations. Invalidation then means replacing one addressable record. [HN on guess-based invalidation](https://news.ycombinator.com/item?id=40874630)

The critique is fair when optimistic handlers start to recompute server rules. Sorting, totals, permissions and derived fields belong to the server. Our synthesis: keep optimistic updates to the one field the user just changed. Let invalidation fetch everything derived. If you find yourself writing a second copy of the business logic in the client, stop. Either accept a short loading state or move to a data layer that syncs records.

## SWR and RTK Query

TanStack Query is not the only cache. The two main alternatives differ mostly in scope.

| | TanStack Query | SWR | RTK Query |
|---|---|---|---|
| Unit of caching | Query key (array) | Key (string, array or function) | Endpoint plus serialized args |
| Invalidation | Key prefix match | `mutate(key)` or a key filter | Tags declared per endpoint |
| Mutations | `useMutation` with lifecycle hooks | `useSWRMutation` and `mutate` with `optimisticData` | Mutation endpoints that `invalidatesTags` |
| Lives in | Its own `QueryClient` | Its own cache provider | The Redux store |
| Best fit | Most client apps | Small apps and read-heavy pages | Apps already on Redux Toolkit |

[SWR](https://swr.vercel.app/docs/getting-started) is small and opinionated about stale-while-revalidate. Its [mutation API](https://swr.vercel.app/docs/mutation) supports `optimisticData`, rollback on error and revalidation after the update. It has fewer knobs than TanStack Query. That suits read-heavy pages well.

[RTK Query](https://redux-toolkit.js.org/rtk-query/overview) generates hooks from an API definition. It stores the cache in Redux. [Tags](https://redux-toolkit.js.org/rtk-query/usage/automated-refetching) connect mutations to the queries they invalidate. An April 2026 commenter described starting each project with Vite, Redux and RTK Query. They felt they missed nothing from newer stacks because they did not need server rendering. [HN on Redux plus RTK Query](https://news.ycombinator.com/item?id=47763226)

RTK Query's cache also produced one of the clearest stale data complaints in the dataset. A January 2025 commenter inherited an app where one user added an item. A second user then opened the list and saw the old cached version. They concluded that the browser's HTTP cache and proper `Cache-Control` headers should have handled caching instead. A reply pointed out that both TanStack Query and RTK Query let you configure or disable caching. It called the problem a usage error. Both comments are right. The default cache lifetime was wrong for multi-user data. The fix is a shorter lifetime or refetch on mount, not a different architecture. [HN on a stale multi-user list](https://news.ycombinator.com/item?id=42791186) · [HN on configuring cache behavior](https://news.ycombinator.com/item?id=42792203)

## Router loaders and prefetching

A router knows which route will render before any component runs. That makes it the best place to start requests. An October 2025 commenter compared component-level fetching to the N+1 query problem in an ORM. Each component fetches its own data. Nothing coordinates the requests. The router knows every component on the route and can do the coordination. A reply argued the same result comes from a data layer that dedupes requests behind a hook. [HN on routers and N+1 fetching](https://news.ycombinator.com/item?id=45760244) · [HN on deduplicating data layers](https://news.ycombinator.com/item?id=45763429)

The two views combine well. The loader starts requests early. The query cache dedupes and keeps the results. Here is a loader-shaped function that fills the cache for a project page.

```ts
export async function loadProjectPage(queryClient: QueryClient, projectId: string) {
  const [project, tasks] = await Promise.all([
    queryClient.ensureQueryData(projectQuery(projectId)),
    queryClient.ensureQueryData(tasksQuery(projectId)),
  ]);
  return { project, tasks };
}
```

In [React Router data mode](https://reactrouter.com/start/data/data-loading) you call it from a route `loader`. In framework mode you call it from `clientLoader`, or you fetch on the server in `loader`. TanStack Router passes the query client through router context and calls it from `loader`. `ensureQueryData` returns cached data when it exists and fetches only when it does not. The components still use `useQuery` or `useSuspenseQuery` with the same options. They read from a warm cache.

React Router also revalidates loader data after a route [action](https://reactrouter.com/start/data/actions) completes. Many apps need no separate invalidation code for that reason. An October 2025 commenter noted that React Router loaders run on the frontend with ergonomics close to server-side data loading. They added that tRPC or oRPC remove much of the ceremony of a typed API. [HN on client loaders](https://news.ycombinator.com/item?id=45769096)

Details of each router are in [React Router and Remix](13-react-router-and-remix.md) and [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md).

**Prefetching without a loader.** Hover and focus are good signals. Call `queryClient.prefetchQuery(projectQuery(id))` from `onPointerEnter` on a link. Inside a component that is about to suspend, use `usePrefetchQuery` to start a sibling request first. The [prefetching guide](https://tanstack.com/query/latest/docs/framework/react/guides/prefetching) covers both. Prefetches of non-critical data can swallow errors. The real query retries when it mounts.

## `use()` with cached promises

React 19 added `use(promise)`. A component calls it during render. If the promise is pending, the component suspends and the nearest Suspense boundary shows its fallback. If it rejects, the nearest error boundary catches it.

The catch is in the [use reference](https://react.dev/reference/react/use). The promise must be stable across renders. A promise created during render is a new promise every time. The component suspends again and again. React warns that a component was suspended by an uncached promise.

A library maintainer explained the mechanism on HN when React 19 shipped. `use` attaches status fields to the promise and checks that you pass the same promise each time. Keeping one promise per cache entry outside the component tree is the data library's job. The comment described that store as an async `Map`. [HN on use and cached promises](https://news.ycombinator.com/item?id=42333383)

Here is that async map in its smallest useful form.

```ts
const cache = new Map<string, Promise<User>>();

export function fetchUserCached(id: string): Promise<User> {
  let promise = cache.get(id);
  if (!promise) {
    promise = api.getUser(id);
    cache.set(id, promise);
    // Do not keep failures. The next attempt after an error fetches again.
    promise.catch(() => cache.delete(id));
  }
  return promise;
}

export function invalidateUser(id: string) {
  cache.delete(id);
}
```

```tsx
export function UserName({ id }: { id: string }) {
  const user = use(fetchUserCached(id));
  return <span>{user.name}</span>;
}
```

This works for a demo and for data that never changes during a session. It has no expiry and no background refresh. It never evicts entries. Once you need those things you are rebuilding a query library. A January 2026 commenter argued the core of `useQuery` fits in under 50 lines and that owning the code is better. That is true for the core idea. The remaining hundreds of lines handle focus refetch, retries, garbage collection and race-free cancellation. [HN on writing your own useQuery](https://news.ycombinator.com/item?id=46691268)

Where `use()` shines is with promises created somewhere else. A Server Component can start a fetch and pass the promise to a Client Component as a prop. The client calls `use(promise)` and streams in when the data arrives. That pattern is covered in [Server Components](09-server-components.md).

**Testing note.** A component that suspends on first render needs its initial render inside `await act(async () => render(...))`. With a bare `render` followed by `findByText`, the test in the scratch project stayed on the fallback.

## The disagreement: state library or server cache

This is the most repeated argument in React threads about data. Both sides have production evidence.

**The server-cache side.** Server data goes in a query cache. The rest is small enough for `useState`, `useReducer`, context or a tiny store. This is the majority view in 2025 and 2026 threads. The April 2026 comment quoted earlier is typical: most apps should be a function of server state, not client state. [HN on server vs client state](https://news.ycombinator.com/item?id=47697266)

**The store side.** Some teams keep server data in Redux, MobX or Zustand. A January 2025 commenter listed the churn they lived through: Flux, Redux, MobX, Relay, Redux Toolkit, context, Zustand, Jotai, Recoil, then React Query. They wondered what comes next. Teams with large normalized models sometimes prefer one store with entities by id. Every screen then sees the same record object. [HN on state library churn](https://news.ycombinator.com/item?id=42637268)

**The sync-engine side.** A growing group argues that both request-response approaches are the wrong layer. An October 2025 commenter had worked with a sync engine for a year. They described it as the first real step forward since React. The engine handled distributed syncing and optimistic updates without hand-written invalidation. [HN on sync engines](https://news.ycombinator.com/item?id=45523888)

**The skeptic side.** A January 2026 commenter described React work as an endless stream of cache invalidation bugs. [HN on invalidation bugs](https://news.ycombinator.com/item?id=46689654)

Our synthesis: the choice depends on four conditions.

- **Choose a server cache** (TanStack Query, SWR, RTK Query or a framework loader) when data comes from REST or RPC endpoints, mutations are explicit and a second of staleness is acceptable. This covers most business apps.
- **Choose a normalized store** when one entity appears in many views with local edits that must stay consistent before the server confirms. Examples are a design tool or a spreadsheet. RTK Query on top of Redux, or a store with entity adapters, keeps one copy of each record.
- **Choose a sync engine** when many users edit the same data at once, offline use matters or latency for every interaction must be near zero. Expect to design the server schema around sync. Expect a new dependency at the core of the app.
- **Choose server rendering with RSC or loaders** when pages are mostly read-only and the first paint matters most. Keep a client cache for the interactive parts.

The rule that holds across all four: never keep two writable copies of the same server record. If the query cache holds the project, do not also copy it into Zustand on success. A January 2026 commenter showed a related trap. Seeding a store from data that already exists means waiting a render cycle unless the store supports an initializer. TanStack Query's `initialData` acts like a `useState` initializer. [HN on initialData](https://news.ycombinator.com/item?id=46694913)

## Debugging walkthrough: a request waterfall

**Symptom.** The project page takes about 900 ms to show its task list on a fast connection. The API answers each request in about 300 ms. Users see the project header, then a second spinner, then the tasks.

**Step 1. Look at the network panel, not the code.** Sort requests by start time. The tasks request starts exactly when the project request ends. Two sequential requests with no data dependency is the signature of a waterfall. A September 2025 commenter listed waterfall requests and network latency as the usual causes of slow React apps. Render cost was not on their list. [HN on what makes React apps slow](https://news.ycombinator.com/item?id=45256417)

**Step 2. Ask whether the second request needs the first response.** The tasks endpoint takes the project id. The id comes from the URL. The tasks request does not need the project at all. The dependency is accidental. It comes from the component tree.

**Step 3. Find the tree shape that causes it.**

```tsx
export function ProjectPageSlow({ projectId }: { projectId: string }) {
  const { data: project } = useSuspenseQuery(projectQuery(projectId));
  return (
    <section>
      <h1>{project.name}</h1>
      <Suspense fallback={<p>Loading tasks</p>}>
        <TaskList projectId={projectId} />
      </Suspense>
    </section>
  );
}
```

`useSuspenseQuery` suspends the parent until the project arrives. `TaskList` is not rendered until then. Its own `useSuspenseQuery` for tasks therefore cannot start. The same thing happens with `use()` and with fetch-in-Effect code. Any child that fetches only when rendered waits for its parent.

**Step 4. Fix it at the highest level that knows the inputs.** In order of preference:

1. **Route loader.** `loadProjectPage` starts both requests with `Promise.all` before rendering. This is the best fix when a router is present.
2. **Prefetch before suspending.** Start the independent request in the parent before it suspends.

```tsx
export function ProjectPageFast({ projectId }: { projectId: string }) {
  usePrefetchQuery(tasksQuery(projectId));
  const { data: project } = useSuspenseQuery(projectQuery(projectId));
  return (
    <section>
      <h1>{project.name}</h1>
      <Suspense fallback={<p>Loading tasks</p>}>
        <TaskList projectId={projectId} />
      </Suspense>
    </section>
  );
}
```

3. **`useSuspenseQueries` in the parent** when one component needs both results.

**Step 5. Prove it with a test.** The tested copy uses a fake API that records the order of calls. For the slow page, only `project` starts before the first response. For the fast page and the loader, both requests start before either resolves. The test fails if someone later moves the prefetch below the suspending call.

**Real dependencies stay sequential.** Sometimes the second request does need the first response. An example is fetching tasks by `project.boardId`. Then the waterfall is real. You can only move it. Ask the backend for one endpoint that returns both. Or do the join in a loader or Server Component near the database. A September 2025 commenter noted that Relay solved this before RSC by hoisting each component's data needs into one query. [HN on Relay and waterfalls](https://news.ycombinator.com/item?id=45255271)

**History worth knowing.** During the React 19 release candidate, a change to how Suspense rendered siblings turned parallel loads into sequential ones. Apps that started fetches by rendering sibling components were hit. A June 2024 commenter noted the change mainly affected teams that used Suspense for parallel loading without route loaders. React 19 shipped with sibling pre-warming. Code that starts requests before suspending never depended on that detail. [HN on the Suspense sibling change](https://news.ycombinator.com/item?id=40709775)

## Debugging walkthrough: a stale list after a rename

**Symptom.** A user renames a project on its detail page. The heading updates. They go back to the project list. The old name is still there. A reload shows the new name.

**Step 1. Open TanStack Query Devtools.** Find the entries for this project. There are two: `['project', '7']` for the detail and `['projects', 'list']` for the list. The list entry shows status `success` and is not stale.

**Step 2. Read the mutation's `onSettled`.**

```ts
onSettled: () => queryClient.invalidateQueries({ queryKey: ['project', id] }),
```

The detail used a singular `project` key and the list used plural `projects`. Two developers wrote keys by hand in different files. Prefix matching found nothing under `['projects']`. The list kept its old copy. It looked fresh because a project-wide `staleTime` of 60 seconds had not run out.

**Step 3. Fix the cause, not the symptom.** Adding a second `invalidateQueries` call for the list would work today. It would break again with the next screen that shows project names. Move every key into the `projectKeys` factory. Invalidate `projectKeys.all` after any project mutation. The rename test in the tested copy asserts that the list shows the new name after the server confirms.

**Step 4. Check the shapes too.** While in Devtools, look for one endpoint cached under the same key by both `useQuery` and `useInfiniteQuery`. The first stores an array. The second stores `{ pages, pageParams }`. Whichever writes last wins. The other component then crashes or renders nothing. Give the infinite variant its own key segment.

**Step 5. Decide whether `staleTime` was right.** Sixty seconds is fine for data only this user changes. For shared data that other users edit, the January 2025 multi-user complaint above applies. Shorten `staleTime` for that query. Keep refetch on window focus. Or push changes from the server.

## Testing data code

- Create a new `QueryClient` per test with `retry: false`. Shared clients leak cache entries between tests.
- Replace the transport, not the hooks. Spy on the API module, or use MSW for HTTP. Then the real cache logic runs. [Testing](18-testing.md) covers MSW.
- Control timing with deferred promises. Assert what the user sees between "request started" and "response arrived". The optimistic and waterfall tests in this chapter depend on that.
- Wrap renders that suspend on first paint in `await act(async () => ...)`.

## Review checklist

- [ ] No server data is fetched in an Effect unless it is a single unshared request with abort cleanup.
- [ ] Every query key comes from a key factory. Every input to the query function is in the key.
- [ ] Infinite and regular queries for one endpoint use different keys.
- [ ] `staleTime` is set deliberately per data type. The team knows the difference from `gcTime`.
- [ ] Every mutation invalidates a prefix wide enough to cover lists, details and counts.
- [ ] Optimistic updates cancel in-flight queries, snapshot previous data, roll back on error and invalidate on settle.
- [ ] Optimistic handlers change only the field the user edited. No business rules are copied into the client.
- [ ] Routes with known inputs start their requests in a loader or prefetch. No child waits on a parent for data it does not need.
- [ ] Promises passed to `use()` come from a cache, a loader or a Server Component. None are created during render.
- [ ] No server record has two writable copies, such as one in the query cache and one in a store.
- [ ] Tests use a fresh `QueryClient` with retries off and control response timing explicitly.
