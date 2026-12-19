# 04 Transports and request flow

> Information reflects December 2026. Sources: transports card (stdio, Streamable HTTP) and request-flow card (initialize, tools/list, tools/call). Spec 2026-07-28 changes are explained below (checked on modelcontextprotocol.io).

## 1. Title and learning goals
- Choose between stdio and Streamable HTTP.
- Follow a request end to end, in both the older and the 2026-07-28 models.
- Scale remote servers.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[02 Architecture](02-MCP-Architecture-Host-Client-Server.md); [System Design 03 Load balancing](../05%20System%20Design%20Concepts/03-Scalability-and-Load-Balancing.md).

## 4. Why
[From source] Transport decides deployment, security and scale. **[Added]** The 2026-07-28 revision made the protocol stateless so any instance can serve any request behind a plain load balancer.

## 5. What it is
**Plain language.** How messages travel: through a local process pipe, or over HTTP.
**Technical definition.** *stdio*: client launches the server as a subprocess; JSON-RPC over stdin/stdout. *Streamable HTTP*: single MCP endpoint; POST requests, optional SSE streaming for responses. The old HTTP+SSE transport is deprecated.

## 6. How it works
**Older flow (spec 2024-11-05 to 2025-11-25, as on the cards):**
1. `initialize` (versions, capabilities) → response → `notifications/initialized`.
2. `tools/list` → tool definitions.
3. `tools/call` → result.
Streamable HTTP could return an `Mcp-Session-Id` and keep a GET stream.

**Current flow (2026-07-28):**
1. No required handshake or session id. Each request includes `MCP-Protocol-Version`, and `_meta` with protocol version and client capabilities.
2. Servers implement `server/discover` to advertise versions, capabilities and identity.
3. Streamable HTTP POST requests carry headers `Mcp-Method` (and `Mcp-Name` for `tools/call`, `resources/read`, `prompts/get`) so gateways can route without parsing bodies.
4. Version mismatch returns HTTP 400 with an unsupported-version error.
5. If a server needs state, it mints an explicit handle from a tool and the model passes it back. Opaque state handles must never act as authentication.
6. The GET stream endpoint and SSE resumability were removed.
```
POST /mcp HTTP/1.1
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search_orders
```

![Animated diagram: 6. How it works](../images/16-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: 2026-07-28 (stateless)
    C->>S: server/discover
    S-->>C: versions, capabilities
    C->>S: POST tools/call (version + capabilities in _meta)
    S-->>C: result (JSON or SSE stream)
```

</details>

## 7. Need and when to use it
stdio: local, single-user tools (file system, dev tools). Streamable HTTP: shared, remote or enterprise servers.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Remote hosting | Container Apps, Functions (remote MCP), App Service | Lambda, ECS | Cloud Run | any HTTP host |
| Gateway | APIM (supports Streamable HTTP; legacy SSE deprecated in the spec; check APIM docs) | API Gateway (verify) | Apigee | Envoy |
| Load balancing | Front Door/App Gateway | ALB | LB | NGINX |

## 9. How to use it (hands-on, Azure first)
1. Local: configure the host with a command to start the server (stdio).
2. Remote: deploy the server to Container Apps with HTTPS ingress, min replicas 2.
3. Put APIM in front, route on `Mcp-Method`/`Mcp-Name` headers for policies (verify support).
4. Test with MCP Inspector against both spec versions if you support both.
5. Never write non-protocol output to stdout in stdio servers (logs go to stderr).
- AWS/GCP: same container hosting.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Client --> FD[Front Door] --> APIM[APIM policies by Mcp-Method] --> LB[Round-robin LB]
    LB --> I1[Server instance 1]
    LB --> I2[Server instance 2]
    I1 & I2 --> Store[(Shared state only if explicit handles)]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Stateless instances restart freely. |
| Security | HTTPS, origin checks, auth on every request. |
| Cost | Scale to demand. |
| Operations | Header-based routing and metrics. |
| Performance | No handshake round trip in the new model. |

## 12. Security, governance and cost
Validate `Origin` for HTTP servers; bind local servers to localhost only; authenticate each request; limit body size.

## 13. Common pitfalls and anti-patterns
- Printing logs to stdout on stdio servers (corrupts protocol).
- Depending on server-side session memory.
- Exposing a local HTTP server on all interfaces.
- Ignoring version negotiation.

## 14. Solution Architect decision lens
**Trade-offs:** local simplicity vs remote governance. **Ask:** Which spec versions do our clients speak? **Checklist:** [ ] transport chosen [ ] version support matrix [ ] auth per request [ ] LB tested.

## 15. Glossary
stdio; Streamable HTTP; SSE; session; `server/discover`; `_meta`; `Mcp-Method`; handle.

## 16. Self-check questions and an exercise
1. When use stdio?
2. What replaced the initialise handshake?
3. Why mirror JSON-RPC fields into headers?
**Exercise.** Plan migration of a server from sessions to stateless.
**Answers.** 1) Local single-user tools. 2) Per-request version/capabilities plus `server/discover`. 3) Let gateways route without parsing bodies. Exercise: remove session storage, use explicit handles, add discover, support old clients during transition.

## 17. Further reading
- modelcontextprotocol.io/specification/latest/basic/transports (checked).
- MCP blog post for release 2026-07-28 (blog.modelcontextprotocol.io, checked).

## 18. Gaps identified and filled
**[From source]** Transports and flow cards. **[Added]** Stateless revision, headers, migration plan.
