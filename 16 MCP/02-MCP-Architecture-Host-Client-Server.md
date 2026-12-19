# 02 MCP architecture: host, client, server

> Information reflects December 2026 (spec 2026-07-28). Source: MCP architecture card (host/client/server, JSON-RPC 2.0).

## 1. Title and learning goals
- Distinguish host, client and server roles.
- Explain JSON-RPC message types.
- Know where trust boundaries sit.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01 What is MCP](01-What-is-MCP.md).

## 4. Why
[From source] Clear roles keep responsibilities separate: the host owns the user experience and consent; servers own capabilities. **[Added]** Mixing the roles is how confused-deputy flaws appear.

## 5. What it is
**Plain language.** The AI app (host) manages connections (clients); each connection talks to one server.
**Technical definition.** *Host*: the application with the model and UI. *Client*: connector inside the host, one per server. *Server*: program exposing capabilities. Messages follow JSON-RPC 2.0: requests (with `id`), responses, notifications.

## 6. How it works
1. Host starts or connects to servers via a client for each.
2. Client discovers server capabilities.
3. Model proposes a tool call; host applies policy and consent.
4. Client sends a JSON-RPC request; server replies with result or error.
Example request (spec 2026-07-28 style: each request carries protocol version and capabilities in `_meta`; verify exact fields):
```json
{ "jsonrpc": "2.0", "id": 7, "method": "tools/call",
  "params": { "name": "search_orders", "arguments": { "status": "paid" } } }
```
**Source difference.** Cards describe an `initialize` handshake followed by `tools/list`. The 2026-07-28 revision removed protocol-level sessions and the required handshake; servers advertise versions and capabilities through `server/discover`, and every request carries the protocol version. Earlier spec versions (2025-03-26 to 2025-11-25) still use initialise, so clients must handle both.

![Animated diagram: 6. How it works](../images/16-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Host[AI application: host]
      LLM[Model]
      C1[Client 1]
      C2[Client 2]
    end
    C1 <-->|JSON-RPC| S1[Server: Orders]
    C2 <-->|JSON-RPC| S2[Server: Files]
    LLM <--> C1 & C2
```

</details>

## 7. Need and when to use it
Understand before designing servers or choosing gateways. A gateway sits between clients and servers; it does not change the model.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Host applications | VS Code/GitHub Copilot, Copilot Studio, Foundry agents | Q Developer, Bedrock agents | Gemini tools | Claude, many IDEs |
| SDKs | C#, TypeScript, Python, Go (official) | same | same | Java, Kotlin, Rust, others |
| Gateway | APIM | API Gateway/AgentCore (verify) | Apigee | custom proxies |

## 9. How to use it (hands-on, Azure first)
1. Run MCP Inspector against a sample server; inspect raw messages.
2. Log JSON-RPC traffic in a dev client to see requests/responses.
3. Write down which parts your host enforces (consent, allow-lists).
- AWS/GCP: same protocol.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host + Model
    participant C as Client
    participant S as Server
    U->>H: "Show unpaid orders"
    H->>H: model proposes tool call
    H->>U: consent / policy check
    H->>C: call search_orders
    C->>S: tools/call
    S-->>C: result
    C-->>H: result into context
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Per-server timeouts and isolation. |
| Security | Consent and least privilege at the host. |
| Cost | Tool output size affects tokens. |
| Operations | Trace ids across host and server. |
| Performance | Stateless servers scale horizontally (2026-07-28). |

## 12. Security, governance and cost
Treat each server as a separate trust domain; allow-list servers; sandbox local ones.

## 13. Common pitfalls and anti-patterns
- Assuming protocol version is fixed.
- Server trusting host-provided identity without verification.
- One client multiplexed across unrelated servers.

## 14. Solution Architect decision lens
**Trade-offs:** richer hosts vs simpler servers. **Ask:** Which spec versions must we support? **Checklist:** [ ] roles documented [ ] version strategy [ ] consent flow [ ] tracing.

## 15. Glossary
Host; client; server; JSON-RPC; notification; capability; `server/discover`; `_meta`.

## 16. Self-check questions and an exercise
1. How many servers does a client talk to?
2. Who enforces user consent?
3. What changed in 2026-07-28?
**Exercise.** Draw the roles for an IDE with two servers.
**Answers.** 1) One. 2) The host. 3) Stateless protocol: no required handshake or session id; `server/discover`. Exercise: IDE=host, two clients, two servers.

## 17. Further reading
- modelcontextprotocol.io/specification (latest).
- MCP 2026-07-28 changelog (checked).

## 18. Gaps identified and filled
**[From source]** Architecture card. **[Added]** 2026-07-28 differences, trust domains.
