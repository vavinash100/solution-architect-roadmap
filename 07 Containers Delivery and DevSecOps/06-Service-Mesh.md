# 06 Service mesh

**Step 96 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain sidecar proxies, control plane and data plane.
- Decide whether a mesh is worth its cost.
- Enable mTLS and traffic policy.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Discovery and load balancing](../06%20Integration%20and%20Microservices/07-Service-Discovery-and-Load-Balancing.md); [Circuit breaker](../06%20Integration%20and%20Microservices/08-Circuit-Breaker-and-Bulkheads.md).

## 4. Why
Every service needs encryption, retries, metrics and routing; writing it in each language is repetitive and error-prone. Meshes add operational weight; many teams do not need one.

## 5. What it is
**Plain language.** A layer that handles service-to-service networking for you, so code does not have to.
**Analogy.** A courier between offices handling locks, tracking and rerouting.
**Technical definition.** A *data plane* of proxies (Envoy sidecars, or sidecarless ambient/node proxies) intercepts traffic; a *control plane* (Istio, Linkerd) distributes policy, certificates and routing rules.

## 6. How it works
1. Control plane issues workload certificates.
2. Proxies establish mutual TLS (mTLS) between services.
3. Policies: retries, timeouts, outlier detection, traffic split (canary), authorisation by identity.
4. Proxies export metrics and traces.

![Animated diagram: 6. How it works](../images/07-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph PodA[Orders pod]
      A[App] --- EA[Envoy sidecar]
    end
    subgraph PodB[Payments pod]
      B[App] --- EB[Envoy sidecar]
    end
    EA <-->|mTLS| EB
    CP[Control plane: Istio / Linkerd] -.config, certs.-> EA
    CP -.config, certs.-> EB
```

</details>

## 7. Need and when to use it
**Use** with many services needing uniform mTLS, observability and traffic control, plus a platform team. **Avoid** for a handful of services; simpler options: Dapr, library resilience, Container Apps built-ins.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed mesh | Istio-based service mesh add-on for AKS (verify current status); Container Apps with Dapr | VPC Lattice, ECS Service Connect (App Mesh support ended 30 September 2026) | Cloud Service Mesh | Istio, Linkerd, Cilium |
| App-level runtime | Dapr | Dapr | Dapr | Dapr |

**Choose** Istio add-on for AKS when you need rich policy; Linkerd for lightweight; Dapr for app-level building blocks.

## 9. How to use it (hands-on, Azure first)
1. Enable the AKS Istio add-on: `az aks mesh enable -g rg-demo-weu -n aks-demo` (verify flags).
2. Label a namespace for injection (`istio.io/rev=<revision>`), restart pods.
3. Strict mTLS:
```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default, namespace: shop }
spec: { mtls: { mode: STRICT } }
```
4. Canary: `VirtualService` weights 95/5.
5. View metrics in Managed Prometheus/Grafana.
- AWS: VPC Lattice or Istio on EKS. GCP: Cloud Service Mesh.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    IG[Ingress gateway] --> O[Orders + sidecar]
    O -->|mTLS, retry, breaker| P[Payments + sidecar]
    O -->|mTLS| I[Inventory + sidecar]
    Obs[Prometheus / Grafana] --- O
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Consistent retries/timeouts; mesh itself can fail. |
| Security | Identity-based mTLS and authorisation. |
| Cost | Sidecar CPU/memory overhead. |
| Operations | Mesh upgrades and debugging skills needed. |
| Performance | Extra hop adds latency. |

## 12. Security, governance and cost
Use AuthorizationPolicy to deny by default; rotate certificates automatically. Plan sidecar resources; check current pricing for managed add-ons.

## 13. Common pitfalls and anti-patterns
- Adopting a mesh to fix design problems.
- Stacked retries (mesh + app).
- Ignoring upgrade effort.
- Permissive mTLS left on.

## 14. Solution Architect decision lens
**Trade-offs:** uniform capabilities vs complexity and overhead. **Ask:** How many services/teams? Compliance need for mTLS? Platform skills? **Checklist:** [ ] reason documented [ ] strict mTLS [ ] retry ownership clear [ ] upgrade plan.

## 15. Glossary
- **Service mesh:** a layer that handles security, retries and measurements between services.
- **Sidecar:** a helper container beside the main one.
- **Envoy:** the proxy used by many meshes and gateways.
- **Data plane:** the part that carries the real traffic or data.
- **Control plane:** the part that decides and configures, not the part that carries traffic.
- **mTLS:** both sides of a connection show a certificate.
- **Ambient mesh:** a mesh that needs no sidecar in each pod.

## 16. Self-check questions and an exercise
1. Data plane vs control plane?
2. Why avoid duplicate retries?
3. When skip a mesh?
**Exercise.** List what you would lose by removing the mesh from a 5-service system.
**Answers.** 1) Proxies carrying traffic vs configuration brain. 2) They multiply load. 3) Few services/teams. Exercise: automatic mTLS, uniform metrics, traffic splitting; replace with libraries/Dapr.

## 17. Further reading
- istio.io documentation; linkerd.io documentation (verify).
- Microsoft Learn: Istio-based service mesh add-on for AKS (verify).

## 18. Gaps identified and filled
**Also covered:** Sidecarless, when not to use, strict mTLS sample. **Verify:** add-on status.

---
**Previous:** [AKS in production: networking, identity, upgrades, scaling, cost](05-AKS-in-Production.md) · **Next:** [Deployment strategies in depth: rolling, blue-green, canary, A/B, shadow, rings, flags](07-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) · [Learning path](../LEARNING-PATH.md)
