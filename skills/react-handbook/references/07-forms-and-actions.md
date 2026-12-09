# Forms and Actions

[Back to the guide](index.md)

React 19 made forms a first-class part of React. A function can go in a form's `action` prop. React runs it in a transition, tracks its pending state and resets the form when it succeeds. Three hooks build on that: `useActionState` for the result, `useFormStatus` for the pending state of a parent form and `useOptimistic` for a temporary value while the Action runs.

This chapter explains how those pieces fit and where they surprise people. It builds one complete form with Zod validation on both sides, accessible errors, pending UI and double-submit protection. Tests for that form run in the handbook's scratch project. The chapter closes with React Hook Form and other libraries and when they still make sense.

Server Functions as endpoints, and their security, are covered in [Server Functions](10-server-functions.md). Accessible form patterns in more depth are in [Accessibility](16-accessibility.md). Typing Actions and Zod at boundaries are in [TypeScript](17-typescript.md). Fetching and caching remote data are in [Data fetching and server state](06-data-fetching-and-server-state.md).

## What an Action is

An Action is a function that React runs inside a transition. It can be async. While it runs, React keeps track of the pending state for you. When you pass a function to a form, React does four things. The [form reference](https://react.dev/reference/react-dom/components/form) lists them:

1. It runs the function in a transition with the form's `FormData` as the argument.
2. It exposes the pending state to children through `useFormStatus`.
3. It sends errors that the function throws to the nearest error boundary.
4. It resets the form's uncontrolled fields when the function finishes without throwing.

The form also always posts with method `POST` when `action` is a function. A button can override the form's Action with its own `formAction` prop. That lets one form have "Publish" and "Save draft" buttons with different Actions.

The reaction on HN was mixed when React 19 shipped in December 2024. One commenter quoted the release notes on `useActionState` and called the description a mouthful for anyone new to front-end work. Another argued that the pre-Actions version of the example was only a few lines longer and clearer. In June 2025 a thread asked whether anyone used the new hooks in production. One reply called the `useActionState` design questionable. It joked that AI assistants produce broken code when asked to update a select element with it. This chapter returns to that select element below. [HN on the Actions learning curve](https://news.ycombinator.com/item?id=42331389) · [HN on Actions vs the old way](https://news.ycombinator.com/item?id=42333749) · [HN on useActionState in the wild](https://news.ycombinator.com/item?id=44206258)

Those reactions are worth taking seriously. The APIs are small. The rules around them are not obvious: when the reset happens, what counts as success and where state set after an `await` goes. The sections below spell those rules out.

## Decision tests

Use these to pick the approach for a new form.

1. **Does the form submit once and show a result?** Examples are sign-up, a support request or a settings page. Use `<form action>` with `useActionState`. You need no form library.
2. **Must the form work before JavaScript loads?** Use a Server Function as the Action, `useActionState` with a permalink and native constraints such as `required`. A plain client Action cannot do this.
3. **Does the form need validation as the user types or leaves a field?** Add per-field checks on blur with the same Zod schema. If that grows to many fields with dependencies between them, consider a form library.
4. **Is the form large and dynamic?** Examples are field arrays, wizard steps, conditional sections or drafts saved while typing. React Hook Form or TanStack Form still earns its place.
5. **Does the result update data shown elsewhere?** Pair the Action with cache invalidation or route revalidation. A form that saves but leaves a stale list behind is a bug.
6. **Can a duplicate submit cause harm?** Examples are payments, emails and ticket creation. Disable the button while pending and send an idempotency key that the server checks. Treat the disabled button as UX only.

## `useActionState`

`useActionState(reducerAction, initialState, permalink?)` returns `[state, dispatchAction, isPending]`. The [reference](https://react.dev/reference/react/useActionState) describes the first argument as a reducer that may have side effects. It receives the previous state and the payload. When the hook is wired to a form, the payload is the `FormData`. It returns the next state.

Several rules matter in practice.

- **Calls are queued.** If the user dispatches twice, React runs the second call after the first finishes. The second call receives the first call's result as `previousState`. This matters for double submits. A second click does not run in parallel. It runs after the first finishes and submits again.
- **Return errors. Do not throw them.** A thrown error cancels the queued Actions and goes to the nearest error boundary. Expected failures such as validation or a conflict belong in the returned state.
- **`dispatchAction` must run inside a transition.** A form `action` prop or a button `formAction` does that for you. If you call it from an event handler, wrap the call in `startTransition`. Otherwise React logs an error and `isPending` does not update.
- **State set after `await` needs its own `startTransition` for now.** The reference notes this limitation.
- **There is no reset function.** Handle a reset payload in the reducer, or change the component's `key`.

The permalink argument is for progressive enhancement with Server Functions. If the user submits before the JavaScript bundle loads, the browser posts to the permalink URL. The server then renders the page with the Action's returned state. For that to work, the page at the permalink must render the same form with the same Action. Once the page is hydrated the permalink has no effect.

## `useFormStatus`

`useFormStatus()` comes from `react-dom`. It returns `{ pending, data, method, action }` for the nearest parent form. The [reference](https://react.dev/reference/react-dom/hooks/useFormStatus) has one caveat that catches everyone: the hook must be called in a component rendered inside the `<form>`. Calling it in the component that renders the form returns the status of a form further up, or nothing.

That makes it ideal for design-system buttons. A `SubmitButton` can disable itself and show a spinner in any form without props. Use the `isPending` value from `useActionState` when the component that owns the form needs the flag.

An April 2025 commenter summarized the options for a pending "like" button. You can use `useFormStatus`, `useTransition` or `useActionState`. The choice depends on what else the component needs. The same comment suggested `useTransition` to disable the button and block a double request. [HN on pending state options](https://news.ycombinator.com/item?id=43703131)

## Automatic form reset

After an Action passed to `action` or `formAction` finishes without throwing, React resets the form's uncontrolled fields. Fields return to their `defaultValue`. A text input without a `defaultValue` becomes empty.

That is right after a successful "add comment" submit. It is wrong after a validation error. Returning `{ error }` is not throwing. The form clears, and the user loses what they typed. The form reference's troubleshooting section lists this exact case.

The fix uses the order of operations. React applies new props from the Action's result before it resets the form. If the returned state includes the submitted values and each field reads its `defaultValue` from that state, the reset restores what the user typed. On success, return no values and the reset clears the fields. The worked example uses this pattern.

The [form reference](https://react.dev/reference/react-dom/components/form) lists other ways to control the reset:

- Handle the submit in `onSubmit` with `preventDefault` and run the work in `startTransition`. React does not reset. Call `requestFormReset(form)` when you do want a reset.
- Call `form.reset()` yourself for an immediate reset.
- Change the `key` of the component that renders the form. That resets the DOM and all component state together.
- Use controlled inputs. Reset only touches uncontrolled fields.

## Validation with Zod on both sides

Validate twice. Validate in the browser for fast feedback. Validate on the server because anyone can send any request to your endpoint. That holds whether the endpoint is a REST route or a Server Function.

An April 2025 commenter gave the underlying reason. TypeScript types vanish at runtime. A function typed to accept a string will accept a number from the network. Runtime schema validators exist to close that gap. A September 2026 commenter recommended one language across the stack for this reason. The same Zod schema then gives quick feedback in the browser and protects the server. [HN on types vanishing at runtime](https://news.ycombinator.com/item?id=43545577) · [HN on sharing Zod schemas](https://news.ycombinator.com/item?id=49881901)

Not everyone likes the approach. A May 2025 commenter coming from Rails and ASP.NET found it tiresome to describe each input in a schema DSL and then call the check by hand. Their frameworks did that work implicitly. The complaint is fair. Our synthesis: write one schema per form or Action and one helper that turns `FormData` into input. Then the per-form cost is a few lines. [HN on manual validation in JS](https://news.ycombinator.com/item?id=43882744)

Native HTML constraints still matter. `required`, `type="email"` and `minLength` work before JavaScript loads. They also give assistive technology accurate semantics. An October 2024 commenter argued that native validation is too basic for real rules. They also noted that mixing it with a library splits validation across two places. Both points hold. Our synthesis: keep native attributes for semantics and the no-JS path. Add `noValidate` on hydrated client forms when you want one consistent set of messages from Zod. [HN on HTML validation vs libraries](https://news.ycombinator.com/item?id=41977914)

Server validation is also where business rules live. An April 2026 commenter put it plainly. Whatever the client checks, the back end must enforce the rules or the data gets shredded. Uniqueness, permissions and quotas can only be checked on the server. [HN on enforcing rules on the server](https://news.ycombinator.com/item?id=47852595)

## Worked example: a support ticket form

The form creates a support ticket. It has a title, an email, a priority and details. Requirements:

- Show field errors from client validation and from server rules.
- Keep what the user typed after any error.
- Clear the form and announce the ticket number after success.
- Disable the submit button while pending.
- Never create two tickets from one submit, even when the network drops a response.
- Move focus to the first invalid field.

### The schema

One schema is shared by browser and server. The helper reads `FormData` into plain strings. `FormData.get` can return a `File` or `null`. Do not cast.

```ts
export const PRIORITIES = ['low', 'normal', 'high'] as const;

export const ticketSchema = z.object({
  title: z
    .string()
    .trim()
    .min(5, { error: 'Use at least 5 characters.' })
    .max(120, { error: 'Keep the title under 120 characters.' }),
  email: z.email({ error: 'Enter a valid email address.' }),
  priority: z.enum(PRIORITIES, { error: 'Pick a priority.' }),
  details: z.string().trim().max(2000, { error: 'Keep details under 2,000 characters.' }),
});

export type TicketInput = z.infer<typeof ticketSchema>;
export type TicketField = keyof TicketInput;
export type FieldErrors = Partial<Record<TicketField, string[]>>;
export type TicketValues = Record<TicketField, string>;

export function readTicketForm(formData: FormData): TicketValues {
  const text = (name: TicketField) => {
    const value = formData.get(name);
    return typeof value === 'string' ? value : '';
  };
  return { title: text('title'), email: text('email'), priority: text('priority'), details: text('details') };
}
```

This is Zod 4 syntax. `z.email()` is a top-level format. Custom messages use the `error` key. [`z.flattenError`](https://zod.dev/error-formatting) turns a failure into `{ formErrors, fieldErrors }`. That shape fits a flat form well.

### The server side

The server parses again. It also enforces a rule the browser cannot check: titles must be unique among open tickets. It keeps the first answer for each idempotency key. A retried request gets that answer instead of creating a second ticket.

```ts
export type CreateTicketResult =
  | { ok: true; id: string }
  | { ok: false; fieldErrors: FieldErrors; formError?: string };

export type CreateTicket = (input: unknown, idempotencyKey: string) => Promise<CreateTicketResult>;

export function createTicketServer() {
  const titles = new Set<string>();
  const byKey = new Map<string, CreateTicketResult>();
  let next = 1;

  const createTicket: CreateTicket = async (input, idempotencyKey) => {
    const seen = byKey.get(idempotencyKey);
    if (seen) return seen; // a retried or doubled request gets the first answer

    const parsed = ticketSchema.safeParse(input);
    if (!parsed.success) {
      return { ok: false, fieldErrors: z.flattenError(parsed.error).fieldErrors };
    }
    const key = parsed.data.title.toLowerCase();
    if (titles.has(key)) {
      return { ok: false, fieldErrors: { title: ['A ticket with this title is already open.'] } };
    }
    titles.add(key);
    const result: CreateTicketResult = { ok: true, id: `T-${next++}` };
    byKey.set(idempotencyKey, result);
    return result;
  };

  return { createTicket, count: () => titles.size };
}
```

In production this is an HTTP handler or a Server Function backed by a database. The idempotency table needs a unique constraint and an expiry. The in-memory version keeps the example runnable.

### The Action

The Action is a plain async function. It takes its dependency as an argument. That keeps it testable without React. The state is a discriminated union. Every branch carries the idempotency key. The error branch carries the submitted values for the reset.

```ts
export type TicketFormState =
  | { status: 'idle'; idempotencyKey: string }
  | {
      status: 'error';
      idempotencyKey: string;
      fieldErrors: FieldErrors;
      formError?: string;
      values: TicketValues; // fed back into defaultValue so the reset keeps them
    }
  | { status: 'success'; idempotencyKey: string; ticketId: string };

export const initialTicketState = (): TicketFormState => ({
  status: 'idle',
  idempotencyKey: crypto.randomUUID(),
});

export async function submitTicket(
  createTicket: CreateTicket,
  prev: TicketFormState,
  formData: FormData,
): Promise<TicketFormState> {
  const values = readTicketForm(formData);
  const { idempotencyKey } = prev;

  // Client-side check: instant feedback with no network round trip.
  const parsed = ticketSchema.safeParse(values);
  if (!parsed.success) {
    return { status: 'error', idempotencyKey, values, fieldErrors: z.flattenError(parsed.error).fieldErrors };
  }

  try {
    const result = await createTicket(parsed.data, idempotencyKey);
    if (!result.ok) {
      return { status: 'error', idempotencyKey, values, fieldErrors: result.fieldErrors, formError: result.formError };
    }
    // A new key for the next ticket. The old key stays bound to this one.
    return { status: 'success', idempotencyKey: crypto.randomUUID(), ticketId: result.id };
  } catch {
    return {
      status: 'error',
      idempotencyKey, // same key: a retry cannot create a second ticket
      values,
      fieldErrors: {},
      formError: 'We could not reach the server. Your input is kept. Try again.',
    };
  }
}
```

The key lives in Action state rather than in a hidden input. The key changes only after a confirmed success. A failure or a lost response keeps it. The retry therefore reaches the server with the same key.

### The component

```tsx
function SubmitButton() {
  // Reads the status of the parent <form>. It must render inside that form.
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Creating ticket…' : 'Create ticket'}
    </button>
  );
}

function FieldError({ id, messages }: { id: string; messages?: string[] }) {
  if (!messages?.length) return null;
  return (
    <p id={id} className="field-error">
      {messages[0]}
    </p>
  );
}

export function TicketForm({ createTicket }: { createTicket: CreateTicket }) {
  const [initial] = useState(initialTicketState);
  const [state, formAction] = useActionState(
    (prev: TicketFormState, formData: FormData) => submitTicket(createTicket, prev, formData),
    initial,
  );
  const formRef = useRef<HTMLFormElement>(null);
  const uid = useId();

  const values = state.status === 'error' ? state.values : undefined;
  const errors = state.status === 'error' ? state.fieldErrors : {};

  // Move focus to the first invalid field after a failed submit.
  useEffect(() => {
    if (state.status !== 'error') return;
    formRef.current?.querySelector<HTMLElement>('[aria-invalid="true"]')?.focus();
  }, [state]);

  const a11y = (name: TicketField) => ({
    id: `${uid}-${name}`,
    name,
    'aria-invalid': errors[name] ? true : undefined,
    'aria-describedby': errors[name] ? `${uid}-${name}-error` : undefined,
  });

  return (
    <form ref={formRef} action={formAction} noValidate>
      {state.status === 'error' && state.formError && <p role="alert">{state.formError}</p>}
      {state.status === 'success' && <p role="status">Ticket {state.ticketId} created.</p>}

      <label htmlFor={`${uid}-title`}>Title</label>
      <input {...a11y('title')} required defaultValue={values?.title ?? ''} />
      <FieldError id={`${uid}-title-error`} messages={errors.title} />

      <label htmlFor={`${uid}-email`}>Email</label>
      <input {...a11y('email')} type="email" required defaultValue={values?.email ?? ''} />
      <FieldError id={`${uid}-email-error`} messages={errors.email} />

      <label htmlFor={`${uid}-priority`}>Priority</label>
      {/* React ignores a changed defaultValue on an existing <select>.
          The key remounts it so the reset restores the submitted option. */}
      <select key={values?.priority ?? 'normal'} {...a11y('priority')} defaultValue={values?.priority ?? 'normal'}>
        {PRIORITIES.map((p) => (
          <option key={p} value={p}>
            {p}
          </option>
        ))}
      </select>
      <FieldError id={`${uid}-priority-error`} messages={errors.priority} />

      <label htmlFor={`${uid}-details`}>Details</label>
      <textarea {...a11y('details')} defaultValue={values?.details ?? ''} />
      <FieldError id={`${uid}-details-error`} messages={errors.details} />

      <SubmitButton />
    </form>
  );
}
```

`useState(initialTicketState)` creates the first key once. `useActionState` ignores its second argument after the first dispatch. Passing `initialTicketState()` inline would create a new UUID on every render for nothing. The `key` on the `<select>` is explained in the debugging walkthrough below.

### The tests

The tests use React Testing Library and user-event. They query by role and label the way a user or a screen reader finds things. Five tests cover the requirements. Here are two of them.

```tsx
test('client validation shows field errors, keeps input and focuses the first invalid field', async () => {
  const user = userEvent.setup();
  const createTicket = vi.fn<CreateTicket>();
  render(<TicketForm createTicket={createTicket} />);

  await user.type(screen.getByLabelText('Title'), 'Help');
  await user.type(screen.getByLabelText('Email'), 'not-an-email');
  await user.selectOptions(screen.getByLabelText('Priority'), 'high');
  await user.type(screen.getByLabelText('Details'), 'Third floor');
  await user.click(screen.getByRole('button', { name: 'Create ticket' }));

  const title = screen.getByLabelText('Title');
  expect(title).toHaveAccessibleDescription('Use at least 5 characters.');
  expect(screen.getByLabelText('Email')).toHaveAccessibleDescription('Enter a valid email address.');
  // The automatic reset ran, but defaultValue now holds the submitted values.
  expect(title).toHaveValue('Help');
  expect(screen.getByLabelText('Email')).toHaveValue('not-an-email');
  expect(screen.getByLabelText('Priority')).toHaveValue('high');
  expect(screen.getByLabelText('Details')).toHaveValue('Third floor');
  expect(title).toHaveFocus();
  expect(createTicket).not.toHaveBeenCalled();
});

test('a network failure keeps input, and the retry reuses the idempotency key', async () => {
  const user = userEvent.setup();
  const server = createTicketServer();
  const keys: string[] = [];
  let failNext = true;
  const flaky: CreateTicket = async (input, key) => {
    keys.push(key);
    const result = await server.createTicket(input, key);
    if (failNext) {
      failNext = false;
      throw new TypeError('Failed to fetch'); // the write landed, the response was lost
    }
    return result;
  };
  render(<TicketForm createTicket={flaky} />);

  await fillValid(user);
  await user.click(screen.getByRole('button', { name: 'Create ticket' }));
  expect(await screen.findByRole('alert')).toHaveTextContent('could not reach the server');
  expect(screen.getByLabelText('Title')).toHaveValue('Printer on fire');

  await user.click(screen.getByRole('button', { name: 'Create ticket' }));
  expect(await screen.findByRole('status')).toHaveTextContent('Ticket T-1 created.');
  expect(keys[0]).toBe(keys[1]);
  expect(server.count()).toBe(1);
});
```

The other three tests cover the success path, the server's duplicate-title rule and the pending state with a double click. In the success test, the status message appears and the fields clear. Priority returns to "normal". In the double-click test, a gated server holds the first request. The button reads "Creating ticket…" and is disabled. Exactly one ticket exists after the gate opens. More on testing Actions is in [Testing](18-testing.md).

## Error display

Errors fail users in two ways. Either nobody can find them, or they appear while the user is still typing. Use these rules.

- **Tie each message to its field.** Set `aria-invalid` on the field. Point `aria-describedby` at the message element. The tests assert the accessible description. That is the strongest check that a screen reader will read it.
- **Put form-level errors in a live region.** `role="alert"` announces network and server failures at once. `role="status"` announces success politely.
- **Move focus to the first invalid field** after a failed submit. Without that, a keyboard user is left on the submit button with no hint of what went wrong.
- **Show one message per field.** The first failing rule is enough. A list of five rules under one input is noise.
- **Do not validate on every keystroke.** A June 2026 commenter recommended uncontrolled inputs validated on blur. Their reasons were performance, no error flashing while the user is mid-entry and no need to handle prefixes of valid input. [HN on validating on blur](https://news.ycombinator.com/item?id=48478164)

Validation on blur fits the Action model. Run `ticketSchema.shape.title.safeParse(event.currentTarget.value)` in an `onBlur` handler. Keep the result in local state keyed by field. Clear it when the Action returns. The submit still runs the full schema. Blur checks are a courtesy, not a gate.

[Accessibility](16-accessibility.md) covers error summaries, live region timing and forms in dialogs.

## Pending UI and double-submit protection

Treat double submits in three layers. Each catches a case the others miss.

1. **Disable the button while pending.** `useFormStatus().pending` or the `isPending` flag from `useActionState` does this. It stops the common double click. Browsers also skip implicit submission by Enter when the form's default button is disabled. It cannot help when a response is lost and the user retries. It cannot help with a second tab either.
2. **Rely on queueing, not on parallel requests.** `useActionState` runs dispatches in order. A submit that slips through waits for the first one to finish. It then runs with the first result as `previousState`. Queueing prevents two concurrent requests. It does not prevent two sequential ones.
3. **Send an idempotency key that the server enforces.** This is the only layer that survives a lost response, a retry or a user who opens two tabs. The worked example keeps one key until a confirmed success.

A note on `disabled`. A disabled button drops out of the tab order. Screen readers announce it as dimmed. For short waits that is fine. For long operations, consider `aria-disabled="true"` with a guard in the handler. Focus then stays on the button. Pair the button label change with a status message. Users on slow connections then know the click registered.

A June 2025 commenter raised a related point in the "React 19 hooks in the wild" thread. They wondered whether "looking responsive" can work against "being responsive". At the time they were fixing a ticket about a wrong state that flashed for under half a second. Pending UI should describe what is actually happening. Never show a success message before the server has confirmed. [HN on looking responsive vs being responsive](https://news.ycombinator.com/item?id=44204113)

## `useOptimistic`

`useOptimistic(value, reducer?)` returns a value that equals its input when no Action is pending. During an Action, you can set a temporary value. When the Action ends, React drops the temporary value. The hook then returns whatever the real state is at that point. The [reference](https://react.dev/reference/react/useOptimistic) warns that the setter must run inside an Action or transition. Outside one, the optimistic value flashes and disappears.

Here is a comment thread that shows a new comment at once, marks it as sending and recovers from failure.

```tsx
export function Comments({
  initial,
  postComment,
}: {
  initial: Comment[];
  postComment: (text: string) => Promise<Comment>;
}) {
  const [comments, setComments] = useState(initial);
  const [optimistic, addOptimistic] = useOptimistic(comments, (list, c: Comment) => [...list, c]);
  const [error, setError] = useState<string | null>(null);
  const [draft, setDraft] = useState('');

  async function send(formData: FormData) {
    const text = String(formData.get('text') ?? '').trim();
    if (!text) return;
    setError(null);
    addOptimistic({ id: `temp-${crypto.randomUUID()}`, text, sending: true });
    try {
      const saved = await postComment(text);
      // State set after an await needs its own transition for now.
      startTransition(() => {
        setComments((list) => [...list, saved]);
        setDraft('');
      });
    } catch {
      // The optimistic row disappears when the Action ends.
      // Keep the text in defaultValue so the automatic reset does not lose it.
      setDraft(text);
      setError('Your comment was not posted. Try again.');
    }
  }

  return (
    <section aria-label="Comments">
      <ul>
        {optimistic.map((c) => (
          <li key={c.id} aria-busy={c.sending || undefined}>
            {c.text}
            {c.sending && <small> (sending…)</small>}
          </li>
        ))}
      </ul>
      {error && <p role="alert">{error}</p>}
      <form action={send}>
        <label>
          Comment <input name="text" defaultValue={draft} />
        </label>
        <button type="submit">Post</button>
      </form>
    </section>
  );
}
```

There is no rollback code. That is the main advantage over hand-written optimistic state. The optimistic row exists only while the Action runs. On failure, the Action catches the error and returns normally. The row disappears. The form resets to `defaultValue`. That value now holds the draft. The tests check both paths: the "(sending…)" row during the request, the saved row after success and the restored draft with an alert after failure.

Choose where optimistic state lives by where the data lives. If the list comes from TanStack Query, update the query cache in `onMutate` as shown in [Data fetching and server state](06-data-fetching-and-server-state.md). If the list comes from props or a Server Component, `useOptimistic` is the simpler tool. A 2024 commenter described forms built from a field schema with loading states and data refreshing handled by the framework. Optimistic updates gave low-latency feedback on input-heavy pages. That is the target either way. [HN on composable forms with optimistic updates](https://news.ycombinator.com/item?id=42166351)

## `requestFormReset` and manual submission

Sometimes you want `onSubmit` instead of `action`. Examples are when you must call `preventDefault` for a library, or when you want to reset only on success. React does not reset an `onSubmit` form. [`requestFormReset`](https://react.dev/reference/react-dom/requestFormReset) from `react-dom` opts in. The reset happens when the surrounding transition commits.

```tsx
export function QuickAdd({ save }: { save: (name: string) => Promise<boolean> }) {
  const [isPending, startTransition] = useTransition();

  function onSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const form = event.currentTarget;
    const name = String(new FormData(form).get('name') ?? '').trim();
    if (!name) return;
    startTransition(async () => {
      const ok = await save(name);
      if (ok) {
        startTransition(() => requestFormReset(form));
      }
    });
  }

  return (
    <form onSubmit={onSubmit}>
      <label>
        Item <input name="name" />
      </label>
      <button type="submit" disabled={isPending}>
        Add
      </button>
    </form>
  );
}
```

The inner `startTransition` is not decoration. The scratch project ran a version that called `requestFormReset(form)` directly after the `await`. React 19.3 logged an error. It said the call happened outside a transition or Action. React then reset at once instead of at commit. The async context that marks code as "inside the transition" does not survive `await` yet. The same limit applies to state updates after `await` in `useActionState` reducers.

Read `event.currentTarget` before the first `await`. React stopped pooling events in version 17. The DOM itself still sets `currentTarget` to `null` once the handler returns.

## Debugging walkthrough: the select that forgets

**Symptom.** QA reports that the ticket form keeps the title and email after a validation error. The priority jumps back to "normal". Users who chose "high" submit again without noticing. Urgent tickets arrive as normal.

**Step 1. Reproduce with a test.** The first version of the worked example had no `key` on the select. The validation test asserted that priority stays "high". It failed with "normal". Text inputs and the textarea passed.

**Step 2. Compare the prop with the DOM.** Open React DevTools after the failed submit. The `<select>` has `defaultValue="high"` from the returned state. The DOM shows "normal". The prop is right. The element's default is wrong. The automatic reset copied that wrong default into the visible value. The question is how each element type receives a new default.

**Step 3. Read how React updates a select.** For `<input>` and `<textarea>`, React writes a changed `defaultValue` prop to the DOM element's `defaultValue` property. The form's native `reset()` then restores it. For `<select>` the default is the `defaultSelected` flag on each `<option>`. React 19.3 sets those flags when the select mounts. In the update path of `react-dom`, a changed `defaultValue` on an existing select is applied only when the `multiple` prop also changes. Otherwise the prop change does nothing. The reset restores the option selected at mount.

This matches the June 2025 jab about AI tools that cannot update a select element with `useActionState`. The tools were not alone. The pattern documented for inputs does not carry over to selects. [HN on useActionState and select elements](https://news.ycombinator.com/item?id=44206258)

**Step 4. Choose a fix.**

- **Remount the select** with a `key` derived from the submitted value. A new element mounts with the right `defaultSelected` flags. The reset then restores the submitted option. This is the fix in the worked example. It is one line.
- **Make the select controlled.** Hold priority in `useState` and pass `value` and `onChange`. Reset does not touch controlled fields. Update the state from the Action result on success.
- **Skip the automatic reset** with `onSubmit` and `requestFormReset` only on success.

**Step 5. Keep the test.** The test that caught this asserts every field after an error, not only the text inputs. Upgrades to `react-dom` may change this behavior. The test tells you when the `key` is no longer needed.

The general lesson: when you rely on `defaultValue` to survive a reset, test each kind of form control you use. Checkboxes and radio buttons use `defaultChecked`. Test them the same way.

## Server Functions and progressive enhancement

The worked example runs its Action in the browser. In a framework with Server Functions, the same state and schema work on the server. The changes are small.

```ts
'use server';

const tickets = createTicketServer(); // stand-in for a database module

export async function createTicketAction(
  prev: TicketFormState,
  formData: FormData,
): Promise<TicketFormState> {
  await requireUser(); // every Server Function is a public endpoint: check auth here
  // Same schema and same result shape as the client version.
  return submitTicket(tickets.createTicket, prev, formData);
}
```

```tsx
'use client';

export function NewTicketForm({ initial }: { initial: TicketFormState }) {
  // The permalink is the URL of the page that renders this form. Before
  // hydration, a submit posts there and the server renders the returned state.
  const [state, formAction, isPending] = useActionState(createTicketAction, initial, '/support/new');
  const values = state.status === 'error' ? state.values : undefined;

  return (
    <form action={formAction}>
      {state.status === 'error' && state.formError && <p role="alert">{state.formError}</p>}
      {state.status === 'success' && <p role="status">Ticket {state.ticketId} created.</p>}
      <label>
        Title <input name="title" required minLength={5} defaultValue={values?.title ?? ''} />
      </label>
      {state.status === 'error' && state.fieldErrors.title && <p>{state.fieldErrors.title[0]}</p>}
      {/* …email, priority and details as in the client version… */}
      <button type="submit" disabled={isPending}>
        Create ticket
      </button>
    </form>
  );
}
```

Things to note:

- The state must be serializable. Plain objects, strings and arrays are fine. The `TicketFormState` union qualifies.
- This form keeps native constraints and omits `noValidate`. Before hydration, the browser's own validation is the only client check.
- `submitTicket` runs on the server here. Its "client-side check" is now just the first server check. The schema is the same.
- `requireUser` sits inside the function. A Server Function is a public HTTP endpoint. Anyone can call it with any payload. An October 2025 commenter worried that blending client and server code makes it harder to see where authorization runs. That worry is the reason to put the check inside every function. [HN on authorization in Server Functions](https://news.ycombinator.com/item?id=45726277)

Back in October 2024, a commenter asked how to run client validation before a Server Function. The answer in React 19 is to wrap it. The form's Action is a client function that validates, then calls the Server Function. That costs the no-JS path. Choose based on whether the form must work before hydration. [HN on client validation before server actions](https://news.ycombinator.com/item?id=41756735)

The full security model, revalidation after mutations and framework differences are in [Server Functions](10-server-functions.md) and [Security](24-security.md).

## React Hook Form and other libraries

Actions cover simple forms well. They do not cover everything. React Hook Form (RHF), TanStack Form and Conform remain common. The HN discussion splits along familiar lines.

**For libraries.** A July 2025 commenter liked controlled inputs for their single source of truth. They disliked rerendering on every keypress. They described RHF as a rational answer to the problems of uncontrolled forms. A March 2026 commenter made the same point from the other side. Controlled inputs rerender per keystroke and complicate focus. Uncontrolled inputs push you into debouncing and blur handling. Both create boilerplate that a library can absorb. [HN on controlled vs uncontrolled forms](https://news.ycombinator.com/item?id=44739011) · [HN on keystroke rerenders](https://news.ycombinator.com/item?id=47501613)

**Against libraries.** An August 2025 commenter had tried several form libraries. They found plain form elements with input and submit handlers simpler. In their view the libraries made everything more complicated. An April 2025 commenter noted that controlled forms with complex validation on every keystroke can drag. They added that RHF fixes this at the cost of another bundle dependency. [HN on skipping form libraries](https://news.ycombinator.com/item?id=44784426) · [HN on controlled form performance](https://news.ycombinator.com/item?id=43546996)

**Where libraries hit limits.** A May 2026 commenter described a two-year build of an education SaaS with large dynamic forms. They moved from RHF to TanStack Form. They also moved from Server Actions to oRPC. TanStack Form had no concept of drafts versus final submissions. It had no storage adapters with conflict resolution. Its dirty tracking did not line up when the default state changed. Type inference also struggled with complex arrays. They ended up writing a large custom sync hook. [HN on dynamic forms in production](https://news.ycombinator.com/item?id=48106107)

Our synthesis: reach for a form library when at least two of these hold.

- The form has field arrays or conditional sections that add and remove fields.
- Fields validate against each other as the user types. An example is "end date after start date" across a wizard.
- The form has more than about fifteen fields. Rerender cost or wiring cost shows up.
- The team already uses the library well and has shared field components for it.

Otherwise prefer `<form action>`, `useActionState` and a Zod schema. You get progressive enhancement, transitions and fewer dependencies.

A minimal RHF version of the ticket form looks like this. It was not run in the scratch project. RHF is not installed there.

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

export function TicketFormRHF({ onSave }: { onSave: (t: TicketInput) => Promise<void> }) {
  const {
    register,
    handleSubmit,
    reset,
    formState: { errors, isSubmitting },
  } = useForm({
    resolver: zodResolver(ticketSchema),
    mode: 'onBlur',
    defaultValues: { title: '', email: '', priority: 'normal', details: '' },
  });

  return (
    <form
      noValidate
      onSubmit={handleSubmit(async (data) => {
        await onSave(data);
        reset();
      })}
    >
      <label htmlFor="title">Title</label>
      <input id="title" {...register('title')} aria-invalid={errors.title ? true : undefined} />
      {errors.title && <p>{errors.title.message}</p>}
      {/* …other fields… */}
      <button type="submit" disabled={isSubmitting}>
        Create ticket
      </button>
    </form>
  );
}
```

The same Zod schema drives both versions. The [resolvers package](https://github.com/react-hook-form/resolvers) documents Zod 4 support. Check your installed versions before you upgrade either library.

**RHF and the React Compiler.** `useForm().watch` mutates hidden state behind a stable function. The compiler's [incompatible-library lint](https://react.dev/reference/eslint-plugin-react-hooks/lints/incompatible-library) uses `watch` as its example. The compiler skips components that use it. Prefer `useWatch` for reactive reads. Expect those components to stay unmemoized until the library changes. [React Compiler and memoization](20-react-compiler-and-memoization.md) covers this lint in more detail.

## Testing forms

- Query by label and role. `getByLabelText('Title')` fails when a label is missing. That is a real accessibility bug.
- Assert `toHaveAccessibleDescription` for error messages. That checks the `aria-describedby` wiring end to end.
- Assert every field after an error. The select bug above passed every text-input assertion.
- Gate slow server calls with a promise you resolve by hand. Then you can assert the pending UI and the disabled button before the response.
- Keep the Action a plain function with injected dependencies. You can unit test it with a `FormData` and no rendering.
- Spy on `console.error` when testing `requestFormReset` or `startTransition` code. React reports transition misuse there, not by throwing.

## Review checklist

- [ ] Expected failures are returned as state. Only real bugs throw to an error boundary.
- [ ] Each field's `defaultValue` comes from the returned state after an error. Selects, checkboxes and radios are tested separately.
- [ ] The same Zod schema runs in the browser and on the server. The server also enforces rules only it can check.
- [ ] Each error message is linked with `aria-describedby`. Fields set `aria-invalid`. Focus moves to the first invalid field.
- [ ] Form-level errors use `role="alert"`. Success uses `role="status"`.
- [ ] The submit button shows pending state through `useFormStatus` or `isPending`.
- [ ] Side-effecting submits carry an idempotency key. The server stores the first result per key.
- [ ] State set after `await` inside an Action is wrapped in `startTransition`. That includes `requestFormReset`.
- [ ] `useOptimistic` setters run only inside an Action. Failure paths keep the user's input.
- [ ] Server Functions check authentication and authorization inside the function body.
- [ ] Forms that must work without JavaScript use a Server Function, a permalink and native constraints.
- [ ] A form library is used only where field arrays, cross-field rules or form size justify it.
