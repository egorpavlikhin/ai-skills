# PaaS versus self-managed platforms

[Back to the guide](index.md)

A platform as a service (PaaS) takes your code or your container image and runs it. You get deploys from a `git push`, TLS certificates, logs, scaling knobs and usually a managed database. You give up control and you pay a markup on the hardware. This chapter covers the Heroku lineage and where Heroku stands at the end of 2026. It covers the current managed field: Fly.io, Render, Railway, Vercel and Netlify. It covers the pricing surprises that push teams off those platforms. It covers the self-hosted PaaS tools that sit in between, such as Coolify, Dokku, Dokploy and Kamal. It ends with managed databases. They are often the real reason teams stay on a PaaS. Read [When not to use Kubernetes](18-when-not-to-use-kubernetes.md) for the simpler runtimes this chapter assumes. Read [Leaving the cloud](20-leaving-the-cloud.md) for the step past self-hosted PaaS. Read [Cloud cost management](31-cloud-cost-management.md) for the billing mechanics behind the surprises.

## What a PaaS actually sells

A PaaS sells the absence of work. Someone else patches the operating system. Someone else renews certificates. Someone else wires the load balancer to the health check. Someone else gets paged when a host dies. Your team writes the app and pushes it.

The list of work is longer than it looks. An October 2025 commenter listed what a plain Linux server needs before it can serve an app. The list covered the operating system, server authentication, the app itself, systemd jobs, a reverse proxy, code deployment, certificate management and monitoring. On a PaaS all of that collapses into one push. The same commenter still preferred a server for its flexibility. They wanted the server experience to feel more like the PaaS one. [HN on what a PaaS replaces](https://news.ycombinator.com/item?id=45661828)

A PaaS does not take responsibility for your application. A December 2025 commenter pointed out that cloud and PaaS providers only own the infrastructure you rent. They will not make your app survive a slow network or a database failover. Your team still wakes up at 3am when the app cannot reconnect. [HN on what the provider will not fix](https://news.ycombinator.com/item?id=46337425)

The price follows the value of the removed work. An October 2025 commenter argued that Heroku prices against the headcount it lets you avoid. A bill well under one engineer's monthly cost is not interesting to such a vendor. Small customers pay a premium that only makes sense if it replaces staff. [HN on PaaS pricing against headcount](https://news.ycombinator.com/item?id=45663308)

## The Heroku lineage and where Heroku stands now

Heroku defined the category. It made `git push` a deploy. It popularized buildpacks, the Procfile and the twelve-factor app. Most of the platforms in this chapter describe themselves against Heroku.

The usual story is that Salesforce bought Heroku in 2010 and let it rot. Two February 2026 commenters disputed that story. One said most of Heroku's best years came after the acquisition. Salesforce funded the growth and only later pulled support away. [HN on the Heroku acquisition timeline](https://news.ycombinator.com/item?id=46918381) A former Heroku engineer gave a more detailed account. Their first day at Heroku was the day the acquisition closed. They described rapid growth after the multi-language runtime launched in 2011. Tech debt and scaling problems followed by 2012. Two us-east-1 outages two weeks apart hit the platform hard. Reliability work took over and the company went roughly 18 months without a major launch. That engineer saw the product as stalled by 2014. [HN from a former Heroku engineer](https://news.ycombinator.com/item?id=46919556)

On February 6, 2026, Heroku published "An Update on Heroku". The post said Heroku was moving to a sustaining engineering model focused on stability, security, reliability and support. New Enterprise Account contracts would only be available in limited cases. The post was updated on December 4, 2026. The update says nothing changes for existing Enterprise contracts or for credit card customers. Heroku is still open to new self-service customers. The update lists work shipped since February. The list includes Heroku Postgres Advanced, Cloud Native Buildpacks for Cedar runtimes, static app support and fine-grained access control. [Heroku on its status, updated December 4, 2026](https://www.heroku.com/blog/an-update-on-heroku/)

Customers read the February post in different ways. One commenter had been a Heroku customer for about 18 years. They had cycled through about seven account managers in two years. They called enterprise Heroku dead. They began trials of Railway and Northflank with nine months left on their contract. [HN from a long-time Heroku enterprise customer](https://news.ycombinator.com/item?id=46984712) Another commenter had signed an enterprise deal a week before the announcement. That commenter planned to stay. Their reasons were tied to Salesforce. Heroku Connect exposes Salesforce data as a Postgres endpoint. AppLink lets Salesforce call apps on Heroku. The deal also sits under the Salesforce master contract. [HN from a customer who is staying on Heroku](https://news.ycombinator.com/item?id=46986416) A third commenter read the phrase about no new features as the end of the product in all but name. [HN reading the sustaining model as decline](https://news.ycombinator.com/item?id=46984201)

The handbook's recommendation: treat Heroku in December 2026 as a stable platform with a short roadmap. Staying is reasonable if your app is tied to Salesforce or if the bill is small relative to your team. Plan an exit path anyway. Keep your build reproducible with a Dockerfile or a Cloud Native Buildpack. Keep data in a database you can dump and restore elsewhere.

## The current managed field

The platforms below are the common destinations for teams leaving Heroku. Each has a different shape. Prices change often. Every price here is as stated on the vendor's pricing page in December 2026.

**Fly.io** runs your container as Firecracker microVMs in many regions. Compute is cheap. A long-running complaint was that Fly lacked a managed database. A May 2025 commenter chose Render instead because they knew they needed Postgres. [HN on Fly.io lacking managed Postgres](https://news.ycombinator.com/item?id=44046285) Fly.io now documents Managed Postgres with backups and high availability on all plans. The cheapest Developer plan is listed at $4 a month for a shared CPU with 256 MB of memory. [Fly.io Managed Postgres docs](https://docs.fly.io/mpg) A February 2026 commenter still found Fly's managed databases expensive relative to its compute. [HN on Fly.io database pricing](https://news.ycombinator.com/item?id=46918841)

**Render** is the closest to a Heroku clone. It offers web services, workers, cron jobs and managed Postgres. A January 2025 commenter moved to Render after a decade on Heroku. They cited Heroku downtime, poor status page updates and a months-long break in GitHub deploys. [HN on moving from Heroku to Render](https://news.ycombinator.com/item?id=42833148)

**Railway** prices by resource usage with a monthly minimum. The pricing page lists a Hobby plan at a $5 minimum and a Pro plan at a $20 minimum. Each includes that amount as usage credit. [Railway pricing](https://railway.com/pricing) Railway says it runs its own hardware to protect margins. A Railway employee said in February 2026 that Heroku's thin margins helped kill it. [HN from Railway on running its own metal](https://news.ycombinator.com/item?id=46966562)

**Vercel** and **Netlify** focus on frontend frameworks and serverless functions. Vercel's Pro plan includes $20 of monthly usage credit. New Pro teams get a default on-demand budget of $200. Vercel says it stops usage at a hard spend limit if you set one. [Vercel pricing](https://vercel.com/pricing) Netlify moved to credit-based plans. Deploys, compute, bandwidth and requests each draw from one monthly credit pool. [Netlify pricing](https://www.netlify.com/pricing/)

Reliability and security incidents shaped the 2026 discussion. Railway had a global outage in February 2026. One commenter saw a third of their services get SIGTERM while the dashboard still showed them as online. [HN on the February 2026 Railway outage](https://news.ycombinator.com/item?id=46977355) In March 2026 a Railway CDN change cached responses that should not have been cached. A commenter criticized the production change and the slow notice to customers. [HN on the March 2026 Railway caching incident](https://news.ycombinator.com/item?id=47584208) An October 2026 commenter said customers called them because they could see other people's accounts. That team moved its large projects off Railway. [HN on leaving Railway after the caching incident](https://news.ycombinator.com/item?id=50206664) In May 2026 Google Cloud blocked Railway's account. Railway's status page said some services were unavailable while access was restored. [HN quoting the Railway status page](https://news.ycombinator.com/item?id=48201255) Commenters were surprised that Railway still depended on Google Cloud for part of its platform. [HN on Railway's dependency on Google Cloud](https://news.ycombinator.com/item?id=48201771)

Vercel had a security incident in April 2026. An attacker used a compromised Google Workspace account to sign in to a customer's Vercel console. The attacker then read environment variables that were not marked as sensitive. [HN on the Vercel environment variable exposure](https://news.ycombinator.com/item?id=47853416) A Railway user in April 2026 let an AI agent use a token that had been created for domain management. The token could also delete volumes. Commenters pointed out that Railway tokens had no scoping. A token made for any purpose was effectively root. [HN on unscoped Railway tokens](https://news.ycombinator.com/item?id=47913358) In October 2026 Northflank disclosed a breach. A commenter asked what a team should do if neither PaaS vendors nor self-hosting felt safe. [HN on the Northflank breach](https://news.ycombinator.com/item?id=50305644)

The lesson is not that one vendor is bad. A PaaS puts many customers behind one control plane. Its token model, caching layer and cloud account join your security boundary. Before you commit, check token scoping, write-only secrets, the vendor's upstream provider and its last incident report. See [Configuration and secrets](15-configuration-and-secrets.md) for secret handling that survives a console compromise.

## Where the pricing surprises come from

PaaS bills surprise people in three ways. Bandwidth is priced far above its cost. Usage meters multiply with traffic you did not invite. List prices for compute buy much less hardware than a server would.

The best-known case is the February 2024 thread about a $104,000 Netlify bill for a static site under a traffic attack. A commenter compared the cost to Hetzner. Hetzner included 20 TB with a VM and charged about 1.19 euros per extra TB at the time. The same traffic would have cost about 50 euros extra there. [HN comparing the Netlify bill to Hetzner traffic](https://news.ycombinator.com/item?id=39521357) An April 2024 commenter estimated bandwidth on Vercel and Netlify at 40 to 50 times the price of most cloud providers. [HN on Vercel and Netlify bandwidth markup](https://news.ycombinator.com/item?id=39911785)

AI crawlers made usage meters worse. In April 2025 a site owner described Vercel image optimization costs driven by LLM bots. A Vercel employee replied that spend limits had worked. They agreed the firewall rule to block AI crawlers was not easy to find. [HN from Vercel on crawler costs](https://news.ycombinator.com/item?id=43687755) In February 2026 Vercel's CEO offered to cover a hosting bill of about $50,000 for the Jmail site. A commenter guessed the same traffic would cost far less on Railway or Render with a CDN in front. They also said Vercel's pricing was too convoluted to compare. [HN on comparing the Jmail bill](https://news.ycombinator.com/item?id=46960807)

Compute markups grow with the app. An October 2025 thread covered a team that replaced a $3,000 monthly Heroku bill with a $55 server. A commenter cited a Rails performance consultant who put Heroku at 25 to 50 times the price for the performance. [HN on Heroku price for performance](https://news.ycombinator.com/item?id=45662112) A May 2026 commenter described the newer platforms as built for lock-in. The bill arrives once modest traffic means you are too invested to move. [HN on PaaS lock-in economics](https://news.ycombinator.com/item?id=47971397) A November 2024 commenter warned that venture-funded hosts follow the same arc. Cheap entry comes first. Price rises and backlash come later. [HN on the VC-funded hosting cycle](https://news.ycombinator.com/item?id=42037205)

The handbook's recommendation: before you pick a PaaS, model three bills. Model the bill at today's traffic. Model it at ten times today's traffic. Model it during a bot flood. Turn on hard spend limits where the platform offers them. Put a CDN with a fixed bandwidth price in front of anything public.

## Self-hosted PaaS: the middle ground

Self-hosted PaaS tools give you the push-to-deploy flow on servers you rent. You pay for the servers and your own time. The tools differ in how much they hide.

**Dokku** is the oldest. It is a set of shell scripts and plugins around Docker that accepts buildpacks, Dockerfiles and images. It mimics the Heroku CLI. Its maintainer said in September 2026 that Dokku can use k3s as a scheduler. The k3s mode uses Helm underneath. Users can leave Dokku and keep running on plain Kubernetes. [HN from the Dokku maintainer on k3s](https://news.ycombinator.com/item?id=49592887) One former Heroku enterprise customer moved to a k3s-backed Dokku on Hetzner in late 2025. They called it much cheaper and still robust. [HN on Dokku with k3s on Hetzner](https://news.ycombinator.com/item?id=46915338)

**Coolify** adds a web dashboard on top of Docker and Traefik. A Hack Club staffer ran over 100 services on it in April 2025. They advised thinking of Coolify as a GUI for Docker. They did not treat it as a fully managed platform. Their caveat was the lack of zero-downtime deploys. [HN on running 100 services on Coolify](https://news.ycombinator.com/item?id=43592458) Another April 2025 user left Coolify for the same reason. In-flight requests died during deploys. That user pointed to Kamal or Dokku for zero-downtime deploys. [HN on Coolify killing in-flight requests](https://news.ycombinator.com/item?id=43589794) An April 2026 commenter compared several tools. They found Dokploy had the best experience for apps and databases. They disliked that OIDC and audit logs needed a paid license. They also recalled a breaking Coolify bug related to Traefik. [HN comparing Dokploy and Coolify](https://news.ycombinator.com/item?id=47876352)

**Kamal** comes from 37signals. Kamal is not a dashboard. It is a command-line tool that builds an image, pushes it and swaps containers behind kamal-proxy with a health check. Kamal 2 is the current major version. The latest release on GitHub as of December 2026 is v2.12.0 from June 2026. [Kamal releases](https://github.com/basecamp/kamal/releases)

Two warnings apply to every tool in this group. First, you can end up running a platform instead of an app. An October 2025 commenter said homebrew PaaS setups shift your effort from the app to the PaaS as complexity grows. [HN on managing the PaaS instead of the app](https://news.ycombinator.com/item?id=45662364) Second, the self-hosted tool replaces the deploy flow. It does not replace the operations team behind Heroku. A February 2026 commenter said self-hosting defeats the point of a PaaS for the audience Heroku attracted. [HN on self-hosting defeating the PaaS purpose](https://news.ycombinator.com/item?id=46920030) Backups are the clearest gap. A 2024 thread on Dokku debated whether a general tool can back up arbitrary services correctly. One commenter argued that each attached service knows its own backup steps. Postgres needs a dump. A directory of files needs a snapshot. [HN on per-service backups in Dokku](https://news.ycombinator.com/item?id=41604172)

## Worked example: a Kamal 2 deployment

The example below deploys a web role and a job role to rented servers. It runs Postgres as a Kamal accessory on a separate host. The values are fake. The proxy keys follow the Kamal proxy documentation. Secrets are listed by name and resolved from `.kamal/secrets` at deploy time.

```yaml
service: billing
image: example-org/billing

servers:
  web:
    - 203.0.113.10
    - 203.0.113.11
  job:
    hosts:
      - 203.0.113.12
    cmd: bin/jobs

proxy:
  host: billing.example.com
  app_port: 3000
  ssl: true
  healthcheck:
    path: /up
    interval: 3

registry:
  server: registry.example.internal
  username: deploy
  password:
    - KAMAL_REGISTRY_PASSWORD

builder:
  arch: amd64

env:
  clear:
    DB_HOST: 203.0.113.20
  secret:
    - DATABASE_PASSWORD

accessories:
  db:
    image: postgres:17
    host: 203.0.113.20
    port: "127.0.0.1:5432:5432"
    env:
      secret:
        - POSTGRES_PASSWORD
    directories:
      - pgdata:/var/lib/postgresql/data
```

Three design choices matter here. Two web hosts let one host fail or reboot without an outage. The `/up` health check gates traffic during the container swap. The database port binds to localhost on its own host. Nothing on the public internet can reach Postgres directly. In a real setup you put a private network between the app hosts and the database host.

The example also shows what Kamal does not do. Nothing here backs up `pgdata`, replaces a failed database host or alerts you. Add a nightly `pg_dump` to another provider, a weekly restore test and an external uptime check. Without them you have a deploy tool and no platform.

## Managed databases are the real decision

Many teams that leave a PaaS for compute keep a managed database. A February 2026 commenter explained why. They once watched a $10,000 server lose two RAID drives and then the RAID controller. The restore failed. A departed sysadmin had lied about the backups. Their point was that self-hosted databases test the happy path every day. They test disaster recovery only every five to ten years. Most of a managed database fee pays for recovery that works. They recommended a reputable managed database until you can afford a full-time database administrator. [HN on why managed databases earn their fee](https://news.ycombinator.com/item?id=47087197)

Managed databases still have limits. A June 2024 commenter was moving from Heroku Postgres to Crunchy Data. Heroku's next storage tier would have doubled their bill to go from 1.5 TB to 2 TB. They also measured Crunchy as about three times faster. Logical replication was not available on Heroku at the time. [HN on leaving Heroku Postgres](https://news.ycombinator.com/item?id=40540898) Heroku's December 2026 update now lists Heroku Postgres Advanced and managed logical replication support for it. [Heroku on its status, updated December 4, 2026](https://www.heroku.com/blog/an-update-on-heroku/)

A November 2024 commenter described a common exit sequence. Their team moved Heroku Redis and Postgres to dedicated providers first. Add-ons went next. Background workers moved to Render with almost no downtime. Web servers were last. [HN on moving off Heroku piece by piece](https://news.ycombinator.com/item?id=42037045)

The handbook's recommendation: decide the database separately from the compute. A managed database from a database specialist plus cheap compute is often the best of both. Check four things in any managed offer. Check point-in-time recovery and how far back it goes. Check whether you can take a logical dump and leave. Check the price jump at the next storage tier. Check whether failover is automatic and how long it takes.

## Decision table

| Situation | Reasonable choice | Why |
|---|---|---|
| Prototype or side project, no ops skills on the team | Managed PaaS with a hard spend limit | Time to first deploy dominates. The bill is small. |
| Small product team, steady traffic, bill below one engineer's monthly cost | Managed PaaS or container platform | The markup buys staff time you do not have. |
| Bill above one engineer's monthly cost, someone comfortable with Linux | Self-hosted PaaS or Kamal on rented servers, managed database | Savings pay for the ops time. The database risk stays with a specialist. |
| Heavy public bandwidth or bot-prone pages | Fixed-price CDN in front of anything | Per-GB bandwidth on a PaaS is the largest surprise. |
| Compliance needs audit logs and scoped access | PaaS that deploys into your own cloud account, or your own platform | Shared control planes and unscoped tokens widen the blast radius. |
| App tightly tied to Salesforce data | Heroku | Heroku Connect and AppLink have no direct substitute. |

## Where practitioners disagree

**Startup PaaS versus big cloud container services.** A February 2026 commenter said to avoid Fly, Railway and Render for production. They reported show-stopper bugs at reasonable scale. They found Google Cloud Run just as easy with more control over traffic and rollout. [HN on avoiding startup PaaS for production](https://news.ycombinator.com/item?id=46968032) A January 2026 commenter took a broader view. A small shop running one monolith needs no dedicated DevOps or SRE staff. They should pick any container platform, add alerting and pay the bill. [HN on small shops and container platforms](https://news.ycombinator.com/item?id=46762846) Choose the hyperscaler container service when you need traffic controls, compliance attestations or a vendor that will not disappear. Choose a startup PaaS when developer experience and speed matter more. That choice fits when you can move within a few weeks.

**Self-hosted PaaS as a real alternative.** One April 2025 commenter said a self-hosted alternative to Heroku, Netlify or Vercel is by definition not an alternative. [HN on what counts as an alternative](https://news.ycombinator.com/item?id=43593689) Teams running Coolify or Dokku in production disagree. Self-hosting is reasonable when one person owns the servers and has time budgeted for the role. It is not reasonable when the plan assumes the servers will look after themselves.

**Whether the PaaS business model can last.** Railway says owning hardware protects its margins. Skeptics point to the Heroku arc and expect every venture-funded host to raise prices. Both can be true. The handbook's synthesis: keep your exit cost low on any PaaS. Then the vendor's future matters less.

## Failure walkthrough: your PaaS goes dark

A Tuesday morning starts with alerts. Your app returns errors. The PaaS status page says the provider lost access to its upstream cloud account. Your dashboard says your services are online. They are not.

1. Confirm from outside. Use an external uptime check or a plain `curl` from a laptop. Do not trust the vendor dashboard. The February 2026 Railway outage showed services as online while they were shut down.
2. Decide on waiting versus moving within 30 minutes. Base the decision on your exit cost. A Dockerfile, a recent database dump and DNS you control make a move possible in hours. Any missing piece forces you to wait.
3. If you move, bring up the image on a prepared fallback. That can be a single VM with Kamal or Docker Compose. Restore the latest dump. Point DNS at the fallback with a short TTL. Put the app in read-only mode if the dump is older than your tolerance for lost writes.
4. After recovery, write the postmortem. Record how old the dump was. Record how long DNS took to move. Record which secrets lived only in the vendor dashboard. See [Incident response and postmortems](25-incident-response-and-postmortems.md).

The preparation is cheap. The checklist below lists it.

## Checklist

- The build produces a standard OCI image or a Cloud Native Buildpack image that runs elsewhere.
- Hard spend limits and budget alerts are on. A fixed-price CDN fronts public assets.
- You modeled the bill at current traffic, at ten times current traffic and during a bot flood.
- API tokens are scoped to one project and one operation where the platform allows it.
- Secrets are marked sensitive or write-only. A copy lives in your own secret store.
- The database has point-in-time recovery. You took a logical dump and restored it this quarter.
- DNS is at a registrar you control with a short TTL.
- A self-hosted PaaS has a named owner, backups for every attached service and an external uptime check.
- You know the vendor's last incident and how it communicated.
