# Security: XSS, server surfaces, secrets and incident response

[Back to the guide](index.md)

## Scope and threat model

React apps face two different threat models. A client-only SPA mostly worries about cross-site scripting (XSS), leaked secrets in the bundle and a compromised dependency. An app that uses Server Components, Server Functions or SSR also runs an internet-facing server. That server parses requests from anonymous clients. It holds database credentials and API keys. The second model has far higher stakes. December 2025 proved it.

This chapter covers both. It starts with what JSX protects you from and what it does not. It then covers sanitization, Content Security Policy (CSP) and Trusted Types. React 19.3 now supports Trusted Types. It moves on to the server side: Server Function exposure, the critical RSC remote code execution flaw CVE-2025-55182 and its follow-ups, the Next.js middleware bypass, secrets in client bundles and CSRF. It ends with an incident-response walkthrough you can rehearse.

Supply-chain attacks through npm packages have their own chapter: [Dependencies and supply chain](22-dependencies-and-supply-chain.md). The secure design of individual Server Functions is in [Server Functions](10-server-functions.md). The data access layer that keeps private fields out of the RSC payload is in [Server Components](09-server-components.md). The handbook is an independent synthesis. It is not official React material.

## What JSX escapes and what it does not

JSX escapes text. A string rendered as a child becomes a text node. A string in an attribute is set as an attribute value. Neither is parsed as HTML. That default removes the most common XSS bug of server templates and jQuery code. A February 2026 commenter summed up the common view: in React, the door to XSS is `dangerouslySetInnerHTML`, and teams rarely open it. [HN on React's XSS door](https://news.ycombinator.com/item?id=46902365)

That view is mostly right. It is not complete. The handbook checked each case below against React 19.3 in jsdom.

| Sink | What React does | What you must do |
|---|---|---|
| Text children and attribute values | Escaped | Nothing |
| `dangerouslySetInnerHTML` | Inserts the string as HTML. Accepts `TrustedHTML` in 19.3 | Sanitize first. Enforce Trusted Types where you can |
| `href`, `src`, `action`, `formAction` with `javascript:` | React 19 replaces the URL with one that throws "React has blocked a javascript: URL" | Still validate. A blocked link is a broken link |
| `href` with `data:` or other schemes | Passed through unchanged | Allowlist schemes |
| `{...props}` spread from untrusted JSON | Every key is applied. A `dangerouslySetInnerHTML` key injects HTML | Never spread untrusted objects onto DOM elements |
| `window.location`, `window.open`, `element.innerHTML` in effects or refs | Outside React entirely | Same validation as any DOM code |
| Third-party components | Some render Markdown, tooltips or SVG through `innerHTML` | Check the library's escaping and its options |
| JSON inlined into a `<script>` tag during SSR | Your code, not React's | Use the framework's serializer or escape `<` |

The `javascript:` blocking is a React 19 change. The [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide) lists it as "Error for javascript URLs in src and href". A 2025 commenter noticed the resulting `javascript:throw new Error(...)` links on a live site. That is the safety net working. It also means the site rendered user data into links without validation. [HN on blocked javascript URLs](https://news.ycombinator.com/item?id=44186488)

## Worked example: links, rich text and props from a CMS

A product team renders user profiles and help articles. Profiles include a "website" field. Articles come from a headless CMS as HTML. Some CMS blocks also carry link attributes as JSON. The goal is to render all of it without giving attackers a script sink.

### Validate URLs with an allowlist

```ts
const SAFE_PROTOCOLS = new Set(['http:', 'https:', 'mailto:', 'tel:']);
const PLACEHOLDER_ORIGIN = 'https://placeholder.invalid';

export function safeHref(input: string | null | undefined): string | undefined {
  if (!input) return undefined;
  let url: URL;
  try {
    // The URL parser strips tabs and newlines and lowercases the scheme, like the browser does.
    url = new URL(input, PLACEHOLDER_ORIGIN);
  } catch {
    return undefined;
  }
  if (!SAFE_PROTOCOLS.has(url.protocol)) return undefined;
  if (url.origin === PLACEHOLDER_ORIGIN) return url.pathname + url.search + url.hash; // relative link
  return url.href;
}

export function UserLink({ href, children }: { href: string; children: ReactNode }) {
  const safe = safeHref(href);
  if (!safe) return <span>{children}</span>; // render text, not a dead or dangerous link
  const external = isExternal(safe, APP_ORIGIN);
  return (
    <a href={safe} {...(external ? { target: '_blank', rel: 'noopener noreferrer nofollow' } : {})}>
      {children}
    </a>
  );
}
```

Parse with `URL` instead of a regular expression. Attackers use mixed case, leading spaces and embedded tabs such as `java\tscript:`. The browser's URL parser normalizes all of those. Your check sees the same scheme the browser will act on. The tests cover these cases.

```ts
test.each([
  ['javascript:alert(1)', undefined],
  ['  JaVaScRiPt:alert(1)', undefined],
  ['java\tscript:alert(1)', undefined],
  ['data:text/html,<script>alert(1)</script>', undefined],
  ['/settings?tab=billing', '/settings?tab=billing'],
  ['mailto:help@example.com', 'mailto:help@example.com'],
])('safeHref(%j) -> %j', (input, expected) => {
  expect(safeHref(input)).toBe(expected);
});
```

### Never spread untrusted objects

CMS payloads often look like props. Spreading them is tempting.

```tsx
// Vulnerable: every key in block.link reaches the DOM, including dangerouslySetInnerHTML.
<a {...block.link}>{block.label}</a>
```

Pick the keys you support and validate each one.

```ts
export type SafeAnchorProps = Pick<AnchorHTMLAttributes<HTMLAnchorElement>, 'href' | 'title' | 'className'>;

export function pickAnchorProps(input: unknown): SafeAnchorProps {
  if (typeof input !== 'object' || input === null) return {};
  const raw = input as Record<string, unknown>;
  const out: SafeAnchorProps = {};
  if (typeof raw.href === 'string') out.href = safeHref(raw.href);
  if (typeof raw.title === 'string') out.title = raw.title.slice(0, 200);
  if (typeof raw.className === 'string' && /^[\w\- ]{0,100}$/.test(raw.className)) out.className = raw.className;
  return out;
}
```

The same rule applies to `style` objects, `on*` handlers and `ref` from untrusted sources. TypeScript does not help here. JSON parsed at runtime has whatever keys the sender chose.

### Sanitize HTML once and make the type prove it

Rich text needs HTML. Use a maintained sanitizer such as [DOMPurify](https://github.com/cure53/DOMPurify) with an explicit allowlist. Then make the type system remember that a string was sanitized.

```ts
import DOMPurify from 'dompurify';

declare const safeHtmlBrand: unique symbol;
export type SafeHtml = string & { readonly [safeHtmlBrand]: true };

const CONFIG = {
  ALLOWED_TAGS: ['p', 'br', 'strong', 'em', 'ul', 'ol', 'li', 'a', 'code', 'pre', 'blockquote', 'h2', 'h3'],
  ALLOWED_ATTR: ['href', 'title'],
  ALLOW_DATA_ATTR: false,
};

export function sanitizeHtml(dirty: string): SafeHtml {
  return DOMPurify.sanitize(dirty, CONFIG) as SafeHtml;
}

// The prop type refuses plain strings. Callers must go through sanitizeHtml first.
export function RichText({ html }: { html: SafeHtml }) {
  return <div className="rich-text" dangerouslySetInnerHTML={{ __html: toTrustedHtml(html) }} />;
}
```

Sanitize as close to rendering as practical. Sanitizing at write time is useful too. Stored data still outlives sanitizer upgrades. Re-sanitize on read. Keep the allowlist small. Every extra tag and attribute widens the parser surface.

Browsers now ship a native option. In February 2026 HN discussed Firefox 148 adding [`Element.setHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/setHTML). The method sanitizes during insertion. Commenters raised two cautions. The default configuration removes script vectors but still allows markup such as headings and possibly styles. That can let an attacker deface a page. Another commenter pointed to inline SVG and its different parsing rules as a rich source of sanitizer escapes. React's `dangerouslySetInnerHTML` does not use `setHTML`. Treat the native API as a promising layer and keep a library sanitizer for now. [HN on setHTML still allowing markup](https://news.ycombinator.com/item?id=47137505) · [HN on SVG parsing escapes](https://news.ycombinator.com/item?id=47137886)

## CSP and Trusted Types

A Content Security Policy limits what a successful injection can do. For React apps the most useful directive is a strict `script-src` with a per-request nonce or hashes. Inline scripts without the nonce do not run. Frameworks must cooperate because they inline bootstrap scripts and RSC payloads. The [Next.js CSP guide](https://nextjs.org/docs/app/guides/content-security-policy) shows how to generate a nonce in the proxy and pass it to rendering. Note one cost from that guide. Nonce-based CSP forces dynamic rendering. Dynamic rendering disables static optimization for those pages. The [MDN CSP guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) explains the directives.

Trusted Types goes one step further. With `Content-Security-Policy: require-trusted-types-for 'script'`, the browser rejects plain strings at DOM injection sinks such as `innerHTML`. Code must pass `TrustedHTML` objects created by a named policy. Before 19.3, React converted such values to strings before handing them to the DOM. The browser then rejected them. [React 19.3](https://react.dev/blog/2026/09/09/react-19-3) passes Trusted Types values through unchanged. `dangerouslySetInnerHTML={{ __html: trustedValue }}` now works under enforcement. The [MDN Trusted Types reference](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) covers the browser side.

```ts
type TrustedTypePolicyLike = { createHTML(input: string): TrustedHTML };
type TrustedTypesLike = {
  createPolicy(name: string, rules: { createHTML(input: string): string }): TrustedTypePolicyLike;
};

let policy: TrustedTypePolicyLike | null | undefined;

export function toTrustedHtml(html: SafeHtml): SafeHtml | TrustedHTML {
  if (policy === undefined) {
    const tt = (globalThis as { trustedTypes?: TrustedTypesLike }).trustedTypes;
    // The policy only wraps strings that already went through sanitizeHtml.
    policy = tt ? tt.createPolicy('app-html', { createHTML: (s) => s }) : null;
  }
  return policy ? policy.createHTML(html) : html;
}
```

Roll out in this order. First ship `Content-Security-Policy-Report-Only` with `require-trusted-types-for 'script'` and a report endpoint. Collect violations for a release cycle. Most come from third-party scripts and libraries that write `innerHTML`. Fix or wrap them. Add `trusted-types app-html` to restrict which policy names may exist. Then enforce. Browser support for Trusted Types has varied across engines. Check current support before you count on enforcement for every user. Treat it as defense in depth on top of sanitization.

## Server surfaces in an RSC app

An app that supports Server Components exposes more than its pages. It exposes endpoints that accept RSC protocol payloads for Server Function calls. It exposes endpoints that serve RSC payloads for navigation. It may expose route handlers, image optimizers and framework internals. Each one parses input from anyone on the internet.

Three rules follow.

1. Every Server Function is a public POST endpoint. Authenticate and authorize inside it. [Server Functions](10-server-functions.md) has the full checklist.
2. Everything a Server Component passes to a Client Component is published in the page. Pass DTOs. [Server Components](09-server-components.md) has the pattern.
3. The framework's request parser is part of your attack surface even if you wrote no endpoint. That rule is the lesson of December 2025.

## The December 2025 RSC vulnerabilities

### CVE-2025-55182: unauthenticated remote code execution

On November 29, 2025, a researcher reported a flaw through Meta's bug bounty. React published fixes and disclosed CVE-2025-55182 on December 3, 2025. The CVSS score was 10.0. The [React advisory](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components) explains that a crafted HTTP request to any Server Function endpoint could achieve remote code execution when React deserialized it. Apps were vulnerable if they supported Server Components, even with no Server Function of their own.

The vulnerable packages were `react-server-dom-webpack`, `react-server-dom-parcel` and `react-server-dom-turbopack` at 19.0, 19.1.0, 19.1.1 and 19.2.0. The first fixes were 19.0.1, 19.1.2 and 19.2.1. The advisory listed `next`, `react-router`, `waku`, `@parcel/rsc`, `@vitejs/plugin-rsc` and `rwsdk` as affected frameworks and bundlers. Next.js tracked its downstream impact as CVE-2025-66478. The [Next.js advisory](https://nextjs.org/blog/CVE-2025-66478) said App Router apps on 15.x, 16.x and 14.3 canaries were affected. Next.js 13.x, 14.x stable, the Pages Router and the Edge Runtime were not affected by the RCE. Apps without a server were never affected.

HN readers reverse-engineered the cause from the patch within hours. A December 2025 commenter noted that the fix added `hasOwnProperty` checks and suspected prototype chain abuse. Another quoted the vulnerable lookup: the deserializer resolved a module export by a client-supplied name without checking it was an own property. A React team member later described the class of bugs. The (de)serializer had gaps that came from JavaScript's dynamism. Attackers could reach shared prototypes, call `toString` on functions, override a Promise's `then` and construct functions from strings. [HN on the hasOwnProperty patch](https://news.ycombinator.com/item?id=46136637) · [HN on the export lookup](https://news.ycombinator.com/item?id=46138157) · [HN on deserializer gaps](https://news.ycombinator.com/item?id=46242233)

Exploitation was fast. The researcher's [React2Shell site](https://react2shell.com/) reported a real public proof of concept circulating about 30 hours after disclosure. It also warned that many early "PoCs" were fake. They required the app to expose dangerous functions on purpose. Fake PoCs can create false negatives when teams test their own exposure. A December 2025 commenter running Next.js 15.0.3 reported a compromise on December 4. The hosting provider flagged DDoS traffic from the server. The commenter found five malware families, including a remote access tool, a credential scanner and a cryptominer. In January 2026 a junior developer reported a small-company VPS mining cryptocurrency through the same unpatched flaw. Watchdog processes kept recreating the miner after deletion. [HN on a compromise within a day](https://news.ycombinator.com/item?id=46178294) · [HN on a miner with watchdogs](https://news.ycombinator.com/item?id=46634639)

Hosting providers and CDNs deployed mitigations. A December 2025 commenter quoted Vercel and Cloudflare announcements about blocking malicious request patterns. A March 2026 commenter credited large WAF vendors with shipping rules within 24 hours. The React advisory still said not to depend on those mitigations. The WAF push had its own cost. A December 2025 commenter quoted Cloudflare's postmortem for its December 5 outage. The outage came from body-parsing changes made while mitigating the React vulnerability. Emergency mitigations are changes too. They need the same staged rollout as any other change. [HN on platform mitigations](https://news.ycombinator.com/item?id=46137768) · [HN on WAF response time](https://news.ycombinator.com/item?id=47303808) · [HN on the related outage](https://news.ycombinator.com/item?id=46166469)

Some platforms forced the issue. A December 2025 commenter responsible for the decision at Railway explained why the platform blocked deploys of vulnerable versions. Many of its users would never read the email. Railway's own frontend was blocked too. Old lockfile entries referenced vulnerable versions that live code did not use. [HN on blocked deploys](https://news.ycombinator.com/item?id=46316921)

### The December 11 follow-ups

Researchers who probed the patch found more. On December 11, 2025, React disclosed two more issues in the [follow-up advisory](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components). CVE-2025-55184 was a denial of service. A crafted request caused an infinite loop in deserialization. CVE-2025-55183 was source code exposure. A vulnerable Server Function that stringified an argument into its output could be tricked into returning Server Function source code. A missed DoS case was patched the same day as CVE-2025-67779. On January 26, 2026, more DoS cases were disclosed as CVE-2026-23864. The DoS issues scored 7.5. The source exposure scored 5.3. None allowed code execution.

The practical effect was confusing. The advisory states that the earlier patched versions were incomplete. Teams that upgraded on December 3 had to upgrade again. The safe React lines became 19.0.4, 19.1.5 and 19.2.4. React 19.3 includes the fixes. A December 2025 commenter asked whether another update was needed because `npm audit` showed nothing. The answer in the thread was yes. Audit databases lag advisories. [HN on audit lag](https://news.ycombinator.com/item?id=46237343)

Was the design to blame? HN split. A December 2025 commenter said RSC always felt uncomfortable because it needs a deep, opaque serialization RPC mechanism. That mechanism turned out to be a risky spot. A React team member replied that none of the flaws involved server code leaking into client bundles. They were parser bugs, similar to parsers fooled by properties named `constructor`. The protocol is close to feature-complete, and each (de)serializer is roughly five thousand lines. Our synthesis: both are right. The boundary model did not cause these bugs. Choosing RSC still means running a complex parser on every request. Budget for patching it like an internet-facing parser. [HN on opaque serialization](https://news.ycombinator.com/item?id=46237795)

## The Next.js middleware bypass, CVE-2025-29927

In March 2025 Next.js disclosed a critical authorization bypass, scored 9.1. Next.js used an internal `x-middleware-subrequest` header to prevent middleware from running recursively. The server trusted that header on external requests. An attacker who added it skipped middleware entirely. Apps that enforced authorization only in middleware exposed protected routes. The [GitHub advisory](https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw) lists fixes in 15.2.3, 14.2.25, 13.5.9 and 12.3.5. The workaround was to strip the header at the edge. A March 2025 commenter showed how trivial the exploit was: one request header. [HN on the header](https://news.ycombinator.com/item?id=43449569)

Vercel's [postmortem](https://vercel.com/blog/postmortem-on-next-js-middleware-bypass) gives the timeline. The report arrived on February 27, 2025. Triage was delayed because the first report named only old versions. The engineering team confirmed impact on March 14. Patches shipped on March 17 and 18. Vercel-hosted apps were not affected because routing runs in a separate system there. Self-hosted `next start` and standalone builds were. HN commenters criticized the two weeks before triage. [HN on triage delay](https://news.ycombinator.com/item?id=43449853)

The more durable lesson is architectural. A March 2025 commenter argued that the bug bypassed middleware, not auth. Middleware should only redirect visitors without a session. Another commenter pointed out that real authorization is relative. Queries should return only objects related to the current user. A bypass of a coarse gate then exposes nothing. A third commenter named the root cause: in-band signaling, where an internal control message travels in the same channel as user input. A fourth noted an earlier fix for a similar `x-middleware-rewrite` header that had allowed server-side request forgery. [HN on middleware's role](https://news.ycombinator.com/item?id=43450052) · [HN on relative authorization](https://news.ycombinator.com/item?id=43453553) · [HN on in-band signaling](https://news.ycombinator.com/item?id=43453518) · [HN on the earlier rewrite header](https://news.ycombinator.com/item?id=43449986)

Next.js 16 renamed middleware to proxy. The [proxy docs](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) now warn that matcher changes can silently remove coverage of Server Function calls. They tell you to check authentication inside each Server Function. Apply the same rule in every framework. Use the edge layer for cheap redirects and header hygiene. Do authorization next to the data. At the reverse proxy, drop request headers that only your framework should set.

An April 2026 commenter put the three incidents side by side: React2Shell, the middleware bypass and an April 2026 platform security incident, all within twelve months. The commenter questioned how much trust the web ecosystem concentrates in a few vendors. Whatever your view, plan for framework and platform advisories as a regular event. [HN on concentrated trust](https://news.ycombinator.com/item?id=47829411)

## Secrets in client bundles

Bundlers replace environment variables with literal values at build time. That replacement is how secrets end up in public JavaScript.

- Next.js inlines variables prefixed with `NEXT_PUBLIC_` into the client bundle at `next build`. Other variables are available only on the server. See the [Next.js environment variables guide](https://nextjs.org/docs/app/guides/environment-variables).
- Vite exposes variables prefixed with `VITE_` through `import.meta.env`. The [Vite env guide](https://vite.dev/guide/env-and-mode) warns against putting secrets behind that prefix.
- Some frameworks also serialize configuration objects into the page. An April 2026 commenter reported seeing API secrets in HTML source. In that commenter's account, Next.js renders shared config into a JSON blob in the page. People put server secrets in that config without realizing it reaches the browser. [HN on config blobs](https://news.ycombinator.com/item?id=47854145)

A prefix is a publication decision. Anything with `NEXT_PUBLIC_` or `VITE_` is public, even if the name sounds private. Publishable keys such as a Stripe publishable key or an analytics ID belong there. Secret keys never do.

Add a CI step that scans client output after every build. It should look for the actual values of server-only variables and for secret-shaped strings.

```ts
const PATTERNS: Array<[string, RegExp]> = [
  ['private key', /-----BEGIN (?:RSA |EC )?PRIVATE KEY-----/],
  ['AWS access key id', /\bAKIA[0-9A-Z]{16}\b/],
  ['Stripe secret key', /\bsk_live_[0-9a-zA-Z]{16,}\b/],
  ['GitHub token', /\bgh[pousr]_[A-Za-z0-9]{30,}\b/],
  ['connection string', /\b(?:postgres(?:ql)?|mongodb(?:\+srv)?|mysql|redis):\/\/[^\s"'`:]+:[^\s"'`@]+@/],
];

export function scanClientOutput(
  files: Array<{ name: string; text: string }>,
  serverSecrets: Record<string, string | undefined>,
): Finding[] {
  const findings: Finding[] = [];
  const knownValues = Object.entries(serverSecrets).filter(
    (entry): entry is [string, string] => typeof entry[1] === 'string' && entry[1].length >= 8,
  );
  for (const { name, text } of files) {
    for (const [envName, value] of knownValues) {
      const at = text.indexOf(value);
      if (at !== -1) findings.push({ file: name, kind: `value of ${envName}`, excerpt: mask(text, at, value.length) });
    }
    for (const [kind, re] of PATTERNS) {
      const m = re.exec(text);
      if (m) findings.push({ file: name, kind, excerpt: mask(text, m.index, m[0].length) });
    }
  }
  return findings;
}
```

Run it over the client chunks and over prerendered HTML. Prerendered HTML contains RSC payloads. Pass in the server-only variables from the CI environment. Never print a full match in logs. The `mask` helper in the tested copy prints four characters and a length. Also decide whether to publish source maps. They make the scan's findings easier to exploit and the app easier to read. [Build and delivery](23-build-and-delivery.md) covers environment handling in deploy pipelines.

## CSRF and Server Actions

Cross-site request forgery tricks a logged-in browser into sending a state-changing request. React itself does not handle CSRF. Frameworks do.

Next.js documents three layers in its [data security guide](https://nextjs.org/docs/app/guides/data-security). Server Actions accept only POST. Modern browsers default cookies to `SameSite=Lax`. That default stops most cross-site POSTs from carrying cookies. Next.js also compares the `Origin` header with `Host` or `X-Forwarded-Host` and rejects mismatches. Apps behind proxies with different hostnames list trusted origins in `serverActions.allowedOrigins`. Next.js does not use CSRF tokens for Server Actions. Route handlers you write yourself get none of this. They need traditional CSRF protection.

For any framework, check four things.

1. State changes never happen on GET. Logout links that use GET are a classic mistake.
2. Session cookies are `HttpOnly`, `Secure` and `SameSite=Lax` or `Strict`.
3. The framework checks `Origin` for its RPC endpoints, or you add the check in the server entry.
4. Your reverse proxy sets `X-Forwarded-Host` correctly and strips client-supplied copies. An origin check that trusts a forged forwarding header does nothing.

XSS defeats all of these. Script running in your origin sends same-origin requests with valid cookies. That is why the 2023 Next.js security post says HTML sanitization is crucial for Server Actions.

## Taint APIs: status in late 2026

`experimental_taintObjectReference` and `experimental_taintUniqueValue` mark objects or values that must never be passed to Client Components. As of React 19.3 they remain experimental. The [react.dev taint reference](https://react.dev/reference/react/experimental_taintUniqueValue) shows them only in the experimental channel. They do not catch derived values such as a substring of a tainted token. Do not plan around them. Use DTOs and the boundary tests from [Server Components](09-server-components.md). Add taint later as a tripwire if it becomes stable.

## Incident-response walkthrough: an RSC advisory lands

This walkthrough replays December 2025 as an exercise. Your team runs two Next.js apps on containers and one internal tool on React Router with RSC. A critical advisory lands at 09:00 your time. [Tabletop exercises](29-tabletop-exercises.md) has more scenarios in this format.

### Hour 0 to 1: confirm exposure

Do not start from your direct dependencies. Next.js vendors its own copy of the RSC server runtime. The version that matters is the `next` version. Other frameworks depend on `react-server-dom-*` packages, sometimes nested. Read the lockfile. It lists every installed copy with its path.

```ts
const RSC_PACKAGES = new Set(['react-server-dom-webpack', 'react-server-dom-parcel', 'react-server-dom-turbopack']);
const RSC_FIXED: Record<string, number> = { '19.0': 4, '19.1': 5, '19.2': 4 };
const NEXT_FIXED: Record<string, number> = {
  '15.0': 8, '15.1': 12, '15.2': 9, '15.3': 9, '15.4': 11, '15.5': 10, '16.0': 11, '16.1': 5,
};

export function checkVersion(name: string, version: string): Verdict['status'] | null {
  const v = parse(version);
  if (!v) return 'check advisory';
  const line = `${v.major}.${v.minor}`;
  if (RSC_PACKAGES.has(name)) {
    if (v.major !== 19) return null;
    if (v.minor >= 3) return v.pre ? 'check advisory' : 'patched';
    return v.patch >= RSC_FIXED[line] && !v.pre ? 'patched' : 'vulnerable';
  }
  if (name === 'next') {
    if (v.pre) return 'check advisory'; // canary lines have their own fixed builds
    if (v.major === 13 && v.minor >= 3) return 'vulnerable'; // move to 14.2.35
    if (v.major === 14) return v.minor === 2 && v.patch >= 35 ? 'patched' : 'vulnerable';
    if (line in NEXT_FIXED) return v.patch >= NEXT_FIXED[line] ? 'patched' : 'vulnerable';
    if (v.major >= 15) return 'check advisory'; // a line newer than this table
    return null;
  }
  return null;
}
```

The tables encode the React advisory as updated on January 26, 2026. Next.js 13.3 to 14.x escaped the RCE. The updated upgrade table still sends them to 14.2.35 for the follow-up fixes. The tables are an example. On a real day, copy the tables from the advisory you are responding to. Answer "check advisory" by hand. Run the scan against every deployed artifact's lockfile, not only `main`. Old branches and long-lived preview deployments count. A December 2025 commenter warned that you cannot find exposure by grepping for `'use server'`. Any app that supports RSC was exposed. [HN on grepping for exposure](https://news.ycombinator.com/item?id=46137996)

Record for each app: framework version, RSC enabled or not, internet-facing or not, and host. Internal tools still count. Attackers who reach your network will find them.

### Hour 1 to 4: patch and deploy

Upgrade to the fixed version in the same minor line. That is the smallest change. Next.js published an interactive tool, `npx fix-react2shell-next`, for that incident. Prefer the vendor's documented versions over "latest". The latest release may carry unrelated changes. Run the smoke tests. Deploy.

If your organization uses a minimum release age for npm packages, you need an exception path. A May 2026 commenter assumed security updates are rare enough to whitelist case by case. React2Shell was the example of one that could not wait. [Dependencies and supply chain](22-dependencies-and-supply-chain.md) covers release-age policies. [HN on release-age exceptions](https://news.ycombinator.com/item?id=48057683)

A WAF rule is a stopgap for the hours before your deploy lands. It is not the fix. The React advisory says so. React2Shell's author noted that some hosts applied runtime-level protections beyond WAF rules. That made scanner results noisy in both directions.

### Hour 4 to 24: assume compromise if you were exposed

Next.js advised rotating secrets for apps that were online and unpatched as of 1 p.m. Pacific on December 4, 2025. That was roughly a day after disclosure. Use the same logic for any RCE. If the vulnerable app was reachable after the public PoC appeared, treat the host as compromised until you show otherwise.

1. **Check for signs.** Look for unexpected processes, high CPU, outbound connections to mining pools and new files in `/tmp`. Check abuse notices from your host. A December 2025 commenter's first signal was the provider's DDoS report. A December 2025 commenter noted that the exploit leaves little trace in normal logs. Browser extensions and scanners were probing sites at scale. Absence of evidence is weak evidence. [HN on low-trace exploitation](https://news.ycombinator.com/item?id=46185256)
2. **Rebuild, do not clean.** The January 2026 junior developer deleted the miner and its watchdogs. That developer then asked whether to rebuild anyway. The answer is yes. Redeploy from a clean image on fresh hosts. Rootkits and persistence survive manual cleanup.
3. **Rotate secrets.** Rotate database passwords, API keys, OAuth client secrets, signing keys and the Server Action encryption key. Start with the most powerful credential. Revoke old values. Do not only add new ones.
4. **Review data access.** Query database audit logs for unusual reads from the app's credentials in the exposure window.
5. **Contain lateral movement.** A December 2025 commenter reminded readers that Docker is not a security boundary. Container isolation is process-level. Another argued that blocking outbound connections by default would have stopped the typical payload. That payload downloads a binary and then contacts a mining pool or a command server. Add egress allowlists for app containers now, before the next incident. [HN on containers as boundaries](https://news.ycombinator.com/item?id=46306196) · [HN on egress filtering](https://news.ycombinator.com/item?id=46306999)

### Day 2 to 60: expect follow-ups

Critical advisories attract researchers to adjacent code. The React team made that point in the December 11 post. Keep the incident channel open for a few weeks. Subscribe to the React blog, your framework's advisories and GitHub security advisories for each runtime package. When the follow-up lands, rerun the inventory. December 2025 required two rounds of upgrades. A third followed in January.

### After the incident

Write down what slowed you. Common answers:

- No list of deployed apps and their lockfiles. Fix it with a software bill of materials per deploy.
- Upgrades blocked by unrelated breaking changes. Fix it by staying close to the latest minor of your framework line.
- Secrets that nobody knew how to rotate. Fix it with a rotation runbook and a test rotation each quarter.
- Hosts with unrestricted egress. Fix it with default-deny outbound rules.

## Review checklist

- [ ] No untrusted string reaches `dangerouslySetInnerHTML` without a library sanitizer and an explicit allowlist. A branded type enforces this.
- [ ] Every user-controlled URL passes a scheme allowlist before it reaches `href`, `src`, `action`, `window.location` or `window.open`.
- [ ] No untrusted object is spread onto a DOM element. Props from CMS or API data are picked and validated key by key.
- [ ] Third-party components that render HTML or Markdown were reviewed for their escaping behavior.
- [ ] A strict CSP with nonces or hashes is deployed. Trusted Types runs in report-only mode at least.
- [ ] Every Server Function authenticates and authorizes inside itself. Middleware or proxy is never the only gate.
- [ ] The reverse proxy strips framework-internal headers from client requests.
- [ ] Server Components pass DTOs to Client Components. Unit tests assert that secret keys are absent.
- [ ] No secret uses a `NEXT_PUBLIC_` or `VITE_` prefix. A CI scan checks client chunks and prerendered HTML for server secret values.
- [ ] State changes use POST only. Cookies are `HttpOnly`, `Secure` and `SameSite`. Custom route handlers have CSRF protection.
- [ ] The team can list every deployed app, its framework version and its lockfile within an hour.
- [ ] Framework and `react-server-dom-*` advisories have an owner and a subscription.
- [ ] A secret rotation runbook exists and was exercised in the last quarter.
- [ ] App containers run with egress allowlists and without unnecessary privileges.
- [ ] The minimum release age policy has a documented exception path for security fixes.
