# 04 Azure compute in depth: virtual machines, App Service, Container Apps, AKS, Functions and Batch

**Step 15 of 204** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 5 h


> Information reflects December 2026. Azure SKU names, series letters, tier capabilities and limits change often: items marked "verify" were not checked against live documentation this round. No prices or limits are stated: use the pricing calculator and the service limits pages. Deep dives: [Container Apps](../07%20Containers%20Delivery%20and%20DevSecOps/04-Azure-Container-Apps-Deep-Dive.md) and [Functions](../06%20Integration%20and%20Microservices/02-Azure-Functions-and-Durable-Functions-Deep-Dive.md).

## 1. Title and learning goals
- Place every Azure compute service on the control-versus-effort spectrum and choose from requirements.
- Size and make resilient a virtual machine estate: series, scale sets, zones, disks, patching and spot.
- Choose App Service plan tiers, know when Kubernetes is justified, and design a migration path between options.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [Cloud fundamentals and shared responsibility](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md). **Later, to go deeper:** [Deployment, evolution and cost](../03%20System%20Design/20-Deployment-Evolution-and-Cost.md) (step 43).

## 4. Why
Compute choice decides operations effort, scaling behaviour, cost shape and how easily you can move later. Teams routinely over-choose: Kubernetes for three services, virtual machines for a stateless web application. The cost shows up as an operations burden that nobody budgeted.

## 5. What it is
**Transport analogy (novice).** *Virtual machines* are owning a car: total freedom, you service it. *App Service* is a leased car with servicing included. *Container Apps* is a taxi fleet: you say where to go, the fleet scales. *AKS* is running the taxi company. *Functions* is a hire bike for one short trip. *Batch* is chartering a convoy for one big job.

**The spectrum.**
![Animated diagram: 5. What it is](../images/02-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    VM[Virtual machines: most control, most effort] --> VMSS[Scale sets] --> AKS[AKS: Kubernetes you operate] --> CA[Container Apps: serverless containers] --> AS[App Service: managed web hosting] --> FN[Functions: event-driven code, least effort]
```

</details>
**The options.**
| Service | Unit | You manage | You do not manage | Scales to zero |
|---|---|---|---|---|
| Virtual Machines | A VM | OS, patching, runtime, application, availability design | Hardware, hypervisor | No |
| Virtual Machine Scale Sets | A set of identical VMs | Image, autoscale rules, upgrade policy | Instance placement | No |
| App Service | A web application | Application and configuration | OS, runtime patching, load balancing | No, except some plans (verify) |
| Container Apps | A container app or job | Image, scale rules, ingress | Kubernetes, nodes, control plane | Yes |
| AKS | A pod on your cluster | Nodes, upgrades, add-ons, networking, workloads | Control plane | With add-ons |
| Functions | A function | Code and plan choice | Everything else | Yes, on Consumption and Flex |
| Batch | A pool and a job | Pool configuration and task definition | Scheduling infrastructure | Yes, pools can scale to zero |
| Service Fabric | A service on a cluster | The cluster and the application model | Hardware | No |

**Virtual machine families, in plain terms.** Series letters encode purpose: *B* burstable for intermittent low load; *D* general purpose; *E* memory-optimised for databases and caches; *F* compute-optimised; *L* storage-optimised with local NVMe; *M* very large memory for SAP and large SQL; *N* with GPUs; plus confidential computing and Arm-based options. **Verify current series names and generations**, which change with every hardware refresh. Choose on the ratio you need (memory per core, local disk, network bandwidth), not on the headline core count.

**Disks.** *Standard HDD* and *Standard SSD* for development and low I/O; *Premium SSD* for production; *Premium SSD v2* and *Ultra Disk* where you need to set IOPS and throughput independently of size; *ephemeral OS disks* for stateless nodes that are rebuilt rather than repaired. Bursting helps spiky patterns. Disk performance is often the real bottleneck when a VM looks slow.

**App Service plan tiers.** Free and Shared for experiments; Basic for development; Standard and Premium for production, where Premium adds more instances, virtual network integration and better hardware; Isolated (App Service Environment) for network isolation and compliance. Features such as deployment slots, autoscale and private endpoints appear at specific tiers: **verify which tier gives you the feature your design assumes before promising it.**

## 6. How it works
**1. The decision flow, with the questions that actually decide it.**
![Animated diagram: 6. How it works](../images/02-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Workload] --> Q1{Does it need OS control, a specific kernel, or software that must be installed on the host?}
    Q1 -->|yes| VMb[Virtual machines or scale sets]
    Q1 -->|no| Q2{Is it a short, event-triggered piece of work?}
    Q2 -->|yes| FNb[Functions]
    Q2 -->|no| Q3{Is it containerised, or will it be?}
    Q3 -->|no| Q4{A web application or API with no container plans?}
    Q4 -->|yes| ASb[App Service]
    Q4 -->|no, large parallel compute| BTb[Batch]
    Q3 -->|yes| Q5{Do you need the Kubernetes API: operators, custom resources, service mesh, node-level control?}
    Q5 -->|yes| AKSb[AKS]
    Q5 -->|no| Q6{Do you have a platform team to run a cluster?}
    Q6 -->|no| CAb[Container Apps]
    Q6 -->|yes, and several teams share the platform| AKSb
```

</details>
The honest test for AKS is the second question, not the first: a cluster needs upgrades, node pools, networking, add-ons and a team that owns them at 3 a.m.

**2. Resilience inside a region.**
![Animated diagram: 6. How it works](../images/02-04-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Region[One Azure region]
        subgraph Z1[Availability zone 1]
            I1[Instance] 
        end
        subgraph Z2[Availability zone 2]
            I2[Instance]
        end
        subgraph Z3[Availability zone 3]
            I3[Instance]
        end
    end
    LB[Load balancer or platform ingress] --> I1 & I2 & I3
    Note[Zone-redundant: survives the loss of one datacentre]
```

</details>
| Mechanism | Protects against | Notes |
|---|---|---|
| Availability zones | Loss of a datacentre in the region | The modern default; needs at least two instances and zone-redundant dependencies |
| Availability set | Rack and update-domain failures in a single datacentre | Older model; use zones where available |
| Scale set with flexible orchestration | Both, with mixed sizes and better control | The current recommendation for VM-based scale (verify) |
| Multiple regions | Regional outage | Needs data replication and a traffic design ([Traffic management, gateways and networking primer](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md)) |

A single VM, however large, has no zone protection. If an architecture diagram shows one box per tier, that is the first thing to challenge.

**3. Scaling: three different models.**
![Animated diagram: 6. How it works](../images/02-04-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph A[Metric-based autoscale]
        M[CPU or memory crosses a threshold] --> Add[Add instances, with a cool-down]
    end
    subgraph B[Event-driven: KEDA]
        Q[Queue depth, event lag, cron] --> Add2[Add replicas, down to zero]
    end
    subgraph C[Request-based]
        R[Concurrent requests per instance] --> Add3[Add instances]
    end
```

</details>
Metric-based scaling reacts after the load has arrived, so set the threshold below the pain point and allow for instance start time. Event-driven scaling reacts to the backlog, which is usually a better signal. Always set a maximum: unbounded autoscale turns a traffic spike or a retry storm into an invoice.

**4. Patching and who owns it.**
![Animated diagram: 6. How it works](../images/02-04-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    V[Virtual machines] --> Y1[You own OS patching: Azure Update Manager, maintenance windows, reboot policy]
    K[AKS] --> Y2[You own node image upgrades and cluster version upgrades, Microsoft owns the control plane]
    C2[Container Apps and App Service] --> Y3[Microsoft owns the platform, you own the base image or runtime version]
    F[Functions] --> Y4[Microsoft owns almost everything, you own the language version]
```

</details>
The migration from infrastructure to platform services is largely a transfer of patching obligation. Make that explicit in the design, because it changes the operations budget.

**5. Cost levers by service.**
| Lever | Where it applies |
|---|---|
| Right-size and re-measure | Everywhere, first |
| Auto-shutdown and schedules | Non-production VMs and App Service |
| Scale to zero | Container Apps, Functions, Batch pools |
| Spot instances | Scale sets, AKS node pools, Batch, interruptible work |
| Reservations and savings plans | Steady VM, App Service and AKS node baseline |
| Azure Hybrid Benefit | Windows Server and SQL Server on VMs and some platform services ([Microsoft licensing, agreements and commercial models](../11%20Architect%20Practice%20and%20Capstones/04-Microsoft-Licensing-Agreements-and-Commercial-Models.md)) |
| Burstable B-series | Low average load with occasional peaks |
| Ephemeral OS disks | Stateless scale-set and AKS nodes |

**6. Migration paths between options.**
![Animated diagram: 6. How it works](../images/02-04-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    VMm[Virtual machines] -->|containerise| CAm[Container Apps]
    VMm -->|rehost as a web app| ASm[App Service]
    ASm -->|needs sidecars, Dapr or finer scaling| CAm
    CAm -->|needs operators, mesh, node control| AKSm[AKS]
    AKSm -->|cluster overhead exceeds benefit| CAm
    FNm[Functions] -->|outgrows the model: long-running, stateful| CAm
```

</details>
Movement in both directions is normal. Design for it by keeping configuration out of the host, state out of the instance, and the build output a container image where you can.

## 7. Need and when to use it
**Use App Service** for a straightforward web application or API where the team does not want containers. **Use Container Apps** as the default for containerised microservices, workers and jobs without a platform team. **Use AKS** when you need Kubernetes itself, or when several teams share a platform and someone owns it. **Use Functions** for event-shaped work and glue. **Use virtual machines** for lift-and-shift, OS-level dependencies, specialised software, and anything a vendor only supports on a server. **Use Batch** for large parallel compute. **Avoid** AKS for two or three services with a small team, Functions for long-running stateful work, virtual machines for stateless web applications, and any design with no maximum on autoscale.

**Signals that you genuinely need AKS.**
| Signal | Why |
|---|---|
| Custom operators or custom resource definitions | Only Kubernetes offers the extension model |
| A service mesh with mutual TLS and traffic policy | Container Apps covers a subset |
| Node-level control: GPUs with specific drivers, taints, tolerations, host networking | Platform services abstract the node away |
| Many teams sharing a platform with namespaces and quotas | The multi-tenant model is built in |
| Portability to another Kubernetes elsewhere is a hard requirement | The workload definition travels |
If none of these is true, the cluster is overhead.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Virtual machines | Azure Virtual Machines, Virtual Machine Scale Sets | EC2, Auto Scaling groups | Compute Engine, managed instance groups | VMware, Proxmox, OpenStack |
| Managed web hosting | App Service, App Service Environment | Elastic Beanstalk, Amazon ECS Express Mode | App Engine, Cloud Run | Heroku, Render, Fly.io |
| Serverless containers | Azure Container Apps | ECS on Fargate, Amazon ECS Express Mode | Cloud Run | Knative, Nomad |
| Managed Kubernetes | AKS, AKS Automatic (verify) | EKS, EKS Auto Mode (verify) | GKE Standard and Autopilot | OpenShift, Rancher, k3s |
| Functions | Azure Functions | AWS Lambda | Cloud Run functions | OpenFaaS, Knative |
| Batch and HPC | Azure Batch, CycleCloud for HPC | AWS Batch, ParallelCluster | Batch, HPC Toolkit | Slurm, Nextflow |
| Interruptible capacity | Spot virtual machines and spot node pools | Spot Instances | Spot VMs | n/a |
| Specialised hardware | GPU series, confidential computing, Arm-based sizes (verify) | GPU instances, Nitro Enclaves, Graviton | GPU and TPU, Confidential VMs, Tau Arm | Bare metal providers |
| Windows workloads | First-class across VMs, App Service, AKS Windows node pools | EC2 Windows, ECS Windows | Compute Engine Windows | On-premises Windows Server |
| Patch management | Azure Update Manager, maintenance configurations | Systems Manager Patch Manager | VM Manager patch | WSUS, Ansible |

**Choose Azure** when the estate is Microsoft: Windows workloads, Entra ID integration, Azure Hybrid Benefit and App Service's .NET support make it the lowest-friction option. **Choose AWS** for the widest instance catalogue and an existing AWS estate. **Choose GCP** when Cloud Run's simplicity or GKE Autopilot's operational model is the deciding factor. For portability, keep the deployable a container image and the configuration external: that is what makes a later move a project rather than a rewrite.

## 9. How to use it (hands-on, Azure first)
1. **Deploy the same application three ways:** App Service, Container Apps and a scale set. Record the deployment effort, the time to first request, and what you had to configure for each.
2. **Resilience test:** deploy a scale set across three zones behind a load balancer, then stop every instance in one zone and confirm traffic continues.
3. **Autoscale with a maximum:** configure a metric rule on the scale set and an event rule on Container Apps, then drive load and compare how quickly each reacts. Set a maximum on both and observe the queue backing up rather than the cost rising.
4. **Disk reality check:** run a disk benchmark on Standard SSD and Premium SSD with the same VM size, then on a size with higher uncached throughput. Note where the limit actually sits.
5. **Spot:** add a spot node pool or scale set with an interruptible workload, simulate an eviction, and confirm the work resumes.
6. **Patching:** enrol a VM in Azure Update Manager with a maintenance window, and compare the obligation with a Container Apps deployment where you only rebuild the base image.
7. **Cost model:** price the same workload as App Service Premium, Container Apps consumption and a reserved scale set, with and without Azure Hybrid Benefit for a Windows case.
8. **Migration rehearsal:** containerise the App Service application and run it on Container Apps with no code change, to prove the exit path.
```bash
az vmss create -g rg-app -n vmss-web --image Ubuntu2204 --instance-count 3 \
  --zones 1 2 3 --orchestration-mode Flexible --upgrade-policy-mode Automatic   # verify flags
az monitor autoscale create -g rg-app --resource vmss-web --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --min-count 3 --max-count 10 --count 3
```
- AWS: Auto Scaling group across three availability zones, plus Fargate for the container comparison. GCP: managed instance group plus Cloud Run.

## 10. Architecture patterns and a reference scenario
**Reference scenario: mixed estate after a migration.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-04-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> FD[Front Door with WAF]
    FD --> AS2[App Service: public marketing site]
    FD --> APIM[API Management]
    APIM --> CA2[Container Apps: product APIs, scale on requests]
    CA2 --> SB[(Service Bus)]
    SB --> Work[Container Apps job: order processing, scale on queue depth, minimum zero]
    CA2 --> SQL[(Azure SQL)]
    Legacy[Legacy reporting engine, vendor-supported on Windows Server] --> VMSS2[Scale set across three zones, Azure Hybrid Benefit applied]
    Night[Nightly risk calculation] --> Batch2[Azure Batch pool on spot, scales to zero]
    Events[Blob and Event Grid events] --> Fn2[Functions on Flex Consumption]
    All[All compute] -.managed identity.-> KV[(Key Vault)]
```

</details>
Patterns: *platform services by default, virtual machines by exception*; *zone redundancy everywhere that matters*; *queue between the API and the worker so scaling is decoupled*; *spot for interruptible batch*; *one identity model across every compute type*; *a documented exit path for each component*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | At least two instances across availability zones for anything in the critical path; health probes that test the application, not the port; autoscale maximums; rolling or blue-green deployment; a tested failure drill for losing a zone. |
| Security | Managed identity on every compute type, no public IPs on workload network interfaces, private networking to data services, image scanning and signing, patching ownership written down, and just-in-time or Bastion access for virtual machines. |
| Cost Optimization | Right-size first, then schedule, then scale to zero, then commit; spot for interruptible work; Azure Hybrid Benefit for Windows and SQL; set autoscale maximums so a retry storm cannot become a bill. Check current pricing. |
| Operational Excellence | Infrastructure as code for every compute type, deployment slots or revisions for safe release, Update Manager for virtual machines, centralised logs and metrics, and a named owner per workload. |
| Performance Efficiency | Choose the series on the ratio you need rather than core count; watch disk and network limits, which bite before CPU; keep instance start time in mind when setting autoscale thresholds; avoid cold starts on latency-critical paths. |

## 12. Security, governance and cost
Decide and document who patches what for every compute service, because that line moves with the service. Use managed identities rather than secrets. Keep virtual machines off the public internet, with Bastion or just-in-time access for administration. Scan and sign container images, and pin base image versions. Apply Azure Policy to deny public IPs and to require disk encryption and approved images. For AKS, treat the cluster as a platform product with its own upgrade cadence, and remember that node pools inherit the subscription's networking and quota constraints.

## 13. Common pitfalls and anti-patterns
- Kubernetes for a handful of services with no platform team.
- One instance per tier, with no zone redundancy.
- Autoscale with no maximum.
- Scaling on CPU when the real signal is queue depth.
- Choosing a VM size by core count and hitting the disk or network limit first.
- Functions used for long-running stateful work.
- Virtual machines for stateless web applications, inheriting a patching obligation for nothing.
- No exit path: configuration baked into the host so the workload cannot move.
- Assuming a feature exists in the App Service tier you priced.

## 14. Solution Architect decision lens
**Trade-offs:** control and portability against operations effort and cost: every step towards the platform end of the spectrum removes work and some freedom, and the right answer depends on the team as much as the workload. **Stakeholder questions:** What does the team actually operate today, and at 3 a.m.? What is the scaling signal: requests, queue depth or a schedule? Does anything require OS access? What is the exit path if this choice is wrong in two years? Who owns patching? **Checklist:** [ ] simplest service that meets the requirement [ ] zone redundancy for critical tiers [ ] scaling signal and maximum chosen [ ] identity model consistent across compute types [ ] patching ownership documented [ ] cost levers applied [ ] exit path rehearsed [ ] tier features verified against the design.

## 15. Glossary
- **Virtual machine series:** a family of machine sizes built for one kind of work.
- **Burstable:** a small machine that saves up credit when quiet and spends it when busy.
- **Scale set:** a group of identical virtual machines that grows and shrinks.
- **Flexible and uniform orchestration:** two ways a scale set manages machines; flexible is the usual choice for new work.
- **Availability set:** spreads machines over racks inside one datacentre.
- **Availability zone:** one or more datacentres in a region with their own power, cooling and network.
- **Update domain:** machines that may be restarted together during maintenance.
- **Ephemeral OS disk:** an operating system disk on the host itself: fast, and lost when the machine is moved.
- **Premium SSD v2:** a fast disk whose size and speed are set separately.
- **Ultra Disk:** the fastest managed disk type, for very demanding databases.
- **App Service plan:** the machines that your web apps share and that you pay for.
- **Deployment slot:** a second copy of a web app, used to test a release and then swap it in.
- **App Service Environment:** App Service on hardware reserved for you, inside your network.
- **Container Apps environment and revision:** the environment is the shared space for apps; a revision is one fixed version of an app.
- **KEDA:** a tool that scales containers by events, such as the length of a queue.
- **AKS node pool:** a group of machines of the same kind in a cluster.
- **Control plane:** the part that decides and configures, not the part that carries traffic.
- **Spot and eviction:** spare capacity at a lower price that can be taken back (evicted) at short notice.
- **Autoscale cool-down:** the waiting time between two scaling steps.
- **Cold start:** the delay when code runs for the first time after being idle.
- **Azure Update Manager:** plans and checks updates for virtual machines.
- **Azure Hybrid Benefit:** using licences you already own to pay less in Azure.

## 16. Self-check questions and an exercise
1. Name three signals that genuinely justify AKS over Container Apps.
2. Why is a single large virtual machine not a resilient design?
3. What is usually a better autoscale signal than CPU for a worker, and why?
4. Who patches the operating system for App Service, AKS and virtual machines?
5. When would you choose a burstable series, and when would it be a mistake?
6. What does an ephemeral OS disk assume about the workload?
7. Why must every autoscale rule have a maximum?
8. What makes a later migration between compute options cheap?

**Exercise.** A team of four runs a .NET API, a background worker, a nightly report and a vendor application that must run on Windows Server. Choose compute for each, design the resilience and scaling, name the cost levers and state the exit path for each component.

**Answers.** 1) Custom operators or custom resource definitions, a service mesh with traffic policy, and node-level control such as specific GPU drivers or host networking; a multi-team shared platform is a fourth. 2) It has no zone protection and no redundancy: any datacentre or host failure takes the service down. 3) Queue depth or event lag, because it reflects the backlog directly rather than the symptom after the load has arrived. 4) Microsoft for App Service; you for AKS node images and cluster versions, Microsoft for the AKS control plane; you for virtual machines. 5) Low average load with occasional peaks; a mistake when sustained load exhausts the credits and performance collapses. 6) That the instance is stateless and is replaced rather than repaired. 7) Because unbounded scaling converts a traffic spike or a retry storm into cost, and can overwhelm downstream systems. 8) Container images as the deployable, configuration and state outside the host, and infrastructure as code. Exercise: API and worker on Container Apps with request and queue scale rules; nightly report as a Container Apps job or Batch on spot; vendor application on a zone-redundant scale set with Azure Hybrid Benefit; exit paths are container images for the first three and a documented rehost for the vendor application.

## 17. Further reading
- [Choose an Azure compute service](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree) ([learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree), verify)
- Azure virtual machine sizes and disk types documentation (verify)
- Availability zones and reliability guides per service ([learn.microsoft.com/azure/reliability](https://learn.microsoft.com/azure/reliability), verify)
- Azure Update Manager documentation (verify)
- AKS baseline architecture in the Azure Architecture Center (verify)

## 18. Gaps identified and filled
**Also covered:** virtual machine families and disks, scale sets and zone design, App Service tiers and their feature gates, the honest AKS test, three scaling models, patching ownership per service, cost levers per service, migration paths in both directions, and a mixed-estate reference architecture.

**See also:** [Azure Container Apps deep dive](../07%20Containers%20Delivery%20and%20DevSecOps/04-Azure-Container-Apps-Deep-Dive.md) and [Azure services quick reference](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/15-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md).

**See also:** [The .NET platform for architects: runtimes, versions, project types, hosting](../05%20Building%20Applications/01-NET-Platform-Fundamentals-for-Architects.md) for how .NET applications are packaged and hosted across these options.

---
**Previous:** [Identity: Entra ID and RBAC](03-Identity-Entra-ID-and-RBAC.md) · **Next:** [Storage and data services](05-Storage-and-Data-Services-Choices.md) · [Learning path](../LEARNING-PATH.md)
