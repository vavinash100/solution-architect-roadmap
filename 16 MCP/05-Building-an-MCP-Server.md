# 05 Building an MCP server

> Information reflects December 2026. Source: "building a server" card. SDK APIs change quickly; the code below is a sketch and must be checked against the current SDK documentation (verify).

## 1. Title and learning goals
- Build a small MCP server with an official SDK.
- Expose a REST API as an MCP server through Azure API Management.
- Test and deploy it.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[03 Tools, resources, prompts](03-Tools-Resources-and-Prompts.md), [04 Transports](04-Transports-and-Request-Flow.md).

## 4. Why
[From source] Building a server is mostly describing capabilities and implementing handlers. **[Added]** The hard parts are narrow scope, validation and security, not protocol plumbing.

## 5. What it is
**Plain language.** A small program that lists a few tools and does the work when asked.
**Technical definition.** An MCP server implemented with an SDK that registers tools/resources/prompts, handles JSON-RPC, and speaks stdio or Streamable HTTP.

## 6. How it works
1. Choose scope: 3–10 well-described tools for one domain.
2. Define input schemas; implement handlers calling your existing service code.
3. Return concise, structured results; map errors to tool errors.
4. Pick the transport; add authentication for remote servers.
5. Test with MCP Inspector; add unit tests for handlers.
6. Deploy and register in a catalogue.

![Animated diagram: 6. How it works](../images/16-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[Define tools + schemas] --> Impl[Implement handlers: validate, authorise, call API]
    Impl --> Test[Inspector + unit tests]
    Test --> Deploy[Container Apps / APIM] --> Cat[API Center registry]
```

</details>

## 7. Need and when to use it
Build a server when you own a capability that agents need. **Reuse APIM's REST-to-MCP feature** when a REST API already exists. **Avoid** wrapping databases directly.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Hand-coded server | Functions, Container Apps, App Service (SDKs: C#, Python, TypeScript) | Lambda, ECS | Cloud Run | any |
| No-code from REST | APIM: expose REST API as MCP server (tools only; Basic/Standard/Premium and v2 tiers; check current tier support) | AgentCore gateway (verify) | Apigee (verify) | OpenAPI-to-MCP generators (verify) |
| Existing MCP server proxy | APIM "expose existing MCP server" | n/a (verify) | n/a (verify) | Envoy-based gateways |
| Registry | Azure API Center | n/a | n/a | MCP registry (verify) |

## 9. How to use it (hands-on, Azure first)
1. TypeScript sketch (verify against current SDK):
```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
const server = new McpServer({ name: "orders", version: "1.0.0" });
server.tool("get_order_status", "Get status of one order (read-only).",
  { orderId: z.string().regex(/^[A-Z0-9-]{6,20}$/) },
  async ({ orderId }) => ({ content: [{ type: "text", text: JSON.stringify(await ordersApi.status(orderId)) }] }));
// connect a transport (stdio or Streamable HTTP) per SDK docs
```
2. Test: `npx @modelcontextprotocol/inspector node build/index.js`.
3. APIM path: portal → APIs → MCP Servers → Create → "Expose an API as an MCP server", choose operations, add policies (auth, rate limit).
4. Deploy container to Container Apps; protect with Entra ID; restrict network.
5. Register in API Center.
- AWS: Lambda with HTTP function URL behind auth. GCP: Cloud Run with IAM.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Agent --> APIM[APIM MCP server: auth, limits]
    APIM --> OrdersAPI[Orders REST API]
    Agent --> Custom[Custom MCP server on Container Apps] --> DB[(Read replica)]
    APIM --> AC[API Center catalogue]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Timeouts, retries, idempotent tools. |
| Security | Validation, authN/Z, least privilege. |
| Cost | Small instances; scale-to-zero for rarely used servers. |
| Operations | Versioned schemas; logs. |
| Performance | Cache read tool results where safe. |

## 12. Security, governance and cost
Use user-delegated tokens to downstream APIs (not a shared admin key); log every call with user and tool; review third-party SDK versions.

## 13. Common pitfalls and anti-patterns
- Shared admin credential for all callers.
- Tools that accept free-form SQL/shell.
- Huge responses.
- Logs written to stdout in stdio servers.

## 14. Solution Architect decision lens
**Trade-offs:** hand-built control vs APIM speed. **Ask:** Who calls it? What identity reaches the backend? **Checklist:** [ ] scope [ ] schemas [ ] auth [ ] tests [ ] catalogue [ ] monitoring.

## 15. Glossary
SDK; handler; schema (zod/JSON Schema); Inspector; registry; delegated token; scale to zero.

## 16. Self-check questions and an exercise
1. Why keep tools narrow?
2. What identity should backend calls use?
3. What can APIM expose?
**Exercise.** Build a `get_order_status` tool and test with Inspector.
**Answers.** 1) Safer and clearer for models. 2) The end user's delegated identity. 3) REST API operations as tools (resources and prompts are not supported, checked). Exercise: implement, validate the pattern, return JSON text.

## 17. Further reading
- modelcontextprotocol.io docs: build a server (verify).
- Microsoft Learn: Expose REST API in API Management as an MCP server (checked).

## 18. Gaps identified and filled
**[From source]** Build card. **[Added]** APIM route, user-delegated identity, catalogue.
