# 12 High-performance computing on Azure

**Step 124 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 2 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Recognise a task that needs high-performance computing (HPC).
- Tell the two kinds apart: many separate tasks, and one task that must talk all the time.
- Choose between Azure Batch, CycleCloud with Slurm, and Kubernetes.
- Estimate when more machines no longer help.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Compute choices](../02%20Core%20Azure/04-Compute-Choices.md) and [Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and alternatives](../06%20Integration%20and%20Microservices/03-Scheduled-and-Background-Jobs.md).

## 4. Why
An engineer calculates how air flows around a car. On her computer it takes 40 days. A bank must recalculate the risk of a million contracts every night, before 6 o'clock. A film studio has to draw 150,000 pictures.

All three need a great deal of computing for a short time, and then nothing. Buying hundreds of servers for this makes little sense. Renting them for four hours does. **The architect's question is: can the work be divided, and how much do the parts have to talk to one another?**

## 5. What it is
**Plain language.** HPC means that many computers work on one large task at the same time.

**Analogy.** Peeling 1,000 potatoes: a hundred people in separate rooms, no problem. Dancing a ballet: a hundred people must see each other at every moment. **Both are a hundred people, but they need very different rooms.**

**The two kinds**

| | Independent (*embarrassingly parallel*) | Closely coupled |
|---|---|---|
| Example | Pictures of a film, risk of contracts, testing many variants | Airflow, weather, crash simulation |
| Do the parts talk? | Hardly ever | Constantly, thousands of times a second |
| Network | A normal one is enough | A special one: **InfiniBand** |
| One machine fails | Repeat this part | Often the whole calculation stops |
| Cheap interruptible machines | Very suitable | Only with intermediate results |
| Azure | **Batch**, Container Apps jobs | **CycleCloud** with **Slurm**, HB machines |

## 6. How it works
![Animated diagram: Two kinds of large tasks](../images/08-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T["Large task: 40 days on one PC"]
    Q["Do parts talk?: how often"]
    B["Azure Batch: separate tasks"]
    S["Slurm cluster: CycleCloud"]
    N["Normal machines: some interruptible"]
    H["HB machines: InfiniBand"]
    T -->|"1. Look at the program before choosing machines"| Q
    Q -->|"2. Pictures or contracts can be done separately"| B
    Q -->|"3. Airflow or weather needs close contact"| S
    B -->|"4. A failed part is simply repeated"| N
    S -->|"5. A very fast network connects the nodes"| H
```

</details>

*Do the parts talk to one another? That decides the design.*

### The parts of an HPC system
| Part | Task | On Azure |
|---|---|---|
| Scheduler | Gives out tasks, keeps the queue | Batch, Slurm |
| Compute nodes | Calculate | HB (processor and memory), ND and NC (graphics) |
| Fast storage | Supplies data to all at the same time | Azure Managed Lustre, Azure NetApp Files |
| Cheap storage | Input and results | Blob Storage |
| Network | Connection between nodes | InfiniBand on suitable types |

**Storage is the bottleneck that people forget.** 200 machines that all read the same file at the same moment can wait longer than they calculate.

### Why more machines do not always help
Part of every task cannot be divided: reading in, putting together, writing out. If 5 percent cannot be divided, then even with an unlimited number of machines the task is at most **20 times** as fast (*Amdahl's law*). So measure first, then order.

## 7. Need and when to use it
**You need HPC when** one machine is too slow, even a large one, and the task can be divided.

**You do not need it when** one large machine does it in one hour. This is simpler and often cheaper. Try it first.

**Is training AI models HPC?** Technically yes: closely coupled, with graphics processors. But there are special services for it, such as Azure Machine Learning. This document is about calculation and simulation.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP |
|---|---|---|---|
| Many independent tasks | Azure Batch | AWS Batch | Batch |
| Classical cluster with Slurm | CycleCloud, CycleCloud Workspace for Slurm | ParallelCluster, Parallel Computing Service | Cluster Toolkit |
| Fast shared storage | Managed Lustre | FSx for Lustre | Managed Lustre |
| Fast network between nodes | InfiniBand | Elastic Fabric Adapter | RDMA on suitable types |
| Machines at a lower price that can be taken away | Spot | Spot | Spot |

**Changes, checked December 2026.** *Microsoft HPC Pack* is being retired (announced in August 2026, with support ending in 2027): plan new clusters with CycleCloud or Batch. The older types **HC** and **HBv2** end on 31 May 2027. Choose newer HB generations.

## 9. How to use it (hands-on, Azure first)
**Goal:** find out how many machines are worth it, before ordering any.
```python
def hours(nodes, total=40.0, fixed_share=0.05, talk=0.0):
    """Fixed part + divided part + time for talking, which grows with each node."""
    return total * fixed_share + total * (1 - fixed_share) / nodes + talk * nodes


print("nodes   independent         closely coupled")
for nodes in (1, 4, 16, 64, 256):
    a, b = hours(nodes), hours(nodes, talk=0.02 if nodes > 1 else 0)
    print(f"{nodes:5}  {a:5.1f} h {a * nodes:6.0f} node-h  {b:5.1f} h {b * nodes:6.0f} node-h")
```
```text
nodes   independent         closely coupled
    1   40.0 h     40 node-h   40.0 h     40 node-h
    4   11.5 h     46 node-h   11.6 h     46 node-h
   16    4.4 h     70 node-h    4.7 h     75 node-h
   64    2.6 h    166 node-h    3.9 h    248 node-h
  256    2.1 h    550 node-h    7.3 h   1861 node-h
```
**Read the result.** You pay for *node hours*. From 16 to 64 nodes, the independent task falls from 4.4 to 2.6 hours, but costs more than twice as much. The coupled one gains less than an hour for more than three times the cost. And there, 256 nodes are even **slower** than 64: they talk more than they calculate.

**A first job with Azure Batch**
1. Create a Batch account and a storage account.
2. Pack the program into a container.
3. Create a *pool* that grows with the number of waiting tasks and **falls to 0** afterwards.
4. Create a *job* with one *task* per input file, with at most three attempts.
5. Test with **one** task, then with ten, then with all.

**For Slurm:** set up *CycleCloud Workspace for Slurm* from the Azure Marketplace. Scientists then keep the commands that they know, `sbatch` and `squeue`, and machines start when jobs are waiting.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** The nightly risk calculation of a bank: one million contracts, divided into 2,000 packets of 500. A Batch pool of interruptible machines works from midnight, with a small share of normal ones, so that something always moves forward. Results go to Blob Storage, one file per packet. A last step adds them up. If 5 percent of the packets are missing at 4:30, the pool changes to normal machines only.

### Worked failure walkthrough: 300 machines that waited
![Animated diagram: 300 machines waiting for one file](../images/08-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    F["Network drive: one 400 GB file"]
    C["300 machines: 12% busy"]
    M["Bill: as if 100% busy"]
    L["Managed Lustre: read by many"]
    H["64 HB nodes: InfiniBand"]
    R["Measured: best number"]
    F -.->|"1. All machines read the same file at once"| C
    C -.->|"2. Waiting costs the same as calculating"| M
    L -->|"3. Storage made for many readers"| H
    H -->|"4. A series of 1, 4, 16 and 64 shows the best size"| R
```

</details>

*Storage and network, not processors, were the limit.*

1. **What happened.** A team moved a simulation to Azure and ordered 300 machines. It took longer than on 80 machines in the old data centre.
2. **Signal.** The processors were 12 percent busy. The costs were as if they were fully loaded.
3. **Why.** All 300 read the same 400 GB file at the start, from a normal network drive. And the machines had no InfiniBand, although the program talks constantly.
4. **Contain.** Stop the job. Every further hour costs money and brings nothing.
5. **Fix.** Put the data on Managed Lustre, choose HB machines with InfiniBand, and put them close together. After measuring: 64 nodes are the best number.
6. **Prevent.** Always begin with a series of 1, 4, 16 and 64 nodes. A rule: below 50 percent use, the job stops and somebody looks.

**A second failure: the forgotten cluster.** After the project, 40 machines ran over the holidays. **Fix:** pools fall to zero by themselves, a budget raises an alarm, and every cluster has an owner and an end date.

## 11. Well-Architected view
| Pillar | What matters here |
|---|---|
| Reliability | Repeat single tasks; save intermediate results (*checkpoints*) |
| Security | Research data and models are valuable: private network, own identities |
| Cost optimization | Fall to zero, interruptible machines, the right number of nodes |
| Operational excellence | Environment in containers, so that results can be repeated |
| Performance efficiency | Measure use, storage and network, not only time |

## 12. Security, governance and cost
- **Quota:** large numbers of special machines must be requested weeks in advance, for each region.
- **Capacity is not guaranteed.** Have a second type or region ready.
- **Software licences** are often per core and can cost more than the machines.
- **Export rules** can apply to certain simulations and graphics processors. Ask the legal department.
- **Cost drivers:** node hours, fast storage that keeps running, licences, data transfer. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| "More machines, more speed" | Expensive and sometimes slower | Measure 1, 4, 16, 64 |
| A normal network drive for all | Everyone waits for data | Lustre, or copy to the local disk |
| Interruptible machines without checkpoints | Hours of work are lost | Save regularly |
| A pool that does not shrink | Costs without work | Down to 0 |
| Results without a version | Nobody can repeat them | Container, input and version stored together |

## 14. Solution Architect decision lens
**Trade-offs.** Faster results against more node hours. Cheap interruptible machines against a fixed deadline.

**Ask:** Can the parts work alone? What is the latest time for the result? How large is the part that cannot be divided? What does a licence cost per core?

**Checklist:**
- [ ] Kind known: independent or closely coupled.
- [ ] A measuring series carried out and the number of nodes chosen from it.
- [ ] Storage tested with all nodes at once.
- [ ] Pool falls to zero; budget with an alarm.
- [ ] Quota and a second choice arranged.
- [ ] No planned use of types that are being retired.

## 15. Glossary
- **HPC (high-performance computing):** many computers working on one large task.
- **Node:** one computer in the cluster.
- **Cluster:** a group of nodes that work together.
- **Scheduler:** software that gives out jobs to nodes.
- **Slurm:** a very common open source scheduler.
- **Embarrassingly parallel:** tasks that can be divided without the parts talking.
- **Closely coupled:** the parts exchange data all the time.
- **MPI (Message Passing Interface):** the usual way in which such programs talk.
- **InfiniBand:** a very fast network with little delay.
- **Lustre:** a file system that many nodes can read at the same time.
- **Amdahl's law:** the part that cannot be divided limits the speed.
- **Node hour:** one node, used for one hour.
- **Checkpoint:** an intermediate result that is saved, so that you can continue.
- **Spot:** cheaper machines that the provider can take back.

## 16. Self-check questions and an exercise
1. 100,000 pictures have to be made smaller. Which kind is it, and which service fits?
2. 10 percent of a task cannot be divided. What is the greatest possible speed-up?
3. Why can 256 nodes be slower than 64?
4. When are interruptible machines suitable for a coupled simulation?

**Exercise.** A calculation takes 6 hours with 10 nodes and 4 hours with 30. Which do you choose if the result is needed the next morning?

**Answers.** 1) Independent; Azure Batch. 2) Ten times. 3) The nodes spend more time talking than calculating. 4) When checkpoints are saved regularly. Exercise: 10 nodes. That is 60 node hours in place of 120, and the result is still there in the morning. Licences per core would make the difference even greater.

## 17. Further reading
- [High-performance computing on Azure](https://learn.microsoft.com/azure/architecture/topics/high-performance-computing) (Microsoft Learn).
- [Azure Batch](https://learn.microsoft.com/azure/batch/batch-technical-overview) (Microsoft Learn, verify).
- [Azure CycleCloud](https://learn.microsoft.com/azure/cyclecloud/overview) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** time and cost by number of nodes in code, and a cluster that only waited. The Python example is a simple model and was run. No cluster was created.
**Verify:** end dates of machine types and of HPC Pack, and the availability of HB machines in your region.

---
**Previous:** [SAP on Azure](11-SAP-on-Azure.md) · **Next:** [Compliance, privacy and data residency](13-Compliance-Privacy-and-Data-Residency.md) · [Learning path](../LEARNING-PATH.md)
