# 07 Service discovery and load balancing

**Step 81 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain how a caller finds healthy instances.
- Compare client-side and server-side load balancing.
- Use Kubernetes/Container Apps built-ins.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[API Gateway](06-API-Gateway.md); [Load balancing](../01%20Start%20Here/08-Scalability-and-Load-Balancing.md).

## 4. Why
Instances start, stop and move; hard-coded addresses break and traffic must be spread. Autoscaling makes instance IPs change constantly.

## 5. What it is
**Plain language.** A directory of live service instances plus a way to pick one.
**Analogy.** A switchboard that knows which operators are free.
**Technical definition.** *Service discovery* maps a logical name to healthy endpoints (DNS-based or registry). *Load balancing* picks among them (round robin, least connections, weighted) either in a central proxy (server-side) or in the client library/sidecar (client-side).

## 6. How it works
1. Instances register (or the platform tracks them) and report health.
2. The caller resolves `orders` to endpoints (Kubernetes Service → kube-proxy/EndpointSlices; Container Apps internal FQDN).
3. A balancer chooses an endpoint; unhealthy ones are skipped.
4. DNS caching and connection reuse can pin traffic; use readiness probes and sensible TTLs.

![Animated diagram: 6. How it works](../images/06-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Caller] -->|orders.internal| D[Discovery: DNS / registry]
    D --> LB[Balancer]
    LB --> I1[Orders #1]
    LB --> I2[Orders #2]
    LB -.skip unhealthy.-> I3[Orders #3 ✗]
```

</details>
*Names stay stable while instances change.*

### Walk through it: a pod dies, and nobody notices
The orders service runs as three copies: A, B and C.

1. The website calls `http://orders`. It knows only the name, and never an IP address.
2. The platform keeps a list behind this name: A, B, C. Each request goes to one of them.
3. Copy B crashes. Its **readiness check** fails, and B is taken off the list within seconds.
4. New requests go to A and C. A request that was running on B fails, so the website tries it once more.
5. The platform starts a new copy D with a **new** address. When D answers its readiness check, it joins the list.

The website needed no change and no restart. That is what discovery is for.

**Two checks that people mix up:**

| Check | Question | If it fails |
|---|---|---|
| **Liveness** | Is this copy stuck? | Restart it |
| **Readiness** | Can it take requests now? | Send it no traffic, but let it live |

## 7. Need and when to use it
Always, in dynamic environments. **Avoid** hand-maintained IP lists and DIY registries when the platform provides discovery.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Built-in discovery | AKS Services/CoreDNS; Container Apps environment DNS | ECS Service Connect / Cloud Map; EKS | GKE Services; Cloud Run URLs; Service Directory | Consul, Eureka, etcd |
| Server-side balancing | Azure Load Balancer, Application Gateway | ELB (ALB/NLB) | Cloud Load Balancing | NGINX, HAProxy |
| Client-side / mesh | Istio add-on, Dapr service invocation | VPC Lattice, Cloud Map | Cloud Service Mesh | Envoy, gRPC LB |

## 9. How to use it (hands-on, Azure first)
1. In AKS: `kubectl expose deployment orders --port 80` creates a ClusterIP service; call `http://orders` inside the cluster.
2. Add readiness probe in the deployment so only ready pods receive traffic.
3. In Container Apps: call `https://ca-orders.internal.<env-domain>` (internal ingress).
4. For gRPC (long-lived HTTP/2) use a headless service or mesh, since L4 balancing pins a connection.
5. Test: delete a pod during a load test, confirm no errors.
- AWS: ECS Service Connect. GCP: Cloud Run service-to-service with IAM.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web --> Ing[Ingress] --> Svc[K8s Service orders]
    Svc --> P1[Pod 1] & P2[Pod 2] & P3[Pod 3]
    P1 & P2 & P3 --> DB[(DB)]
```

</details>

### Worked failure walkthrough: three copies, one does all the work
1. **What happened.** The team added copies four, five and six, because the service was slow. It stayed slow.
2. **Signal.** One pod is at 100 percent, and the others are nearly idle.
3. **Why.** The callers use gRPC. It opens **one** connection and keeps it for hours. The simple balancer inside Kubernetes chooses a pod per *connection*, not per *request*, so all calls stay on the first pod.
4. **Fix.** Balance per request: let the client know all addresses (a headless service with client-side balancing), or use a service mesh. As a quick help, close connections after a few minutes.
5. **Prevent.** Look at the load **per copy** in every load test, never only at the average.

**A second failure: the check that took everything down.** The liveness check of every service also tested the database. The database was slow for a minute, all checks failed, and Kubernetes restarted **everything** at once. **Rule:** liveness checks only the process itself.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Health-aware routing; zone spread. |
| Security | Internal-only names; mTLS via mesh. |
| Cost | Fewer idle instances via autoscale. |
| Operations | Fewer manual changes. |
| Performance | Connection reuse vs balance trade-off. |

## 12. Security, governance and cost
Restrict who can register services; network policies; avoid exposing internal names publicly. Cost mostly in balancer units and cross-zone traffic: check current pricing.

## 13. Common pitfalls and anti-patterns
- Long-lived connections defeating balancing.
- No readiness probe.
- DNS TTL too long.
- Hard-coded IPs.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity (server-side) vs latency and control (client-side/mesh). **Ask:** Protocols (HTTP/gRPC)? Zones? Need mTLS? **Checklist:** [ ] discovery by name [ ] readiness [ ] zone-aware [ ] drain on shutdown.

## 15. Glossary
- **Service registry:** the list of running services and their addresses.
- **CoreDNS:** the name service inside Kubernetes.
- **EndpointSlice:** Kubernetes' list of the addresses behind a service.
- **Client-side LB:** the caller chooses which copy to call.
- **Headless service:** a Kubernetes service that returns all addresses, not one.
- **Health probe:** a regular check of whether an instance works.

## 16. Self-check questions and an exercise
1. Client-side vs server-side balancing?
2. Why does gRPC need special care?
3. What stops traffic to a starting pod?
**Exercise.** Explain what happens when a pod fails its readiness probe.
**Answers.** 1) Decision in the caller vs a proxy. 2) One long connection pins to one instance. 3) The readiness probe. Exercise: it is removed from endpoints and receives no traffic until it passes again.

## 17. Further reading
- Kubernetes docs: Services and EndpointSlices ([kubernetes.io](https://kubernetes.io), verify).
- Microsoft Learn: Container Apps networking (verify).
- [Kubernetes: Service](https://kubernetes.io/docs/concepts/services-networking/service/) ([kubernetes.io](https://kubernetes.io), verify).

## 18. Gaps identified and filled
**Also covered:** Discovery, gRPC pinning, probes.

---
**Previous:** [API Gateway](06-API-Gateway.md) · **Next:** [Circuit breaker and bulkheads](08-Circuit-Breaker-and-Bulkheads.md) · [Learning path](../LEARNING-PATH.md)
