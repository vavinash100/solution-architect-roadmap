# 11 SAP on Azure

**Step 123 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Take part in a conversation about SAP without being an SAP expert.
- Draw the usual architecture: three layers, two zones, a second region.
- Explain why ordinary virtual machines are not enough for the database.
- Connect SAP with modern services without loading the core.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Azure networking fundamentals](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md), [Well-Architected and disaster recovery](../02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md) and [Cloud migration and modernisation](09-Cloud-Migration-and-Modernisation.md).

## 4. Why
In many large companies, SAP is the place where orders, stock, wages and accounts come together. If it stops, no lorry leaves the yard. At the same time there is a date: **the normal maintenance of the older version ends in 2027.** So many companies are deciding right now where and how SAP will run.

You will meet SAP in projects even if you never touch it: as a source of data, as a neighbour in the network, and as the system that nobody may disturb.

## 5. What it is
**Plain language.** SAP is a very large business application. "SAP on Azure" means that its servers and its database run on Azure virtual machines, or that SAP itself runs them there for you.

**Analogy.** A hospital's power plant. It has its own engineers, special parts and strict rules for repairs. You may connect devices, but you do not simply try out something new on it.

**The most important names**

| Name | Meaning |
|---|---|
| **ECC** | The older business system, still widely used |
| **S/4HANA** | Its successor |
| **HANA** | SAP's database, which keeps data in memory |
| **RISE with SAP** | SAP runs the system for you, often on Azure; you sign one contract with SAP |
| **BTP** | SAP's platform for extensions and connections |
| **SID** | The three-letter name of a system, such as `PRD` |

**The date (checked December 2026):** mainstream maintenance for ECC, part of *Business Suite 7*, ends at the end of **2027**. Extended maintenance until the end of 2030 is possible at an extra charge.

## 6. How it works
![Animated diagram: Every layer twice, in two zones](../images/08-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U["Users: browser, SAP GUI"]
    W["Dispatcher: shares the load"]
    A["Application: zone 1 and 2"]
    C["Central services: cluster"]
    D["HANA, zone 1: active"]
    E["HANA, zone 2: in step"]
    R["Second region: a little behind"]
    U -->|"1. Users reach the system in one place"| W
    W -->|"2. Several application servers share the work"| A
    A -->|"3. Locks exist once, so a cluster protects them"| C
    A -->|"4. The database should be close by"| D
    D -->|"5. Every change is written in both zones"| E
    D -.->|"6. A copy follows for a disaster"| R
```

</details>

*Synchronous between the zones, asynchronous to the second region.*

### Three layers
| Layer | Task | On Azure |
|---|---|---|
| Presentation | SAP GUI or browser (Fiori) | Web Dispatcher, Application Gateway |
| Application | Programs; several servers side by side | Virtual machines; more can be added |
| Central services (ASCS) | Locks and messages: exists **once** | A small cluster across two zones |
| Database | HANA | Certified large virtual machines, a pair in two zones |

**Why certified machines?** SAP supports HANA in production only on types that have been tested. The list is on SAP's website. Azure types for it are mainly in the *M* series and certain *E* types. A cheaper type may work, but in case of trouble you have no support.

(The older offer *HANA Large Instances*, with physical servers, has ended. Older guides still describe it.)

### Two copies, two purposes
| | High availability | Disaster recovery |
|---|---|---|
| Protects against | A server or a zone fails | A whole region fails |
| Copy | **Synchronous**, second zone | **Asynchronous**, second region |
| Data loss | None, normally | Seconds to minutes |
| Switching | Automatic, by the cluster | A decision by a person, with a plan |

### Three ways to S/4HANA
| Way | Meaning | Suitable when |
|---|---|---|
| New start (*greenfield*) | New processes, chosen data | The old system is heavily bent |
| Conversion (*brownfield*) | The existing system is changed over | The processes are good |
| Selective | Parts are taken over | Mergers, several systems |

## 7. Need and when to use it
**Who runs it?**

| | You run it on Azure | RISE with SAP |
|---|---|---|
| Control | Full | Limited, SAP decides much |
| Effort | Own specialists or a partner | Less technical work |
| Contracts | Several | One |
| Your task as an architect | Everything | Network, identity, integration, data |

**An important point:** with RISE, the system runs in **SAP's** subscription and not in yours. You connect the networks by peering. Plan addresses, DNS and responsibilities **before** the contract is signed.

**Do not extend the core.** Put new functions beside it, on BTP or on Azure, and use official interfaces. Then the next update will not become a project. SAP calls this *clean core*.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP |
|---|---|---|---|
| Machines for HANA | M series, certified E types | High Memory, X and R families | M series, X4 |
| Shared files | Azure NetApp Files, Azure Files (NFS) | EFS, FSx for NetApp ONTAP | Filestore, NetApp Volumes |
| Automated installation | SAP deployment automation framework | Launch Wizard | Workload Manager, Terraform |
| Backup of HANA | Azure Backup | AWS Backup, Backint agent | Backup and DR Service |
| Getting data out | Fabric, Data Factory with SAP connectors | AppFlow, Glue | Cortex Framework, BigQuery connector |
| Automation | Logic Apps, Power Automate with the SAP connector | Step Functions | Application Integration |

*Azure Center for SAP solutions* is a further tool for installing and watching systems. Check its current status before you plan with it.

## 9. How to use it (hands-on, Azure first)
**Goal:** calculate the availability of the whole chain, and see where a second copy helps. The values are examples and not promises of a provider.
```python
from math import prod

MINUTES = 365 * 24 * 60


def pair(a):
    """Two copies: down only if both are down at the same time."""
    return 1 - (1 - a) ** 2


single = {"dispatcher": 0.999, "application": 0.999, "central services": 0.999, "database": 0.999}
only_db = dict(single, database=pair(0.999))
all_pairs = {name: pair(a) for name, a in single.items()}

for name, chain in (("everything once", single), ("only database twice", only_db), ("all twice", all_pairs)):
    a = prod(chain.values())
    print(f"{name:20} {a * 100:8.4f} %  {(1 - a) * MINUTES:7.0f} minutes down per year")
```
```text
everything once       99.6006 %     2099 minutes down per year
only database twice   99.7002 %     1576 minutes down per year
all twice             99.9996 %        2 minutes down per year
```
**Read the result.** A second database alone helps little, as long as three other parts exist only once. The chain is as strong as its weakest link. (In reality the switch itself also takes time, and two copies can fail for the same reason.)

**The steps of a typical project**
1. Measure: the SAP *EarlyWatch* and sizing reports show the need in *SAPS* and memory.
2. Landing zone with its own subscription for SAP, near the central network.
3. Build test, quality and production in the same way, with code.
4. Install on certified machines; follow SAP's notes on storage.
5. Test: fail over, restore, month-end closing. **Then** move.
6. Weekend of the move: rehearsed at least twice, with a time from which you go back.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** A manufacturer moves ECC to S/4HANA on Azure. Production: HANA as a pair in two zones, four application servers, ASCS cluster. Second region: a smaller HANA that is enlarged in an emergency. Orders from the web shop do **not** go directly to SAP. They wait in Service Bus and are booked by an adapter. Reports read a copy in Fabric.

### Worked failure walkthrough: a cluster that switched for no reason
![Animated diagram: A pause is not a failure](../images/08-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    H["HANA active: pauses a few seconds"]
    C["Cluster: limit too short"]
    B["Second HANA: takes over"]
    U["Users: thrown out twice"]
    E["Scheduled Events: notice in advance"]
    S["Correct limits: from the guide"]
    H -.->|"1. Azure maintenance causes a short pause"| C
    C -.->|"2. The cluster believes in a failure"| B
    B -.->|"3. And later the same thing backwards"| U
    E -->|"4. The machine learns of maintenance before it starts"| S
    S -->|"5. Longer limits tell a pause from a failure"| C
```

</details>

*Time limits that are too short make a cluster nervous.*

1. **What happened.** During a short maintenance by Azure, the active HANA server stood still for a few seconds. The cluster declared it dead and switched over. Shortly afterwards it switched back.
2. **Signal.** Users were thrown out twice. The monitoring showed no failed server.
3. **Why.** The time limits of the cluster were shorter than recommended for Azure. A pause looked like a failure.
4. **Contain.** Fix the cluster on one side, and let the users work.
5. **Fix.** Set the values from the current Microsoft and SUSE or Red Hat guide. Use *Scheduled Events*, so that the cluster learns of planned maintenance beforehand.
6. **Prevent.** Repeat the switching test after every change, every six months at least, **with users signed in**.

**A second failure: the shop that slowed down the accounts.** A new web shop asked SAP for the stock on every page view. On the first sale day, the accounting department could no longer work. **Fix:** a copy of the stock in a cache, updated by events. **Rule:** nothing with an unlimited number of users talks to SAP directly.

## 11. Well-Architected view
| Pillar | What matters with SAP |
|---|---|
| Reliability | Every layer twice, switching and restore practised |
| Security | Separate network, own keys, few administrators |
| Cost optimization | Reservations for production; stop test systems at night |
| Operational excellence | Build with code; follow the notes of SAP and Microsoft |
| Performance efficiency | Application and database in the same zone; watch latency |

## 12. Security, governance and cost
- **SAP holds wages, bank details and prices.** Test systems with copied data need the same protection, or masked data.
- **Sign-in:** connect with Entra ID, so that leavers are locked out in SAP, too.
- **Attacks on SAP** have their own patterns. The *Microsoft Sentinel solution for SAP* looks for them.
- **Licences:** access by other systems can require a licence (*indirect* or *digital access*). Clarify this before you build interfaces.
- **Cost drivers:** size of the HANA machines, second copies, storage, licences, partners. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Machines without certification | No support in an emergency | Check SAP's list |
| Only the database twice | The rest stops the system | Every layer |
| Application and database far apart | Everything is slow | Same zone, measure latency |
| Web applications directly on SAP | The core is overloaded | Queue, cache, copy |
| Changes in the core | Every update is a project | Extensions beside it |

## 14. Solution Architect decision lens
**Trade-offs.** Own control against the comfort of RISE. New start against conversion. Fresh data against protection of the core.

**Ask:** Which version, and until when is it maintained? How long may it stop at month end? Who operates it? Which systems are connected, and does anyone have a list?

**Checklist:**
- [ ] Version, database and end of maintenance known.
- [ ] A list of all interfaces, with owners.
- [ ] Certified machines and storage.
- [ ] Every layer twice, failover tested.
- [ ] Recovery times agreed with the business.
- [ ] Other systems connected by queue, cache or copy.

## 15. Glossary
- **ERP (enterprise resource planning):** software for the central processes of a company.
- **ECC, S/4HANA:** SAP's older and current business systems.
- **HANA:** SAP's in-memory database.
- **ASCS:** the central services of SAP for locks and messages.
- **SAPS:** a unit for the performance that an SAP system needs.
- **HANA system replication:** the copying of a database to a second server.
- **Pacemaker:** cluster software on Linux that switches over.
- **RISE with SAP:** SAP operates the system as a service.
- **BTP:** SAP Business Technology Platform, for extensions and integration.
- **Clean core:** leaving the standard unchanged and extending beside it.
- **IDoc, BAPI, OData:** ways to exchange data with SAP.
- **Greenfield, brownfield:** new start, and conversion of the existing system.
- **Scheduled Events:** Azure's advance notice of maintenance to a machine.

## 16. Self-check questions and an exercise
1. Which layer exists only once and therefore needs a cluster?
2. What is the difference between the copy in the second zone and the one in the second region?
3. Why should a web shop not ask SAP directly?
4. With RISE, in whose subscription does the system run?

**Exercise.** The business says: "At most 15 minutes of data loss and 4 hours of interruption if a region fails." Which design do you choose for the second region?

**Answers.** 1) The central services (ASCS). 2) Synchronous for high availability, asynchronous for disasters. 3) Unlimited users would overload the core. 4) In SAP's. Exercise, one good answer: HANA replicates asynchronously to a smaller machine in the second region, which is enlarged in an emergency. The application servers exist as code or are replicated with Azure Site Recovery. The switch is decided by a person. Check once a year by practising: can the larger machine really be obtained and started within 4 hours? Reserve capacity if not.

## 17. Further reading
- [SAP S/4HANA on Linux: reference architecture](https://learn.microsoft.com/azure/architecture/reference-architectures/sap/sap-s4hana) (Microsoft Learn).
- [SAP on Azure documentation](https://learn.microsoft.com/azure/sap/workloads/get-started) (Microsoft Learn, verify).
- Certified hardware for SAP HANA: search SAP's website for "Certified and Supported SAP HANA Hardware".

## 18. Gaps identified and filled
**Also covered:** availability of the chain in code, a nervous cluster, and a shop that overloaded the core. The Python example was run with example values. No SAP system was installed.
**Verify:** certified types, maintenance dates and licence rules with SAP.

---
**Previous:** [Azure VMware Solution](10-Azure-VMware-Solution.md) · **Next:** [High-performance computing on Azure](12-High-Performance-Computing-on-Azure.md) · [Learning path](../LEARNING-PATH.md)
