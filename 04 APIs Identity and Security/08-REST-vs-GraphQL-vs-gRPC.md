# 08 REST vs GraphQL vs gRPC

**Step 52 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Compare the three styles by fit, not fashion.
- Pick one per use case (public, mobile, internal).
- Know operational and security implications.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[API design documents](../TOPICS.md#api-design).

## 4. Why
Each style optimises something different: simplicity and caching, flexible queries, or fast typed RPC. Picking wrongly adds cost for years.

## 5. What it is
**Plain language.** Three ways for programs to talk: resource URLs (REST), one flexible query endpoint (GraphQL), or typed remote function calls (gRPC).
**Technical definition.** REST: HTTP resources, JSON. GraphQL: schema + queries/mutations over one endpoint. gRPC: Protocol Buffers over HTTP/2 with streaming.

## 6. How it works
| Aspect | REST | GraphQL | gRPC |
|---|---|---|---|
| Transport | HTTP/1.1–3 | HTTP (POST) | HTTP/2 |
| Payload | JSON | JSON | Protobuf (binary) |
| Caching | Native HTTP caching | Hard (POST), needs persisted queries | Not HTTP-cacheable |
| Over/under-fetching | Common | Solved by client choice | Defined by message |
| Browser support | Native | Native | Needs gRPC-Web |
| Streaming | Limited (SSE) | Subscriptions | Native bidirectional |
| Best for | Public APIs, CRUD | Many clients, varied data needs | Internal low-latency services |

![Animated diagram: 6. How it works](../images/04-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q{Who calls it?} -->|Public / partners| REST
    Q -->|Many UIs, varied shapes| GQL[GraphQL]
    Q -->|Internal services, streaming| GRPC[gRPC]
    GQL -.often fronts.-> REST
```

</details>

## 7. Need and when to use it
REST by default; GraphQL as a BFF over services; gRPC between internal services. **Avoid** GraphQL without depth/cost limits, and gRPC for public browser APIs.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| REST | APIM, Functions, Container Apps | API Gateway | API Gateway/Apigee | Kong |
| GraphQL | APIM GraphQL (pass-through and synthetic), Azure Static Web Apps data API builder (verify) | AppSync | Apigee GraphQL (verify) | Apollo, Hasura |
| gRPC | Container Apps, AKS, App Service (HTTP/2 enabled; verify), APIM gRPC (verify) | ALB gRPC, API Gateway (no) | Cloud Run gRPC | Envoy |

## 9. How to use it (hands-on, Azure first)
1. gRPC service in ASP.NET Core (`dotnet new grpc`), define `orders.proto`.
2. Deploy to Container Apps with HTTP/2 transport.
3. For GraphQL, add depth limit (for example 8) and complexity limit; disable introspection in production if policy requires.
4. Compare latency with Azure Load Testing for the same operation.
- AWS: AppSync for GraphQL. GCP: Cloud Run gRPC.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web & Mobile --> BFF[GraphQL BFF]
    Partner --> APIM[REST via APIM]
    BFF -->|gRPC| Orders & Catalog
    APIM --> Orders
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | gRPC deadlines; GraphQL query cost limits. |
| Security | GraphQL needs per-field authorisation and query limits. |
| Cost | Binary payloads reduce bandwidth. |
| Operations | Tracing across styles needs OTel. |
| Performance | gRPC fastest; GraphQL reduces round trips. |

## 12. Security, governance and cost
GraphQL: depth/complexity limits, persisted queries, field-level auth, rate limit by cost. gRPC: mTLS, reflection off in production. Governance: schema registry.

## 13. Common pitfalls and anti-patterns
- GraphQL as a database proxy with no limits.
- N+1 resolvers.
- gRPC exposed directly to browsers.
- Choosing by hype.

## 14. Solution Architect decision lens
**Trade-offs:** flexibility vs control; performance vs ecosystem/tooling. **Ask:** Consumers, latency needs, team experience, caching importance? **Checklist:** [ ] consumer analysis [ ] limits [ ] schema governance.

## 15. Glossary
REST; GraphQL; gRPC; Protobuf; BFF; resolver; subscription; HTTP/2.

## 16. Self-check questions and an exercise
1. Why is GraphQL hard to cache?
2. Why prefer gRPC internally?
3. What attack is unique to GraphQL?
**Exercise.** Choose styles for a mobile app, a partner API and internal pricing service.
**Answers.** 1) POST to one endpoint with varying bodies. 2) Speed, typed contracts, streaming. 3) Expensive deep/complex queries. Exercise: GraphQL BFF; REST; gRPC.

## 17. Further reading
- graphql.org; grpc.io (verify).
- Microsoft Learn: gRPC for .NET (verify).

## 18. Gaps identified and filled
**Also covered:** Security limits, BFF pattern, cloud mapping. **Verify:** APIM gRPC support level.

**See also:** [API architecture styles including SOAP, WebSocket and Webhook](09-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) and [Real-time communication](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md).

---
**Previous:** [Versioning, webhooks, docs](07-Versioning-Webhooks-and-Documentation.md) · **Next:** [API architecture styles: SOAP, REST, GraphQL, gRPC, WebSocket, Webhook](09-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) · [Learning path](../LEARNING-PATH.md)
