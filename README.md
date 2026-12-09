# AI skills

This repository contains skills for AI coding agents. A skill is a folder with a `SKILL.md` file and optional reference files. The agent reads the `SKILL.md` file. Then the agent loads a reference file only when the task needs it.

## Skills

| Skill | Description |
| --- | --- |
| [dotnet-engineering-handbook](skills/dotnet-engineering-handbook/SKILL.md) | A .NET and C# engineering handbook in 39 chapters. It covers design, data access, testing, performance, delivery, operations, security and C# in Unity. |
| [unreal-engine-handbook](skills/unreal-engine-handbook/SKILL.md) | An Unreal Engine handbook in 30 chapters. It covers the object model, C++ and Blueprints, rendering and performance, builds, version control, packaging, networking, testing, licensing and engine upgrades. It also has a case study and tabletop exercises. |
| [react-handbook](skills/react-handbook/SKILL.md) | A React 19 engineering handbook in 30 chapters. It covers the rendering model, state, data fetching, forms and Actions, Server Components, frameworks, styling, accessibility, TypeScript, testing, debugging, the React Compiler, performance, supply chain, delivery, security and migration. It also has a case study and tabletop exercises. |
| [devops-handbook](skills/devops-handbook/SKILL.md) | A DevOps practices handbook in 34 chapters. It covers CI pipelines, delivery and deployment strategies, feature flags, database migrations, release versioning, infrastructure as code, GitOps, secrets, containers and Kubernetes, hosting choices, observability, SLOs, on-call, incidents, disaster recovery, supply-chain security, platform engineering and cloud cost. It also has a case study, tabletop exercises and review cases. |

## Repository structure

```text
skills/
  <skill-name>/
    SKILL.md          Instructions and a table of contents for the agent
    references/       Chapters that the agent reads when necessary
NOTICE.md             Data sources and attribution
```

Each skill has its own folder below `skills/`. The folder name is the same as the `name` field in `SKILL.md`.

## Install a skill

### Claude Code

1. Clone the repository:

   ```bash
   git clone https://github.com/egorpavlikhin/ai-skills.git
   ```

2. Copy the skill folder into your personal skills folder:

   ```bash
   cp -r ai-skills/skills/dotnet-engineering-handbook ~/.claude/skills/
   ```

   On Windows, use PowerShell:

   ```powershell
   Copy-Item -Recurse ai-skills\skills\dotnet-engineering-handbook "$HOME\.claude\skills\"
   ```

3. Start a new Claude Code session. The agent uses the skill when a task matches the skill description.

To use a skill in one project only, copy the folder into `.claude/skills/` in that project.

### Other agents

Some other agents also read `SKILL.md` files. Copy the skill folder into the skills folder of that agent. Do not change the folder structure. The `SKILL.md` file uses relative paths to the reference files.

## The dotnet-engineering-handbook skill

The handbook gives practical guidance for .NET and C# work. Each chapter contains decision tests and worked examples. Many chapters also contain a review worksheet.

### Sources

The authors used the [Hacker News dataset by adhikasp](https://huggingface.co/datasets/adhikasp/hackernews) at revision `9370e02`. The research had five steps:

1. The authors scanned 11,979,132 items from January 2024 to December 2026.
2. A filter found 66,213 candidate comments. These comments are in .NET threads or contain .NET terms.
3. The authors read a shortlist of 656 comments. They also did more searches for each chapter.
4. A second pass looked for missed topics. It compared the discussion volume of 59 topics with the coverage in the chapters. Reviewers read 372 more comments on the weakly covered topics.
5. The chapters cite 276 comments. The authors examined each cited comment against the dataset.

Each chapter links to the comments that it uses. The authors examined the technical claims against Microsoft documentation where possible.

### Limits

- A Hacker News comment is the report of one person. It does not show industry consensus.
- .NET behavior changes between versions. Examine version-specific claims against the current documentation.
- The code examples are illustrations. They are not a complete sample application.

## The unreal-engine-handbook skill

The handbook gives practical guidance for Unreal Engine 4 and Unreal Engine 5 projects. Each chapter contains decision tests and worked examples. The last three chapters contain a case study and tabletop exercises for teams.

### Sources

The authors used the same Hacker News dataset at revision `9370e02`. The latest comment in the dataset is from 8 December 2026. The research had four steps:

1. The authors scanned all 50,602,549 items from February 2007 to December 2026. Unreal discussion on Hacker News starts with UE3 and UDK.
2. A keyword filter found 86,255 comments. A second filter removed hiring posts and comments without engine-specific terms. 12,342 candidate comments remained.
3. The authors read the candidates and their parent comments for each chapter. The authors preferred comments from 2024 to 2026. Older comments give history or describe behavior that still applies.
4. The chapters cite 882 comments. The authors examined each cited comment against the dataset.

The cited comments by year:

| Years | Comments |
| --- | --- |
| 2009 to 2016 | 55 |
| 2017 to 2019 | 79 |
| 2020 to 2022 | 212 |
| 2023 | 125 |
| 2024 | 113 |
| 2025 | 155 |
| 2026 | 143 |

The authors examined version-specific claims against the Unreal Engine documentation on dev.epicgames.com where possible. Some pages from Epic were not available to the authors. The chapters mark claims that the authors could not confirm.

### Limits

- A Hacker News comment is the report of one person. It does not show industry consensus.
- Unreal Engine behavior changes between minor versions. Examine version-specific claims against the release notes for your engine version.
- Nobody compiled the Unreal C++ examples. Build and test each example before you use it.
- The licensing chapter is not legal advice. Read the current Epic license terms before you make a decision.
- The handbook is not official Epic Games material.

## The react-handbook skill

The handbook gives practical guidance for React 19 applications. It describes React 19.3 and the React Compiler 1.0. Each chapter contains decision tests, worked examples and a review checklist. Class components and other legacy patterns are only in the migration chapter. The last three chapters contain a case study, tabletop exercises and review cases.

### Sources

The authors used the same Hacker News dataset at revision `9370e02`. The latest comment in the dataset is from 8 December 2026. The research had four steps:

1. The authors scanned 39,821,882 items from January 2016 to December 2026.
2. A filter found 117,519 candidate comments. A candidate is in a thread with a React title, or it contains React terms such as hook names. The filter removed hiring posts. 63,773 candidates are from 2023 to 2026.
3. The authors read the candidates and their parent comments for each chapter. The authors preferred comments from 2026 and 2025. Older comments give history or describe behavior that still applies in React 19.
4. The chapters cite 575 comments. The authors examined each cited comment against the dataset.

The cited comments by year:

| Years | Comments |
| --- | --- |
| 2022 to 2023 | 7 |
| 2024 | 51 |
| 2025 | 283 |
| 2026 | 234 |

The authors examined version-specific claims against react.dev and the documentation of each framework. The chapters mark recommendations that come from the authors and not from a source.

The authors type-checked the code examples with TypeScript against React 19.3.1. The authors also ran 231 tests on the examples with Vitest and React Testing Library.

### Limits

- A Hacker News comment is the report of one person. It does not show industry consensus.
- React, Next.js and React Router change often. Examine version-specific claims against the current documentation.
- Some examples need a server framework or a browser. These examples include Next.js pages, Server Functions and Playwright tests. The authors type-checked these examples but did not run them.
- The handbook is not official React, Meta or React Foundation material.

## The devops-handbook skill

The handbook gives practical guidance for DevOps practices. It covers the path of a change from a commit to production. It also covers the infrastructure that runs the change and the work that keeps the infrastructure reliable, secure and affordable. Tools are worked examples of a practice. Each chapter contains decision tests, worked examples and a checklist. When practitioners disagree, the chapter gives the conditions for each approach. The last three chapters contain a case study, tabletop exercises and review cases.

### Sources

The authors used the same Hacker News dataset at revision `9370e02`. The latest comment in the dataset is from 8 December 2026. The research had four steps:

1. The authors scanned all 50,602,549 items from February 2007 to December 2026.
2. A keyword filter found 1,485,589 comments with DevOps tool or practice terms. A second filter removed hiring posts and very short or very long comments. 1,289,815 candidates remained. 323,302 of these candidates are from 2024 to 2026.
3. The authors ranked the candidates for each of the 34 chapters by term density, reply count and year. The ranked lists held 11,794 comments. The authors read these lists and the parent comments. They also did more searches for each chapter. The authors preferred comments from 2026, then 2025, then 2024. Older comments give history or describe practice that still applies. Examples are the classic outage postmortem threads.
4. The chapters cite 1,229 comments. The authors examined each cited comment against the dataset.

The cited comments by year:

| Years | Comments |
| --- | --- |
| 2015 to 2019 | 34 |
| 2020 to 2022 | 36 |
| 2023 | 18 |
| 2024 | 223 |
| 2025 | 385 |
| 2026 | 533 |

The authors examined version-specific claims against official documentation and release pages as of December 2026. The chapters mark recommendations that come from the authors and not from a source.

The authors ran the scripts and small programs in the chapters on sample data. Examples are the canary decision script, the flaky test finder, the burn-rate calculator, the plan checker and the restore drill. The authors parsed the YAML and JSON examples. The authors also rendered the Helm chart and the Kustomize overlays offline.

### Limits

- A Hacker News comment is the report of one person. It does not show industry consensus.
- DevOps tools and prices change often. Examine version-specific claims and prices against the current documentation.
- The authors did not validate the Terraform and OpenTofu examples with `terraform validate`. The authors did not run the workflow files on a CI service. The authors did not apply the Kubernetes manifests to a cluster. The authors did not run the PostgreSQL-only SQL. Test each example before you use it.
- The handbook names many products. It is not official material of any vendor or project.

## Licensing and attribution

The content of this repository uses the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE). You can share and adapt the content for any purpose. You must give attribution to this repository and show the changes that you made.

Each handbook text is a new work. A handbook does not contain copies of Hacker News comments. A handbook contains summaries and links to the original comments.

The source dataset uses the [Open Data Commons Attribution License v1.0](https://opendatacommons.org/licenses/by/1-0/). The authors of Hacker News content and Y Combinator keep the rights to that content. For the full attribution, read [NOTICE.md](NOTICE.md).

## Contribute a skill

1. Make a folder below `skills/`. Use lowercase words and hyphens for the name.
2. Add a `SKILL.md` file with `name` and `description` fields in the front matter.
3. Put long content in a `references/` folder. Keep `SKILL.md` short.
4. Use relative links between files.
5. Add the sources and the licenses of the sources to `NOTICE.md`.
6. Add a row to the skills table in this README.
