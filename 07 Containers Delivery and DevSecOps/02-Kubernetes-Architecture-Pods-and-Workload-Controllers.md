# 02 Kubernetes architecture, pods and workload controllers

**Step 96 of 218** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Describe control plane and node components.
- Write a Pod, Deployment, StatefulSet, DaemonSet and Job.
- Choose the right controller.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md) and [Kubernetes and AKS essentials](01-Kubernetes-and-AKS-Essentials.md).

## 4. Why
This document covers fundamentals, architecture, pods, workload controllers, Deployment, StatefulSet with headless services. Operating guidance and Azure mapping.

## 5. What it is
**Plain language.** Kubernetes keeps your containers running in the shape you declared.
**Technical definition.** *Control plane*: API server, etcd (state store), scheduler, controller manager. *Node*: kubelet, container runtime, kube-proxy. *Pod*: smallest unit, one or more containers sharing network and storage. *Controllers* reconcile desired vs actual state.

## 6. How it works
![Animated diagram: 6. How it works](../images/07-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph CP[Control plane]
      API[API server] --- ETCD[(etcd)]
      SCH[Scheduler] --> API
      CM[Controller manager] --> API
    end
    API --> K1[Node 1: kubelet, runtime, pods]
    API --> K2[Node 2: kubelet, runtime, pods]
```

</details>
| Controller | Use | Identity/storage |
|---|---|---|
| Deployment | Stateless apps, rolling updates | Interchangeable pods |
| StatefulSet | Databases, ordered stable pods | Stable names, per-pod volumes, headless Service |
| DaemonSet | One pod per node (log agents) | Node-level |
| Job / CronJob | Run-to-completion / scheduled | Batch |
Pod lifecycle: Pending → Running → Succeeded/Failed; probes (readiness, liveness) govern traffic and restarts.

## 7. Need and when to use it
Deployment for most services; StatefulSet only if you must run stateful software yourself (prefer managed databases). **Avoid** bare Pods in production.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed Kubernetes | AKS | EKS | GKE | OpenShift, k3s |
| Serverless containers | Container Apps, ACI | Fargate, Amazon ECS Express Mode | Cloud Run | Knative |
| Persistent volumes | Azure Disk/Files CSI | EBS/EFS CSI | Persistent Disk/Filestore CSI | Rook/Ceph |

Prefer AKS when the workload needs Kubernetes APIs; otherwise Container Apps.

## 9. How to use it (hands-on, Azure first)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: <registry>.azurecr.io/web:1.0.0
          ports: [{ containerPort: 8080 }]
          resources: { requests: { cpu: 100m, memory: 128Mi }, limits: { memory: 256Mi } }
          readinessProbe: { httpGet: { path: /healthz, port: 8080 } }
```
`kubectl apply -f web.yaml`, `kubectl get pods`, `kubectl describe pod <name>`, `kubectl rollout status deployment/web`, `kubectl rollout undo deployment/web`.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dep[Deployment] --> RS[ReplicaSet] --> P1[Pod] & P2[Pod] & P3[Pod]
```

</details>
Rolling update replaces pods gradually (`maxSurge`, `maxUnavailable`); `Recreate` stops all first (downtime).

### Worked failure walkthroughs: how Kubernetes heals itself and where it cannot

**Scenario 1: a container process crashes.** The kubelet restarts the container in the same pod (exponential backoff if it keeps crashing). If the **liveness probe** fails (the app is running but stuck), the kubelet also restarts it. If the **readiness probe** fails, the pod is removed from the Service endpoints so it receives no traffic but is not restarted.

**Scenario 2: a node dies.**
1. The node stops reporting; after a grace period the control plane marks it `NotReady`.
2. Pods on that node are evicted. A **Deployment** or ReplicaSet notices fewer replicas than desired and creates new pods on healthy nodes.
3. Users may see errors for requests sent to the dead pods until endpoints update, so apps need retries and at least 2–3 replicas.
4. A **StatefulSet** pod (for example a database) with a disk waits until its volume can attach elsewhere: zone-aware storage and replication matter.

**Scenario 3: you deploy a broken version.** A Deployment rolls out gradually. If new pods never become Ready, the rollout stalls and old pods keep serving (with a sensible `maxUnavailable`). Run `kubectl rollout undo` to go back. Without readiness probes Kubernetes would send traffic to broken pods, so probes are essential.

**Scenario 4: resource pressure.** A pod using more memory than its limit is killed (`OOMKilled`). A node running out of memory evicts pods, lowest priority and those exceeding requests first. Set realistic **requests and limits**; requests drive scheduling, limits cap usage.

![Animated diagram: Animated diagram: node failure recovery](../images/07-02-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant N as Node A
    participant C as Control plane
    participant D as Deployment controller
    participant M as Node B
    N--xC: node stops reporting
    C->>C: mark NotReady after grace period
    C->>D: pods on Node A are lost
    D->>C: create replacement pods
    C->>M: schedule new pods on Node B
    M-->>C: pods Ready, added to Service
```

</details>

| Failure | Kubernetes response | What you must provide |
|---|---|---|
| Container crash | Restart with backoff | Logs, correct exit behaviour |
| Stuck app | Liveness probe restart | Meaningful liveness endpoint |
| Not ready | Removed from Service | Readiness probe |
| Node loss | Reschedule via controllers | Several replicas, anti-affinity across nodes and zones |
| Bad release | Rollout stalls | Readiness probes, rollback command |
| Voluntary disruption (upgrade) | Respects PodDisruptionBudget | Define the budget |
| Whole cluster or region loss | None | Multi-region design, backups, IaC to rebuild |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Replicas across zones, probes, pod disruption budgets. |
| Security | Non-root, read-only file system, network policies. |
| Cost Optimization | Requests/limits for bin-packing. |
| Operational Excellence | GitOps, rollouts, rollbacks. |
| Performance Efficiency | Right-size and autoscale. |

## 12. Security, governance and cost
RBAC, Pod Security Standards, image scanning, secrets from Key Vault CSI, no `latest` tags.

## 13. Common pitfalls and anti-patterns
- No resource requests.
- Running databases in StatefulSets without backup plan.
- Missing readiness probes.
- Bare Pods.

## 14. Solution Architect decision lens
**Trade-offs:** control vs operations. **Stakeholder questions:** Who owns upgrades? Stateful needs? **Checklist:** [ ] controller choice [ ] probes [ ] limits [ ] PDB [ ] backup for stateful.

## 15. Glossary
- **Pod:** the smallest unit in Kubernetes: one or more containers that run together.
- **Node:** one machine in a cluster.
- **Control plane:** the part that decides and configures, not the part that carries traffic.
- **etcd:** the database in which Kubernetes keeps its state.
- **kubelet:** the program on each node that starts and checks containers.
- **ReplicaSet:** keeps the right number of copies of a pod.
- **Deployment:** the setting that keeps a number of identical pods running.
- **StatefulSet:** for pods that need a fixed name and their own storage.
- **DaemonSet:** runs one pod on every node.
- **Job:** runs until its work is finished.
- **Probe:** a regular check of whether an instance works.

## 16. Self-check questions and an exercise
1. Deployment vs StatefulSet?
2. What does the scheduler do?
3. Readiness vs liveness probe?

**Exercise.** Write a Job that runs a database migration once.

**Answers.** 1) Interchangeable vs stable identity and storage. 2) Assigns pods to nodes. 3) Readiness gates traffic; liveness restarts a stuck container. Exercise: `kind: Job`, `restartPolicy: OnFailure`, `backoffLimit: 3`.

## 17. Further reading
- [kubernetes.io/docs/concepts](https://kubernetes.io/docs/concepts)
- Microsoft Learn: [AKS documentation](https://learn.microsoft.com/azure/aks/) (verify)

## 18. Gaps identified and filled
**Also covered:** probes, security, managed alternatives.

---
**Previous:** [Kubernetes and AKS essentials](01-Kubernetes-and-AKS-Essentials.md) · **Next:** [Kubernetes services, ingress, configuration and scaling](03-Kubernetes-Services-Ingress-Configuration-and-Scaling.md) · [Learning path](../LEARNING-PATH.md)
