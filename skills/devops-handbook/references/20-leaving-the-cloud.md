# Leaving the cloud

[Back to the guide](index.md)

Cloud repatriation means moving workloads from a hyperscaler to hardware you rent, colocate or own. The debate is old. It got sharper from 2022 to 2026. 37signals published its exit numbers. Hardware density kept rising. Cloud bills kept surprising people. This chapter covers the main case studies and the costs each side tends to hide. It gives conditions under which each choice is reasonable. It ends with a worked cost model and a phased migration path. Cloud versus on-premises is one of the central disagreements in this handbook. The chapter does not pick a winner. Read [PaaS versus self-managed platforms](19-paas-versus-self-managed.md) for the smaller step of leaving a PaaS. Read [Cloud cost management](31-cloud-cost-management.md) for the case where you stay and cut the bill. Read [Disaster recovery and backups](27-disaster-recovery-and-backups.md) before you move any data.

## The 37signals case in numbers

37signals runs Basecamp and HEY. In October 2022 its CTO wrote "Why we're leaving the cloud". The post argued that the cloud excels at two ends of the spectrum. One end is a simple app with little traffic. The other end is wildly irregular load. Basecamp fit neither. The post called renting computers mostly a bad deal for medium-sized companies with stable growth. It also said the promised savings in operations staff never came. [37signals on why it left the cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0)

In February 2023 the company published the math. It spent $3.2 million on cloud in 2022. Just under $1 million of that went to S3. The plan was to replace the remaining $2.3 million of compute, database and search with about $600,000 of Dell servers. The servers would go in eight existing racks at a colocation provider. The racks cost about $60,000 a month. Amortized over five years, the total came to about $840,000 a year. The post projected $7 million saved over five years without growing the operations team. It also mentioned a detour with an enterprise Kubernetes provider before the team built its own tools. [37signals on the projected savings](https://world.hey.com/dhh/we-stand-to-save-7m-over-five-years-from-our-cloud-exit-53996caa)

In October 2024 the company reported results. The cloud bill fell from a $3.2 million run rate to $1.3 million in 2024. The remaining spend was all S3. The new hardware cost about $700,000. Savings during the second half of 2023 paid it back while commitments rolled off. The team size stayed the same. [37signals on the first full year of savings](https://world.hey.com/dhh/our-cloud-exit-savings-will-now-top-ten-million-over-five-years-c7d9b5bd)

The S3 exit came last. A four-year storage contract ran until June 30, 2025. The company racked 18 PB of Pure Storage across two data centers. It planned to move almost 6 PB out of S3 over a 40 Gbit link. It expected the copy to take at least three weeks. AWS's free egress for departing customers made the transfer itself free. [37signals on the S3 exit](https://world.hey.com/dhh/it-s-five-grand-a-day-to-miss-our-s3-exit-b8293563) The company's summary page now puts the total at about $10 million over five years. It describes the cut as half to two thirds of infrastructure cost. [37signals cloud exit summary](https://basecamp.com/cloud-exit)

HN readers challenged parts of the case. A March 2025 commenter modeled a move of 6 PB from S3 to colocation. With their assumptions the break-even took 18 years. An eight-year depreciation cycle still gave eight years. Their model included $2.5 million of hardware and $50,000 a month in facility costs. [HN modeling the S3 break-even](https://news.ycombinator.com/item?id=43525766) That model's facility cost was far above what 37signals reported. 37signals fit the storage into racks it already paid for. The disagreement shows the most important variable. Existing data center space changes the answer. A company starting from zero racks pays for space and power that 37signals already had. Another commenter recalled a colocation spreadsheet from more than ten years earlier. It always showed a break-even just over three years. AWS seemed to adjust prices to keep it there. [HN on a three-year break-even](https://news.ycombinator.com/item?id=43523321)

## Other repatriation reports

Fastmail never left because it never went. A December 2024 thread discussed why the email provider runs its own hardware. Its founder said the original reason was simple. In 1999 there were few alternatives. The company grew on owned servers from then on. [HN from the Fastmail founder](https://news.ycombinator.com/item?id=42488447)

In October 2025 a company posted "AWS to bare metal two years later". The thread split along familiar lines. An Amazon employee could not see the risk working out. They had patched etcd while running Kubernetes clusters themselves. They saw failure points throughout the design. They found no honest assessment of trade-offs. [HN from an Amazon employee on the bare metal move](https://news.ycombinator.com/item?id=45746892) Another commenter raised a less visible cloud cost. Teams grow staff whose careers depend on doing things the AWS way. Those staff then recommend more AWS services. [HN on cloud-shaped teams](https://news.ycombinator.com/item?id=45745674)

In February 2026 comma.ai published "Don't rent the cloud, own instead". It described running its own data center. A commenter from a managed hosting firm laid out the spectrum. Cloud sits at one end with no capital cost and the highest running cost. A managed private cloud on rented bare metal costs about half as much. Colocation and owning a data center sit at the far end. [HN on the hosting spectrum](https://news.ycombinator.com/item?id=46897416) Another commenter said owning pays off at comma.ai's scale. For most startups the upfront capital and risk do not make sense. Renting bare metal is a middle option. [HN on owning at scale only](https://news.ycombinator.com/item?id=46896857)

Not every saving survives scrutiny. An October 2025 post reported a 76% saving after moving from AWS to Hetzner. A commenter said the comparison used AWS retail prices. A Compute Savings Plan and ARM Fargate tasks would have cut the Fargate line by about 62%. The post also left out engineering and support time. [HN on retail price comparisons](https://news.ycombinator.com/item?id=45618582) A September 2025 commenter priced rented hardware against their real AWS bill after discounts. The saving was about 20%. Articles had suggested about 80%. [HN on a 20% real saving](https://news.ycombinator.com/item?id=45087904) An older case shows the same gap. In 2023 a company said it saved $230,000 a year by leaving AWS. A commenter noted the company had paid on-demand prices. Reserved instances alone would have saved about 35%. [HN on on-demand baselines](https://news.ycombinator.com/item?id=38295512)

The handbook's recommendation: before you trust any repatriation number, check the cloud baseline. Was it list price or the discounted price? Did the comparison include people? Did it include the move itself?

## Hidden costs of staying in the cloud

**Egress and bandwidth.** An April 2026 commenter said the real comparison at small scale is egress, not compute. They once pulled about 300 GB a month from an AWS load balancer in Ireland. The egress line was six times the EC2 line. Moving to Hetzner or a single Fly.io region cut it by more than 80%. [HN on egress dominating the bill](https://news.ycombinator.com/item?id=47823285) See [Cloud cost management](31-cloud-cost-management.md) for NAT gateway and cross-zone charges.

**Architecture drift.** A February 2026 commenter argued that the cloud premium is not mainly the hardware markup. The bigger cost is architectures with many managed services and microservices. Each extra service adds a billed hop. Four application servers and a replicated database on plain VMs stay cheap even at cloud prices. [HN on cloud architecture inflating bills](https://news.ycombinator.com/item?id=46898406)

**Staff that never shrank.** 37signals said the cloud never let it shrink operations. Many commenters agree. Cloud work still needs people who understand IAM, VPCs, billing and the provider's failure modes.

**Workloads that do not need elasticity.** A March 2026 commenter described how they win cloud debates. They find workloads that have not scaled in a year. Typical examples are ERP, HR systems, dev and test environments and core databases. They price three years of reserved instances against dense servers amortized over seven years. Their rule was simple. Keep a workload in the public cloud only if a customer pays for it or it scales often. [HN on finding static workloads](https://news.ycombinator.com/item?id=47237467)

## Hidden costs of leaving

**People.** The same March 2026 thread had a pushback. A reply said $120,000 does not cover a qualified SRE. One person running infrastructure means one person on call forever. The original commenter agreed two engineers are the realistic minimum. They also put the market rate for a mid-career SRE near $150,000 to $200,000. They advised keeping GPUs in the cloud. They found on-premises GPU drivers, firmware and vendor support painful. [HN on SRE cost and GPUs](https://news.ycombinator.com/item?id=47241279) A July 2026 commenter went further. They said on-premises is almost always more expensive once staffing and compliance are counted. They compared it to a company generating its own electricity. [HN on on-premises staffing cost](https://news.ycombinator.com/item?id=48918166)

**Skills and security work.** A February 2026 commenter said part of what the cloud sells is experience. A bootcamp graduate can become a useful cloud engineer. A strong on-premises SRE takes years to develop. The talent pool keeps tilting toward the cloud as a result. [HN on cloud skills versus on-premises skills](https://news.ycombinator.com/item?id=46899735) An October 2025 commenter raised security staffing. Their organization had no budget for a dedicated security operations team. Moving on-premises would add that salary. [HN on security staffing after leaving](https://news.ycombinator.com/item?id=45746001) Patching, physical access control, firewall rules and audit evidence all move to your side of the shared responsibility line. Count that work in hours before you count it in dollars.

**Hardware failure and lifecycle.** An April 2026 commenter warned about moving from a cloud VM to one dedicated server. A cloud VM live-migrates when its host fails. A dedicated server needs a support ticket and a technician. The cheap models often have a single power supply. [HN on dedicated server failure](https://news.ycombinator.com/item?id=47816181) A March 2025 commenter said colocation feels less resilient for the same reason. A database server becomes a single point of failure until you build redundancy. [HN on colocation resilience](https://news.ycombinator.com/item?id=43524606) Hardware also ages. You budget for a refresh every five to seven years. You keep spares or buy next-business-day support.

**Procurement time.** A December 2024 commenter compared the two paths for a small team. A cloud VM takes 15 minutes. Owned hardware means specs, approvals, contracts and racking. The first server may take weeks. [HN on procurement lead time](https://news.ycombinator.com/item?id=42486974)

**Provider risk does not disappear.** Budget hosts change too. In February 2026 Hetzner announced increases effective April 1. A commenter listed about 38% for cloud VMs and 15% for bare metal. A memory add-on rose far more. [HN on the 2026 Hetzner price rise](https://news.ycombinator.com/item?id=47121429) An October 2025 commenter ran hundreds of Hetzner VMs and scaled past 1,000 at peak. They hit blocklisted IP addresses and ran out of VMs in their region. [HN on scaling limits at Hetzner](https://news.ycombinator.com/item?id=45615121)

**Risk-adjusted cost.** A February 2026 commenter framed the decision as risk-adjusted cost, not expected cost. A good company concentrates risk on what differentiates it. Infrastructure risk spreads that budget thin. [HN on risk-adjusted cost](https://news.ycombinator.com/item?id=46896685)

## Decision tests

This is the handbook's synthesis, not a sourced claim. Answer these questions in order.

1. **Is the load steady?** Measure the ratio of peak to baseline over a year. A ratio under about 2 suggests owned capacity can absorb the peak. A ratio above 5 favors the cloud.
2. **How much do you really pay?** Use the discounted bill after commitments. A February 2026 commenter put the point where Hetzner beats AWS at $10,000 to $15,000 a month in infrastructure spend. They added that you must hire well. [HN on a spend threshold](https://news.ycombinator.com/item?id=46897648)
3. **Do you have or can you hire two people who like hardware?** If not, rented dedicated servers or a managed private cloud are the ceiling.
4. **Is egress a large share of the bill?** Bandwidth-heavy products gain the most.
5. **How tied are you to managed services?** A workload on plain VMs, Postgres and object storage moves easily. A workload built on Lambda, DynamoDB and Step Functions needs a rewrite first.
6. **What do compliance and data residency require?** Some regimes favor owned hardware. Others favor a provider's attestations.

| Profile | Reasonable home |
|---|---|
| Early startup, unknown growth, no ops staff | Cloud or PaaS |
| Spiky or seasonal load, launches with unknown demand | Cloud, possibly with a steady base elsewhere |
| Steady SaaS, discounted bill well above two engineers' cost | Rented dedicated servers or colocation |
| Large stable fleet with existing racks | Colocation or owned data center |
| GPU training and bursty inference | Cloud or a GPU specialist, unless usage runs 24 hours a day |
| Mixed estate | Hybrid: steady core on owned hardware, bursts and GPUs in the cloud |

## Worked example: a five-year cost model

The model below compares five years of cloud spend with colocation. It counts hardware purchases on a refresh cycle, rack and power fees, staff, support contracts and a one-time migration cost. It also estimates how long a bulk copy takes. Run it with your own numbers.

```python
def colo_total(years, hardware, refresh_years, racks_per_year, staff_per_year,
               support_per_year, migration_once):
    buys = sum(hardware for y in range(years) if y % refresh_years == 0)
    return buys + years * (racks_per_year + staff_per_year + support_per_year) + migration_once

def cloud_total(years, bill_per_year, commit_discount, growth):
    return sum(bill_per_year * (1 - commit_discount) * (1 + growth) ** y for y in range(years))

def transfer_days(petabytes, gbit, efficiency=0.6):
    return petabytes * 1e15 * 8 / (gbit * 1e9 * efficiency) / 86400

# 37signals-style inputs: no new staff, racks already paid for
print(cloud_total(5, 2_300_000, 0.0, 0.0) - colo_total(5, 600_000, 5, 720_000, 0, 0, 0))
# small team: 240k/yr cloud with 30% commit discount and 10% growth,
# versus colo with 180k/yr of added staff and a 120k migration
print(cloud_total(5, 240_000, 0.30, 0.10), colo_total(5, 150_000, 5, 36_000, 180_000, 15_000, 120_000))
print(transfer_days(6, 40))
```

With the 37signals inputs the model gives about $11.5 million of cloud spend against $4.2 million for colocation. That is a saving of about $7.3 million over five years. The figure matches the company's February 2023 estimate. The small-team case flips. The cloud costs about $1.03 million over five years. Colocation costs about $1.43 million. The added staff decides it. The transfer estimate for 6 PB over 40 Gbit at 60% efficiency is about 23 days. That agrees with the "at least three weeks" 37signals planned for.

Two lessons follow. First, staff cost dominates small estates. Second, the discount you already get from the provider shrinks the gap. Put both into the model before you present it.

## A migration path

The handbook's recommendation is a phased exit. Each phase is reversible.

1. **Measure.** Export a year of billing data grouped by service and by team. Tag what you can first. See [Cloud cost management](31-cloud-cost-management.md). Identify steady workloads, spiky workloads and managed-service dependencies.
2. **Make the app portable while still in the cloud.** Move workloads onto containers and plain VMs. Replace proprietary queues and databases where the swap is cheap. Use one deploy tool that can target any Linux host. 37signals built Kamal for this step. Use infrastructure as code (IaC) for everything. See [Infrastructure as code tools](12-infrastructure-as-code-tools.md).
3. **Pick the landing zone.** Start with rented dedicated servers if you lack hardware staff. Move to colocation once the team and volume justify it. Use at least two sites for anything that matters.
4. **Line up contracts.** Map every reserved instance, savings plan and committed spend to its end date. 37signals timed each phase to contract expiry. Moving early means paying twice.
5. **Move stateless services first.** Run them in both places behind weighted DNS or a load balancer. Shift traffic in steps. Keep rollback a DNS change away. See [Deployment strategies and rollback](08-deployment-strategies-and-rollback.md).
6. **Move databases with replication.** Set up a replica in the new site. Promote it during a short write freeze. Keep the old primary as a replica for a week as a rollback path.
7. **Move bulk storage last.** Ask AWS Support for the free data transfer out program before the copy. Since March 2024 AWS waives transfer out to the internet for customers moving data off AWS. You contact support and receive credits. [AWS on free data transfer out when leaving](https://aws.amazon.com/blogs/aws/free-data-transfer-out-to-internet-when-moving-out-of-aws/) A January 2024 commenter who fixes AWS bills for a living said egress is rarely the real blocker. The engineering cost of a migration is usually ten times larger. [HN on egress versus migration cost](https://news.ycombinator.com/item?id=38962083)
8. **Rebuild the services you used to rent.** These include backups, monitoring, secrets, DNS, DDoS protection and certificate renewal. Test restores before you delete anything in the cloud.
9. **Keep a cloud account.** Keep it for bursts, disaster recovery and GPUs. A hybrid end state is common and reasonable.

## Where practitioners disagree

**Is the cloud cheaper once people are counted?** One camp says yes. The July 2026 commenter compared on-premises to running your own power plant. The other camp points to 37signals and to static workloads that run for years on dense servers. A colocation customer in October 2025 said they spent almost no time on their Dell servers. [HN on low-maintenance colocated servers](https://news.ycombinator.com/item?id=45745734) Both can be right. The cloud is cheaper when your team is small, your load is spiky or your app is built on managed services. Owned hardware is cheaper when load is steady, the bill is large and you can keep two good operators.

**Is self-service the real product?** A December 2024 commenter said the cloud is about developer self-service, not cost. Provisioning in their old hardware world took months. [HN on cloud as self-service](https://news.ycombinator.com/item?id=42488610) Another commenter described the opposite. Their company's AWS account sat behind an SRE team with a three-day turnaround. [HN on slow cloud provisioning](https://news.ycombinator.com/item?id=42487276) An October 2025 commenter said cloud migrations often solved political problems with an in-house data center team. [HN on cloud migrations as politics](https://news.ycombinator.com/item?id=45617233) The lesson is that self-service comes from the platform team's design. Either venue can provide it or block it. See [Platform engineering](30-platform-engineering.md).

**Is this just a fashion cycle?** A February 2026 commenter said they had lived through a full cycle. On-premises went from legacy to cool again. They expected the swing back in ten years. [HN on the infrastructure fashion cycle](https://news.ycombinator.com/item?id=46900837) The handbook's synthesis: decide by your own numbers and staffing. The trend should not decide.

## Failure walkthrough: the single database server dies

A team moved to one large dedicated server to save money. On a Saturday the server stops responding. The provider's status page is green. The ticket queue shows a four-hour response time.

1. Declare the incident. Name an incident commander. See [Incident response and postmortems](25-incident-response-and-postmortems.md).
2. Check what you can see. Use out-of-band management if the provider offers it. Check whether the disks show up. A dead power supply or motherboard means waiting for hands. A dead disk in a mirror means a degraded but working array.
3. Start the restore in parallel. Do not wait for the ticket. Provision a fresh server or a cloud VM. Restore the latest base backup and replay the write-ahead log to the newest point available.
4. Decide on data loss. If the restore point is an hour old, tell stakeholders what was lost before you cut over.
5. Cut over DNS or the connection string. Bring the app back in read-only mode first if you are unsure about the data.
6. In the postmortem, fix the root design. Add a streaming replica on a second server in another rack or site. Test promotion monthly. A March 2025 commenter described this exact gap. In the cloud the database comes back on new hardware. In colocation someone has to debug and replace parts. [HN on single points of failure in colocation](https://news.ycombinator.com/item?id=43524788)

The general rule is simple. Leaving the cloud means you own failover. Build the replica before the migration, not after the first outage.

## Checklist

- The cloud baseline uses discounted prices, not list prices.
- The comparison counts staff, hardware refresh, support contracts, spares, migration work and parallel running.
- Steady workloads, spiky workloads and GPU workloads are separated.
- Commitment end dates are mapped. The phases follow them.
- The app runs on containers or plain VMs with one portable deploy tool.
- At least two operators can run the new estate. On-call is shared.
- Every database has a replica on separate hardware. Promotion is tested.
- Backups go to a second provider. A restore was tested before cutover.
- The AWS free transfer out request is approved before the bulk copy.
- A cloud account stays available for bursts and disaster recovery.
