# Infrastructure as code tools: Terraform, OpenTofu, Pulumi, CDK, Crossplane and CloudFormation

[Back to the guide](index.md)

Infrastructure as code (IaC) means the cloud accounts, networks, databases and permissions behind a service are described in files under version control. A tool then turns those files into API calls. The practice matters more than the tool. Reviewed changes, a repeatable environment and a record of who changed what are the real wins. The tool still shapes daily work. It decides what language engineers write, where state lives, how long a deploy takes and who owns the roadmap. The 2023 Terraform license change made the last point concrete for many teams. This chapter covers the main tools as of December 2026. It explains the license history and gives a decision table. It also walks through a Terraform to OpenTofu migration and a stuck CloudFormation stack. State, drift and module design are covered in [Terraform state, drift and modules](13-terraform-state-drift-and-modules.md). Kubernetes reconciliation is covered in [GitOps](14-gitops.md). Secrets are covered in [Configuration and secrets](15-configuration-and-secrets.md).

## The landscape in December 2026

The tools fall into three families. Each family has a different execution model.

| Family | Tools | Who computes the diff | Where state lives |
|---|---|---|---|
| Plan and apply engines | Terraform, OpenTofu, Pulumi | The CLI on your runner | A state file or service you choose |
| Provider-managed stacks | AWS CloudFormation, AWS CDK (synthesizes CloudFormation) | The cloud provider | Inside the provider |
| Control-plane reconcilers | Crossplane | Kubernetes controllers in a loop | Kubernetes objects |

Versions checked on the official release pages in December 2026:

- Terraform 1.17.3 was released on 2 December 2026. Terraform has been under the Business Source License since version 1.6.0. The license file now names IBM as the licensor.
- OpenTofu 1.13.11 was released on 30 November 2026. The 1.13.0 release was announced on 29 September 2026. The 1.12 line still receives patches.
- Pulumi 3.279.0 was released on 2 December 2026. The engine is licensed under Apache 2.0.
- The AWS CDK library 2.278.0 was released on 20 November 2026.
- Crossplane 2.5.0 was released on 24 November 2026. The 1.20 line still receives patches.
- CDK for Terraform (CDKTF) was archived on 10 December 2025. Its last release was 0.21.0 in June 2025.
- Terragrunt 1.2.4 was released on 3 December 2026.

## The license change and the fork

On 10 August 2023 HashiCorp moved Terraform from the Mozilla Public License 2.0 to the Business Source License 1.1. The license allows production use. It forbids offering Terraform to third parties as a hosted or embedded product that competes with the vendor's paid versions. Most end users were not directly affected. Companies that sold Terraform automation were. They published the OpenTF manifesto and then forked the last open release. The fork became OpenTofu. Its first stable release was 1.6.0 in January 2024. The CNCF accepted OpenTofu as a sandbox project on 23 April 2025.

Commenters argued about what the change really threatened. One 2025 thread pointed out that the providers stayed under the old license. A reply noted that providers are useless without an engine to drive them. The same reply said HashiCorp also changed the registry terms so that only official binaries could download from it. That commenter saw the registry terms as one more reason the fork gained support. Another commenter put the naming point briefly. Terraform is now a trademark of IBM. OpenTofu is the more accurate name for the continuation of the open project. [HN on providers and the registry](https://news.ycombinator.com/item?id=44143086) · [HN on the name](https://news.ycombinator.com/item?id=45096792)

IBM announced the HashiCorp acquisition in April 2024. The deal closed on 27 February 2025. In the thread about the closing, an OpenTofu contributor reminded readers that Terraform had been source-available for over a year. Others discussed pricing. One commenter called resources-under-management pricing hard to justify for free resources such as IAM roles. Large IaC estates create thousands of those roles. [HN on the license status](https://news.ycombinator.com/item?id=43199745) · [HN on pricing by resource count](https://news.ycombinator.com/item?id=43199483)

### How far the two projects have diverged

OpenTofu is a hard fork. Its tech lead said so in a May 2024 thread. The team tries to stay compatible on shared features. Each project still ships features the other lacks. The tech lead advised teams that want to wait to pin their current Terraform version. Each newer Terraform release makes a later migration more work. [HN on fork compatibility](https://news.ycombinator.com/item?id=40370185)

By early 2025 the divergence was visible. A January 2025 commenter listed OpenTofu features that Terraform did not have. These included state encryption, provider iteration with `for_each` and variables in places like backend config. The commenter had asked HashiCorp for provider iteration for years. They also complained that Terraform Stacks only work in the paid HCP Terraform service. OpenTofu has added more since then. Version 1.10 added native S3 locking. Version 1.11 added ephemeral values. Version 1.12 added a dynamic `prevent_destroy` and import by resource identity. Terraform has its own new features too. Terraform 1.11 made S3 native locking generally available. [HN on OpenTofu-only features](https://news.ycombinator.com/item?id=42795444)

The handbook's recommendation: treat Terraform and OpenTofu as two dialects that share most of the language. Write modules against the shared subset when other teams consume them. Use dialect-only features in root modules where you control the binary.

## Choosing a tool

Pick by team skills, cloud footprint and operating model. Do not pick by language taste alone. The table is the handbook's synthesis of the practitioner positions cited below.

| Your situation | Reasonable default | Why |
|---|---|---|
| Several clouds or SaaS vendors such as DNS, monitoring, network gear | Terraform or OpenTofu | The provider ecosystem is the widest |
| You need an open source license and a foundation-governed roadmap | OpenTofu | A Linux Foundation project and CNCF sandbox member |
| You already pay for HCP Terraform and use Stacks or Sentinel | Terraform | Those features are tied to the vendor service |
| Application engineers own their infrastructure and dislike HCL | Pulumi | Real languages, tests and IDE support |
| AWS only with a strong AWS support contract | AWS CDK or CloudFormation | Provider-side rollback and support on the engine itself |
| A platform team offers self-service APIs on Kubernetes | Crossplane with a small Terraform or OpenTofu bootstrap | Continuous reconciliation and Kubernetes RBAC |
| You use CDKTF today | Plan a migration | The project is archived |

### Decision tests

Ask these questions before you commit:

1. Who will read this code in two years? If the readers are platform specialists, HCL reads well. If they are backend engineers, a general-purpose language may read better.
2. Do you need providers beyond one cloud? Count them. A list of DNS, CDN, paging, Git hosting and network vendors points to Terraform or OpenTofu.
3. How long can a deploy take? CloudFormation-based tools are often slower to apply and to roll back.
4. Who can fix a stuck run? With CloudFormation, AWS owns the engine. With Terraform and OpenTofu, you own the state.
5. Do you already run Kubernetes well? Crossplane needs a healthy cluster before it can create anything.

## Where practitioners disagree

### HCL or a general-purpose language

One side holds that a limited language is a feature. A March 2025 commenter argued that infrastructure code should be optimized for reading. Plain, verbose Terraform is obvious to the next person. Clever code in a full language is not. A February 2026 commenter went further. They argued that imperative languages let authors write output that depends on things like the time of day. Infrastructure needs predictable output. [HN on readable HCL](https://news.ycombinator.com/item?id=43277444) · [HN against imperative IaC](https://news.ycombinator.com/item?id=47083187)

The other side reports real gains. A February 2026 commenter said Pulumi is far better for their work. They found module reorganization in Terraform painful. In the same thread another engineer defended CDKTF. They valued a type checker for providers, loops and functions. They also said CDKTF made them stop hating Terraform, since HCL worked fine as a compile target. A third engineer used Terraform for AWS and Pulumi for Kubernetes. They found Pulumi more productive. They also listed costs: bugs in the Kubernetes provider, slower onboarding and code quality problems once the team grew. [HN for Pulumi](https://news.ycombinator.com/item?id=47084228) · [HN for typed CDKTF](https://news.ycombinator.com/item?id=47084665) · [HN on Pulumi trade-offs](https://news.ycombinator.com/item?id=47099199)

A June 2025 commenter offered a useful reframe. People who bounce off HCL are often learning two things at once. They are learning the IaC tool and also the cloud's own model. The cloud model is the hard part. A new language does not remove it. [HN on domain complexity](https://news.ycombinator.com/item?id=44323960)

Conditions for each side:

- HCL is reasonable when many teams touch the code. It also fits when reviewers are infrastructure specialists and the resource graph is mostly static.
- A general-purpose language is reasonable when the authors are software engineers. It also helps when you need unit tests or real abstractions. Many near-identical stacks are a third case. A November 2025 commenter described a Pulumi function that took only the few values differing per failover region. The function kept the regions verifiably the same. [HN on parameterized regions](https://news.ycombinator.com/item?id=45958417)
- Either choice needs code review discipline. A December 2025 team moved from CloudFormation to CDK to Terraform and finally to Pulumi. They kept one rule across all of them. What is on main is what is deployed. Previews run as pull request checks. Applies run on merge and on a schedule. [HN on a Pulumi workflow](https://news.ycombinator.com/item?id=46227231)

### CloudFormation or a plan and apply engine

Many practitioners dislike CloudFormation. A February 2026 commenter compared Terraform and CloudFormation in very unflattering terms. They called OpenTofu the least bad tool they had used. A reply agreed and added that Terraform reaches beyond clouds. The same tool can configure Cisco gear as well as AWS. A March 2026 commenter described slow CloudFormation deploys with CDK. They said a single ECS task change took over ten minutes. Failed rollbacks also left stacks stuck. A February 2026 CDK user listed the same pain. Deploys were slow and rollbacks took ages. Inter-stack dependencies sometimes blocked them. [HN on least bad tools](https://news.ycombinator.com/item?id=47082246) · [HN on Terraform reach](https://news.ycombinator.com/item?id=47083083) · [HN on slow CloudFormation](https://news.ycombinator.com/item?id=47497226) · [HN on CDK deploy speed](https://news.ycombinator.com/item?id=46862169)

Drift handling also differs. A 2023 commenter liked the CDK's typing but still chose Terraform. CloudFormation can report drift. It cannot fix drift for you. Terraform reapplies the configuration and repairs it. [HN on drift handling](https://news.ycombinator.com/item?id=36308361)

CloudFormation still has defenders. A November 2025 commenter described a team that kept CloudFormation templates. They generated the templates from TypeScript instead of adopting CDK. They felt one more layer would not make things simpler. A March 2024 commenter went further after the license change. They advised greenfield teams to use their cloud provider's own tools. [HN on generated CloudFormation](https://news.ycombinator.com/item?id=45958816) · [HN on provider-native tools](https://news.ycombinator.com/item?id=39821312)

Conditions: CloudFormation or CDK is reasonable for AWS-only teams. The provider-managed option fits teams that value provider-side support and accept slower applies. Terraform or OpenTofu is reasonable when deploy speed matters. The plan and apply engines also fit when drift repair matters or when you manage non-AWS providers.

## Pulumi and the Terraform provider ecosystem

Pulumi drives cloud APIs through its own engine. It does not run Terraform core. Many Pulumi providers are bridged from Terraform providers. Since 2024 Pulumi can also load any Terraform provider on demand. A July 2025 commenter showed this with a single `pulumi package add` command for a provider Pulumi had no native package for. The on-demand provider support matters for tool choice. The provider ecosystem no longer locks you into the Terraform engine. [HN on any Terraform provider in Pulumi](https://news.ycombinator.com/item?id=44553378)

Module reuse is less smooth. A December 2025 commenter tried Pulumi and found its use of existing Terraform modules weak. They moved to CDKTF because CDKTF could consume modules unchanged. The CDKTF path has now closed. [HN on module compatibility](https://news.ycombinator.com/item?id=46222266)

## CDKTF is archived

HashiCorp archived the CDKTF repository on 10 December 2025. The sunset notice says the project did not find product-market fit at scale. It suggests `cdktf synth --hcl` to generate plain configuration for migration. A January 2026 commenter summed up the effect. CDKTF is deprecated and the advice is to write HCL directly. A December 2025 commenter reported early talk of a community fork. OpenTofu maintainers said they would collaborate with such a fork without running it. [HN on the deprecation](https://news.ycombinator.com/item?id=46495742) · [HN on a community fork](https://news.ycombinator.com/item?id=46281209)

A CDKTF exit path that keeps state intact:

1. Pin the current CDKTF and provider versions. Run a clean deploy so the state matches reality.
2. Run `cdktf synth --hcl` for each stack. Commit the generated files to a new directory.
3. Point the new root module at the same backend and state key.
4. Run a plan. The target is zero changes. Resource addresses may differ from the synthesized ones. Use `moved` blocks to map old addresses to new ones. See [Terraform state, drift and modules](13-terraform-state-drift-and-modules.md).
5. Refactor the generated HCL into modules only after the plan is clean.

## Crossplane: infrastructure as Kubernetes objects

Crossplane runs controllers inside a Kubernetes cluster. You declare a database or bucket as a Kubernetes object. A controller creates it and keeps reconciling it. Crossplane 2.0 shipped in August 2025. It lets a composition include any Kubernetes resource, not only Crossplane-managed ones. That makes Crossplane a fit for application-level abstractions too.

Practitioner views are split. A January 2026 commenter called it absurd to make infrastructure depend on a running cluster with perfect operators. Infrastructure is the thing you need to bootstrap. A reply described the real use case. Large platform teams serve hundreds of teams with thousands of resources. A small Terraform layer creates the cluster. Crossplane manages the rest. [HN against Crossplane bootstrapping](https://news.ycombinator.com/item?id=46494334) · [HN on the platform use case](https://news.ycombinator.com/item?id=46494675)

Provider quality is the recurring risk. An August 2026 commenter explained that most Crossplane providers are now generated from Terraform providers with Upjet. They said some generated providers have bugs in reconciliation. The commenter often ignores fields to stop false drift. Another commenter in that thread reported good results. They found Crossplane more obvious than Terraform. A September 2026 commenter warned that Crossplane and similar controllers can load the Kubernetes API server and etcd heavily. An August 2025 commenter found that an OpenTofu provider version they relied on had moved behind a paywall. Check who publishes each provider you depend on. [HN on Upjet providers](https://news.ycombinator.com/item?id=49426240) · [HN on Crossplane clarity](https://news.ycombinator.com/item?id=49414798) · [HN on API server load](https://news.ycombinator.com/item?id=49785630) · [HN on a paywalled provider](https://news.ycombinator.com/item?id=44983120)

The handbook's recommendation: adopt Crossplane only after the cluster that hosts it is boring. Keep the bootstrap layer in Terraform or OpenTofu. Treat the management cluster as production. A November 2026 commenter ran all on-premises provisioning through Crossplane and Flux. Their worst problem was that a Git hosting outage stopped all provisioning. [HN on Crossplane and Flux](https://news.ycombinator.com/item?id=50429888)

## Worked example: migrating from Terraform to OpenTofu

This walkthrough moves one root module. Repeat it per state file. The steps follow the OpenTofu migration guide with extra CI detail. The commands were not run for this handbook. Terraform and OpenTofu are not installed in its test environment.

Step 1. Freeze changes and back up state. Turn on bucket versioning or copy the state object. Commit all configuration and work on a migration branch.

Step 2. Order the root modules. Configurations that read each other through `terraform_remote_state` need extra care. The guide has a separate page for them. Migrate producers before consumers.

Step 3. Swap the binary in one place first. Pin the OpenTofu version in your CI image and in a tool version file in the repository. Developers should not mix binaries against the same state during the move.

Step 4. Review the provider and backend configuration.

```hcl
# Not validated: neither terraform nor tofu is installed in the handbook's test environment.
terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws" # OpenTofu resolves this through its own registry mirror
      version = "~> 6.0"
    }
  }

  backend "s3" {
    bucket       = "example-tfstate-111111111111"
    key          = "network/prod.tfstate"
    region       = "eu-west-1"
    use_lockfile = true
  }
}
```

Step 5. Run `tofu init` and then `tofu plan`. The plan must show no changes. A non-empty plan means a behavior difference. Fix the difference before any apply.

Step 6. Run one `tofu apply`. The guide says to do this even with no infrastructure changes. The apply updates the state file format if needed. After this step, a return to Terraform needs the backed-up state.

Step 7. Make one small change such as a tag. Plan and apply it with OpenTofu. The small change proves the new binary can manage the stack.

Step 8. Adopt OpenTofu-only features one at a time. Each one makes a return to Terraform harder. State encryption is the most common first choice.

What can go wrong:

- A plan shows changes on resources you did not touch. Compare provider versions in the two lock files. A provider upgrade during the swap is the usual cause.
- `init` fails on a provider. Some third-party providers are published only on the HashiCorp registry. Check the OpenTofu registry and pin a source address that resolves.
- CI still runs Terraform somewhere. Search every pipeline and wrapper for the binary name before step 6.

## Failure walkthrough: a CloudFormation stack stuck in rollback

Symptom: a CDK deploy fails. The stack moves to `UPDATE_ROLLBACK_FAILED`. Every new deploy is refused. Commenters have described this state since at least 2021. A 2021 commenter said stuck stacks sometimes forced them to create a new stack. The March 2026 commenter above said manual cleanup can eat a whole day. [HN on unrecoverable stacks](https://news.ycombinator.com/item?id=29422760)

Recovery steps:

1. Read the stack events. Find the resource whose rollback failed and the error. Common causes are a resource deleted by hand or a dependency changed outside the stack.
2. Fix the cause outside CloudFormation if you can. For example, recreate a missing dependency or restore a permission.
3. Run `aws cloudformation continue-update-rollback --stack-name <name>`. If one resource cannot be fixed, pass it in `--resources-to-skip`. CloudFormation then marks that resource as rolled back without touching it.
4. Once the stack is in `UPDATE_ROLLBACK_COMPLETE`, reconcile the skipped resource by hand. Then redeploy.
5. Write a postmortem entry. Note which manual change caused the failure. Add drift detection to the pipeline for that stack.

The same lesson applies to Terraform and OpenTofu in a different form. There the stuck object is the state file. [Terraform state, drift and modules](13-terraform-state-drift-and-modules.md) covers that recovery.

## Wrappers and layering

Most large Terraform estates add a layer on top. Terragrunt is the common one. A February 2026 commenter called it the only sane way to run Terraform or OpenTofu professionally. A 2025 commenter disagreed. They argued modern Terraform covers most of what Terragrunt was built for. Terragrunt reached 1.0 in March 2026. Its maintainers highlighted Stacks, a simpler CLI and a unified filter flag. [HN on Terragrunt 1.0](https://news.ycombinator.com/item?id=47590104) · [HN questioning Terragrunt](https://news.ycombinator.com/item?id=43067857)

Conditions: a wrapper is reasonable when you run dozens of root modules with shared backend and provider settings. A wrapper also adds a second tool every engineer must learn. Skip it when you have a handful of root modules.

Another layering question is Kubernetes workloads. Several commenters manage cluster contents with the Terraform Kubernetes provider. A January 2026 commenter preferred that over Helm and Argo CD. They valued clear deletion and apply ordering. Others found that Terraform state and Helm state fight each other. An October 2025 commenter suggested OpenTofu for the cluster and GitOps for everything inside it. [HN for the Kubernetes provider](https://news.ycombinator.com/item?id=46710673) · [HN on the split](https://news.ycombinator.com/item?id=45625973) · [HN on state fighting](https://news.ycombinator.com/item?id=45615407)

The handbook's recommendation: draw the boundary at the cluster API. Use the IaC tool for the cluster and cloud resources around it. Use a reconciler for workloads inside it. [GitOps](14-gitops.md) covers that side.

## AI agents and IaC

Agents now write a lot of HCL. A December 2025 commenter used an editor agent on Terraform pull requests daily. They argued the guardrails are the same as for a human. The agent may plan and analyze. It must not apply. In April 2026 a commenter dismissed a "Terraform is dead" essay. They said Terraform still does its job of configuring cloud infrastructure. [HN on agents and plans](https://news.ycombinator.com/item?id=46283707) · [HN on Terraform is dead](https://news.ycombinator.com/item?id=47919056)

Tool choice barely changes the guardrails. The plan stays a review artifact. Credentials that can destroy production stay out of the agent's reach. [Terraform state, drift and modules](13-terraform-state-drift-and-modules.md) shows a plan gate. [CI credentials and pipeline security](29-ci-credentials-and-pipeline-security.md) covers credentials.

## Checklist

- Write down why you chose your IaC tool. Name the team skills, providers and support model behind the choice.
- Pin the binary version in CI and in a version file in the repository.
- If you use Terraform, know which license terms apply to how you run it.
- If you migrated to OpenTofu, record which OpenTofu-only features you use.
- If you use CDKTF, have a dated plan to leave it.
- If you use CloudFormation or CDK, document the `continue-update-rollback` recovery path.
- If you use Crossplane, list every provider and its publisher. Know who fixes it when reconciliation breaks.
- Keep plans as review artifacts. No human or agent applies without a reviewed plan.
