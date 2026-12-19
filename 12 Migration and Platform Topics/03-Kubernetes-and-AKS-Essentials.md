# 03 Kubernetes and AKS essentials

> Information reflects December 2026. **[Added]** topic. Supports [Microservices 07](../08%20Microservices/07-Service-Mesh.md). Kubernetes versions and AKS features change often (verify).

## 1. Title and learning goals
- Explain Kubernetes core objects.
- Deploy an app to AKS securely.
- Decide when AKS is the right choice.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud 05 Compute choices](../01%20Cloud%20Architecture%20Foundations/05-Compute-Choices.md); [Cloud 03 Networking](../01%20Cloud%20Architecture%20Foundations/03-Azure-Networking-Fundamentals.md).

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

![Animated diagram: 6. How it works](../images/12-03-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Git[Git: manifests] --> Flux --> AKS[(AKS cluster)]
    Users --> AppGW[App Gateway for Containers / ingress] --> AKS
    AKS -->|workload identity| KV[Key Vault]
    AKS --> Mon[Container insights / Prometheus]
```

</details>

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
Pod; node; deployment; service; ingress; namespace; HPA; KEDA; GitOps; workload identity; PDB.

## 16. Self-check questions and an exercise
1. What does a Deployment do?
2. Why requests and limits?
3. How avoid secrets in YAML?
**Exercise.** Write a Deployment with probes and limits.
**Answers.** 1) Maintains desired replicas and rolling updates. 2) Scheduling and protection from noisy neighbours. 3) Key Vault CSI driver / workload identity. Exercise: include `resources`, `readinessProbe`, `livenessProbe`, non-root `securityContext`.

## 17. Further reading
- kubernetes.io documentation; Microsoft Learn: AKS baseline architecture (verify).

## 18. Gaps identified and filled
**[Added]** Whole document.
