# Licensing, royalties and the Epic ecosystem

[Back to the guide](index.md)

This chapter explains how Unreal Engine is licensed and how the terms affect engineering decisions. It covers the royalty model for games and the seat model for other industries. It covers source access through GitHub, the asset licenses on Fab and the risk of depending on one vendor. It contrasts Unreal with Unity and Godot.

This chapter is not legal advice. The author is not a lawyer. License terms change. Epic's license pages are the only authority. Several of Epic's pages could not be fetched when this chapter was written. Figures below come from Epic announcements quoted in HN threads, Epic's documentation and press coverage of Epic's announcements. Each figure is hedged where it could not be confirmed against the current agreement. Have counsel read the current [Unreal Engine EULA](https://www.unrealengine.com/en-US/eula/unreal) before you sign a publishing deal.

## The royalty model for games

The core rule for games has been stable since 2020. A product that incorporates Unreal Engine code owes Epic a 5% royalty on gross revenue. The first one million US dollars of lifetime gross revenue for each product is exempt. A commenter in 2020 quoted the publishing EULA of that time. The license was free to use. It incurred 5% royalties once a monetized product passed one million dollars of lifetime gross revenue. A 2025 commenter gave the same summary and called the model about as indie friendly as such a tool can be. [HN quoting the 2020 EULA](https://news.ycombinator.com/item?id=23168011) · [HN on the current royalty model](https://news.ycombinator.com/item?id=43570824)

The royalty applies per product. It does not apply per company. A studio with three games tracks three separate thresholds. A commenter in 2024 contrasted this with Unity. Unity's free tier depends on the revenue and funding of the whole team over the last twelve months. Unreal's threshold depends on the earnings of one product. [HN on per product thresholds](https://news.ycombinator.com/item?id=40925781)

The royalty is calculated on gross revenue. It is not calculated on what the store pays you. A 2014 commenter quoted Epic's FAQ of that time. A ten dollar sale on the App Store paid the developer seven dollars and still owed Epic fifty cents. Check the current EULA for the exact definition of gross revenue. The 2014 FAQ language is historical evidence. Treat the gross basis as the safe planning assumption. [HN quoting the 2014 FAQ on gross revenue](https://news.ycombinator.com/item?id=7432961)

Revenue from the Epic Games Store is treated differently. A 2023 commenter noted that Epic waives the Unreal royalty on sales through its own store. A 2026 commenter added a caution. The engine and the store are separate businesses. Most Unreal games still sell mainly through Steam. The store exemption reduces the royalty but does not remove it. [HN on the store exemption](https://news.ycombinator.com/item?id=37487770) · [HN on the engine and the store as separate businesses](https://news.ycombinator.com/item?id=50027153)

Epic added a further incentive in 2024. Press coverage of the Unreal Fest Seattle 2024 announcements described a program called Launch Everywhere with Epic. The program took effect on January 1, 2025. A game that launches on the Epic Games Store no later than on other stores pays 3.5% instead of 5% above the threshold. Coverage reported a parity requirement. The rate reportedly reverts to 5% if the game is later offered on another PC or Android store without an Epic store version. Coverage also reported that the program initially covered Windows, macOS and Android games. This chapter could not confirm the current program terms against Epic's own page. Read the program terms before you plan a release order around the lower rate. [Epic's Unreal Fest Seattle 2024 summary](https://www.unrealengine.com/en-US/blog/catch-up-on-the-big-news-from-unreal-fest-seattle-2024)

The EULA requires notice. A 2023 commenter quoted the license text. A product owes royalties only above the threshold provided the developer notifies Epic on time with the Release Form. In March 2025 Epic announced a royalty reporting system in its developer portal. Treat the release notice and the reporting schedule as deliverables. Put them on the release checklist next to the store submission. [HN quoting the Release Form requirement](https://news.ycombinator.com/item?id=37517189) · [Epic on the royalty reporting system](https://www.unrealengine.com/en-US/news/unreal-engines-improved-royalty-reporting-system)

## Worked royalty estimates

Run the numbers at three revenue levels before choosing an engine. The examples below use the 5% rate and the one million dollar threshold. They ignore the store exemption and the reduced rate. They also ignore taxes, refunds and currency. Treat them as planning estimates only.

A game earns 800,000 dollars in lifetime gross revenue. The game stays below the threshold. The royalty is zero.

A game earns three million dollars of gross revenue. One million is exempt. The royalty is 5% of two million. The royalty comes to 100,000 dollars.

A game earns forty million dollars of gross revenue. The royalty is 5% of thirty nine million. The royalty comes to 1.95 million dollars. At this level a custom license is worth a conversation with Epic.

```text
royalty = 0.05 * max(0, lifetime_gross - 1_000_000 - exempt_epic_store_gross)
```

Commenters ran similar sums during the Unity pricing episode of 2023. One compared a 25 dollar premium game. Unreal's royalty would take about 1.25 dollars per sale. Unity's proposed install fee would take about twenty cents. Another found that a 2 million dollar game would pay 50,000 dollars to Epic. A third ran the numbers at Microsoft's scale in 2026. A shooter that sells three million copies at full price would owe about ten million dollars. That figure exceeds the cost of a small engine team. Royalty cost is the strongest financial argument for in-house engines at the top of the market. [HN on royalty versus install fee per sale](https://news.ycombinator.com/item?id=37517881) · [HN on royalty at two million dollars](https://news.ycombinator.com/item?id=37488265) · [HN on royalty at Microsoft's scale](https://news.ycombinator.com/item?id=48822538)

Revenue from downloadable content and in-game purchases was a common question in 2014. A commenter asked whether a free game with ten dollar DLC packs would owe anything. Do not guess. Read the current definition of gross revenue in the EULA. Model every revenue stream your game has. Include subscriptions, season passes and platform advances such as subscription service deals. [HN asking about DLC in 2014](https://news.ycombinator.com/item?id=7430415)

## History of the terms

The terms changed in steps. Each step matters for teams that maintain older projects.

In March 2014 UE4 cost 19 dollars a month plus 5% of gross revenue. Subscribers who cancelled kept the versions they had downloaded. In March 2015 the subscription ended. The royalty then applied after the first 3,000 dollars per product per quarter. In May 2020 the threshold rose to one million dollars of lifetime gross revenue. The change applied back to January 2020. [HN on keeping versions after cancelling](https://news.ycombinator.com/item?id=7430490) · [HN on the 2015 change](https://news.ycombinator.com/item?id=9132922) · [HN on the 2020 change](https://news.ycombinator.com/item?id=23168011)

In October 2023 Epic announced seat pricing for companies outside games. The pricing arrived with UE 5.4 in 2024. The Launch Everywhere program followed on January 1, 2025. In 2026 search results reported an Epic update. From May 27, 2026, Unreal subscriptions reportedly no longer include Twinmotion and RealityScan. Search results also reported a 2026 EULA change log entry that merged two agreements. This chapter could not confirm either 2026 change against Epic's own pages. Check the [EULA change log](https://www.unrealengine.com/eula-change-log/unreal) before you rely on them.

Commenters often claim that Unreal license changes cannot apply retroactively. One 2023 commenter read the license as binding Epic to the terms of the version a team obtained. A team that stays on an old version would keep the old terms. That reading may be correct. The reading still comes from one commenter. Ask counsel to confirm the clause in your version of the EULA. Archive the EULA text that applied when you obtained each engine version. [HN on non-retroactive terms](https://news.ycombinator.com/item?id=37482106)

## Seat pricing for industries outside games

Film, television, architecture, automotive and simulation users paid nothing before 2024. The October 2023 announcement drew heated reactions. One commenter called the headline misleading. The change targeted large commercial users outside games. Another commenter thought the change made sense for companies that pay salaries for visualization work. A third worried about the boundary. That commenter asked how much interactivity turns a visualization into a game. [HN on the change targeting non-game users](https://news.ycombinator.com/item?id=37792645) · [HN on seats for salaried visualization work](https://news.ycombinator.com/item?id=37775550) · [HN on the boundary between game and visualization](https://news.ycombinator.com/item?id=37775789)

A 2024 commenter quoted Epic's announcement. A new seat based Unreal Subscription arrived with UE 5.4. The price was 1,850 dollars per seat. The price applied to companies with more than one million dollars of annual gross revenue that do not create games. Another commenter compared the price to an Autodesk Maya seat. A 2025 commenter repeated the 1,850 dollar figure. Press coverage of Epic's announcement reported that the seat price applies from UE 5.4 onward. The current price could not be confirmed against Epic's license page. Check the [Unreal Engine license page](https://www.unrealengine.com/en-US/license) for current figures. [HN quoting the seat price announcement](https://news.ycombinator.com/item?id=39681515) · [HN comparing seats to Maya](https://news.ycombinator.com/item?id=41518982) · [HN repeating the seat figure](https://news.ycombinator.com/item?id=43570824)

The seat model and the royalty model test different things. The royalty model tests the revenue of one product. The seat model tests the annual revenue of the company. A visualization firm with three million dollars of revenue needs seats even if its Unreal work earns little. A small game studio with a hit game pays royalties on that game alone. Classify each project before work starts. A training simulator sold to customers can look like a game, a product or a service. Get the classification in writing from Epic when the line is unclear.

## Source access through GitHub

Unreal Engine source is available but not open source. Commenters have made the distinction since 2015. Epic's documentation describes the steps. You link a GitHub account to your Epic account and accept the EULA. GitHub then sends an invitation to the EpicGames organization. The documentation states that private forks of the engine are tied to your GitHub account permissions. The documentation also describes the branches. The release branch tracks the current tested release. The main development branch may be unstable. [HN on source available versus open source](https://news.ycombinator.com/item?id=9133058) · [Unreal Engine docs on downloading source code](https://dev.epicgames.com/documentation/en-us/unreal-engine/downloading-source-code-in-unreal-engine)

Access is broad and fast. A 2025 commenter described the bar as about as low as it can be. You link accounts, click through the EULA and see nearly all the source. Console code under NDA stays hidden. Epic's commits appear in near real time. A 2023 commenter estimated about half a million users with access at the time. [HN on how easy source access is](https://news.ycombinator.com/item?id=43095606) · [HN on the number of users with access](https://news.ycombinator.com/item?id=37521433)

The license limits who may see your copy. A 2022 commenter summarized the main restriction. You may share engine source only with people who have also accepted the terms. A 2023 commenter quoted the EULA section on distribution outside a product. Licensed technology may leave a product only as the agreement expressly allows. A fork cannot change the license. A 2024 commenter added that modified engine code can ship inside a compiled product. The source modifications cannot be published openly on GitHub. Another commenter said public offerings of engine code go through Epic's marketplace and may be free. Verify that claim in the current EULA. [HN on sharing only with licensees](https://news.ycombinator.com/item?id=32391189) · [HN quoting the distribution clause](https://news.ycombinator.com/item?id=37521436) · [HN on shipping modified engine code](https://news.ycombinator.com/item?id=41469509) · [HN on public distribution through the marketplace](https://news.ycombinator.com/item?id=41469685)

A GitHub quirk creates a real leak risk. A 2024 commenter tells people never to fork the Unreal repository with GitHub's fork button. The commenter recommends a manual copy into a separate private repository instead. Private forks share a network with the upstream repository. The commenter described a case where someone pushed NDA console SDK files to a private fork. Commits in a fork network can remain reachable in ways that surprise their authors. Treat that advice as a security rule for your engine fork. [HN on never using the fork button for Unreal](https://news.ycombinator.com/item?id=41066733)

Set up an engine mirror like this. The commands below are a sketch. Adapt them to your hosting.

```bash
# Clone Epic's repository once, after linking accounts.
git clone --branch release https://github.com/EpicGames/UnrealEngine.git ue-source
cd ue-source

# Push to a private repository you own. Do not use GitHub's fork button.
git remote rename origin epic
git remote add studio git@your-git-host:studio/unreal-engine.git
git push studio release:studio/release-5.x

# Restrict access to people who have accepted the Unreal Engine EULA.
```

Keep a list of everyone with access to the mirror. Check that each person has accepted the EULA. Console platform code needs separate approval from each platform holder. Keep console extensions in a separate repository with its own access list. The [source builds chapter](15-source-builds-and-engine-forks.md) covers branch strategy for the mirror.

## Fab and Marketplace assets

Fab replaced the Unreal Marketplace as Epic's asset store. The Fab license page summarizes the Fab Standard License. The page states that the summary is not legally binding. The summary says you may use assets commercially and modify them inside your projects. You may distribute projects that incorporate the assets. You may use the assets with any compatible tools. Use is not limited to Unreal Engine. You may share assets with collaborators on the same project. You may not resell or give away the assets on a standalone basis. The page says the Personal and Professional tiers grant the same rights. A buyer who crosses the revenue threshold after purchase does not need to upgrade. Some listings use Creative Commons Attribution instead. Those listings follow the Creative Commons terms. [Fab license summary](https://www.fab.com/eula)

The engine restriction is a change from the old Marketplace. A 2023 commenter noted that Marketplace assets could then be used only in Unreal. If your project holds assets bought before Fab, check which license applies to each one. Do not assume old purchases moved to the new terms.

Asset stores shape the look of games. A 2023 commenter observed that top selling particles, sounds and props appear in many games with little change. Players learn to spot them. Another commenter said a healthy asset store is one of the main reasons solo developers pick an engine. Buy assets to save time on prototypes and background content. Customize anything that defines the game's identity. [HN on Marketplace assets limited to Unreal](https://news.ycombinator.com/item?id=38624102) · [HN on asset stores and sameness](https://news.ycombinator.com/item?id=36507917) · [HN on solo developers and asset stores](https://news.ycombinator.com/item?id=37514841)

Track every third party asset in a manifest. Record the source, the license, the purchase account, the date and the files that came from each asset. Record attribution text for Creative Commons assets. Store the manifest in version control next to the assets. Audit the manifest before each release. A missing record becomes a legal question during a publisher's due diligence.

```ini
; Content/ThirdParty/LICENSES.ini (one section per asset pack)
[FabAsset.ModularRuins]
Source=Fab
License=Fab Standard License
PurchasedBy=studio-account@example.com
PurchaseDate=2026-03-14
Paths=/Game/ThirdParty/ModularRuins
Attribution=

[CCAsset.ForestAmbience]
Source=Fab
License=CC-BY-4.0
Paths=/Game/ThirdParty/Audio/ForestAmbience
Attribution=Forest Ambience by Example Author, CC BY 4.0
```

MetaHuman has its own license. Press coverage of the UE 5.6 release in June 2025 reported a change. MetaHuman characters may now be used in other engines and creative tools. Check the current terms on the [MetaHuman license page](https://www.metahuman.com/en-US/license) before you use MetaHumans outside Unreal.

## Custom licenses and other terms

Epic has offered custom licenses since 2014. A commenter in the 2014 launch thread linked the custom licensing page. Large studios negotiate terms such as a flat fee or a different royalty. A 2026 commenter described the general dynamic of royalty models. Any customer with high volume wants to shed the royalty. The customer negotiates or replaces the component. For UE3 a source license cost a fee in the high six figures. Today the starting point is the royalty. A custom deal is a negotiation from that baseline. [HN on custom licensing in 2014](https://news.ycombinator.com/item?id=7430123) · [HN on high volume customers and royalties](https://news.ycombinator.com/item?id=47327976) · [HN on the UE3 source license fee](https://news.ycombinator.com/item?id=7430359) · [Epic's custom licensing page](https://www.unrealengine.com/en-US/custom-licensing)

Some terms surprise teams. A 2026 commenter reported learning at an Unreal technical advisory board that showing the Unreal logo at startup requires Epic's permission. The default project splash screen is meant to be replaced. Epic reportedly does not enforce the point. Read the trademark section of the EULA and the brand guidelines before you ship a splash screen. [HN on the Unreal logo at startup](https://news.ycombinator.com/item?id=50027153)

Other platforms can change the royalty arithmetic. Meta's developer documentation describes an arrangement for Unreal games sold on the Meta Horizon Store. The first five million dollars of revenue from that store is reportedly royalty free. Look for platform deals of this kind before you model the royalty. [Meta's Unreal license note](https://developers.meta.com/vr/documentation/unreal/unreal-oculus-license/)

## Platform dependence and vendor risk

Every engine choice is a bet on a vendor. The Apple and Epic dispute of 2020 showed how a vendor's other business can reach engine users. Apple removed Fortnite from the App Store. Apple then told Epic it would terminate Epic's developer accounts. Commenters split on what that meant for Unreal users. One commenter explained that Epic needs Apple's developer tools, betas and documentation to keep the engine current on iOS and macOS. Another pointed out that Fortnite and Unreal Engine sat under different Epic legal entities with separate Apple accounts. A third said Apple never threatened the accounts of developers who used Unreal. The threat was to Epic's own access to betas and tools. The court ordered Apple not to cut off the engine side. [HN on why Epic needs Apple's tools](https://news.ycombinator.com/item?id=24269536) · [HN on Epic's separate legal entities](https://news.ycombinator.com/item?id=24269589) · [HN on what Apple threatened](https://news.ycombinator.com/item?id=24275939) · [HN on the court order](https://news.ycombinator.com/item?id=24269351)

The lesson for engine users is about indirect risk. A developer in 2020 said they would think twice about Unreal. The company that builds a foundational component was at war with a major platform. The goals of Epic the publisher and Epic the engine vendor did not align. Another commenter noted that the practical impact was small for most teams. Few Unreal games then targeted iOS. Weigh this risk by your platform mix. A mobile first studio has more exposure than a console studio. [HN on thinking twice about Unreal](https://news.ycombinator.com/item?id=24253981) · [HN on Unreal's small iOS footprint](https://news.ycombinator.com/item?id=24253916)

Pricing risk is the second form of vendor risk. The Unity episode of 2023 made pricing risk concrete. A commenter compared the moment to other platforms that squeezed their users. Lock-in and governance matter. Others argued that Epic is unlikely to follow Unity. Epic is privately held. Epic courts developers with its store. A revenue share already earns Epic money from hits. One commenter pointed out that Fortnite revenue dwarfs royalties from even ten blockbuster games. Others stayed wary. A 2026 commenter hoped that Epic's layoffs of more than a thousand staff would not lead to Unity style licensing. [HN on lock-in and governance](https://news.ycombinator.com/item?id=37510745) · [HN on why Epic differs from Unity](https://news.ycombinator.com/item?id=37523916) · [HN on Fortnite revenue and royalties](https://news.ycombinator.com/item?id=37511544) · [HN on Epic's 2026 layoffs](https://news.ycombinator.com/item?id=47504096)

Reduce vendor risk with concrete steps. The list below is my synthesis.

- Archive the installer or source tag and the EULA text for every engine version you ship.
- Keep the build working from your own engine mirror. Do not depend on the launcher for release builds.
- Keep gameplay rules and data formats in plain C++ modules and data tables. That structure keeps the game logic portable.
- Record every Epic online service the game uses. Plan how the game behaves if a service stops.
- Re-read the license at each engine upgrade. Note any change in the upgrade log.

## Contrast with Unity and Godot

Unity uses seats instead of royalties. Unity cancelled the Runtime Fee in September 2024. Unity's announcement said Unity Personal stays free. The revenue and funding ceiling for Personal rose to 200,000 dollars. Unity Pro rose to 2,200 dollars per seat per year. Pro is required above 200,000 dollars of annual revenue and funding. Unity's announcement said the cancellation applied to games customers. A 2023 commenter noted that Unity source access costs extra. A medium company can afford the fee. Unreal includes source for everyone. [Unity on cancelling the Runtime Fee](https://unity.com/blog/unity-is-canceling-the-runtime-fee) · [HN on the cost of Unity source access](https://news.ycombinator.com/item?id=37527427)

The two models favor different businesses. A seat model is cheap for a small team with a hit. A royalty model is cheap for a large team with a modest seller. A 2022 commenter made the strategic point. A percentage of revenue can mean millions of dollars. A seat fee is a predictable operating cost. The companies that commenter worked for chose Unity for cost and hiring reasons. [HN on royalty versus seat cost](https://news.ycombinator.com/item?id=31064980)

Godot uses the MIT license. No royalty applies. No seat fee applies. Source is public. The cost moves elsewhere. Console ports of Godot games usually depend on third party porting companies. Some publishers prefer engines their staff already know. A 2023 commenter in the Unity aftermath argued that moving from Unity to Unreal only swaps one corporation for another. The commenter suggested funding Godot while keeping projects as engine agnostic as possible. [HN from a studio co-founder on publishers and Godot](https://news.ycombinator.com/item?id=39105815) · [HN on funding Godot](https://news.ycombinator.com/item?id=37518519)

## Publishing your own code next to the engine

Studios often want to open source a tool, a plugin or a whole game. The engine license shapes what you can publish. Your own code belongs to you. Engine code belongs to Epic. A plugin that contains only your code can carry your own license. A plugin that copies engine source into its folder cannot be published openly. The same rule applies to a patch file that contains large engine excerpts. Review each public repository for copied engine code before release. This guidance is my synthesis of the sharing rules above. Confirm the boundary with counsel for anything you plan to sell.

The 2022 commenter on source available licenses made a related point. Unreal shows that a source available license can let licensees view, modify and share fixes with each other. Such licenses are bespoke. A file header that says "MIT" does not make engine code MIT. Keep your own modules in separate folders with clear headers. Keep engine changes in the engine mirror. That separation makes the licensing of each file obvious. [HN on bespoke source available licenses](https://news.ycombinator.com/item?id=30533050)

Game code that ships in a mod kit raises the same question. A mod kit usually ships the editor and some engine headers. Treat a mod kit as a separate distribution under the EULA. Ask Epic in writing before you ship one. Keep the answer with the archived EULA for that engine version. The [patching and mod support](19-patching-dlc-and-mod-support.md) chapter covers the technical side.

## Tabletop exercise: a licensing review before launch

Run this exercise with a producer, a lead engineer and someone from finance. Use a real project if you can.

The scenario starts eight weeks before launch. The game will release on Steam, the Epic Games Store and two consoles. A season pass follows three months later. The game uses a Fab environment pack, two Creative Commons sound packs and a modified engine. The team plans to publish its build tools on GitHub.

Work through five questions. First, which revenue streams count toward the threshold? List the base game, the season pass and any platform advance. Second, which release order would qualify for a reduced rate? Check the current program terms. Third, does every third party asset appear in the manifest with its license? Find the attribution text for the Creative Commons packs. Fourth, does the public build tools repository contain any engine source? Search the repository for engine copyright headers. Fifth, who files the Release Form and who owns the royalty report each quarter? Write a name next to each task.

A team that cannot answer one of the five questions has found its first launch risk. Fix that risk before the store pages go live.

## Compliance checklist

- The project records which agreement applies: the game royalty terms or the seat subscription.
- The release checklist includes the Release Form notice to Epic.
- Finance has a quarterly task to report revenue and pay royalties above the threshold.
- The revenue model lists every stream and the EULA clause that covers it.
- The engine mirror is a manual copy in a private repository with an access list of EULA signers.
- Console extensions live in a separate repository with platform approvals on file.
- The third party asset manifest covers every asset pack with its license and attribution.
- The splash screen and marketing material follow Epic's trademark rules.
- The EULA text for each shipped engine version is archived.
- Counsel has reviewed the current EULA before the publishing contract is signed.
