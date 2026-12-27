# 03 Kubernetes services, ingress, configuration and scaling

**Step 93 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Expose workloads with Service types and Ingress.
- Manage ConfigMaps and Secrets.
- Scale with HPA, VPA and cluster autoscaler.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Architecture and controllers](02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md).

## 4. Why
This document covers Services (ClusterIP, NodePort, LoadBalancer), Ingress with TLS, ConfigMap vs Secret, scaling and configuration commands. Note: Kubernetes Secrets are only base64-encoded unless encryption at rest and external secret stores are used.

## 5. What it is
**Plain language.** Stable addresses for changing pods, a front door for web traffic, settings kept outside images, and automatic capacity changes.
**Technical definition.** *Service* selects pods by label and load-balances; *Ingress*/Gateway routes HTTP(S) by host/path via a controller; *ConfigMap*/*Secret* inject configuration; *HPA* scales pods on metrics, *VPA* adjusts requests, *Cluster Autoscaler* adds nodes.

**Analogy.** A restaurant with changing cooks. Guests do not call a cook by name. They speak to the counter (*Service*), which passes the order to whoever is working. The entrance with its sign is the *Ingress*. The day's menu on the wall is the *ConfigMap*. More guests, more cooks: that is the *HPA*.

## 6. How it works
![Animated diagram: 6. How it works](../images/07-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    User --> LB[Cloud load balancer] --> Ing[Ingress controller] -->|host/path| Svc[Service ClusterIP] --> P1[Pod] & P2[Pod]
    CM[ConfigMap / Secret] -.env or volume.-> P1
    HPA[HPA] -.scales.-> P1
```

</details>
| Service type | Reach |
|---|---|
| ClusterIP | Inside cluster only |
| NodePort | Node IP + port |
| LoadBalancer | Cloud load balancer, external IP |
| Headless (`clusterIP: None`) | DNS records per pod (StatefulSets) |

### Walk through it: from the internet to a pod
Asha opens `https://app.example.com/`.

1. **DNS** gives her the address of the cluster's load balancer.
2. The **Ingress** or gateway controller ends the encryption, reads the host name and the path, and finds the rule: this goes to the service `web`.
3. The **Service** `web` knows which pods are ready, and one of them receives the request.
4. The **pod** reads its settings from a **ConfigMap** and its secrets from Key Vault.
5. It is the first day of a sale. The processor use goes over 70 percent, and the **HPA** asks for more pods.
6. There is no room on the nodes, so the new pods wait as *Pending*. The **cluster autoscaler** adds a node, which takes a few minutes.

Step 6 explains why pods alone are not enough for a sudden peak. For a planned sale, raise the minimum number **before** it starts.

**Ingress or Gateway API?** Both do the same job. The Gateway API is the newer one, with separate roles for the platform team and the application teams. The popular community controller *ingress-nginx* was retired in March 2026, so choose a supported controller for new work.

## 7. Need and when to use it
ClusterIP + Ingress for web apps; LoadBalancer for non-HTTP services. HPA for variable load; KEDA for event-driven scaling.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Ingress | Application Gateway for Containers, application routing (Gateway API) | AWS Load Balancer Controller (ALB) | GKE Gateway/Ingress | NGINX, Traefik, Envoy |
| Secrets | Key Vault CSI driver, workload identity | Secrets Manager CSI | Secret Manager CSI | External Secrets, Vault |
| Autoscaling | HPA, KEDA add-on, cluster autoscaler, node auto-provisioning (verify) | HPA, Karpenter, CA | HPA, GKE Autopilot | KEDA |

> **AKS ingress, December 2026.** The community ingress-nginx project was retired in March 2026, and Azure support for the managed NGINX in the AKS application routing add-on ended in November 2026. For new designs use the Kubernetes Gateway API, through the [application routing Gateway API implementation](https://learn.microsoft.com/azure/aks/app-routing-gateway-api) or Application Gateway for Containers, and plan a migration for clusters still on NGINX. The `Ingress` YAML below still shows the Kubernetes API shape, but it needs a supported controller.

Use the cloud's native ingress integration for TLS and WAF; keep secrets in the cloud vault, not in manifests.

## 9. How to use it (hands-on, Azure first)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: web }
spec:
  tls: [{ hosts: [app.example.com], secretName: web-tls }]
  rules:
    - host: app.example.com
      http: { paths: [{ path: /, pathType: Prefix, backend: { service: { name: web, port: { number: 80 } } } }] }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  minReplicas: 3
  maxReplicas: 10
  metrics: [{ type: Resource, resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } } }]
```
Config: `kubectl create configmap app-config --from-literal=LOG_LEVEL=info`; mount secrets from Key Vault via the CSI driver instead of `kubectl create secret` with real values.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Internet --> WAF --> AGC[App Gateway for Containers] --> Svc --> Pods
    Pods --> KV[Key Vault via workload identity]
    HPA --> Pods
    CA[Cluster autoscaler] --> Nodes
```

</details>

### Worked failure walkthrough: autoscaling that never started
1. **What happened.** The team created an HPA and felt safe. On the day of the sale the number of pods stayed at three.
2. **Signal.** `kubectl get hpa` shows `<unknown>/70%`.
3. **Why.** The HPA compares the real use with the **requested** use. The deployment had no `resources.requests`, so there was nothing to compare with.
4. **Contain.** Scale by hand: `kubectl scale deployment web --replicas=10`.
5. **Fix.** Set requests that come from measurements:
```yaml
resources:
  requests: { cpu: "250m", memory: "256Mi" }
  limits: { memory: "512Mi" }
```
6. **Prevent.** A policy that refuses deployments without requests, and a load test that proves that the number of pods goes up.

**A second failure: the setting that did not arrive.** Someone changed a ConfigMap, and the application kept the old value. Values passed as environment variables are read only at start. **Fix:** restart the pods with `kubectl rollout restart deployment/web`, best done by the pipeline.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multiple replicas, PDBs, zone spread. |
| Security | TLS, WAF, network policies, external secrets. |
| Cost Optimization | Autoscale down; avoid over-provisioned requests. |
| Operational Excellence | Declarative config in Git. |
| Performance Efficiency | HPA targets and metrics tuned. |

## 12. Security, governance and cost
Encrypt etcd/secrets at rest; restrict who can read Secrets; TLS everywhere; limit ingress paths.

## 13. Common pitfalls and anti-patterns
- Secrets committed to Git as YAML.
- HPA without resource requests.
- NodePort exposed publicly.
- Scaling pods without scaling nodes.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity vs control of routing. **Stakeholder questions:** Traffic pattern? Compliance for secrets? Need for WAF? **Checklist:** [ ] ingress/TLS [ ] secret store [ ] HPA/KEDA [ ] node scaling [ ] limits.

## 15. Glossary
- **Service:** a fixed name and address in front of changing pods.
- **ClusterIP:** an address that works only inside the cluster.
- **NodePort:** opens a port on every node.
- **LoadBalancer:** asks the cloud for an outside address.
- **Ingress:** the way traffic enters a cluster.
- **ConfigMap:** settings kept outside the image.
- **Secret:** a small piece of sensitive data in Kubernetes; encoded, and not automatically encrypted.
- **HPA:** Horizontal Pod Autoscaler: changes the number of pods.
- **VPA:** Vertical Pod Autoscaler: changes the size of pods.
- **KEDA:** a tool that scales containers by events, such as the length of a queue.
- **Cluster autoscaler:** adds and removes nodes.

## 16. Self-check questions and an exercise
1. Why Ingress instead of many LoadBalancers?
2. ConfigMap vs Secret?
3. HPA vs VPA?

**Exercise.** Expose a web Deployment over HTTPS and scale it at 70% CPU.

**Answers.** 1) One entry point with host/path routing and TLS; fewer cloud load balancers. 2) Non-confidential vs sensitive values (encrypt/externalise). 3) More replicas vs bigger pod requests. Exercise: use the Ingress and HPA YAML above.

## 17. Further reading
- [kubernetes.io](https://kubernetes.io): Services, Ingress, HPA
- AKS baseline architecture (verify)
- [Kubernetes: Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) and [Gateway API](https://gateway-api.sigs.k8s.io/) (verify).

## 18. Gaps identified and filled
**Also covered:** secret handling, KEDA, node scaling.

---
**Previous:** [Kubernetes architecture, pods and workload controllers](02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md) · **Next:** [Azure Container Apps deep dive](04-Azure-Container-Apps-Deep-Dive.md) · [Learning path](../LEARNING-PATH.md)
