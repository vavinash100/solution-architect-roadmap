# 10 API architecture styles: SOAP, REST, GraphQL, gRPC, WebSocket and Webhook

**Step 56 of 219** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. two infographics you added (Top 6 API Architecture Styles; The Modern AI Ecosystem: Tools). Tool lists change monthly: I did not web-check each product, so names, features and licences marked "verify" must be confirmed before you rely on them. No prices or limits are stated. Extends [REST vs GraphQL vs gRPC](09-REST-vs-GraphQL-vs-gRPC.md) and [Webhooks](08-Versioning-Webhooks-and-Documentation.md).

## 1. Title and learning goals
- Describe the six styles in plain words and draw how each moves data.
- Choose a style from the use case, client type and data pattern.
- Map each style to Azure, AWS and GCP services and know its security and operational costs.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md). **Later, to go deeper:** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) (step 57).

## 4. Why
'Which API style?' is one of the most common architecture questions. Wrong choices show up as slow mobile apps (over-fetching), brittle partner integrations (polling instead of webhooks) or unusable browser clients (gRPC without a proxy). The source covers six styles; this document also adds server-sent events (SSE), polling and long polling, which are the usual alternatives to WebSocket and Webhook.

## 5. What it is
**Restaurant analogy (novice).**
- **SOAP** = a formal written order form with strict fields, stamped and notarised: heavy but exact.
- **REST** = a menu with numbered dishes: you ask for a dish by name (`GET /dishes/12`), and the kitchen answers.
- **GraphQL** = a build-your-own plate: one counter, you list exactly the items you want in one request.
- **gRPC** = staff shouting short coded orders over an intercom: very fast, needs both sides to know the code book.
- **WebSocket** = an open phone line: either side can speak any time.
- **Webhook** = leaving your phone number: the kitchen calls you when the dish is ready.

| Style | Transport and format | Direction | Contract | Source use case |
|---|---|---|---|---|
| SOAP | XML envelope over HTTP (or others) | Request/response | WSDL + XSD, WS-* standards | Enterprise-level financial transactions |
| REST | HTTP verbs on resources, mostly JSON | Request/response | OpenAPI | Mobile backend for a social platform |
| GraphQL | One HTTP POST endpoint, query language | Request/response (+ subscriptions) | Typed schema | Real-time collaborative document editing |
| gRPC | HTTP/2, Protocol Buffers (binary) | Unary and streaming | `.proto` files | Microservices communication in a distributed system |
| WebSocket | Persistent TCP after HTTP `Upgrade` | Full duplex, both ways | Your own message protocol | Live sports score updates |
| Webhook | HTTP POST callback to your URL | Server → you, asynchronous | Event payload spec | Automated order fulfilment notifications |

**Note.** A common summary pairs GraphQL with 'real-time collaborative editing'. GraphQL itself is request/response; real-time needs *subscriptions* (often over WebSocket) and collaborative editing in practice relies on conflict-resolution techniques (operational transforms or CRDTs). Treat that example as 'flexible queries plus live updates', not as GraphQL alone.

## 6. How it works
**1. SOAP: envelope, protocol, receiver.**
![Animated diagram: 6. How it works](../images/04-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant S as SOAP sender
    participant R as SOAP receiver
    S->>S: build XML envelope: header (security, transaction) + body
    S->>R: POST XML envelope over HTTPS
    R->>R: validate against WSDL/XSD, check WS-Security
    R-->>S: XML response envelope or SOAP Fault
```

</details>
**2. REST: request and response on resources.**
![Animated diagram: 6. How it works](../images/04-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client app
    participant W as REST web server
    C->>W: GET /users/42 (HTTP request)
    W-->>C: 200 OK with JSON (HTTP response)
    C->>W: POST /users/42/posts
    W-->>C: 201 Created + Location header
```

</details>
**3. GraphQL: one endpoint, you choose the fields.**
![Animated diagram: 6. How it works](../images/04-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] -->|HTTP POST: query asking for name and last 3 posts| G[GraphQL server]
    G --> R1[Users service or DB]
    G --> R2[Posts service or DB]
    G --> R3[Comments service or DB]
    R1 & R2 & R3 --> G -->|one JSON shaped like the query| C
```

</details>
**4. gRPC: typed binary calls.**
![Animated diagram: 6. How it works](../images/04-10-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[.proto contract] -->|generate code| A[Service A client stub]
    P -->|generate code| B[Service B server skeleton]
    A -->|binary protobuf over HTTP/2, multiplexed| B
    B -->|response or stream of messages| A
```

</details>
**5. WebSocket: upgrade once, talk both ways.**
![Animated diagram: 6. How it works](../images/04-10-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Browser or app
    participant S as Web server
    C->>S: HTTP GET with Upgrade: websocket
    S-->>C: 101 Switching Protocols
    Note over C,S: one long-lived connection, full duplex
    S-->>C: score update pushed any time
    C->>S: client message any time
    C->>S: close frame, connection ends
```

</details>
**6. Webhook: the server calls you.**
![Animated diagram: 6. How it works](../images/04-10-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant Shop as Order system (sender)
    participant You as Your endpoint (receiver)
    Shop->>Shop: order shipped: build event + sign body with HMAC
    Shop->>You: POST /hooks/orders with signature header
    You->>You: verify signature + timestamp, store event id
    You-->>Shop: 200 quickly, process asynchronously
    Note over Shop,You: no 2xx: sender retries with backoff, and you must tolerate duplicates
```

</details>
**7. Other real-time options.**
| Option | How | Use when |
|---|---|---|
| Polling | Client asks every N seconds | Low frequency, simplest, firewall-friendly |
| Long polling | Request held open until data or timeout | Near-real-time without WebSocket support |
| Server-sent events (SSE) | One-way server → browser stream over HTTP | Feeds, notifications, LLM token streaming |
| WebSocket | Two-way persistent | Chat, games, collaboration, live dashboards |
| Webhook | Server-to-server callback | Integration between systems, not browsers |

## 7. Need and when to use it
**Decision flow.**
![Animated diagram: 7. Need and when to use it](../images/04-10-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[What do you need?] --> Q1{Who calls whom?}
    Q1 -->|server tells another server something happened| WH[Webhook, or event broker for internal use]
    Q1 -->|client asks server| Q2{Live updates needed?}
    Q2 -->|server pushes to browser, one way| SSE[SSE]
    Q2 -->|both directions, low latency| WS[WebSocket via SignalR or Web PubSub]
    Q2 -->|no| Q3{Internal service to service and performance critical?}
    Q3 -->|yes| GR[gRPC]
    Q3 -->|no| Q4{Many client types needing different data shapes?}
    Q4 -->|yes| GQ[GraphQL]
    Q4 -->|no| Q5{Partner demands WSDL, WS-Security, legacy ERP or bank?}
    Q5 -->|yes| SO[SOAP]
    Q5 -->|no| RE[REST: default]
```

</details>
| Style | Choose when | Avoid when |
|---|---|---|
| SOAP | The counterparty only offers SOAP; formal contracts and WS-Security are mandated | Building new public or mobile APIs |
| REST | Default for public, partner and mobile APIs; cacheable resources | Chatty multi-resource screens; streaming |
| GraphQL | Many clients, varied data shapes, aggregation over many services | Simple CRUD, heavy HTTP caching needs, little GraphQL skill; guard against expensive queries |
| gRPC | Internal low-latency microservices, streaming, polyglot teams | Direct browser use without gRPC-Web or a gateway; public APIs for unknown clients |
| WebSocket | Two-way real-time at scale (chat, collaboration, live scores) | One-way feed (SSE is simpler); occasional updates |
| Webhook | Notify subscribers of events without polling | Guaranteed ordering or exactly-once without extra design; browsers |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| REST/GraphQL API front door | API Management, Application Gateway, Azure Functions, App Service, Container Apps | API Gateway (REST/HTTP APIs), AppSync (managed GraphQL), ALB | API Gateway, Apigee, Cloud Run, Cloud Endpoints | Kong, Tyk, Apollo GraphOS, Hasura |
| GraphQL | API Management GraphQL APIs (pass-through and synthetic), Apollo or HotChocolate in App Service/Container Apps (verify) | AppSync | Apigee GraphQL support, self-hosted Apollo (verify) | Apollo Server, Hasura |
| gRPC | Container Apps and AKS (HTTP/2 ingress), Application Gateway gRPC support (verify), API Management gRPC (verify) | ALB gRPC support, App Mesh/service mesh, API Gateway does not natively front gRPC (verify) | Cloud Run gRPC, Cloud Load Balancing HTTP/2, Cloud Endpoints | Envoy, Istio, gRPC-Web proxies |
| WebSocket / real-time | Azure Web PubSub, Azure SignalR Service, Application Gateway and Front Door WebSocket support (verify) | API Gateway WebSocket APIs, AppSync subscriptions, IoT Core | Firebase/Firestore listeners, Cloud Run WebSockets, Pub/Sub for fan-out | Socket.IO, Pusher, Ably, SSE |
| Webhooks (sending and receiving) | Event Grid (webhook delivery with retries), Logic Apps and Functions as receivers | EventBridge API destinations, SNS HTTP subscriptions, Lambda function URLs | Pub/Sub push subscriptions, Eventarc, Cloud Run functions | Svix, Hookdeck, Stripe/GitHub style signatures |
| SOAP | API Management SOAP pass-through and SOAP-to-REST, Logic Apps SOAP connector, WCF/.NET on App Service | API Gateway with mapping templates, Lambda adapters | Apigee SOAP-to-REST proxies | WSO2, MuleSoft, Apache CXF |

**Choose Azure** when the stack is Microsoft: .NET gRPC and SignalR are first-class, API Management fronts REST, GraphQL and SOAP in one place, Web PubSub scales WebSockets. **Choose AWS** if you want managed GraphQL (AppSync) or serverless WebSocket APIs. **Choose GCP** for gRPC-heavy Cloud Run services and Pub/Sub push. Keep the contract (OpenAPI, `.proto`, GraphQL schema) in source control so providers can change.

## 9. How to use it (hands-on, Azure first)
1. **REST:** create an Azure Functions HTTP trigger returning JSON; publish its OpenAPI definition in API Management.
2. **GraphQL:** import or define a GraphQL API in API Management (or run a small server); query two fields, then request fewer fields and compare response size.
3. **gRPC:** write `orders.proto`, generate stubs (.NET `Grpc.AspNetCore`), host on Container Apps with HTTP/2 enabled, call from a second service (verify package names).
4. **WebSocket:** create an Azure SignalR Service or Web PubSub instance, connect two browser tabs, broadcast a message; note connection counts as a cost and scale driver.
5. **Webhook receiver:** build an HTTP endpoint that (a) verifies an HMAC signature header using a secret from Key Vault (placeholder `<webhook-secret>`), (b) rejects old timestamps, (c) stores `event_id` to ignore duplicates, (d) returns 200 fast and queues the work. Test with a replayed request.
6. **Webhook sender:** use Event Grid with an HTTPS endpoint subscription; observe retries by returning 500 once.
- AWS: API Gateway REST + AppSync + WebSocket API + EventBridge API destination. GCP: Cloud Run (REST and gRPC) + Pub/Sub push.

## 10. Architecture patterns and a reference scenario
**Reference scenario: e-commerce platform using all six.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-10-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Mobile[Mobile app] -->|REST or GraphQL| GW[API Management]
    Web[Web app] -->|GraphQL + WebSocket for live order status| GW
    GW --> Orders[Orders service]
    Orders -->|gRPC| Inv[Inventory service]
    Orders -->|gRPC| Pay[Payments service]
    Orders -->|event| Bus[Event Grid or Service Bus]
    Bus -->|webhook POST signed| Courier[Courier partner]
    PayPSP[Payment provider] -->|webhook: payment succeeded| Hook[Webhook receiver] --> Bus
    Bank[Legacy bank gateway] <-->|SOAP via adapter| Pay
```

</details>
Patterns: *API gateway* at the edge, *BFF* per client type, *gRPC inside / REST or GraphQL outside*, *webhooks plus reconciliation job* (poll as a safety net), *anti-corruption layer* wrapping SOAP.

### Worked failure walkthrough: the open line that nobody closed
1. **What happened.** The shop used WebSockets to show the delivery status live. After each release of the server, all 40,000 clients lost their connection, and connected again **in the same second**.
2. **Signal.** Every release brings two minutes of errors, although the new version is fine.
3. **Contain.** Release one server after the other, with a pause.
4. **Fix.** Clients wait for a random time between 1 and 30 seconds before they try again. After reconnecting, they ask with a normal `GET` for what they missed.
5. **A better question:** does this need a WebSocket? The status changes four times in two days, and only the server speaks. *Server-sent events*, or a question every minute, would be enough.
6. **Prevent.** Choose the simplest style that fulfils the need. Each open connection is a small promise that you must keep during every release.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Timeouts, retries with backoff, idempotency keys, webhook retry and dead-letter handling, WebSocket reconnect logic. |
| Security | Authenticate every style: OAuth tokens for REST/GraphQL/gRPC, signed payloads for webhooks, token on WebSocket connect, WS-Security or mTLS for SOAP. |
| Cost Optimization | Cost depends on connections (WebSocket), payload size (SOAP/JSON vs protobuf), gateway calls and egress: check current pricing. |
| Operational Excellence | Schema/contract versioning and linting, tracing across gRPC and HTTP, delivery dashboards for webhooks, connection metrics for WebSockets. |
| Performance Efficiency | Binary gRPC and caching help latency; WebSocket servers need sticky or stateless design and scale by connections. |

## 12. Security, governance and cost
Validate and size-limit all inputs; GraphQL: depth/complexity limits and disable introspection in production if policy requires; WebSocket: check `Origin`, authenticate at connect, re-authorise on token expiry; Webhooks: verify HMAC and timestamp, allow-list sender IPs only if published, never trust payload without verification, protect against SSRF when *you* call customer URLs; SOAP: disable XML external entities (XXE) and validate schemas; gRPC: TLS or mTLS, deadlines on every call.

## 13. Common pitfalls and anti-patterns
- Using WebSocket where SSE or polling is enough.
- Webhook handler doing slow work before replying (sender times out and retries).
- No idempotency: duplicate webhooks double-ship orders.
- Exposing gRPC directly to browsers.
- Unbounded GraphQL queries.
- Treating SOAP as 'dead': many banks, ERPs and governments still require it.

## 14. Solution Architect decision lens
**Trade-offs:** developer experience and speed vs interoperability: REST is the lowest-friction default; gRPC and GraphQL trade simplicity for efficiency or flexibility. **Stakeholder questions:** Who are the clients? Latency target? Do we need push? Who owns the contract? What do partners already speak? **Checklist:** [ ] style per boundary justified [ ] contracts versioned [ ] auth per style [ ] retry and idempotency rules [ ] connection and payload cost estimated [ ] observability across styles.

## 15. Glossary
- **SOAP:** an older, strict message format based on XML.
- **WSDL:** the file that describes a SOAP service.
- **XSD:** the rules for how an XML document must look.
- **Envelope:** extra fields wrapped around the real data.
- **REST:** a style of API built on resources and the standard HTTP methods.
- **Resource:** a thing that an API or MCP server makes available.
- **GraphQL:** a query language in which the client chooses the fields.
- **Query, mutation, subscription:** the three GraphQL operations: read, change and listen.
- **gRPC:** fast calls between services with a strict contract.
- **Protocol Buffers:** the compact format and contract language that gRPC uses.
- **HTTP/2:** a version of HTTP that carries many requests on one connection.
- **WebSocket:** a connection that stays open so that both sides can send at any time.
- **Full duplex:** both sides can send at the same time.
- **SSE:** server-sent events: the server keeps sending updates over one HTTP connection.
- **Webhook:** another system calls your address when something happens.
- **Callback:** the other side calls you back with the result.
- **HMAC:** a signature made with a shared secret.
- **Idempotency key:** a unique value that lets the server recognise a repeated request.
- **CRDT:** a data type that several people can edit at once and that always merges.
- **Backend-for-frontend:** a small server made for one user interface; it also keeps tokens out of the browser.

## 16. Self-check questions and an exercise
1. Which style would you pick for an internal payment service called thousands of times a second, and why?
2. Why can GraphQL by itself not do real-time collaboration?
3. How does a webhook receiver know the call is genuine?
4. When is SSE better than WebSocket?
5. Why do browsers need a proxy for gRPC?
6. Name two reasons SOAP is still in use.

**Exercise.** Pick a style for each: a banking partner file API, a mobile social feed, live match scores, service-to-service stock checks, and 'order shipped' notices to a logistics partner. Draw the e-commerce diagram for your own domain.

**Answers.** 1) gRPC: binary, HTTP/2 multiplexing, typed contract, deadlines. 2) It is request/response; live updates need subscriptions and merge logic (OT/CRDT). 3) HMAC signature with a shared secret, a fresh timestamp and a unique event id. 4) One-way server push such as notifications or token streaming: simpler, works over plain HTTP, auto-reconnects. 5) Browsers cannot control HTTP/2 framing/trailers the way gRPC needs, so gRPC-Web or a gateway translates. 6) Mandated by banks/ERP/government and rich WS-* security and contracts. Exercise: bank → SOAP or SFTP/REST per partner; feed → GraphQL or REST; scores → WebSocket/SSE; stock checks → gRPC; shipping notice → webhook.

## 17. Further reading
- [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455) (WebSocket), [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (HTTP semantics), gRPC documentation ([grpc.io](https://grpc.io)), GraphQL specification ([spec.graphql.org](https://spec.graphql.org)), W3C SOAP 1.2 ([w3.org/TR/soap12](https://w3.org/TR/soap12)), Standard Webhooks ([standardwebhooks.com](https://standardwebhooks.com), verify)
- Microsoft: Azure SignalR Service and Web PubSub documentation (verify)

## 18. Gaps identified and filled
**Also covered:** SSE/polling, decision flow, security per style, cloud mapping, webhook signature/idempotency design, correction of the GraphQL real-time example, and a reference scenario combining all styles.

---
**Previous:** [REST vs GraphQL vs gRPC](09-REST-vs-GraphQL-vs-gRPC.md) · **Next:** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) · [Learning path](../LEARNING-PATH.md)
