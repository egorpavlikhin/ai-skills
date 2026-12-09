# Supply chain security

[Back to the guide](index.md)

This chapter covers the code you did not write but still ship. It explains pinning and lockfiles, release-age cooldowns, install-script controls, SBOMs, signing with Sigstore and SLSA provenance. It walks through the xz backdoor and the npm worms of 2025 and 2026. The period from 2024 to 2026 changed this field more than the decade before it. Package managers gained cooldown settings. Registries moved publishing to short-lived credentials. Attackers then learned to publish through the victim's own trusted pipeline. For the pipeline side of the same attacks see [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md). For image hygiene see [Containers and images](16-containers-and-images.md). For release automation see [Release engineering and versioning](11-release-engineering-and-versioning.md).

## Four places an attacker can enter

Every dependency passes through four stages before it runs on your machines. Each stage has its own attack and its own control.

| Stage | Typical attack | Main control |
|---|---|---|
| Source | A malicious maintainer or a hijacked account commits code | Review, signed commits, branch protection |
| Build | The build runs code the source does not show | Hermetic builds, build from source, SLSA provenance |
| Publish | A stolen token publishes a version that no pipeline built | Trusted publishing, staged releases, 2FA on release |
| Consume | Your install picks up a malicious version within minutes | Lockfiles, cooldowns, install-script blocks, review of lockfile diffs |

Most defenses on HN focus on the consume stage. You control that stage fully. The other three belong to maintainers and registries. You can still check their work through signatures and provenance.

## What happened from 2024 to 2026

The incidents below shaped current practice. Dates come from the HN threads.

- **xz-utils, March 2024.** A maintainer who had built trust over two years hid a backdoor for OpenSSH in the release tarballs. Details follow later in this chapter.
- **tj-actions/changed-files, March 2025.** An attacker moved every version tag of a popular GitHub Action to a malicious commit. The incident belongs to [chapter 29](29-ci-credentials-and-pipeline-security.md).
- **Nx, August 2025.** Malicious Nx versions ran a post-install script that harvested tokens and keys. It used local AI command-line tools to search the disk. One commenter traced the root cause to a workflow that ran with a read and write token on pull request events. [HN on the Nx malware using AI CLIs](https://news.ycombinator.com/item?id=45040507) · [HN on the Nx workflow token](https://news.ycombinator.com/item?id=45046546)
- **chalk and debug, September 2025.** A prolific maintainer clicked a phishing email that claimed their 2FA was due for renewal. The attacker published malicious versions of widely used packages. The maintainer posted on HN within hours with the list of affected versions. [HN on the maintainer's account](https://news.ycombinator.com/item?id=45169794) · [HN on the phishing email](https://news.ycombinator.com/item?id=45169963)
- **Shai-Hulud, September and November 2025.** A self-spreading worm stole npm tokens and republished every package the victim maintained. The November wave hit hundreds of packages. PostHog's co-founder confirmed on HN that their SDKs were among them. [HN on PostHog in the second wave](https://news.ycombinator.com/item?id=46032650)
- **Trivy and LiteLLM, March 2026.** Attackers compromised the Trivy scanner's GitHub Actions. LiteLLM ran Trivy in CI. Its CI credentials leaked. Those included a PyPI publish token. Malicious LiteLLM versions followed. [HN on the LiteLLM chain](https://news.ycombinator.com/item?id=47506354)
- **axios, March 31 2026.** A maintainer's machine was compromised through a fake meeting prompt. The attacker published from the command line with a stolen token. Every legitimate v1 release had provenance. The malicious one did not. [HN on the fake meeting prompt](https://news.ycombinator.com/item?id=47622605) · [HN on how axios was published](https://news.ycombinator.com/item?id=47623199) · [HN on the missing provenance](https://news.ycombinator.com/item?id=47622805)
- **TanStack, May 2026.** Attackers poisoned the GitHub Actions cache through a `pull_request_target` job. The project's own release workflow then published malware. The packages carried valid SLSA provenance. [HN on the TanStack cache poisoning](https://news.ycombinator.com/item?id=48102883)
- **Keyv, August 2026.** Another worm published through npm trusted publishing with valid attestations. The attacker had taken over a maintainer's GitHub account. [HN on provenance that still shipped malware](https://news.ycombinator.com/item?id=49171909)

The pattern moved over the period. Early attacks stole a token and published by hand. Registry changes made that harder. Later attacks entered the CI pipeline and let it publish for them.

## Pinning and lockfiles

A manifest says what you accept. A lockfile says what you got. `package.json` may allow `^1.7.0`. The lockfile records `1.7.9` with an integrity hash. Builds must install from the lockfile and fail when it does not match. The commands differ per tool:

| Ecosystem | Install from lockfile only |
|---|---|
| npm | `npm ci` |
| pnpm | `pnpm install --frozen-lockfile` |
| Yarn (Berry) | `yarn install --immutable` |
| uv | `uv sync --locked` |
| pip | `pip install --require-hashes -r requirements.txt` |
| Cargo | `cargo build --locked` |

A November 2025 commenter saw teams pin their dependencies and then run `npm install` in CI. That command may update the lockfile. The pins did nothing. [HN on npm install defeating pins](https://news.ycombinator.com/item?id=46006404)

Pin by content where you can. A version number is a promise from the registry. A hash is a fact. A July 2026 commenter was surprised at how often Docker images, packages and GitHub Actions resolve to whatever the registry serves today. That commenter preferred offline builds that are predictable even when not fully reproducible. [HN on the lack of hash pinning](https://news.ycombinator.com/item?id=49046984)

Registries are tightening too. In July 2026 PyPI started to reject new files for a release 14 days after it was created. A commenter explained the reason for a window at all. Wheels for different platforms finish building at different times. [HN on the PyPI 14-day window](https://news.ycombinator.com/item?id=49047864)

## Release-age cooldowns

Most malicious versions are found within hours. A cooldown tells your tools to ignore any version younger than N days. A May 2026 commenter summed up the case. Cooldowns would have stopped the axios and TanStack attacks along with many others. One day helps. Three days is comfortable. Seven days is more than most teams need. Every tool also offers a bypass for urgent security fixes. [HN on cooldowns and recent attacks](https://news.ycombinator.com/item?id=48156360)

The option names differ per tool. The table reflects each tool's documentation as of the snapshot.

| Tool | Setting | Unit | Default |
|---|---|---|---|
| npm (11.10 and later) | `min-release-age` in `.npmrc` | days | off |
| pnpm | `minimumReleaseAge` in `pnpm-workspace.yaml` | minutes | 1440 (one day) |
| Yarn (Berry) | `npmMinimalAgeGate` in `.yarnrc.yml` | duration string such as `"1w"` | unset |
| Bun | `install.minimumReleaseAge` in `bunfig.toml` | seconds | off |
| uv | `exclude-newer` | date or duration such as `"7 days"` | off |
| pip | `--uploaded-prior-to` | date or `P3D` | off |
| Renovate | `minimumReleaseAge` | duration such as `"3 days"` | off |
| Dependabot | `cooldown.default-days` | days | 3 for version updates |

Sources: [npm config](https://docs.npmjs.com/cli/v11/using-npm/config) · [pnpm supply chain security](https://pnpm.io/supply-chain-security) · [Yarn configuration](https://yarnpkg.com/configuration/yarnrc) · [Bun bunfig](https://bun.com/docs/runtime/bunfig) · [uv settings](https://docs.astral.sh/uv/reference/settings/) · [pip install](https://pip.pypa.io/en/stable/cli/pip_install/) · [Renovate options](https://docs.renovatebot.com/configuration-options/) · [Dependabot options](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference)

The units are a trap. pnpm counts minutes. Bun counts seconds. npm counts days. A value copied from one tool to another can be off by a factor of 1,440.

A working setup for a Node.js repository:

```ini
# .npmrc
min-release-age=3
min-release-age-exclude=@example-org/*
```

```yaml
# pnpm-workspace.yaml
minimumReleaseAge: 4320        # minutes, so three days
minimumReleaseAgeExclude:
  - "@example-org/*"           # internal packages update at once
trustPolicy: no-downgrade
```

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 3
      semver-major-days: 14
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
```

The `trustPolicy: no-downgrade` line in pnpm blocks a version whose trust evidence is weaker than earlier releases. A package that always shipped through trusted publishing cannot suddenly arrive without it. That check targets the axios pattern directly. Exempt internal packages from the cooldown. You trust your own release process. Dependabot's cooldown applies to version updates only. Security updates still arrive at once.

### Do cooldowns still work when everyone uses them?

An April 2026 essay argued that cooldowns make you a free-rider. Someone else has to install the bad version first. A commenter disagreed. Security vendors scan new releases automatically. They compete to publish the first write-up. They are the canary. A June 2026 commenter credited one such vendor with catching the Red Hat Cloud Services packages. That commenter suggested a longer cooldown than the crowd as a sensible trade-off. [HN on vendors as the canary](https://news.ycombinator.com/item?id=47774897) · [HN on giving scanners time](https://news.ycombinator.com/item?id=48356889)

A July 2026 essay called npm's cooldown security theater. Replies pointed out that recent attacks lasted minutes to hours. CI systems had already installed the bad version many times by then. Another reply said maintainers notice an unexpected release within days with no outside help. [HN on attack windows of hours](https://news.ycombinator.com/item?id=48994938) · [HN on maintainers noticing](https://news.ycombinator.com/item?id=48995307)

The strongest objection came after Dependabot added a default cooldown in July 2026. A commenter predicted that malware would wait out the window before acting. That commenter conceded the bar still rises. A second commenter argued that fewer dependencies beat any cooldown. [HN on malware waiting out cooldowns](https://news.ycombinator.com/item?id=48914825) · [HN on minimizing dependencies](https://news.ycombinator.com/item?id=48915385)

The handbook's synthesis: cooldowns stop the dominant attack of 2025 and 2026. That attack is a hijacked publish found within a day. They do not stop a patient insider like the xz attacker. Use a cooldown of three to seven days. Keep a documented bypass for security fixes. Do not treat the cooldown as your only control.

## Install scripts

Most npm malware runs from a `preinstall` or `postinstall` script. Blocking scripts by default removes the easiest path to code execution on install. pnpm does not run dependency build scripts unless you list the package in `allowBuilds`. Its `strictDepBuilds` setting fails the install when an unlisted package has a build script. As of the snapshot the npm 12 documentation describes an `allowScripts` field in `package.json`. Dependencies with install scripts outside that list are blocked with a warning. A June 2026 commenter welcomed npm's change. Most users never need install scripts. Turning them on becomes an explicit decision that shows up in review. [pnpm supply chain security](https://pnpm.io/supply-chain-security) · [npm 12 config](https://docs.npmjs.com/cli/v12/using-npm/config) · [HN on disabling install scripts by default](https://news.ycombinator.com/item?id=48470833)

## Review the lockfile diff

A commenter on the axios postmortem made a simple observation. A brand new dependency that appears in a patch release is a red flag. You will see it if you diff the lockfile. The script below compares two npm lockfiles. It lists new and changed packages. It marks any that run install scripts. Run it in CI on every pull request that touches `package-lock.json`. [HN on lockfile diffs as a signal](https://news.ycombinator.com/item?id=47622805)

```python
#!/usr/bin/env python3
"""Compare two npm package-lock.json files (lockfileVersion 2 or 3).

Prints packages that are new or changed. Marks the ones that run
install scripts. Exit code 1 when a new or changed package has one.
Usage: python lockdiff.py old/package-lock.json new/package-lock.json
"""
import json
import sys


def load(path):
    with open(path, encoding="utf-8") as fh:
        packages = json.load(fh).get("packages", {})
    return {k: v for k, v in packages.items() if k}  # "" is the root project


def main(old_path, new_path):
    old, new = load(old_path), load(new_path)
    risky = 0
    for key in sorted(new):
        meta = new[key]
        before = old.get(key)
        if before and before.get("version") == meta.get("version"):
            continue
        change = "added" if before is None else f"{before.get('version')} ->"
        flag = ""
        if meta.get("hasInstallScript"):
            flag = "  INSTALL SCRIPT"
            risky += 1
        print(f"{key.replace('node_modules/', '')}: {change} {meta.get('version')}{flag}")
    return 1 if risky else 0


if __name__ == "__main__":
    sys.exit(main(*sys.argv[1:3]))
```

On a bump of an HTTP client that drags in a new helper with an install script, the output reads:

```text
axios: 1.7.9 -> 1.7.10
example-postinstall-helper: added 4.2.1  INSTALL SCRIPT
```

A patch release of a mature library rarely needs a new dependency. Stop and look before you merge.

## SBOMs

A software bill of materials (SBOM) lists the components inside a built artifact. The two main formats are SPDX and CycloneDX. As of the snapshot the latest SPDX specification release is 3.0.1. CycloneDX is at 1.7. [SPDX spec releases](https://github.com/spdx/spdx-spec/releases) · [CycloneDX spec releases](https://github.com/CycloneDX/specification/releases)

An SBOM is not a lockfile. A December 2025 commenter explained the difference. A lockfile is an input that tells the package manager what to install. An SBOM is an output that tells users what the build contains. Optional or unused dependencies appear in the lockfile but may not ship. [HN on lockfiles versus SBOMs](https://news.ycombinator.com/item?id=46374173)

Generate the SBOM from the built image or binary, not from the source tree. Store it next to the artifact. Attach it as a signed attestation. The payoff comes during the next widespread compromise. You can answer "do we ship version X anywhere?" with a query instead of a week of grepping. Pair the SBOM with VEX statements when a scanner flags a component you do not actually call.

## Signing and provenance

### Sigstore and cosign

Sigstore signs artifacts without long-lived keys. A CI job proves its identity to Sigstore with an OIDC token. Sigstore issues a short-lived certificate for that identity. The signature goes into a public transparency log. Verifiers check the identity, not a key fingerprint. As of the snapshot cosign is at v3.1.6. [cosign releases](https://github.com/sigstore/cosign/releases)

Verification must pin the identity. A signature from "some GitHub workflow" proves nothing. A signature from your release workflow on your main branch does.

```sh
cosign verify registry.example.com/orders@sha256:<digest> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity "https://github.com/example-org/orders/.github/workflows/release.yml@refs/heads/main"
```

A January 2025 commenter raised a limit of this design. The GitHub identity token is a bearer token. A compromised action can steal it and use it for its lifetime. Nothing in the token describes the state of the build machine. [HN on the weakness of CI identity tokens](https://news.ycombinator.com/item?id=42790463)

### Trusted publishing and npm provenance

Trusted publishing lets a CI job publish to a registry with an OIDC token instead of a stored API token. PyPI added it first. npm followed and moved away from long-lived classic tokens in late 2025. A January 2026 commenter separated two ideas that people often merge. Trusted publishing links a CI identity to a registry and issues a short-lived upload credential. Attestations are a separate signature over the artifact. [HN on trusted publishing versus attestations](https://news.ycombinator.com/item?id=46542758)

The axios incident showed why the difference matters. A March 2026 commenter had assumed the "verified provenance" badge on npm meant trusted publishing. axios had provenance on its normal releases. The project still allowed token publishing. The stolen token published a version with no provenance. Nobody's tooling noticed. [HN on provenance without trusted publishing](https://news.ycombinator.com/item?id=47583860)

You can check signatures on what you install today. `npm audit signatures` verifies registry signatures and provenance attestations for installed packages. `gh attestation verify` checks GitHub artifact attestations. The pnpm `trustPolicy` shown above enforces the check during install.

### SLSA levels

SLSA describes how much you can trust a build's provenance. As of the snapshot the current specification is v1.2. Its Build track has four levels. [SLSA build track](https://slsa.dev/spec/v1.2/build-track-basics)

| Level | Meaning | Protects against |
|---|---|---|
| Build L0 | No guarantees | Nothing |
| Build L1 | Provenance exists | Mistakes, such as shipping the wrong build |
| Build L2 | Signed provenance from a hosted build platform | Tampering after the build |
| Build L3 | Hardened build platform | Tampering during the build by other tenants or jobs |

Version 1.2 also adds a Source track from L1 to L4. It covers version control, change history and enforced review. [SLSA source requirements](https://slsa.dev/spec/v1.2/source-requirements)

### What provenance does not prove

Provenance tells you which pipeline built an artifact from which commit. It does not tell you the commit was authorized. TanStack and Keyv both shipped malware with valid provenance in 2026. A May 2026 commenter asked what an attestation is worth if malware can generate it. The analysis of the Keyv worm put it plainly. Provenance worked as designed and still shipped malware. [HN on provenance generated by malware](https://news.ycombinator.com/item?id=48102068) · [HN on provenance that still shipped malware](https://news.ycombinator.com/item?id=49171909)

A May 2026 commenter drew the conclusion for maintainers. Trusted publishing alone does not make CI publishing safe. An attacker inside the pipeline can still publish. Another commenter defended trusted publishing anyway. The attack must go through CI. No long-lived token remains to revoke. Branch protection can separate "run tests" from "publish". [HN on trusted publishing not being enough](https://news.ycombinator.com/item?id=48101308) · [HN defending trusted publishing](https://news.ycombinator.com/item?id=48102316)

The handbook's recommendation for publishers: use trusted publishing and disable token publishing. Require a human approval for each release. npm's staged publishing and GitHub environments with required reviewers both do this. Keep the publish job separate from any job that runs untrusted code.

## The xz backdoor

The xz backdoor of March 2024 is the reference case for a patient insider. A contributor spent two years earning maintainer rights on xz-utils. They added binary test files. They then shipped release tarballs whose build scripts extracted a payload from those files. The payload hooked OpenSSH on distributions that linked it through libsystemd. A Postgres developer noticed slow SSH logins and investigated.

Three facts from the HN threads carry lessons.

The backdoor lived only in the release tarball. A March 2024 commenter explained that the attacker generated the autoconf scripts and then edited them by hand. A fresh build from the git repository did not enable the payload. Distributions that built from release tarballs got the backdoor. Building from a tagged git checkout would have avoided it. [HN on the tarball-only build scripts](https://news.ycombinator.com/item?id=39874648) · [HN on tarball versus git archive](https://news.ycombinator.com/item?id=39873883)

Social pressure did the rest. A Fedora maintainer wrote that the attacker had lobbied for weeks to get xz 5.6 into Fedora. The maintainer had even helped fix a valgrind error that the backdoor caused. [HN on the attacker lobbying Fedora](https://news.ycombinator.com/item?id=39866275)

Reproducible builds did not catch it. A March 2025 commenter noted that NixOS shipped the malicious builds. The payload simply did not target NixOS. A May 2026 commenter framed the real value of reproducible builds. They do not prove the absence of a backdoor. They make a backdoor reproducible for every investigator. That commenter also proposed building release binaries in an environment with all test files removed. [HN on NixOS shipping the backdoor](https://news.ycombinator.com/item?id=43448745) · [HN on what reproducible builds guarantee](https://news.ycombinator.com/item?id=48083605)

## Where practitioners disagree

**Update fast or update slow.** One camp updates dependencies only for a compelling reason. A November 2025 commenter described the cost at their old job. A team fell many releases behind. Each needed upgrade then dragged in years of changes. That commenter's rule was to stay on the release train or jump off for good. Cooldowns let you stay on the train without riding at the front. Update weekly with a cooldown when you have good tests. Update rarely only when you also own the backport burden. [HN on the cost of rare updates](https://news.ycombinator.com/item?id=46007447)

**Vendor or minimize.** A November 2025 commenter argued that vendoring dependencies into source control removes this class of attack entirely. Vendoring suits languages with few large dependencies and teams that review the vendored diff. It does not suit an npm tree with two thousand packages. Nobody reviews that diff. Minimizing dependencies works in every ecosystem. It costs engineering time up front. [HN on vendoring as source control](https://news.ycombinator.com/item?id=46006471)

**Trust the registry or run a proxy.** A private proxy such as Artifactory or Nexus adds cooldowns, allow lists and a cache that survives a takedown. It also adds a service to run. Use a proxy when many teams share policy. Use per-repository settings when one team owns a few repositories.

## Failure walkthrough: a worm in the lockfile

A Monday alert reports a worm spreading through npm. Your services depend on two of the named packages.

First, find exposure. Search every lockfile for the affected versions. Search CI logs for installs during the attack window. Search developer machines through your endpoint tool. A cooldown changes this step. If every repository used a three-day cooldown, no lockfile can hold a version younger than three days. Your exposure is limited to machines that bypassed it.

Second, treat any machine that installed the version as compromised. The 2025 and 2026 worms stole tokens and wrote persistence. A Keyv analysis listed hooks in editor task files and agent settings files. It also warned that a watcher fired when the stolen token was revoked. Remove persistence first. Rotate credentials from a clean machine. [HN on Keyv persistence and the revocation trap](https://news.ycombinator.com/item?id=49171909) · [Configuration and secrets](15-configuration-and-secrets.md)

Third, check whether you published anything. A worm that held your npm token may have republished your own packages. Compare your registry versions against your release pipeline's records. Unpublish or deprecate anything you did not build.

Fourth, close the gap. Add the cooldown to repositories that lacked it. Turn on install-script blocking. Add the lockfile diff check. Record the incident in a blameless postmortem as described in [Incident response and postmortems](25-incident-response-and-postmortems.md).

## Checklist

- Every repository commits a lockfile. CI installs with the frozen or locked command.
- Images and actions are pinned by digest or commit SHA.
- A cooldown of three to seven days is set in the package manager and in the update bot. A bypass exists for security fixes.
- Dependency install scripts are blocked unless listed.
- Lockfile diffs are reviewed. New dependencies in patch releases get a second look.
- Every release artifact has an SBOM generated from the build output.
- Artifacts are signed. Verification pins the signing workflow identity.
- Your own packages publish through trusted publishing with token publishing disabled. Releases need a human approval.
- Builds use source from git tags, not maintainer-built tarballs, where the project allows it.
- An incident runbook covers exposure search, persistence removal, rotation and checks on your own published packages.
