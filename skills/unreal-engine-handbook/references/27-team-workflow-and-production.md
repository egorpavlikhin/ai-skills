# Team workflow and production

[Back to the guide](index.md)

Unreal makes it possible to start a game without a strong engineering team. It does not make it possible to finish one. That is the recurring theme of Hacker News discussions about Unreal teams. This chapter covers how roles split between engineers, technical artists and designers. It covers how teams scale, how people learn the engine and how studios hire for it. It also covers how to work with Epic, how to treat prototype code and how solo developers and small teams fare. Production pressure such as crunch appears only where it changes engineering decisions. Most evidence comes from practitioners. The recommendations at the end of each section are the handbook's synthesis.

## Engines lower the floor, not the ceiling

A developer who worked on Battlezone in the late 1990s said the Battlezone team needed several exceptional engineers just to get 3D working on Windows. The developer marveled that people can now make games without such a team. Other readers of the same 2018 thread drew the opposite lesson. One said UE4 and Unity let teams get 50% to 80% of the way without solid engineering. People then assume they can skip engineers altogether. Another reader said the essay under discussion made a different point. Even studios with good programmers let ambition outrun their engineering capacity. [HN on what teams needed before engines](https://news.ycombinator.com/item?id=16776085) · [HN on getting most of the way without engineers](https://news.ycombinator.com/item?id=16778362) · [HN on ambition exceeding team capacity](https://news.ycombinator.com/item?id=16778639)

A former Battlezone developer added a practical note in the same thread. Designers can do a lot with visual scripting. A complex game still needs custom components written by engineers. The commenter said this applies to Unreal even more than to Unity. [HN on the need for engineers on Unreal projects](https://news.ycombinator.com/item?id=16805640)

The cost of skipping engineers shows up late. A 2025 commenter said several friends with six to twelve years in games lost their jobs. Their studios replaced them with cheaper juniors. The studios believed Blueprints would make games easy. That commenter blamed part of Unreal's reputation for poor performance on that decision. A 2026 commenter argued the reverse view about Unreal itself. The 2026 commenter said its complexity is justified on professional projects with 30 or more developers. The commenter called the engine intuitive for large productions. The same commenter said Unreal performs well when teams follow its best practices and budget performance. The commenter blamed weak results on inexperienced teams and missing budgets. [HN on studios replacing experienced developers](https://news.ycombinator.com/item?id=45358493) · [HN on Unreal at 30 or more developers](https://news.ycombinator.com/item?id=50193391)

The two views agree on the cause. Unreal rewards teams that know what they are doing. It punishes teams that treat the editor as a substitute for engineering. Budget at least one experienced Unreal engineer per project from the start. A team of designers with a programmer borrowed later is the pattern the firefighter essay warned about. See [debugging and crash analysis](23-debugging-and-crash-analysis.md) for that essay's lessons.

## Who does what

Unreal teams usually split work across four kinds of people. The boundaries matter more than the titles.

**Gameplay and systems engineers** build the C++ systems. They define the components, subsystems and data types. They expose controlled hooks to Blueprint. A 2021 commenter described the gameplay engineer's job as building large systems with hooks for designers. Engineers provide their value lower in the stack. Another commenter added that C++ programmers should know how to wrap their code as Blueprint components. They should understand Blueprint well enough to design usable Blueprint APIs. [HN on gameplay engineers and technical designers](https://news.ycombinator.com/item?id=26774118) · [HN on C++ programmers designing Blueprint APIs](https://news.ycombinator.com/item?id=26773937)

**Technical designers** script behavior on top of those hooks. The same 2021 commenter said a person whose main experience is Blueprint scripting would not be hired as an engineer at most large studios. The commenter named technical designer as the role for that skill set. Another commenter objected to the framing. That commenter said much game logic is better in Blueprint than in C++. Both are right about different layers. [HN on Blueprint work and game design](https://news.ycombinator.com/item?id=26772481)

**Technical artists** sit between art and engineering. They build materials, shaders, rigs, tools and content pipelines. A 2025 commenter relayed a view from a graphics programmer at a UE5 studio. Most graphics programmers now act as tech support for artists. Art drives the technology. Nanite, Lumen and MegaLights exist to remove constraints on artists. [HN on graphics programmers supporting artists](https://news.ycombinator.com/item?id=44459693)

**Designers and artists** build the content. A 2026 commenter described the main benefit of Unreal for a studio as parallel work. Artists, storyboarders and level designers can build the world and script events with placeholders. Engineers fill in behavior later. A former Epic engineer said the same about UE3 in 2009. UnrealEd was designed to let artists create as much content as possible without programmer help. Parallel teams saved money and shipped games faster. [HN on parallel work across disciplines](https://news.ycombinator.com/item?id=47223624) · [HN from a former Epic engineer on UE3 tools](https://news.ycombinator.com/item?id=771826)

The ratio of programmers to everyone else is low on content-heavy projects. A developer who left the industry in 2008 said the developer's last Unreal projects had about 30% software developers. Path of Exile uses a custom engine. Its studio reported four times more non-programmers than programmers in 2017. Plan your engineering process for a team where most commits are content. [HN on programmer ratios on Unreal projects](https://news.ycombinator.com/item?id=7274408) · [HN on non-programmers at Path of Exile](https://news.ycombinator.com/item?id=14803192)

### Write the ownership down

The following table is a starting point for a team of 10 to 40 people. Adjust it to your studio.

| Area | Owner | Reviewer |
|---|---|---|
| C++ systems, subsystems, replication | Gameplay engineers | Lead engineer |
| Blueprint APIs exposed from C++ | Gameplay engineers | Technical designer who uses them |
| Gameplay Blueprints, data assets, tuning | Technical designers | Gameplay engineer for hot paths |
| Materials, shaders, Niagara systems | Technical artists | Graphics or rendering engineer |
| Asset naming, folder layout, validators | Technical artists | Build engineer |
| Engine version, source changes, plugins | Lead engineer | Whole engineering team |
| Build farm, CI, packaging | Build engineer | Lead engineer |
| Performance budgets | Lead engineer and technical art lead | Producer |

Two rules make the table work. Every Blueprint that runs every frame needs an engineer's review. Every engine source change needs a named owner who will carry it through upgrades. See [source builds and engine forks](15-source-builds-and-engine-forks.md) for the second rule.

## Keep Blueprint at the edges

Teams disagree about how much logic belongs in Blueprint. The disagreement shapes the team. A 2022 commenter reported interviewing many lead and principal engineers from big Unreal games. Their first comment on Blueprints was that they convert them to native code as soon as they can. A 2023 developer took the opposite path. That developer started with C++ in 2014 and now works almost entirely in Blueprint. The developer drops to C++ only for hot paths. The developer named iteration speed as the reason. [HN on leads converting Blueprints to C++](https://news.ycombinator.com/item?id=32399410) · [HN on a Blueprint-first workflow](https://news.ycombinator.com/item?id=37483194)

A developer on a medium-small team described the middle ground in 2023. That team set all `.uasset` files to exclusive checkout in Perforce. Merging Blueprints was close to banned. Merges that did happen were manual. The team kept complicated systems out of Blueprint. Blueprint handled simple presentation logic and the parts designers needed to tune. [HN on exclusive checkout and limited Blueprint use](https://news.ycombinator.com/item?id=37512356)

The team size decides which view fits. A solo developer who knows the engine can live in Blueprint. A team of 30 cannot review, merge or refactor Blueprint at the same rate as text. Set a written rule early. A common version says that any Blueprint function with loops over large collections moves to C++. So does any logic that more than one designer edits at once. See [C++ and Blueprints](04-cpp-and-blueprints.md) for the technical trade-offs.

## Scaling a team on Unreal

Unreal changes how a studio scales. The engine is a shared skill across the industry. A studio can hire people who already know it. Several commenters saw a darker side to that. A 2026 commenter argued that switching from an in-house engine to UE5 lets a company treat staff as a replaceable commodity. It can hire Unreal contractors for a project and release them afterwards. Another 2026 commenter said Unreal's main use had shifted from technical excellence to hiring convenience. A studio no longer needs to train people on an in-house engine. [HN on Unreal and replaceable staff](https://news.ycombinator.com/item?id=48819640) · [HN on Unreal and hiring convenience](https://news.ycombinator.com/item?id=47515047)

Studios do switch for that reason. A 2024 commenter listed two examples. The commenter said 343 Industries was rebuilding its team around Unreal experience after its own engine became hard to maintain. The commenter also said CD Projekt Red moved its next game to Unreal after engine problems with Cyberpunk 2077. The labor pool was part of the motivation in both cases. [HN on studios moving to Unreal](https://news.ycombinator.com/item?id=39296227)

Scaling also brings work that has nothing to do with gameplay. A developer with eleven years of Unreal experience described Chivalry 2's console port in 2023. It took months of work from several programmers and technical artists. The developer also said engine upgrades took their team weeks. Teams the developer knew waited for the first hotfix of a major UE4 release before upgrading. Budget that work as a recurring line item. [HN on console ports and upgrade cost](https://news.ycombinator.com/item?id=37512877) · [engine upgrades](25-ue4-to-ue5-migration-and-engine-upgrades.md)

The less glamorous infrastructure decides whether a larger team stays productive. A 2021 commenter on the firefighter essay listed its advice. Use source control. Make small commits with real descriptions. Buy the SSDs the lead engineer asks for. A 2018 reader said underpowered hardware was the failure that reader saw most often. Unreal punishes slow disks and low memory harder than most software. [HN listing the essay's process advice](https://news.ycombinator.com/item?id=26772735) · [HN on underpowered hardware](https://news.ycombinator.com/item?id=16779471)

A games-adjacent engineering leader made a broader claim in 2021. That leader said game development and the rest of software diverged in the early 1990s. Practices such as continuous integration and a disciplined branching flow still feel foreign at many game studios. A web developer considering a move into games agreed that the jump looked hard. Treat that gap as an opportunity. Engineers from other industries often bring the CI and review habits a growing Unreal team lacks. [HN on game and non-game practices diverging](https://news.ycombinator.com/item?id=26775720) · [build farms and CI](17-build-farms-ci-and-derived-data.md)

## Documentation and reading engine source

Unreal's documentation divides opinion. A 2026 commenter called the engine fairly well documented. The commenter said Unreal has good guidance on performance best practices. A 2025 commenter complained about node reference pages. Some pages show a picture of the node and restate its name in longer words. A 2022 commenter said Epic pushes Blueprints so hard that C++ tutorials are hard to find. That commenter added that the documentation thins out past the basics. [HN on Unreal documentation for large teams](https://news.ycombinator.com/item?id=50193391) · [HN on thin node reference pages](https://news.ycombinator.com/item?id=45536377) · [HN on C++ documentation past the basics](https://news.ycombinator.com/item?id=30939322)

The engine source fills the gap. A 2024 commenter called Unreal the best codebase they had worked on. That commenter said reading the source and its comments is the only real way to learn the engine. The commenter praised the many micro-optimizations throughout the code. The commenter also complained about compile times and weak IntelliSense in macro-heavy code. Teams that read engine source as routine debug faster than teams that treat it as a black box. [HN on learning Unreal by reading its source](https://news.ycombinator.com/item?id=40829669)

Community channels carry much of the practical knowledge. A 2023 commenter reported relying on Discord for Unreal answers. The commenter found that talking to people helped in phrasing the right question. A 2022 developer said the Unreal Discord C++ channel was full of people who answered questions. Another 2022 developer said Unreal has a lot of hidden magic that people learn only from others. That is fine inside a studio with experienced colleagues. It is hard for a hobbyist. [HN on Discord as Unreal documentation](https://news.ycombinator.com/item?id=36748123) · [HN on the Unreal Discord C++ channel](https://news.ycombinator.com/item?id=31065917) · [HN on hidden knowledge passed between people](https://news.ycombinator.com/item?id=31068464)

The lesson for a team is to capture that knowledge. Keep an internal wiki page for each engine system your project uses. Record the engine version, the source files that matter and the pitfalls you hit. Link the Epic documentation page and the engine source file side by side. Answers found in Discord threads disappear. Copy the useful part into the wiki with the date.

AI assistants changed this picture in 2025 and 2026. A 2025 commenter said documentation is hard to search and read. The commenter found that an AI model understood Unreal well enough to fill the gap. A 2026 commenter used Claude on a UE5 project. The commenter pointed Claude at Epic's documentation for features newer than its training data. Another 2025 developer gave a model documentation links, a header and a blog example. The model still invented a function that did not exist. Treat model answers like forum answers. Verify them against the engine source before you build on them. [HN on AI filling documentation gaps](https://news.ycombinator.com/item?id=45542861) · [HN on pointing an agent at Unreal docs](https://news.ycombinator.com/item?id=46704961) · [HN on a hallucinated Unreal function](https://news.ycombinator.com/item?id=43947473)

## Learning curve, onboarding and hiring

Unreal takes months to learn well. A team with an open source and server background said in 2023 that they spent nine months learning game development without shipping a game. They threw away many prototypes. A developer with years of C++ at Google said a week of UE5 C++ caused more editor restarts than years of Unity. That developer found getting productive as a solo developer in Unreal C++ a slog. A 2026 indie developer tried to change how viewport selection works in the editor. That indie developer gave up after five layers of abstraction. [HN on nine months of learning](https://news.ycombinator.com/item?id=37163973) · [HN on Unreal C++ for an experienced programmer](https://news.ycombinator.com/item?id=31068168) · [HN on layers of abstraction in the editor](https://news.ycombinator.com/item?id=48825104)

Plan onboarding around that curve. The following plan for a new engineer is the handbook's synthesis.

1. **Day one.** A working machine with the right SSD, memory and a pre-built engine. A 2023 commenter said one AAA codebase took hours to compile on a powerful workstation. The onboarding document told new hires to go get coffee. Ship a pre-built engine or a warm build cache to avoid that wait. [HN on long first compiles](https://news.ycombinator.com/item?id=38763893)
2. **First week.** A small task in the team's workflow that does not touch the engine. Rare used a TDD kata on its build farm for this purpose. New hires learned the coding guidelines and CI before Unreal. [HN on Rare's onboarding kata](https://news.ycombinator.com/item?id=14802509)
3. **First month.** One owned feature with a named reviewer. Pair the new engineer with the person who owns the nearest system.
4. **Reading list.** The internal wiki pages for each system. The project's coding standard. Epic's C++ coding standard. [Unreal Engine docs on the Epic C++ coding standard](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)

Hiring advice from practitioners focuses on fundamentals more than the engine. A hiring manager with a decade in the industry listed a set of interview questions in 2021. Does the candidate have strong computer science fundamentals? Has the candidate taken a game project from start to finish? Can the candidate work across disciplines? Does the candidate judge work from the player's view? The manager said they would not focus on a specific engine. [HN from a hiring manager on what matters](https://news.ycombinator.com/item?id=26774051)

Engine experience still helps a candidate get the first job. A 2021 commenter at a games startup said candidates need to build systems without Blueprints. Blueprint-only developers often struggled to move to C++. A 2023 commenter compared hiring pools. The commenter said Unity developers were easier to find than Unreal developers. Unreal had a smaller share of the market at the time. A 2023 commenter warned teams moving from Unity to Unreal. The move breaks the pipeline. Every programmer and technical artist must learn a new environment. [HN on Blueprint-only developers and C++](https://news.ycombinator.com/item?id=26771888) · [HN on hiring Unity versus Unreal developers](https://news.ycombinator.com/item?id=38154065) · [HN on the cost of switching engines](https://news.ycombinator.com/item?id=37525019)

## Communicating with Epic

Epic's support culture has a long history. A former Epic engineer on UE3 said in 2009 that part of the job was answering licensee questions on mailing lists within a fixed time. That engineer also chased bugs that held up the monthly code drops to licensees. A developer who ported an Unreal game to PlayStation 1 compared Epic with id Software. The developer said id sold the engine and stopped talking. Epic gave licensees an email list, a newsgroup, an IRC channel and people to call. Licensees helped each other under Epic's umbrella. A 2021 commenter whose team licensed UE3 for an animation project said Epic's people were very supportive. [HN from a former Epic engineer on licensee support](https://news.ycombinator.com/item?id=771826) · [HN comparing Epic and id support](https://news.ycombinator.com/item?id=34032975) · [HN on Epic support for a UE3 licensee](https://news.ycombinator.com/item?id=28232603)

Today the channels split by license. Public forums and community Discord servers serve everyone. Studios with custom licenses get access to Epic's private support channels, historically known as UDN. Some commenters worry that Epic's attention moved elsewhere. A 2024 commenter charted Tim Sweeney's posts on the Unreal forums and argued that Fortnite drew his involvement away. Read that as a signal about public forums, not about paid support. [HN on Epic's forum involvement](https://news.ycombinator.com/item?id=41333041)

Get the most from any channel with a disciplined report.

1. Reproduce the problem in a clean project or a minimal map.
2. Name the exact engine version and changelist.
3. Attach the log, the call stack and the minimal project.
4. Say what you already tried and what changed the behavior.
5. Search the engine's GitHub history for the file first. The fix may already exist upstream.

Keep a list of open issues with Epic and their workarounds. Review the list at each engine upgrade. Remove workarounds once the fix lands. See [licensing and the Epic ecosystem](24-licensing-royalties-and-the-epic-ecosystem.md) for license tiers.

## Prototyping versus production code

Unreal suits some prototypes better than others. A 2023 commenter described Unreal as the opposite of Unity on the difficulty curve. Unity is quick for prototypes and hard to ship. Unreal is hard for prototypes and project bring-up. Most of Unreal's shipping problems arrive early instead. A developer who spent six months adding open world streaming to a UE3 title made a related point. Engines fit the games their makers built. That developer advised building tiny games or a narrow vertical slice early to find where the engine fights your design. [HN on Unreal's front-loaded difficulty](https://news.ycombinator.com/item?id=35804690) · [HN on vertical slices and engine fit](https://news.ycombinator.com/item?id=34199332)

Blueprint is the usual prototyping tool. A 2022 commenter said they prototype in Blueprint and rewrite in C++ later. A 2025 commenter said most teams convert Blueprint hot paths to code once they settle. That rewrite step is the important part. Prototype code that ships unchanged becomes the hardest code in the project to maintain. The firefighter essay made the same point. Overtaxed engineering produces hard-to-maintain work. A reader added that the industry often burns people out and hires a new batch instead of fixing the cause. [HN on prototyping in Blueprint and rewriting in C++](https://news.ycombinator.com/item?id=32723330) · [HN on converting Blueprint hot paths](https://news.ycombinator.com/item?id=43619995) · [HN on hard-to-maintain work and burnout](https://news.ycombinator.com/item?id=16777018)

Use an explicit gate between prototype and production. The following rules are the handbook's recommendation.

- Tag prototype assets and code with a folder or module name such as `Prototype`. Asset validators block references from production content into that folder.
- At the gate, a designer and an engineer agree that the mechanic is locked. The engineer then rewrites the core rule in C++ with tests. See [automated testing](22-automated-testing.md).
- Delete the prototype after the rewrite ships. A prototype kept "for reference" gets used again.

### Crunch as an engineering problem

Crunch is a management failure. It also has engineering causes and engineering effects. A 2018 reader of the firefighter essay blamed crunch on poor planning that persists for years. The Rare engineer said TDD and continuous delivery reduced overtime and crunch at that engineer's studio. A 2017 automation developer described the cycle that keeps testing weak. Business pressure leads to low pay and high stress. High attrition follows. Long-term practices like test suites never pay off for the people who build them. [HN on crunch and planning](https://news.ycombinator.com/item?id=16779946) · [HN on Rare's experience with crunch](https://news.ycombinator.com/item?id=14802509) · [HN on attrition and testing](https://news.ycombinator.com/item?id=14806526)

Engineers can push back with numbers. Measure build times, iteration times and crash rates. Present them as hours lost per week. A purchase request for SSDs or build agents reads better as a cost comparison. Several firefighter thread readers said management often ignores staff and listens to outside consultants. A consultant in the thread said clear synthesis helps managers act. Write the case in the language your producer uses. [HN on consultants repeating what staff already said](https://news.ycombinator.com/item?id=16778654) · [HN from a consultant on synthesis](https://news.ycombinator.com/item?id=16781427)

## Solo and small teams

Small teams can ship on Unreal. They pay a different price than large teams. A data scientist who used Unreal for visualization said Blueprints work like Python for high-level routing. The data scientist used C++ only to load large data sets. The data scientist recommended Rider and a free beginner course. An indie studio owner in 2021 ran a team on Git LFS. That owner said broken Perforce workflows usually come from bad workflow design, not from the engine. The author of The Forgotten City prototyped in several engines. The author found Unreal the most productive for the remake of a Skyrim mod. [HN on Unreal for a solo data visualization developer](https://news.ycombinator.com/item?id=37511687) · [HN on an indie studio using Git LFS](https://news.ycombinator.com/item?id=26775627) · [HN on The Forgotten City's engine choice](https://news.ycombinator.com/item?id=30889364)

Small teams should avoid three traps.

1. **Fighting the engine's genre.** A 2023 developer with long Unreal experience said the engine carries the shape of Epic's own games. A design far from that shape means bypassing Epic's way of doing things. Test the hardest system in a vertical slice first. [HN on Unreal carrying the shape of Epic's games](https://news.ycombinator.com/item?id=37512877)
2. **Customizing the editor too early.** Editor customization looks cheap and often is not. The 2026 indie developer who stopped after five layers of abstraction is a fair warning. Prefer editor utility widgets and data validation over deep editor changes. See [editor extension and content automation](08-editor-extension-and-content-automation.md).
3. **Upgrading during production.** A small team has no slack for a multi-week upgrade. Pick a version at the start. Upgrade only for a feature or fix you need.

Small teams have one advantage. Everyone sees every part of the game. Use that to keep the architecture simple. A solo developer does not need the ownership table above. That developer still needs version control, backups, a crash reporter and a build that can be made from a clean machine.

## Review checklist

- Does the project have at least one experienced Unreal engineer from the start?
- Does a written table name the owner and reviewer for each area?
- Is there a written rule for what moves from Blueprint to C++?
- Does every engine source change have a named owner?
- Does the team keep an internal wiki page for each engine system it uses?
- Can a new engineer build and run the project on day one?
- Do reports to Epic include a minimal repro, the exact version and the log?
- Is there a gate between prototype code and production code?
- Do engineers present tooling and hardware requests as hours saved?
- Does the engine upgrade plan have a budget in weeks, not days?
