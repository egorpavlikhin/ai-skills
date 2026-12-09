# Version control for large assets

[Back to the guide](index.md)

Most software teams use Git and never think about version control again. Unreal teams cannot do that. An Unreal project stores most of its work in binary `.uasset` and `.umap` files. Those files cannot be merged. They are large. Artists and designers who edit them often have no interest in version control concepts. This chapter compares Perforce, Git with LFS, Unity Version Control and newer tools such as Diversion and Epic's Lore. It covers exclusive checkout, One File Per Actor, workspace setup, mixed setups and cost. It ends with a decision table.

## Why games break ordinary version control

Two properties drive every decision. The first is size. A 2024 commenter worked on what the commenter called a medium-sized Unreal project. The head revision held about 300,000 files. A fresh sync of what was needed to build and cook the game was about 350 GB. Raw source content from Maya and Substance Painter pushed the total past 1 TB. Another engineer described a 600 GB project synced straight from the Perforce depot before any build. A 2025 commenter gave rough industry figures. An AA checkout of current assets could reach 300 GB. An AAA checkout of current assets started at 1 TB. The full repository with history could reach 100 TB. [HN on a 350 GB Unreal sync](https://news.ycombinator.com/item?id=39090598) · [HN on a 600 GB depot](https://news.ycombinator.com/item?id=40781865) · [HN on AA and AAA checkout sizes](https://news.ycombinator.com/item?id=44921901)

The second property is that binary assets do not merge. A 2025 commenter used a Photoshop file as the example. Two people edit the same file on separate branches. At best one version wins. The other person's time is wasted. A lock tells everyone else that a file is being edited. Lockable files must stay read-only until someone takes the lock. Otherwise people start editing without one. A 2026 commenter put the same point for Unreal teams. One artist may need an exclusive lock on an asset because no sane merge of two artists' edits exists. [HN on why binary files need locks](https://news.ycombinator.com/item?id=44921193) · [HN on exclusive locks for artists](https://news.ycombinator.com/item?id=48571302)

The people matter as much as the files. A 2024 commenter estimated that about 75 percent of contributors in the commenter's industry are non-technical. Another commenter who spent years in AAA said artists hate Perforce. That commenter also said artists will never try anything else once they have learned it. A third commenter said they could teach a designer or artist to use Perforce correctly in about fifteen minutes. Pick a system that the least technical person on the team can use safely. [HN on non-technical contributors](https://news.ycombinator.com/item?id=39090598) · [HN on artists and Perforce](https://news.ycombinator.com/item?id=48580125) · [HN on teaching Perforce in fifteen minutes](https://news.ycombinator.com/item?id=48578147)

## Perforce

Perforce is the default for Unreal teams of any size beyond a handful. A 2021 commenter with nine years in games said virtually everyone that commenter knew used it. A 2026 commenter called it the de facto standard. The commenter said most creative staff already know it. Programmers do not love it. Programmers also do not run the show in games. [HN on Perforce as the industry default](https://news.ycombinator.com/item?id=26773932) · [HN on Perforce and creative staff](https://news.ycombinator.com/item?id=48573700)

Engine support is the deciding reason for many teams. A developer with years in game development said Perforce is the best supported version control system inside Unreal. Epic uses it internally. The Git plugin is painfully unfinished by comparison. A team lead who moved a team from Git to Perforce in 2026 put it more strongly. The team lead said Epic's own build tools such as Horde and Unreal Build Accelerator require Perforce. Adaptive unity builds also rely on Perforce's read-only flag. [Build farms, CI and derived data](17-build-farms-ci-and-derived-data.md) and [UBT, UHT, modules and plugins](14-ubt-uht-modules-and-plugins.md) cover those tools. [HN on Perforce support inside Unreal](https://news.ycombinator.com/item?id=48572497) · [HN on Horde and UBA requiring Perforce](https://news.ycombinator.com/item?id=48575595) · [HN on adaptive unity and the read-only flag](https://news.ycombinator.com/item?id=48581177) · [Unreal Engine docs on using Perforce](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-perforce-as-source-control-for-unreal-engine)

Perforce has real problems. A 2026 commenter fixes broken Perforce workspaces as a large part of their job. That commenter listed the complaints in detail.

- The server tracks each workspace's state. When that record drifts from the disk, a reconcile or a force sync is the fix. A default reconcile on a large game project can take hours. The commenter had never seen one complete.
- Scripting Perforce is painful. Documentation is thin. Language libraries are thin wrappers over the C++ API.
- By default Perforce rewrites line endings and encodings on text files. That default breaks pipelines that need a specific style.
- Files stay read-only until opened for edit. Every tool must be Perforce-aware. The alternative is to turn that off and live with reconcile.
- Branching a game project that includes Unreal source can take hours on the server alone.
- Licensing is per user account. Integration accounts count too. Those accounts often need admin rights.

[HN on Perforce failure modes](https://news.ycombinator.com/item?id=48572947)

The 2026 team lead added more. Perforce is expensive. The team lead recommends hosting it yourself for performance. Licenses are tied to the main server's IP address. That tie complicated restores from backup. The team lead wanted a better code review tool than Swarm. Another commenter defended Swarm as simple and good enough. That commenter agreed that running a Perforce server is hard. [HN on cost and hosting](https://news.ycombinator.com/item?id=48575595) · [HN defending Swarm](https://news.ycombinator.com/item?id=48576335)

### Configure Perforce for Unreal

Locking in Perforce is per file type. A 2025 commenter corrected a common belief. Perforce does not lock files on checkout by default. The file type must carry the exclusive lock modifier. Set it in the typemap. [HN on the typemap and locks](https://news.ycombinator.com/item?id=44258276)

```text
TypeMap:
    binary+l //....uasset
    binary+l //....umap
    binary+l //....fbx
    binary+l //....psd
    binary+l //....wav
    text //....ini
    text //....cpp
    text //....h
    text //....cs
    text //....uproject
    text //....uplugin
```

The `+l` modifier grants an exclusive lock on open. Exclusive locks on `.uasset` and `.umap` match how the editor expects to work. Epic's documentation shows a recommended typemap. Start from Epic's version for your engine release. Add your source art formats. [Unreal Engine docs on using Perforce](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-perforce-as-source-control-for-unreal-engine)

Keep generated folders out of the depot with a `.p4ignore` file.

```text
Binaries/
DerivedDataCache/
Intermediate/
Saved/
.vs/
*.sln
*.VC.db
```

`Binaries` is the exception that teams argue about. Teams that distribute editor binaries through Perforce check them in from the build farm. Teams that use Unreal Game Sync or installed builds keep them out. [Source builds and engine forks](15-source-builds-and-engine-forks.md) covers both channels.

Host Perforce close to the people who use it. A 2026 commenter who had worked at large publishers said they knew no AAA or AA studio that hosted Perforce in the cloud. Most installations start on a spare desktop and graduate to a server in a closet. Disk, memory and network bandwidth matter most. Perforce is latency sensitive. Every operation talks to the server. Studios with co-development partners use replicas for remote sites. Another commenter used Perforce's hosted offering at a small studio. That commenter found it rickety. Access required an Azure account. Changing triggers required a support ticket. [HN on hosting Perforce on premises](https://news.ycombinator.com/item?id=48576152) · [HN on Perforce's hosted offering](https://news.ycombinator.com/item?id=48573700)

## Git with LFS

Git with Large File Storage can work for Unreal. Experience splits along team size and project age.

Supporters exist. An indie studio founder ran a UE4 studio on Git LFS in 2021. The founder said a small team can do that. A 2024 game developer called a modern Git LFS workflow smooth. That developer pointed out that Git LFS supports file locking. A 2025 commenter said LFS handles locking as well as Perforce. The commenter thought Perforce's dominance owes much to momentum. The same commenter added that Unreal tooling built around Perforce is not tied to it for technical reasons. A 2024 commenter said Git is a first-class option in UE5 alongside Perforce. [HN from an indie on Git LFS](https://news.ycombinator.com/item?id=26775627) · [HN on smooth Git LFS](https://news.ycombinator.com/item?id=39091164) · [HN on LFS locking and momentum](https://news.ycombinator.com/item?id=42949455) · [HN on Git support in UE5](https://news.ycombinator.com/item?id=39091199)

Critics report problems that appear later in a project. One 2024 commenter called LFS a giant hack on top of Git. The commenter said most game developers in their circle moved back to Perforce or Subversion. Renaming and reorganizing folders deep into a project broke file history for that commenter. A 2026 commenter listed practical failures. An artist given an SSH clone URL hits terse errors because LFS wanted an HTTPS token. Locking feels bolted on. Developers push short-lived branch workflows onto artists who work in long-lived changesets. Another commenter disliked that LFS history cannot be pruned. Assets churn early in development and then settle. Hosted LFS keeps billing for every early revision. A third tried Git with LFS in both Unity and Unreal and called the result a disaster for that commenter's team. [HN calling LFS a hack](https://news.ycombinator.com/item?id=39092439) · [HN on LFS failure modes for artists](https://news.ycombinator.com/item?id=48576023) · [HN on LFS storage that never shrinks](https://news.ycombinator.com/item?id=48574148) · [HN on a failed Git LFS rollout](https://news.ycombinator.com/item?id=48574299)

The Unreal integration is the weakest link. As noted above, a developer called the Git plugin painfully unfinished. A 2026 commenter used Perforce's hosted service and said the Git LFS path had only unofficial support. Teams were on their own when things broke. Adaptive unity builds do not see Git working sets the same way. [HN on the unfinished Git plugin](https://news.ycombinator.com/item?id=48572497) · [HN on unofficial Git LFS support](https://news.ycombinator.com/item?id=48573700)

Scale tools help but add risk. The commenter with the 350 GB project said Microsoft's Git fork and Scalar get much closer to handling such repositories. They need more setup. Someone who uses plain Git against the same repository can cause damage. A vendor that builds a Git client for artists tested a 1 TB repository with 385,000 files on self-hosted GitLab. With sparse checkout of a 4 GB subset, status, add and commit each took under two seconds. Treat vendor benchmarks as a best case. [HN on Scalar and Microsoft's Git](https://news.ycombinator.com/item?id=39090598) · [HN from a Git client vendor on a 1 TB test](https://news.ycombinator.com/item?id=39668698)

If you choose Git, configure locking from the first commit.

```gitattributes
*.uasset filter=lfs diff=lfs merge=lfs -text lockable
*.umap   filter=lfs diff=lfs merge=lfs -text lockable
*.fbx    filter=lfs diff=lfs merge=lfs -text lockable
*.wav    filter=lfs diff=lfs merge=lfs -text lockable
*.png    filter=lfs diff=lfs merge=lfs -text lockable
```

The `lockable` attribute makes Git LFS check those files out read-only. A user must run `git lfs lock` before editing. Without the attribute, locks are advisory only. A 2026 commenter described advisory locking in practice. Advisory locking amounts to a Slack message asking others not to touch a file. [HN on advisory locking in Git](https://news.ycombinator.com/item?id=48578147)

## Unity Version Control (formerly Plastic SCM)

Plastic SCM was built with games in mind. Unity bought it and renamed it Unity Version Control. A 2022 commenter used Plastic with Unreal. The commenter said it handled binary files far better than Git LFS. Its dynamic workspaces gave sparse, file system level checkouts on Windows. A 2025 commenter did not enjoy Plastic. That commenter found Perforce acceptable by comparison. A 2026 commenter saw Unity Version Control as specialized for Unity workflows. [HN on Plastic with Unreal](https://news.ycombinator.com/item?id=31012744) · [HN preferring Perforce to Plastic](https://news.ycombinator.com/item?id=44919248) · [HN on Unity Version Control's focus](https://news.ycombinator.com/item?id=48633648)

A 2020 commenter gave a checklist for evaluating any alternative to Perforce. Check how it stores huge files. A distributed system cannot version them efficiently without something like LFS. Check that it locks binary files. Check storage pricing. A small storage allowance is nowhere near enough for a real game. Another commenter at the time recommended learning Perforce for UE4. Epic and thousands of other studios use it. [HN on evaluating Plastic](https://news.ycombinator.com/item?id=25292036) · [HN recommending Perforce for UE4](https://news.ycombinator.com/item?id=25294756)

## Diversion, Lore and other newcomers

Several newer systems target game teams directly. Diversion launched in 2024 as a cloud-native system aimed at non-coders and game studios. One of its founders described it in 2025 as version control used mainly by game developers. It handles large binary files and suits non-technical users. A game developer reviewing the 2024 launch wanted partial checkouts, on-premises hosting and file locking across branches. Locking across branches was marked as coming soon at the time. Another commenter noted that many studios keep source code on premises on purpose. [HN from Diversion on non-coders](https://news.ycombinator.com/item?id=39088725) · [HN from a Diversion founder in 2025](https://news.ycombinator.com/item?id=45095185) · [HN reviewing the Diversion launch](https://news.ycombinator.com/item?id=39091164) · [HN on trust and on-premises hosting](https://news.ycombinator.com/item?id=39092511)

Epic open-sourced Lore in 2026. According to its FAQ as quoted in the thread, Lore was formerly called Unreal Revision Control. It is the built-in version control in Unreal Editor for Fortnite. Internal Epic teams were adopting it progressively. Commenters with Unreal experience welcomed a challenger to Perforce. One expected Lore to get the first-class engine support that the Git plugin lacks. Another warned that artists will need a migration path that never asks them to touch a new client. That commenter suggested folding Lore into Unreal Game Sync. A Diversion founder evaluated Lore for two hours. The founder called it a solid beginning but not yet a complete product. Treat Lore as one to watch in UE 5.x at the time of writing. Check its status before planning a migration. [HN on Lore's origin](https://news.ycombinator.com/item?id=48573083) · [HN on Lore and engine support](https://news.ycombinator.com/item?id=48572497) · [HN on migrating artists](https://news.ycombinator.com/item?id=48580125) · [HN from a competitor evaluating Lore](https://news.ycombinator.com/item?id=48576626)

Subversion still appears in game studios. A 2025 commenter used Subversion for about eighteen years in teams of up to a hundred people. Working copies reached 150 GB. Everybody worked on trunk. Release branches never merged back. Another said Subversion handles a 150 GB working directory with many large Photoshop files without trouble. A 2026 commenter considered Perforce strictly better than Subversion. The commenter said cheaper studios try Subversion anyway. [HN on eighteen years of Subversion](https://news.ycombinator.com/item?id=43970815) · [HN on Subversion and large binaries](https://news.ycombinator.com/item?id=44921021) · [HN ranking Perforce over Subversion](https://news.ycombinator.com/item?id=48966633)

## Reduce lock contention with One File Per Actor

Exclusive locks solve merges. They create queues. A single `.umap` file that holds a whole level forces everyone who edits that level to wait. World Partition's One File Per Actor (OFPA) mode stores each placed actor in its own external file. Two designers can then move different actors in the same level at the same time. Each one locks only the actor files they touch. [Unreal Engine docs on One File Per Actor](https://dev.epicgames.com/documentation/en-us/unreal-engine/one-file-per-actor-in-unreal-engine)

OFPA changes the shape of the repository. A level that was one file becomes thousands of small files with hashed names. Changelists become harder to read in a generic client. Use the editor's own changelist and source control views to review actor changes. File counts grow fast. Plan server capacity and workspace views for that growth. Sublevels in older non-World Partition maps offer a coarser version of the same idea. They split a map by discipline, such as lighting, gameplay and audio. [Open worlds, streaming and memory](13-open-worlds-streaming-and-memory.md) covers World Partition.

The same principle applies to other assets. Split large Data Tables into several assets owned by different people. Prefer Data Assets per item over one table of all items when many designers edit them. Keep Blueprint graphs small enough that one person owns each one. Locks then match ownership.

## Git for code and Perforce for content

Some teams want Git for code review and branching while keeping Perforce for assets. The appeal is real. Programmers get pull requests. Artists keep the tool they know.

The split has costs. A 2025 commenter described the usual game setup. A single depot per product holds game code, art, build scripts, tools and engine code with project patches. Streams promote changes from development to staging to release. The benefit is consistency. Every teammate has the same folder structure. Ad hoc tools can rely on relative paths. A split repository loses that guarantee. A code change and the asset change it needs land in two systems. Nothing ties them together in history. [HN on one depot per product](https://news.ycombinator.com/item?id=44114154)

A split can still work under these conditions. The code changes rarely depend on matching asset changes. Build numbers or tags tie a Git commit to a Perforce changelist. The build farm syncs both at matching points. Adaptive unity and UGS precompiled binaries are less important to the team. In most other cases pick one system for everything. Teams on Perforce can use Swarm or another review tool for code. Teams on Git can enforce LFS locking for assets.

## Workspace setup

Give each person a workspace view that matches their role. An artist rarely needs engine source or source art for other departments. A programmer rarely needs raw Maya files. Narrow views cut sync time and disk use.

Plan for several workspaces per engineer. A 2024 commenter kept separate workspaces for daily development, for code review and for risky experiments. During one bug hunt the commenter needed dozens of workspaces synced to different changelists. The commenter moved the workspaces onto a ReFS volume with block deduplication and compression. Per-workspace disk use fell to about ten percent of the original. The commenter also put the derived data cache on the same volume. Windows Dev Drive offers similar features on recent Windows versions. [HN on ReFS and deduplicated workspaces](https://news.ycombinator.com/item?id=40781865)

Expect Windows to be the primary platform. A 2025 commenter said game development is de facto Windows only. Unreal and Perforce support Linux and macOS. Unreal Game Sync and console tools only work on Windows. A tools budget should include Windows build agents and Windows workstations even for teams that prefer Linux. [HN on Windows-only tooling](https://news.ycombinator.com/item?id=42641249)

Write down the editor's source control settings. Turn on automatic checkout on modification. Turn on prompts for checkout on save. Enable the changelist window. Agree on a convention for checking in redirectors and fixing them up. [Unreal Engine docs on source control](https://dev.epicgames.com/documentation/en-us/unreal-engine/source-control-in-unreal-engine)

## Cost

Licensing and hosting costs differ by tool and change often. Perforce has offered a small free tier. A 2020 commenter said it was free for up to five developers. Per-user licensing applies above that tier. Integration accounts count toward it. Commenters described Perforce as expensive at scale. One said Perforce knows it is the only game in town at AAA scale and charges for it. Git LFS on a hosted forge bills for storage and bandwidth. Early asset churn stays on the bill. Self-hosted Git avoids per-seat fees. Self-hosting adds the cost of running LFS storage and an artist-friendly client. Check current vendor pricing before you decide. [HN on Perforce's free tier in 2020](https://news.ycombinator.com/item?id=24649273) · [HN on Perforce pricing at AAA scale](https://news.ycombinator.com/item?id=44921901) · [HN on per-user licensing](https://news.ycombinator.com/item?id=48572947)

Count staff time as well. A commenter noted that teams beyond a few people often need a tools engineer to manage Perforce and fix it by hand. Any choice needs an owner. Budget part of one person's time for version control from the first month. [HN on needing a tools engineer for Perforce](https://news.ycombinator.com/item?id=48571302)

## Decision table

The table below is this handbook's synthesis of the reports above.

| Situation | Recommended choice | Reason |
|---|---|---|
| One to five people, mostly programmers, small asset volume | Git with LFS and `lockable` attributes, or Perforce's free tier | Either works. Git fits existing habits. |
| Team with several artists, World Partition levels, Unreal source build | Perforce with an exclusive lock typemap | Best editor support. Works with UGS, Horde and adaptive unity. |
| Team that must stay on Git for company policy | Git with LFS, enforced locks and a narrow sparse checkout | Plan for unofficial support and invest in artist tooling. |
| Team with co-development partners on other continents | Perforce with replicas or edge servers | Perforce is latency sensitive. |
| Team already invested in Unity Version Control | Evaluate locking and Unreal plugin quality on a real project first | Commenters saw it as Unity-focused. |
| Team curious about Lore or Diversion | Pilot on a side project | Both were young at the time of writing. |

## Review checklist

- Every binary asset type carries an exclusive lock in the typemap or a `lockable` attribute in Git.
- Generated folders are ignored. The team has decided explicitly whether `Binaries` is versioned.
- Large levels use World Partition with One File Per Actor or a sublevel split by discipline.
- Each role has a workspace view that excludes content it never edits.
- The server sits close to its users. Remote sites use replicas.
- Someone owns version control administration with time budgeted for it.
- Artists received a written fifteen-minute guide and a named person to ask for help.
- Licensing and storage costs were checked against current vendor pricing.
