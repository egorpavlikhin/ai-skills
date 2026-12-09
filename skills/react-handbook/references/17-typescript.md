# TypeScript with React 19

[Back to the guide](index.md)

## Scope and stance

TypeScript is the default language for React work in 2026. The question is no longer whether to use it. The questions are where types pay for themselves and where they cost more than they return. This chapter covers the patterns that matter day to day. It covers props and children, refs in React 19, generic components, discriminated unions for state, typing `useReducer` and `useActionState`, and typing Server Functions with Zod at the boundary. It ends with the React 19 type changes that break upgrades.

Every snippet here was type-checked with TypeScript 7 against `@types/react` 19.3. Behavior worth running was tested with Vitest and React Testing Library. Upgrade mechanics are in [Upgrading to React 19](25-upgrading-to-react-19.md). Form behavior is in [Forms and Actions](07-forms-and-actions.md). Security rules for Server Functions are in [Server Functions](10-server-functions.md).

TypeScript 7 is the Go-based compiler that shipped in July 2026. A commenter on the release thread posted the published benchmarks. Type-checking the VS Code codebase went from about 126 seconds to about 11. Other large projects saw speedups between 8 and 12 times. That changes the economics of strictness. Full `tsc --noEmit` in CI and in pre-commit hooks is now cheap on most React codebases. [HN on TypeScript 7 speedups](https://news.ycombinator.com/item?id=48836176)

## A note on difficulty

TypeScript's type system is powerful and its learning curve is steep. A November 2025 commenter observed that many developers with years of TypeScript experience still struggle to write a basic utility type. A reply from a self-described types enthusiast said they would push back on a clever recursive type in review because of the maintenance burden. A third commenter described the skill gap they see. Less experienced developers reach for `any` and `@ts-ignore` instead of fixing the model. [HN on the TypeScript learning curve](https://news.ycombinator.com/item?id=46018479) · [HN on rejecting clever types](https://news.ycombinator.com/item?id=46019101) · [HN on any and ts-ignore](https://news.ycombinator.com/item?id=46018588)

Library types add their own weight. A May 2025 commenter found the types of MUI, React Aria and React Hook Form daunting to navigate. Another commenter in a related discussion had a simple method for long errors. Read from the bottom of the message upward until you find the actual mismatch. [HN on daunting library types](https://news.ycombinator.com/item?id=43894645) · [HN on reading TypeScript errors](https://news.ycombinator.com/item?id=44024635)

The handbook's position follows from that. Application code should use plain object types, unions and a few standard utilities such as `Omit`, `Pick` and `ComponentProps`. Advanced type-level programming belongs in a small number of shared helpers with tests. If a type takes longer to read than the function it describes, simplify the function.

## Typing props and children

Write props as a type and annotate the parameter. Do not use `React.FC`. It adds nothing in React 19 and it hides the return type. A May 2025 commenter called it unnecessary in a code comparison, and current React docs examples do not use it. [HN on React.FC](https://news.ycombinator.com/item?id=43903293) · [react.dev on TypeScript](https://react.dev/learn/typescript)

```tsx
import type { ReactNode } from 'react';

type CardProps = {
  title: string;
  footer?: ReactNode;
  children: ReactNode;
};

export function Card({ title, footer, children }: CardProps) {
  return (
    <section aria-labelledby="card-title">
      <h2 id="card-title">{title}</h2>
      {children}
      {footer ? <footer>{footer}</footer> : null}
    </section>
  );
}
```

`ReactNode` is the right type for anything you render. It accepts elements, strings, numbers, `null`, `undefined`, booleans, arrays and portals. Use `ReactElement` only when the component inspects or clones a child. That is rare and covered in the type changes section below. Make `children` required when the component is meaningless without it. Make it optional otherwise. `PropsWithChildren` still exists. It is a matter of taste. An explicit `children` field is easier to read in a long props type.

For a callback prop, name the type by intent. `onSelect: (jobId: string) => void` documents more than `onChange: (value: string) => void`. For a render prop, return `ReactNode`.

## Extending native elements and refs as props

React 19 passes `ref` to function components as an ordinary prop. `forwardRef` is no longer needed for new components. The React team has said it will deprecate and remove `forwardRef` in a future version. A December 2024 commenter singled this out as one of the best parts of the release. By January 2026 a commenter reviewing a new project treated `forwardRef` in React 19 code as a sign of AI-generated code trained on older examples. [HN on ref as a prop](https://news.ycombinator.com/item?id=42331806) · [HN on forwardRef as a tell](https://news.ycombinator.com/item?id=46558387) · [react.dev on React 19](https://react.dev/blog/2024/12/05/react-19)

`ComponentProps<'button'>` includes every attribute of a `<button>` and, in React 19 types, `ref?: Ref<HTMLButtonElement>`. Spread the rest props onto the element and the ref goes with them.

```tsx
import { useRef, type ComponentProps, type ComponentRef } from 'react';

type ButtonProps = ComponentProps<'button'> & {
  tone?: 'primary' | 'danger';
};

export function Button({ tone = 'primary', type = 'button', ...rest }: ButtonProps) {
  return <button type={type} data-tone={tone} {...rest} />;
}

// Wrap a component and stay in sync with its props without retyping them.
type SubmitButtonProps = Omit<ComponentProps<typeof Button>, 'type'> & {
  pendingLabel: string;
  pending: boolean;
};

export function SubmitButton({ pending, pendingLabel, children, ...rest }: SubmitButtonProps) {
  return (
    <Button type="submit" aria-disabled={pending} {...rest}>
      {pending ? pendingLabel : children}
    </Button>
  );
}

// The instance type a ref on Button receives.
type ButtonHandle = ComponentRef<typeof Button>; // HTMLButtonElement

export function FocusDemo() {
  const buttonRef = useRef<ButtonHandle>(null);
  return (
    <>
      <Button ref={buttonRef}>Save</Button>
      <Button tone="danger" onClick={() => buttonRef.current?.focus()}>
        Focus save
      </Button>
    </>
  );
}
```

Some practical rules:

- `ComponentProps<'x'>` is the React 19 default. `ComponentPropsWithRef` and `ComponentPropsWithoutRef` remain for code that must exclude or require the ref explicitly.
- `ComponentRef<typeof X>` replaces the deprecated `ElementRef`. It reads the ref type from a component or an intrinsic element name.
- `ComponentProps<typeof X>` keeps a wrapper in sync with the wrapped component. When the inner component gains a prop, the wrapper gets it for free.
- Use `Omit` to remove props you control, such as `type` above or `className` in a design system primitive. See [Styling](15-styling.md) for why a closed `className` API helps.

A January 2025 commenter showed the same idea for a modal on the native `<dialog>` element. The component took `ComponentProps<'dialog'>` plus an `isOpen` flag and synced the two in an effect. That is the pattern used in [Accessibility](16-accessibility.md). [HN on typing a dialog wrapper](https://news.ycombinator.com/item?id=42741617)

### Polymorphic components

A polymorphic `as` prop that accepts any element type is one of the hardest things to type well in React. The full version needs conditional types over `ElementType` and produces slow, confusing errors. Most apps need only two or three choices. A discriminated union of those choices is simple and precise.

```tsx
type LinkOrButtonProps =
  | ({ href: string } & ComponentProps<'a'>)
  | ({ href?: undefined } & ComponentProps<'button'>);

export function Action(props: LinkOrButtonProps) {
  if (props.href !== undefined) {
    return <a {...props} />;
  }
  return <button type="button" {...props} />;
}
```

Passing `href` makes it a link with link attributes. Omitting it makes it a button with button attributes. Invalid combinations such as `href` with `disabled` fail to compile. If you need arbitrary element types, use the `render` or `asChild` prop from your headless library. Those already have working types.

## Generic components

A component that works on a list of items of any shape should be generic. TypeScript infers the type parameter from props. Callers get typed callbacks without casting.

```tsx
import { useId, type ReactNode } from 'react';

type SelectProps<T> = {
  label: string;
  options: readonly T[];
  value: T | null;
  onChange: (value: T) => void;
  getKey: (option: T) => string;
  renderLabel?: (option: T) => ReactNode;
};

export function Select<T>({ label, options, value, onChange, getKey, renderLabel }: SelectProps<T>) {
  const id = useId();
  const selectedKey = value === null ? '' : getKey(value);
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <select
        id={id}
        value={selectedKey}
        onChange={(event) => {
          const next = options.find((option) => getKey(option) === event.target.value);
          if (next !== undefined) onChange(next);
        }}
      >
        <option value="" disabled>
          Choose…
        </option>
        {options.map((option) => (
          <option key={getKey(option)} value={getKey(option)}>
            {renderLabel ? renderLabel(option) : getKey(option)}
          </option>
        ))}
      </select>
    </>
  );
}

type Technician = { id: string; name: string; region: 'north' | 'south' };

const technicians = [
  { id: 't1', name: 'Ana', region: 'north' },
  { id: 't2', name: 'Bo', region: 'south' },
] as const satisfies readonly Technician[];

export function AssignTechnician({ onAssign }: { onAssign: (tech: Technician) => void }) {
  return (
    <Select
      label="Technician"
      options={technicians}
      value={null}
      getKey={(tech) => tech.id}
      renderLabel={(tech) => `${tech.name} (${tech.region})`}
      onChange={(tech) => onAssign(tech)}
    />
  );
}
```

Three details are worth copying. `readonly T[]` accepts both mutable arrays and `as const` arrays. `getKey` makes the component independent of any `id` field convention. `as const satisfies readonly Technician[]` checks the data against the domain type while keeping literal types. In a `.tsx` file, write generic arrow functions as `<T,>(props: Props<T>) =>` so the parser does not read `<T>` as JSX. Function declarations avoid the issue.

Generics do not survive every wrapper. `memo` and some higher-order helpers return a non-generic component type. If you need a memoized generic component, cast the result back to the generic signature in one place. With React Compiler enabled, you rarely need `memo` at all. See [React Compiler and memoization](20-react-compiler-and-memoization.md).

## Typing context and event handlers

Context needs one decision. What should a component see when no provider is above it? For most app contexts there is no sensible default. Type the context as nullable and write one hook that narrows the null away.

```tsx
import { createContext, use, useState, type ChangeEvent, type ReactNode, type SubmitEvent } from 'react';

type JobContextValue = {
  jobId: string;
  notes: string;
  setNotes: (notes: string) => void;
};

const JobContext = createContext<JobContextValue | null>(null);

export function JobProvider({ jobId, children }: { jobId: string; children: ReactNode }) {
  const [notes, setNotes] = useState('');
  return <JobContext value={{ jobId, notes, setNotes }}>{children}</JobContext>;
}

export function useJob(): JobContextValue {
  const value = use(JobContext);
  if (value === null) throw new Error('useJob must be used inside <JobProvider>');
  return value;
}

export function NotesField({ onSave }: { onSave: (jobId: string, notes: string) => void }) {
  const { jobId, notes, setNotes } = useJob();

  function handleChange(event: ChangeEvent<HTMLTextAreaElement>) {
    setNotes(event.currentTarget.value);
  }

  function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
    event.preventDefault();
    onSave(jobId, notes);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="notes">Notes</label>
      <textarea id="notes" value={notes} onChange={handleChange} />
      <button type="submit">Save notes</button>
    </form>
  );
}
```

React 19 lets you render `<JobContext value>` directly as the provider. `use(JobContext)` reads it and, unlike `useContext`, may be called conditionally. The hook throws a clear error when a provider is missing. Components that call `useJob()` never handle `null`. The test renders `NotesField` without a provider and asserts the error message.

Event handlers written inline infer their event type from the prop. Named handlers need an annotation. Use the specific event type and the element type, as in `ChangeEvent<HTMLTextAreaElement>`. Read values from `currentTarget`. Its type is the element the handler is attached to. `target` may be a child. Recent `@types/react` 19 releases deprecate `FormEvent` because no such DOM event exists. Use `SubmitEvent` for `onSubmit` and `ChangeEvent` or `InputEvent` for field changes.

## Discriminated unions for state

Most UI state bugs are impossible combinations. A request is loading and also has an error. A form is saved and also has field errors. A discriminated union makes each combination a separate case with its own fields. The compiler then refuses code that reads a field from the wrong case.

```ts
export type UploadState =
  | { status: 'idle' }
  | { status: 'uploading'; fileName: string; progress: number }
  | { status: 'done'; fileName: string; url: string }
  | { status: 'failed'; fileName: string; error: string };

export type UploadEvent =
  | { type: 'start'; fileName: string }
  | { type: 'progress'; progress: number }
  | { type: 'succeed'; url: string }
  | { type: 'fail'; error: string }
  | { type: 'reset' };

export class UnexpectedValueError extends Error {
  constructor(value: never) {
    super(`Unexpected value: ${JSON.stringify(value)}`);
  }
}

export function uploadReducer(state: UploadState, event: UploadEvent): UploadState {
  switch (event.type) {
    case 'start':
      return { status: 'uploading', fileName: event.fileName, progress: 0 };
    case 'progress':
      return state.status === 'uploading' ? { ...state, progress: event.progress } : state;
    case 'succeed':
      return state.status === 'uploading'
        ? { status: 'done', fileName: state.fileName, url: event.url }
        : state;
    case 'fail':
      return state.status === 'uploading'
        ? { status: 'failed', fileName: state.fileName, error: event.error }
        : state;
    case 'reset':
      return { status: 'idle' };
    default:
      throw new UnexpectedValueError(event);
  }
}

export function describeUpload(state: UploadState): string {
  switch (state.status) {
    case 'idle':
      return 'No file selected';
    case 'uploading':
      return `Uploading ${state.fileName}: ${Math.round(state.progress * 100)}%`;
    case 'done':
      return `Uploaded ${state.fileName}`;
    case 'failed':
      return `Upload of ${state.fileName} failed: ${state.error}`;
    default:
      return state satisfies never;
  }
}
```

The two `default` branches show the two exhaustiveness idioms. `state satisfies never` fails to compile when someone adds a fifth status and forgets this switch. A November 2025 commenter said 99% of their use of `satisfies` was exactly this check. A reply described the stronger form. An error class whose constructor accepts only `never` gives a compile-time check and a runtime throw if bad data slips past the types. Use the throwing form in reducers that receive events from outside your code. [HN on satisfies never](https://news.ycombinator.com/item?id=46019613) · [HN on a never-typed error](https://news.ycombinator.com/item?id=46020184)

The reducer also narrows on the current state. A late `progress` event after a failure is ignored instead of resurrecting the upload. The test covers that case. This is the kind of bug that union types make visible. With a flat state object of optional fields, nothing would prompt you to handle it.

### Typing useReducer

`useReducer` infers the state and action types from the reducer. You do not need type arguments.

```tsx
const initialUpload: UploadState = { status: 'idle' };

export function UploadPanel() {
  const [state, dispatch] = useReducer(uploadReducer, initialUpload);
  return (
    <div>
      <p>{state.status}</p>
      <button type="button" onClick={() => dispatch({ type: 'start', fileName: 'report.pdf' })}>
        Start
      </button>
      {/* @ts-expect-error 'pause' is not an UploadEvent. */}
      <button type="button" onClick={() => dispatch({ type: 'pause' })}>
        Pause
      </button>
    </div>
  );
}
```

An inline literal such as `useReducer(uploadReducer, { status: 'idle' })` is checked against the reducer and compiles. A separate constant needs an annotation. Without one, TypeScript widens `'idle'` to `string` and the call fails. React 19 also changed the `useReducer` generics. Code that passed `React.Reducer<State, Action>` as a type argument breaks on upgrade. Delete the argument and let inference work. If you must be explicit, pass the state and a tuple of the action, as in `useReducer<State, [Action]>`. [react.dev on useReducer](https://react.dev/reference/react/useReducer)

## Typing Server Functions and Actions

A Server Function is a public endpoint. TypeScript types on its parameters are a promise about what well-behaved callers send. They are not a check. A 2025 commenter put it bluntly. A function typed to take a string will happily receive a number at runtime. The types vanish at build time. That is why schema validators exist. [HN on runtime type erasure](https://news.ycombinator.com/item?id=43545577)

The pattern that works is to treat the schema as the source of truth. Infer the TypeScript type from it. Parse every input with it. Return a serializable discriminated union.

```ts
'use server';

import { z } from 'zod';
import { requireUser, saveProfile } from './profile-store';

const ProfileInput = z.object({
  displayName: z.string().trim().min(2, 'Use at least 2 characters').max(40),
  email: z.email('Enter a valid email address'),
  notify: z.stringbool().default(false),
});

export type ProfileInput = z.infer<typeof ProfileInput>;
type FieldName = keyof ProfileInput;

export type ProfileState =
  | { status: 'idle' }
  | { status: 'invalid'; fieldErrors: Partial<Record<FieldName, string[]>>; values: Record<string, string> }
  | { status: 'saved'; savedAt: string }
  | { status: 'error'; message: string };

export const initialProfileState: ProfileState = { status: 'idle' };

export async function updateProfile(_prev: ProfileState, formData: FormData): Promise<ProfileState> {
  const user = await requireUser();

  const raw = Object.fromEntries(formData);
  const parsed = ProfileInput.safeParse(raw);
  if (!parsed.success) {
    return {
      status: 'invalid',
      fieldErrors: z.flattenError(parsed.error).fieldErrors,
      values: Object.fromEntries(
        Object.entries(raw).filter((entry): entry is [string, string] => typeof entry[1] === 'string'),
      ),
    };
  }

  try {
    await saveProfile(user.id, parsed.data);
    return { status: 'saved', savedAt: new Date().toISOString() };
  } catch {
    return { status: 'error', message: 'Could not save your profile. Try again.' };
  }
}
```

Notes on each decision:

- **Signature.** `useActionState` calls the action with the previous state first and the payload second. The function's parameter types therefore decide the hook's types. No type arguments are needed at the call site.
- **FormData.** `formData.get()` returns `FormDataEntryValue | null`. That union includes `File`. A 2024 commenter found FormData hard to type in Remix actions for the same reason. Do not cast. `Object.fromEntries` followed by `safeParse` turns the loose input into a typed object in one step. `z.stringbool()` turns a checkbox's `"true"` or its absence into a boolean. [HN on typing FormData](https://news.ycombinator.com/item?id=41454940)
- **Authorization.** `requireUser()` runs before parsing. Anyone can call the endpoint with any payload.
- **Return type.** The result crosses the network. Keep it to plain objects, strings, numbers, booleans and arrays. RSC serialization does support more. An April 2025 commenter noted it round-trips `Date` and `Map`. A plain JSON-shaped result keeps the same function usable from a REST client, a test or a future framework. The tested copy returns `savedAt` as an ISO string for that reason. [HN on RSC serialization](https://news.ycombinator.com/item?id=43700076)
- **Values echo.** React resets uncontrolled fields after a successful Action. A validation failure counts as success because nothing threw. Returning `values` lets the form restore what the user typed.
- **Errors.** Unexpected failures become a generic message. Stack traces and database errors stay in server logs.

The client side then needs no explicit types at all.

```tsx
import { useActionState } from 'react';
import { initialProfileState, updateProfile, type ProfileState } from './profile-action';

function fieldError(state: ProfileState, field: 'displayName' | 'email') {
  return state.status === 'invalid' ? state.fieldErrors[field]?.[0] : undefined;
}

export function ProfileForm() {
  const [state, formAction, isPending] = useActionState(updateProfile, initialProfileState);
  const values = state.status === 'invalid' ? state.values : {};
  const nameError = fieldError(state, 'displayName');
  // ...inputs with defaultValue={values.displayName ?? ''}, aria-invalid and aria-describedby
  return <form action={formAction}>{/* fields, submit button, role="status" message */}</form>;
}
```

`state` is `ProfileState`. `formAction` accepts `FormData`. `isPending` is a boolean. The tested copy renders the full form, submits invalid data, checks that the error is linked to the field, and then submits valid data.

### One schema, several shapes

A May 2025 commenter on the Zod 4 release lamented how many times full-stack apps describe the same shape. There is client validation, an API definition, server validation and an ORM schema. Zod does not remove all of those. It does let one schema produce the TypeScript type, the server check and, through `z.toJSONSchema`, an API description. [HN on describing shapes many times](https://news.ycombinator.com/item?id=44030996) · [Zod API](https://zod.dev/api)

Zod is not the only choice. A May 2025 commenter chose ArkType for speed and TypeScript-like syntax after comparing options. Valibot targets small bundles. If a validator runs in the browser on every keystroke, measure bundle size and parse time. On the server the difference rarely matters. [HN on ArkType versus Zod](https://news.ycombinator.com/item?id=44031120)

Server Functions are often described as giving end-to-end type safety. A March 2026 commenter called typed RPC from database to UI a major milestone for JavaScript. That safety holds only for your own client. The schema is what protects the server from everyone else. [HN on end-to-end type safety](https://news.ycombinator.com/item?id=47363403)

### Typing a Server Function called outside a form

When you call a Server Function from an event handler, type it like any async function. Wrap the call in `startTransition` so React tracks the pending state.

```tsx
export function QuickSave({ displayName, email }: { displayName: string; email: string }) {
  const [isPending, startTransition] = useTransition();
  const [message, setMessage] = useState('');

  function save() {
    const formData = new FormData();
    formData.set('displayName', displayName);
    formData.set('email', email);
    startTransition(async () => {
      const result = await updateProfile(initialProfileState, formData);
      startTransition(() => setMessage(result.status === 'saved' ? 'Saved' : 'Not saved'));
    });
  }

  return (
    <>
      <button type="button" onClick={save} aria-disabled={isPending}>
        Quick save
      </button>
      <p role="status">{message}</p>
    </>
  );
}
```

The return type narrows like any other union. That is a strong reason to return a union instead of throwing for expected failures. The state update after `await` sits in its own `startTransition`. React does not carry the transition across an `await` on its own.

## Zod at other boundaries

The same rule applies anywhere untyped data enters the app. A November 2025 commenter listed the edges worth guarding. Route parameters should be validated, not just typed as strings. Public APIs should validate input and sometimes output. Persisted client state can be stale or tampered with. [HN on validating at the edges](https://news.ycombinator.com/item?id=46031762)

```ts
import { z } from 'zod';

const Job = z.object({
  id: z.string(),
  status: z.enum(['scheduled', 'in_progress', 'done']),
  scheduledFor: z.iso.datetime().transform((value) => new Date(value)),
  technician: z.object({ id: z.string(), name: z.string() }).nullable(),
});

export type Job = z.infer<typeof Job>; // scheduledFor is a Date after parsing

export async function fetchJson<S extends z.ZodType>(url: string, schema: S): Promise<z.infer<S>> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`GET ${url} failed with ${response.status}`);
  const result = schema.safeParse(await response.json());
  if (!result.success) {
    throw new Error(`Unexpected response from ${url}: ${z.prettifyError(result.error)}`);
  }
  return result.data;
}

export const getJob = (id: string) => fetchJson(`/api/jobs/${encodeURIComponent(id)}`, Job);
```

Use `fetchJson` as the `queryFn` in TanStack Query or inside a router loader. A contract break then fails loudly with the URL and the field path. It does not surface three components later as `undefined is not a function`. The `transform` turns the ISO string into a `Date` once at the edge. See [Data fetching](06-data-fetching-and-server-state.md) for where the call belongs.

Parsing responses has a cost. For large lists on hot paths, parse in development and in tests, and sample in production. For data that drives money, permissions or writes, always parse.

## React 19 type changes that break upgrades

The React 19 upgrade guide lists several type changes. Codemods handle most of them. These are the ones that show up in review afterwards. [react.dev React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)

```tsx
import { useRef, isValidElement, type JSX, type ReactElement, type ReactNode } from 'react';

export function RefChanges() {
  // @ts-expect-error React 19 types: useRef needs an initial value.
  const missing = useRef<number>();

  const renderCount = useRef(0); // RefObject<number>, current is writable
  renderCount.current += 1;

  const inputRef = useRef<HTMLInputElement>(null); // RefObject<HTMLInputElement | null>

  return (
    <input
      ref={(node) => {
        inputRef.current = node;
      }}
      data-missing={String(missing.current)}
    />
  );
}

export function ExpressionBodyRef() {
  const inputRef = useRef<HTMLInputElement>(null);
  // @ts-expect-error An expression body returns the node.
  return <input ref={(node) => (inputRef.current = node)} />;
}

export function Badge(): JSX.Element {
  return <span>New</span>;
}

export function readLabel(node: ReactNode): string | undefined {
  if (!isValidElement(node)) return undefined;
  // @ts-expect-error props is unknown until you say what you expect.
  node.props.label;
  const element = node as ReactElement<{ label?: string }>;
  return element.props.label;
}
```

What each part shows:

- **`useRef` requires an argument.** `useRef<T>()` no longer compiles. Write `useRef<T | undefined>(undefined)` or `useRef<T>(null)`. All refs are now mutable. `MutableRefObject` is deprecated in favor of a single `RefObject<T>`.
- **Ref callbacks must not return a value accidentally.** React 19 treats a function returned from a ref callback as a cleanup. An arrow with an expression body such as `ref={(n) => (inputRef.current = n)}` returns the node. TypeScript rejects it. Use a block body. Ref cleanup is covered in [Effects and escape hatches](03-effects-and-escape-hatches.md).
- **The global `JSX` namespace is gone.** Import `JSX` from `react` or write `React.JSX.Element`. Module augmentation for custom elements now goes inside `declare module 'react' { namespace JSX { ... } }`.
- **`ReactElement` props default to `unknown`.** Code that read `element.props.anything` compiled before because the default was `any`. Now you must state the expected props type. Treat each such site as a review flag. Introspecting children is fragile. Composition or explicit props are usually better. See [Component design](04-component-design.md).
- **`useReducer` generics changed.** Remove explicit type arguments and annotate the initial state instead, as shown earlier.
- **Deprecated helpers.** `ElementRef` becomes `ComponentRef`. `forwardRef` still type-checks but new code should not use it.

### Typing CSS custom properties

React's `CSSProperties` does not know about custom properties. Passing `style={{ '--pin-color': color }}` fails to compile. Do not cast at every call site. Augment the type once.

```ts
import 'react';

declare module 'react' {
  interface CSSProperties {
    [name: `--${string}`]: string | number | undefined;
  }
}
```

The template literal index signature accepts any name that starts with `--` and nothing else. Typos in standard properties still fail.

## Debugging walkthrough: the upgrade that compiled but broke the form

**Symptom.** After an upgrade to React 19 and a move from a `useState` form to `useActionState`, QA reports that the profile form clears every field when validation fails. Type-checking passes. Unit tests of the action pass.

**Step 1. Check the action in isolation.** The action returns `{ status: 'invalid', fieldErrors }` as designed. The unit test confirms the field errors.

**Step 2. Check what React does with the result.** The React docs for `<form>` state that uncontrolled fields reset after an Action succeeds. "Succeeds" means it did not throw. The validation result is a success from React's point of view.

**Step 3. Choose a fix.** There are three options.
- Echo submitted values in the invalid state and use them as `defaultValue`. This is the approach in this chapter. It works with progressive enhancement and keeps the action testable.
- Make the inputs controlled. That works but adds state and re-renders for every keystroke.
- Submit through `onSubmit` with `preventDefault` and call the action inside `startTransition`. React does not reset the form in that case. You lose no-JavaScript submission.

**Step 4. Encode the fix in types.** Add `values` to the `invalid` branch of the union. Every component that renders the form must now read from `state.values` to compile cleanly. That makes the requirement visible to the next developer.

**Step 5. Add the test that would have caught it.** Render the form, submit invalid input, and assert the input still has the typed value. The tested copy does exactly that with `toHaveValue('A')`.

## Decision tests

1. **Is a prop a renderable thing?** Use `ReactNode`. Use `ReactElement<P>` only when you clone or inspect it.
2. **Does a component wrap a native element?** Extend `ComponentProps<'element'>` and spread the rest. Do not add `forwardRef`.
3. **Does a component wrap another component?** Derive props with `ComponentProps<typeof Inner>` and `Omit`.
4. **Does a component work with items of any shape?** Make it generic and require a `getKey` callback.
5. **Can two fields of state contradict each other?** Replace them with a discriminated union and add an exhaustiveness check.
6. **Does data come from outside the process?** Parse it with a schema at the boundary. Infer the type from the schema.
7. **Is a type harder to read than the code it describes?** Simplify the code or move the type into a tested shared helper.

## Review checklist

- No `React.FC`. Props are a named type on the parameter.
- No new `forwardRef`. Refs travel as props through `ComponentProps<'element'>`.
- `ComponentRef` instead of `ElementRef`. `React.JSX` or an imported `JSX` instead of the global namespace.
- Every `useRef` has an initial value. Ref callbacks use block bodies.
- State with mutually exclusive cases is a discriminated union. Switches over it end in `satisfies never` or a `never`-typed throw.
- `useReducer` and `useActionState` get their types from the reducer or action. Initial state is annotated with the union type.
- Server Functions authorize first, then parse `FormData` or arguments with a schema. They return serializable unions. They never trust parameter types.
- External data is parsed once at the edge with a schema. The rest of the code uses the inferred type.
- `any`, `as` casts and `@ts-expect-error` in application code each have a comment explaining why.
- CI runs `tsc --noEmit` on every change.
