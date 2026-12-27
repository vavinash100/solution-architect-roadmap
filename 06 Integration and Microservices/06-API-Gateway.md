# 06 API Gateway

**Step 80 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain what a gateway does and does not do.
- Place authentication, rate limiting, routing and aggregation correctly.
- Pick APIM, Front Door or an in-cluster gateway.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Foundations](05-Microservices-Foundations-and-Decomposition.md); [Rate limiting](../03%20System%20Design/11-Backpressure-and-Rate-Limiting.md).

## 4. Why
Clients should not know every service address or implement cross-cutting concerns repeatedly. Without one entry point, each service re-implements auth and limits inconsistently.

## 5. What it is
**Plain language.** A single front door that receives all client requests and forwards each to the right service.
**Analogy.** A hotel reception desk.
**Technical definition.** A reverse proxy with API-aware policies: routing, authentication, throttling, transformation, caching, logging, aggregation.

## 6. How it works
1. Client calls `api.example.com/orders/42`.
2. Gateway validates the token, applies rate limits, injects correlation id.
3. It routes by path/host to the service, optionally aggregating several calls.
4. It logs and emits metrics; responses can be cached.

![Animated diagram: 6. How it works](../images/06-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Mobile / Web] --> G[API Gateway: auth, limits, routing]
    G --> O[Orders]
    G --> P[Payments]
    G --> U[Users]
```

</details>
*One entry point; services stay private.*

### Walk through it: one request passes the gateway
The mobile app asks for `GET https://api.example.com/orders/42`.

| Step | The gateway | If it fails |
|---|---|---|
| 1 | Checks the token: signature, audience, expiry | 401, and the service never hears about it |
| 2 | Counts the calls of this client | 429 with `Retry-After` |
| 3 | Adds a correlation id | |
| 4 | Finds the service for `/orders` | 404 |
| 5 | Calls it, and waits 5 seconds at most | 504 |
| 6 | Removes internal headers from the answer | |
| 7 | Writes one log line: who, what, how long | |

Without a gateway, every service must do steps 1, 2, 3, 6 and 7 itself, and ten teams will do them in ten different ways.

**What does not belong in the gateway?** Anything that knows the business. "Is the token valid?" belongs here. "May Asha see order 42?" belongs in the orders service, because only it knows whose order it is.

## 7. Need and when to use it
**Use** for public APIs and many clients. **Do not** put business logic in the gateway or let it become a bottleneck/single point of failure; do not use it for service-to-service calls (use a mesh, see [Service mesh](../07%20Containers%20Delivery%20and%20DevSecOps/06-Service-Mesh.md)).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed API gateway | API Management (tiers incl. v2) | API Gateway | API Gateway, Apigee | Kong, Tyk |
| Edge L7 + WAF | Front Door, Application Gateway | CloudFront/ALB + WAF | Cloud Armor + LB | NGINX |
| Kubernetes ingress/gateway | Application Gateway for Containers, AKS app routing (Gateway API; managed NGINX support ended November 2026) | ALB controller | GKE Gateway | Envoy Gateway, YARP |

**Choose APIM** for developer portal, products, policy richness; **Front Door** for global edge; **YARP** for lightweight .NET reverse proxy.

## 9. How to use it (hands-on, Azure first)
1. Create an APIM instance (Developer tier for learning; consider v2 tiers; check availability).
2. Import an OpenAPI definition; set backend URL.
3. Add inbound policy:
```xml
<validate-jwt header-name="Authorization" failed-validation-httpcode="401">
  <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
  <audiences><audience>api://<app-id></audience></audiences>
</validate-jwt>
<rate-limit-by-key calls="100" renewal-period="60" counter-key="@(context.Request.IpAddress)" />
```
4. Restrict backends to accept traffic only from APIM (private networking or header/identity checks).
- AWS: API Gateway with a JWT authoriser. GCP: API Gateway + Cloud Endpoints.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    FD[Front Door + WAF] --> APIM[APIM] --> CA[Container Apps internal ingress]
    APIM --> Entra[Entra ID: token validation]
    CA --> SQL[(DB)]
```

</details>
Backend-for-frontend variant: one gateway per client type (web, mobile).

### Worked failure walkthrough: the back door
1. **What happened.** The gateway checked every token. The services trusted everything that arrived and had public addresses, "because the gateway protects them".
2. **Signal.** The service's log shows calls that do not exist in the gateway's log.
3. **Why.** Someone found the direct address of the orders service, in an old test script, and skipped the gateway.
4. **Contain.** Block public access to the services now. In Azure: a private network or access restrictions.
5. **Fix.** Two layers. The network lets only the gateway in, **and** the service checks the token itself.
6. **Prevent.** A test from outside, every day, that calls each service directly and must fail.

**A second failure: the gateway becomes the bottleneck.** One slow service held thousands of connections open, and all other APIs waited behind it. **Fix:** a short timeout and a limit on parallel calls for **each** backend.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Run multiple units/zones; avoid becoming single point of failure. |
| Security | Central token validation, WAF, schema validation. |
| Cost | Tier choice and call volume. |
| Operations | One place for logs and API analytics. |
| Performance | Caching and compression at the edge. |

## 12. Security, governance and cost
Validate tokens and input schemas; hide internal errors; subscription keys alone are not authentication. Govern API versions via products. Cost depends on tier and units: check current pricing.

## 13. Common pitfalls and anti-patterns
- Business logic in policies.
- A giant shared gateway owned by nobody.
- Backends reachable directly, bypassing the gateway.
- No timeouts; gateway blocks on slow services.

## 14. Solution Architect decision lens
**Trade-offs:** central control vs team autonomy; richness vs latency. **Ask:** Who consumes the API? Throttling per tenant? Developer portal needed? **Checklist:** [ ] auth at gateway [ ] backend locked down [ ] limits [ ] observability [ ] HA.

## 15. Glossary
- **Gateway:** one front door for all API calls.
- **Reverse proxy:** receives requests and passes them to the right server.
- **BFF (backend for frontend):** a small server made for one user interface; it also keeps tokens out of the browser.
- **Policy:** a rule that is applied automatically.
- **Aggregation:** combining several answers into one.
- **Ingress:** the way traffic enters a cluster.

## 16. Self-check questions and an exercise
1. Gateway vs load balancer?
2. Where should business logic live?
3. How do you stop bypassing the gateway?
**Exercise.** Add a 100-per-minute per-user limit.
**Answers.** 1) Gateway understands APIs and policies; a load balancer spreads traffic. 2) In services. 3) Private networking plus identity checks. Exercise: `rate-limit-by-key` on the JWT subject.

## 17. Further reading
- Microsoft Learn: API Management documentation (verify URL).
- Microsoft Learn: API gateway pattern; Gateway Offloading/Routing (verify).

- [About API gateways](https://learn.microsoft.com/azure/architecture/microservices/design/gateway) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Also covered:** Policy sample, bypass protection, BFF, product comparison. **Verify:** APIM tiers.

**See also:** [Front Door vs Application Gateway vs API Management vs Load Balancer vs Traffic Manager](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).

**See also:** [Microservices on App Service with Application Gateway, Front Door, APIM and service-to-service auth](15-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md) for a worked example.

---
**Previous:** [Foundations and decomposition](05-Microservices-Foundations-and-Decomposition.md) · **Next:** [Service discovery and load balancing](07-Service-Discovery-and-Load-Balancing.md) · [Learning path](../LEARNING-PATH.md)
