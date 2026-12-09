# AI skills

This repository contains skills for AI coding agents. A skill is a folder with a `SKILL.md` file and optional reference files. The agent reads the `SKILL.md` file. Then the agent loads a reference file only when the task needs it.

## Skills

| Skill | Description |
| --- | --- |
| [dotnet-engineering-handbook](skills/dotnet-engineering-handbook/SKILL.md) | A .NET and C# engineering handbook in 39 chapters. It covers design, data access, testing, performance, delivery, operations, security and C# in Unity. |
| [unreal-engine-handbook](skills/unreal-engine-handbook/SKILL.md) | An Unreal Engine handbook in 30 chapters. It covers the object model, C++ and Blueprints, rendering and performance, builds, version control, packaging, networking, testing, licensing and engine upgrades. It also has a case study and tabletop exercises. |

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
