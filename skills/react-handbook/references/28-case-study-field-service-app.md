# Case study: a field-service work-order app

[Back to the guide](index.md)

This chapter follows one fictional product from requirements to its first production incident. The product is a work-order system for a company that repairs commercial kitchens. Dispatchers plan the day on desktop browsers in an office. Technicians close jobs on phones in basements, plant rooms and car parks. The numbers in this chapter are planning values, not measurements. The point is to make the decisions from the earlier chapters interact in one system and to show where they pull against each other.

The design leans on practitioner reports from Hacker News (HN). Several reports describe the same weak spot. An app that works well on fast office Wi-Fi falls apart on a flaky link. One 2024 commenter used an expense app while travelling and kept creating duplicate entries. The cause was tapping submit twice after a slow request looked failed. A 2025 commenter called the same family of failures the elevator problem. A server-driven UI simply stops working when the signal drops. Those two reports shaped most of this design. [HN on duplicate entries over a slow link](https://news.ycombinator.com/item?id=41743405) · [HN on the elevator problem](https://news.ycombinator.com/item?id=43884643)

## Requirements before architecture

The product team wrote the requirements as user outcomes. The engineering team then added the constraints that each outcome implies.

| Actor | Outcome | Constraint it implies |
|---|---|---|
| Dispatcher | Sees today's jobs for a region and reassigns a job in one gesture | Board updates within seconds of a technician's change. A reassignment must not silently overwrite a newer change. |
| Dispatcher | Works a full shift in one browser tab | Long-lived tabs survive deploys. |
| Technician | Opens the day's jobs with no signal | Job list and job details are on the device before the technician arrives. |
| Technician | Records an outcome with no signal | Writes are durable on the device and sync later in order. |
| Technician | Never creates a duplicate completion | Every write carries an idempotency key. The server dedupes. |
| Technician | Knows whether the office has the update | The UI distinguishes "saved on this device" from "saved". |
| Both | Uses the app with a keyboard or a screen reader | Semantic controls, live announcements and no drag-only interactions. |
| Company | Customer data stays inside its tenant | Authorization on every server entry point. No client-side trust. |

Two non-functional targets came from the operations lead. A technician's outcome should reach the dispatcher board within one minute when the phone has any signal. A phone without signal for a full day must still hold every outcome and sync it in order later.

One requirement was rejected. The first draft asked for full offline editing of customer records with merge on reconnect. A 2026 author of an offline sync engine listed what actually makes sync hard. Convergence is a small part. Durable writes, lost acknowledgements, authorization changes and explaining failures are the hard parts. The team scoped offline writes to job outcomes only. Each outcome is an append-only event against one job. That scope removes most merge problems. [HN on the hard parts of offline sync](https://news.ycombinator.com/item?id=49142812)

## Decision tests and the architecture decision

The team ran the decision tests from [Choosing an architecture](11-choosing-an-architecture.md). The answers differed for the two user groups.

| Test | Dispatcher console | Technician app |
|---|---|---|
| Must the first view work with no network? | No | Yes |
| Are users signed in all day? | Yes | Yes |
| Does SEO or a public first paint matter? | No | No |
| How long does a tab or app session live? | A full shift | Days, as an installed web app |
| Is the link reliable? | Office Wi-Fi | Often absent |
| Where should writes queue when offline? | Nowhere. Show an error. | On the device |

Practitioners split on server rendering for apps like this. A 2026 contractor who built B2B single-page apps for a decade argued that daily professional users load the hashed assets once per release. After that the app runs from the browser cache. Per-interaction server round trips then cost more than the first download. A 2025 commenter made the same point about line-of-business apps where 100 KB of JavaScript is irrelevant. Another 2025 commenter asked why teams pull server rendering into B2B apps at all. A 2026 commenter found a Vite SPA with a small router far simpler than a server-first framework for this class of app. [HN on SPAs for daily B2B users](https://news.ycombinator.com/item?id=47286847) · [HN on bundle size in line-of-business apps](https://news.ycombinator.com/item?id=43957422) · [HN on SSR in B2B apps](https://news.ycombinator.com/item?id=45259445) · [HN on Vite SPAs versus server-first frameworks](https://news.ycombinator.com/item?id=50030476)

The other side also had a fair case. A 2026 commenter listed the conditions under which a SPA works well. One condition was that no users live in remote places or on poor connections. The technician app fails that test. But a server-rendered page fails it worse. A 2025 commenter argued that a well-built PWA beats server rendering on a bad link when the product is really an app. Immutable cached assets plus stale-while-revalidate data keep the app usable while it updates. A 2025 commenter added that the risky designs sit in the middle. They cannot decide whether they are online or offline by default. [HN on when SPAs work](https://news.ycombinator.com/item?id=49595921) · [HN on PWAs over iffy internet](https://news.ycombinator.com/item?id=44305814) · [HN on the risky middle ground](https://news.ycombinator.com/item?id=43616846)

The decision record read as follows. The handbook presents it as one reasonable outcome, not the only one.

1. One repository with three packages. `core` holds the domain types, Zod schemas and server-side business rules. `console` is the dispatcher app. `field` is the technician app.
2. `console` runs on a framework with Server Components and Server Functions. The board is server-rendered on first load. Dispatcher mutations are Server Functions. Dispatchers are always online. An error message is the right behavior when they are not.
3. `field` is a client-rendered installable web app built with Vite and a router. A service worker caches the app shell. TanStack Query holds server state and persists it to IndexedDB. Writes go to a durable outbox.
4. Every write from either app ends in the same `core` function. The transports differ. The rules do not.
5. A known risk was accepted for launch. The outbox replays writes by calling the same Server Function that the console uses. The function was typed and already secured. The team noted that Server Function ids are build-specific and scheduled a versioned endpoint for the second release. The incident at the end of this chapter is that risk arriving early.

A 2026 commenter described the trade the team made for `console`. A server-first default renders as much as possible on the server. The cost is that pages do not work offline and every change waits for the server to acknowledge it. That cost is fine for dispatchers and wrong for technicians. [HN on server-first defaults and offline use](https://news.ycombinator.com/item?id=47711254)

See [Next.js](12-nextjs.md), [React Router and Remix](13-react-router-and-remix.md) and [Vite SPAs, TanStack and other frameworks](14-vite-spas-tanstack-and-other-frameworks.md) for the framework details. This chapter stays framework-neutral where it can.

## The data model

The model follows from two rules. A job changes through versioned writes. A client retry must never apply a write twice.

| Record | Purpose | Key rules |
|---|---|---|
| `WorkOrder` | One job at one site | `version` increments on every change. Status moves through `scheduled`, `en_route`, `on_site`, then `completed` or `needs_follow_up`. |
| `Assignment` | Which technician owns a job | Changing it bumps the work order version. Reassigning a completed job is rejected. |
| `CompletionReceipt` | The stored result of one completion | Unique on `(userId, idempotencyKey)`. A replay returns the stored receipt. |
| `JobEvent` | Append-only change log per tenant | Feeds the dispatcher push channel and the audit trail. |
| `Technician` | Profile and skills | Contact details and pay rates never leave the server in list views. |

The client types live in `core` and stay narrow. The schema is shared by the form, the outbox and the server. The discriminated union makes the follow-up case require a longer note.

```ts
export type WorkOrder = {
  id: string;
  customerName: string;
  address: string;
  status: WorkOrderStatus;
  technicianId: string | null;
  version: number;
  // Set only on the technician device. 'queued' means the change sits in the outbox.
  syncState?: 'synced' | 'queued';
};

const base = {
  workOrderId: z.string().min(1),
  idempotencyKey: z.uuid(),
  expectedVersion: z.coerce.number().int().nonnegative(),
};

export const completionSchema = z.discriminatedUnion('outcome', [
  z.object({ ...base, outcome: z.literal('completed'), notes: z.string().trim().max(2000) }),
  z.object({
    ...base,
    outcome: z.literal('needs_follow_up'),
    notes: z.string().trim()
      .min(10, 'Describe what the next visit needs (at least 10 characters).')
      .max(2000),
  }),
]);
export type Completion = z.infer<typeof completionSchema>;
```

`expectedVersion` is the optimistic concurrency token. The client sends the version it saw. The server rejects the write if the job moved on. That rule turns "the dispatcher reassigned the job while the technician was in a basement" into a visible conflict instead of a silent overwrite. [TypeScript](17-typescript.md) covers why the schema sits at the boundary.

## Server-state design

Both apps keep server data in TanStack Query. Neither app copies server data into a global client store. [Data fetching and server state](06-data-fetching-and-server-state.md) explains that split in depth.

### The dispatcher board

The board is a query keyed by day and region. A server-sent event stream announces `JobEvent` rows. The client reacts to each event by invalidating the matching keys. It does not patch the cache from the event body. Invalidation keeps one source of truth for the shape of a work order. The `staleTime` of 15 seconds stops focus changes from refetching a board that the push channel already keeps fresh.

Reassignment uses an optimistic cache update with rollback. The dispatcher sees the card move at once. A version conflict puts it back.

```ts
export const workOrderKeys = {
  all: ['work-orders'] as const,
  day: (day: string) => [...workOrderKeys.all, 'day', day] as const,
};

export function useReassign(api: DispatchApi, day: string) {
  const queryClient = useQueryClient();
  const key = workOrderKeys.day(day);

  return useMutation({
    mutationFn: api.reassign,
    onMutate: async (input) => {
      await queryClient.cancelQueries({ queryKey: key });
      const previous = queryClient.getQueryData<WorkOrder[]>(key);
      queryClient.setQueryData<WorkOrder[]>(key, (orders) =>
        orders?.map((o) =>
          o.id === input.workOrderId ? { ...o, technicianId: input.technicianId } : o,
        ),
      );
      return { previous };
    },
    onError: (_error, _input, context) => {
      if (context?.previous) queryClient.setQueryData(key, context.previous);
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: workOrderKeys.all }),
  });
}
```

Three details matter. `cancelQueries` stops an in-flight refetch from overwriting the optimistic state. The snapshot travels in the mutation context. That avoids a module-level variable that two quick reassignments would share. `onSettled` refetches on both success and failure. After a conflict the board shows what the server holds now. The tested version checks that the card moves, returns on a 409, and triggers a refetch. [TanStack on optimistic updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)

A 2025 commenter pushed back on the claim that component-level fetching must produce uncoordinated requests. A data layer that deduplicates by key solves that problem without moving every fetch into the router. The board uses that approach. The route loader prefetches the day key. Components read the same key without a second request. [HN on deduplicating requests in a data layer](https://news.ycombinator.com/item?id=45763429)

### The technician app

The technician app sets `networkMode: 'offlineFirst'` on its queries. It persists the query cache to IndexedDB. At the start of a shift the app prefetches the day's jobs and their details while the phone still has signal. With no signal, the app serves the persisted data and marks it with its fetch time. A 2025 commenter who builds mobile apps described the same pattern. They store React Query caches in user storage for offline access. They also argued that the app should show live server reachability. The phone's signal bars do not prove the server is reachable. The technician app shows a small "Last synced 09:42" line for that reason. [HN on persisted query caches and reachability](https://news.ycombinator.com/item?id=45797690) · [TanStack on network mode](https://tanstack.com/query/latest/docs/framework/react/guides/network-mode)

Writes do not use TanStack Query's paused mutations for durability. A paused mutation lives in memory until the persister writes it. Its function must be restorable after a reload. The team wanted an explicit queue it could inspect, report on and test. That queue is the outbox.

## The outbox

Each completion becomes an outbox entry keyed by its idempotency key. The store is IndexedDB in production and a map in tests. A flush runs on app start, on the `online` event, after each new entry and on a timer.

```ts
export async function flushOutbox(
  store: OutboxStore,
  send: (payload: Completion) => Promise<SendResult>,
  now: number,
): Promise<FlushReport> {
  const report: FlushReport = { sent: [], conflicts: [], pending: 0 };
  const entries = await store.list();

  for (let i = 0; i < entries.length; i++) {
    const entry = entries[i];
    if (entry.nextAttemptAt > now) {
      report.pending++;
      continue;
    }
    const result = await send(entry.payload);
    if (result.kind === 'ok') {
      await store.remove(entry.key);
      report.sent.push(entry.key);
    } else if (result.kind === 'conflict') {
      await store.remove(entry.key);
      report.conflicts.push({ key: entry.key, message: result.message });
    } else {
      const attempts = entry.attempts + 1;
      await store.put({ ...entry, attempts, lastError: result.error,
        nextAttemptAt: now + backoffMs(attempts) });
      // The link is probably down. Keep the remaining entries in order for the next flush.
      report.pending += entries.length - i;
      break;
    }
  }
  return report;
}
```

The send result has three kinds on purpose. `ok` removes the entry. `conflict` means the server refused for a business reason. Retrying cannot help. The entry leaves the queue and the technician sees the message. `retry` means the transport failed. The flush stops at the first retry. Later entries for the same job must not jump ahead of an earlier one. A broken link would fail them anyway.

Backoff doubles per attempt up to five minutes. The tests pin down the ordering rule, the conflict rule and the backoff boundary. They run in milliseconds. That makes them the cheapest place to catch a regression in the most important client behavior.

## Forms with Actions and optimistic updates

The completion form is a React 19 Action form. `useActionState` owns the submission result. `useOptimistic` shows the new status during the request. `useFormStatus` drives the button. [Forms and Actions](07-forms-and-actions.md) covers these hooks in depth. This section shows how they combine with the outbox.

```tsx
export function CompleteJobForm({ workOrder, submit, newKey = () => crypto.randomUUID() }: Props) {
  // One key per form instance. A double tap sends the same key twice and the server dedupes it.
  const [idempotencyKey] = useState(newKey);
  const [shownStatus, setShownStatus] = useOptimistic<WorkOrderStatus>(workOrder.status);
  const notesId = useId();
  const notesErrorId = useId();

  const [state, formAction] = useActionState(
    async (_prev: FormState, formData: FormData): Promise<FormState> => {
      const parsed = completionSchema.safeParse({
        outcome: formData.get('outcome'),
        notes: formData.get('notes'),
        idempotencyKey,
        workOrderId: workOrder.id,
        expectedVersion: workOrder.version,
      });
      if (!parsed.success) {
        const notesIssue = parsed.error.issues.find((i) => i.path[0] === 'notes');
        return {
          status: 'invalid',
          notesError: notesIssue?.message ?? 'Check the form and try again.',
          outcome: String(formData.get('outcome') ?? 'completed'),
          notes: String(formData.get('notes') ?? ''),
        };
      }
      setShownStatus(parsed.data.outcome);
      const result = await submit(parsed.data);
      if (result.kind === 'rejected') return { status: 'rejected', message: result.message };
      return { status: 'done', result: result.kind };
    },
    { status: 'idle' },
  );

  const invalid = state.status === 'invalid' ? state : null;

  return (
    <section aria-labelledby={`${notesId}-title`}>
      <h2 id={`${notesId}-title`}>
        {workOrder.customerName}: <span data-testid="job-status">{statusLabel[shownStatus]}</span>
      </h2>
      <form action={formAction}>
        {/* outcome radios with defaultChecked from invalid?.outcome */}
        <label htmlFor={notesId}>Notes</label>
        <textarea
          id={notesId}
          name="notes"
          defaultValue={invalid?.notes ?? ''}
          aria-invalid={invalid ? true : undefined}
          aria-describedby={invalid ? notesErrorId : undefined}
        />
        {invalid && <p id={notesErrorId}>{invalid.notesError}</p>}
        <SubmitButton />
      </form>
      <p role="status">
        {state.status === 'done' && state.result === 'synced' && 'Job saved.'}
        {state.status === 'done' && state.result === 'queued' &&
          'Saved on this device. It will sync when you are back online.'}
      </p>
      {state.status === 'rejected' && <p role="alert">{state.message}</p>}
    </section>
  );
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Saving…' : 'Save outcome'}
    </button>
  );
}
```

The `submit` prop hides the transport. In the field app it tries the network once with a short timeout. On a transport failure it writes the entry to the outbox. It also writes the outcome into the persisted query cache with `syncState: 'queued'` and returns `queued`. On success it updates the cache and returns `synced`. On a business refusal it returns `rejected`. The form never needs to know which path ran.

Several choices in this form came from failures the team expected.

- **The idempotency key lives in state, not in the submit handler.** A double tap sends two submissions with the same key. React queues Actions from the same `useActionState` in order. The server stores the first receipt and returns it for the second call. This directly answers the duplicate-entry report above.
- **The optimistic status reverts on its own.** `useOptimistic` shows the new value only while the Action runs. If the server rejects the write, the heading falls back to the confirmed status without rollback code. If the write succeeds, the parent has already updated the confirmed value. The heading does not flicker.
- **Validation errors keep the input.** React resets an Action form after the Action completes. The invalid state carries the typed notes and the chosen outcome back as default values. The test types a short note, submits and checks that the text and the radio survive.
- **"Saved on this device" is a different message from "Job saved."** Technicians must never believe the office has a change that only the phone has.

A 2025 commenter warned that optimistic layers can fight server updates. Local diffs and server diffs end up competing at every level. The form avoids that by keeping one rule. The optimistic value is display-only and lives for one request. The confirmed value only changes when the server or the outbox says so. [HN on optimistic layers fighting server updates](https://news.ycombinator.com/item?id=42793642) · [react.dev on useOptimistic](https://react.dev/reference/react/useOptimistic) · [react.dev on useActionState](https://react.dev/reference/react/useActionState)

The component tests cover four paths. The first is the pending state with the optimistic status. The second is a rejection that rolls the status back and shows an alert. The third is a validation error that keeps the input and links the message to the field. The fourth is the queued message. The tests use a deferred promise for the server. That makes "during the request" an explicit step instead of a race.

## Auth and Server Function security

Every Server Function is a public HTTP endpoint. The framework generates the route. Attackers can call it without the UI. [Server Functions](10-server-functions.md) and [Security](24-security.md) make this case in full. A member of the Next.js team said the same in a 2025 thread. Newer builds strip unused functions and use unguessable ids. Neither removes the need for authentication and authorization inside each function. [HN on treating Server Actions as public endpoints](https://news.ycombinator.com/item?id=42794723) · [react.dev on use server](https://react.dev/reference/rsc/use-server)

The team put every rule in one plain function that takes its dependencies as arguments. The Server Function and the later HTTP endpoint are thin wrappers.

```ts
export async function completeWorkOrderCore(
  deps: { repo: CompletionRepo; now: () => Date },
  session: Session,
  input: unknown,
): Promise<CompleteResult> {
  if (!session) return { ok: false, code: 'unauthenticated', message: 'Sign in again.' };

  const parsed = completionSchema.safeParse(input);
  if (!parsed.success) return { ok: false, code: 'invalid', message: 'The completion is not valid.' };
  const c = parsed.data;

  // A retry from the outbox or a double tap returns the first result.
  const prior = await deps.repo.findReceipt(session.userId, c.idempotencyKey);
  if (prior) return { ok: true, receipt: prior };

  const order = await deps.repo.findForUpdate(c.workOrderId);
  if (!order) return notFound;
  // Technicians may close only their own jobs. Answer "not found" so ids cannot be probed.
  if (session.role === 'technician' && order.technicianId !== session.userId) return notFound;

  if (order.version !== c.expectedVersion || order.status === 'completed') {
    return { ok: false, code: 'conflict', message: 'This job changed since you opened it. Refresh and check.' };
  }

  const receipt = await deps.repo.complete({
    workOrderId: order.id, userId: session.userId, idempotencyKey: c.idempotencyKey,
    outcome: c.outcome, notes: c.notes, at: deps.now(),
  });
  return { ok: true, receipt }; // a narrow DTO, never the database row
}
```

```ts
'use server';
import { completeWorkOrderCore, type CompleteResult } from '@acme/core/completion';
import { getSession, repo } from '@/server/context';

export async function completeWorkOrder(input: unknown): Promise<CompleteResult> {
  const session = await getSession();
  return completeWorkOrderCore({ repo, now: () => new Date() }, session, input);
}
```

The rules in this code each answer a concrete threat.

- **The argument type is `unknown`.** TypeScript types on a Server Function describe what the honest client sends. They say nothing about what an attacker sends. Zod parses the input inside the function.
- **The session comes from the server.** The function never accepts a user id or a role from the client.
- **The idempotency lookup is scoped to the user.** A key from another account cannot replay that account's receipt.
- **Ownership failures return "not found".** A technician probing other job ids learns nothing about which ids exist.
- **The result is a DTO.** The database row holds the customer's contact details and internal cost fields. None of them cross the boundary.
- **The receipt table has a unique constraint.** Two simultaneous replays from two tabs cannot both insert. The loser reads the winner's receipt.

The unit tests cover the cross-technician case, the replay case and the stale version case. They run without a server. That was the main reason for the dependency-injected core.

Two build-time guards protect the other direction. Modules with database access import `server-only`. A client import then fails the build. A 2024 commenter pointed out the limit of that guard. It only protects files someone remembered to tag. The default is still to expose what a client imports. A 2025 commenter described the two poison-pill imports as explicit and checked. Both views are right. The team added a lint rule that requires the import in every file under `server/`. [HN on the limits of server-only](https://news.ycombinator.com/item?id=41018420) · [HN on server-only and client-only imports](https://news.ycombinator.com/item?id=46243214)

The console prototype already ran on React 19.2 in December 2025. It was internal, but its Server Function endpoints were reachable from the office network. The team patched for CVE-2025-55182 within a day of the December 3 disclosure. They patched again after the December 11 follow-up. That experience is why the console's dependency update path is rehearsed and fast. [Tabletop exercises](29-tabletop-exercises.md) rehearses that patch window.

## Accessibility

Field conditions change what "accessible" means in practice. Technicians wear gloves, work in glare and often use one hand. Dispatchers include keyboard-only users. The team applied [Accessibility](16-accessibility.md) with these specific decisions.

- **Native controls first.** Outcome selection uses radio buttons in a `fieldset` with a `legend`. Buttons are `button` elements. A 2026 commenter observed that JS-heavy apps make it as easy to write a clickable `div` as a real button. With the `div`, teams forget keyboard handling and roles. Code review rejects clickable `div` elements outright. [HN on clickable divs in JS-heavy apps](https://news.ycombinator.com/item?id=48477294)
- **Large targets.** Primary actions are at least 44 by 44 CSS pixels. That exceeds the WCAG 2.2 minimum of 24 by 24.
- **Errors tied to fields.** The notes field gets `aria-invalid` and `aria-describedby` pointing at the message. The test asserts the accessible description, not a CSS class.
- **Announcements in a stable live region.** The `role="status"` paragraph renders empty on first paint. Screen readers then register the region before the message arrives. Rejections use `role="alert"`.
- **A keyboard path for drag and drop.** Dispatchers can drag a card to a technician lane. Each card also has a "Reassign" menu button. WCAG 2.2 requires an alternative to dragging movements.
- **Focus after navigation.** After a job closes, focus moves to the next job's heading. A visually hidden live message announces the change.

The team's Playwright suite runs an axe scan on four key screens. The scan catches missing names and contrast regressions. It does not prove the flows work with a screen reader. A tester runs the completion flow with VoiceOver and TalkBack before each release.

## The testing pyramid

The team sized each layer by what it can prove and how much it costs. [Testing](18-testing.md) explains the tools.

| Layer | What it covers | Count at launch | Runs on |
|---|---|---|---|
| Unit | `completeWorkOrderCore`, the outbox, schemas, the send adapter | About 120 | Every commit, under 10 seconds |
| Component | Forms, board cards, offline banner, with React Testing Library | About 60 | Every commit |
| Contract | The completion endpoint against the shared schema | About 15 | Every commit, with a test database |
| End to end | Five Playwright journeys, including one run with the browser context set offline | 5 | Before deploy, against a preview |

The shape follows advice from two directions. A 2024 commenter preferred unit tests for logic plus Playwright for whole flows. They kept logic out of components so that component tests became rare. A 2025 commenter warned that end-to-end tests drift into slow and flaky suites that eat the team's time. Another 2025 commenter disliked Testing Library's reliance on visible text because copy changes break tests. The team accepted that cost for forms. Queries by role and label double as accessibility checks. [HN on unit tests plus Playwright](https://news.ycombinator.com/item?id=40473189) · [HN on slow and flaky e2e suites](https://news.ycombinator.com/item?id=43357291) · [HN on Testing Library's black-box style](https://news.ycombinator.com/item?id=43093275)

The most valuable end-to-end test does the following. It completes a job offline, reloads the page, goes back online, and checks that the dispatcher board shows the outcome exactly once. That one test crosses the service worker, IndexedDB, the outbox, the endpoint and the push channel. No lower layer can cover that path.

## The performance budget

The budget targets the technician app on a mid-range Android phone on a slow 4G profile. The values below are the team's planning numbers.

| Metric | Budget | How it is enforced |
|---|---|---|
| JavaScript for the job list route | 170 KB compressed | `size-limit` in CI fails the build |
| JavaScript for the completion route | 60 KB extra, lazy loaded | Same |
| Largest Contentful Paint, cached shell, field app | Under 1.5 s at p75 | Real-user monitoring |
| Interaction to Next Paint | Under 200 ms at p75 | Real-user monitoring |
| Console board first load | Under 2.5 s at p75 on office Wi-Fi | Real-user monitoring |

```json
[
  { "path": "dist/field/assets/index-*.js", "limit": "170 KB" },
  { "path": "dist/field/assets/complete-*.js", "limit": "60 KB" }
]
```

The budget treats the first visit and later visits differently. The service worker serves the shell from cache after the first visit. Its job is to keep the cached path fast and to keep each release download small. The INP budget drove two code decisions. The board list is virtualized past 200 cards. Filtering the board runs inside a transition so typing stays responsive. React Compiler is enabled in both apps. The team removed hand-written memoization only in files with good test coverage. [Performance](21-performance.md) and [React Compiler and memoization](20-react-compiler-and-memoization.md) cover the techniques. [web.dev on INP](https://web.dev/articles/inp)

## Build and release

Both apps build with Vite-based tooling. Asset names carry content hashes. The CDN serves them with `Cache-Control: immutable`. HTML and the service worker script are never cached long. [Build and delivery](23-build-and-delivery.md) covers the general setup. Four release rules matter most for this product.

**Keep old assets and old server code reachable for a while.** A long-lived dispatcher tab or a cached field shell still references last week's chunks. A 2025 commenter named version skew as the big unaddressed challenge of server-driven UI. During a deploy, old clients talk to new servers and new clients talk to old servers. A 2025 commenter found that skew protection works reasonably well on a host that offers it. A 2024 commenter expected self-hosted teams to struggle to build the same thing. The team self-hosts. It keeps the previous two builds' assets on the CDN. It sets the framework's deployment id so the server can tell which build a request came from. [HN on version skew in server-driven UI](https://news.ycombinator.com/item?id=43700529) · [HN on hosted skew protection](https://news.ycombinator.com/item?id=43704803) · [HN on skew protection when self-hosting](https://news.ycombinator.com/item?id=41867477) · [Vercel on skew protection](https://vercel.com/docs/skew-protection)

**Update the field app on the technician's terms.** A new service worker waits. The app shows "Update available" and applies it on the next job list visit. It never applies an update in the middle of a form.

**Gate dependencies.** The repository uses pnpm with a lockfile, a minimum release age of seven days and install scripts off by default. A 2026 commenter posted these settings across npm, pnpm, bun and uv after a string of compromised packages. The team took the same position. [Dependencies and supply chain](22-dependencies-and-supply-chain.md) covers the trade-offs. [HN on minimum release age settings](https://news.ycombinator.com/item?id=48102374)

**Release in rings.** Office staff get a build first. Ten technicians get it the next morning. Everyone gets it after a clean day. The field app sends its version in a header. The server can refuse a write from a build it no longer supports with a 426 status.

## Post-launch incident: the queue that never drained

### What happened

The product launched in October 2026. Three weeks later, a Tuesday afternoon release changed the completion Server Function. It gained a new optional field. By Wednesday morning dispatchers were phoning technicians about jobs that still showed "On site". The technicians' phones said "Saved on this device" for the same jobs. Some phones had held queued completions for 18 hours.

### Timeline

- **Tuesday 15:10.** Release deployed. The previous build's server instances drained within ten minutes.
- **Tuesday 15:30 onward.** Field apps with the old shell flush the outbox. Each call fails. The outbox classifies each failure as `retry`. Backoff grows to five minutes. The flush stops at the first entry, so every later entry waits behind it.
- **Tuesday evening.** Technicians who opened the app saw "Update available". Few tapped it. The update would only apply on the next job list visit. Most technicians stayed on a job screen.
- **Wednesday 08:40.** A dispatcher reports stale jobs. The on-call engineer sees no 5xx spike. The server logs show a steady stream of Server Function requests with ids the current build did not contain.
- **Wednesday 09:15.** Diagnosis confirmed. A hotfix restores the previous build's function handler next to the new one as a temporary bridge.
- **Wednesday 09:30.** Queues drain. 212 completions sync. None duplicate, because every entry carried its idempotency key.

### Diagnosis

The decision record had predicted this failure. Server Function ids are generated per build. Next.js documents the "Failed to find Server Action" error for this case. A browser holding assets from a previous deployment calls a function that the current deployment does not contain. The field app was built to hold assets for days. The outbox therefore called functions that had gone. [Next.js on failed-to-find-server-action](https://nextjs.org/docs/messages/failed-to-find-server-action)

Three smaller mistakes turned a known risk into an outage.

1. The send adapter treated every non-2xx response as `retry`. A function that will never exist again looked like a flaky network.
2. The UI showed "Saved on this device" with no age. A completion queued for 18 hours looked the same as one queued for 18 seconds.
3. Nobody watched outbox age. The server could not see entries it never received. The client reported nothing.

### The fix

The second release moved field writes to a versioned endpoint, `POST /api/v1/completions`. The handler calls the same `completeWorkOrderCore` as the Server Function. The adapter now separates business refusals, transport failures and an outdated client.

```ts
export async function sendCompletion(
  payload: Completion,
  fetchImpl: typeof fetch = fetch,
): Promise<SendResult> {
  let res: Response;
  try {
    res = await fetchImpl('/api/v1/completions', {
      method: 'POST',
      headers: { 'content-type': 'application/json', 'x-client-version': APP_VERSION },
      body: JSON.stringify(payload),
    });
  } catch {
    return { kind: 'retry', error: 'network' };
  }
  if (res.ok) return { kind: 'ok' };
  if (res.status === 409 || res.status === 404 || res.status === 422) {
    const body = (await res.json().catch(() => ({}))) as { message?: string };
    return { kind: 'conflict', message: body.message ?? `Rejected (${res.status})` };
  }
  if (res.status === 401) return { kind: 'retry', error: 'signed-out' }; // keep the entry; ask to sign in
  if (res.status === 426) return { kind: 'retry', error: 'client-outdated' }; // prompt to update the app
  return { kind: 'retry', error: `http-${res.status}` };
}
```

The outbox UI reads `lastError`. A `client-outdated` entry shows a full-width "Update now to send 3 saved jobs" banner. The banner applies the waiting service worker at once. That is the one case where an immediate update is safer than waiting. A `signed-out` entry opens the sign-in sheet. The status line now says "Saved on this device 2 h ago". The app reports the age of its oldest entry with each successful request. The dashboard alerts when any device's oldest entry passes 30 minutes while that device is reaching the server.

The endpoint carries a compatibility promise that a Server Function cannot. Version 1 accepts any payload that the v1 schema accepts, for as long as any supported client might send it. New fields are optional. Removing a field needs a v2 route and a support window. [Tabletop exercises](29-tabletop-exercises.md) turns this incident into a team exercise.

### What the team kept

The team did not abandon Server Functions. Dispatcher forms still use them. Those tabs are online, and a reload fixes skew in seconds. The rule the team wrote down is narrower. Any write that can outlive a deploy goes through a versioned contract. Outbox entries, scheduled retries and installed-app traffic all qualify. Writes from an online page that the user just loaded may use a Server Function.

## Review checklist

- Does each user group have its own answers to the decision tests? Did the architecture follow those answers?
- Does every write carry an idempotency key generated once per user intent? Does a unique constraint enforce it on the server?
- Does every write carry the version the client saw? Does the server reject stale versions with a visible conflict?
- Does the UI separate "saved on this device" from "saved", and show the age of queued work?
- Does the outbox stop at the first transport failure? Does it drop business refusals with a visible message?
- Does every Server Function and endpoint parse `unknown` input, read the session on the server and return a DTO?
- Do writes that can outlive a deploy go through a versioned contract instead of a build-specific Server Function id?
- Do old assets stay reachable after a deploy? Can the server tell which build sent a request?
- Are forms built from native controls, with errors linked to fields and a stable live region?
- Does at least one end-to-end test cross the offline, reload and reconnect path?
- Does CI enforce a JavaScript budget per route? Does real-user monitoring track INP?
- Is there a metric for client-side queue age, owned by someone who will be paged?
