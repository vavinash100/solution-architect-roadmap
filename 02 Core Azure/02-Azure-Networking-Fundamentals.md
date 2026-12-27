# 02 Azure networking in depth: address planning, segmentation, routing, private access, DNS and hybrid connectivity

**Step 13 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 5 h


> Information reflects December 2026. Azure feature names, SKU capabilities and limits change: items marked "verify" were not checked against live documentation this round. No prices or limits are stated. For the load-balancer and gateway comparison see [Traffic management](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md), which this document assumes you will read next.

## 1. Title and learning goals
- Plan an address space and subnet layout that will still work in five years.
- Segment and route traffic with network security groups, application security groups, user-defined routes and a firewall.
- Give workloads private access to platform services, make DNS resolve correctly, and connect to on-premises.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud fundamentals](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md) and [Networking and the request path](../01%20Start%20Here/09-Networking-and-the-Request-Path.md).

## 4. Why
Networking is the hardest Azure layer to change after the fact: an overlapping address range blocks a merger, an undersized subnet blocks a scale-out, and a missing private DNS zone sends traffic over the internet without anyone noticing. It is also where most compliance findings land, because exposure is a network property before it is an application one.

## 5. What it is
**Postal-system analogy (novice).** A *virtual network* is a town with its own street numbering. *Subnets* are districts. *Network security groups* are door policies that say who may knock. *Routes* are the road signs that decide which way a letter travels. *Peering* is a bridge between towns. *Private endpoints* give a national service a local address in your town, so post never leaves the area. *DNS* is the phone book that says which address a name maps to.

**The building blocks.**
| Thing | What it is | Scope |
|---|---|---|
| Virtual network (VNet) | An isolated private network with one or more address ranges | One region, one subscription |
| Subnet | A slice of the VNet where resources are placed; some services need a dedicated one | Inside a VNet |
| Network interface | What attaches a VM to a subnet; can carry a public IP | Resource |
| Network security group (NSG) | Stateful allow and deny rules by source, destination, port and protocol, evaluated by priority | Subnet or network interface |
| Application security group (ASG) | A named group of network interfaces you can reference in NSG rules instead of IP ranges | Referenced by NSGs |
| Route table and user-defined route (UDR) | Overrides Azure's default routing, usually to force traffic through a firewall | Subnet |
| Peering | A private, non-transitive link between two VNets, in any region or subscription | VNet to VNet |
| Private endpoint | A private IP in your subnet that represents a platform service instance | Subnet |
| Service endpoint | Keeps traffic to a platform service on the Azure backbone and lets the service filter by subnet, but the service keeps its public IP | Subnet |
| NAT gateway | Stable, scalable outbound internet access for private resources | Subnet |
| Azure Firewall | Managed stateful firewall with network, application and threat rules | Dedicated subnet in the hub |
| Bastion | Browser-based SSH and RDP with no public IP on the target | Dedicated subnet |
| VPN Gateway and ExpressRoute | Encrypted tunnel, or a private circuit, to on-premises | Dedicated gateway subnet |

**Reserved and special subnets.** Some services require a subnet with an exact name or with delegation: `AzureFirewallSubnet`, `AzureFirewallManagementSubnet`, `GatewaySubnet`, `AzureBastionSubnet`, `RouteServerSubnet`, plus delegated subnets for App Service integration, Container Apps environments, SQL Managed Instance and others. Azure also reserves five addresses in every subnet, so a /24 gives 251 usable addresses, not 256. **Verify the current minimum sizes**, because several of these have grown over time.

## 6. How it works
**1. Address planning, the decision you cannot undo cheaply.**
![Animated diagram: 6. How it works](../images/02-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Org[Organisation range, for example 10.0.0.0/8, agreed with the on-premises network team] --> R1[Region 1: 10.0.0.0/12]
    Org --> R2[Region 2: 10.16.0.0/12]
    Org --> Fut[Deliberately unallocated space for growth and acquisitions]
    R1 --> Hub1[Hub: 10.0.0.0/20]
    R1 --> Prod1[Production spokes: 10.1.0.0/16]
    R1 --> NonP1[Non-production spokes: 10.2.0.0/16]
    Prod1 --> W1[Workload A: 10.1.0.0/22]
    W1 --> Sn1[snet-web 10.1.0.0/24]
    W1 --> Sn2[snet-app 10.1.1.0/24]
    W1 --> Sn3[snet-data 10.1.2.0/24]
    W1 --> Sn4[snet-pe 10.1.3.0/24 for private endpoints]
```

</details>
Rules that save projects: register every range in one place before anyone deploys; never reuse a range that on-premises or a likely acquisition uses; allocate per workload in blocks, not one subnet at a time; leave at least as much space unallocated as you allocate; size subnets for the peak, because resizing a subnet with resources in it is painful.

**2. Segmentation with NSGs and ASGs.**
![Animated diagram: 6. How it works](../images/02-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Int[Internet] -->|allow 443 only| Web[snet-web, ASG: asg-web]
    Web -->|allow 443 from asg-web| App[snet-app, ASG: asg-app]
    App -->|allow 1433 from asg-app| Data[snet-data, ASG: asg-data]
    Data -.deny all inbound from internet.-> X[Blocked]
    Mgmt[Bastion subnet] -->|RDP and SSH| Web & App
```

</details>
Using application security groups instead of IP ranges means the rule reads 'allow asg-app to asg-data on 1433' and keeps working when addresses change. NSG rules are stateful, evaluated lowest priority number first, and default rules allow VNet-to-VNet traffic and deny inbound internet: most mistakes come from adding a broad allow rule at a low priority number that silently overrides the specific ones below it.

**3. Forcing traffic through inspection.**
![Animated diagram: 6. How it works](../images/02-02-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Spoke[Spoke VNet]
        VM[Workload subnet with a route table]
    end
    VM -->|UDR: 0.0.0.0/0 next hop = firewall private IP| FW[Azure Firewall in hub]
    FW --> Int[Internet, with application rules and fully qualified domain name filtering]
    FW --> OnP[On-premises via gateway]
    FW --> Other[Another spoke: peering is not transitive, so the hub routes]
```

</details>
Two points that catch people out: **peering is not transitive**, so spoke-to-spoke traffic needs the hub firewall or Route Server; and a UDR sending everything to the firewall also captures traffic to platform services unless you add specific routes or use private endpoints.

**4. Private access to platform services, and why DNS decides it.**
![Animated diagram: 6. How it works](../images/02-02-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant VM as Workload
    participant DNS as DNS resolver
    participant PZ as Private DNS zone privatelink.database.windows.net
    participant PE as Private endpoint in snet-pe
    participant SQL as Azure SQL
    VM->>DNS: resolve myserver.database.windows.net
    alt Private DNS zone linked to the VNet
        DNS->>PZ: CNAME chain resolves to the privatelink zone
        PZ-->>VM: 10.1.3.4, a private IP
        VM->>PE: traffic stays inside the VNet
        PE->>SQL: reaches the service privately
    else Zone missing or not linked
        DNS-->>VM: a public IP
        VM->>SQL: traffic leaves over the internet, and the firewall may block it
    end
```

</details>
This is the single most common private-networking fault: the endpoint exists, the zone is missing or not linked to the VNet, and everything still appears to work because the public path is open.

**Private endpoint or service endpoint?**
| | Private endpoint | Service endpoint |
|---|---|---|
| Gives the service a private IP | Yes | No: the public IP remains |
| Works from on-premises over VPN or ExpressRoute | Yes | No |
| Needs DNS configuration | Yes, a private DNS zone | No |
| Granularity | Per service instance | Per service and subnet |
| Cost | Per endpoint and per data processed | No extra charge (verify) |
| Use when | Anything sensitive, anything reached from on-premises | Simple cases where the public endpoint may remain but should be restricted |

**5. Hub-and-spoke, and when Virtual WAN is better.**
![Animated diagram: 6. How it works](../images/02-02-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Hub[Hub VNet]
        FW2[Azure Firewall]
        GW[VPN or ExpressRoute gateway]
        DNSR[DNS Private Resolver]
        Bas[Bastion]
    end
    Hub <-->|peering| S1[Spoke: production workload]
    Hub <-->|peering| S2[Spoke: non-production]
    Hub <-->|peering| S3[Spoke: shared data services]
    OnPrem[Datacentre] -->|ExpressRoute primary| GW
    OnPrem -->|VPN as backup path| GW
    S1 & S2 & S3 -.private endpoints in a dedicated subnet.-> PaaS[(Platform services)]
```

</details>
| | Hub-and-spoke you build | Azure Virtual WAN |
|---|---|---|
| You manage | Peering, route tables, firewall, gateways | A managed hub; Azure handles much of the routing |
| Best for | Few regions, full control, custom appliances | Many branches, many regions, many connections |
| Complexity | Routing becomes hard past a handful of spokes and regions | Simpler at scale, less low-level control |

**6. Hybrid connectivity.**
| Option | What it is | Pick it when |
|---|---|---|
| Site-to-site VPN | IPsec tunnel over the internet | Lower cost, quick to establish, acceptable variability |
| ExpressRoute | A private circuit through a provider, not over the public internet | Predictable latency and bandwidth, regulatory preference, large sustained transfer |
| ExpressRoute with VPN backup | Circuit primary, tunnel as failover | Most enterprises that can justify ExpressRoute |
| Point-to-site VPN | Individual client connections | Administrators and small teams, development |
| Virtual WAN | Managed hub aggregating all of the above | Many sites |

**7. Outbound traffic, the thing nobody designs.**
![Animated diagram: 6. How it works](../images/02-02-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Priv[Private resources with no public IP] --> Q{How do they reach the internet?}
    Q -->|NAT gateway on the subnet| NAT[Stable outbound IPs, scalable, recommended default]
    Q -->|UDR to Azure Firewall| FWo[Inspected and logged egress with fully qualified domain name rules]
    Q -->|Load balancer outbound rules| LB[Older pattern, watch port exhaustion]
    Q -->|Default outbound access| Dep[Off by default in new VNets since 31 March 2026: do not rely on it]
```

</details>

**Default outbound access, current state (December 2026).** Since 31 March 2026, newly created virtual networks use private subnets by default, so a new virtual machine has no outbound internet access until you configure it (NAT gateway, Azure Firewall through a route, load balancer outbound rules or a public IP). Existing virtual networks were not changed. Source: [Default outbound access in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access).
Ask early which public IPs your partners must allow-list, because that decides whether you need a NAT gateway with reserved addresses.

**8. Observing the network.**
| Tool | Answers |
|---|---|
| Network Watcher: connection troubleshoot and next hop | 'Why can this VM not reach that one?' |
| NSG flow logs plus traffic analytics (verify current product state) | 'What is actually talking to what?' |
| Azure Firewall logs | 'What did we block, and which name was requested?' |
| Connection Monitor | 'Is latency between these two points degrading?' |
| Resource Graph | 'Where is every public IP in the tenant?' |

## 7. Need and when to use it
**Use a single VNet** for one small workload with no shared services. **Use hub-and-spoke** as soon as there are several workloads, a shared firewall, shared DNS or on-premises connectivity. **Use Virtual WAN** when the count of regions, branches and connections makes manual route management the main cost. **Use private endpoints** for anything carrying sensitive data or reached from on-premises; **service endpoints** only where a public endpoint may remain. **Use a NAT gateway** by default for outbound. **Avoid** overlapping ranges, tiny subnets, public IPs on workload network interfaces, transit assumptions about peering, and NSG rules written against IP literals when an application security group would do.

**Sizing guidance that prevents rework.**
| Decision | Guidance |
|---|---|
| Workload VNet size | A /22 or larger per workload leaves room for new tiers and endpoints |
| Subnet size | Never smaller than /27 in practice once five addresses are reserved; services that scale out need far more |
| Private endpoint subnet | One dedicated subnet, sized for every endpoint you will ever add |
| Gateway and firewall subnets | Use the documented minimum sizes, and verify them, because they have changed |
| Container platforms | AKS with Azure CNI consumes an address per pod unless using overlay networking: size accordingly or choose overlay |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Virtual network | Azure Virtual Network | Amazon VPC | Google VPC, global by default with regional subnets | n/a |
| Stateful filtering | Network security group, application security group | Security groups and network ACLs | VPC firewall rules with tags and service accounts | pfSense, Palo Alto, Fortinet |
| Managed firewall | Azure Firewall and Firewall Policy | AWS Network Firewall | Cloud NGFW, Cloud Firewall | Palo Alto VM-Series, Fortinet |
| Hub connectivity at scale | Virtual WAN, VNet peering with Route Server | Transit Gateway | Network Connectivity Center | Megaport, Equinix |
| Private access to managed services | Private Link and private endpoints; service endpoints | PrivateLink, VPC endpoints: interface and gateway | Private Service Connect | n/a |
| Outbound internet for private resources | NAT gateway, firewall egress | NAT gateway | Cloud NAT | n/a |
| Private line to on-premises | ExpressRoute | Direct Connect | Cloud Interconnect, Partner Interconnect | Megaport, Equinix Fabric |
| Administrative access without public IPs | Azure Bastion, just-in-time VM access | Systems Manager Session Manager | Identity-Aware Proxy TCP forwarding | Teleport, jump hosts |
| DNS | Azure DNS, Private DNS zones, DNS Private Resolver | Route 53 and Route 53 Resolver | Cloud DNS with private zones | BIND, Infoblox |
| Network observability | Network Watcher, NSG flow logs, Connection Monitor | VPC Flow Logs, Reachability Analyzer | VPC Flow Logs, Network Intelligence Center | ThousandEyes, Kentik |

**Choose Azure's model** when the estate is Azure: the private endpoint plus private DNS zone pattern is consistent across almost every platform service, which makes 'no public data endpoints' an achievable standard. **Choose AWS** Transit Gateway when the hub topology spans many accounts and regions; it is more mature than manual peering in any cloud. **Choose GCP** when a global VPC with regional subnets simplifies a multi-region design. Keep the *address plan* and the *segmentation intent* in a cloud-neutral register, because those outlive any one provider.

## 9. How to use it (hands-on, Azure first)
1. **Write the address plan first,** on paper: organisation range, per region, per environment, per workload, with unallocated space marked. Have the on-premises network team sign it.
2. **Build a hub and two spokes.**
```bash
az network vnet create -g rg-net -n vnet-hub --address-prefixes 10.0.0.0/20 \
  --subnet-name AzureFirewallSubnet --subnet-prefixes 10.0.0.0/26
az network vnet create -g rg-net -n vnet-spoke1 --address-prefixes 10.1.0.0/22 \
  --subnet-name snet-app --subnet-prefixes 10.1.1.0/24
az network vnet peering create -g rg-net -n hub-to-spoke1 --vnet-name vnet-hub \
  --remote-vnet vnet-spoke1 --allow-vnet-access --allow-forwarded-traffic
az network vnet peering create -g rg-net -n spoke1-to-hub --vnet-name vnet-spoke1 \
  --remote-vnet vnet-hub --allow-vnet-access --allow-forwarded-traffic   # verify flags
```
Create both directions: a one-way peering is a classic half-working state.
3. **Prove peering is not transitive:** add a second spoke, then try to reach spoke 1 from spoke 2. It fails. Add the firewall and user-defined routes, and watch it succeed.
4. **Application security groups:** create `asg-web` and `asg-app`, attach network interfaces, and write an NSG rule that references them rather than addresses.
5. **Private endpoint and DNS:** create a storage account, add a private endpoint in a dedicated subnet, create and link the `privatelink.blob.core.windows.net` zone, then from a VM run `nslookup` and confirm a private address. Then unlink the zone and watch it resolve publicly: that is the failure mode to recognise.
6. **Outbound:** attach a NAT gateway to the workload subnet and confirm the egress IP is the one you reserved.
7. **Bastion:** connect to a VM with no public IP.
8. **Troubleshoot deliberately:** use Network Watcher next hop and connection troubleshoot on a connection you have just broken with a UDR.
9. **Audit:** query Resource Graph for every public IP and every NSG rule allowing `*` as source.
- AWS: VPC with public and private subnets, Transit Gateway, interface endpoints and a NAT gateway. GCP: VPC with Private Service Connect and Cloud NAT.

## 10. Architecture patterns and a reference scenario
**Reference scenario: regulated workload, no public data endpoints.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-02-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users[Users] --> FD[Front Door with WAF]
    FD --> AGW[Application Gateway in the spoke perimeter subnet]
    AGW --> App[App subnet: Container Apps or VM scale set]
    App -->|UDR default route| FW[Azure Firewall in the hub]
    FW --> Allow[Allow-listed fully qualified domain names only]
    App -->|private endpoint| SQL[(Azure SQL)]
    App -->|private endpoint| KV[(Key Vault)]
    App -->|private endpoint| ST[(Storage)]
    Hub[Hub VNet] <-->|peering| Spoke[Spoke VNet]
    Hub --> ER[ExpressRoute to the datacentre]
    Hub --> Res[DNS Private Resolver: forwards on-premises queries for privatelink zones]
    Hub --> Bas[Bastion for administration]
```

</details>
Patterns: *hub-and-spoke with central egress inspection*; *dedicated private endpoint subnet per workload*; *private DNS zones linked to every VNet that must resolve them, with a resolver for on-premises*; *perimeter subnet for the application gateway*; *no public IPs on workload network interfaces*; *NAT gateway with reserved addresses for partner allow-lists*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Zone-redundant gateways and firewall where available, redundant hybrid paths (ExpressRoute with VPN backup), and a tested failover; remember that a single hub firewall is a single point of failure for every spoke. |
| Security | Deny by default inbound, no public IPs on workloads, private endpoints for data services, egress inspection with fully qualified domain name rules, flow logs retained centrally, and policy that denies public IP creation in regulated scopes. |
| Cost Optimization | Firewalls, gateways, private endpoints and cross-region data transfer all carry charges, and central inspection means every byte is processed twice: model egress volume early. Check current pricing. |
| Operational Excellence | Address plan in a governed register, networking as code, Network Watcher and flow logs enabled by policy, documented route tables, and a named owner for the hub. |
| Performance Efficiency | Keep chatty components in the same region and ideally the same VNet, use accelerated networking on supported VM sizes, and remember that forcing all traffic through a central firewall adds a hop to every request. |

## 12. Security, governance and cost
Treat the network as one layer of defence, not the only one: identity and application controls still apply. Deny public IPs by policy where they are not justified. Use private endpoints with correctly linked DNS zones, and audit for platform services that still resolve publicly. Inspect and log egress, because exfiltration leaves by the front door. Keep management access through Bastion or just-in-time rather than open RDP and SSH ports. Separate production and non-production into different VNets and, where the risk justifies it, different subscriptions. Review NSG rules for `*` sources and for rules added 'temporarily'.

## 13. Common pitfalls and anti-patterns
- Overlapping address ranges discovered during a merger or a VPN setup.
- Subnets sized for today, blocking scale-out later.
- A private endpoint without a linked private DNS zone, so traffic quietly uses the public path.
- Assuming peering is transitive.
- One-way peering that half works.
- A broad allow rule at a low NSG priority number that overrides everything below it.
- Forcing all traffic through a firewall without planning for the latency and the cost of double-processed bytes.
- No plan for stable outbound addresses when a partner needs an allow-list.
- Public IPs on workload network interfaces for convenience during development, left in place.

## 14. Solution Architect decision lens
**Trade-offs:** security and control against latency, cost and operational complexity: every inspection point improves visibility and adds a hop, a bill and something that can fail. **Stakeholder questions:** What address ranges exist today across the whole organisation, including acquisitions? What must never traverse the public internet? Where is the data, and where are the users? Who owns the hub, and who may change a route table? What is the egress volume, and which outbound addresses must be stable? **Checklist:** [ ] address plan registered and agreed with the on-premises team [ ] subnets sized for peak and for services that need dedicated subnets [ ] deny-by-default NSGs using application security groups [ ] routing designed, including spoke-to-spoke [ ] private endpoints with linked DNS zones, tested by name resolution [ ] outbound path chosen deliberately [ ] hybrid connectivity with a backup path [ ] flow logs and Network Watcher enabled [ ] no public IPs on workloads [ ] egress cost modelled.

## 15. Glossary
- **Virtual network:** your private network inside Azure.
- **Subnet:** a smaller part of a virtual network.
- **CIDR:** a short way to write a range of IP addresses, such as 10.0.1.0/24.
- **Reserved addresses:** the five addresses in every subnet that Azure keeps for itself.
- **Network security group:** a list of rules that allow or block traffic to a subnet or a machine.
- **Application security group:** a name for a group of machines, used in security rules instead of IP addresses.
- **Priority:** the number that decides which rule is checked first; the lowest wins.
- **User-defined route:** a route you add to send traffic along a path you choose.
- **Next hop:** the place a packet is sent to next.
- **Peering:** a direct private connection between two virtual networks.
- **Non-transitive:** if A connects to B, and B to C, A still cannot reach C by itself.
- **Hub-and-spoke:** a central network with shared services, connected to one network per workload.
- **Virtual WAN:** a Microsoft-managed hub that connects many sites and networks.
- **Route Server:** exchanges routes between your network appliances and Azure automatically.
- **Private endpoint:** a private IP address in your network that leads to one Azure service.
- **Service endpoint:** an older way to reach an Azure service from a subnet over Microsoft's network; the service keeps its public address.
- **Private DNS zone:** name records that work only inside your networks.
- **DNS Private Resolver:** answers name lookups between Azure and your own network.
- **NAT gateway:** gives machines in a subnet a shared, fixed address for outgoing traffic.
- **Default outbound access:** the old automatic internet access for virtual machines; do not rely on it.
- **Azure Firewall:** Microsoft's managed firewall for whole networks.
- **Firewall Policy:** a reusable set of rules for Azure Firewall.
- **Bastion:** a service for administering machines from the browser, without a public address on them.
- **VPN Gateway:** connects your office to Azure through an encrypted tunnel over the internet.
- **ExpressRoute:** a private connection to Azure that does not use the public internet.
- **GatewaySubnet:** the subnet with this exact name that holds the VPN or ExpressRoute gateway.
- **Delegation:** giving one Azure service the right to use a subnet for itself.
- **Accelerated networking:** sends traffic past the virtual switch, for lower delay.
- **Flow logs:** records of which connections were allowed or blocked.

## 16. Self-check questions and an exercise
1. Why must the address plan be agreed before the first deployment?
2. How many usable addresses are in a /24 subnet in Azure, and why?
3. What is the difference between a private endpoint and a service endpoint?
4. A private endpoint exists but traffic still goes over the internet. What is the most likely cause?
5. Why can spoke 1 not reach spoke 2 over peering, and what are two ways to fix it?
6. When would you choose Virtual WAN over a hub-and-spoke you build yourself?
7. What does an application security group give you that an IP-based rule does not?
8. Which outbound option gives you stable addresses for a partner allow-list?

**Exercise.** Design the network for a company with two Azure regions, an on-premises datacentre using 10.50.0.0/16, three production workloads and a regulatory requirement that no data service is reachable from the internet. Produce the address plan, the topology, the routing, the private-access design and the DNS design, and name the three things most likely to go wrong.

**Answers.** 1) Overlaps cannot be fixed by configuration and block peering, VPN and acquisitions; re-addressing a live estate is a project in itself. 2) 251: Azure reserves five addresses in every subnet. 3) A private endpoint gives the service a private IP in your subnet and works from on-premises; a service endpoint keeps the service's public IP and only restricts and optimises the path. 4) The private DNS zone is missing, or not linked to that virtual network, so the name resolves to the public address. 5) Peering is not transitive: route through a hub firewall or network virtual appliance with user-defined routes, or use Azure Route Server or Virtual WAN. 6) When the number of regions, branches and connections makes manual route management the dominant cost. 7) Rules that reference workload roles rather than addresses, so they survive address changes and scale-out. 8) A NAT gateway with reserved public IP addresses. Exercise: avoid 10.50.0.0/16 entirely; allocate a /12 per region with unallocated space between; hub-and-spoke per region with peering between hubs; central firewall with user-defined routes for egress and spoke-to-spoke; dedicated private endpoint subnet per workload with all privatelink zones linked to every VNet and a DNS Private Resolver for on-premises queries; likely failures are DNS zone links, subnet sizing for private endpoints, and the on-premises team's existing ranges.

## 17. Further reading
- Azure Virtual Network documentation ([learn.microsoft.com/azure/virtual-network](https://learn.microsoft.com/azure/virtual-network), verify)
- Azure Private Link and private endpoint DNS configuration ([learn.microsoft.com/azure/private-link](https://learn.microsoft.com/azure/private-link), verify)
- Hub-spoke network topology and Virtual WAN guidance in the Azure Architecture Center (verify)
- Cloud Adoption Framework: network topology and connectivity (verify)
- [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) private address space

## 18. Gaps identified and filled
**Also covered:** address-planning method with a worked hierarchy, application security groups, routing and transitivity, private endpoint versus service endpoint, the DNS failure mode in detail, Virtual WAN comparison, outbound design including NAT gateway and default outbound access, hybrid options, observability tooling, sizing guidance and a regulated reference architecture.

**See also:** [Traffic management, gateways and networking primer](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).

---
**Previous:** [Azure landing zones and governance](01-Azure-Landing-Zones-and-Governance.md) · **Next:** [Identity: Entra ID and RBAC](03-Identity-Entra-ID-and-RBAC.md) · [Learning path](../LEARNING-PATH.md)
