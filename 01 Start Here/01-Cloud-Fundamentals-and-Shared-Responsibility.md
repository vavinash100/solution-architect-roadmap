# 01 Cloud fundamentals and the shared responsibility model

**Step 1 of 218** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Say what "the cloud" is, and what you are really paying for.
- Explain IaaS, PaaS, SaaS and serverless with one example each.
- Say who must fix a problem: you or the cloud provider.
- Place a resource in the right region, zone, subscription and resource group.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
None. This is the first step. You need a web browser, and an Azure account only for section 9.

**The example used in Stage 1.** Most documents in this stage follow one small online shop that sells books and pens. It starts with a few orders a day and grows. Keep it in mind: each document adds one piece.

## 4. Why
Before the cloud, the shop would have bought a server, put it in a room, and guessed how big it had to be. Too small, and the site falls over in a sale. Too big, and money sits unused. If the server broke at night, someone drove to the office.

The cloud changes this: you rent what you need, when you need it. It does not remove your responsibilities. It moves some of them. Many serious cloud incidents start with something the customer controls: a storage account left open, a password that leaked, or a backup nobody tested. So the first thing an architect learns is **where the line is**.

## 5. What it is
**Plain language.** The cloud is someone else's computers, rented over the internet, which you can start and stop in minutes.

**Analogy: getting a pizza.**

| You want pizza | Cloud model | Who does the work |
|---|---|---|
| Rent a kitchen and cook it yourself | **IaaS** (infrastructure as a service) | The provider gives you the kitchen. You cook, clean and check the food |
| Bring your recipe; the restaurant's staff and ovens make it | **PaaS** (platform as a service) | You bring the recipe (your code). They run the kitchen |
| Order from the menu | **SaaS** (software as a service) | You choose and eat. They do everything else |

**The same idea in Azure.**

| Model | Azure example | You bring | Shop example |
|---|---|---|---|
| IaaS | Virtual Machines | Operating system settings, runtime, code, data | An old stock program that needs its own Windows server |
| PaaS | App Service, Azure SQL Database | Code and data | The shop website and its database |
| SaaS | Microsoft 365 | Users, data and settings | Email and documents for the staff |

**Serverless** is a way of running PaaS: you do not choose or see any servers, and capacity follows demand. Azure Functions is an example. There are still servers. They are just not your problem. Many plans charge only while your code runs, but some also charge for capacity kept ready, so read the plan.

**Where things run.**

| Word | Meaning | Protects you from |
|---|---|---|
| **Datacentre** | A building full of servers | Nothing by itself |
| **Availability zone** | One or more datacentres in a region, with their own power, cooling and network | One building or zone failing |
| **Region** | A set of datacentres close together, such as Central India or West Europe | (you choose it for distance, law and price) |
| **Second region** | A copy of your system far away | A whole region failing |

Not every region has availability zones, and not every region is paired with a second one. Check the [region list](https://learn.microsoft.com/azure/reliability/regions-overview) before you choose.

## 6. How it works
### Who owns what in Azure
Everything you create sits inside a set of containers, from large to small. Rules and access set on a large one also apply to everything inside it.

| Level | What it is | Shop example |
|---|---|---|
| Tenant | Your organisation's identity directory (Microsoft Entra ID) | The shop's staff accounts |
| Management group | A folder for subscriptions, to apply rules once | "All production" |
| Subscription | A billing and limits boundary | "Shop production", "Shop development" |
| Resource group | Things with the same life: created and deleted together | `rg-shop-prod-inc` |
| Resource | One thing: a website, a database | `app-shop-prod` |

![Animated diagram: 6. How it works](../images/01-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    T[Entra tenant] --> MG[Management groups] --> Sub[Subscriptions] --> RG[Resource groups] --> R[Resources]
    R --> Reg[Region] --> AZ[Availability zones]
```

</details>

### Who is responsible for what
This is the **shared responsibility model**.

| Layer | On your premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Your data, accounts and who has access | You | You | You | **You** |
| Application | You | You | Shared: your code, their runtime | Shared: your settings, their software |
| Network rules | You | You | Shared | Provider |
| Operating system and patches | You | You | Provider | Provider |
| Servers, buildings, power | You | Provider | Provider | Provider |

Read the first row again. It never changes. In every model, **your data and who can reach it are yours to protect**. The full table is in [Microsoft's shared responsibility page](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility).

**Try it.** Who fixes each of these? Answer before you read on.
1. A disk breaks in the datacentre behind your PaaS database.
2. Your virtual machine misses a security patch.
3. A former employee can still open the shop's documents in Microsoft 365.

*Answers: 1) the provider. 2) you, because it is IaaS. 3) you, because accounts and access are always yours.*

## 7. Need and when to use it
Start from the top of this list and stop at the first one that works:

1. **SaaS**, if a finished product does the job. The shop should not write its own email system.
2. **PaaS or serverless**, if you need your own code. This suits most new applications.
3. **IaaS**, if you must control the operating system, or the software cannot run anywhere else.

Every step down gives you more control and more work: patches, backups, monitoring and night calls.

**When the cloud may not fit:** a machine in a factory that must work without internet, a law that keeps data in a place with no region, or a steady workload on hardware you already own. Mixed answers are common ([Hybrid, edge and IoT architecture](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/08-Hybrid-Edge-and-IoT-Architecture.md) comes later).

## 8. Alternatives comparison
| Idea | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Largest container | Tenant, then management groups | Organization, then organizational units | Organization, then folders | n/a |
| Billing boundary | Subscription | Account | Project, linked to a billing account | n/a |
| Group of related resources | Resource group | Tags and Resource Groups | Project | Kubernetes namespace |
| Zone | Availability zone | Availability Zone | Zone | Rack or room |
| Virtual machine (IaaS) | Virtual Machines | EC2 | Compute Engine | VMware, Hyper-V |
| Web app hosting (PaaS) | App Service | Elastic Beanstalk | App Engine, Cloud Run | Heroku |
| Serverless code | Azure Functions | Lambda | Cloud Run functions | Knative |

**Do not translate word for word.** An AWS account and a GCP project are used more freely than an Azure subscription, and AWS has no exact match for a resource group.

## 9. How to use it (hands-on, Azure first)
**Goal:** create a place for practice, look at it, and remove it. You need the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), or use Cloud Shell in the Azure portal.

```bash
az login                                   # opens the browser to sign in
az account show --query "{name:name, id:id}" -o table   # which subscription am I using?

az group create -n rg-learn-inc -l centralindia --tags owner=me env=learn
az group list -o table                     # you should see rg-learn-inc

az group delete -n rg-learn-inc --yes --no-wait         # clean up
```

**What the name says.** `rg` is a resource group, `learn` is the purpose and `inc` is short for Central India. A naming rule like this saves hours later.

**Before you create anything that costs money,** set a budget alert: in the portal, open *Cost Management*, then *Budgets*. An alert tells you. It does not stop the spending.

- AWS: `aws sts get-caller-identity` shows who you are signed in as.
- GCP: `gcloud config list` shows your account and project.

## 10. Architecture patterns and a reference scenario
**Pattern: separate production from everything else.** Give production its own subscription. A test that goes wrong then cannot delete live data, and its bill is easy to see.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Prod[Prod subscription] --> RG1[rg-app-prod-weu]
    NonProd[Non-prod subscription] --> RG2[rg-app-dev-weu]
```

</details>

**Reference scenario: the shop goes online.**

| Need | Choice | Why |
|---|---|---|
| Website | App Service (PaaS) | Two people cannot also patch servers |
| Orders | Azure SQL Database (PaaS) | Backups and patches are included |
| Email and documents | Microsoft 365 (SaaS) | Nothing to build |
| Old stock program | One virtual machine (IaaS) | It needs its own Windows server, for now |
| Region | Central India | Customers are in India |
| Zones | Use zone redundancy for the website and database | One zone can fail without closing the shop |
| Second region | Not yet: tested backups first | A copy costs more, and the owner accepts a few hours of downtime |

### Worked failure walkthrough: the open storage account
![Animated diagram: The open storage account](../images/01-01-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D[Developer] -->|1. allows public access| S[(Storage: order exports)]
    X[Stranger] -->|2. reads the files| S
    P[Provider: hardware and platform] -.->|3. healthy| S
    F[Azure Policy] -->|4. blocks the unsafe setting| S
```

</details>

1. **What happened.** A developer put order exports in a storage account and allowed public access "just for a test". The test ended. The setting stayed.
2. **Signal.** A customer finds their own address through a search engine and calls the shop.
3. **Whose fault?** The provider's service worked exactly as it was set up. Access is the customer's job in every model.
4. **Contain (minutes).** Turn off public access. Replace any keys that were in the files. Do not delete anything yet: you need the logs.
5. **Understand (hours).** Use the storage logs to see what was read, and by whom. If logging was never turned on, you cannot know. That is a finding too.
6. **Tell people.** Data protection laws may require you to inform customers or a regulator within a fixed time. Call the legal contact on day one.
7. **Prevent.** Use Azure Policy to block public storage in every subscription, so the safe choice no longer depends on memory ([Azure governance in depth](../02%20Core%20Azure/13-Azure-Governance-Policy-RBAC-and-ARM-Internals.md)).

### A second failure: the wrong kind of protection
The shop runs two virtual machines in the same zone and calls it "highly available". The zone loses power and both stop. **Lesson:** two copies help only if they do not share the thing that fails. Spread them over zones.

## 11. Well-Architected view
The five pillars are a checklist that you will see in every document.

| Pillar | What this topic decides |
|---|---|
| Reliability | Zones protect against a building failing, and regions against a disaster |
| Security | The responsibility table tells you which controls are yours |
| Cost optimization | PaaS often costs more per hour and less in people's time. Compare both |
| Operational excellence | A clear hierarchy lets you set a rule once |
| Performance efficiency | A region near your users means shorter waits |

## 12. Security, governance and cost
- **Turn on multifactor authentication for everyone,** administrators first. Stolen passwords are a common way in.
- **Keep emergency accounts.** Have at least two "break-glass" administrator accounts, stored safely and tested, for the day normal sign-in fails.
- **Give access at the smallest useful level:** a resource group, not the whole subscription.
- **Tag resources** with an owner and an environment, so that every cost has a name next to it.
- **Main cost drivers:** hours that machines run, storage, and data leaving the cloud. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| "The cloud is secure by default" | Your own open settings leak data | Check your rows in the responsibility table |
| One subscription for everything | A test can break production | Separate production |
| Virtual machines out of habit | You patch servers for years | Start from SaaS or PaaS |
| Practice resources left running | A surprise bill | Delete the resource group the same day |
| Choosing the region by price only | Slow pages, or data in the wrong country | Check users, law, services and zones first |

## 14. Solution Architect decision lens
**Trade-offs.** Control against effort. One region is simple and cheaper; two survive more and cost more to build and test.

**Ask:** Where are the users? Where must the data stay by law? How long may the system be down? Who will answer at 2 a.m.? What can the team really operate?

**Checklist:**
- [ ] A service model chosen for each part, with a reason.
- [ ] Region checked for users, law, services and zones.
- [ ] Production separated.
- [ ] A named owner for each "You" row in the responsibility table.
- [ ] Budget alert set.

## 15. Glossary
- **Cloud:** computing rented over the internet, started and stopped on demand.
- **IaaS:** you rent servers and networks and manage what runs on them.
- **PaaS:** you bring code and data; the provider runs the platform.
- **SaaS:** a finished application you only configure and use.
- **Serverless:** you see no servers, and capacity follows demand.
- **Datacentre:** a building that holds servers.
- **Region:** a group of datacentres in one area.
- **Availability zone:** one or more datacentres in a region with separate power, cooling and network.
- **Tenant:** your organisation's directory of users in Microsoft Entra ID.
- **Management group:** a container for subscriptions that share rules.
- **Subscription:** a boundary for billing, limits and access.
- **Resource group:** a container for resources with the same life.
- **Shared responsibility:** the split of security duties between you and the provider.
- **Break-glass account:** an administrator account used only in an emergency.

## 16. Self-check questions and an exercise
1. Who patches the operating system in PaaS?
2. What is always your responsibility, even in SaaS?
3. The shop runs two servers in one zone. What failure is it still open to?
4. Does a budget alert stop spending?
5. Why put production in its own subscription?

**Exercise.** A clinic wants online booking, email for its staff, and must keep an old X-ray program that runs only on Windows Server. Choose a service model for each. Draw the hierarchy with a development and a production environment. Name one duty that stays with the clinic in every part.

**Answers.** 1) The provider. 2) Data, accounts and who has access. 3) The whole zone failing. 4) No, it only tells you. 5) Mistakes in testing cannot reach live data, and the costs are separate. Exercise: booking on PaaS, email on SaaS, the X-ray program on IaaS. Tenant, then management groups for production and non-production, then one subscription each, then resource groups. The duty that always stays: patient data and who may see it.

## 17. Further reading
- [Shared responsibility in the cloud](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility) (Microsoft Learn).
- [What are Azure regions?](https://learn.microsoft.com/azure/reliability/regions-overview) and [What are availability zones?](https://learn.microsoft.com/azure/reliability/availability-zones-overview) (Microsoft Learn).
- [Describe the shared responsibility model](https://learn.microsoft.com/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model) (Microsoft Learn training).

## 18. Gaps identified and filled
**Also covered:** a worked data leak, zones against regions, and how to choose a service model.
**Verify:** which services and zones your region offers, and current pricing.

---
**Next:** [Git and collaboration workflows](02-Git-and-Collaboration-Workflows.md) · [Learning path](../LEARNING-PATH.md)
