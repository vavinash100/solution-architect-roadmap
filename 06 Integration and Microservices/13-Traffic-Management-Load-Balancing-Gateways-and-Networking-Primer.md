# 13 Traffic management: Front Door vs Application Gateway vs API Management vs Load Balancer vs Traffic Manager, plus a networking primer

**Step 87 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Microsoft's load-balancing guidance (Front Door, Application Gateway, Load Balancer, Traffic Manager, API Management) and the Application Gateway V1 retirement. AWS and GCP equivalents come from general knowledge and are marked "verify". No prices or limits are stated: check current pricing and service limits. Builds on [Azure networking fundamentals](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md).

## 1. Title and learning goals
- Explain reverse proxy, API gateway and load balancer, and which Azure, AWS and GCP service plays each role.
- Choose between Azure Front Door, Application Gateway, API Management, Load Balancer and Traffic Manager, and combine them.
- Read a network diagram: VNet, subnet, CIDR, route, NSG, DNS, WAF, Private Link, NAT, peering, firewall.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None for Part A. Part B (networking primer) is the foundation; if it is new to you, read it first. See also [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/10-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) for what a gateway checks.

## 4. Why
Every internet-facing system needs something between users and servers, and Azure offers five overlapping services for it. Choosing wrongly gives slow failover, missing security, or paying for two things that do the same job. The networking primer is the vocabulary you need to follow any architecture review.

## 5. What it is
**Part A: three roles.**
- **Reverse proxy** = the receptionist: accepts inbound traffic from clients, acts on behalf of servers, hides internal servers. Examples in the image: NGINX, Envoy, Apache HTTP Server.
- **API gateway** = the concierge: a unified API entry point that authenticates and authorises requests, routes each to the correct service and can call several services and aggregate the result. Examples: AWS API Gateway, Apigee, Kong.
- **Load balancer** = the queue manager: clients send requests to one public address; it distributes traffic across servers and monitors server health. Examples: HAProxy, AWS ALB, Azure Load Balancer.

| Role | Main job | Knows about | Typical extras |
|---|---|---|---|
| Reverse proxy | Front the servers, hide them, terminate TLS, cache, compress | HTTP requests | Rewrites, caching, WAF |
| API gateway | Manage APIs as products | APIs, consumers, policies, versions | Auth, quotas, transformation, aggregation, developer portal |
| Load balancer | Spread load, remove unhealthy servers | Servers and health | L4 or L7, session affinity |

**Nuance:** the three overlap. NGINX and Envoy can load balance and act as gateways; cloud 'load balancers' such as Application Gateway and Front Door are also reverse proxies. Think *roles*, not products.

**The five Azure services in one sentence each.**
| Service | Scope | Layer | One-line meaning |
|---|---|---|---|
| Azure Front Door | Global | 7 (HTTP/S) | Worldwide entry point with edge caching (CDN), WAF and fast failover between regions |
| Azure Application Gateway | Regional, inside a VNet | 7 (HTTP/S) | Regional web load balancer with URL-path routing, WAF, TLS termination; has an ingress controller for AKS |
| Azure Load Balancer | Regional (or global tier) | 4 (TCP/UDP) | Very fast, simple distribution of any TCP/UDP traffic across VMs |
| Azure Traffic Manager | Global | DNS | Answers DNS questions with the best endpoint; does not touch the traffic itself |
| Azure API Management | Regional or multi-region | 7 (API level) | The API gateway: auth, quotas, policies, developer portal, versioning |

## 6. How it works
![Which Azure traffic service do I need?](../images/traffic-chooser.svg)

*Figure: a starting-point chooser for Traffic Manager, Load Balancer, Front Door, Application Gateway and APIM.*

**1. Where each sits in a request path.**
![Animated diagram: 6. How it works](../images/06-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    User[User browser or app] --> DNS[DNS: Traffic Manager optional]
    DNS --> FD[Front Door: edge, CDN, WAF, global routing]
    FD --> AG[Application Gateway: regional, WAF, path routing]
    FD --> APIM[API Management: auth, quotas, policies]
    AG --> ILB[Internal Load Balancer: layer 4]
    APIM --> Svc[Backend services]
    ILB --> VMs[VMs or AKS nodes]
    AG --> AKS[AKS pods via ingress]
```

</details>
Microsoft's guidance: Front Door and Application Gateway are Layer 7 web balancers; Load Balancer is Layer 4; Traffic Manager is DNS-based and cannot fail over as fast as Front Door because clients and resolvers cache DNS answers.

**2. How DNS-based routing (Traffic Manager) differs from proxy-based (Front Door).**
![Animated diagram: 6. How it works](../images/06-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant R as DNS resolver
    participant T as Traffic Manager
    participant E as Chosen endpoint
    U->>R: where is shop.contoso.com?
    R->>T: lookup (cached for TTL)
    T-->>R: IP of best healthy endpoint
    R-->>U: IP address
    U->>E: connects DIRECTLY to the endpoint
    Note over T,E: Traffic Manager is not in the data path, so a failover takes effect only after cached answers expire
```

</details>
![Animated diagram: 6. How it works](../images/06-13-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant F as Front Door edge
    participant O as Origin region
    U->>F: HTTPS request to nearest edge (anycast)
    F->>F: WAF checks, cache lookup
    F->>O: forward over Microsoft backbone to healthy origin
    O-->>F: response
    F-->>U: response (cached if allowed)
    Note over F,O: Front Door sits in the data path, so unhealthy origins are skipped within seconds to minutes (verify probe settings)
```

</details>
**3. Decision flowchart (start here).**
![Animated diagram: 6. How it works](../images/06-13-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[What traffic?] --> Q1{HTTP or HTTPS web or API traffic?}
    Q1 -->|no, any TCP or UDP| Q2{Across regions?}
    Q2 -->|no, inside one region| LB[Load Balancer standard]
    Q2 -->|yes| Q3{Need sub-minute failover and static anycast IP?}
    Q3 -->|yes| GLB[Global tier Load Balancer]
    Q3 -->|no| TM[Traffic Manager DNS routing]
    Q1 -->|yes| Q4{Users in several regions or need caching and edge WAF?}
    Q4 -->|yes| FD[Front Door]
    Q4 -->|no| Q5{Need URL path routing, WAF, inside your VNet?}
    Q5 -->|yes| AG[Application Gateway]
    Q5 -->|no| Q6{Is it an API product with consumers, keys, quotas?}
    Q6 -->|yes| APIM[API Management]
    Q6 -->|no| LB2[Platform built in ingress or Load Balancer]
    FD --> Q7{Backends are in VNets with regional WAF and path routing?}
    Q7 -->|yes| COMBO[Front Door then Application Gateway]
    Q7 -->|no| FDONLY[Front Door direct to app]
```

</details>
**4. Common combinations (Microsoft guidance).**
![Animated diagram: 6. How it works](../images/06-13-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Global web app on PaaS] --> A1[Front Door to App Service or Container Apps]
    B[Web app on VMs] --> B1[Front Door to internal Load Balancer]
    C[Web app on AKS] --> C1[Front Door to Application Gateway ingress controller]
    D[Public API product] --> D1[Front Door to API Management to backends]
    E[Non web global TCP app] --> E1[Traffic Manager to regional Load Balancers]
```

</details>
**5. Reverse proxy vs gateway vs balancer: what a request experiences.**
![Animated diagram: 6. How it works](../images/06-13-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] --> RP[Reverse proxy: TLS end, hide servers]
    RP --> GW[API gateway: authenticate, rate limit, route by path]
    GW --> LBx[Load balancer: pick a healthy instance]
    LBx --> S1[Instance 1]
    LBx --> S2[Instance 2]
    LBx --> S3[Instance 3 unhealthy: skipped]
```

</details>

## 7. Need and when to use it
| Service | Use when | Do not use when |
|---|---|---|
| Front Door | Global HTTP/S apps, edge caching, edge WAF, multi-region active-active or failover, fast failover | Pure TCP/UDP traffic; a single-region internal app |
| Application Gateway | Regional web apps needing WAF, URL-path or multi-site routing, end-to-end TLS inside a VNet, AKS ingress | You need global routing or non-HTTP protocols; V1 SKU is retired (28 April 2026), use V2 |
| Load Balancer | Any TCP/UDP: databases, game servers, VM tiers, internal tiers, high throughput and low latency | You need HTTP-aware routing, WAF or TLS offload |
| Traffic Manager | DNS-level geographic or priority routing, including non-HTTP and hybrid/on-premises endpoints; simple failover where DNS delay is acceptable | You need instant failover, caching or request inspection |
| API Management | Publish APIs to partners or apps: keys, OAuth validation, quotas, transformation, versioning, portal, MCP exposure | A single internal app with no API governance need (adds cost and a hop) |

**Rule of thumb:** *DNS decides where to go (Traffic Manager), the edge decides the best path and blocks bad requests (Front Door), the regional gateway understands your app (Application Gateway), the API layer governs consumers (API Management), the balancer spreads packets (Load Balancer).* Avoid stacking two WAFs with conflicting rules, and avoid Traffic Manager in front of Front Door unless you have a specific need (it adds DNS delay).

**Retirements to know [web-checked Dec 2026]:** Application Gateway V1 retired 28 April 2026 (migrate to V2). Basic SKU public IPs and Basic Load Balancer were both retired on 30 September 2025: use Standard SKUs.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Global HTTP/S entry, CDN, edge WAF | Azure Front Door (Standard/Premium, WAF) | CloudFront + AWS WAF + Shield; Global Accelerator for TCP/UDP anycast (verify) | Global external Application Load Balancer + Cloud CDN + Cloud Armor | Cloudflare, Akamai, Fastly |
| Regional L7 load balancer with WAF | Application Gateway v2 with WAF; Application Gateway for Containers | Application Load Balancer (ALB) + AWS WAF | Regional external/internal Application Load Balancer + Cloud Armor | NGINX, HAProxy, Envoy, Traefik |
| L4 load balancer | Azure Load Balancer (Standard; cross-region tier) | Network Load Balancer (NLB); Gateway Load Balancer for appliances | Network (passthrough) Load Balancer, regional or global proxy network LB | HAProxy, LVS, MetalLB |
| DNS-based traffic routing | Traffic Manager (priority, weighted, performance, geographic, multivalue, subnet) | Route 53 routing policies (failover, latency, geolocation, weighted) + health checks | Cloud DNS routing policies (verify); global load balancing usually preferred | NS1, Cloudflare Load Balancing |
| API gateway | API Management (Consumption, Developer, Standard, Premium and v2 tiers: verify current) | API Gateway (REST, HTTP, WebSocket APIs) | Apigee (full), API Gateway, Cloud Endpoints | Kong, Tyk, WSO2, Envoy Gateway, NGINX |
| Reverse proxy / ingress | Application Gateway, Front Door, App Service built-ins, AKS application routing (Gateway API) or Application Gateway for Containers | ALB ingress controller on EKS, CloudFront | GKE Ingress / Gateway API, Cloud Load Balancing | NGINX, Envoy, Apache HTTP Server, Traefik, Caddy |
| Private connectivity to PaaS | Private Link / Private Endpoint | AWS PrivateLink, VPC endpoints | Private Service Connect | n/a |
| Network firewall | Azure Firewall, NSG, Firewall Policy | Security groups, NACLs, Network Firewall | VPC firewall rules, Cloud Firewall (verify) | Palo Alto, Fortinet, pfSense |
| DNS | Azure DNS, Private DNS zones, DNS Private Resolver | Route 53, Route 53 Resolver | Cloud DNS, private zones | BIND, CoreDNS, Cloudflare |

> **AKS ingress, December 2026.** The community ingress-nginx project was retired in March 2026, and Azure support for the managed NGINX in the AKS application routing add-on ended in November 2026. For new designs use the Kubernetes Gateway API, through the [application routing Gateway API implementation](https://learn.microsoft.com/azure/aks/app-routing-gateway-api) or Application Gateway for Containers, and plan a migration for clusters still on NGINX.

**Choose Azure** when apps already run on Azure: Front Door plus Application Gateway plus API Management is a well documented, integrated pattern with shared WAF policies and Entra ID. **Choose AWS** if the workload is on AWS: CloudFront + ALB + API Gateway is the equivalent trio, with Route 53 doing Traffic Manager's job. **Choose GCP** for a single global anycast load balancer that covers much of Front Door and Application Gateway in one product. **Choose open source** (NGINX, Envoy, Kong) for portability or on-premises, accepting the operations burden. A multi-cloud edge such as Cloudflare can sit in front of any of them.

## 9. How to use it (hands-on, Azure first)
**Part A: gateways and balancers**
1. **Regional web balancing:** create two App Service or Container App instances in one region; create an Application Gateway v2 (WAF_v2) in its own subnet `snet-agw` of a VNet; add a backend pool, HTTP settings, health probe, and a path rule `/api/*` to pool B (placeholders everywhere, no secrets).
2. **Global entry:** create a Front Door Standard/Premium profile; add the Application Gateway public hostname as an origin; add a second origin in another region; configure health probe, priority/weight and a WAF policy in Prevention mode after a Detection-mode trial.
3. **API governance:** create an API Management instance; import an OpenAPI definition; add policies `validate-jwt` (see [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/10-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md)), `rate-limit-by-key`, and a Product requiring a subscription; lock the backend so only APIM can call it.
4. **Layer 4:** deploy two VMs in an availability zone setup behind a Standard internal Load Balancer; add a health probe on the app port and a rule for TCP 1433/3306/443 as needed.
5. **DNS routing:** create a Traffic Manager profile with *Priority* routing and two endpoints; set a low TTL; stop the primary and measure how long clients take to move (this demonstrates DNS delay).
6. **Failure drills:** disable one origin; watch Front Door health; return 500 from one backend; confirm WAF blocks a simple SQL-injection test string against your own test site only.

**Part B: networking primer lab**
7. Create a VNet `10.10.0.0/16` with subnets `snet-web 10.10.1.0/24`, `snet-app 10.10.2.0/24`, `snet-data 10.10.3.0/24`; attach an NSG to each (deny inbound by default, allow only needed ports); create a Private Endpoint for a storage account with a Private DNS zone `privatelink.blob.core.windows.net`; from a VM `nslookup` the storage name and confirm a private IP is returned; add a NAT Gateway for outbound; peer a second VNet and test connectivity.
- AWS: ALB + WAF + CloudFront + API Gateway + Route 53 failover; VPC with security groups and VPC endpoints. GCP: global external Application LB + Cloud Armor + Cloud DNS; VPC firewall rules and Private Service Connect.

## 10. Architecture patterns and a reference scenario
**Reference scenario A: global e-commerce.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-13-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users[Users worldwide] --> FD[Front Door: WAF, CDN, TLS, health probes]
    FD --> EUAG[West Europe: Application Gateway WAF v2]
    FD --> USAG[East US: Application Gateway WAF v2]
    EUAG --> EUAKS[AKS storefront]
    USAG --> USAKS[AKS storefront]
    FD --> APIM[API Management: partner APIs]
    APIM --> EUAKS
    EUAKS --> DB[(Primary database with geo replica)]
    USAKS --> DB
```

</details>
**Reference scenario B: hub-and-spoke network.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-13-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Internet --> FW[Azure Firewall in hub VNet]
    OnPrem[On-premises] -->|VPN or ExpressRoute| GWH[Gateway in hub VNet]
    subgraph Hub[Hub VNet 10.0.0.0/16]
        FW
        GWH
        DNSR[DNS Private Resolver]
        Bast[Bastion]
    end
    Hub <-->|peering| S1[Spoke 1 VNet: prod app 10.1.0.0/16]
    Hub <-->|peering| S2[Spoke 2 VNet: data 10.2.0.0/16]
    S1 -->|Private Endpoint| PaaS[(Storage, SQL)]
```

</details>
Patterns: *edge-to-origin* (Front Door → regional gateway), *gateway offloading*, *gateway routing*, *backend for frontend*, *hub-and-spoke*, *private-only PaaS with Private Link*, *active-active multi-region*, *DNS failover as a cheap fallback*.

**Part B: networking primer (novice first).**

**B1. What a network is.** Devices talk using IP addresses (like house numbers). **CIDR** writes a block of addresses: `10.10.1.0/24` means addresses 10.10.1.0 to 10.10.1.255 (the number after / says how many leading bits are fixed; smaller number = bigger block). Private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Plan address space so networks you may connect never overlap.

**B2. VNet, subnet and the packet journey.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-13-9.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph VNet[VNet 10.10.0.0/16: your private network in Azure]
        subgraph web[snet-web 10.10.1.0/24]
            VM1[Web VM]
        end
        subgraph app[snet-app 10.10.2.0/24]
            VM2[App VM]
        end
        subgraph data[snet-data 10.10.3.0/24]
            DB[(Database)]
        end
    end
    Internet --> NSGw{NSG on web subnet} --> VM1
    VM1 --> NSGa{NSG on app subnet} --> VM2
    VM2 --> NSGd{NSG on data subnet} --> DB
```

</details>
- **VNet** = your isolated private network. **Subnet** = a slice of it, used to group and control resources.
- **NSG (network security group)** = a list of allow/deny rules by source, destination, port, protocol; evaluated by priority number (lowest first). Default: deny inbound from the internet, allow VNet-internal traffic.
- **Route table / UDR (user-defined route)** = where packets go next; use it to force traffic through a firewall.
- **Public IP** = reachable from the internet (use Standard SKU). **NAT Gateway** = lets private resources reach the internet outbound with a stable IP, without being reachable inbound.

**B3. Connecting networks.**
| Need | Azure | AWS | GCP |
|---|---|---|---|
| Connect two VNets/VPCs | VNet peering (not transitive) | VPC peering, Transit Gateway | VPC peering, Network Connectivity Center |
| Many-to-many, hub | Hub-and-spoke, Virtual WAN | Transit Gateway | Network Connectivity Center |
| On-premises over internet | VPN Gateway (site-to-site, IPsec) | Site-to-Site VPN | Cloud VPN |
| On-premises private line | ExpressRoute | Direct Connect | Cloud Interconnect |
| Private access to PaaS | Private Endpoint / Private Link | PrivateLink, VPC endpoint | Private Service Connect |
| Admin access without public IPs | Azure Bastion | Systems Manager Session Manager | IAP TCP forwarding |

**B4. DNS: the internet's phone book.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-13-10.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Stub or recursive resolver
    participant Root as Root and TLD servers
    participant Auth as Authoritative DNS Azure DNS
    B->>S: shop.contoso.com?
    S->>S: cache hit? if yes answer now
    S->>Root: who answers for contoso.com?
    Root-->>S: ask the authoritative servers
    S->>Auth: shop.contoso.com?
    Auth-->>S: A record 203.0.113.10, TTL 300s
    S-->>B: 203.0.113.10 (cached for TTL)
```

</details>
| Record | Meaning |
|---|---|
| A / AAAA | Name → IPv4 / IPv6 address |
| CNAME | Name → another name (not allowed at the zone apex) |
| ALIAS (Azure alias record) | Apex name → Azure resource such as Front Door or Traffic Manager |
| MX / TXT / NS | Mail, text (verification, SPF), delegated name servers |
- **TTL** = how long answers are cached; low TTL = faster change, more queries. **Private DNS zone** = names that resolve only inside linked VNets (for example `privatelink.database.windows.net` for private endpoints). **DNS Private Resolver** = forwards queries between on-premises and Azure. Classic failure: private endpoint created but the DNS zone is not linked, so the name still resolves to the public IP.

**B5. WAF, firewall, DDoS: who blocks what.**
| Control | Layer | Blocks | Azure | AWS | GCP |
|---|---|---|---|---|---|
| NSG / security group | 3–4 | Ports and IPs | NSG | Security groups, NACLs | VPC firewall |
| Network firewall | 3–7 | Traffic between networks, FQDN filtering, IDS | Azure Firewall | Network Firewall | Cloud Firewall |
| WAF | 7 | SQL injection, XSS, bots (OWASP rule sets), rate limits | WAF on Front Door / Application Gateway | AWS WAF | Cloud Armor |
| DDoS protection | 3–7 | Volumetric floods | DDoS Protection (plus built-in basics) | Shield | Cloud Armor / built-in |
- **WAF modes:** *Detection* logs only; *Prevention* blocks. Always start in Detection, tune false positives, then switch. Keep WAF on the *edge* (Front Door) or the *regional gateway*, with a shared policy, not both with different rules.

**B6. TLS in one paragraph.** TLS encrypts traffic. **TLS termination** = the gateway decrypts, inspects (WAF can only inspect decrypted traffic), then re-encrypts to the backend (*end-to-end TLS*). Certificates live in Key Vault; automate renewal.

**B7. Putting the primer together: what happens when a customer opens the shop.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-13-11.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor C as Customer
    participant D as DNS
    participant F as Front Door with WAF
    participant G as Application Gateway in VNet
    participant A as App pod in AKS subnet
    participant P as Private Endpoint to SQL
    C->>D: resolve shop.contoso.com
    D-->>C: Front Door anycast address
    C->>F: HTTPS request, TLS ends at edge
    F->>F: WAF rules, cache check
    F->>G: forward to healthy origin, new TLS session
    G->>A: route by URL path, NSG allows only the gateway subnet
    A->>P: private IP via Private DNS, no public internet
    P-->>A: data
    A-->>C: response back through the same path
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multiple regions and zones, health probes, fast failover (Front Door), zone-redundant gateways and Standard load balancers, retired SKUs migrated. |
| Security | WAF in Prevention, TLS 1.2+ and end-to-end TLS, private origins locked to the gateway (Front Door ID header or Private Link), NSGs default deny, no public IPs on backends, DDoS protection for exposed IPs. |
| Cost Optimization | Gateways and firewalls are always-on, billed by capacity and data: right-size, avoid duplicate layers, use caching to cut origin traffic; check current pricing. |
| Operational Excellence | Alerts on origin health, WAF blocks, 5xx rates, certificate expiry; IaC for all rules; shared WAF policies; tested failover runbooks. |
| Performance Efficiency | CDN caching, HTTP/2 and keep-alive, compression, anycast edge, choose Layer 4 for raw throughput, path-based routing to right-sized pools. |

## 12. Security, governance and cost
Lock origins so only the edge can reach them; never expose backend public IPs; validate tokens at gateway and service; restrict management ports with Bastion or just-in-time access; central DNS and certificate ownership; log WAF and gateway to a SIEM; use Azure Policy to deny public IPs on selected subnets; remember Application Gateway needs a dedicated subnet; keep address plans in a governed IPAM register.

## 13. Common pitfalls and anti-patterns
- Using Traffic Manager and expecting instant failover (DNS caching).
- Putting two different WAF policies in series and debugging phantom blocks.
- Private endpoint without the matching Private DNS zone link.
- Overlapping CIDR ranges that block later peering or VPN.
- Assuming VNet peering is transitive.
- Leaving V1 Application Gateways, Basic public IPs or Basic load balancers in place.
- Origins still reachable directly, bypassing the WAF.
- Using API Management as a general load balancer.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity vs capability: each extra layer adds cost, latency and failure modes, so add a layer only for a stated need (global reach, WAF, API governance). **Stakeholder questions:** Where are users? Is traffic web or other protocols? Do we publish APIs to outsiders? Which compliance zones apply? What failover time is acceptable? Who owns DNS and certificates? **Checklist:** [ ] entry design chosen from the flowchart [ ] origins locked down [ ] WAF mode and tuning plan [ ] address plan without overlaps [ ] private DNS tested [ ] failover tested [ ] retired SKUs absent [ ] cost per layer estimated.

## 15. Glossary
- **Reverse proxy:** receives requests and passes them to the right server.
- **API gateway:** one front door for all API calls.
- **Load balancer:** shares requests between several servers.
- **Layer 4 and Layer 7:** routing by address and port, or by the content of the web request.
- **Anycast:** one address announced from many places; the nearest one answers.
- **CDN:** content delivery network: servers near users that keep copies.
- **WAF:** a firewall that filters harmful web requests.
- **TLS termination:** the point at which encryption ends.
- **Health probe:** a regular check of whether an instance works.
- **Origin:** the server that owns the content behind a CDN.
- **Backend pool:** the servers behind a load balancer.
- **DNS:** the system that turns names into addresses.
- **A, CNAME, alias record:** a name that leads to an address, to another name, or to an Azure resource.
- **TTL:** how long a value is kept before it expires.
- **VNet:** your private network inside Azure.
- **Subnet:** a smaller part of a virtual network.
- **CIDR:** a short way to write a range of IP addresses, such as 10.0.1.0/24.
- **NSG:** a list of rules that allow or block traffic to a subnet or a machine.
- **UDR:** a route you add to send traffic along a path you choose.
- **NAT gateway:** gives machines in a subnet a shared, fixed address for outgoing traffic.
- **Peering:** a direct private connection between two virtual networks.
- **Hub-and-spoke:** a central network with shared services, connected to one network per workload.
- **Private Link/Endpoint:** a private address for an Azure service in your network.
- **ExpressRoute:** a private connection to Azure that does not use the public internet.
- **Bastion:** a service for administering machines from the browser, without a public address on them.
- **DDoS:** flooding a service with traffic until it fails.

## 16. Self-check questions and an exercise
1. Which Azure service fails over faster, Front Door or Traffic Manager, and why?
2. When would you put Application Gateway behind Front Door?
3. What does an API gateway do that a load balancer does not?
4. How many addresses are in a /24, and what is a /16?
5. Why does a private endpoint sometimes still resolve to a public IP?
6. Why is VNet peering not transitive, and how do hubs solve this?
7. Which Azure service is the AWS CloudFront equivalent?

**Exercise.** Design the entry for a SaaS with users in Europe and North America, a public partner API and a database that must not be internet-reachable. Draw the flow, name each service, WAF placement, DNS records and CIDR plan.

**Answers.** 1) Front Door: it proxies traffic and probes origins, while Traffic Manager only changes DNS answers that clients cache. 2) Regional WAF and path routing, AKS ingress, or VNet-scoped TLS while the edge handles global routing and caching. 3) Authentication, authorisation, quotas, transformation, versioning, aggregation, developer portal. 4) A /24 has 256 addresses (Azure reserves 5 per subnet, so 251 usable); a /16 has 65,536. 5) The Private DNS zone is missing or not linked to the VNet. 6) Peering links two VNets only; use hub routing through a firewall or Virtual WAN. 7) Front Door (CDN and edge), roughly. Exercise: Front Door (WAF, CDN) → API Management for partner API and Application Gateway or direct to Container Apps for web; SQL through Private Endpoint with private DNS; VNets 10.0.0.0/16 hub and 10.1.0.0/16, 10.2.0.0/16 spokes; Traffic Manager only if non-HTTP.

## 17. Further reading
- [learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview) (web-checked)
- [learn.microsoft.com/azure/frontdoor/front-door-lb-with-azure-app-delivery-suite](https://learn.microsoft.com/azure/frontdoor/front-door-lb-with-azure-app-delivery-suite) (web-checked)
- [learn.microsoft.com/azure/application-gateway/v1-retirement](https://learn.microsoft.com/azure/application-gateway/v1-retirement) (web-checked)
- [learn.microsoft.com/azure/virtual-network](https://learn.microsoft.com/azure/virtual-network) (verify), [learn.microsoft.com/azure/dns](https://learn.microsoft.com/azure/dns) (verify), [learn.microsoft.com/azure/web-application-firewall](https://learn.microsoft.com/azure/web-application-firewall) (verify)
- [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) (private address space), [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035) (DNS)

## 18. Gaps identified and filled
**Also covered:** the five Azure services and how they combine, decision flowchart, AWS and GCP equivalents, DNS vs proxy failover, networking primer (CIDR, VNet, NSG, routes, DNS, WAF, Private Link, NAT, peering, firewall, TLS), hub-and-spoke, hands-on labs, retirement warnings.

---
**Previous:** [Azure API Management: policies, tiers, products and the AI gateway](12-Azure-API-Management-Deep-Dive.md) · **Next:** [Real-time communication: simplex, duplex, SSE, WebSockets](14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md) · [Learning path](../LEARNING-PATH.md)
