# 01 Kubernetes and AKS essentials

**Step 95 of 218** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 4 h


> Information reflects December 2026. Supports [Service mesh](06-Service-Mesh.md). Kubernetes versions and AKS features change often (verify).

## 1. Title and learning goals
- Explain Kubernetes core objects.
- Deploy an app to AKS securely.
- Decide when AKS is the right choice.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Compute choices](../02%20Core%20Azure/04-Compute-Choices.md); [Networking](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md).

## 4. Why
Kubernetes is the common container platform; architects must know its capabilities and operating costs.

## 5. What it is
**Plain language.** A system that runs containers across machines, restarts them if they fail and routes traffic to them.
**Technical definition.** *Cluster* = control plane + nodes. Objects: *Pod*, *Deployment*, *Service*, *Ingress/Gateway*, *ConfigMap*, *Secret*, *HPA* (autoscaler), *Namespace*, *NetworkPolicy*. AKS manages the control plane.

## 6. How it works
1. You declare desired state (YAML).
2. The API server stores it; controllers reconcile reality to it.
3. The scheduler places pods on nodes; kubelet runs them.
4. Services give stable names; ingress routes external traffic.
5. Autoscalers add pods (HPA/KEDA) and nodes (cluster autoscaler).

![Animated diagram: 6. How it works](../images/07-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Dev[kubectl / GitOps] --> API[API server] --> Ctl[Controllers] --> Sch[Scheduler] --> Node1[Node: pods] & Node2[Node: pods]
    Ing[Ingress] --> Svc[Service] --> Node1 & Node2
```

</details>

## 7. Need and when to use it
Use for many services, custom operators, portability, multi-team platforms. **Not** for one or two small apps (see Container Apps).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed Kubernetes | AKS | EKS | GKE (including Autopilot) | OpenShift, Rancher |
| Simpler containers | Container Apps | Fargate | Cloud Run | Knative |
| GitOps | Flux (AKS extension) | Flux/Argo | Config Sync | Argo CD |
| Registry | ACR | ECR | Artifact Registry | Harbor |

## 9. How to use it (hands-on, Azure first)
```bash
az aks create -g rg-aks -n aks-demo --node-count 2 --enable-managed-identity \
  --enable-oidc-issuer --enable-workload-identity --network-plugin azure --generate-ssh-keys
az aks get-credentials -g rg-aks -n aks-demo
kubectl create namespace shop
kubectl apply -f deployment.yaml
```
Deployment sketch: set resource requests/limits, readiness and liveness probes, `securityContext` (non-root, read-only file system), image by digest. Use workload identity for Azure access, NetworkPolicy to limit pod traffic, and Key Vault CSI driver for secrets. Flag names change (verify).
- AWS: `eksctl create cluster`. GCP: `gcloud container clusters create-auto`.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Git[Git: manifests] --> Flux --> AKS[(AKS cluster)]
    Users --> AppGW[App Gateway for Containers / ingress] --> AKS
    AKS -->|workload identity| KV[Key Vault]
    AKS --> Mon[Container insights / Prometheus]
```

</details>

### Worked failure walkthroughs: things that break in AKS

**Scenario 1: a pod is stuck in `CrashLoopBackOff`.**
1. `kubectl get pods`: status `CrashLoopBackOff`, restarts climbing.
2. `kubectl logs <pod> --previous` shows the last crashed run: `Cannot connect to database: connection refused`.
3. `kubectl describe pod <pod>` shows the environment variable for the connection string comes from a secret that has the wrong key.
4. Fix the secret or deployment, apply, watch `kubectl rollout status`.
- Other common causes: out-of-memory kill (`OOMKilled` in `describe`: raise the memory limit or fix the leak), failing liveness probe (probe too strict or app slow to start: add a startup probe), missing config.

**Scenario 2: a pod stays `Pending`.** `kubectl describe pod` events say `Insufficient cpu` or `0/3 nodes are available`. Causes: requests larger than any node has free, node selectors or taints that no node matches, or no capacity. Fix: lower requests to realistic values, add nodes (cluster autoscaler), or correct the scheduling rules.

**Scenario 3: `ImagePullBackOff`.** Wrong image tag, or the cluster cannot pull from Azure Container Registry. Check the image name; check that the cluster's kubelet identity has the AcrPull role on the registry.

**Scenario 4: a bad rollout.** A new image passes the readiness probe incorrectly and users see errors. `kubectl rollout undo deployment/<name>` restores the previous ReplicaSet. Prevent with correct readiness probes, `maxUnavailable: 0` for critical services, and a canary step.

**Scenario 5: a node fails or is upgraded.** Kubernetes reschedules pods to other nodes. To avoid downtime run at least 2–3 replicas spread over nodes and zones, and set a **PodDisruptionBudget** so voluntary drains (upgrades) never remove too many at once.

![Animated diagram: Animated diagram: triage of a failing pod](../images/07-01-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A["Pod not healthy"] --> B{"Status"}
    B -->|"Pending"| C["describe: resources, taints, quotas"]
    B -->|"ImagePullBackOff"| D["check image name and registry permission"]
    B -->|"CrashLoopBackOff"| E["logs previous: config, dependency, OOM"]
    B -->|"Running but not Ready"| F["probe settings, app startup"]
    C --> G["Fix and re-apply"]
    D --> G
    E --> G
    F --> G
```

</details>

| Command | Use |
|---|---|
| `kubectl get pods -o wide` | Where pods run and their state |
| `kubectl describe pod X` | Events: scheduling, pulls, probe failures |
| `kubectl logs X --previous` | Output of the last crashed container |
| `kubectl rollout undo deployment/X` | Roll back a bad release |
| `kubectl top pod` | Current CPU and memory (needs metrics) |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multiple zones, replicas, pod disruption budgets. |
| Security | Private cluster, Entra RBAC, policies, image scanning. |
| Cost | Node sizing, autoscaling, spot node pools (check pricing). |
| Operations | Upgrades, GitOps, monitoring: significant effort. |
| Performance | Requests/limits tuned; node pool sizing. |

## 12. Security, governance and cost
Pod Security Standards, Azure Policy for Kubernetes, restrict egress, scan images, patch node images, limit cluster-admin.

## 13. Common pitfalls and anti-patterns
- No resource requests/limits.
- Secrets in plain manifests.
- One cluster for everything with no isolation.
- Skipping upgrades.
- Using latest tags.

## 14. Solution Architect decision lens
**Trade-offs:** power vs operational load. **Ask:** Platform team capacity? Compliance? Need portability? **Checklist:** [ ] justified over simpler options [ ] identity [ ] network policy [ ] upgrade plan [ ] GitOps [ ] observability.

## 15. Glossary
- **Pod:** the smallest unit in Kubernetes: one or more containers that run together.
- **Node:** one machine in a cluster.
- **Deployment:** the setting that keeps a number of identical pods running.
- **Service:** a fixed name and address in front of changing pods.
- **Ingress:** the way traffic enters a cluster.
- **Namespace:** a named area that separates resources in a cluster.
- **HPA:** Horizontal Pod Autoscaler: changes the number of pods.
- **KEDA:** a tool that scales containers by events, such as the length of a queue.
- **GitOps:** Git holds the wanted state, and a tool makes the cluster match it.
- **Workload identity:** an identity for a program, with no stored secret.
- **PDB:** a rule for how many pods must stay up during maintenance.

## 16. Self-check questions and an exercise
1. What does a Deployment do?
2. Why requests and limits?
3. How avoid secrets in YAML?
**Exercise.** Write a Deployment with probes and limits.
**Answers.** 1) Maintains desired replicas and rolling updates. 2) Scheduling and protection from noisy neighbours. 3) Key Vault CSI driver / workload identity. Exercise: include `resources`, `readinessProbe`, `livenessProbe`, non-root `securityContext`.

## 17. Further reading
- Next: [AKS in production](05-AKS-in-Production.md)
- [kubernetes.io](https://kubernetes.io) documentation; Microsoft Learn: AKS baseline architecture (verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Multi-region architecture: active-passive, active-active and failover](../06%20Integration%20and%20Microservices/16-Multi-Region-Architecture.md) · **Next:** [Kubernetes architecture, pods and workload controllers](02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md) · [Learning path](../LEARNING-PATH.md)
