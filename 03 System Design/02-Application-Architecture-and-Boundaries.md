# 02 Application architecture and boundaries

**Step 25 of 204** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first; names marked "verify" should be checked against current docs.

## 1. Title and learning goals
You will be able to:
- Choose between a modular monolith and services, and justify the split with a reason.
- Place a boundary around data ownership and name who may change what.
- Pick a compute model (App Service, Container Apps, AKS, Functions) for the workload.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Scalability](../01%20Start%20Here/08-Scalability-and-Load-Balancing.md).

## 4. Why
Splitting into many services too early multiplies network calls, deployments and failure modes. One tangled codebase, on the other hand, slows every team. The right boundary is where change, scale, ownership or failure isolation genuinely differ.

## 5. What it is
**Plain language.** Application architecture is how code is divided into parts and who owns each part's data.
**Analogy.** A restaurant: one kitchen with stations (modular monolith) vs. separate food stalls with their own cooks and tills (services).
**Technical definition.** A *modular monolith* is one deployable with strict internal module boundaries. *Services* are independently deployable units owning their data and exposing contracts. A *bounded context* is a part of the domain with its own language and model.

## 6. How it works
1. Start from the domain: ticketing has Catalogue, Inventory, Orders, Payments, Notifications.
2. Group by data ownership: each owner is the only writer of its data; others read through an API or events.
3. Begin with a modular monolith; extract a module only when it needs independent scaling, release cadence, technology or fault isolation.
4. Define contracts (API, events) and version them.
5. Count the costs of splitting: network latency, partial failure, distributed transactions, testing and operations.

![Animated diagram: 6. How it works](../images/03-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Monolith [Modular monolith: one deployable]
      C[Catalogue module]
      O[Orders module]
      P[Payments module]
    end
    O -->|in-process interface| C
    O -->|in-process interface| P
    Monolith --> DB[(One database, schema per module)]
```

</details>
*Boundaries live in code and schema first; a module can become a service later.*

## 7. Need and when to use it
**Use services** when teams are large, release independently, or one capability has very different load (for example image resizing). **Prefer a modular monolith** for small teams, an unclear domain, or early products.
**Do not** split by technical layer (one "database service") or by every entity.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Simple web hosting (PaaS) | App Service | Elastic Beanstalk / Amazon ECS Express Mode | App Engine / Cloud Run | Heroku-style PaaS |
| Serverless containers | Azure Container Apps | ECS Fargate / Amazon ECS Express Mode | Cloud Run | Knative |
| Kubernetes | AKS | EKS | GKE | upstream Kubernetes |
| Functions | Azure Functions | Lambda | Cloud Run functions | OpenFaaS |
| VMs | Virtual Machines / VMSS | EC2 | Compute Engine | any |

**Choose Azure when** you want Container Apps (KEDA scaling, Dapr) without managing Kubernetes, or AKS for platform control. **AWS** when ECS/Lambda dominate your estate. **GCP** when Cloud Run's simplicity fits.

## 9. How to use it (hands-on, Azure first)
1. Create a Container Apps environment and app (placeholder names):
```bash
az containerapp env create -g rg-demo-weu -n cae-demo -l westeurope
az containerapp create -g rg-demo-weu -n ca-orders --environment cae-demo \
  --image mcr.microsoft.com/k8se/quickstart:latest --ingress external --target-port 80 \
  --min-replicas 1 --max-replicas 10
```
2. Add a scale rule on HTTP concurrency (portal: Scale → Add rule).
3. Structure a .NET monolith with one project per module and an `internal` visibility rule; add architecture tests (for example NetArchTest) to forbid cross-module references to internals.
4. Document boundaries in a context map (see Cloud Architecture Foundations, architecture documentation).
- AWS: ECS Fargate service. GCP: `gcloud run deploy`. Verify flags in current docs.

## 10. Architecture patterns and a reference scenario
**Scenario.** Ticketing starts as a modular monolith; the Notifications module is extracted first because it needs queue-driven scaling.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web[Web/API: Container Apps] --> Orders
    subgraph Core[Core app]
      Orders --> Inventory
      Orders --> Catalogue
    end
    Orders -->|OrderConfirmed event| SB[(Service Bus)]
    SB --> Notif[Notifications service: scales on queue length]
    Core --> SQL[(Azure SQL)]
    Notif --> Email[Email provider]
```

</details>
*Extraction follows a real reason (independent scaling), and the link is an event, not a shared table.*

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | More services means more partial failures; isolate with timeouts and breakers. |
| Security | Each boundary is a trust decision; authenticate between services. |
| Cost optimization | Fewer, larger units are cheaper to run for small teams. |
| Operational excellence | Each service adds pipelines, dashboards and on-call load. |
| Performance efficiency | In-process calls are cheaper than network calls. |

## 12. Security, governance and cost
- Use managed identities for service-to-service access; no shared passwords.
- Separate data stores or schemas with separate credentials per module/service.
- Policy: require private ingress for internal services (Azure Policy).
- Cost: replicas, environment, observability volume. **Tip:** scale to zero for spiky or internal workloads. Check current pricing.

## 13. Common pitfalls and anti-patterns
- "Distributed monolith": services that must deploy together or share a database.
- Splitting by technical layer.
- Chatty synchronous calls across services.
- No ownership: two services writing the same table.
- Adopting Kubernetes without capacity to operate it.

## 14. Solution Architect decision lens
**Trade-offs:** team autonomy vs operational overhead; consistency vs independence; speed now vs flexibility later.
**Ask:** How many teams? How often does each part change? What fails independently? What is the operations budget?
**Checklist:**
- [ ] Domain boundaries named; data ownership assigned.
- [ ] Reason recorded for each extraction.
- [ ] Contracts versioned.
- [ ] Compute model matched to team skills.

## 15. Glossary
- **Monolith:** one deployable unit. **Modular monolith:** monolith with enforced internal boundaries.
- **Service:** independently deployable unit.
- **Bounded context:** domain area with its own model and language.
- **Coupling / cohesion:** dependence between parts / relatedness within a part.
- **Distributed monolith:** services that behave like a monolith but cost more.

## 16. Self-check questions and an exercise
1. Name two valid reasons to extract a service.
2. Why is a shared database across services a smell?
3. What does a modular monolith keep that a distributed system loses?
4. Which compute option fits a bursty queue consumer?

**Exercise.** Draw boundaries for a food-delivery app and decide which one you would split first.

**Answers.** 1) Independent scaling; different release cadence/ownership; fault isolation. 2) Hidden coupling; changes break others. 3) Cheap in-process calls and local transactions. 4) Container Apps (KEDA queue scaling) or Functions. Exercise: sample split: Orders, Restaurants, Delivery tracking; split tracking first (high write rate, different scale).

## 17. Further reading
- Microsoft Learn: Azure Architecture Center, "[Choose an Azure compute service](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree)" (verify URL).
- Microsoft Learn: [Domain analysis for microservices](https://learn.microsoft.com/azure/architecture/microservices/model/domain-analysis) (verify).
- Martin Fowler: MonolithFirst article ([martinfowler.com/bliki/MonolithFirst.html](https://martinfowler.com/bliki/MonolithFirst.html), verify).

## 18. Gaps identified and filled
**Also covered:** Modular monolith guidance, compute mapping, CLI example, architecture tests, anti-patterns.
**Verify:** CLI flags; Container Apps feature names.

**See also:** [Architectural styles](03-Architectural-Styles.md), [Architectural patterns](15-Architectural-Patterns.md) and [Design patterns and principles](../05%20Building%20Applications/03-Design-Patterns-and-Principles.md).

---
**Previous:** [Caching, eviction and CDNs](01-Caching-Eviction-and-CDNs.md) · **Next:** [Architectural styles](03-Architectural-Styles.md) · [Learning path](../LEARNING-PATH.md)
