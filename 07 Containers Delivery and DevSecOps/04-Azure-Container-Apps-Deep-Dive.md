# 04 Azure Container Apps deep dive: environments, revisions, scaling, Dapr, jobs and networking

**Step 98 of 219** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 4 h


> Information reflects December 2026. Written from stable platform knowledge and the load-balancing and messaging guidance reviewed earlier; Azure features, tiers, limits and CLI names marked "verify" were not web-checked this round. No prices or limits are stated: check current pricing and quotas. Deepens the Container Apps row in [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md).

## 1. Title and learning goals
- Explain what Azure Container Apps (ACA) is, what it runs on and what it hides.
- Configure environments, revisions, ingress, scaling (including scale to zero and KEDA), secrets, identity, Dapr and jobs.
- Decide between Container Apps, App Service, AKS and Functions, with AWS and GCP equivalents.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
Containers basics ([Containers and Kubernetes](../TOPICS.md#containers-and-kubernetes)); [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md).

## 4. Why
Many teams need containers and microservices but not Kubernetes administration. Container Apps is Microsoft's serverless container platform for that gap, and it appears in most modern Azure reference architectures. Knowing exactly what it manages for you (and what it does not) prevents both over-engineering with AKS and hitting walls with App Service.

## 5. What it is
**Shipping-container analogy (novice).** You hand the port (Azure) a container with your app inside; the port finds space, adds more containers when ships queue up, removes them when idle (even to zero), and sends traffic to the right one. You never operate the cranes (Kubernetes nodes and control plane).

**Definition.** Azure Container Apps runs containerised apps and jobs on a managed platform built on Kubernetes technologies (including KEDA for event-driven scaling, Envoy for ingress and Dapr as an optional sidecar), without exposing the Kubernetes API.

| Concept | Meaning |
|---|---|
| **Environment** | Secure boundary around one or more container apps; shared virtual network, logging and (optionally) workload profiles. Apps in one environment can talk to each other privately |
| **Container app** | One deployable service: image(s), CPU/memory, ingress, scale rules, secrets |
| **Revision** | Immutable snapshot of a container app version; new config or image creates a new revision. Modes: single (latest only) or multiple (traffic splitting) |
| **Replica** | A running instance of a revision |
| **Ingress** | HTTP/TCP entry: external (internet) or internal (environment/VNet only), with TLS, custom domains and traffic weights |
| **Scale rules** | HTTP concurrency, CPU, memory, or any KEDA scaler (queue length, Event Hubs lag, cron, etc.); min replicas 0 allowed |
| **Workload profiles** | *Consumption* (pay per use, scales to zero) or *Dedicated* (reserved compute sizes, GPU options: verify) inside one environment |
| **Jobs** | Run-to-completion tasks: manual, scheduled (cron) or event-driven |
| **Dapr** | Optional sidecar APIs: service invocation, pub/sub, state, bindings, secrets |
| **Managed identity** | Identity for the app to reach Key Vault, storage, databases without secrets |

## 6. How it works
**1. Architecture at a glance.**
![Animated diagram: 6. How it works](../images/07-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users[Users] --> DNS[DNS and custom domain]
    DNS --> Ing[Environment ingress: Envoy, TLS]
    subgraph Env[Container Apps environment: shared VNet and Log Analytics]
        Ing --> Web[web app: revision web-v3, 3 replicas]
        Ing --> Api[api app: revisions v1 20 percent, v2 80 percent]
        Web -->|internal ingress| Api
        Api -->|Dapr pub/sub| Worker[worker app: scales on queue length, min 0]
        Job[Scheduled job: nightly report]
    end
    Worker --> SB[Service Bus]
    Api --> DB[(Azure SQL or Cosmos DB)]
    Env -.logs and metrics.-> LA[Log Analytics and Azure Monitor]
    Api -.managed identity.-> KV[Key Vault]
```

</details>
**2. Revisions and traffic splitting (blue-green and canary).**
![Animated diagram: 6. How it works](../images/07-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Push[Deploy new image] --> R2[Revision v2 created]
    R2 --> Split{Revision mode multiple: traffic weights}
    Split -->|90 percent| R1[Revision v1]
    Split -->|10 percent canary| R2b[Revision v2]
    R2b --> Ok{Healthy?}
    Ok -->|yes| Shift[Shift to 100 percent v2, deactivate v1]
    Ok -->|no| Back[Set 100 percent back to v1: instant rollback]
```

</details>
**3. Scaling: HTTP and event-driven, down to zero.**
![Animated diagram: 6. How it works](../images/07-04-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Req[HTTP requests] --> Rule1[HTTP scale rule: concurrent requests per replica]
    Q[Queue messages] --> Rule2[KEDA scaler: queue length]
    Rule1 --> Scaler[Platform scaler]
    Rule2 --> Scaler
    Scaler -->|add or remove replicas| Rep[Replicas: 0 to N between min and max]
    Rep -.cold start when 0.-> Note[First request waits for a replica]
```

</details>
Idle apps can scale to zero (consumption); set `minReplicas` to 1 or more for latency-sensitive APIs.

**4. Choosing a compute service (decision flow).**
![Animated diagram: 6. How it works](../images/07-04-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Workload] --> Q1{Container or code only?}
    Q1 -->|just a web app, no containers wanted| AS[App Service]
    Q1 -->|short event-driven function| FN[Azure Functions]
    Q1 -->|containers| Q2{Need Kubernetes API, custom operators, service mesh, deep node control?}
    Q2 -->|yes| AKS[AKS]
    Q2 -->|no| Q3{Microservices, APIs, workers, jobs, scale to zero, Dapr?}
    Q3 -->|yes| ACA[Container Apps]
    Q3 -->|single long-running VM-like app| VM[VM or App Service for Containers]
```

</details>
**5. Networking choices.**
![Animated diagram: 6. How it works](../images/07-04-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Public[Default: public environment]
        P1[External ingress with public IP]
    end
    subgraph Private[VNet-integrated environment]
        P2[Internal ingress with private IP] --> P3[Private DNS zone]
    end
    FD[Front Door Premium with Private Link, verify] --> P2
    AG[Application Gateway] --> P2
```

</details>
For internet apps, put Front Door or Application Gateway (with WAF) in front; for internal APIs, use internal ingress and private DNS ([Traffic management](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md)).

**6. Deployment pipeline.**
![Animated diagram: 6. How it works](../images/07-04-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Git[Git push] --> CI[CI: build, test, scan]
    CI --> ACR[Azure Container Registry: signed image]
    ACR --> CD[Deploy: az containerapp update or Bicep]
    CD --> Rev[New revision]
    Rev --> Health[Health probes pass]
    Health --> Traffic[Shift traffic]
```

</details>

## 7. Need and when to use it
| Use Container Apps when | Avoid when |
|---|---|
| Microservices, APIs, background workers, event processors | You need Kubernetes APIs, custom controllers or operators, privileged containers, full node control (use AKS) |
| You want scale to zero and event-driven scaling (KEDA) | Constant high load where reserved capacity elsewhere is cheaper (compare costs) |
| Small teams that cannot run clusters | Windows containers or niche requirements not supported (verify) |
| Dapr-based microservices | Simple web app with no container need (App Service is simpler) |
| Run-to-completion jobs and scheduled tasks | Very short functions where Functions' programming model fits better |

**Compared.**
| Dimension | Functions | App Service | **Container Apps** | AKS |
|---|---|---|---|---|
| Unit | Function | Web app | Container (app or job) | Pod (Kubernetes) |
| Ops burden | Lowest | Low | Low | Highest |
| Scale to zero | Yes (consumption) | No (except some plans, verify) | Yes | Possible with add-ons |
| Kubernetes access | None | None | None | Full |
| Event-driven scaling | Native triggers | Limited | KEDA | KEDA (you manage) |
| Best for | Glue and triggers | Classic web apps | Microservices and APIs | Complex platforms |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Serverless containers (apps) | Azure Container Apps | Amazon ECS Express Mode, ECS on Fargate | Cloud Run | Knative, Fly.io, Render |
| Managed Kubernetes | AKS | EKS | GKE | OpenShift, Rancher |
| Containerised jobs | Container Apps jobs, Azure Batch | ECS tasks, AWS Batch, Fargate | Cloud Run jobs, Batch | Kubernetes Jobs, Argo Workflows |
| Event-driven scaling | KEDA built in | Application Auto Scaling with SQS metrics, Lambda event sources | Cloud Run concurrency and min/max instances | KEDA on any Kubernetes |
| Microservice runtime APIs | Dapr in Container Apps | ECS Service Connect, Dapr on EKS | Dapr on GKE | Dapr |
| Container registry | Azure Container Registry | ECR | Artifact Registry | Harbor, GitHub Container Registry |
| Secrets and identity | Managed identity, Key Vault references | IAM task roles, Secrets Manager | Service accounts, Secret Manager | Vault |
| Ingress and edge | Built-in ingress + Front Door / Application Gateway | ALB, CloudFront | Cloud Run URLs + global load balancer | NGINX, Envoy |

**Choose Azure Container Apps** as the default for new containerised services on Azure when Kubernetes control is not required. **Choose AKS** for platform teams that need Kubernetes features or portability across clusters. **Choose Amazon ECS Express Mode or ECS Fargate / GCP Cloud Run** for the same serverless-container job on those clouds (Cloud Run is the closest equivalent). Keep apps portable by using standard containers, 12-factor configuration and Dapr/open APIs.

## 9. How to use it (hands-on, Azure first)
1. **Create the environment** (CLI sketch; verify extension and flags):
```bash
az extension add --name containerapp --upgrade
az group create -n rg-aca-demo -l <region>
az containerapp env create -n aca-env -g rg-aca-demo -l <region>
```
2. **Deploy a sample app** with external ingress:
```bash
az containerapp create -n hello -g rg-aca-demo --environment aca-env \
  --image mcr.microsoft.com/azuredocs/containerapps-helloworld:latest \
  --target-port 80 --ingress external --min-replicas 0 --max-replicas 5
```
3. **Observe scale to zero:** wait, then call the URL; note the cold start.
4. **Revisions:** set revision mode to multiple, deploy a changed image or env var, split 80/20, test, then shift 100% and deactivate the old revision.
5. **Event-driven scaling:** deploy a worker with a queue scale rule (Service Bus or Storage Queue) and `--min-replicas 0`; send 100 messages and watch replicas grow, then return to zero.
6. **Secrets and identity:** enable system-assigned managed identity; grant it access to Key Vault; reference the secret in the app instead of embedding it (placeholders: `<vault-name>`).
7. **Private networking:** create a VNet-integrated environment with a dedicated subnet; use internal ingress; front it with Application Gateway or Front Door.
8. **Dapr (optional):** enable Dapr on two apps; call one from the other by app id; add a pub/sub component bound to Service Bus.
9. **Job:** create a scheduled job with a cron expression; check execution history.
10. **Observe:** query Log Analytics for console logs and system logs; add an alert on restart count and 5xx.
- AWS equivalent: ECS Express Mode or an ECS Fargate service + SQS auto scaling. GCP: Cloud Run service with min instances 0 + Pub/Sub trigger.

## 10. Architecture patterns and a reference scenario
**Reference scenario: microservices platform without Kubernetes admin.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-04-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> FD[Front Door Premium + WAF]
    FD --> APIM[API Management]
    APIM --> Gw[Gateway app: Container Apps, internal ingress]
    Gw --> Cat[Catalog app]
    Gw --> Ord[Orders app]
    Ord -->|Dapr pub/sub| SB[Service Bus]
    SB --> Pay[Payments worker: scale on queue, min 0]
    Ord --> SQL[(Azure SQL, private endpoint)]
    Cat --> Cosmos[(Cosmos DB)]
    Env[Environment in hub-spoke spoke VNet] -.-> Log[Log Analytics, Application Insights]
    All[All apps] -.managed identity.-> KV[Key Vault]
```

</details>
Patterns: *revision-based canary release*, *event-driven worker scaling*, *internal-only services behind a gateway*, *sidecar via Dapr*, *jobs for batch and migrations*, *one environment per lifecycle stage and network boundary*.

### Worked failure walkthrough: a green release and a dead website
1. **What happened.** A new revision was released. The pipeline was green, and the website showed errors.
2. **Why.** The container had started, so the platform believed that it was fine. But the application was still loading its data, and one setting was missing. There was no readiness check, so it received traffic at once.
3. **Contain.** Send 100 percent of the traffic back to the old revision. It is still there, so this takes seconds:
```bash
az containerapp ingress traffic set -n ca-web -g rg-shop --revision-weight <old-revision>=100
```
4. **Fix.** Add a readiness check that answers "yes" only when the application can really work.
5. **Prevent.** New revisions start with 0 percent. Test them under their own address, then give them 10 percent, and then all.

**A second failure: scale to zero for the checkout.** The first customer of the morning waited 12 seconds and left. **Fix:** at least one or two copies for everything that a person waits for. Scale to zero for background work.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multiple replicas and zone redundancy where available (verify), health probes, revision rollback, retry and timeout policies. |
| Security | Managed identity, Key Vault references, private environments, WAF at the edge, image signing and scanning, restrict ingress to what is required. |
| Cost Optimization | Consumption scales to zero (pay for use) while dedicated profiles reserve capacity: model both with current pricing; set max replicas to cap runaway cost. |
| Operational Excellence | IaC (Bicep/Terraform), revisions as deployment units, Log Analytics queries, alerts on restarts and scale limits, labels and tags. |
| Performance Efficiency | Right-size CPU and memory, tune concurrency per replica, use min replicas for latency-critical APIs, keep images small to cut start time. |

## 12. Security, governance and cost
Use private ingress for non-public services; mTLS options and Dapr sidecar security (verify); no secrets in environment variables when Key Vault references exist; scan and sign images in ACR; least-privilege RBAC for deployment identities; separate environments for production and non-production; enable diagnostic logs; apply Defender for Containers (verify); keep base images patched.

## 13. Common pitfalls and anti-patterns
- Scaling to zero on a latency-critical API.
- Forgetting `maxReplicas`, allowing a retry storm to scale cost.
- Putting every app in separate environments (loses private networking and increases overhead).
- Choosing Container Apps then needing Kubernetes-only features.
- Stateful workloads without external storage (replicas are ephemeral).
- Long-lived secrets in app settings.
- Ignoring probes, so bad revisions receive traffic.

## 14. Solution Architect decision lens
**Trade-offs:** operational simplicity vs control: ACA removes cluster management at the price of Kubernetes-level flexibility. **Stakeholder questions:** Do we need Kubernetes APIs? What are the latency and scale-to-zero needs? How are services exposed? Which events drive scale? Who operates it? **Checklist:** [ ] compute choice justified against App Service, Functions, AKS [ ] environment and network design [ ] revision and rollback strategy [ ] scale rules and limits [ ] identity and secrets [ ] observability [ ] cost model.

## 15. Glossary
- **Container:** a package with an application and everything it needs to run.
- **Image:** the packaged application from which containers start.
- **Registry:** the place where images are stored.
- **Environment:** a shared, separated space in which applications run.
- **Revision:** one fixed version of a container app.
- **Replica:** one running copy.
- **Ingress:** the way traffic enters a cluster.
- **Scale rule:** decides when copies are added or removed.
- **KEDA:** a tool that scales containers by events, such as the length of a queue.
- **Dapr:** a helper that gives services common functions such as messaging and state.
- **Sidecar:** a helper container beside the main one.
- **Workload profile:** the kind and size of machine used by a container app.
- **Consumption:** you pay per run.
- **Cold start:** the delay when code runs for the first time after being idle.
- **Managed identity:** an identity that Azure creates and looks after for your application, with no password to store.
- **Key Vault reference:** a setting that points to a secret instead of holding it.
- **Job:** runs until its work is finished.
- **Health probe:** a regular check of whether an instance works.
- **Blue-green:** two full environments: switch traffic from the old one to the new one.
- **Canary:** giving a new version to a small share of users first.

## 16. Self-check questions and an exercise
1. What is a revision, and how does it give you rollback?
2. How does a Container Apps worker scale on a queue?
3. When would you pick AKS over Container Apps?
4. What is the downside of scale to zero?
5. Which Cloud Run feature is closest to Container Apps?
6. How do you keep an internal API private?

**Exercise.** Move a three-service app (web, API, worker) from VMs to Container Apps: draw the environment, ingress, scaling rules, identity, deployment pipeline and rollback plan.

**Answers.** 1) An immutable snapshot of a version; in multiple-revision mode you shift traffic back to the old one. 2) A KEDA scale rule watches queue length and the platform adds or removes replicas, down to zero. 3) You need the Kubernetes API, custom operators, deep networking or node control. 4) Cold start latency for the first request. 5) Cloud Run services and jobs. 6) Internal ingress in a VNet-integrated environment with private DNS, exposed only through a gateway. Exercise: one environment in a spoke VNet; web external via Front Door, API internal, worker with queue rule min 0; managed identity to Key Vault and SQL; pipeline builds to ACR and creates revisions with canary.

## 17. Further reading
- Microsoft Learn: Azure Container Apps overview and documentation ([learn.microsoft.com/azure/container-apps](https://learn.microsoft.com/azure/container-apps), verify)
- KEDA scalers (keda.sh, verify)
- Dapr documentation ([dapr.io](https://dapr.io), verify)
- Twelve-Factor App ([12factor.net](https://12factor.net))

## 18. Gaps identified and filled
**Also covered:** full concept model, revisions and traffic splitting, KEDA scaling, networking options, Dapr, jobs, cost levers, comparison with App Service, Functions and AKS, hands-on CLI sketch, reference architecture.

---
**Previous:** [Kubernetes services, ingress, configuration and scaling](03-Kubernetes-Services-Ingress-Configuration-and-Scaling.md) · **Next:** [AKS in production: networking, identity, upgrades, scaling, cost](05-AKS-in-Production.md) · [Learning path](../LEARNING-PATH.md)
