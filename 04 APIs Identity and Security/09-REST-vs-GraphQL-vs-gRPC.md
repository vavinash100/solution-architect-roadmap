# 09 REST vs GraphQL vs gRPC

**Step 55 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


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

**Analogy.** Three ways to eat.
- **REST** is a menu: fixed dishes, easy to understand, and the kitchen can prepare the popular ones in advance (caching).
- **GraphQL** is a buffet: you take exactly what you want on one plate. The kitchen cannot predict what you will take.
- **gRPC** is the kitchen's own intercom: short, fast and in a fixed code. Guests do not use it.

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

![Animated diagram: 6. How it works](../images/04-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q{Who calls it?} -->|Public / partners| REST
    Q -->|Many UIs, varied shapes| GQL[GraphQL]
    Q -->|Internal services, streaming| GRPC[gRPC]
    GQL -.often fronts.-> REST
```

</details>

### Walk through it: one screen, three styles
The shop's mobile app shows Asha's name, her last three orders and the delivery status of each.

**REST:** `GET /customers/7`, then `GET /customers/7/orders?limit=3`, then three calls for the deliveries. That is five calls, each simple and each one cacheable. On a slow phone network, five round trips are felt.

**GraphQL:** one call that names exactly what is needed.
```graphql
query {
  customer(id: 7) {
    name
    orders(last: 3) { id total delivery { status } }
  }
}
```
It is comfortable for the app. The server now has work to do: if it loads the delivery for each order separately, the five calls have only moved to the database (the N+1 problem).

**gRPC:** the contract is a file, and the code on both sides is generated from it.
```protobuf
service Orders {
  rpc GetSummary (SummaryRequest) returns (SummaryReply);
}
```
It is small and fast. A browser cannot call it directly, and you cannot simply try it in the address bar.

**What the shop does:** REST for partners, gRPC between two busy internal services, and for the app a small **BFF** that makes the five calls inside the data centre, where they are fast. No GraphQL yet: there is only one app.

**A simple rule.** Start with REST. Change when you can name the problem that REST gives you.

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web & Mobile --> BFF[GraphQL BFF]
    Partner --> APIM[REST via APIM]
    BFF -->|gRPC| Orders & Catalog
    APIM --> Orders
```

</details>

### Worked failure walkthrough: the query that stopped the database
1. **What happened.** The shop's first GraphQL API had no limits. Someone sent a query for customers, their orders, the products of those orders, the customers who bought those products, and so on, seven levels deep.
2. **Signal.** One single request, and the database is at 100 percent. The number of requests looks normal, so the usual rate limit does not help.
3. **Contain.** Set a timeout for queries and block that client.
4. **Fix.** Limit the **depth** and the **cost** of a query, where each field has a price. Load related items in one batch (a *data loader*).
5. **Prevent.** For your own apps, allow only queries that were registered in advance (*persisted queries*). Alert on the cost per request, not only on the number of requests.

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
- **REST:** a style of API built on resources and the standard HTTP methods.
- **GraphQL:** a query language in which the client chooses the fields.
- **gRPC:** fast calls between services with a strict contract.
- **Protobuf:** the compact format and contract language that gRPC uses.
- **BFF:** a small server made for one user interface; it also keeps tokens out of the browser.
- **Resolver:** the function that fetches one field in GraphQL.
- **Subscription:** a GraphQL request that stays open and receives new data.
- **HTTP/2:** a version of HTTP that carries many requests on one connection.

## 16. Self-check questions and an exercise
1. Why is GraphQL hard to cache?
2. Why prefer gRPC internally?
3. What attack is unique to GraphQL?
**Exercise.** Choose styles for a mobile app, a partner API and internal pricing service.
**Answers.** 1) POST to one endpoint with varying bodies. 2) Speed, typed contracts, streaming. 3) Expensive deep/complex queries. Exercise: GraphQL BFF; REST; gRPC.

## 17. Further reading
- [graphql.org](https://graphql.org); [grpc.io](https://grpc.io) (verify).
- Microsoft Learn: gRPC for .NET (verify).
- [Compare gRPC services with HTTP APIs](https://learn.microsoft.com/aspnet/core/grpc/comparison) (Microsoft Learn, verify) and [GraphQL best practices](https://graphql.org/learn/best-practices/) (verify).

## 18. Gaps identified and filled
**Also covered:** Security limits, BFF pattern, cloud mapping. **Verify:** APIM gRPC support level.

**See also:** [API architecture styles including SOAP, WebSocket and Webhook](10-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) and [Real-time communication](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md).

---
**Previous:** [Versioning, webhooks, docs](08-Versioning-Webhooks-and-Documentation.md) · **Next:** [API architecture styles: SOAP, REST, GraphQL, gRPC, WebSocket, Webhook](10-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) · [Learning path](../LEARNING-PATH.md)
