# 10 Azure VMware Solution

**Step 122 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 2 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain what Azure VMware Solution is, and what remains your task.
- Decide between AVS, normal Azure virtual machines and modernising.
- Plan network, licences and a move with little interruption.
- Avoid the most expensive mistake: paying twice for longer than planned.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud migration and modernisation](09-Cloud-Migration-and-Modernisation.md) and [Azure networking fundamentals](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md).

## 4. Why
A company has 400 virtual machines on VMware. The contract for the data centre ends in nine months. Rebuilding every application would take three years. Nobody even knows who once set up some of these machines.

Azure VMware Solution (AVS) is the removal van for this situation: the same VMware, now on machines in an Azure data centre. **It wins time. It does not make old applications modern.** Whoever forgets the second sentence pays a high rent for an old flat.

## 5. What it is
**Plain language.** AVS is VMware, installed on physical servers that only you use, in Azure, looked after by Microsoft.

**Analogy.** You move your whole flat, with furniture and all, into another building. Everything stands where it stood. The new building has better security and a better connection. But the old sofa is still the old sofa.

**Who does what?**

| Layer | On your own site | AVS | Azure virtual machines |
|---|---|---|---|
| Building, power, servers | You | Microsoft | Microsoft |
| VMware software: install and update | You | Microsoft | Not present |
| Operating systems in the machines | You | **You** | **You** |
| Applications and data | You | **You** | **You** |
| VMware licence | You | **You, for new nodes** | Not necessary |

**The parts:** *vSphere* (runs machines), *vSAN* (storage from the disks in the servers), *NSX* (network), *HCX* (the moving tool). Together they form a *private cloud*. It has at least **three servers** (*nodes*), and you pay for each node, whether it is full or empty.

## 6. How it works
![Animated diagram: The same VMware, a new building](../images/08-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    O["Own data centre: 400 machines"]
    H["HCX: moves machines"]
    A["AVS: 3 nodes or more"]
    Z["Azure services: databases, files"]
    E["Network extension: until the last wave"]
    L["VCF licence: you bring it"]
    O -->|"1. Machines move in groups that belong together"| H
    H -->|"2. They start again on dedicated servers in Azure"| A
    O -->|"3. During the move, addresses stay the same"| E
    E -->|"4. Old and new machines still find each other"| A
    L -->|"5. New nodes need your own subscription"| A
    A -->|"6. Then replace machines with managed services"| Z
```

</details>

*Machines move without a rebuild. The network extension is only for the move.*

### Five ways to move with HCX
| Method | Interruption | Suitable for |
|---|---|---|
| Bulk migration | A restart, at a planned time | Many machines |
| vMotion | Practically none | A few important ones, one at a time |
| Replication assisted vMotion | Practically none | Many important ones |
| Cold migration | The machine is off | Machines that are already off |
| OS assisted migration | Some | Machines from other platforms (check what is supported) |

**Network extension** lets a machine keep its IP address during the move. This is comfortable and dangerous at the same time: see the failure in section 10.

### The licence rule has changed (checked December 2026)
In the past, the VMware licence was included in the price of the node. After Broadcom changed its rules, this ended step by step. For **new nodes** you now need your own portable *VMware Cloud Foundation* (VCF) subscription. Existing reserved instances with a licence are honoured until the end of their term. **So always compare both parts: node plus licence.** Older cost comparisons on the web are no longer right.

## 7. Need and when to use it
![Animated diagram: Which way out of the data centre?](../images/08-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q["Application: still needed?"]
    X["Delete: nobody uses it"]
    D["Date fixed?: and VMware needed"]
    A["AVS: quick, no change"]
    V["Azure VM: little change"]
    M["Modernise: managed services"]
    Q -->|"1. The cheapest machine is one that you delete"| X
    Q -->|"2. Ask about the date and about special needs"| D
    D -->|"3. Little time and many machines"| A
    D -->|"4. Move directly to normal virtual machines"| V
    A -->|"5. Do not stay here without a plan"| M
    V -->|"6. Improve what will still be needed in three years"| M
```

</details>

*A fixed date and many machines speak for AVS.*

**AVS fits when** there is a fixed date, many VMware machines, applications that cannot easily be changed, and a team that knows VMware.

**AVS does not fit when** there are only a few machines (three nodes are the minimum), or when most applications run on normal Azure machines without trouble. Then move them directly with *Azure Migrate*.

**The honest question:** what happens in year two? AVS without a plan for afterwards is only a new address.

## 8. Alternatives comparison
| Way | Time | Change to the application | Running cost | Gain |
|---|---|---|---|---|
| Stay | None | None | Hardware, building, licence | None |
| **AVS** | Weeks to months | None | High, per node, plus licence | Quick exit from the data centre |
| Azure virtual machines | Months | Little (drivers, addresses) | Medium, per machine | No VMware licence |
| Containers, App Service, managed databases | Many months | Much | Often lower | Quicker releases, less upkeep |

| Provider | VMware as a service |
|---|---|
| Azure | Azure VMware Solution |
| AWS | Amazon Elastic VMware Service |
| GCP | Google Cloud VMware Engine |

Other ways to leave VMware: Azure Local, Nutanix, Hyper-V, OpenShift Virtualization.

## 9. How to use it (hands-on, Azure first)
**Goal:** a first estimate of the number of nodes. The example calculates with an invented node size; use the current data sheet.
```python
import math

machines = {"count": 400, "vcpu": 4, "ram_gb": 16, "disk_gb": 200}
node = {"cores": 36, "ram_gb": 576, "usable_disk_gb": 9000}    # example values only
VCPU_PER_CORE = 4             # how much you share a core: measure, do not guess
RESERVE = 1                   # one node may fail


def nodes_needed(machines, node):
    n = machines["count"]
    need = {
        "processor": n * machines["vcpu"] / (node["cores"] * VCPU_PER_CORE),
        "memory": n * machines["ram_gb"] / node["ram_gb"],
        "storage": n * machines["disk_gb"] / node["usable_disk_gb"],
    }
    return need, max(3, math.ceil(max(need.values())) + RESERVE)


need, total = nodes_needed(machines, node)
for name, value in need.items():
    print(f"{name:10} {value:5.1f} nodes")
print("nodes with reserve:", total)
smaller = dict(machines, count=300)
print("after deleting 100 unused machines:", nodes_needed(smaller, node)[1])
```
```text
processor   11.1 nodes
memory      11.1 nodes
storage      8.9 nodes
nodes with reserve: 13
after deleting 100 unused machines: 10
```
**Read the result.** Look at which line is the largest: this is what you pay for. If it is storage, *external storage* such as Azure NetApp Files can replace whole nodes. And deleting comes before moving.

**The steps in practice**
1. **Clean up:** in many data centres, a good part of the machines is no longer needed.
2. Discover with *Azure Migrate* for at least four weeks, so that a month end is included.
3. Request the quota for the nodes early. It is not granted automatically.
4. Plan addresses: a `/22` network for management that is used nowhere else.
5. Connection through ExpressRoute, with Global Reach or a similar way. Then HCX.
6. A test wave with ten unimportant machines, then waves by application, **not by server name**.
7. Move the gateway and end the network extension.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** 400 machines, nine months. Month 1 to 2: delete 90, clarify the licence. Month 3: network and the first three nodes. Month 4 to 7: six waves, and nodes are added as needed. Month 8: switch off the network extension. Month 9: hand back the building. **At the same time** a second list begins: databases go to Azure SQL Managed Instance, file servers to Azure Files, and web servers to App Service. After 18 months, four of ten nodes are left.

### Worked failure walkthrough: slow because of a detour
1. **What happened.** The web servers of an application had been moved, but its database would only follow in the next wave.
2. **Signal.** Pages take 9 seconds in place of 1. No error, and all machines look healthy.
3. **Why.** One page makes 200 database calls. Each now travels to the old building and back, about 20 ms. And because the gateway was still there, even traffic between two moved machines went the long way round.
4. **Contain.** Move the web servers back. With HCX this works in the same evening.
5. **Fix.** Move everything that talks a lot in **one wave**. Move the gateway to Azure as soon as most of a network has arrived.
6. **Prevent.** Before planning the waves, look at the dependency map, and count the calls between machines.

**A second failure: two rents.** The move took 16 months in place of 9, because "a few difficult machines" remained. During this time, the company paid for both buildings. **Fix:** deal with the difficult machines **first**, and give every machine without an owner an end date.

## 11. Well-Architected view
| Pillar | What to look at |
|---|---|
| Reliability | One node may fail; for a second region you need a second private cloud |
| Security | Your machines still need updates, as before |
| Cost optimization | Fill the nodes, use reservations, shrink step by step |
| Operational excellence | Microsoft updates VMware: know the dates |
| Performance efficiency | Keep machines that talk a lot close together |

## 12. Security, governance and cost
- **You do not get full administrator rights** in vCenter, but a role with limits. Check tools that need more.
- **Internet access is not automatically safe.** Decide on one way out and in, with a firewall.
- **Back up to a different place** than the vSAN of the same private cloud.
- **Old operating systems:** check whether *Extended Security Updates* are included on AVS (verify).
- **Cost drivers:** number of nodes, VCF subscription, add-ons such as the vDefend firewall, ExpressRoute, external storage. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Moving everything, unused machines too | More nodes than necessary | Clean up first |
| Cost comparison without the licence | A surprise for the finance department | Node plus VCF |
| Network extension as a permanent solution | Detours and a single point of failure | An end date |
| Waves by server name | Applications are torn apart | Waves by application |
| No plan for afterwards | High rent for years | A second list from day one |

## 14. Solution Architect decision lens
**Trade-offs.** Speed against running cost. No change today against the same old application tomorrow.

**Ask:** Which date is fixed, and why? Who holds the VMware licence, and until when? Which applications should still exist in three years?

**Checklist:**
- [ ] Unused machines deleted.
- [ ] Licence clarified in writing.
- [ ] Nodes calculated by the largest need, with a reserve.
- [ ] Address ranges free of overlap.
- [ ] Waves planned by dependencies.
- [ ] End dates for the network extension and the old building.
- [ ] A list for modernisation with owners.

## 15. Glossary
- **AVS (Azure VMware Solution):** VMware on dedicated servers in Azure, run by Microsoft.
- **Private cloud:** your own VMware environment in AVS.
- **Node (host):** one physical server.
- **vSphere, vCenter:** VMware's software for running and managing virtual machines.
- **vSAN:** shared storage made from the disks in the nodes.
- **NSX:** VMware's network software.
- **HCX:** the tool for moving machines.
- **vMotion:** moving a running machine.
- **VCF (VMware Cloud Foundation):** the VMware package that you subscribe to.
- **Network extension:** the same network in two places, so that addresses stay.
- **ExpressRoute:** a private connection to Azure.
- **Oversubscription:** giving out more virtual processors than there are real cores.
- **Wave:** a group of machines that move together.

## 16. Self-check questions and an exercise
1. What is the smallest size of a private cloud?
2. Who updates Windows in the virtual machines?
3. What changed in the licences?
4. Why should the network extension end soon?

**Exercise.** A company has 25 VMware machines, all Windows and Linux, without special drivers. What do you recommend?

**Answers.** 1) Three nodes. 2) You. 3) For new nodes you bring your own portable VCF subscription. 4) It causes detours, and it is a single point of failure. Exercise: normal Azure virtual machines with Azure Migrate. Three nodes would be mostly empty and expensive. Only with a very short deadline or software that needs VMware would AVS be worth discussing.

## 17. Further reading
- [Azure VMware Solution documentation](https://learn.microsoft.com/azure/azure-vmware/introduction) (Microsoft Learn, verify).
- [VCF licence portability on AVS](https://learn.microsoft.com/azure/azure-vmware/vmware-cloud-foundations-license-portability) (Microsoft Learn).
- [Azure Migrate](https://learn.microsoft.com/azure/migrate/migrate-services-overview) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** an estimate of nodes in code, the licence change, and a slow application after the move. The Python example was run with invented node values. No private cloud was created.
**Verify:** node types, limits, licence dates and prices before each offer.

---
**Previous:** [Cloud migration and modernisation](09-Cloud-Migration-and-Modernisation.md) · **Next:** [SAP on Azure](11-SAP-on-Azure.md) · [Learning path](../LEARNING-PATH.md)
