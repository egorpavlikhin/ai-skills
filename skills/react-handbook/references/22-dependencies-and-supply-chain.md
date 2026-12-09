# Dependencies and the npm supply chain

[Back to the guide](index.md)

## Why a React app is a supply-chain target

A typical React application installs several hundred packages before anyone writes a component. Most come in transitively through a framework, a bundler, a test runner and a lint setup. Each of those packages has maintainers whose accounts, laptops and CI pipelines can be compromised. Since 2025, attackers have done exactly that, repeatedly and at scale.

Third-party code in a React project runs in four places. Each place exposes a different set of secrets:

| Where it runs | When | What it can reach |
|---|---|---|
| Install scripts | `npm install`, `pnpm install`, CI setup | Developer home directory, SSH keys, cloud credentials, npm and GitHub tokens, CI secrets |
| Build and dev tooling | Vite plugins, PostCSS, the dev server, codegen | The same as install scripts, plus source code and environment files |
| Tests and server rendering | Vitest, SSR, Server Components, Server Functions | Test credentials, server environment variables, databases |
| The browser bundle | Every page view in production | Your users' sessions, form input, wallets, anything the page can see |

Most defenses discussed in 2025 and 2026 focus on the first row. That row is where the self-propagating worms ran. The last row is specific to frontend work and is easy to forget. The September 2025 compromise of `chalk`, `debug` and related packages shipped a payload aimed at browsers. A commenter in the Hacker News thread described how it hooked web APIs to swap cryptocurrency addresses. It picked the attacker address that looked most similar to the original. Another commenter stressed that this was an exploit for web browsers, where users have no way to see what runs underneath. A React app that bundled one of those versions would have shipped the payload to its users. [HN on the browser-side address swap](https://news.ycombinator.com/item?id=45170133)

## The 2025 and 2026 incidents

The incidents below shaped current defaults in npm and pnpm. Dates come from the Hacker News threads that covered them and from the projects' own postmortems.

| When | Incident | Entry point | What it did |
|---|---|---|---|
| August 2025 | Nx and plugins | Stolen publish token | Install-time malware that also used local AI coding CLIs to search the file system |
| September 8, 2025 | `chalk`, `debug`, `ansi-styles` and about a dozen more | Maintainer phished by a fake npm "2FA update" email | Browser payload that rewrote crypto wallet addresses |
| Mid-September 2025 | Shai-Hulud, starting with `@ctrl/tinycolor` and about 40 packages | Stolen tokens | First self-propagating npm worm. It stole credentials and republished the victims' other packages |
| November 24, 2025 | Shai-Hulud 2.0, over 300 packages including PostHog and Zapier SDKs | Stolen tokens and CI workflow weaknesses | Ran from a `preinstall` script and kept spreading through stolen tokens |
| March 31, 2026 | `axios` 1.14.1 and 0.30.4 | Compromised maintainer account | Added a fake dependency whose install script dropped a remote access trojan |
| May 11, 2026 | 84 versions across 42 `@tanstack/*` router and start packages | `pull_request_target` workflow, GitHub Actions cache poisoning, OIDC token extracted in CI | Published through the project's own trusted publishing setup |
| May 2026 | "Mini Shai-Hulud", 314 packages | Worm variant | Same propagation pattern |
| August 2026 | Keyv and related packages | Shai-Hulud variant | Same pattern, flagged the same day |

### What each incident teaches

**Phishing beats two-factor codes.** The `chalk` maintainer explained on Hacker News that the email claimed the account's 2FA settings were twelve months old. The maintainer was in a rush and clicked. A password manager would not have autofilled on the look-alike domain. TOTP codes can be phished. Passkeys and hardware keys cannot. Within hours, the community shared a one-line `rg` search for a string from the obfuscated payload. That search let teams check their `node_modules` before any advisory tooling caught up. [HN, the maintainer on the phishing email](https://news.ycombinator.com/item?id=45169963) · [HN on searching node_modules for the payload](https://news.ycombinator.com/item?id=45170585)

**Install scripts are the worm's engine.** Every Shai-Hulud wave ran from a lifecycle script. In the Nx thread in August 2025, a commenter posted the periodic reminder to set `ignore-scripts`. They noted that few legitimate packages still need install scripts. After the axios compromise in March 2026, a widely shared comment reported that `ignore-scripts=true` alone would have stopped that attack. The axios report showed that neither malicious version changed a single line of axios itself. Both added a fake dependency that was never imported. Its only job was its install script. [HN on disabling install scripts after Nx](https://news.ycombinator.com/item?id=45040282) · [HN PSA after axios](https://news.ycombinator.com/item?id=47582632) · [HN on the fake axios dependency](https://news.ycombinator.com/item?id=47582484)

**Keeping your package manager current matters.** The Trigger.dev postmortem in December 2025 surprised readers who knew that pnpm no longer runs dependency lifecycle scripts by default. Replies found the answer at the end of the post. The team had been on an older pnpm major and upgraded only afterwards. [HN on pnpm defaults and the Trigger.dev incident](https://news.ycombinator.com/item?id=46263306)

**CI is part of the supply chain.** PostHog's postmortem of Shai-Hulud 2.0 traced the entry point to a GitHub Actions workflow. A commenter's summary was blunt: never use `pull_request_target` for untrusted contributions. The TanStack compromise in May 2026 used the same trigger. A pull request from a fork ran a benchmark workflow under `pull_request_target`. That workflow ran `pnpm install` and a build script from the fork, then saved a poisoned pnpm store into the shared Actions cache. The next release run on `main` restored that cache. The malware minted an OIDC token from the release job and published directly to npm. [HN on never using pull_request_target](https://news.ycombinator.com/item?id=46091824) · [TanStack postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)

**Trusted publishing proves origin, not intent.** A May 2026 commenter in the TanStack thread drew the conclusion that many readers missed. Trusted publishing removes long-lived tokens. It does not stop an attacker who is already running inside your CI from publishing. Replies suggested requiring a human approval on the publishing environment. That approval is a second factor at release time. [HN on trusted publishing not being enough](https://news.ycombinator.com/item?id=48101308) · [HN on environment approvals for publishing](https://news.ycombinator.com/item?id=48105235)

**Detection is fast and spread is faster.** TanStack's malicious versions were reported publicly within about 20 minutes. Most worm waves were flagged within hours. A CI system that installs fresh versions on every run can still pull a bad release dozens of times inside that window. That observation is the case for minimum release age, covered below.

## Install scripts: block by default, allow by name

Install scripts are the `preinstall`, `install` and `postinstall` entries in a package's `package.json`. A few packages need them to download or compile native binaries. Some examples are `esbuild`, `sharp` and older native modules built with `node-gyp`. Most React projects need very few.

### npm

npm 12 shipped in July 2026. It no longer runs dependency install scripts unless your project allows them. It also refuses Git and remote tarball dependencies unless you opt in. The [npm v12 changelog announcement](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/) explains the migration. Run `npm approve-scripts --allow-scripts-pending` to see which packages want scripts. Approve the ones you trust with `npm approve-scripts <pkg>` and deny the rest. npm writes the result to an `allowScripts` field in `package.json`. Commit it. npm 11.16 and later print warnings for the same cases, so you can prepare before the upgrade. [HN on npm 12 shipping](https://news.ycombinator.com/item?id=49171612)

Check which npm your Node version bundles. An October 2026 commenter noted that the npm bundled with Node still ran scripts by default and expected Node 27 to ship npm 12. [HN on the npm bundled with Node](https://news.ycombinator.com/item?id=50056721)

On npm 11, set the old switch in the project's `.npmrc`:

```ini
# .npmrc in the repository root
ignore-scripts=true
min-release-age=7
```

Put comments on their own lines. A March 2026 commenter found that an end-of-line comment made it unclear whether npm had read the setting at all. Verify with `npm config get min-release-age`. Also know what `ignore-scripts` blocks. The [npm config reference](https://docs.npmjs.com/cli/v11/using-npm/config) says that `npm run`, `npm test` and `npm start` still run the named script. They skip the matching `pre` and `post` scripts. [HN on .npmrc comment parsing](https://news.ycombinator.com/item?id=47584113)

### pnpm

pnpm stopped running dependency build scripts by default in version 10. In pnpm 10 you listed allowed packages in `onlyBuiltDependencies`. pnpm 11 removed that setting and its relatives in favor of a single `allowBuilds` map. It also turned on `strictDepBuilds`, which fails the install when an unlisted dependency has a build script. The [pnpm 11 release notes](https://pnpm.io/blog/releases/11.0) include a codemod for the migration. pnpm 12 is a Rust rewrite released in August 2026. It keeps the same security settings and now reports unknown keys in `pnpm-workspace.yaml`. A misspelled `minimumReleaseAge` used to disable the policy silently. The [pnpm 12 release notes](https://pnpm.io/blog/releases/12.0) describe the change.

```yaml
# pnpm-workspace.yaml (pnpm 11 and 12)
minimumReleaseAge: 4320 # minutes; 3 days
minimumReleaseAgeExclude:
  - '@our-company/*'
allowBuilds:
  esbuild: true
  '@parcel/watcher': true
  core-js: false
blockExoticSubdeps: true
trustPolicy: no-downgrade
```

A May 2026 commenter upgraded to pnpm 11, set every build to `false` and saw no failures. Many build scripts exist for unusual platforms or for analytics. Try the same experiment before you allow anything. [HN on denying all builds](https://news.ycombinator.com/item?id=48191014)

### What blocking scripts does not do

A June 2026 thread on the npm 12 announcement raised the strongest objection. Blocking install scripts moves the attack from install time to first run. A malicious package can put its dropper in the module body and wait for `import`. Replies argued both ways. Some said packages used only in a browser bundle never run on the developer's machine. Others said dependency code runs with the same permissions at import anyway. [HN on shifting the window to first run](https://news.ycombinator.com/item?id=48468244)

For React projects the browser-only argument is only partly true. Browser-only packages still run in Node during `vite dev`, server rendering, Vitest runs and Server Components. The handbook's view is that script blocking still pays. It removes the zero-interaction path that every worm wave used. It forces an attacker to survive until someone imports the code. That gives detection time to work. Pair it with the other controls below. Do not treat it as complete.

## Lockfiles, `npm ci` and pinning

A lockfile records the exact version and integrity hash of every installed package. Without one, each install resolves version ranges again and can pick up a release published five minutes ago.

Rules:

- Commit the lockfile. Review lockfile diffs in pull requests. New packages and changed `resolved` URLs deserve a look.
- In CI, install with `npm ci` or `pnpm install --frozen-lockfile`. The [npm ci documentation](https://docs.npmjs.com/cli/v11/commands/npm-ci) states that it never writes to `package.json` or the lockfile. It fails when they disagree instead of updating them. Updates then happen only when someone changes the lockfile on purpose.
- Pin direct dependencies to exact versions in applications. A May 2026 commenter put it emphatically: pin everything and drop the carets. Ranges still matter for libraries you publish, because consumers need room to deduplicate. [HN on pinning](https://news.ycombinator.com/item?id=48101302)
- Let a bot propose updates. Renovate and Dependabot both support a minimum release age. Renovate's `minimumReleaseAge` option keeps updates flowing without taking same-day releases.

Pinning cuts both ways. A November 2025 commenter described a team that updated only when forced. When an important reason finally came, the unlucky engineer had to absorb many releases of breaking changes at once. Our synthesis: pin, but update on a schedule through small automated pull requests. Never let the lockfile go stale. [HN on the cost of rare updates](https://news.ycombinator.com/item?id=46007447)

## Minimum release age

A minimum release age, also called a dependency cooldown, makes the package manager ignore versions newer than a threshold. Most malicious releases are found within hours. A cooldown of a few days keeps them out of your installs.

| Tool | Setting | Unit | Notes |
|---|---|---|---|
| npm 11.10 and later | `min-release-age` | days | `min-release-age-exclude` exempts names. `npm audit fix` exits non-zero when the cooldown blocks a fix |
| pnpm 10.16 and later | `minimumReleaseAge` | minutes | Defaults to 1440 since pnpm 11. `minimumReleaseAgeExclude` exempts names or versions |
| Bun | `minimumReleaseAge` in `bunfig.toml` | seconds | |
| Renovate | `minimumReleaseAge` | duration string | Applies to update pull requests, not installs |

Yarn Berry has a similar setting. Check the Yarn documentation for its name and unit in your version. The units differ between tools. A May 2026 commenter begged for a standard after watching people set the wrong unit. Write the unit in a comment next to every value. [HN on inconsistent cooldown settings](https://news.ycombinator.com/item?id=48104572)

The [pnpm 10.16 release notes](https://pnpm.io/blog/releases/10.16) introduced the setting after the September 2025 attacks. The [pnpm supply-chain guide](https://pnpm.io/supply-chain-security) now recommends a day as the minimum and a week for more caution.

### The free-rider debate

Cooldowns drew real criticism. An April 2026 essay argued that they turn you into a free rider who relies on others to discover malware. A July 2026 post called npm's cooldown security theater. If everyone waits, nobody is the canary.

Replies in both threads made the same counterpoint. Users who install early are not what catches malware. Security vendors and researchers scan every new release within minutes because they are paid to. Maintainers also notice releases they did not authorize. A May 2026 commenter added that a cooldown buys maintainers time to yank a bad version, and that scanners keep checking the newest releases. [HN on scanners doing the work](https://news.ycombinator.com/item?id=47774897) · [HN on cooldowns giving maintainers time](https://news.ycombinator.com/item?id=48102078)

The other objection is security fixes. A cooldown also delays a patch for a real vulnerability. Use the exclude list for that case. pnpm 11's `pnpm audit --fix` adds the minimum patched version to `minimumReleaseAgeExclude` for you. A November 2025 commenter argued that most software does not need same-day updates anyway. Teams should assess critical vulnerabilities individually and rush only those. [HN on update urgency](https://news.ycombinator.com/item?id=46006342)

The handbook's recommendation: three to seven days for applications, with a documented process to exempt a specific security fix.

## Provenance and trusted publishing

**Provenance** is a signed statement, published with a package version, that says which source repository, commit and CI workflow built it. The [npm provenance documentation](https://docs.npmjs.com/generating-provenance-statements) explains how to publish it and how consumers verify it. `npm audit signatures` checks registry signatures and provenance attestations for your installed tree.

**Trusted publishing** lets a CI workflow publish without a long-lived npm token. You register the repository and workflow on npmjs.com. The CI provider issues a short-lived OIDC token for that workflow only. The [npm trusted publishers guide](https://docs.npmjs.com/trusted-publishers) lists the supported providers. 

What these features prove and what they do not:

- They prove a version came from the expected repository and workflow. A token stolen from a laptop cannot fake that.
- They do not prove the workflow ran only your code. The TanStack incident published with valid trusted-publisher credentials from inside a poisoned CI run.
- They help consumers detect a downgrade. pnpm's `trustPolicy: no-downgrade` refuses a version whose trust evidence is weaker than earlier releases. A version published from a stolen token on a laptop carries no provenance. Against a history of attested releases, that gap is a strong warning sign.

If you publish packages, including internal ones:

1. Use trusted publishing and turn off token-based publishing for the package.
2. Put the publish job in a protected environment that requires a human approval.
3. Never run `pull_request_target` workflows that check out or build fork code.
4. Scope caches so pull request runs cannot write entries that release runs restore.
5. Pin third-party actions to a full commit SHA.
6. Grant `id-token: write` only to the publish job.

npm also offers staged publishing with `npm stage publish`. A staged version waits for a maintainer to approve it before it goes live. A January 2026 commenter quoted the limits that maintainer groups raised about trusted publishing at the time. Only a few CI providers were supported. It could not cover the first publish. It had no way to require 2FA at publish time. Staged publishing addresses the last gap. [HN on the limits of trusted publishing](https://news.ycombinator.com/item?id=46530950)

## Dependency budgets

Every dependency is a standing grant of code execution to its maintainers. A September 2025 commenter asked the question many teams face: they cannot audit every transitive package, so what can they do? A reply answered that this is the best argument for fewer dependencies from authors you trust. Not-invented-here thinking is counterproductive in a trusted ecosystem. In an unaudited one it is sensible. [HN on reducing dependency count](https://news.ycombinator.com/item?id=45267024)

A dependency budget makes that judgment explicit. A starting policy:

| Rule | Example |
|---|---|
| A new runtime dependency needs a named owner and a short justification in the pull request | "Adds `date-fns-tz` for job scheduling across time zones. Owner: scheduling team." |
| Prefer the platform when it covers the need | `fetch` over `axios`, `Intl` over formatting libraries, `crypto.randomUUID` over `uuid` |
| Prefer one well-maintained library over several micro-packages | One date library, not three helpers |
| Check maintainers, release history, provenance and install scripts before adding | A package with one maintainer, no provenance and a `postinstall` needs a strong reason |
| Track counts in CI | Fail the build when the lockfile grows by more than a set number of packages without a label |
| Remove one dependency for every two you add in a quarter | Keeps the graph from only growing |

After the axios compromise, several 2026 commenters asked why so many projects still used axios when Node and browsers have shipped `fetch` for years. A reply in the same thread listed real reasons. Interceptors for bearer tokens and for handling 401 responses are convenient. A thin wrapper around `fetch` covers both in a few dozen lines. [HN on fetch making axios optional](https://news.ycombinator.com/item?id=47586074)

## Auditing

Run three kinds of checks. They answer different questions.

- **Known vulnerabilities.** `npm audit`, `pnpm audit` and Dependabot alerts match your tree against advisory databases. They answer "is a version I use known to be vulnerable or malicious".
- **Policy.** A small script reads the lockfile and enforces your own rules. It can flag install scripts that are not on the allowlist, versions on an incident list, and packages from unexpected sources.
- **Behavior.** Commercial scanners inspect new releases for suspicious code. A firewall between your installs and the public registry can block flagged versions.

A lockfile policy check takes few lines. This one reads `package-lock.json`:

```ts
export type LockEntry = {
  version?: string;
  resolved?: string;
  integrity?: string;
  hasInstallScript?: boolean;
  link?: boolean;
};

export type Lockfile = { lockfileVersion: number; packages: Record<string, LockEntry> };

export type Policy = {
  allowScripts: string[];
  compromised: Record<string, string[]>; // package name -> bad versions
  registry: string; // e.g. https://registry.npmjs.org/
};

export type Finding = {
  rule: 'unapproved-install-script' | 'compromised-version' | 'unexpected-source';
  name: string;
  version: string;
  path: string;
};

export function packageNameFromPath(path: string): string {
  const marker = 'node_modules/';
  return path.slice(path.lastIndexOf(marker) + marker.length);
}

export function auditLockfile(lock: Lockfile, policy: Policy): Finding[] {
  if (lock.lockfileVersion < 2) throw new Error('Regenerate the lockfile with npm 7 or newer.');
  const findings: Finding[] = [];
  for (const [path, entry] of Object.entries(lock.packages)) {
    if (path === '' || entry.link) continue; // The root project and workspace links.
    const name = packageNameFromPath(path);
    const version = entry.version ?? 'unknown';
    const at = { name, version, path };
    if (entry.hasInstallScript && !policy.allowScripts.includes(name)) {
      findings.push({ rule: 'unapproved-install-script', ...at });
    }
    if (policy.compromised[name]?.includes(version)) {
      findings.push({ rule: 'compromised-version', ...at });
    }
    if (entry.resolved && !entry.resolved.startsWith(policy.registry)) {
      findings.push({ rule: 'unexpected-source', ...at });
    }
  }
  return findings;
}
```

A small CLI wraps it and exits non-zero on findings. Node 22.18 and later run the TypeScript file directly:

```sh
node scan-lockfile.ts package-lock.json supply-chain-policy.json
```

```json
{
  "registry": "https://registry.npmjs.org/",
  "allowScripts": ["esbuild"],
  "compromised": {
    "debug": ["4.4.2"],
    "chalk": ["5.6.1"],
    "axios": ["1.14.1", "0.30.4"]
  }
}
```

Run against the handbook's own test project of about 270 packages, it reported one finding. `fsevents` has an install script and was not on the allowlist. `fsevents` is a macOS-only optional dependency of the file watcher. Deciding whether to allow it is exactly the review this check is meant to force.

Two cautions. The policy file's incident list is only as good as its updates. Treat it as a fast response tool during an incident, not as a replacement for advisory feeds. Also check that any scanner understands your lockfile format. The pnpm documentation warns that `pnpm-lock.yaml` can contain two YAML documents. A tool that reads only the first will report no dependencies and no vulnerabilities without failing.

## Developer machines

Install scripts and dev tooling run as you. A September 2025 commenter asked how many plaintext tokens sit in a typical home directory. Those tokens are what every worm harvested. The same commenter's takeaway was to stop using long-lived tokens and rely on OIDC. Practical steps: [HN on plaintext tokens at home](https://news.ycombinator.com/item?id=45260948)

- Keep cloud and registry credentials out of plaintext files. Use a password manager's CLI integration or short-lived credentials from SSO.
- Use passkeys or hardware keys for npm and GitHub. They cannot be phished the way TOTP codes can.
- Run untrusted projects in a container or VM. A May 2026 commenter argued that every project should get its own VM, given how many Linux privilege escalation bugs had appeared. [HN on per-project VMs](https://news.ycombinator.com/item?id=48101677)
- Apply the same cooldown and script settings globally, not only per project. `npx` and global installs do not read the project's policy.

## Tabletop exercise: a compromised UI library

Use this scenario to rehearse with your team. Chapter 29 has more exercises in the same format.

**Setup.** Your field service app uses React 19, Vite and pnpm 11 locally. CI uses npm 11 because a legacy pipeline was never migrated. The app depends on a popular headless UI library. Renovate opens update pull requests with a three-day cooldown. CI runs `npm install` instead of `npm ci` in one older workflow that builds Storybook.

**T+0, Tuesday 14:10.** A security vendor posts that two new versions of the UI library contain a credential stealer. It runs from an optional dependency's `prepare` script. It also republishes packages owned by any npm token it finds. Both versions were published 40 minutes ago.

Discussion questions:

1. Which of your machines and pipelines could have installed these versions in the last 40 minutes? Consider the pnpm cooldown on laptops, Renovate's cooldown, the `npm ci` workflows and the Storybook workflow that runs `npm install`.
2. Which of those environments ran lifecycle scripts?
3. What secrets were reachable from each?

**T+20 minutes.** You search. The main lockfile does not contain the bad versions. The Storybook workflow's logs show it resolved one of them at 13:52. That workflow has an npm automation token for publishing the design system package. It also has a read-only cloud token for uploading the Storybook site.

Discussion questions:

4. Who rotates the npm token, and how fast? Who rotates the cloud token?
5. One public report says the payload installs a watcher. The watcher deletes the home directory if it detects the stolen GitHub token being revoked. Does that change your order of operations?

The second question comes from the TanStack incident. A May 2026 commenter warned readers about that dead-man switch before they revoked tokens. Others replied that compromised credentials must be revoked regardless. The right answer is to isolate first: take the affected runner or machine off the network or destroy it, then revoke. On ephemeral CI runners the watcher dies with the runner. On a developer laptop, disconnect it before revoking. [HN on the dead-man switch](https://news.ycombinator.com/item?id=48101454)

**T+45 minutes.** You revoke the npm automation token. npm shows that the token published nothing new. The cloud token's audit log shows one unexpected `ListBuckets` call from an unknown IP address at 13:58.

Discussion questions:

6. What else could the stolen cloud token reach? Is "read-only" accurate for that token's policy?
7. Do you need to tell customers? Did any production bundle include the bad version?

**T+2 hours.** The Storybook site is static. It was built from the bad version and deployed at 14:01. It includes the library's browser code. The vendor confirms the browser bundle of the malicious version is unchanged. Only the install script is malicious.

Discussion questions:

8. How would you have known whether the browser bundle was affected if the vendor had not said so? Which artifact lets you rebuild the exact Storybook site from a known-good lockfile?
9. Which single control would have prevented this incident? Which three controls together would have contained it to a non-event?

**Debrief answers the team should reach.** Migrate the Storybook workflow to `npm ci` with a committed lockfile. Upgrade CI to npm 12 or switch it to pnpm so scripts are blocked by default. Apply the same cooldown in CI as on laptops. Replace the npm automation token with trusted publishing behind an approval gate. Narrow the cloud token's policy to one bucket. Add the lockfile policy check to every workflow that installs packages.

## Response runbook

When a compromised package is announced, work through these steps in order. Assign one incident lead.

1. **Identify.** Record the package names, bad versions, publish times and payload behavior from the advisory. Note whether the payload runs at install, at import or in the browser.
2. **Search.** Search every lockfile in every repository for the bad versions. Search CI logs for installs during the exposure window. On machines, search `node_modules` and package manager caches for a known string from the payload.
3. **Contain.** Pause deploys and update bots. Block the versions in your registry proxy or firewall if you have one. Add them to the lockfile policy list so CI fails on them.
4. **Isolate before revoking.** Take affected machines off the network. Destroy affected CI runners. Then rotate every credential that was reachable: npm, GitHub, cloud, SSH keys, database and third-party API keys in environment files.
5. **Check for propagation.** If you publish packages, list every version published during the window. Deprecate or unpublish anything you did not intend. Check GitHub for unexpected repositories, workflows or pushes.
6. **Check the browser.** If the payload targets browsers and a bad version reached a production bundle, rebuild from a clean lockfile and redeploy. Purge CDN caches. Assess user impact and notification duties with your security and legal teams.
7. **Recover.** Rebuild affected machines from a clean image. Reinstall dependencies with the cooldown active.
8. **Learn.** Write a short postmortem. Record which control would have stopped the incident and add it.

## Review checklist

- Lockfiles are committed. CI installs with `npm ci` or `pnpm install --frozen-lockfile` in every workflow.
- Install scripts are blocked by default. Allowed packages are listed by name in `allowScripts` (npm 12) or `allowBuilds` (pnpm 11 and 12).
- A minimum release age of three to seven days applies on laptops, in CI and in update bots, with the unit written next to each value.
- There is a documented way to exempt a specific security fix from the cooldown.
- Application dependencies are pinned. Update pull requests arrive on a schedule and get reviewed.
- New runtime dependencies need an owner and a justification. The lockfile size is tracked.
- Published packages use trusted publishing with provenance, behind a manual approval. Token publishing is disabled.
- No workflow uses `pull_request_target` with fork code. Third-party actions are pinned by SHA. Release jobs do not restore caches written by pull request runs.
- Developers use passkeys or hardware keys for npm and GitHub. Long-lived tokens are not stored in plaintext.
- A lockfile policy check runs in CI and can take an incident list on short notice.
- The team has rehearsed the response runbook at least once.
