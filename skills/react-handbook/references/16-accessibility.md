# Accessibility in React applications

[Back to the guide](index.md)

## Why this is an engineering topic

Accessibility failures in React apps are rarely about missing knowledge of ARIA. They come from a handful of repeated engineering decisions. Teams use a `div` where a `button` belongs. They render a modal that does not trap focus or hide the page behind it. A client-side route change leaves focus on a link that no longer exists. A form shows errors only in red text. A spinner appears and disappears without telling a screen reader user anything.

Each of these is a code review finding with a known fix. This chapter covers the fixes in the order you meet them. It starts with semantic HTML, then focus management, forms with Actions, live regions, headless libraries and testing. It ends with a full review of an autocomplete component.

The legal side has also moved. The European Accessibility Act began applying to many consumer services in the EU on June 28, 2025. It references WCAG 2.1 AA through the EN 301 549 standard. A January 2025 commenter flagged that travel booking and similar systems would need to test against it. A May 2026 commenter who builds sites for clinics made the practical point. You have to be accessible before a user with a disability arrives. That user cannot use your product to tell you the product is broken. [HN on the European Accessibility Act](https://news.ycombinator.com/item?id=42632604) · [HN on being accessible in advance](https://news.ycombinator.com/item?id=48160634) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

Styling choices and headless kits are compared in [Styling](15-styling.md). Form mechanics are covered in [Forms and Actions](07-forms-and-actions.md). Test tooling in general is in [Testing](18-testing.md).

## Semantic HTML first

The browser already ships accessible controls. A `<button>` is focusable, activates with Enter and Space, and announces itself as a button. An `<a href>` supports middle click, open in new tab and copy link. A `<select>` works with every input method the platform supports. You get all of that by choosing the right element.

### The div-button problem

```tsx
// Looks like a button. Is not one.
<div className="btn" onClick={deleteJob}>Delete job</div>

// Is a button.
<button type="button" onClick={deleteJob}>Delete job</button>
```

The `div` version fails four ways. It cannot receive keyboard focus. It does not respond to Enter or Space. Assistive technology does not announce it as interactive. It gives no hint in a list of controls. Fixing it by hand needs `role="button"`, `tabIndex={0}` and a key handler for both keys. That is three things to get right instead of one element.

A 2024 thread captured the full argument. A commenter asked what was wrong with clickable divs when they wanted to avoid default link behavior. Replies listed the failures. Accessibility tools may not detect the element as interactive. Middle click and open in new tab break. And the platform already has an element for a clickable thing that is not a link. Another reply drew the line cleanly. If it navigates, use a link. If it acts, use a button. [HN on clickable divs](https://news.ycombinator.com/item?id=42283702) · [HN on links for navigation](https://news.ycombinator.com/item?id=42283955)

React does not cause div soup. A May 2026 commenter observed that it does not discourage it either. Component abstraction hides the element choice from the people who use the component. A `<Card onClick>` that renders a `div` spreads the problem to every caller. Review the element at the component definition. That is the only place where the fix scales. [HN on div soup and frameworks](https://news.ycombinator.com/item?id=48161155)

### Prefer native controls, but test them

Native controls have improved. The `<dialog>` element, the `popover` attribute, `<input type="datetime-local">` and customizable `<select>` all reduce the JavaScript you need. They are not automatically better for every user. An October 2026 commenter replaced a 100 KB React date picker with a native `datetime-local` input as part of an accessibility project. Within a day a customer using Firefox with the NVDA screen reader asked for the old picker back. Native is the right default. A real assistive technology check is still required. [HN on a native date input backlash](https://news.ycombinator.com/item?id=49958507)

### ARIA is a repair tool

The first rule of ARIA is to use a native element when one exists. A December 2025 thread on the "no ARIA is better than bad ARIA" guidance produced a striking example. A developer added `role="application"` to the root of a web app because the app felt like an application. That role tells screen readers to stop providing their own navigation. The app became unusable with a screen reader. [HN on role=application](https://news.ycombinator.com/item?id=46204092)

A May 2026 thread on `aria-label` added a practical frustration. A commenter noted that labeling rules differ by element and that assistive technology support is inconsistent. You cannot always do the standards-compliant thing and expect it to work everywhere. That is an argument for fewer custom widgets, not for more ARIA. [HN on inconsistent assistive technology support](https://news.ycombinator.com/item?id=48278739)

## Focus management

Keyboard and screen reader users follow focus. Any time your app moves the user's context without a full page load, you own where focus goes.

### Dialogs

A modal dialog has five requirements. It needs an accessible name. Focus moves inside when it opens. Tab stays inside while it is open. Escape closes it. Focus returns to the control that opened it when it closes. Content behind it must be inert to pointer, keyboard and screen reader.

Many component libraries implemented the last requirement with `aria-hidden` on siblings of a portal. That approach leaks. Several commenters reported audit failures. A 2025 commenter's product failed an accessibility audit because a major framework's modal did not truly hide the page from screen readers. Their team rebuilt the modal on the native `<dialog>` element. A 2026 commenter on another team said they could not pass accessibility reviews with modals from MUI or Reactstrap. Only native `showModal()` made the whole page inert. [HN on a modal audit failure](https://news.ycombinator.com/item?id=44064654) · [HN on dialog passing reviews](https://news.ycombinator.com/item?id=47089218)

The native element has one friction point with React. A November 2025 commenter described it. `<dialog>` is driven by method calls such as `showModal()` and `close()`. React prefers a declarative `open` prop. The fix is a small effect that syncs the two. [HN on dialog and React's model](https://news.ycombinator.com/item?id=45883751)

```tsx
import { useEffect, useId, useRef, type ReactNode } from 'react';

type ConfirmDialogProps = {
  open: boolean;
  title: string;
  children: ReactNode;
  confirmLabel: string;
  onConfirm: () => void;
  onClose: () => void;
};

export function ConfirmDialog({ open, title, children, confirmLabel, onConfirm, onClose }: ConfirmDialogProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);
  const titleId = useId();

  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;
    if (open && !dialog.open) {
      const opener = document.activeElement instanceof HTMLElement ? document.activeElement : null;
      dialog.showModal();
      return () => {
        if (dialog.open) dialog.close();
        opener?.focus();
      };
    }
  }, [open]);

  return (
    <dialog ref={dialogRef} aria-labelledby={titleId} onClose={onClose}>
      <h2 id={titleId}>{title}</h2>
      {children}
      <form method="dialog">
        <button type="submit" autoFocus>
          Cancel
        </button>
        <button type="button" onClick={onConfirm}>
          {confirmLabel}
        </button>
      </form>
    </dialog>
  );
}
```

`showModal()` gives you inertness, Escape handling and the top layer. The `onClose` handler reports every close to the parent. That includes Escape and the `method="dialog"` form. The parent state then never disagrees with the DOM. The cleanup returns focus to the opener explicitly. Browsers usually restore focus on close already. The explicit call covers the case where React re-rendered the opener in the meantime. `autoFocus` on Cancel puts initial focus on the least destructive action.

A December 2025 commenter recommended running the macOS VoiceOver tutorial and then trying your own app. They listed what you find before you ever touch ARIA. Escape should close the modal or sidebar. Closing should return focus to the button that opened it. A 2025 commenter reviewing a headless modal library raised the same point about returning focus and wiring `aria-haspopup` to the trigger. Radix requires a trigger component for exactly that reason. [HN on testing with VoiceOver](https://news.ycombinator.com/item?id=46204700) · [HN on modal triggers and focus return](https://news.ycombinator.com/item?id=44466578)

jsdom does not implement `showModal()`. The tested copy stubs the method and checks the name, the focus return and the parent state sync. Check true modality in a real browser with Playwright.

### Route changes in a client-side router

A full page load resets focus to the document. A client-side navigation does not. After clicking a link in a sidebar, focus stays on that link, or falls to `<body>` if the link unmounted. A screen reader user hears nothing about the new page.

The handbook's recommendation is to move focus to the new page's main heading after navigation. Do not move it on the first load.

```tsx
import { useEffect, useRef, type ReactNode } from 'react';

export function useFocusHeadingOnNavigate(pathname: string) {
  const headingRef = useRef<HTMLHeadingElement>(null);
  const isFirstRender = useRef(true);

  useEffect(() => {
    if (isFirstRender.current) {
      isFirstRender.current = false;
      return;
    }
    headingRef.current?.focus();
  }, [pathname]);

  return headingRef;
}

export function PageLayout({ pathname, title, children }: { pathname: string; title: string; children: ReactNode }) {
  const headingRef = useFocusHeadingOnNavigate(pathname);
  return (
    <main>
      <h1 ref={headingRef} tabIndex={-1}>
        {title}
      </h1>
      {children}
    </main>
  );
}
```

`tabIndex={-1}` lets script focus the heading without adding it to the Tab order. Pass the pathname from your router's location hook. Do not key on search parameters unless a parameter change really means a new page. Filters and sort order should not move focus. Next.js includes a route announcer by default. The announcer reads `document.title` first, then the `<h1>`, then the pathname. Unique page titles therefore matter. Check what your framework does before adding a second announcement. [Next.js on accessibility](https://nextjs.org/docs/architecture/accessibility)

Two refinements matter in practice. If the user navigated with browser back, restoring scroll and focus to where they were is kinder than jumping to the heading. And if a page renders its heading inside a Suspense boundary, focus after the content commits. Otherwise the ref is still null.

## Accessible forms with Actions

React 19 Actions change the mechanics of form submission. The accessibility requirements do not change. Each field needs a visible label. Each error must be tied to its field in a way assistive technology reads. After a failed submit, the user must find out what failed and where. Input the user typed must not vanish.

That last point is a React 19 trap. When a function passed to `<form action>` succeeds, React resets the form's uncontrolled fields. "Succeeds" means the function did not throw. A validation result counts as success. Without care, every validation error wipes the user's input. The fix is to echo submitted values in the action state and feed them back as `defaultValue`. [react.dev on form](https://react.dev/reference/react-dom/components/form)

```tsx
import { useActionState, useEffect, useRef } from 'react';
import { useFormStatus } from 'react-dom';

export type ReportState =
  | { status: 'idle' }
  | { status: 'invalid'; errors: { summary?: string; site?: string }; values: { summary: string; site: string } }
  | { status: 'sent'; ticket: string };

export type SubmitReport = (prev: ReportState, data: FormData) => Promise<ReportState>;

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" aria-disabled={pending} onClick={(e) => pending && e.preventDefault()}>
      {pending ? 'Sending report…' : 'Send report'}
    </button>
  );
}

export function ReportForm({ submitReport }: { submitReport: SubmitReport }) {
  const [state, formAction] = useActionState(submitReport, { status: 'idle' });
  const summaryRef = useRef<HTMLTextAreaElement>(null);
  const siteRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    if (state.status !== 'invalid') return;
    if (state.errors.summary) summaryRef.current?.focus();
    else if (state.errors.site) siteRef.current?.focus();
  }, [state]);

  const errors = state.status === 'invalid' ? state.errors : {};
  const values = state.status === 'invalid' ? state.values : { summary: '', site: '' };

  return (
    <form action={formAction} noValidate>
      <label htmlFor="summary">What went wrong?</label>
      <textarea
        id="summary"
        name="summary"
        ref={summaryRef}
        defaultValue={values.summary}
        required
        aria-invalid={errors.summary ? true : undefined}
        aria-describedby={errors.summary ? 'summary-error' : undefined}
      />
      {errors.summary && <p id="summary-error">{errors.summary}</p>}

      <label htmlFor="site">Site code</label>
      <input
        id="site"
        name="site"
        ref={siteRef}
        defaultValue={values.site}
        required
        aria-invalid={errors.site ? true : undefined}
        aria-describedby={errors.site ? 'site-error' : 'site-hint'}
      />
      <p id="site-hint">Four letters, for example HAMB.</p>
      {errors.site && <p id="site-error">{errors.site}</p>}

      <SubmitButton />
      <p role="status">{state.status === 'sent' ? `Report sent. Ticket ${state.ticket}.` : ''}</p>
    </form>
  );
}
```

Walk through the choices.

- `aria-invalid` and `aria-describedby` connect each error to its field. A screen reader reads the error when the field gets focus. The test asserts this with `toHaveAccessibleDescription`.
- The effect moves focus to the first invalid field after a failed submit. Focus is the announcement. The user hears the field label, its invalid state and the error text in one go. For long forms, an error summary at the top with links to each field is a good alternative. Focus the summary heading instead.
- `aria-disabled` replaces `disabled` on the pending button. A disabled button drops out of the Tab order and focus is lost if it had it. An `aria-disabled` button keeps focus and still announces its state. The click handler blocks repeat submits.
- `noValidate` turns off native browser validation bubbles. Do that only when you render your own errors as shown. Native validation is acceptable for simple forms. It is inconsistent across browsers and screen readers and hard to style. That is the usual reason teams replace it.
- The server or Server Function still validates. Client-side checks are a convenience. See [Server Functions](10-server-functions.md).

React Aria's form components bundle these patterns. A 2026 commenter building tablet forms of more than 200 questions for nurses said React Aria became invaluable for exactly this reason. [HN on React Aria for long forms](https://news.ycombinator.com/item?id=49175495)

## Live regions for async status

Sighted users see a spinner, a toast or a "Saved" badge. Screen reader users hear nothing unless the text lands in a live region. A live region is an element with `role="status"` (polite), `role="alert"` (assertive) or an explicit `aria-live` attribute. Screen readers announce changes to its text content. [MDN on live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions)

The rule that trips up React code is that the region must exist before its content changes. Screen readers watch for mutations inside regions they already know about. A `<p role="status">` that mounts together with its message is often not announced. In the form above the status paragraph renders from the first render with empty text. Only the text changes.

Further rules of thumb:

- Use `role="status"` for confirmations and progress. Reserve `role="alert"` for errors that need immediate attention. Alerts interrupt whatever the user is hearing.
- Keep one status region per area, not one per toast. Many regions updating at once produce overlapping speech.
- Announce outcomes, not every intermediate state. "Saving" followed by "Saved" is useful. A percentage on every progress tick is noise.
- A January 2025 debate about htmx applies equally to React. Libraries that swap content cannot decide what should be announced. The developer marks the regions and writes the text. [HN on live regions being your job](https://news.ycombinator.com/item?id=42625070)

When an Action result also moves focus, skip the live region for that result. Focus changes are announced already. Two announcements for one event compete.

## Headless libraries

Some widgets have no native element with the behavior designers want. Comboboxes, menus with submenus, tabs with arrow key navigation, tree views and date pickers fall in that group. Building them correctly takes weeks per widget. A January 2026 commenter put it well. Screen reader announcements, focus management and form validation are the hard parts. React Aria made a WCAG 2.1 project much easier for them. Adobe's own write-up of its combobox tests four screen readers across four browsers. [HN on React Aria and WCAG](https://news.ycombinator.com/item?id=46691400)

The main options are React Aria Components, Base UI, Radix Primitives and Ariakit. [Styling](15-styling.md) compares them on API and ecosystem. On accessibility they share the essentials. Use the one your design system already depends on. When a requirement is a hard audit, React Aria's strict reading of the ARIA practices is an asset.

Three cautions apply to any library.

1. **"Accessible" on a landing page is a claim, not a result.** A 2024 commenter ran automated checks on two popular kits that advertised accessibility and found contrast and ARIA issues on their own sites. Your theme can break contrast that the library got right. [HN on accessibility claims](https://news.ycombinator.com/item?id=39030191)
2. **Wrappers can undo the library's work.** A custom `asChild` render that swaps a `button` for a `div` removes keyboard support. Review wrapper code as carefully as hand-built widgets.
3. **Focus traps need to cover the whole overlay.** A 2025 review of a shadcn-style kit without React noted that its dialog let Tab escape to the page behind. Libraries that use native `<dialog>` avoid this by construction. [HN on a missing focus trap](https://news.ycombinator.com/item?id=43974789)

## Testing accessibility

Accessibility testing has three layers. Each one catches different bugs.

**Role queries in component tests.** React Testing Library's `getByRole` finds elements the way assistive technology does. It uses the role and the accessible name. If your test cannot find `getByRole('button', { name: 'Delete job' })`, neither can a screen reader. The library documents `getByRole` as the preferred query for that reason. jest-dom's `toHaveAccessibleDescription` and `toHaveAccessibleName` check the wiring of labels and errors. [Testing Library on query priority](https://testing-library.com/docs/queries/about/)

```tsx
render(
  <>
    <div className="btn" onClick={() => {}}>Delete job</div>
    <button type="button">Archive job</button>
  </>,
);
expect(screen.queryByRole('button', { name: 'Delete job' })).toBeNull();
expect(screen.getByRole('button', { name: 'Archive job' })).toBeInTheDocument();
```

**Automated rule engines.** axe-core runs a set of WCAG rules against the DOM. It works inside Vitest with jsdom for structural rules. It runs in Playwright through `@axe-core/playwright` for rules that need layout, such as color contrast. A January 2025 thread on Slack's automated accessibility testing included a comment from an axe maintainer. Slack hooked axe into its existing end-to-end tests instead of writing separate accessibility tests. That is the cheapest way to get coverage. [HN on Slack and axe in Playwright](https://news.ycombinator.com/item?id=42631205) · [axe-core](https://github.com/dequelabs/axe-core)

```tsx
import axe from 'axe-core';

async function axeViolations(container: Element) {
  const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
  return results.violations.map((v) => v.id);
}
```

Contrast is disabled in jsdom because jsdom does not compute layout or colors. Run contrast checks in a real browser.

**Manual and assistive technology checks.** Rule engines check markup, not behavior. A December 2025 commenter said they did not care whether their app appeared to have the right ARIA attributes. They wanted to know if features worked for screen reader users. They pointed at Guidepup. Guidepup drives VoiceOver and NVDA from test code. Another commenter in the same thread asked why teams that would never ship a visual flow without trying it do not try their app with a screen reader. A 2025 commenter added that each combination of screen reader, operating system and browser behaves differently. [HN on testing beyond rule engines](https://news.ycombinator.com/item?id=46203241) · [HN on trying it yourself](https://news.ycombinator.com/item?id=46204904) · [HN on screen reader combinations](https://news.ycombinator.com/item?id=45726180) · [Guidepup](https://www.guidepup.dev/)

The handbook's recommendation for a release gate: role queries in component tests for every interactive component. axe in the end-to-end suite on every key page. A keyboard-only pass and a screen reader pass on each new widget type before it enters the design system. A quarterly screen reader pass of the top tasks with NVDA on Windows and VoiceOver on macOS and iOS.

## Worked review: the parts search combobox

A field service app needs a search box for spare parts. The first version came from a quick prototype.

```tsx
export function BrokenCombobox({ options, onSelect }: { options: readonly string[]; onSelect: (v: string) => void }) {
  const [query, setQuery] = useState('');
  const [open, setOpen] = useState(false);
  const matches = options.filter((o) => o.toLowerCase().includes(query.toLowerCase()));
  return (
    <div className="combo">
      <input placeholder="Search parts" value={query} onChange={(e) => { setQuery(e.target.value); setOpen(true); }} />
      {open && (
        <div className="dropdown">
          {matches.map((o) => (
            <div key={o} className="item" onClick={() => { setQuery(o); setOpen(false); onSelect(o); }}>
              {o}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

### What axe says

Nothing. The tested copy runs axe-core against this component and gets zero violations. The placeholder counts as an accessible name. Plain `div` elements break no rule. This is the clearest demonstration of why rule engines are not enough.

### What the review finds

1. **No label.** A placeholder disappears when the user types and is often low contrast. Voice control users cannot say "click search parts" reliably.
2. **No combobox semantics.** The input has no `role="combobox"`. A screen reader announces a plain text field and nothing about suggestions.
3. **No relationship to the list.** No `aria-controls` and no `aria-expanded`. The user cannot tell that a list appeared.
4. **Options are not options.** The items are `div` elements with click handlers. They have no `role="option"` and are not reachable by keyboard at all.
5. **No keyboard model.** Arrow keys do nothing. Enter does nothing. Escape does nothing.
6. **No feedback.** When typing filters the list, nothing announces how many matches remain.
7. **Blur closes nothing.** The list stays open when focus leaves. It covers content below.

### The fix

The WAI-ARIA Authoring Practices combobox pattern describes the expected behavior. Focus stays in the input. The highlighted option is communicated through `aria-activedescendant`. [WAI-ARIA APG combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)

```tsx
import { useId, useState, type KeyboardEvent } from 'react';

type ComboboxProps = { label: string; options: readonly string[]; onSelect: (value: string) => void };

export function Combobox({ label, options, onSelect }: ComboboxProps) {
  const id = useId();
  const inputId = `${id}-input`;
  const listboxId = `${id}-listbox`;
  const [query, setQuery] = useState('');
  const [open, setOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(-1);

  const matches = options.filter((option) => option.toLowerCase().includes(query.trim().toLowerCase()));
  const optionId = (index: number) => `${id}-option-${index}`;
  const expanded = open && matches.length > 0;

  function choose(index: number) {
    const value = matches[index];
    if (value === undefined) return;
    setQuery(value);
    setOpen(false);
    setActiveIndex(-1);
    onSelect(value);
  }

  function onKeyDown(event: KeyboardEvent<HTMLInputElement>) {
    switch (event.key) {
      case 'ArrowDown':
        event.preventDefault();
        setOpen(true);
        setActiveIndex((index) => (matches.length === 0 ? -1 : (index + 1) % matches.length));
        break;
      case 'ArrowUp':
        event.preventDefault();
        setOpen(true);
        setActiveIndex((index) => (matches.length === 0 ? -1 : (index - 1 + matches.length) % matches.length));
        break;
      case 'Enter':
        if (expanded && activeIndex >= 0) {
          event.preventDefault();
          choose(activeIndex);
        }
        break;
      case 'Escape':
        if (expanded) {
          setOpen(false);
          setActiveIndex(-1);
        } else {
          setQuery('');
        }
        break;
    }
  }

  return (
    <div>
      <label htmlFor={inputId}>{label}</label>
      <input
        id={inputId}
        type="text"
        role="combobox"
        aria-autocomplete="list"
        aria-expanded={expanded}
        aria-controls={listboxId}
        aria-activedescendant={expanded && activeIndex >= 0 ? optionId(activeIndex) : undefined}
        autoComplete="off"
        value={query}
        onChange={(event) => {
          setQuery(event.target.value);
          setOpen(true);
          setActiveIndex(-1);
        }}
        onKeyDown={onKeyDown}
        onBlur={() => setOpen(false)}
      />
      <ul id={listboxId} role="listbox" aria-label={label} hidden={!expanded}>
        {matches.map((option, index) => (
          <li
            key={option}
            id={optionId(index)}
            role="option"
            aria-selected={index === activeIndex}
            onMouseDown={(event) => event.preventDefault()}
            onClick={() => choose(index)}
          >
            {option}
          </li>
        ))}
      </ul>
      <p role="status" className="visually-hidden">
        {open && query ? `${matches.length} ${matches.length === 1 ? 'result' : 'results'}` : ''}
      </p>
    </div>
  );
}
```

Each finding maps to a change. The label is a real `<label>`. The input carries `role="combobox"`, `aria-expanded`, `aria-controls` and `aria-autocomplete`. The list is a `listbox` of `option` elements. Arrow keys move a highlight that `aria-activedescendant` exposes. Enter selects. Escape closes, then clears on a second press. A status region announces the match count. The `onMouseDown` handler prevents the input's blur from closing the list before a click lands. The listbox stays in the DOM and is hidden with `hidden`. That keeps `aria-controls` pointing at a real element.

The test drives the fixed version only through roles and the keyboard:

```tsx
const input = screen.getByRole('combobox', { name: 'Part' });
await user.type(input, 'filter');
expect(input).toHaveAttribute('aria-expanded', 'true');
expect(screen.getAllByRole('option')).toHaveLength(2);
expect(screen.getByRole('status')).toHaveTextContent('2 results');

await user.keyboard('{ArrowDown}{ArrowDown}');
const active = screen.getByRole('option', { selected: true });
expect(input).toHaveAttribute('aria-activedescendant', active.id);

await user.keyboard('{Enter}');
expect(onSelect).toHaveBeenCalledWith('Oil filter');
expect(input).toHaveFocus();
```

### What the fix still lacks

Be honest in review about what remains. Matching is a plain substring search. It does not highlight the matched text. Long lists need virtualization. Virtualization complicates `aria-activedescendant`. The active option must stay rendered. Async suggestions need a loading message in the status region and protection against stale responses. Mobile screen readers handle `aria-activedescendant` less consistently than desktop ones. The component has been checked with jsdom and axe, not with VoiceOver on iOS.

That last item is the real conclusion of the review. If the app needs more than this simple case, replace the hand-built component with React Aria's `ComboBox` or the equivalent in your headless library. The hand-built version is a teaching tool and a fallback, not the goal. [React Aria ComboBox](https://react-aria.adobe.com/ComboBox)

## Failure walkthrough: the audit finds the page behind the modal

**Report.** An external audit flags that screen reader users can browse the page behind an open "Reschedule visit" modal. Their virtual cursor reaches the nav and footer links while the modal is open.

**Reproduce.** Open the modal with NVDA running in Firefox. Use the browse mode arrow keys. The reading order runs past the modal's last button into the page footer. Keyboard Tab is trapped correctly. That is why manual keyboard testing missed it.

**Find the cause.** The modal comes from a component library that renders into a portal and sets `aria-hidden="true"` on the app root. A recent layout change moved the toast container outside the app root. The library does not know about it. The footer moved too.

**Fix options.**
1. Move every top-level container back under the root that the library hides. This is fragile. The next layout change breaks it again.
2. Upgrade the library if a newer version uses `inert` or native `<dialog>`.
3. Replace the modal implementation with one built on `showModal()`, like `ConfirmDialog` above. The browser makes everything outside the top layer inert.

**Prevent recurrence.** Add a Playwright test that opens each modal and takes an accessibility snapshot of the page with `toMatchAriaSnapshot`. The snapshot should contain the dialog and nothing behind it. Run the new test against the broken build first. A regression test that never failed proves nothing.

## Decision tests

1. **Is there a native element for this behavior?** Use it. Then test it with at least one screen reader.
2. **Is the widget a combobox, menu, tree, grid or date picker?** Use a headless library. Hand-build only with the APG pattern open and a screen reader test planned.
3. **Does the change move the user's context without a page load?** Decide where focus goes. Write it down in the component.
4. **Does the UI change without moving focus?** Put the outcome text in a live region that already exists.
5. **Does a form Action return validation errors?** Echo the values. Link each error with `aria-describedby`. Move focus to the first error or to a summary.
6. **Did axe pass?** Good. Now run the keyboard and screen reader checks. Axe passing is necessary, not sufficient.

## Review checklist

- Every clickable element is a `button` or an `a href`. No `onClick` on `div` or `span` without a role, a tab stop and key handling.
- Every input has a visible `<label>`. Placeholders are hints only.
- Modals use `showModal()` or a library that makes the background inert. Escape closes them. Focus returns to the opener.
- Client-side navigation moves focus to the new page heading, or the framework's route announcer is confirmed to work.
- Form errors are linked with `aria-describedby` and flagged with `aria-invalid`. Failed submits move focus. Typed values survive the React 19 form reset.
- Pending buttons use `aria-disabled` so focus is not lost.
- Async outcomes are announced through one persistent `role="status"` region per area.
- Component tests query by role and accessible name. axe runs in end-to-end tests on key pages. A screen reader pass happens before any new widget type ships.
- No `role="application"`. No ARIA on elements that already have the right native semantics.
