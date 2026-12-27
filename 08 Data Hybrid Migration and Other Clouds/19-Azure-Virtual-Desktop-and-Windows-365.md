# 19 Azure Virtual Desktop and Windows 365: cloud desktops, when to use each, and how to design them

**Step 131 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Microsoft Learn's AVD and Windows 365 comparison and vendor comparisons. Editions, licence prerequisites, user limits and pricing change often and are marked "verify". No prices are stated. Fills a gap: desktop virtualisation appeared nowhere in this learning set.

## 1. Title and learning goals
- Explain what Azure Virtual Desktop (AVD) and Windows 365 are, and how they differ in provisioning, management and billing.
- Choose between them, or combine them, from user and workload signals.
- Design an AVD deployment: host pools, session hosts, profiles, images, networking, identity, scaling and security.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Azure networking](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md) and [Identity](../02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md).

## 4. Why
Desktop virtualisation is a standard Microsoft Solution Architect workload: remote and contract workers, mergers, regulated data that must not leave the datacentre, developer workstations, and end of life for on-premises VDI. Architects are routinely asked 'AVD or Windows 365?' and the right answer depends on user patterns and who you want operating it.

## 5. What it is
**Office analogy (novice).** *Azure Virtual Desktop* is leasing an office floor: you fit it out, decide how many desks, who shares them and when the lights go off. *Windows 365* is renting serviced private offices: one room per person, a fixed monthly fee, the landlord maintains everything.

**The two products.**
| | **Azure Virtual Desktop (AVD)** | **Windows 365** |
|---|---|---|
| What you get | A desktop and app virtualisation platform you shape | A Cloud PC assigned one-to-one, like a physical device |
| Who manages the VMs | Your organisation | Microsoft |
| Multi-session | Yes: many users on one Windows VM, each in an isolated session | No: one user per Cloud PC |
| Billing | Pay as you go for the compute and storage you use | Fixed fee per named user per month, whether or not the Cloud PC is used |
| Skills needed | Azure administration | Endpoint management, close to managing physical PCs |
| Editions | One service, many configurations | Business (user cap, currently 300 per tenant) and Enterprise (unlimited), plus Frontline for shift workers |
| Networking | Your virtual network, full control | Microsoft-hosted network or Azure Network Connection into your virtual network: you choose one |
| Resilience | Azure Site Recovery and Azure Backup for a full DR strategy | Built-in restore points |

Both are built on the same underlying platform; the difference is provisioning and management, not the end-user experience. Windows 365 Enterprise has licence prerequisites, typically Windows E3, Microsoft Intune and Microsoft Entra ID P1 alongside the Cloud PC licence (verify the current list).

**AVD building blocks.**
| Term | Meaning |
|---|---|
| Host pool | A collection of identical session-host VMs sharing a configuration. *Pooled* means users share hosts; *personal* means one host per user |
| Session host | A Windows VM, multi-session or single-session, joined to a domain or to Entra ID |
| Application group | What users see: a *Desktop* group (full desktop) or a *RemoteApp* group (individual published applications) |
| Workspace | The bundle of application groups a user subscribes to |
| FSLogix profile container | The user's profile stored on a file share and attached at sign-in, so a pooled desktop still feels personal |
| Load balancing | *Breadth-first* spreads users across hosts for performance; *depth-first* fills hosts in turn so idle hosts can be shut down for cost |
| Scaling plan | Schedules that start and stop session hosts by time of day and demand |

## 6. How it works
**1. AVD architecture.**
![Animated diagram: 6. How it works](../images/08-19-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users on Windows, Mac, iOS, Android, browser] --> CP[AVD control plane: Microsoft managed, no gateway to run]
    CP --> WS[Workspace]
    WS --> AGD[Application group: full desktop]
    WS --> AGR[Application group: published RemoteApps]
    AGD & AGR --> HP[Host pool]
    subgraph VNet[Your virtual network]
        HP --> SH1[Session host 1]
        HP --> SH2[Session host 2]
        HP --> SH3[Session host 3]
        SH1 & SH2 & SH3 --> FS[(FSLogix profile share: Azure Files or NetApp Files)]
        SH1 & SH2 & SH3 --> LOB[(Line-of-business apps and data)]
    end
    VNet -.private connectivity.-> OnPrem[On-premises resources]
    HP -.image updates.-> IMG[Azure Compute Gallery image]
    HP -.policy and apps.-> INT[Intune or Configuration Manager]
```

</details>
The control plane, the broker and the gateway are Microsoft-managed: you do not build connection brokers as in classic VDI. You own the session hosts, the image, the profiles and the network.

**2. How a user connects.**
![Animated diagram: 6. How it works](../images/08-19-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant C as AVD client or browser
    participant E as Entra ID
    participant B as AVD broker and gateway
    participant H as Session host
    U->>C: open the workspace
    C->>E: authenticate, with Conditional Access and MFA applied
    E-->>C: token
    C->>B: request a session for the chosen resource
    B->>B: pick a host using the load-balancing method
    B-->>C: connection details via the reverse-connect gateway
    C->>H: session established outbound only, no inbound ports open on the host
    H->>H: attach the FSLogix profile container
    H-->>U: desktop or published application appears
```

</details>
Session hosts need **no inbound internet ports**: they make an outbound connection to the service, which is a strong security property and a common exam point.

**3. Choosing between them.**
![Animated diagram: 6. How it works](../images/08-19-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Who needs a cloud desktop?] --> Q1{Predictable, dedicated, always-on use per person?}
    Q1 -->|yes| Q2{Do you want Microsoft to manage the VMs and a fixed per-user price?}
    Q2 -->|yes| W365[Windows 365 Cloud PC]
    Q2 -->|no, want Azure control and sizing| AVDP[AVD personal host pool]
    Q1 -->|no, shift or task workers, bursty| Q3{Can users share a machine?}
    Q3 -->|yes| AVDM[AVD pooled multi-session: cheapest per user]
    Q3 -->|no, but part-time| FL[Windows 365 Frontline: shared licences across shifts]
    S --> Q4{Only a few applications, not a full desktop?}
    Q4 -->|yes| RA[AVD RemoteApp]
    S --> Q5{GPU, custom networking or deep on-premises integration?}
    Q5 -->|yes| AVDG[AVD with GPU-capable sizes]
```

</details>
Many enterprises run both: Windows 365 for people who need a device-like, always-available PC, AVD for shared, bursty or specialised workloads.

**4. Pooled versus personal.**
![Animated diagram: 6. How it works](../images/08-19-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Pooled
        P1[Session host A] --> U1[User 1 session]
        P1 --> U2[User 2 session]
        P1 --> U3[User 3 session]
        P2[Session host B] --> U4[User 4 session]
        FSL[(FSLogix profiles)] -.attached at sign-in.-> P1 & P2
    end
    subgraph Personal
        D1[Host for Alice] --> A[Alice only]
        D2[Host for Bob] --> B[Bob only]
    end
```

</details>
Pooled is cheaper and needs profile containers plus careful application compatibility. Personal is simpler, keeps local state, and costs roughly one VM per user, which is where Windows 365 often wins on simplicity.

**5. Image and application lifecycle.**
![Animated diagram: 6. How it works](../images/08-19-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Base[Marketplace base image: Windows multi-session with Microsoft 365 Apps] --> Cust[Customise: agents, line-of-business apps, settings]
    Cust --> Cap[Capture into Azure Compute Gallery with versioning and replication]
    Cap --> Deploy[Deploy or update the host pool]
    Deploy --> Drain[Drain mode on old hosts, users finish sessions]
    Drain --> Replace[Replace hosts with the new image version]
    Apps[App attach or MSIX packages] -.layered at sign-in.-> Deploy
    Intune[Intune policy and application deployment] -.-> Deploy
```

</details>
**6. Cost control.**
![Animated diagram: 6. How it works](../images/08-19-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    C[AVD cost levers] --> L1[Multi-session: more users per VM]
    C --> L2[Depth-first load balancing so idle hosts can stop]
    C --> L3[Scaling plans: ramp up in the morning, shut down at night]
    C --> L4[Right-size VM series for the user profile]
    C --> L5[Reserved instances or savings plans for the always-on baseline]
    C --> L6[Azure Hybrid Benefit where applicable: verify]
    C --> L7[Profile storage tier matched to IOPS need]
```

</details>
The single biggest lever is not running hosts nobody is using. The second is user density per host, which profiling decides, not guesswork.

## 7. Need and when to use it
**Use Windows 365** when you want a fixed per-user price, minimal operations, a persistent dedicated desktop and endpoint-style management through Intune: contractors, merger and acquisition onboarding, BYOD, and users who need their PC to simply exist. **Use AVD** when you need multi-session density, bursty or shift usage, GPU workloads, custom networking, deep on-premises integration, RemoteApp publishing, or fine-grained cost control. **Use both** when different user groups have different shapes. **Avoid** cloud desktops entirely when a web application or a managed laptop would do: virtual desktops carry real operational cost and latency sensitivity.

**User-profile signals.**
| User type | Usual fit |
|---|---|
| Task worker, shared shift | AVD pooled multi-session, or Windows 365 Frontline |
| Knowledge worker, full time | Windows 365 Enterprise, or AVD pooled |
| Developer or power user | Windows 365 or AVD personal: dedicated resources avoid noisy-neighbour effects |
| Designer or engineer needing GPU | AVD with GPU sizes, or a GPU-enhanced Cloud PC |
| Third party needing two applications | AVD RemoteApp |
| Regulated user whose data must stay in a region | Either, with the region and network pinned |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Desktop as a service, managed | Windows 365 Cloud PC: Business, Enterprise, Frontline | Amazon WorkSpaces, WorkSpaces Core | Cameyo (Google acquired), Chrome Enterprise with virtual desktop partners (verify) | Citrix DaaS, Omnissa Horizon Cloud |
| Desktop virtualisation platform you operate | Azure Virtual Desktop | Amazon WorkSpaces with custom bundles, AppStream 2.0 for apps | Partner VDI on Compute Engine | Citrix on any cloud, Omnissa Horizon |
| Published applications only | AVD RemoteApp | AppStream 2.0 | Partner solutions | Citrix virtual apps |
| Profile management | FSLogix on Azure Files or Azure NetApp Files | FSx for Windows File Server with WorkSpaces | Filestore with partner VDI | FSLogix, Citrix profile management |
| Endpoint management | Microsoft Intune, Configuration Manager | Systems Manager, partner MDM | Endpoint management partners | Workspace ONE, Jamf for Mac |
| Scaling automation | AVD scaling plans, Nerdio and similar partners | WorkSpaces auto-stop running mode | Partner tooling | Citrix autoscale |
| Image management | Azure Compute Gallery, app attach, Intune | EC2 Image Builder, WorkSpaces bundles | Image families | Packer, MDT |

**Choose Windows 365** when predictability and low operations matter more than per-user cost efficiency, and when the users look like laptop users. **Choose AVD** when density, bursty usage or Azure-level control changes the economics, or when you need RemoteApp or GPU. **Choose AWS WorkSpaces** if the estate is AWS and Windows licensing is handled accordingly. **Choose Citrix or Omnissa** when you already own the platform, need their protocol or management features, or must span clouds; both run on top of Azure and can manage AVD session hosts.

## 9. How to use it (hands-on, Azure first)
1. **Deploy a pooled host pool.** Create a host pool with breadth-first load balancing, two multi-session session hosts, a Desktop application group and a workspace. Assign a test user group. Placeholders: `<host-pool>`, `<vnet>`, `<subnet>`.
2. **Join to Entra ID** rather than to a domain, and confirm sign-in with Conditional Access and MFA applied.
3. **Set up FSLogix:** create an Azure Files share with the right permissions, configure the profile container path, sign in as two users on the same host and confirm each profile is separate and roams to the other host.
4. **Publish a RemoteApp:** create a RemoteApp group with one application and confirm it launches without a full desktop.
5. **Build an image:** customise a base image, capture it to Azure Compute Gallery, and update the host pool using drain mode so no session is interrupted.
6. **Scaling plan:** attach a scaling plan that ramps hosts up at 08:00 and shuts them down at 19:00, then confirm hosts stop. Measure the cost difference over a week.
7. **Compare with Windows 365:** provision one Cloud PC with an Azure Network Connection into the same virtual network, and compare provisioning effort, sign-in experience and the shape of the bill.
8. **Security pass:** confirm no inbound ports on the session hosts, apply Intune security baselines, turn on Defender for Endpoint, restrict clipboard and drive redirection in the RDP properties, and enable screen capture protection if policy requires it (verify).
9. **Monitor:** enable Azure Monitor Insights for AVD and look at connection time, round-trip latency and host resource use.
- AWS: WorkSpaces bundle with auto-stop. GCP: a partner VDI deployment on Compute Engine.

## 10. Architecture patterns and a reference scenario
**Reference scenario: regulated enterprise with mixed users.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-19-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Staff[Full-time staff] --> W365[Windows 365 Enterprise Cloud PCs]
    Shift[Shift workers] --> Pool[AVD pooled multi-session host pool]
    Eng[Engineers] --> GPU[AVD personal host pool with GPU sizes]
    Ext[External auditors] --> RApp[AVD RemoteApp: two applications only]
    W365 & Pool & GPU & RApp --> Entra[Entra ID with Conditional Access, MFA, device filters]
    Pool & GPU --> VNet[Spoke virtual network]
    W365 -.Azure Network Connection.-> VNet
    VNet --> Hub[Hub: Azure Firewall, ExpressRoute to datacentre]
    Pool --> FS[(FSLogix on Azure Files Premium)]
    All[All desktops] --> Intune[Intune policy, Defender for Endpoint]
    Pool -.images.-> Gal[Azure Compute Gallery, replicated to two regions]
```

</details>
Patterns: *segment by user profile, not by product*; *hub-and-spoke with ExpressRoute for line-of-business access*; *image as code with a gallery and drain-mode updates*; *profiles on premium file storage sized by IOPS per user*; *Conditional Access as the security perimeter*; *scaling plans as the primary cost control*.

### Worked failure walkthrough: Monday, 8:30, everyone waits
1. **What happened.** 400 people sign in between 8:30 and 8:45. The sign-in takes seven minutes instead of thirty seconds.
2. **Why.** At night, most machines are switched off to save money. In the morning they start only when the first people arrive. At the same time, 400 profiles are loaded from one storage account, which reaches its limit.
3. **Signal.** In the monitoring: long waiting for the profile, and storage at its maximum.
4. **Contain.** Start all machines by hand at 8:00 tomorrow.
5. **Fix.** The scaling plan starts them **before** the rush, from 7:45. Use faster storage for the profiles, and keep the profiles small.
6. **Prevent.** Measure the time of a sign-in as a target, for example "95 percent under 60 seconds", and look at Monday morning, not at the average of the week.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Spread session hosts across availability zones, replicate images to a second region, use Site Recovery and Backup for AVD or built-in restore points for Cloud PCs, and keep a documented recovery path for the profile share, which is a single point of failure. |
| Security | Session hosts need no inbound ports; apply Conditional Access and MFA, Intune baselines, Defender for Endpoint, restricted redirection of clipboard, drives and printers, screen capture protection where required, and least-privilege local rights. |
| Cost Optimization | Pooled multi-session plus scaling plans plus depth-first balancing is the cost design; Windows 365 trades efficiency for predictability; model both for the same user group before deciding. Check current pricing and licence prerequisites. |
| Operational Excellence | Infrastructure as code for host pools and images, a tested image pipeline with drain mode, Azure Monitor Insights for AVD, alerting on connection failures and profile share latency, and a named owner for the golden image. |
| Performance Efficiency | Right-size VM series to the user profile, measure users per host before scaling the design, place hosts in the same region as the data they use, size the profile share for IOPS not just capacity, and watch round-trip latency from each user location. |

## 12. Security, governance and cost
Treat the desktop as the new perimeter: Conditional Access decides who connects from where and on what device; Intune enforces the baseline; Defender for Endpoint watches the session host. Control data egress with redirection settings rather than trusting policy documents. Keep the profile share private with Private Endpoints and restrict permissions so users cannot read each other's containers. Remember that a desktop holds data at rest in the profile container, so classify and encrypt accordingly, and plan leaver processes that delete profiles. For external users, prefer RemoteApp and a dedicated host pool to a full desktop.

## 13. Common pitfalls and anti-patterns
- Choosing pooled multi-session without testing application compatibility.
- Undersizing the profile share, which shows up as slow sign-ins for everyone.
- No scaling plan, so hosts run all night.
- Treating Windows 365 as cheaper per user without modelling utilisation.
- Forgetting the licence prerequisites for Windows 365 Enterprise.
- Putting session hosts far from the data they access, so every file operation crosses a region.
- No golden-image owner, so images drift and updates become risky.
- Ignoring user-location latency: the protocol is sensitive to round-trip time.

## 14. Solution Architect decision lens
**Trade-offs:** predictable cost and low operations against efficiency and control: Windows 365 buys simplicity per user, AVD buys density and flexibility for operational effort. **Stakeholder questions:** What do the user groups actually look like by hours, applications and device? Where does the data live, and what is the latency from each user location? Who will own images and scaling? What must never leave the session? What is the per-user cost at realistic utilisation for both options? **Checklist:** [ ] users segmented by profile [ ] AVD versus Windows 365 modelled per segment [ ] pooled or personal decided with application compatibility tested [ ] profile storage sized for IOPS [ ] image pipeline with drain-mode updates [ ] scaling plans [ ] Conditional Access and redirection controls [ ] latency measured from real user locations [ ] DR path for profiles and images.

## 15. Glossary
- **AVD:** Azure Virtual Desktop.
- **Windows 365:** a Windows computer in the cloud for one person, at a fixed price.
- **Cloud PC:** that personal cloud computer.
- **Host pool:** a group of session hosts.
- **Pooled and personal:** shared machines, or one machine per person.
- **Session host:** a virtual machine on which users work.
- **Multi-session:** several users on one Windows machine.
- **Application group:** the desktops or programs that you give to users.
- **RemoteApp:** one program shown as if it ran on your own computer.
- **Workspace:** the place where logs are collected and queried.
- **FSLogix profile container:** a user's settings in one file that follows them between machines.
- **Breadth-first and depth-first load balancing:** spread users over all machines, or fill one machine first.
- **Scaling plan:** the schedule and rules for starting and stopping machines.
- **Drain mode:** no new users, and current users can finish.
- **Azure Compute Gallery:** a store for machine images.
- **App attach:** adding a program to a machine without installing it.
- **Azure Network Connection:** links Windows 365 to your own network.
- **Frontline:** a Windows 365 plan for people who work in shifts.
- **Reverse connect:** the machine opens the connection outwards, so that no incoming port is needed.

## 16. Self-check questions and an exercise
1. Name three differences between AVD and Windows 365.
2. Why do AVD session hosts need no inbound internet ports?
3. What does FSLogix solve in a pooled host pool?
4. When would depth-first load balancing be the right choice?
5. Which option fits shift workers who each use a desktop for eight hours of a 24-hour cycle?
6. What usually causes slow sign-ins in a pooled deployment?
7. What are the licence prerequisites you should check for Windows 365 Enterprise?

**Exercise.** Design cloud desktops for an organisation with 400 full-time staff, 600 shift workers across three shifts, 30 CAD engineers and 20 external auditors. Choose products per group, draw the architecture, and list the cost levers and the three biggest risks.

**Answers.** 1) Provisioning and management (Microsoft-managed Cloud PC versus your session hosts), billing (fixed per user versus pay as you go), and multi-session support (Windows 365 is one user per Cloud PC). 2) The client connects outbound to the Microsoft-managed gateway and the host also connects outbound, so no inbound ports are exposed. 3) It stores the user profile on a file share and attaches it at sign-in so a shared host still feels personal. 4) When you want to fill hosts in turn so idle hosts can be shut down, which lowers cost. 5) AVD pooled multi-session, or Windows 365 Frontline where licences are shared across shifts. 6) An undersized or high-latency profile share. 7) Typically Windows E3, Microsoft Intune and Entra ID P1 alongside the Cloud PC licence: verify the current list. Exercise: staff on Windows 365 Enterprise; shift workers on AVD pooled multi-session with scaling plans or Frontline; engineers on AVD personal with GPU sizes; auditors on AVD RemoteApp in a separate host pool; risks are profile-share performance, application compatibility on multi-session, and latency from remote user locations.

## 17. Further reading
- [learn.microsoft.com/training/modules/explore-azure-virtual-desktop](https://learn.microsoft.com/training/modules/explore-azure-virtual-desktop) (web-checked comparison unit)
- Azure Virtual Desktop documentation: host pools, FSLogix and scaling plans ([learn.microsoft.com/azure/virtual-desktop](https://learn.microsoft.com/azure/virtual-desktop), verify)
- Windows 365 documentation and requirements ([learn.microsoft.com/windows-365](https://learn.microsoft.com/windows-365), verify)
- Azure Architecture Center: Azure Virtual Desktop baseline architecture (verify)

## 18. Gaps identified and filled
**Also covered:** both products, the comparison, AVD building blocks and connection flow, pooled versus personal, FSLogix, image lifecycle, scaling and cost levers, security posture, a mixed-user reference architecture and the AWS and GCP equivalents.

---
**Previous:** [Power Platform and Microsoft 365 for architects](18-Power-Platform-and-Microsoft-365-for-Architects.md) · **Next:** [AWS global infrastructure, IAM, EC2 and VPC](20-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md) · [Learning path](../LEARNING-PATH.md)
