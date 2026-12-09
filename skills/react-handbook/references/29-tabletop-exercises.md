# Tabletop exercises for React teams

[Back to the guide](index.md)

A tabletop exercise is a rehearsal of an incident around a table. Nobody touches production. A facilitator reads a scenario and then releases new facts at set times. Each new fact is an inject. The team talks through what it would check, decide and say. The value comes from finding gaps while they are cheap. Common gaps are a dashboard nobody owns, a lockfile nobody can read quickly, or a rollback that only one person knows how to run.

This chapter holds seven exercises. Each one is built from failure modes that practitioners reported on Hacker News (HN) in 2024 to 2026, plus the official React security posts. The scenarios are fictional. The code fixes in the chapter were run against React 19.3 in a scratch project. The handbook's recommendations are marked as synthesis where they go beyond the sources.

## How to run an exercise

**Roles.** Pick one facilitator who knows the scenario in advance. Pick one scribe. Everyone else plays their real role: the on-call engineer, a frontend lead, a backend lead, the person who owns deploys, and someone from support or product. Security joins exercises 2, 3 and 7.

**Timebox.** Plan 60 to 75 minutes. Spend 5 minutes on the scenario, 40 on the injects and 20 on the debrief.

**Rules.** Answer with what the team can do today, not what it should be able to do. "We would check the logs" is not an answer. "Maria opens the Server Function log query saved in the runbook" is an answer. If nobody knows, the scribe writes it down as a finding.

**Output.** The debrief produces a short list. Each item names an owner and a date. Typical items are a missing alert, a runbook step, a test, a configuration change or a permission. The "what to change afterward" section of each exercise lists the changes good teams usually make.

**Scoring.** Do not score people. Score the system. For each inject, record how long it took the team to name the next concrete action. Record also whether that action used a tool that already exists.

## Exercise 1: a hydration mismatch after a deploy

### Scenario

Your app renders job pages on the server and hydrates them in the browser. At 14:00 the team deploys a small feature. Each job card now shows "Due in N min" next to the scheduled time. The change passed review and tests.

### Injects

- **T+10 min.** Error tracking shows a new error group. Production builds report a minified React error 418 with a link to the React error decoder. The group has 3,000 events and rising.
- **T+20 min.** Support forwards two tickets. On older Android phones the "Start job" button does nothing on first tap. A second tap works.
- **T+30 min.** A developer cannot reproduce the error on a laptop on office Wi-Fi.
- **T+40 min.** Someone notices that the error rate per session is highest in regions where the median page load is slowest.

### Questions for the team

1. What does error 418 mean, and how do you decode a minified React error quickly?
2. Why would a hydration mismatch make a button miss its first tap?
3. Why can the laptop not reproduce the error?
4. Do you roll back, ship a fix forward, or both?
5. Which tests or checks could have caught this before production?

### Expected good response

The team decodes the error. It is a hydration mismatch: the server HTML differs from the first client render. React 19 recovers by throwing away the server HTML for the affected tree and rendering it again on the client. The page is not interactive until that work finishes. On a slow phone the extra render takes long enough that a first tap can land before the button has a handler. A 2026 developer who received the same minified error from a user found that the mismatch broke a language selector until the client render finished. A 2025 commenter put the stakes plainly. A hydration error is an application logic bug, not a cosmetic warning. [HN on a hydration error breaking a control](https://news.ycombinator.com/item?id=47311546) · [HN on hydration errors as logic bugs](https://news.ycombinator.com/item?id=43603139)

The new component reads `Date.now()` during render. The server renders at one instant. The phone hydrates later, after the bundle arrives over a slow link. The minute value differs. The laptop hydrates within a second of the server render. The rounded minute rarely changes. That explains both the regional pattern and the failed reproduction.

The fix is to hydrate with the same instant the server used and switch to the live clock afterwards. `useSyncExternalStore` takes a separate server snapshot that React uses during server rendering and hydration.

```tsx
const subscribe = (onChange: () => void) => {
  const id = setInterval(onChange, 30_000);
  return () => clearInterval(id);
};

export function DueIn({ dueAt, renderedAt }: { dueAt: number; renderedAt: number }) {
  const now = useSyncExternalStore(
    subscribe,
    () => Math.floor(Date.now() / 30_000) * 30_000, // client snapshot, stable within 30 s
    () => renderedAt, // server snapshot, also used during hydration
  );
  const minutes = Math.round((dueAt - now) / 60_000);
  return <span>Due in {minutes} min</span>;
}
```

The server passes `renderedAt` as a prop from the request. The client snapshot is rounded. That keeps it stable between calls, which `useSyncExternalStore` requires. The scratch test renders the broken version with `renderToString` and moves the fake clock two minutes forward. It then calls `hydrateRoot` and collects `onRecoverableError` calls. The broken version reports one hydration error. The fixed version reports none and then shows the live value. [react.dev on useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) · [react.dev on hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)

React 19.3 adds another option for UI that has no meaningful server output. `use(browser())` from `react-dom` suspends on the server and shows the nearest Suspense fallback in the HTML. It renders normally after hydration. That suits a local time zone label better than a countdown, because the countdown has a correct server value.

The team should also ship the fix forward rather than roll back. The fix is small, and the rollback would remove a requested feature. If the fix needs more than an hour, roll back first.

### What to change afterward

- Add a hydration test helper like the one in this exercise to the component test suite. Use it for any component that reads time, locale, `window` or random values.
- Wire `onRecoverableError` in `hydrateRoot` to error reporting with the component stack. See [Debugging](19-debugging.md).
- Add a lint or review rule: no `Date.now()`, `Math.random()` or `toLocale*` calls during render of server-rendered components without a server snapshot.
- Group hydration errors by route and by device class in the error tracker. A mismatch that only appears on slow devices hides in an average.

## Exercise 2: an exposed Server Function leaks data

### Scenario

A developer added a customer search typeahead to the dispatcher console last month. It calls a Server Function `searchCustomers(query)`. The function was written quickly. It returns full customer rows. It checks that a session exists but not the caller's tenant.

### Injects

- **T+0.** A security researcher emails the support address. They signed up for a free trial account. They then called the search endpoint directly with a short query. The response contained other companies' customers, including phone numbers and gate codes.
- **T+15 min.** The researcher attaches a cURL command. It posts to your app's URL with a framework header that carries a function id.
- **T+30 min.** Logs show the endpoint received 40,000 calls in the last week from 12 trial accounts.
- **T+45 min.** Legal asks whether this is a reportable breach and for which customers.

### Questions for the team

1. How did the researcher find and call a function that no page calls with their account?
2. What is the fastest safe containment?
3. How do you scope which data left the system?
4. Which other Server Functions share the same flaw?
5. What would have stopped this in review?

### Expected good response

The team starts from one fact. Every Server Function is a public HTTP endpoint. The client bundle references the function's id, so anyone who loads the page can find it and call it with any arguments. A member of the Next.js team said in a 2025 thread that newer builds remove unused functions and use unguessable ids. They also said there is no way around authentication and authorization in each function. A 2025 commenter described the RSC design as two directives that explicitly expose entry points between the worlds. The `use server` directive is exactly that: an export to the internet. [HN on treating Server Actions as public endpoints](https://news.ycombinator.com/item?id=42794723) · [HN on directives as explicit entry points](https://news.ycombinator.com/item?id=46243214) · [react.dev on use server](https://react.dev/reference/rsc/use-server)

Containment takes minutes. Deploy a version of the function that checks the tenant and returns a narrow DTO. If the deploy takes longer, block the function's route at the edge, or disable the typeahead and the function together. Then revoke the trial accounts involved.

Scoping uses the request logs. Each call has an account, a time and a query. The team replays the queries against a snapshot to list the rows each account received. This only works if the logs include the function name and the account. Many teams discover in this exercise that their framework logs show only `POST /dispatch` for every Server Function call.

The audit covers every file with `'use server'` and every exported function in those files. For each function, the reviewer answers four questions. Who may call it? Which tenant's data can it touch? What does it return? Does it parse its input? [Server Functions](10-server-functions.md) has the full checklist. [Review casebook](30-review-casebook.md) works through a corrected version of a leaky function.

Build-time guards such as `server-only` did not help here. They stop server modules from reaching the client bundle. They do not check what an exported Server Function returns, or to whom.

### What to change afterward

- Make every Server Function start with a shared guard that returns the session and tenant or throws. Lint for its presence.
- Return DTO types from Server Functions. Never return ORM rows. Add a type test that the DTO has no fields beyond an allowlist.
- Log Server Function calls with the function name, account, tenant and outcome.
- Add Server Functions to the threat model and the pen test scope. Give each one an owner.
- Rate limit search-like functions per account.

## Exercise 3: an npm worm in a transitive dependency

### Scenario

Your lockfile contains about 1,400 packages. On a Tuesday morning a widely used package three levels down your tree publishes a malicious version. Your direct dependency accepts it through a caret range. A self-spreading worm is in the payload. It steals tokens from developer machines and CI, then publishes infected versions of any package those tokens can publish.

This pattern is not hypothetical. In September and November 2025, the Shai-Hulud campaigns spread through npm this way. In May 2026, a compromise of TanStack packages followed the same shape. Commenters on the TanStack postmortem described CI cache poisoning, valid provenance attestations on the malicious versions, and the worm spreading to other publishers. [HN on provenance attached to malicious versions](https://news.ycombinator.com/item?id=48102068) · [HN on the 2026 spread](https://news.ycombinator.com/item?id=48101988)

### Injects

- **T+0.** A security feed names the package and the bad versions. Your team uses the package indirectly.
- **T+20 min.** One developer ran `npm install` at 08:50 to add an unrelated dependency. The lockfile change in their open pull request includes the bad version.
- **T+35 min.** CI ran on that pull request. The pipeline has an npm publish token for the company's design system package.
- **T+50 min.** An analysis says the payload includes a dead man's switch. It damages the infected machine if its stolen token is revoked.

### Questions for the team

1. How fast can you answer "which lockfiles contain the bad versions"?
2. Which machines and pipelines ran install scripts from the bad version?
3. In which order do you revoke tokens, given the dead man's switch?
4. Did anything you publish get infected?
5. Which controls would have stopped each step?

### Expected good response

The team searches every lockfile in the organization for the package and versions. It uses a saved query or a script, not a manual scan. Main branch lockfiles were safe. A minimum release age had kept the new version out. The developer's machine and the CI run on the pull request are the exposures.

A 2026 commenter posted the minimum release age settings for npm, pnpm, bun and uv. They added that `ignore-scripts=true` alone would have stopped this worm's install step. Another 2026 commenter added three habits. Commit the lockfile. Use frozen installs in CI. Remember that a cooldown does not help against a bad version already pulled in indirectly. A third 2026 commenter separated the two attack stages. The CI exploit worked regardless of package manager. The spread through install scripts would have been stopped by pnpm's default of not running them. [HN on release age and ignore-scripts](https://news.ycombinator.com/item?id=48102374) · [HN on lockfiles and frozen installs](https://news.ycombinator.com/item?id=48102560) · [HN on the two attack stages](https://news.ycombinator.com/item?id=48105661)

The dead man's switch changes the order of operations. A 2026 commenter explained its purpose. It discourages mass token revocation by making revocation destructive. The team therefore isolates first. It disconnects the developer machine from the network and stops the CI runner. It revokes tokens from a clean machine afterwards. It then reimages the affected machines rather than cleaning them. [HN on the dead man's switch](https://news.ycombinator.com/item?id=48104553)

The team checks the npm registry for versions of its own packages published in the window. It deprecates and unpublishes any it did not intend.

The debrief should also discuss the limits of each control. A 2025 commenter pointed out that a worm can move its payload from install time to runtime. Most teams run new dependency code minutes after installing it. Install-script controls remove one stage. They do not replace review, cooldowns and narrow credentials. A 2025 commenter argued that cooldowns trade freshness for safety. Stale dependencies make urgent security upgrades harder. Teams need a fast path that bypasses the cooldown for security fixes. [HN on runtime payloads](https://news.ycombinator.com/item?id=46039158) · [HN on the cooldown trade-off](https://news.ycombinator.com/item?id=46038493)

### What to change afterward

- Set a minimum release age in every repository and on developer machines. Document the override for urgent security fixes.
- Disable install scripts by default. Keep an allowlist for packages that genuinely need them.
- Use frozen lockfile installs in CI. Run pull request CI without publish credentials. Use short-lived, scoped publish tokens or trusted publishing.
- Keep an inventory query that answers "who has package X at version Y" across all repositories in minutes.
- Practice the isolation order for a worm with a destructive revocation trigger.

[Dependencies and supply chain](22-dependencies-and-supply-chain.md) covers these settings in detail.

## Exercise 4: a Compiler-related behavior change

### Scenario

Last sprint the team enabled React Compiler for the `dashboard/` directory. The rollout followed the incremental adoption guide. The lint rules were clean except for a few files the team left out of compilation. Today a customer reports that switching distance units from kilometers to miles no longer updates the route cards. A page reload fixes it.

### Injects

- **T+0.** The bug report arrives with a screen recording.
- **T+15 min.** A developer finds that the units setting lives in a mutable module object. The settings page writes to it. Components read it during render.
- **T+25 min.** Someone proposes turning the compiler off for the whole app.
- **T+40 min.** Another developer asks whether other components read mutable values during render.

### Questions for the team

1. Why did the code work before the compiler?
2. What is the narrowest safe mitigation today?
3. What is the correct fix?
4. How do you find other instances?

### Expected good response

The team recognizes a broken Rule of React that used to be harmless. Reading a mutable module value during render is impure. Before the compiler, the card re-rendered whenever its parent did. Each render read the current value by accident. The compiler assumes module-level values do not change between renders. It caches the card's output keyed on its props. It also caches the parent's JSX for the card. React then skips the card entirely.

```tsx
export const unitSettings = { units: 'km' as 'km' | 'mi' };

export function Distance({ km }: { km: number }) {
  const text = unitSettings.units === 'km' ? `${km} km` : `${(km * 0.621).toFixed(1)} mi`;
  return <span>{text}</span>;
}
```

The scratch test compiles this file with `babel-plugin-react-compiler` 1.0 and renders both builds. It changes the setting and re-renders the parent. The uncompiled card shows miles. The compiled card still shows kilometers. Its compiled output guards the computed text on `km` alone.

The narrowest mitigation is the `"use no memo"` directive in the affected file. It opts that file out while the fix is written. Turning off the compiler everywhere throws away a working rollout to fix one impure read. The correct fix makes the value reactive. A small external store read with `useSyncExternalStore` lets React know when the units change. The compiled and uncompiled builds then behave the same. [react.dev on use no memo](https://react.dev/reference/react-compiler/directives/use-no-memo) · [react.dev on incremental adoption](https://react.dev/learn/react-compiler/incremental-adoption)

```tsx
export function DistanceFixed({ km }: { km: number }) {
  const u = useSyncExternalStore(unitStore.subscribe, unitStore.get, unitStore.get);
  const text = u === 'km' ? `${km} km` : `${(km * 0.621).toFixed(1)} mi`;
  return <span>{text}</span>;
}
```

Practitioner reports on the compiler are mostly positive with this exact caveat. A 2026 commenter said the compiler works well in practice. They added that the rules of hooks became more critical. Breaking them can now break rendering. Non-compliant code can be excluded while the team fixes it. A 2024 commenter listed the compiler among changes that broke libraries relying on change tracking, such as MobX. That is the same class of problem as this exercise. [HN on compiler lints and rules of hooks](https://news.ycombinator.com/item?id=48475554) · [HN on the compiler and change-tracking libraries](https://news.ycombinator.com/item?id=42028426)

Finding other instances needs both tools and people. The compiler-powered lint rules in `eslint-plugin-react-hooks` flag many impure patterns. They cannot see every mutable object. Search for module-level `let` and exported mutable objects read inside components. Paste the component into the React Compiler playground during the debrief. The team then sees the cache guard conditions for itself.

### What to change afterward

- Make the compiler lint rules errors, not warnings, in compiled directories.
- Add a "compiled versus uncompiled" check for components with known impurity risk. The scratch helper in this exercise compiles a file and imports the result in a test.
- Move all shared mutable settings into stores with subscriptions, or into context.
- Record each `"use no memo"` with an owner and an issue link. Review them monthly.

[React Compiler and memoization](20-react-compiler-and-memoization.md) covers adoption in depth.

## Exercise 5: a request waterfall after a framework upgrade

### Scenario

The team upgraded the app's framework by one major version over two sprints. The upgrade guide recommended moving data reads from the route loader into the components that use them. The team did that for the job detail page. Functional tests pass. A week later, real-user monitoring shows the job detail page's Largest Contentful Paint at p75 rose from 1.6 s to 3.1 s.

### Injects

- **T+0.** The performance dashboard alert fires.
- **T+15 min.** A developer records a trace. The network panel shows four requests in a staircase: job, then customer, then site history, then parts. Before the upgrade they started together.
- **T+30 min.** The page uses nested Suspense boundaries. Each child component fetches its own data when it first renders.
- **T+45 min.** Product asks whether to revert the upgrade.

### Questions for the team

1. Why do the requests now run one after another?
2. How do you restore parallel loading without reverting the upgrade?
3. How would you have caught this before release?

### Expected good response

The team explains the staircase. A component that fetches when it renders cannot start until its parent has rendered. Under Suspense, the child under a suspended parent does not render until the parent's data arrives. Each level adds a full round trip.

React itself hit this trade-off in 2024. A React 19 release candidate stopped pre-rendering siblings of a suspended component. A 2024 commenter quoted the rationale. It favored apps that hoist fetches into Server Components or route loaders. It made an already bad pattern worse. Another 2024 commenter thought the team underestimated how many apps relied on Suspense for parallel loading. React changed course before the stable release. The lesson for this exercise is about where fetches start, not about React versions. [HN on the Suspense sibling change rationale](https://news.ycombinator.com/item?id=40709684) · [HN on how common parallel Suspense loading was](https://news.ycombinator.com/item?id=40709775)

The fix starts all four requests before any component needs them. In a loader, start the promises and return them without awaiting the slow ones. Components then read them with `use()` under their own Suspense boundaries. In a Server Component, start the promises at the top of the page component and pass them down. In a client SPA, prefetch the query keys in the route loader and let components read the same keys. A 2025 commenter argued for that last approach. A data layer that dedupes requests by key avoids uncoordinated fetches without moving everything into the router. [HN on deduplicating requests in a data layer](https://news.ycombinator.com/item?id=45763429)

```tsx
// In the route loader or the page's Server Component:
const job = getJob(id);
const customer = job.then((j) => getCustomer(j.customerId)); // truly dependent
const history = getSiteHistory(id); // independent: start now
const parts = getParts(id); // independent: start now
return { job, customer, history, parts }; // components read each with use()
```

Only the customer request depends on the job. The other two start at once. The page goes from four round trips to two.

The team should not revert. The regression is in the team's code, and the fix is a day's work.

### What to change afterward

- Add a performance budget check to the release checklist for upgrades. Compare a trace of the top five pages before and after.
- Record the request waterfall in a Playwright test for key pages. Assert that independent requests start within a small window of each other.
- Use React Performance Tracks in Chrome DevTools to see Suspense and component timing in the same view as network requests. See [Debugging](19-debugging.md).
- Write the team's rule down. Fetches start in loaders or at the top of a Server Component. Components read promises or query keys. They do not start independent fetches on render.

[Suspense, transitions and streaming](08-suspense-transitions-and-streaming.md) and [Performance](21-performance.md) cover the patterns.

## Exercise 6: deploy skew breaks Server Actions

### Scenario

The app self-hosts on two clusters behind a load balancer. Deploys are rolling. Dispatchers keep one tab open for a full shift. At 11:00 the team deploys a release that renames a form field and adds a Server Function.

### Injects

- **T+5 min.** Error tracking shows "Failed to find Server Action" errors from a few dozen users.
- **T+15 min.** Support reports that a dispatcher filled a long reassignment form, pressed Save and got a generic error. The form then cleared.
- **T+25 min.** Some errors come from users who loaded the page at 11:02, after the deploy started.
- **T+40 min.** A field app on technicians' phones reports the same error from its background sync.

### Questions for the team

1. Why do tabs opened before the deploy fail?
2. Why do some tabs opened after the deploy fail too?
3. What should the user see, and what must not happen to their input?
4. Why is the field app's background sync worse than the dispatcher's tab?

### Expected good response

The team names the problem as version skew. Next.js documents the cause of this error. Server Action ids are generated per build and can change between builds. A browser with assets from one deployment can call a function that the current deployment does not contain. The docs also say self-hosted multi-instance setups must share the same build output and encryption key. A 2025 commenter called version skew the big challenge that the server-driven UI pitch skipped. During a deploy, new clients talk to old servers and old clients talk to new servers. [Next.js on failed-to-find-server-action](https://nextjs.org/docs/messages/failed-to-find-server-action) · [HN on version skew in server-driven UI](https://news.ycombinator.com/item?id=43700529)

Tabs opened at 11:02 failed because the rolling deploy served a new page and then routed the Save to an old instance. Sticky routing by deployment id, or a deployment id the server checks, prevents that mix.

The user should see "A newer version is available. Your input is saved. Reload to continue." The client must save the draft before it shows that message. It must not retry the call blindly against the new server. The new server may expect a different shape.

```ts
export async function callWithSkewRecovery<A extends unknown[], R>(
  fn: (...args: A) => Promise<R>,
  args: A,
  saveDraft: (args: A) => void,
): Promise<R> {
  try {
    return await fn(...args);
  } catch (error) {
    if (!isSkewError(error)) throw error;
    saveDraft(args); // never retry blindly: the new server may expect a different shape
    throw new DeploySkewError(error);
  }
}
```

The field app's background sync has no user present to reload. It will retry until the queue is stale. The [field-service case study](28-case-study-field-service-app.md) describes that exact incident. It also describes the fix: writes that can outlive a deploy go through a versioned HTTP contract.

Hosted platforms offer skew protection that keeps old deployments alive and routes old clients to them. A 2025 commenter found that it works reasonably well. A 2024 commenter expected self-hosting teams to find the same protection hard to build. Self-hosting teams usually combine three measures. They keep previous builds' assets on the CDN. They keep the previous server build running for a grace period. They route by a deployment id header. [HN on hosted skew protection](https://news.ycombinator.com/item?id=43704803) · [HN on skew protection when self-hosting](https://news.ycombinator.com/item?id=41867477) · [Vercel on skew protection](https://vercel.com/docs/skew-protection)

### What to change afterward

- Set the framework's deployment id. Make the load balancer route by it during rollouts.
- Keep the previous build's server and assets reachable for at least the longest expected tab lifetime.
- Wrap client calls to Server Functions with skew detection that saves input and prompts a reload.
- Route background writes through versioned endpoints.
- Add a deploy test that loads the old build, deploys the new one and submits the old page's form.

## Exercise 7: the RSC RCE patch window

### Scenario

It is Wednesday, December 3, 2025. Your public marketing site and your customer portal both run on a framework with React Server Components. The portal uses Server Functions. The marketing site does not define any.

### Injects

- **T+0.** The React team publishes a critical advisory. CVE-2025-55182 is an unauthenticated remote code execution flaw in how React decodes payloads sent to Server Function endpoints. It is rated CVSS 10.0. Fixed versions are 19.0.1, 19.1.2 and 19.2.1 of the `react-server-dom-*` packages. Frameworks including Next.js and React Router's RSC APIs are affected.
- **T+30 min.** Someone says the marketing site is safe because it has no Server Functions.
- **T+1 h.** Your hosting provider announces a WAF rule that blocks known exploit patterns.
- **T+20 h.** A public write-up describes a server compromised about a day after disclosure. It found credential scanners, a remote access tool, a DDoS bot and a crypto miner.
- **T+8 days.** A follow-up advisory discloses denial of service and source code exposure flaws in the same packages. The first patches do not cover them. Teams must upgrade again.

### Questions for the team

1. Which of your deployments are affected? How do you know within 30 minutes?
2. Is the marketing site really safe?
3. Does the WAF rule let you wait for a normal release?
4. If a server ran a vulnerable version while exposed, what do you assume and what do you rotate?
5. How do you handle the second advisory eight days later?

### Expected good response

The team checks lockfiles, not `package.json`. It looks for `react-server-dom-webpack`, `react-server-dom-turbopack` and `react-server-dom-parcel` at the affected versions, and for affected framework versions. It does this across every deployed service.

The marketing site is not safe by that argument. The advisory states that an app may be vulnerable if it supports Server Components, even without any Server Function endpoints. A 2025 commenter highlighted that line as the most important part of the advisory. [react.dev on the critical RSC vulnerability](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components) · [HN on apps without Server Functions still being exposed](https://news.ycombinator.com/item?id=46136464)

The WAF rule buys hours, not days. The React post says not to depend on hosting mitigations and to update immediately. A 2025 commenter collected the platform and WAF announcements the same day. Treat them as cover while the patch ships. [HN on platform and WAF mitigations](https://news.ycombinator.com/item?id=46137768)

The team patches every affected service the same day through the fastest path that still runs tests. Any server that was exposed with a vulnerable version is assumed compromised until shown otherwise. The team rotates every secret that process could read. That includes database credentials, API keys, signing keys and cloud credentials. It checks for unknown processes and outbound connections. The public write-up shows why. That server was compromised within about 24 hours. The owner patched, rotated all credentials and cleaned the system. [HN on a compromise 24 hours after disclosure](https://news.ycombinator.com/item?id=46178294)

Some platforms blocked deploys of vulnerable versions outright. A 2025 platform engineer explained that choice. Emails did not change behavior, and the platform's own frontend got blocked too. They called the block heavy-handed but said it was the only intervention that worked. Teams on such platforms should expect blocked deploys during the next critical advisory. Their emergency process must handle it. [HN on blocking vulnerable deploys](https://news.ycombinator.com/item?id=46316921)

The second advisory teaches its own lesson. The React team noted that critical CVEs often lead researchers to adjacent flaws. A 2025 commenter explained that the follow-up flaws were weaknesses in the deserializer that came from JavaScript's dynamism. A team that treated the first patch as the end of the incident had closed its war room. Keep the incident open for two weeks after a critical patch. Watch the advisory page for updates. A further denial of service fix followed on January 26, 2026. [react.dev on the follow-up vulnerabilities](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components) · [HN on the nature of the follow-up flaws](https://news.ycombinator.com/item?id=46242233)

### What to change afterward

- Keep a dependency inventory that answers "which services run package X at version Y" in minutes.
- Pre-approve an emergency patch path. It skips the normal release train but not the test suite.
- Write a secret rotation runbook. Practice it.
- Run framework servers with least privilege. Use no cloud admin credentials, use egress allowlists and keep secrets out of environment variables the app does not need.
- Subscribe the on-call rotation to the React blog and the framework's security advisories.

[Security](24-security.md) covers the vulnerability and the hardening steps.

## Running the debrief

End every exercise with three questions. What did we not know? What did we know but could not do quickly? What did we do well that we should protect? Turn each answer into an owned task. Re-run the same exercise six months later with different injects. A second run usually shows whether the changes stuck.

Our synthesis across the seven exercises: most React incidents are not React bugs. They are boundary failures. The boundaries are between server and client renders, between two builds, between a package and its publisher, and between a public endpoint and the data behind it. Teams that rehearse those boundaries recover faster than teams that only rehearse outages.

## Review checklist

- Does the team have a hydration test helper? Is `onRecoverableError` reported with component stacks?
- Does every Server Function check session and tenant? Does it return a DTO? Are its calls logged by name and account?
- Are a minimum release age, disabled install scripts and frozen CI installs in place? Does CI for pull requests run without publish tokens?
- Can the team list every service with a given package version in minutes?
- Are the compiler lint rules errors in compiled code? Is each `"use no memo"` tracked?
- Do upgrade checklists include a before and after trace of key pages?
- Is a deployment id set? Do old builds stay reachable during and after a rollout?
- Do client calls to Server Functions detect skew, save input and prompt a reload?
- Is there an emergency patch path and a rehearsed secret rotation runbook?
