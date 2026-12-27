# 08 Scalability and load balancing

**Step 8 of 218** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 3 h


> Information reflects December 2026 (names checked where marked, otherwise June 2026). Check current pricing and limits. Azure first.

## 1. Title and learning goals
You will be able to:
- Choose between vertical and horizontal scaling and explain the limits of each.
- Keep application instances replaceable so a load balancer can add and remove them safely.
- Pick a balancing policy and a layer (4 or 7), and pick autoscaling signals that match the real bottleneck.

## 2. Level path
- **Novice:** sections 4–6, 15.
- **Practitioner:** sections 7–9, 13, 16.
- **Architect:** sections 10–14.

## 3. Prerequisites
**Read first:** [Latency, throughput and capacity](07-Latency-Throughput-and-Capacity-Budgets.md). **Later, to go deeper:** [Networking and the request path](09-Networking-and-the-Request-Path.md) (step 9).

## 4. Why
Buying one bigger server hits a hardware ceiling and leaves one point of failure. Pointing every user at one server means it overloads and everything fails. Without health-aware balancing, a single crashed instance keeps receiving traffic and users see errors.

## 5. What it is
**Plain language.** Scalability is handling more work by adding resources. A load balancer shares incoming requests among several servers.

**Analogy.** Open more checkout counters instead of hiring one faster cashier; a host seats guests across all the tables.

**Technical definition.** *Vertical scaling* adds CPU or memory to one machine. *Horizontal scaling* adds instances. A *load balancer* distributes requests to healthy backends using a policy (round robin, weighted, least connections) at Layer 4 (transport) or Layer 7 (HTTP).

## 6. How it works
Principles:
- Measure the bottleneck first. More application servers cannot repair a saturated database.
- Keep handling replaceable: store durable data outside the instance; use shared sessions or signed tokens; keep uploads in object storage; local caches are fine if losing them does not break correctness.
- Policies: round robin rotates; weights reflect unequal capacity; least connections tracks active connections, which may not match CPU or request cost. Layer 4 routes transport traffic; Layer 7 can route by host, path or header.
- Scale on useful signals (CPU, latency, queue age, concurrency). Allow for startup time; autoscaling cannot absorb every burst. Set minimum and maximum capacity and prevent rapid flapping.
- Survive change: readiness checks admit traffic; drain active requests before removing an instance; spread across zones; verify capacity after losing the largest zone; protect the load-balancing layer and shared dependencies too.

![Animated diagram: 6. How it works](../images/01-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    LB[Load balancer: health-aware] --> A[App A zone 1]
    LB --> B[App B zone 2]
    A --> S[(Durable state: data, sessions, files)]
    B --> S
```

</details>
*Instances change; durable state stays shared and must itself be highly available.*

## 7. Need and when to use it
**Use it** for any internet-facing or business-critical service, and for batch workers pulling from a queue.
**Do not** scale horizontally before you know the bottleneck, and do not add instances for state you have not externalised (in-memory sessions, local files).

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| L7 HTTP load balancing, regional | Application Gateway | Application Load Balancer | Regional external Application Load Balancer | NGINX, HAProxy, Envoy |
| L4 load balancing | Azure Load Balancer | Network Load Balancer | Network Load Balancer (passthrough) | HAProxy, LVS |
| Global HTTP entry and CDN | Azure Front Door | CloudFront + Global Accelerator | Global external Application Load Balancer | Cloudflare |
| DNS-based traffic steering | Traffic Manager | Route 53 | Cloud DNS routing policies | external-dns, PowerDNS |
| Autoscaling VMs | Virtual Machine Scale Sets | Auto Scaling groups | Managed instance groups | Kubernetes HPA/KEDA |
| Autoscaling PaaS/containers | App Service autoscale, Container Apps (KEDA), AKS | ECS/EKS autoscaling, Lambda | Cloud Run, GKE autoscaler | Kubernetes HPA, KEDA |

**Choose Azure when** workloads and identity are in Azure; Front Door suits global HTTP, Application Gateway suits regional WAF-fronted apps. **Choose AWS when** you are on ECS/Lambda and want ALB integrations. **Choose GCP when** you want one global anycast IP with Cloud Run or GKE.

## 9. How to use it (hands-on, Azure first)
Example: two web instances behind Application Gateway (placeholder names).

1. **Resource group and network.**
```bash
az group create -n rg-demo-weu -l westeurope
az network vnet create -g rg-demo-weu -n vnet-demo --address-prefixes 10.10.0.0/16 \
  --subnet-name snet-app --subnet-prefixes 10.10.1.0/24
```
2. **Scale set (zones 1,2,3).**
```bash
az vmss create -g rg-demo-weu -n vmss-web --image Ubuntu2204 --instance-count 2 \
  --vnet-name vnet-demo --subnet snet-app --zones 1 2 3 \
  --admin-username azureuser --generate-ssh-keys
```
3. **Autoscale rule (CPU).**
```bash
az monitor autoscale create -g rg-demo-weu --resource vmss-web \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --min-count 2 --max-count 10 --count 2 -n as-web
az monitor autoscale rule create -g rg-demo-weu --autoscale-name as-web \
  --condition "Percentage CPU > 65 avg 5m" --scale out 2
az monitor autoscale rule create -g rg-demo-weu --autoscale-name as-web \
  --condition "Percentage CPU < 30 avg 10m" --scale in 1
```
4. **Add Application Gateway** in the portal or with `az network application-gateway create` and set a **health probe** (path `/healthz`). Verify the flags against your CLI version.
5. **Test:** stop one instance, confirm users see no errors; run Azure Load Testing to confirm scale-out triggers.
- AWS: Auto Scaling group + ALB target group with a health check. GCP: managed instance group + health check + load balancer.
- Prefer Container Apps scale rules (HTTP concurrency or queue length via KEDA) when you run containers.

## 10. Architecture patterns and a reference scenario
**Scenario.** Event-ticketing web tier.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users] --> FD[Front Door + WAF]
    FD --> AG[Application Gateway]
    AG --> A1[App instance zone 1]
    AG --> A2[App instance zone 2]
    A1 --> R[(Managed Redis: sessions, cache)]
    A2 --> R
    A1 --> SQL[(Azure SQL: zone-redundant)]
    A2 --> SQL
    A1 --> BL[(Blob: uploads)]
```

</details>
*Stateless web tier in two zones; shared state in redundant managed stores.*

Pattern notes: scale the web tier on request concurrency; scale workers on queue age; keep minimum capacity high enough to survive losing a zone.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multiple instances, zones, health checks and draining remove single points of failure. |
| Security | The balancer is a choke point for TLS and a WAF; secure it and keep backends private. |
| Cost optimization | Autoscaling pays for demand; reserve a baseline, scale peaks on demand. |
| Performance efficiency | Right signal and policy keep latency flat under load. |
| Operational excellence | Immutable images and rolling updates make changes routine. |

AWS and Google Cloud publish equivalent frameworks.

## 12. Security, governance and cost
- Keep backends in private subnets; allow inbound only from the balancer (NSG rules).
- Terminate TLS at the edge and re-encrypt to the origin if the data is sensitive (see [Networking and the request path](09-Networking-and-the-Request-Path.md)).
- RBAC: limit who can change autoscale rules and probes; use Azure Policy to require zones for production.
- Cost drivers: instance hours, balancer capacity units, data processed, idle minimum capacity. **Tip:** use reserved or savings plans for the steady baseline and autoscale for the rest. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Scaling the app tier when the database is saturated.
- Sticky sessions hiding state that should be shared.
- Health checks that only test the process, not its dependencies (or tests so deep one dependency outage drains every instance).
- Autoscale thresholds that flap; no cooldown.
- Counting capacity without removing the largest zone.

## 14. Solution Architect decision lens
**Trade-offs:** vertical is simple but capped; horizontal needs stateless design and coordination; L7 gives rich routing at higher cost per request.
**Ask:** What is the bottleneck today? Where does state live? What is the warm-up time? What is the surge shape? Which zones/regions are required?
**Checklist:**
- [ ] Bottleneck measured.
- [ ] State externalised.
- [ ] Health probes tested, drain time set.
- [ ] Min/max capacity set; loss of one zone survivable.
- [ ] Load test includes a scale-out event.

## 15. Glossary
- **Vertical scaling (scale up):** a bigger machine.
- **Horizontal scaling (scale out):** more machines.
- **Round robin:** rotate across backends in turn.
- **Least connections:** send to the backend with the fewest active connections.
- **Layer 4 / Layer 7:** transport-level vs HTTP-level routing.
- **Health probe:** a check that decides whether a backend receives traffic.
- **Draining:** letting active requests finish before removing an instance.
- **Availability zone:** one or more datacentres in a region with their own power, cooling and network.

## 16. Self-check questions and an exercise
1. Why can adding web servers fail to fix slow checkouts?
2. What should be stored outside an instance so it can be replaced?
3. When is least connections a worse choice than round robin?
4. Why verify capacity after losing the largest zone?

**Exercise.** Design the scale rule for a service whose requests wait on a slow downstream API.

**Answers.** 1) The database or a dependency may be the bottleneck. 2) Durable data, sessions, uploads. 3) When connection count does not reflect cost (long-lived idle connections). 4) Surviving zones take the lost zone's traffic. Exercise: scale on concurrency or latency, not CPU; cap maximum capacity so a slow dependency is not hammered; add a circuit breaker ([Circuit breakers, resilience, DR](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md)).

## 17. Further reading
- Microsoft Learn: [Load-balancing options in Azure](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview) (verify the exact URL).
- Microsoft Learn: [Autoscale overview](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview), Azure Monitor (verify).
- AWS: Elastic Load Balancing docs ([docs.aws.amazon.com/elasticloadbalancing/](https://docs.aws.amazon.com/elasticloadbalancing/)).
- Google Cloud: Cloud Load Balancing docs ([cloud.google.com/load-balancing/docs](https://cloud.google.com/load-balancing/docs)).

## 18. Gaps identified and filled
**Also covered:** Cloud service mapping; CLI walkthrough; reference scenario; pillar mapping; security and cost; pitfalls; exercise.
**Verify:** CLI flags in step 3–4, and Application Gateway versus Front Door positioning for your region.

---
**Previous:** [Latency, throughput and capacity](07-Latency-Throughput-and-Capacity-Budgets.md) · **Next:** [Networking and the request path](09-Networking-and-the-Request-Path.md) · [Learning path](../LEARNING-PATH.md)
