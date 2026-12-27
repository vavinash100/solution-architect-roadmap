# 07 Deployment strategies in depth: recreate, rolling, blue-green, canary, A/B, shadow, ring-based and feature flags

**Step 101 of 219** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Azure Pipelines deployment jobs support three strategies (`runOnce`, `rolling`, `canary`), and the `rolling` strategy applies only to virtual machine resources in an environment. App Service deployment slots need the Standard, Premium or Isolated tier, can warm up before a swap, can send a chosen percentage of production traffic to a slot, and slots share the plan's compute. Kubernetes Deployments use `RollingUpdate` by default with `maxSurge` and `maxUnavailable` (default 25% each), and readiness probes decide when a new pod receives traffic. Blue-green, canary analysis and automatic rollback in Kubernetes usually need a tool such as Argo Rollouts or Flagger. No prices or limits are quoted: check current pricing and App Service limits. Snippets are placeholders and marked "verify" where exact syntax matters.

## 1. Title and learning goals
- Name and draw the **eight release strategies** and say what each trades off: downtime, cost, risk, speed of rollback and complexity.
- Separate **deployment** (new code is on servers) from **release** (users see it), and use feature flags to separate them.
- Implement a rolling update, a slot swap with traffic split, a Container Apps revision split and a Kubernetes canary.
- Choose a strategy for a given service, data change and team maturity, and decide **rollback versus roll-forward**.
- Handle the hard part: **database changes** with the expand and contract method.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[CI/CD and deployment strategies](../02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md), [Container Apps](04-Azure-Container-Apps-Deep-Dive.md) and [Kubernetes architecture, pods and workload controllers](02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md). You should know what a load balancer, a health probe and a pipeline are.

## 4. Why
Every release is a risk. A bad release can take the business down, and a team that fears releases ships rarely, which makes each release bigger and riskier. **Deployment strategies are the safety mechanisms** that make releases small, frequent and reversible.

**Analogy: replacing the engine of a bus.**

| Strategy | Bus analogy |
|---|---|
| Recreate | Stop the bus, swap the engine, restart. Passengers wait |
| Rolling | Replace one bus at a time in the fleet while the others keep running |
| Blue-green | Build a second identical bus, test it, then move all passengers across at once |
| Canary | Let a few brave passengers ride the new bus first and watch them |
| A/B test | Two bus designs run at once to learn which passengers prefer |
| Shadow | The new bus follows the real one carrying dummy passengers who copy the real trip |
| Ring-based | Staff first, then one depot, then a city, then everywhere |
| Feature flag | The new engine is installed but switched off until you flip a switch |

The questions that drive every choice: **How much downtime can we accept? How much extra capacity can we afford? How quickly must we undo a mistake? What does our data layer allow?**

## 5. What it is
**Deployment is not release.** *Deployment* puts the new version on infrastructure. *Release* exposes it to users. Blue-green, slots and feature flags are mainly tools to **separate the two**.

**The eight strategies at a glance.**

| Strategy | What happens | Downtime | Extra capacity | Rollback speed | Complexity |
|---|---|---|---|---|---|
| **Recreate** | Stop all old, start all new | **Yes** | None | Slow (redeploy) | Lowest |
| **Rolling** | Replace instances in small batches | None if health-gated | Small (a few surge instances) | Medium (roll back the same way) | Low |
| **Blue-green** | Two full environments, switch traffic at once | None | **Double** during the switch | **Very fast** (switch back) | Medium |
| **Canary** | Send a small percentage to the new version, grow if healthy | None | Small | Fast (route back to 0%) | Higher (needs metrics) |
| **A/B test** | Two versions to different user groups to compare business outcomes | None | Medium | Fast | Higher (experiment design) |
| **Shadow (mirror)** | Copy real traffic to the new version, discard its responses | None | Medium | Not needed (users never see it) | Higher |
| **Ring-based** | Release to rings of users in order | None | Small | Fast per ring | Medium (needs ring targeting) |
| **Feature flag (dark launch)** | New code is deployed but off, turned on per user or percentage | None | None | **Instant** (flip the flag) | Medium (flag hygiene) |

**Canary versus A/B.** Canary asks "*is it safe?*" (error rates, latency). A/B asks "*is it better?*" (conversions, engagement). They use similar plumbing but different success measures.

**Rolling update.** Pick the batch size and the health gate. With 10 instances and a batch of 2, up to 2 old instances are taken out, replaced, checked and returned before the next 2 start. The two versions **run side by side**, so they must be compatible with each other (same database schema, tolerant API contracts).

**Blue-green.** Blue is live. Green is the new version, fully deployed and tested but receiving no users. A router flips traffic from blue to green. Blue stays for fast rollback and is retired later.

**Canary.** Route 1%, then 5%, 25%, 50%, 100%, checking error rate, latency and business signals at each step. Automatic rollback when a threshold is crossed is the mark of a mature canary.

**Shadow.** Real requests are duplicated to the new version and the responses are thrown away, so users cannot be harmed. Perfect for testing performance and logic of a rewrite. **Danger:** the shadow must not send emails, charge cards or write to the real database.

**Ring-based.** Ring 0 is the team, Ring 1 is internal users, Ring 2 is early adopters, Ring 3 is everyone. Microsoft uses this idea for its own services and Azure DevOps, so deployments are staged by blast radius (verify specifics).

**Feature flags.** A flag is an `if` around new behaviour with the value held outside the code. Teams ship incomplete features "dark", then turn them on for a few users. The cost is **flag debt**: old flags must be deleted.

**Rollback versus roll-forward.**

| | Rollback | Roll-forward |
|---|---|---|
| Idea | Return to the previous version | Ship a fix as a new version |
| Best when | Bug is severe, previous version is still compatible with the data | The change is small, or data has already changed so going back is unsafe |
| Risk | The old code may not understand data written by the new one | A rushed fix can add a second bug |

Good teams make rollback **cheap** (blue-green, slots, flags) and still keep roll-forward as the plan for data changes.

## 6. How it works
**1. Recreate versus rolling.**

![Animated diagram: 6. How it works](../images/07-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph REC[Recreate: downtime window]
        R1[v1 x4 running] --> R2[Stop all: 0 running] --> R3[Start v2 x4]
    end
    subgraph ROL[Rolling: batch of 1, no downtime]
        L1[v1 v1 v1 v1] --> L2[v2 v1 v1 v1] --> L3[v2 v2 v1 v1] --> L4[v2 v2 v2 v2]
    end
```

</details>

**2. Blue-green.**

![Animated diagram: 6. How it works](../images/07-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Users] --> R{Router: load balancer, slot swap or DNS}
    R -->|100% before| B[Blue v1: live]
    R -.0% before, 100% after the switch.-> G[Green v2: deployed and tested]
    G --> T[Smoke tests and warm-up before the switch]
    B -.kept for rollback.-> RB[Switch back if metrics worsen]
```

</details>

**3. Canary with automatic gates.**

![Animated diagram: 6. How it works](../images/07-07-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Deploy v2 alongside v1] --> P1[Route 5% to v2]
    P1 --> C1{Error rate, latency and business metrics healthy for N minutes?}
    C1 -->|yes| P2[Route 25%] --> C2{Healthy?}
    C2 -->|yes| P3[Route 50%] --> C3{Healthy?}
    C3 -->|yes| P4[Route 100%, retire v1]
    C1 -->|no| RB[Route 0% to v2: automatic rollback]
    C2 -->|no| RB
    C3 -->|no| RB
```

</details>

**4. Shadow release.**

![Animated diagram: 6. How it works](../images/07-07-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User request] --> P[Proxy or gateway]
    P -->|real path| V1[v1 serves the user]
    P -.copy of the request.-> V2[v2 shadow: processes but response is discarded]
    V1 --> RESP[Response to user]
    V2 --> CMP[Compare results and performance offline]
```

</details>

**5. Ring-based rollout with flags.**

![Animated diagram: 6. How it works](../images/07-07-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D[Deploy everywhere, flag OFF] --> R0[Ring 0: engineering team]
    R0 -->|healthy| R1[Ring 1: internal staff]
    R1 -->|healthy| R2[Ring 2: 5% of customers]
    R2 -->|healthy| R3[Ring 3: all customers]
    R0 -->|problem| OFF[Flip flag OFF]
    R1 -->|problem| OFF
    R2 -->|problem| OFF
```

</details>

**6. Choosing a strategy.**

![Animated diagram: 6. How it works](../images/07-07-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q1{Can you accept downtime?} -->|yes, internal or off-hours| REC[Recreate]
    Q1 -->|no| Q2{Is the change risky or hard to undo?}
    Q2 -->|low risk| ROL[Rolling update]
    Q2 -->|high risk| Q3{Can you afford double capacity?}
    Q3 -->|yes, want instant switch back| BG[Blue-green]
    Q3 -->|no, want gradual exposure| CAN[Canary with metrics]
    ROL --> FF{Need to decouple release from deploy?}
    BG --> FF
    CAN --> FF
    FF -->|yes| FLAG[Add feature flags]
    FF -->|no| DONE[Done]
```

</details>

**7. How it maps to Azure services.**

![Animated diagram: 6. How it works](../images/07-07-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph APPSVC[App Service]
        S1[Slots: swap = blue-green]
        S2[Slot traffic percentage = canary]
    end
    subgraph ACA[Container Apps]
        A1[Revisions: single or multiple]
        A2[Traffic weights = canary or blue-green]
    end
    subgraph AKS[Kubernetes or AKS]
        K1[Deployment RollingUpdate]
        K2[Argo Rollouts or Flagger: canary and blue-green]
    end
    subgraph VM[VMs and scale sets]
        V1[Rolling upgrade policy]
        V2[Azure Pipelines rolling strategy]
    end
    subgraph EDGE[Edge]
        E1[Front Door or App Gateway weighted routing]
    end
    FEAT[Feature flags: App Configuration] --- APPSVC
    FEAT --- ACA
    FEAT --- AKS
```

</details>

## 7. Need and when to use it
**Choose with this table, then check the data layer.**

| Situation | Best fit | Why | Avoid |
|---|---|---|---|
| Internal tool, nightly batch, downtime tolerated | **Recreate** | Simplest, no version mix | Customer-facing systems |
| Stateless web or API, many instances, backward-compatible change | **Rolling** | Cheap, built in to most platforms | Breaking schema or API changes |
| Critical release, need instant rollback, can afford duplicate capacity | **Blue-green** (slots) | Switch back in seconds | Very large estates where doubling is too costly |
| High-traffic service with good metrics | **Canary** | Finds problems on 1% of users | No observability: you cannot judge the canary |
| Deciding between designs by business result | **A/B test** | Measures outcomes | Using it as a safety check only |
| Rewrite or re-platform, want production realism with no user risk | **Shadow** | Real traffic, no user impact | Side effects (payments, emails) in the shadow |
| Large user base with distinct audiences | **Ring-based** | Smallest blast radius first | No way to target users |
| Long-running feature, trunk-based development | **Feature flags** | Separates deploy from release | No flag cleanup process |

**Combine them.** A typical mature pipeline: **rolling or blue-green deployment** of the code, a **canary** for exposure, and **feature flags** for the risky behaviour.

**When the data layer decides.** If the change alters the database in a way the old version cannot read, blue-green and canary are only safe with **expand and contract** (section 10). Otherwise roll forward.

**When a mesh or gateway is needed.** Fine-grained percentages by header, cookie or user need an ingress, a gateway or a mesh ([API Gateway](../06%20Integration%20and%20Microservices/06-API-Gateway.md), [Service mesh](06-Service-Mesh.md)) or a platform feature such as App Service traffic routing or Container Apps revisions.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Blue-green | App Service deployment slots swap, Container Apps revisions with 100% weight switch, Front Door weighted origins | Elastic Beanstalk swap URLs, CodeDeploy blue/green, Route 53 weighted records | Cloud Run revisions, Traffic split, Managed instance groups | Argo Rollouts, Spinnaker, Octopus Deploy |
| Canary | App Service slot traffic %, Container Apps revision weights, Front Door weighted routing, AKS with Argo Rollouts or Flagger | CodeDeploy canary configs, Lambda alias weights, ALB weighted target groups | Cloud Run traffic splitting, Cloud Deploy canary, GKE with Flagger | Argo Rollouts, Flagger, Istio, Linkerd |
| Rolling | AKS Deployment RollingUpdate, VM scale set rolling upgrades, Azure Pipelines rolling strategy (VMs) | ECS rolling update, EC2 Auto Scaling instance refresh, CodeDeploy in place | GKE rolling update, managed instance group rolling update | Kubernetes, Nomad |
| Recreate | AKS strategy Recreate, App Service stop and deploy, VM stop and replace | ECS minimumHealthyPercent 0, CodeDeploy all at once | GKE Recreate, MIG replace | Any platform |
| Feature flags | Azure App Configuration feature management | AWS AppConfig feature flags | Firebase Remote Config, GCP via third party | LaunchDarkly, Unleash, OpenFeature, Flagsmith |
| A/B testing | Front Door or app-level with App Configuration filters and Application Insights | CloudWatch Evidently | Firebase A/B Testing | Optimizely, Statsig |
| Shadow traffic | Envoy or Istio mirroring on AKS, APIM policy or custom proxy (verify) | ALB or Envoy mirroring, API Gateway custom | Istio or Envoy mirroring on GKE | NGINX mirror, Envoy, GoReplay |
| Pipeline orchestration | Azure Pipelines and GitHub Actions environments with approvals | CodePipeline, CodeDeploy | Cloud Deploy, Cloud Build | Argo CD, Flux, Spinnaker, Octopus |

**Decision rule:** use the **platform's built-in mechanism first** (slots, revisions, Deployment RollingUpdate). Add a rollout controller (Argo Rollouts, Flagger) or a mesh only when you need metric-driven automation or fine-grained splitting. Add feature flags once teams want to release independently of deployment.

## 9. How to use it (hands-on, Azure first)
**Goal:** run each strategy once on Azure. **Placeholders** appear in angle brackets, no secrets appear. **Verify** commands against the current CLI.

**Exercise 1. Rolling update on Kubernetes (AKS).**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: shop-api }
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }   # never drop below 6 ready pods
  minReadySeconds: 10
  selector: { matchLabels: { app: shop-api } }
  template:
    metadata: { labels: { app: shop-api } }
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: <registry>/shop-api:2.0.0
          readinessProbe: { httpGet: { path: /healthz/ready, port: 8080 }, periodSeconds: 5 }
          lifecycle: { preStop: { exec: { command: ["sleep", "10"] } } }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: shop-api-pdb }
spec: { minAvailable: 5, selector: { matchLabels: { app: shop-api } } }
```
```bash
kubectl set image deployment/shop-api api=<registry>/shop-api:2.1.0
kubectl rollout status deployment/shop-api
kubectl rollout undo deployment/shop-api      # rollback to the previous ReplicaSet
```
Percentages for `maxSurge` and `maxUnavailable` are calculated from the replica count (surge rounds up, unavailable rounds down). **Without a readiness probe Kubernetes sends traffic to pods that are not ready**, which is the most common cause of errors during a rolling update. The PodDisruptionBudget protects against node drains and upgrades, it does not control the rolling update itself.

**Exercise 2. Blue-green and canary with App Service slots.** Slots need the Standard, Premium or Isolated tier, and a slot shares the plan's compute.

```bash
az webapp deployment slot create -g $RG -n <app> --slot staging
# deploy the new build to the staging slot, then test https://<app>-staging.azurewebsites.net
az webapp config appsettings set -g $RG -n <app> --slot staging --slot-settings ENVIRONMENT=staging   # sticks to the slot
az webapp traffic-routing set -g $RG -n <app> --distribution staging=10      # canary: 10% of production traffic
az webapp traffic-routing clear -g $RG -n <app>                              # stop the canary
az webapp deployment slot swap -g $RG -n <app> --slot staging --target-slot production   # blue-green switch
az webapp deployment slot swap -g $RG -n <app> --slot staging --target-slot production   # swap again = rollback
```
The swap warms up the source slot first (configure `applicationInitialization` for custom warm-up). After the swap the **previous production build sits in the staging slot**, so rollback is another swap. A user routed to a slot keeps seeing it through a cookie (`x-ms-routing-name`). Mark connection strings and environment-specific settings as **slot settings** so they do not travel with the swap. Use **swap with preview** when you want to validate the new settings under production configuration before the final switch.

**Exercise 3. Container Apps revisions (canary and blue-green).**

```bash
az containerapp revision set-mode -g $RG -n shop-api --mode multiple
az containerapp update -g $RG -n shop-api --image <registry>/shop-api:2.1.0 --revision-suffix v21
az containerapp ingress traffic set -g $RG -n shop-api --revision-weight shop-api--v20=90 shop-api--v21=10
# promote
az containerapp ingress traffic set -g $RG -n shop-api --revision-weight shop-api--v21=100
```
Use revision labels to give the new revision a stable test URL before sending real traffic (see [Azure Container Apps deep dive](04-Azure-Container-Apps-Deep-Dive.md)).

**Exercise 4. Canary with automatic rollback on Kubernetes (Argo Rollouts).** A `Rollout` replaces the Deployment and steps through weights with analysis (verify the current CRD fields).

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: shop-api }
spec:
  replicas: 6
  selector: { matchLabels: { app: shop-api } }
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - analysis: { templates: [{ templateName: error-rate }] }   # Prometheus query, fail = rollback
        - setWeight: 50
        - pause: { duration: 10m }
  template: { ... }   # same pod template as the Deployment
```
Flagger is the alternative controller. Precise traffic percentages need an ingress controller or mesh that supports weighted routing, otherwise the split follows pod counts.

**Exercise 5. Azure Pipelines deployment strategies.** The `deployment` job supports `runOnce`, `rolling` and `canary`. The **rolling strategy currently targets virtual machine resources** in an environment. For App Service or Kubernetes, use the platform mechanism and a `runOnce` job around it.

```yaml
- stage: Prod
  jobs:
    - deployment: DeployWeb
      environment: prod-web.web-vms         # environment with VM resources and approvals
      strategy:
        rolling:
          maxParallel: 20%                  # how many VMs at a time
          deploy:
            steps:
              - script: echo deploying build $(Build.BuildId)
          on:
            failure: { steps: [ { script: echo rollback } ] }
```
For canary use `canary: { increments: [10, 25] }` with the `routeTraffic` and `postRouteTraffic` hooks (verify syntax). Put approvals and checks on the **environment**, not in the script.

**Exercise 6. Feature flag with Azure App Configuration (.NET).**

```csharp
// Program.cs (verify package names and filters)
builder.Configuration.AddAzureAppConfiguration(o =>
    o.Connect(new Uri("<app-config-endpoint>"), new DefaultAzureCredential())   // managed identity, no secret
     .UseFeatureFlags());
builder.Services.AddFeatureManagement();

app.MapGet("/checkout", async (IFeatureManager fm) =>
    await fm.IsEnabledAsync("NewCheckout") ? Results.Ok("new") : Results.Ok("old"));
```
Use a **percentage** or **targeting** filter for gradual exposure and delete the flag after full rollout.

**Exercise 7. VM scale set rolling upgrade.** Set the upgrade policy to `Rolling` with a batch percentage, max unhealthy thresholds and a health probe, then update the image version. Azure upgrades in batches and pauses when the health probe fails (verify current parameters).

**AWS and GCP equivalents.** AWS: CodeDeploy blue/green and canary for ECS and Lambda aliases, Elastic Beanstalk swap, ALB weighted target groups. GCP: Cloud Run traffic splitting by revision, Cloud Deploy canary, GKE with Argo Rollouts or Flagger.

## 10. Architecture patterns and a reference scenario
**Reference scenario: an e-commerce checkout service with a database change.** Choose the strategy and sequence.

| Layer | Strategy | Reason |
|---|---|---|
| Frontend static assets | Blue-green or CDN versioned files | Immutable files, instant rollback |
| Checkout API (App Service, 3 instances) | **Slot swap** with 10% canary first | Quick warm-up and instant rollback |
| Background workers | **Rolling** | Stateless, tolerant |
| New recommendation algorithm | **Shadow** then **A/B test** | First safe on real data, then proven on revenue |
| New payment screen | **Feature flag** with **rings** | Staff, then 5%, then everyone |
| Database | **Expand and contract** | Allows both versions to run together |

**Expand and contract (parallel change) example: rename column `Phone` to `PhoneNumber`.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-07-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    E1[Step 1 Expand: add PhoneNumber, keep Phone] --> E2[Step 2: deploy code that writes both and reads PhoneNumber with fallback to Phone]
    E2 --> E3[Step 3: backfill old rows in batches]
    E3 --> E4[Step 4: deploy code that uses only PhoneNumber]
    E4 --> E5[Step 5 Contract: drop Phone after the rollback window]
```

</details>

At **every step** both the old and the new application version work, so rolling, canary and rollback are all safe. The destructive step comes last, after the rollback window has expired. Use the same idea for API contracts (add fields before removing old ones) and for message schemas ([Event-driven communication](../06%20Integration%20and%20Microservices/09-Event-Driven-Communication.md)).

**Pipeline gates, in order.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-07-9.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    B[Build and test] --> D1[Deploy to staging slot or revision]
    D1 --> SM[Smoke tests and warm-up]
    SM --> AP[Approval or automated check]
    AP --> CA[Canary 5 percent]
    CA --> OBS{Metrics healthy?}
    OBS -->|yes| FULL[Promote to 100 percent]
    OBS -->|no| RBK[Automatic rollback]
    FULL --> CL[Cleanup: retire old version, remove flag]
```

</details>

**What to measure during a canary.**

| Signal | Example gate |
|---|---|
| Errors | 5xx rate not higher than the baseline by an agreed margin |
| Latency | p95 and p99 within an agreed margin of the baseline |
| Saturation | CPU, memory and connection pools within limits |
| Business | Orders per minute, payment success rate not dropping |
| Logs and exceptions | No new exception types |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Health probes gate every rollout. Retries and idempotent operations so in-flight requests survive instance replacement. Rollback tested regularly, not only written. |
| Security | Approvals and checks on production environments. Separation of duties between author and approver. Deployments use managed identity or federated credentials, never long-lived secrets ([Secrets management](13-Secrets-Management.md)). |
| Cost Optimization | Blue-green doubles capacity during the switch. Slots share plan compute, so a staging slot takes resources from production. Scale the plan or remove idle slots. Check current pricing. |
| Operational Excellence | Everything as code. One pipeline template for all services. Every release is traceable to a commit, a build and an approver. Runbooks for rollback and roll-forward. |
| Performance Efficiency | Warm-up before a swap avoids cold-start spikes. Keep canaries on a representative slice. Avoid releasing at peak load. |

## 12. Security, governance and cost
- **Approvals and branch controls.** Production environments need checks. Nobody deploys their own change without a second person or an automated policy.
- **Secrets and identities.** Deployment credentials are short-lived (workload identity federation) and scoped to the target resource group.
- **Supply chain.** Deploy only signed or scanned images from a trusted registry ([Secure pipeline and tooling](09-Secure-Pipeline-and-Tooling.md)).
- **Shadow traffic carries real data.** A shadow environment is a production-grade data store. Give it the same protection and never let it send real emails, payments or webhooks.
- **Feature-flag security.** Restrict who can flip flags in production and audit every change. A flag can disable a security control.
- **Slots are live apps.** A staging slot has a public URL by default. Restrict it with access restrictions.
- **Cost.** Duplicate environments and long canaries cost money. Delete old slots, revisions and green environments after the rollback window. Do not assume prices: check current pricing.

## 13. Common pitfalls and anti-patterns
- **No readiness probe**, so traffic hits unready instances during a rolling update.
- **Incompatible versions running together** (schema, API, message formats) during rolling or canary releases.
- **Destructive database change in the same release** as the code, which makes rollback impossible.
- **Canary without metrics.** If nobody can tell good from bad, it is only a slow rolling update.
- **Slot settings not marked as sticky**, so production secrets or staging connection strings move in a swap.
- **Swap without warm-up**, causing slow first requests and a false failure signal.
- **Treating a staging slot as free.** It consumes plan capacity.
- **Session or cache state** tied to an instance, which breaks during a switch. Externalise state.
- **Shadow with side effects** such as charging cards or sending email.
- **Feature flag debt**, leaving dozens of old flags in the code.
- **Rollback plan never tested.** Practise it in a non-production environment.
- **Long-running requests or queue consumers** killed during instance replacement. Drain and use graceful shutdown.
- **Confusing deploy and release**, so every deployment is a launch event.

## 14. Solution Architect decision lens
**Trade-offs:** Speed of delivery versus blast radius. Capacity cost of blue-green versus the slower exposure of canary. Platform simplicity versus rollout-controller power. Flag flexibility versus flag debt. **Stakeholder questions:** What is the cost of one hour of failure? How quickly can we detect a bad release? Are the versions compatible with the same data? Who can approve and who can roll back? Which metric tells us the release is safe? **Checklist:** Health-gated rollout. Backward-compatible changes (expand and contract). Metrics and automatic rollback thresholds. Environment approvals. Warm-up. Cleanup of old slots, revisions and flags. Rollback tested.

## 15. Glossary
- **Deployment:** putting a new version on infrastructure.
- **Release:** making a version visible to users.
- **Rolling update:** replacing instances gradually in batches.
- **Blue-green:** two environments, switch traffic between them.
- **Canary:** exposing a small share of traffic to the new version first.
- **A/B test:** comparing two versions by a business outcome.
- **Shadow (mirror):** copying traffic to a new version and discarding its responses.
- **Ring-based rollout:** exposing the release to successively larger user groups.
- **Feature flag:** a runtime switch that controls whether a feature is active.
- **Dark launch:** deploying code that is switched off.
- **Deployment slot:** a live staging instance of an App Service app that can be swapped with production.
- **Revision:** an immutable version of a Container App.
- **Readiness probe:** a check that decides whether an instance may receive traffic.
- **maxSurge and maxUnavailable:** Kubernetes limits on extra and missing pods during a rolling update.
- **Rollback and roll-forward:** return to the old version or ship a fix.
- **Expand and contract:** a multi-step method for changing schemas so old and new versions both work.
- **Blast radius:** how much of the system or user base a failure affects.

## 16. Self-check questions and an exercise
1. What is the difference between deployment and release?
2. Why does a rolling update need a readiness probe?
3. When is blue-green a better fit than canary, and what does it cost?
4. What does an App Service slot swap do before it switches traffic?
5. Why is a canary without metrics not really a canary?
6. How do you rename a database column with zero downtime and a safe rollback?
7. Which strategy fits a full rewrite you want to test on real traffic without user risk?
8. When is roll-forward safer than rollback?

**Exercise.** A payments API on App Service (3 instances) must change its schema and add a new fraud check. (a) Choose the strategy for code, for the schema and for the fraud check, and justify each. (b) Draw the pipeline with gates. (c) List the metrics and thresholds for the canary. (d) Write the rollback and roll-forward plans. (e) State which settings must be slot settings.

**Answers.** 1) Deployment puts code on servers, release exposes it to users, and flags, slots and blue-green separate them. 2) Without it the platform sends traffic to instances that are still starting, which causes errors. 3) Blue-green when you need an instant switch back and can afford double capacity, and it costs the duplicate environment. Canary is better when you want gradual exposure and have metrics. 4) It deploys to the source slot, restarts and warms up all instances, and only then switches the routing rules. 5) Nobody can decide whether to continue or roll back, so it is only a slow rollout. 6) Expand and contract: add the new column, write both, backfill, switch reads, then drop the old column after the rollback window. 7) Shadow, with side effects disabled, followed by an A/B test if business results matter. 8) When data has already changed in a way the old version cannot read, or the fix is small and quick. Exercise sketch: (a) Code through a slot swap with a 10 percent canary, schema through expand and contract, the fraud check behind a feature flag with rings. (b) Build, deploy to staging slot, smoke test, approval, 10 percent traffic, metric gate, swap, cleanup. (c) 5xx rate, p95 latency, payment success rate, fraud-service error rate, each against the baseline. (d) Rollback is a swap back or traffic to 0 percent plus flag off, roll-forward is a hotfix through the same pipeline if the schema has already contracted. (e) Connection strings, environment names, feature-flag endpoints, anything that differs between staging and production.

## 17. Further reading
- Microsoft Learn, Set up staging environments in App Service: [learn.microsoft.com/azure/app-service/deploy-staging-slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots) (web-checked)
- Microsoft Learn, Deployment jobs (Azure Pipelines): [learn.microsoft.com/azure/devops/pipelines/process/deployment-jobs](https://learn.microsoft.com/azure/devops/pipelines/process/deployment-jobs) (web-checked)
- Microsoft Learn, jobs.deployment.strategy.rolling: [learn.microsoft.com/azure/devops/pipelines/yaml-schema/jobs-deployment-strategy-rolling](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/jobs-deployment-strategy-rolling) (web-checked)
- Kubernetes documentation, Update a Deployment without downtime: [kubernetes.io/docs/tasks/run-application/update-deployment-rolling](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling) (web-checked)
- Microsoft Learn, Container Apps revisions and traffic splitting: [learn.microsoft.com/azure/container-apps/revisions](https://learn.microsoft.com/azure/container-apps/revisions) (verify)
- Microsoft Learn, Azure App Configuration feature management: [learn.microsoft.com/azure/azure-app-configuration/feature-management-overview](https://learn.microsoft.com/azure/azure-app-configuration/feature-management-overview) (verify)
- Argo Rollouts documentation: [argo-rollouts.readthedocs.io](https://argo-rollouts.readthedocs.io) (verify)
- Flagger documentation: docs.flagger.app (verify)
- Martin Fowler, BlueGreenDeployment and ParallelChange articles: [martinfowler.com](https://martinfowler.com) (verify)

## 18. Gaps identified and filled
**Also covered:** Recreate as a strategy, A/B, shadow, ring-based and feature-flag releases, a comparison table, a selection flow chart, seven diagrams, worked examples for AKS, App Service, Container Apps, Argo Rollouts, Azure Pipelines, App Configuration and scale sets, the expand and contract database method, canary metrics and a rollback versus roll-forward guide. **Verified by web search:** Azure Pipelines strategies and the VM-only rolling limit, App Service slot behaviour and traffic routing, Kubernetes rolling update parameters. **Not verified:** exact CLI flags, Argo Rollouts and Flagger field names, App Configuration filter names, scale-set rolling upgrade parameters, and the ring-based practice at Microsoft. **Not covered here:** database-specific online schema tools, mobile app store staged rollouts, and GitOps workflows in depth.

---
**Previous:** [Service mesh](06-Service-Mesh.md) · **Next:** [Foundations: shift left/right, CIA, CVSS](08-DevSecOps-Foundations.md) · [Learning path](../LEARNING-PATH.md)
