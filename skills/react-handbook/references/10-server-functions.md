# Server Functions: public endpoints with a function-call syntax

[Back to the guide](index.md)

## What this chapter covers

A Server Function is an async function marked with `'use server'`. Client code can call it as if it were local. The framework turns each call into an HTTP POST. The server deserializes the arguments, runs the function and serializes the result. React's docs called these "Server Actions" until September 2024. The current name is Server Functions. A Server Function used as a form `action` or called inside an Action is still called a Server Action.

This chapter treats Server Functions as what they are on the wire: public HTTP endpoints. It covers the directive, argument validation and authorization, closures and bound values, revalidation, calls from forms and from event handlers, and progressive enhancement. It includes a worked secure Server Function with tests and a checklist.

Client-side form mechanics such as `useActionState`, `useFormStatus` and `useOptimistic` are covered in [Forms and Actions](07-forms-and-actions.md). The Server Component model is in [Server Components](09-server-components.md). Framework caching and revalidation details are in [Next.js](12-nextjs.md) and [React Router and Remix](13-react-router-and-remix.md). Protocol vulnerabilities and incident response are in [Security](24-security.md).

## The directive and what it creates

You can place `'use server'` in two places.

- At the top of an async function body inside a server module. This creates an inline Server Function. A Server Component can pass it to a Client Component as a prop.
- At the top of a file. Every export of that file becomes a Server Function. Client Components may import them directly.

The [react.dev reference for 'use server'](https://react.dev/reference/rsc/use-server) lists the rules. The directive must come first, before imports. It must use single or double quotes. It applies only to async functions. Arguments and return values must be serializable. The supported argument types include primitives, plain objects, arrays, `Map`, `Set`, `Date`, typed arrays, `FormData`, Promises and other Server Functions. Class instances, ordinary functions and DOM events are rejected.

The file-level form has a sharp edge. Every export becomes callable from the internet. A helper such as `canTransition` exported from an actions file is now an endpoint. Keep helpers in a separate module without the directive. Export only the functions you mean to expose.

Next.js adds some defense in depth. Its [data security guide](https://nextjs.org/docs/app/guides/data-security) describes encrypted, non-deterministic action IDs that change between builds. It also describes dead code elimination for actions that no client code references. The same guide still tells you to treat every action as reachable by a direct POST. Other frameworks make different choices. Assume the weakest case.

## Server Functions are RPC, and RPC needs a contract

The December 2025 vulnerability thread on HN turned into a debate about this design. One commenter argued that React built an RPC layer without admitting it. Classic RPC systems start from schemas and explicit service definitions. React instead defines the API surface as whatever the bundler can see. A React contributor replied that the endpoints are not arbitrary. Only functions explicitly marked `'use server'` are exposed. The designers knew they were building RPC. Another commenter pointed out a third fact that both sides accept. You cannot find all exposure by grepping for `'use server'`. The December 2025 protocol flaws were reachable without any Server Function in the app. [HN on RPC without schemas](https://news.ycombinator.com/item?id=46138157) · [HN on explicit exposure](https://news.ycombinator.com/item?id=46139092) · [HN on grepping for exposure](https://news.ycombinator.com/item?id=46137996)

A January 2025 commenter made the human-factors point well. Engineers learned to think about authentication the moment they see an HTTP route handler. A plain-looking `async function updateUser(email, age)` does not trigger the same reflex. A June 2025 commenter described Server Functions as "syntax for endpoints". The code still runs only on the server. Both descriptions are correct. The syntax is convenient. The security obligations are identical to a route handler. A 2025 commenter added a worry from code review. Services already do too much authorization on the client. Making it harder to see what runs where could make that worse. [HN on spotting missing authz](https://news.ycombinator.com/item?id=42796247) · [HN on syntax for endpoints](https://news.ycombinator.com/item?id=44160650) · [HN on blurred authorization](https://news.ycombinator.com/item?id=45726277)

The idea is not unique to React. A December 2025 commenter traced the RPC revival through tRPC, React's Server Functions, SvelteKit's remote functions and SolidStart's own `'use server'`. The bug class travels with it. In January 2026 a commenter summarized SvelteKit advisories that included a denial of service in the `devalue` parser behind remote functions. Any framework that accepts a rich serialization format from anonymous clients carries the same parser risk. A March 2026 commenter who builds an RPC library called end-to-end typed RPC a really hard design problem. [HN on the RPC revival](https://news.ycombinator.com/item?id=46145330) · [HN on SvelteKit remote function CVEs](https://news.ycombinator.com/item?id=46636819) · [HN on RPC design](https://news.ycombinator.com/item?id=47363403)

Not every framework embraces the feature. TanStack Start added RSC support in April 2026. An April 2026 commenter quoted its announcement: the framework intentionally does not support `'use server'` actions. The stated reasons were existing attack vectors and implicit network boundaries. The commenter welcomed that choice. In that commenter's view, the point of RSC was server rendering, not hidden RPC. React Router and Next.js do support Server Functions. Choose with your eyes open. [HN on TanStack Start skipping use server](https://news.ycombinator.com/item?id=47762051)

Our synthesis: write every Server Function as if it were a route handler with a schema. That means explicit input parsing, explicit authorization and an explicit, minimal output type. The function-call syntax is a convenience for callers. It is not a trust boundary.

## Worked example: a secure invoice status change

An invoicing app lets users change an invoice's status. Members may move a draft to sent. Only billing staff and admins may mark an invoice paid or void. Users must never touch invoices of another organization. The form must work before JavaScript loads.

### The Server Function

```ts
// invoice-actions.ts
'use server';
import { z } from 'zod';
import { getViewer } from './auth';
import { invoices } from './db';
import { revalidatePath } from 'next/cache'; // or your framework's equivalent
import { canTransition, takeToken } from './rules';

const UpdateStatusInput = z.object({
  invoiceId: z.uuid(),
  status: z.enum(['draft', 'sent', 'paid', 'void']),
  note: z.string().trim().max(500).optional(),
});

export type UpdateStatusState =
  | { ok: true; message: string }
  | { ok: false; formError?: string; fieldErrors?: Record<string, string[] | undefined> }
  | null;

export async function updateInvoiceStatus(
  _prev: UpdateStatusState,
  formData: FormData,
): Promise<UpdateStatusState> {
  // 1. Who is calling? Anyone on the internet can POST to this function.
  const viewer = await getViewer();
  if (!viewer) return { ok: false, formError: 'Your session expired. Sign in again.' };

  // 2. Cheap abuse control before any expensive work.
  if (!takeToken(`invoice-status:${viewer.id}`)) {
    return { ok: false, formError: 'Too many changes. Try again in a minute.' };
  }

  // 3. Parse untrusted input. FormData values can be strings, Files or missing.
  const parsed = UpdateStatusInput.safeParse({
    invoiceId: formData.get('invoiceId'),
    status: formData.get('status'),
    note: formData.get('note') ?? undefined,
  });
  if (!parsed.success) {
    return { ok: false, fieldErrors: z.flattenError(parsed.error).fieldErrors };
  }
  const { invoiceId, status, note } = parsed.data;

  // 4. Authorize against the resource, not against the page that rendered the form.
  const invoice = await invoices.find(invoiceId);
  if (!invoice || invoice.orgId !== viewer.orgId) {
    return { ok: false, formError: 'Invoice not found.' }; // same answer for "missing" and "not yours"
  }
  if (!canTransition(viewer, invoice.status, status)) {
    return { ok: false, formError: `You cannot move this invoice from ${invoice.status} to ${status}.` };
  }

  // 5. Mutate.
  await invoices.update(invoice.id, { status, note: note ?? invoice.note });

  // 6. Refresh what the user sees.
  revalidatePath(`/invoices/${invoice.id}`);
  revalidatePath('/invoices');

  // 7. Return only what the form needs.
  return { ok: true, message: `Invoice marked ${status}.` };
}
```

The rules live in a plain server module. That module has no `'use server'` directive. Its exports are not endpoints.

```ts
// rules.ts
const allowed: Record<InvoiceStatus, InvoiceStatus[]> = {
  draft: ['sent', 'void'],
  sent: ['paid', 'void'],
  paid: [],
  void: [],
};

export function canTransition(viewer: Viewer, from: InvoiceStatus, to: InvoiceStatus): boolean {
  if (!allowed[from].includes(to)) return false;
  if (to === 'paid' || to === 'void') return viewer.role === 'billing' || viewer.role === 'admin';
  return true;
}
```

Walk through the seven steps and the reason for each.

1. **Authenticate first.** Read the session inside the function. Do not rely on middleware or a proxy. The [Next.js proxy docs](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) warn that a matcher change or a moved route can silently drop coverage for Server Function calls. The 2025 middleware bypass in [Security](24-security.md) shows the same lesson from another angle.
2. **Rate limit early.** Server Functions are easy to call in a loop. Put a limit before database work. The in-memory limiter in the tested copy suits one process. Use a shared store when you run several instances.
3. **Parse, do not trust.** TypeScript types on parameters are erased at runtime. `formData.get` returns a string, a `File` or `null`. A schema library such as Zod turns that into typed data or a structured error. [TypeScript](17-typescript.md) covers typing at boundaries.
4. **Authorize against the resource.** The form was rendered for an invoice the user could see. The request may name any ID. Load the record and check ownership and role. Return the same message for "missing" and "forbidden". Different messages let an attacker probe which IDs exist.
5. **Mutate** through your normal data layer. Keep business rules there or in plain modules that tests can reach.
6. **Revalidate** the views that show the changed data. The exact API depends on the framework. Next.js has `revalidatePath` and tag-based APIs. React Router revalidates loaders after an action by default. Without this step the user sees stale data and submits again.
7. **Return a minimal result.** The return value is serialized to the client. Never return the updated row by habit. Return the message or the fields the UI needs.

### The client form

The form uses `useActionState` and receives the Server Function as a prop. Because the action is a Server Function passed to `<form action>`, React can submit the form before hydration. That is progressive enhancement.

```tsx
'use client';
import { useActionState } from 'react';

type Props = {
  invoiceId: string;
  current: InvoiceStatus;
  action: (prev: UpdateStatusState, formData: FormData) => Promise<UpdateStatusState>;
};

export function InvoiceStatusForm({ invoiceId, current, action }: Props) {
  const [state, formAction, isPending] = useActionState(action, null);
  const fieldErrors = state && !state.ok ? state.fieldErrors : undefined;

  return (
    <form action={formAction} aria-busy={isPending}>
      <input type="hidden" name="invoiceId" value={invoiceId} />
      <label htmlFor="status">Status</label>
      <select id="status" name="status" defaultValue={current} aria-describedby="status-error">
        <option value="draft">Draft</option>
        <option value="sent">Sent</option>
        <option value="paid">Paid</option>
        <option value="void">Void</option>
      </select>
      <p id="status-error">{fieldErrors?.status?.[0]}</p>
      <label htmlFor="note">Note</label>
      <textarea id="note" name="note" maxLength={500} />
      <button type="submit" disabled={isPending}>{isPending ? 'Saving…' : 'Save'}</button>
      <p role="status">{state?.ok ? state.message : state?.formError}</p>
    </form>
  );
}

// InvoicePage.tsx (Server Component)
export async function InvoicePage({ id }: { id: string }) {
  const invoice = await invoices.find(id);
  if (!invoice) return <p>Not found.</p>;
  return <InvoiceStatusForm invoiceId={invoice.id} current={invoice.status} action={updateInvoiceStatus} />;
}
```

The hidden `invoiceId` field is not a security control. A user can edit it in DevTools. The `maxLength` attribute is not one either. Step 4 and the schema are the controls. The client attributes only improve the experience.

Passing the action as a prop has a testing benefit. The form test supplies a fake async function. No module mocking is needed.

### Tests that pin the security behavior

The tested copy calls the Server Function directly with a `FormData` object. In a plain Vitest run `'use server'` is just a string. The function behaves like any async function. That makes the security rules cheap to test.

```ts
test('hides invoices from other organisations', async () => {
  setTestViewer(outsider);
  const r = await updateInvoiceStatus(null, form({ invoiceId: INV, status: 'paid' }));
  expect(r).toEqual({ ok: false, formError: 'Invoice not found.' });
  expect((await invoices.find(INV))?.status).toBe('sent');
});

test('a member cannot mark an invoice paid', async () => {
  setTestViewer(member);
  const r = await updateInvoiceStatus(null, form({ invoiceId: INV, status: 'paid' }));
  expect(r?.ok).toBe(false);
  expect(revalidated).toEqual([]);
});

test('billing can mark it paid and the pages revalidate', async () => {
  setTestViewer(billing);
  const r = await updateInvoiceStatus(null, form({ invoiceId: INV, status: 'paid', note: ' wire 4411 ' }));
  expect(r).toEqual({ ok: true, message: 'Invoice marked paid.' });
  expect(await invoices.find(INV)).toMatchObject({ status: 'paid', note: 'wire 4411' });
});
```

The full suite also covers anonymous callers, malformed input and the rate limit. These tests protect the endpoint contract. They are worth more than a snapshot of the form. [Testing](18-testing.md) discusses where else to test Actions.

## Closures and bound values

A Server Function defined inside a Server Component can close over variables from the render. The framework must send those values to the client and back. Otherwise the server would not have them when the call arrives. React leaves the transport to the framework. Next.js encrypts closed-over values with a key generated per build, as described in its [data security guide](https://nextjs.org/docs/app/guides/data-security). Self-hosted apps with several instances must set a shared key through `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`. Otherwise one instance cannot decrypt another's payloads.

Encryption is not authorization. It hides the value and makes tampering harder. It does not prove the user may still act on it. Re-check permissions inside the function every time.

`Function.prototype.bind` is different. Bound arguments travel in clear text. The 2023 [Next.js security post](https://nextjs.org/blog/security-nextjs-server-components-actions) states that they are not encrypted. Treat them as hostile input.

```ts
// Bound arguments arrive from the client unencrypted. Treat them like any other input.
export async function voidInvoice(invoiceId: unknown, _formData: FormData): Promise<void> {
  const viewer = await getViewer();
  if (!viewer) throw new Error('Unauthenticated');
  const id = z.uuid().parse(invoiceId);
  const invoice = await invoices.find(id);
  if (!invoice || invoice.orgId !== viewer.orgId) throw new Error('Not found');
  if (!canTransition(viewer, invoice.status, 'void')) throw new Error('Forbidden');
  await invoices.update(id, { status: 'void' });
  revalidatePath('/invoices');
}

export function VoidButton({ invoice }: { invoice: Invoice }) {
  const voidThis = voidInvoice.bind(null, invoice.id); // the id travels to the browser in clear text
  return (
    <form action={voidThis}>
      <button type="submit">Void invoice</button>
    </form>
  );
}
```

Typing the bound parameter as `unknown` is a deliberate habit. It forces the parse step. A parameter typed `string` invites the reader to skip validation.

The December 2025 source exposure flaw adds one more rule. A crafted request could make a vulnerable Server Function return its own source code. That happened when the function stringified an argument into its output. The fixed versions block this. The lasting lesson is simple. Never hardcode secrets in Server Function bodies. Read them from the environment or a secret store at runtime. The [React advisory](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components) notes that runtime secrets such as `process.env` values were not exposed.

## Calling Server Functions from event handlers

Forms are the primary use. You can also call a Server Function from a click handler. Wrap the call in a Transition. React then tracks pending state and keeps the UI responsive.

```tsx
export function QuickPay({ invoiceId }: { invoiceId: string }) {
  const [isPending, startTransition] = useTransition();
  const [message, setMessage] = useState('');
  return (
    <>
      <button
        type="button"
        disabled={isPending}
        onClick={() =>
          startTransition(async () => {
            const fd = new FormData();
            fd.set('invoiceId', invoiceId);
            fd.set('status', 'paid');
            const result = await updateInvoiceStatus(null, fd);
            setMessage(result?.ok ? result.message : (result?.formError ?? 'Check the form.'));
          })
        }
      >
        Mark paid
      </button>
      <p role="status">{message}</p>
    </>
  );
}
```

This path does not work without JavaScript. Use it for actions that make no sense before hydration. Examples include drag-and-drop reordering, a "star" toggle on a rich widget or an autosave.

Two operational facts shape this choice. React's docs say Server Functions are designed for mutations and are not recommended for data fetching. Frameworks typically process one action at a time and do not cache return values. A May 2025 commenter discovered that serialization the hard way. Requests that looked parallel ran one after another. That commenter stopped using Server Functions for that workload. Use a route handler, a loader or a client data library for reads. [Data fetching and server state](06-data-fetching-and-server-state.md) covers those options. [HN on sequential Server Actions](https://news.ycombinator.com/item?id=43883821)

## Errors, retries and double submits

A Server Function can fail in two ways. Expected failures are part of the contract: invalid input, a forbidden transition, a conflict with another edit. Return those as data, as the worked example does. The form renders them next to the right field. Unexpected failures are bugs or outages: the database is down, or a null slipped through. Let those throw.

What does the browser see when a Server Function throws? That depends on the framework and the environment. In development, frameworks usually forward the message and stack to help you debug. In production, Next.js replaces server error messages with a generic message and a digest. The digest lets you find the full error in server logs. Do not rely on that masking for secrets. Never put credentials, SQL or internal hostnames into error messages in the first place. Log the full error on the server with the viewer ID, the function name and a correlation ID. Show the user the correlation ID. Support can then find the log line.

Retries create a second class of problems. Users double-click. Mobile networks drop the response after the server already committed the write. A Transition keeps `isPending` true while the call runs. Disabling the submit button covers most double-clicks. It does not cover a lost response. For operations that must not run twice, such as charging a card or sending an email, add an idempotency key. Generate a random key when the form renders. Send it as a hidden field. Store it with the result on the server. A repeated key returns the stored result instead of acting again.

Conflicts deserve the same care. Two people edit the same invoice. The second save silently overwrites the first. Send the record's version or `updatedAt` with the form. Compare it inside the function before writing. Return a conflict state that tells the user to reload. The Next.js security post shows a closure-based variant of this check. It captures the version at render time and compares it when the action runs.

## Progressive enhancement in practice

A form whose `action` is a Server Function submits as a normal POST before JavaScript loads. The server runs the function and renders the next page. After hydration React intercepts the submit and runs it as an Action instead. `useActionState` can carry the result across the no-JavaScript round trip in frameworks that support it. The [react.dev useActionState reference](https://react.dev/reference/react/useActionState) documents the optional permalink argument for that case.

To make this real rather than theoretical:

- Use real `<form>`, `<input name>` and `<button type="submit">` elements. A `div` with an `onClick` cannot submit without JavaScript.
- Read every input from `FormData`. Do not rely on client state that exists only after hydration.
- Return validation errors as data, as in the worked example. Do not throw for expected failures. A thrown error becomes an error boundary or a generic error page.
- Test once with JavaScript disabled. Do it in CI with Playwright if the form matters. [Testing](18-testing.md) shows the setup.

## Revalidation after mutation

A mutation changes data that other parts of the page show. Something must refresh those parts. The tools differ by framework.

- Next.js offers path-based and tag-based revalidation. A Server Function can also redirect after success. Read the version notes in [Next.js](12-nextjs.md). The caching defaults changed several times between Next.js 13 and 16.
- React Router reruns loaders for the current route after an action by default. You can narrow that with route-level revalidation rules. See [React Router and Remix](13-react-router-and-remix.md).
- A client data library such as TanStack Query needs explicit invalidation after the call returns.

Revalidate after the mutation succeeds and only for the views that changed. Revalidating everything is a common way to turn every button click into a full page of database queries. For an instant feel, pair the Server Function with `useOptimistic`. [Forms and Actions](07-forms-and-actions.md) covers optimistic updates and rollback.

## Failure walkthrough: the endpoint nobody remembered

A team ships a settings page. A file `settings-actions.ts` starts with `'use server'`. It exports `updateDisplayName`. It also exports `setPlan(userId, plan)`. An internal admin page used that function once. Six months later the admin page is deleted. The export stays.

An attacker does not need the admin page. In frameworks that keep unreferenced actions callable, an action ID or name can leak through an old bundle, a source map or a cached page. The attacker posts `setPlan('victim', 'enterprise')`. The function has no session check. It trusted that only admins could reach the page that called it.

How do you find this before an attacker does?

1. **Inventory.** List every module that starts with `'use server'` and every inline directive. Count exported functions. A CI script can do this with a TypeScript AST walk or a careful grep. Treat each export as a route in your API inventory.
2. **Read the first lines.** Every Server Function should authenticate within its first statements. Any function that skips it needs a written reason, such as a public contact form.
3. **Look for trust in callers.** Search for comments like "only called from admin" and for parameters named `userId` or `orgId`. Identity must come from the session. It must never come from arguments.
4. **Delete dead exports.** Next.js removes unreferenced action IDs from client bundles. That reduces exposure but is not a control you should depend on.
5. **Add a test per function** for the anonymous case and the wrong-tenant case.

Debugging the attempt afterwards is harder than it should be. A May 2025 commenter listed Server Actions that are not readable in the network tab among the reasons a framework stopped being fun. The request body is an encoded payload addressed by an opaque ID. Log every Server Function invocation on the server with its name, the viewer and the outcome. You will want that log during an incident. [HN on opaque network requests](https://news.ycombinator.com/item?id=43883654)

HN discussions add a second, quieter failure. A 2024 commenter saw Server Actions overused in large apps. Every interaction became an action. Similar data patterns sprawled across many functions and became hard to reason about. Our synthesis: keep Server Functions thin. Each one should parse, authorize, call a domain function and revalidate. Domain logic belongs in plain modules shared with route handlers, jobs and tests. [HN on action sprawl](https://news.ycombinator.com/item?id=41517910)

## Decision tests: Server Function or route handler

Prefer a Server Function when:

1. A form or button in your own React UI triggers the mutation.
2. You want progressive enhancement with little ceremony.
3. Only your web app calls this code, and it ships in the same deploy.

Prefer a route handler or a separate API when:

1. Mobile apps, partners or webhooks call the operation. They need a stable, documented URL and versioning.
2. You need GET semantics, HTTP caching or streaming responses.
3. The operation is a read that several components issue in parallel.
4. Your security team requires every endpoint in an OpenAPI inventory.
5. Your framework's Server Function support is missing or immature. TanStack Start's choice is one example.

A December 2025 commenter preferred a `route.ts` file per directory over actions files for exactly these reasons. Visible routes are easier to audit. Teams that pick Server Functions should compensate with the inventory and tests above. [HN on route files over actions](https://news.ycombinator.com/item?id=46240521)

## Secure Server Function checklist

Use this list in code review for every function marked `'use server'`.

- [ ] The file exports only functions meant to be public. Helpers live in modules without the directive.
- [ ] The function reads the session itself in its first statements. It does not rely on middleware, proxy or the calling page.
- [ ] Identity comes from the session. No argument named `userId`, `orgId` or `role` is trusted.
- [ ] All inputs are parsed with a schema. That includes `FormData` fields, bound arguments and closure values that came from the client.
- [ ] Authorization checks the specific resource: tenant, ownership, role and allowed state transition.
- [ ] "Not found" and "forbidden" return the same response to the client.
- [ ] Abuse controls exist for expensive or sensitive operations: rate limits, idempotency keys and size limits on strings and files.
- [ ] The return value is a minimal, explicit type. No database rows. No stack traces or internal error messages.
- [ ] Expected failures return data. Unexpected failures throw and are logged on the server with a correlation ID.
- [ ] The function revalidates or redirects after success. It revalidates only what changed.
- [ ] No secrets are hardcoded in the function body or anything inlined into it.
- [ ] Tests cover the anonymous caller, the wrong tenant, invalid input and the happy path.
- [ ] The form works with JavaScript disabled, if it is a form.
- [ ] Multi-instance deployments share the action encryption key where the framework needs one.
- [ ] The framework and `react-server-dom-*` versions are on the patch watch list in [Security](24-security.md).
