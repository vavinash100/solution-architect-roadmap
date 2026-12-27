# 14 Real-time communication: simplex, half-duplex, full-duplex, polling, SSE and WebSockets

**Step 92 of 219** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 3 h


> Information reflects December 2026. Written from stable platform knowledge and the load-balancing and messaging guidance reviewed earlier; Azure features, tiers, limits and CLI names marked "verify" were not web-checked this round. No prices or limits are stated: check current pricing and quotas. Extends [API architecture styles](../04%20APIs%20Identity%20and%20Security/10-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md).

## 1. Title and learning goals
- Explain simplex, half-duplex and full-duplex with everyday and network examples.
- Compare polling, long polling, Server-Sent Events (SSE), WebSockets and related options, and choose one.
- Design, secure and scale a real-time feature on Azure, with AWS and GCP equivalents.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[API architecture styles](../04%20APIs%20Identity%20and%20Security/10-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md); [Networking primer](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) helps.

## 4. Why
Chat, live dashboards, collaborative editing, trading screens, delivery tracking and LLM token streaming all need data to move *without the user refreshing*. The classic web model (client asks, server answers) cannot push. Choosing between polling, SSE and WebSockets decides cost, scale and complexity. 'Duplex' vocabulary also appears in interviews and exams.

## 5. What it is
**Communication directions (novice, with everyday examples).**
| Mode | Meaning | Everyday example | Network / software example |
|---|---|---|---|
| **Simplex** | One direction only, always | TV or radio broadcast, a keyboard to a computer | A sensor that only sends readings; an SSE feed once open (server to client) |
| **Half-duplex** | Both directions, but only one at a time | Walkie-talkie ('over') | Classic HTTP request then response; old Ethernet hubs; polling |
| **Full-duplex** | Both directions at the same time | A phone call | WebSocket; a TCP connection; gRPC bidirectional streaming over HTTP/2 |

![Animated diagram: 5. What it is](../images/06-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Simplex
        S1[Sender] -->|data| R1[Receiver]
    end
    subgraph HalfDuplex[Half-duplex]
        S2[A] -->|turn 1| R2[B]
        R2 -->|turn 2, not at the same time| S2
    end
    subgraph FullDuplex[Full-duplex]
        S3[A] <-->|both at once| R3[B]
    end
```

</details>
**Nuance:** TCP itself is full-duplex. HTTP/1.1 is *used* in a request-then-response (half-duplex-like) pattern. SSE is one-way from server to client after the initial request (simplex-like for data). WebSocket makes the web full-duplex.

**The real-time options.**
| Option | How it works | Direction | Connection | Browser support | Typical use |
|---|---|---|---|---|---|
| Short polling | Client asks every N seconds | Client pulls | New request each time | Everywhere | Low-frequency status checks |
| Long polling | Request held open until data or timeout, then repeated | Client pulls, server answers when ready | Repeated | Everywhere | Near-real-time where nothing else works |
| **SSE** (Server-Sent Events) | Client opens one HTTP request; server keeps it open and streams text events | Server → client (simplex-like) | Persistent HTTP | `EventSource` API in browsers | Notifications, feeds, dashboards, LLM streaming |
| **WebSocket** | HTTP upgrade then a persistent two-way channel | Full-duplex | Persistent TCP | All modern browsers | Chat, games, collaboration, trading |
| WebTransport | Streams and datagrams over HTTP/3 (QUIC) | Full-duplex | Persistent | Newer; check support (verify) | Low-latency media and games |
| WebRTC | Peer-to-peer audio, video, data | Full-duplex | Peer-to-peer | Browsers | Video calls |
| MQTT | Lightweight publish/subscribe protocol | Pub/sub both ways | Persistent | Via WebSocket or native clients | IoT devices |
| Webhook | Server calls your URL | Server → server | Per event | Not for browsers | System integration |

**SSE details.** The server replies with `Content-Type: text/event-stream` and keeps writing lines such as `data: ...` separated by blank lines. Browsers reconnect automatically and can send `Last-Event-ID` so the server resumes. It uses plain GET, works through most proxies, supports HTTP/2 multiplexing, is text only (UTF-8), and is one-way.

**WebSocket details.** The client sends an HTTP GET with `Upgrade: websocket` and a random `Sec-WebSocket-Key`; the server answers `101 Switching Protocols` with `Sec-WebSocket-Accept`. After that, small *frames* (text or binary) flow both ways, with ping/pong keep-alives and a close handshake. The URL scheme is `ws://` or, always in production, `wss://` (TLS). There is no automatic reconnect, no built-in message acknowledgement and no built-in 'rooms': you add these.

## 6. How it works
**1. Polling vs long polling vs SSE vs WebSocket on a timeline.**
![Animated diagram: 6. How it works](../images/06-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Short polling
    C->>S: any news?
    S-->>C: no
    C->>S: any news? (after N seconds)
    S-->>C: yes, data
    Note over C,S: Long polling
    C->>S: any news? (held open)
    S-->>C: data when it happens
    C->>S: any news? (immediately again)
    Note over C,S: SSE
    C->>S: GET /events (Accept: text/event-stream)
    S-->>C: event 1
    S-->>C: event 2 (same connection, no new request)
    Note over C,S: WebSocket
    C->>S: GET Upgrade: websocket
    S-->>C: 101 Switching Protocols
    C->>S: message A
    S-->>C: message B
    S-->>C: message C
```

</details>
**2. WebSocket lifecycle.**
![Animated diagram: 6. How it works](../images/06-14-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
stateDiagram-v2
    [*] --> Connecting: client sends HTTP Upgrade
    Connecting --> Open: 101 Switching Protocols
    Connecting --> Closed: rejected, 401 or 403
    Open --> Open: text or binary frames both ways, ping and pong
    Open --> Closing: close frame sent
    Closing --> Closed: close frame acknowledged
    Open --> Closed: network drop, client must reconnect
    Closed --> Connecting: reconnect with backoff and resume
```

</details>
**3. Scaling problem and the backplane.** One server holds each socket in its memory. User A on server 1 cannot reach user B on server 2 unless servers share messages.
![Animated diagram: 6. How it works](../images/06-14-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U1[User A] --> LB[Load balancer: WebSocket aware]
    U2[User B] --> LB
    LB --> S1[App server 1 holds A's socket]
    LB --> S2[App server 2 holds B's socket]
    S1 <--> BP[Backplane: Redis pub/sub, Service Bus, or managed service]
    S2 <--> BP
```

</details>
Two ways out: run a backplane (Redis pub/sub, or Azure SignalR Service which holds the connections for you), or use a managed real-time service such as Azure Web PubSub so your servers do not hold sockets at all.

**4. Managed real-time on Azure.**
![Animated diagram: 6. How it works](../images/06-14-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Clients[Browsers and mobile apps] <-->|WebSocket, SSE or long polling fallback| SR[Azure SignalR Service or Web PubSub]
    SR <-->|upstream events and REST publish| App[App Service or Container Apps backend]
    App --> Bus[Event Grid or Service Bus for business events]
    Bus --> App
```

</details>
**5. Choosing (decision flow).**
![Animated diagram: 6. How it works](../images/06-14-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Need live updates] --> Q1{Does the client need to send frequent messages back?}
    Q1 -->|yes| Q2{Browser or app, not device telemetry?}
    Q2 -->|yes| WS[WebSocket via SignalR or Web PubSub]
    Q2 -->|constrained IoT device| MQ[MQTT: Event Grid MQTT broker, IoT Hub]
    Q1 -->|no, server mostly pushes| Q3{Updates often, under about a minute apart?}
    Q3 -->|yes| SSE[SSE]
    Q3 -->|no, rare| PO[Short polling or push notification]
    SSE --> Q4{Strict proxy blocks streaming?}
    Q4 -->|yes| LP[Long polling fallback]
```

</details>
**6. LLM streaming example (SSE).**
![Animated diagram: 6. How it works](../images/06-14-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as App API
    participant M as Model endpoint
    B->>A: POST /chat (or GET stream)
    A->>M: request with stream enabled
    M-->>A: token chunk 1
    A-->>B: data: chunk 1
    M-->>A: token chunk 2
    A-->>B: data: chunk 2
    M-->>A: done
    A-->>B: data: [DONE] then close
```

</details>

## 7. Need and when to use it
| Use | When | Avoid |
|---|---|---|
| Short polling | Updates every minute or slower; simplest code | High frequency (wasteful requests) |
| Long polling | Legacy environments; fallback | Large scale if SSE/WebSocket available |
| **SSE** | One-way push to browsers: notifications, progress, dashboards, LLM tokens; wants auto-reconnect and HTTP simplicity | Client must send frequent messages; binary data |
| **WebSocket** | Two-way, low latency, frequent messages: chat, collaboration, games, trading, live cursors | One-way feeds (SSE is simpler); rare updates |
| Webhook | Server-to-server events | Browsers |
| MQTT | Thousands of small devices, unreliable networks | Browser apps only |

**Practical rules.** Start with SSE for one-way and WebSocket for two-way. Add a managed service before building your own backplane. Always design reconnection, resume and message ids, because connections *will* drop. Treat each open connection as a cost and capacity unit.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed WebSocket / real-time hub | Azure SignalR Service, Azure Web PubSub | API Gateway WebSocket APIs, AppSync subscriptions, IoT Core (MQTT over WebSocket) | Firebase Realtime Database or Firestore listeners; Cloud Run WebSockets | Pusher, Ably, Socket.IO, PubNub |
| Application framework | ASP.NET Core SignalR (Hubs; WebSocket, SSE, long polling fallback) | Amplify/AppSync clients | Firebase SDKs | Socket.IO, ws, Spring WebFlux, Phoenix Channels |
| SSE hosting | App Service, Container Apps, Functions (streaming responses, verify), API Management streaming (verify) | ALB, Lambda response streaming (verify) | Cloud Run streaming | NGINX (disable buffering), Envoy |
| Layer 7 support for WebSocket | Application Gateway, Front Door and Container Apps ingress support WebSocket (verify settings and timeouts) | ALB and CloudFront support WebSocket | Global external Application Load Balancer supports WebSocket | NGINX, HAProxy, Envoy |
| Pub/sub backplane | Azure Managed Redis pub/sub, Service Bus, Event Grid | ElastiCache pub/sub, SNS | Memorystore, Pub/Sub | Redis, NATS, Kafka |
| IoT messaging | Event Grid MQTT broker, IoT Hub | IoT Core | (Cloud IoT Core retired; use partner or Pub/Sub, verify) | Mosquitto, EMQX, HiveMQ |

**Choose Azure** for .NET and SignalR (easiest), or Web PubSub for any language and protocol-level control; both remove the sticky-session and backplane burden. **Choose AWS** if the app is built around API Gateway/AppSync. **Choose GCP** for Firebase-style client-database sync. Keep the message format (JSON events with ids and types) independent of the transport.

## 9. How to use it (hands-on, Azure first)
1. **SSE in 10 lines:** create an endpoint returning `text/event-stream` that writes `data: tick N` every second; open it with `new EventSource('/events')` in a browser; kill the server and watch it reconnect.
2. **WebSocket echo:** create a small ASP.NET Core SignalR hub (or Node `ws` server) that broadcasts every message to all clients; open two browser tabs.
3. **Managed service:** create Azure SignalR Service (Free tier for labs, check current availability), connect the app, and scale the app to two instances: confirm messages still reach both tabs.
4. **Reconnection:** add exponential backoff with jitter on the client; include a `lastEventId`; on reconnect, fetch missed messages from a store.
5. **Auth:** authenticate before connecting (cookie or short-lived token from [Tokens: access, ID, refresh and silent authentication](../04%20APIs%20Identity%20and%20Security/12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md)); check `Origin`; avoid long-lived tokens in URLs because they leak into logs; re-check authorisation when the token expires.
6. **Behind a gateway:** place the app behind Application Gateway or Front Door and verify the WebSocket path and idle timeouts (verify defaults; send ping frames).
7. **Load test** 1,000 simulated connections (for example k6 or Artillery) and note memory per connection.
- AWS: API Gateway WebSocket API + Lambda. GCP: Cloud Run + Firestore listeners.

## 10. Architecture patterns and a reference scenario
**Reference scenario: live order tracking and chat.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-14-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Cust[Customer app] <-->|WebSocket| SR[Azure SignalR Service]
    Driver[Driver app] -->|location every 5 s| API[Container Apps API]
    API --> EH[Event Hubs: location stream]
    EH --> Proc[Stream processor]
    Proc -->|publish update to the order's group| SR
    SR -->|push| Cust
    Cust -->|chat message| SR --> Chat[Chat service] --> DB[(Cosmos DB history)]
    Notify[Notification service] -->|SSE: status feed to web dashboard| Dash[Ops dashboard]
```

</details>
Patterns: *publish/subscribe with groups (rooms)*, *backplane*, *fan-out on write*, *presence tracking*, *resume with last-event id*, *separate real-time channel from the system of record*, *graceful degradation to polling*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Reconnect with backoff, resume from last id, health checks that drain connections on deploy, fallbacks to polling. |
| Security | TLS only (`wss`), authenticate on connect, authorise each message, rate-limit senders, validate message size and schema, check Origin. |
| Cost Optimization | Cost scales with concurrent connections and message volume, not requests: right-size units, close idle connections, batch updates; check current pricing. |
| Operational Excellence | Metrics: connections, message rates, reconnect rate, latency; alerts on drops; load tests before launch. |
| Performance Efficiency | Binary frames or compact JSON, batching, server-side filtering, regional placement near users. |

## 12. Security, governance and cost
Never trust client messages; cap sizes and rates; validate JSON; authorise group joins; avoid secrets in query strings; set idle timeouts and ping/pong; protect against cross-site WebSocket hijacking by checking `Origin` and not relying only on cookies; log connection events and audit message abuse; apply data-protection rules to chat history.

## 13. Common pitfalls and anti-patterns
- Choosing WebSocket for a one-way feed.
- Sticky sessions without a backplane (messages lost between servers).
- Proxies or load balancers closing idle connections (no heartbeat).
- No reconnect or resume logic.
- Authenticating once at connect and never again.
- Buffering enabled in the reverse proxy, which breaks SSE streaming.
- Running thousands of sockets on a tiny App Service plan.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity vs interactivity: SSE is simplest for pushing; WebSocket is needed for true two-way; managed services trade cost for operational relief. **Stakeholder questions:** Who sends data, how often, how large? How many concurrent users? What is acceptable delay and message loss? What happens on disconnect? Which gateways sit in the path? **Checklist:** [ ] direction and frequency known [ ] transport chosen with reason [ ] reconnect and resume [ ] auth and origin checks [ ] backplane or managed service [ ] load tested [ ] connection cost estimated.

## 15. Glossary
- **Simplex:** data flows in one direction only.
- **Half-duplex:** both sides can send, but only one at a time.
- **Full-duplex:** both sides can send at the same time.
- **Polling:** asking again and again.
- **Long polling:** asking once, while the server waits until it has news.
- **SSE:** server-sent events: the server keeps sending updates over one HTTP connection.
- **EventSource:** the browser feature that receives server-sent events.
- **WebSocket:** a connection that stays open so that both sides can send at any time.
- **Frame:** one piece of data on a WebSocket.
- **Upgrade handshake:** the request that turns HTTP into a WebSocket.
- **Ping/pong:** small messages that check whether a connection still lives.
- **Backplane:** passes messages between servers, so that all clients receive them.
- **Fan-out:** one message leads to many pieces of work.
- **Presence:** knowing who is online.
- **Heartbeat:** a regular "I am alive" message.
- **Backoff with jitter:** waiting longer each time, with some randomness.
- **MQTT:** a light protocol for devices.
- **WebTransport:** a newer way to send streams over HTTP/3.
- **WebRTC:** direct audio, video and data between browsers.
- **Sticky session:** a visitor always returns to the same server.

## 16. Self-check questions and an exercise
1. Give one example each of simplex, half-duplex and full-duplex communication.
2. Why is SSE called simplex-like and WebSocket full-duplex?
3. When is SSE a better choice than WebSocket?
4. What breaks when you scale WebSocket servers to two instances, and how do you fix it?
5. Why do idle WebSocket connections drop behind gateways?
6. How would you stream LLM tokens to a browser?

**Exercise.** Design the real-time layer for a stock dashboard (prices push to 50,000 viewers; 500 traders send orders). Pick transports, draw the architecture, state the auth, scaling and failure behaviour.

**Answers.** 1) Radio broadcast / walkie-talkie / phone call. 2) SSE sends data only server → client after one request; WebSocket carries independent messages both ways at the same time. 3) One-way push to browsers: simpler, auto-reconnect, plain HTTP, proxy-friendly. 4) A message published on server 1 never reaches sockets on server 2; add a backplane (Redis pub/sub) or a managed service (SignalR, Web PubSub). 5) Intermediaries enforce idle timeouts; send periodic pings. 6) SSE with streamed chunks, proxy buffering off. Exercise: viewers on SSE or Web PubSub fan-out (one-way, large audience); traders on WebSocket with token auth and per-message authorisation; orders also persisted via Service Bus for reliability; scale by units; reconnect with last-event id.

## 17. Further reading
- WHATWG HTML Living Standard: Server-sent events ([html.spec.whatwg.org](https://html.spec.whatwg.org), verify)
- [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455) (WebSocket), [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (HTTP semantics), MDN Web Docs on EventSource and WebSocket ([developer.mozilla.org](https://developer.mozilla.org), verify)
- Microsoft: Azure SignalR Service and Web PubSub documentation (learn.microsoft.com, verify)

## 18. Gaps identified and filled
**Also covered:** simplex/half/full-duplex vocabulary, SSE, polling, WebTransport, WebRTC, MQTT, scaling backplane, managed Azure services, auth, reconnect design and load testing.

---
**Previous:** [Traffic management, gateways and networking primer](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) · **Next:** [Microservices on App Service: Application Gateway, Front Door, APIM and service-to-service auth](15-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md) · [Learning path](../LEARNING-PATH.md)
