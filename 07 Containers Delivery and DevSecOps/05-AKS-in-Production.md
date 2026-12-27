# 05 AKS in production: networking, identity, upgrades, scaling, cost and troubleshooting

**Step 99 of 219** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 5 h


> Information reflects December 2026. Azure first. **Web-checked (Dec 2026):** Azure CNI Overlay guidance, kubenet retirement, AKS Automatic, node auto-provisioning and the NGINX ingress retirement. Commands are examples and were not run against a live subscription: check flags with `az aks create --help`. No prices or limits are stated.

## 1. Title and learning goals
- Design an Azure Kubernetes Service (AKS) cluster that survives node, zone and upgrade events.
- Give pods access to Azure without stored passwords.
- Plan IP addresses, scaling, upgrades and cost, and find the cause of common failures.

## 2. Level path
- **Novice:** sections 4 to 6 and 15. **Practitioner:** 7 to 10, 13 and 16. **Architect:** 6, 10 to 14.

## 3. Prerequisites
[Kubernetes architecture](02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md), [services, ingress and scaling](03-Kubernetes-Services-Ingress-Configuration-and-Scaling.md) and [AKS essentials](01-Kubernetes-and-AKS-Essentials.md).

## 4. Why
Creating a cluster takes minutes. Running one for years is the real work: versions expire, certificates and secrets rotate, nodes need patches, address space runs out and one team's workload can starve another's. These are architecture decisions, and several are hard to change later.

## 5. What it is
**Plain language.** Azure runs the brain of the cluster (the control plane). You remain responsible for your nodes, your workloads and the choices that connect them.

| Mode | Azure looks after | You look after | Choose when |
|---|---|---|---|
| **AKS Automatic** | Also node provisioning, many security defaults, upgrades and scaling set-up | Workloads and policies | You want Kubernetes with less platform work |
| **AKS Standard** | The control plane | Node pools, add-ons, upgrade settings | You need detailed control |
| **Container Apps** | The whole cluster | Your containers | You do not need the Kubernetes API |

**Decisions that are hard to reverse:** region and zones, virtual network and address ranges, network model, private or public API server, and one cluster or several.

## 6. How it works
### 6.1 Request path
![Animated diagram: How a request reaches a pod in a production AKS cluster](../images/07-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> G[Gateway: TLS, WAF] --> S[Service] --> P[Pods across zones]
    P -->|workload identity| E[Entra ID]
    P --> K[(Key Vault, SQL: private endpoints)]
    S --> M[Monitoring]
```
</details>

### 6.2 Networking
| Model | Where pod addresses come from | Status and use |
|---|---|---|
| **Azure CNI Overlay** | A private range separate from the virtual network | Recommended for most clusters: saves network addresses |
| **Azure CNI Pod Subnet** | A dedicated subnet in the virtual network | When systems outside must reach pods directly |
| **Azure CNI Node Subnet** | The same subnet as the nodes | Older model: uses many addresses |
| **kubenet** | Address translation on each node | Retires on 31 March 2028: move to Overlay |

**Address planning example (Overlay).** Each node takes a /24 block (256 addresses) from the pod range. A /16 pod range contains 256 such blocks, so it supports up to 256 nodes. Nodes themselves take addresses from the subnet, including the extra nodes added during upgrades. The pod range must not overlap with networks the cluster needs to reach.

**Ingress.** The community NGINX ingress project was retired in March 2026, and Microsoft's patches for the managed NGINX add-on ended in November 2026. Use the Kubernetes **Gateway API** through the AKS application routing add-on or Application Gateway for Containers.

**Network policy.** By default every pod can talk to every other pod. Start with "deny all", then allow named paths.

**Outbound traffic.** Send it through a NAT gateway, or Azure Firewall when you must control and log destinations.

### 6.3 Identity
Three identities are often confused:

| Identity | Used by | Example |
|---|---|---|
| Cluster identity | The AKS control plane | Create a load balancer |
| Kubelet identity | Nodes | Pull images from the container registry |
| **Workload identity** | Your pod | Read a secret or query a database |

With workload identity, Kubernetes issues the pod a short-lived token. Entra ID trusts that issuer and exchanges the token for an Azure token. Nothing is stored.

### 6.4 Upgrades
![Animated diagram: Upgrading AKS without downtime](../images/07-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Old node] --> B[Add surge node] --> C{Disruption budget allows it?}
    C -->|yes| D[Move pods] --> E[Check errors] --> F[Next node]
    C -->|no| W[Upgrade waits]
```
</details>

There are two streams: **Kubernetes versions** (features and API removals) and **node images** (operating system patches, more frequent). Automate node images, and plan version upgrades. Before a version upgrade, check for removed APIs and test in a non-production cluster.

### 6.5 Scaling
![Animated diagram: Two kinds of scaling work together](../images/07-05-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Load or queue rises] --> K[HPA or KEDA adds pods] --> P[Pods pending] --> N[Node added] --> R[Pods running]
```
</details>

| Tool | Adds | Reacts to |
|---|---|---|
| Horizontal Pod Autoscaler (HPA) | Pods | CPU, memory, custom metrics |
| KEDA | Pods, including from zero | Queue length, events, schedules |
| Cluster autoscaler | Nodes in pools you defined | Pods that cannot be placed |
| Node auto-provisioning | Nodes of a size it chooses | Pods that cannot be placed |

Use either the cluster autoscaler or node auto-provisioning, not both.

## 7. Need and when to use it
**Choose AKS** when you have many services, need Kubernetes operators or portability, and have people to run a platform. **Do not choose it** for a few web apps: App Service or Container Apps cost less effort. A useful test: name the two people who will handle the next upgrade.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed Kubernetes | AKS Standard | EKS | GKE Standard | OpenShift, Rancher |
| More automated mode | AKS Automatic | EKS Auto Mode | GKE Autopilot | n/a |
| Node provisioning | Node auto-provisioning (based on Karpenter) | Karpenter | GKE node auto-provisioning | Karpenter |
| Pod identity | Entra Workload ID | EKS Pod Identity, IAM roles for service accounts | Workload Identity Federation | SPIFFE/SPIRE |
| Gateway | App routing (Gateway API), Application Gateway for Containers | AWS Load Balancer Controller | GKE Gateway | Envoy Gateway, Istio |

## 9. How to use it (hands-on, Azure first)
**1. Create a cluster with safe settings.**
```bash
az aks create -g rg-shop -n aks-shop \
  --tier standard --zones 1 2 3 --node-count 3 \
  --network-plugin azure --network-plugin-mode overlay --network-dataplane cilium \
  --enable-oidc-issuer --enable-workload-identity \
  --enable-aad --enable-azure-rbac --disable-local-accounts \
  --auto-upgrade-channel patch --node-os-upgrade-channel NodeImage \
  --generate-ssh-keys
```

**2. Let one service read Key Vault without a password.**
```bash
ISSUER=$(az aks show -g rg-shop -n aks-shop --query oidcIssuerProfile.issuerUrl -o tsv)
az identity create -g rg-shop -n id-orders
az identity federated-credential create -g rg-shop --identity-name id-orders \
  --name orders-aks --issuer "$ISSUER" \
  --subject system:serviceaccount:shop:orders --audience api://AzureADTokenExchange
```
Then give `id-orders` the *Key Vault Secrets User* role on that vault only.

**3. Deploy with the settings production needs.**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders
  namespace: shop
  annotations:
    azure.workload.identity/client-id: <client-id-of-id-orders>
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
  namespace: shop
spec:
  replicas: 3
  strategy:
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }
  selector:
    matchLabels: { app: orders }
  template:
    metadata:
      labels:
        app: orders
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: orders
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app: orders }
      containers:
        - name: orders
          image: <registry>.azurecr.io/orders@sha256:<digest>
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits: { memory: 512Mi }
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders
  namespace: shop
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: orders }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: shop
spec:
  podSelector: {}
  policyTypes: [Ingress]
```
**Why these values?** Three replicas with `minAvailable: 2` let one pod move at a time. The readiness check should fail when the pod cannot serve; the liveness check should fail only when a restart would help, so it must not test the database.

## 10. Architecture patterns and a reference scenario
- **Separate node pools:** a small system pool for cluster components, user pools for applications, and a spot pool only for work that can be interrupted.
- **GitOps:** Flux or Argo CD applies what is in Git, so a cluster can be rebuilt.
- **Two clusters instead of one risky upgrade (blue-green):** build the new cluster, move traffic, then delete the old one. It costs more for a short time.
- **Isolation:** namespaces with quotas for friendly teams; separate clusters for hostile tenants or different compliance needs.

**Reference scenario.** An online shop runs 12 services. One AKS cluster spans three zones. Orders and payments have three replicas and disruption budgets. Workers scale on Service Bus queue length with KEDA. State lives in Azure SQL and Azure Managed Redis, not in the cluster, so a rebuild loses no data.

### Failure walkthroughs
| Symptom | First look | Likely cause | Fix |
|---|---|---|---|
| Upgrade does not progress | `kubectl get pdb -A` shows 0 allowed disruptions | One replica with `minAvailable: 1` | Run more replicas or relax the budget |
| Pods `Pending` during a sale | `kubectl describe pod` | Requests too large, quota or zone capacity reached | Correct the requests, raise quota early, allow more VM sizes |
| 403 from Key Vault | Pod log, then the federated credential | Wrong `subject` or missing role | Match namespace and service account exactly |
| Random timeouts to outside APIs | Outbound connection metrics | Source ports used up (SNAT) | Reuse connections, add a NAT gateway |
| Pods restart with `OOMKilled` | `kubectl describe pod` | Memory limit too low, or a leak | Measure, then change the limit or fix the leak |
| Name lookups fail under load | CoreDNS metrics | DNS overloaded | Reduce lookups, scale DNS, consider node-local DNS |

## 11. Well-Architected view
- **Reliability:** three zones, spread rules, budgets, state outside the cluster, and a tested rebuild.
- **Security:** private data endpoints, workload identity, no local accounts, default-deny network policy, trusted images only.
- **Cost:** right-size requests first, because nodes are bought to satisfy requests, not actual use.
- **Operations:** planned maintenance windows, GitOps and dashboards per team.
- **Performance:** scale on the signal closest to user pain, such as queue age.

## 12. Security, governance and cost
Apply Azure Policy for Kubernetes and Pod Security Standards, scan images before and after deployment, and send audit logs to a workspace. Main cost drivers are nodes, log volume, outbound traffic and load balancers (check current pricing). Turn off or shrink development clusters outside working hours.

## 13. Common pitfalls and anti-patterns
- One replica for an "important" service.
- Liveness checks that call the database: one slow database restarts every pod.
- CPU limits copied from a blog. They can throttle a healthy app; measure first.
- Pod ranges that overlap the office network.
- Skipping upgrades until the version is out of support.
- Collecting every container log at full detail.

## 14. Solution Architect decision lens
Ask: who upgrades it, and when? What happens if one zone fails at peak? Which teams share the cluster, and can one hurt another? Can we rebuild it from Git in a day? Would Container Apps meet the need?

**Checklist:** [ ] zones [ ] address plan [ ] workload identity [ ] Gateway API [ ] budgets and spread rules [ ] upgrade calendar [ ] requests measured [ ] restore tested.

## 15. Glossary
- **Control plane:** the part that decides and configures, not the part that carries traffic.
- **Node pool:** a group of machines of the same kind in a cluster.
- **CNI (Container Network Interface):** the plug-in that gives pods their network.
- **Overlay network:** pods use their own address range, apart from the real network.
- **Workload identity:** an identity for a program, with no stored secret.
- **Federated credential:** the setting that says which outside identity is trusted.
- **PodDisruptionBudget:** a rule for how many pods must stay up during maintenance.
- **Surge node:** an extra node used during an upgrade.
- **Topology spread:** spreading pods over zones and nodes.
- **HPA:** Horizontal Pod Autoscaler: changes the number of pods.
- **KEDA:** a tool that scales containers by events, such as the length of a queue.
- **SNAT (source network address translation):** many machines share one outgoing address and its limited ports.
- **GitOps:** Git holds the wanted state, and a tool makes the cluster match it.

## 16. Self-check questions and an exercise
1. Which identity should an application use to read Key Vault?
2. Why can a disruption budget block an upgrade?
3. How many nodes can a /16 overlay pod range support when each node takes a /24?
4. Why should liveness not check the database?
5. What drives node cost: usage or requests?

**Exercise.** A cluster has one node pool in one zone, single replicas, and kubenet. Write a safe order of improvements.

**Answers.** 1) Workload identity. 2) If it allows no pod to leave, the node cannot be drained. 3) 256. 4) A database problem would restart healthy pods and make things worse. 5) Requests, because they decide how many nodes are needed. Exercise: add replicas, probes and budgets; move state out; build a new three-zone cluster with Overlay and deploy from Git; move traffic gradually; remove the old cluster.

## 17. Further reading
- [AKS baseline architecture](https://learn.microsoft.com/azure/architecture/reference-architectures/containers/aks/baseline-aks)
- [AKS network best practices](https://learn.microsoft.com/azure/aks/operator-best-practices-network)
- [What is AKS Automatic?](https://learn.microsoft.com/azure/aks/intro-aks-automatic)
- [Migrate from NGINX to the Gateway API](https://learn.microsoft.com/azure/aks/app-routing-nginx-to-gateway-api-migration)

## 18. Gaps identified and filled
This document was written to fill a gap in the roadmap.

---
**Previous:** [Azure Container Apps deep dive](04-Azure-Container-Apps-Deep-Dive.md) · **Next:** [Service mesh](06-Service-Mesh.md) · [Learning path](../LEARNING-PATH.md)
