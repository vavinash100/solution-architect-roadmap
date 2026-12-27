# 12 Building an MCP server

**Step 156 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. SDK APIs change quickly; the code below is a sketch and must be checked against the current SDK documentation (verify).

## 1. Title and learning goals
- Build a small MCP server with an official SDK.
- Expose a REST API as an MCP server through Azure API Management.
- Test and deploy it.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Tools, resources, prompts](10-Tools-Resources-and-Prompts.md), [Transports](11-Transports-and-Request-Flow.md).

## 4. Why
Building a server is mostly describing capabilities and implementing handlers. The hard parts are narrow scope, validation and security, not protocol plumbing.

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

![Animated: Building a server: five moves](../images/10-12-1.svg)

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
1. Python SDK v2 (speaks 2026-07-28; `FastMCP` from v1 is now `MCPServer`). Sketch: check against the current SDK documentation (verify).
```python
from mcp.server import MCPServer

mcp = MCPServer("orders")

@mcp.tool()
def get_order_status(order_id: str) -> dict:
    """Get the status of one order by id. Read-only."""
    # validate the id and authorise the signed-in user before calling the API
    return orders_api.status(order_id)   # your existing service code

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```
TypeScript v2 ships as separate `@modelcontextprotocol/server` and `@modelcontextprotocol/client` packages (verify).

2. Test with MCP Inspector: `npx @modelcontextprotocol/inspector` (verify that your Inspector version supports 2026-07-28).
3. APIM path: portal → APIs → MCP Servers → Create → "Expose an API as an MCP server", choose operations, add policies (auth, rate limit).
4. Deploy container to Container Apps; protect with Entra ID; restrict network.
5. Register in API Center.
- AWS: Lambda with HTTP function URL behind auth. GCP: Cloud Run with IAM.

## 10. Architecture patterns and a reference scenario
![Animated: Two ways to get an MCP server on Azure](../images/10-12-2.svg)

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
- **SDK:** software development kit: the tools and libraries for building something.
- **Handler:** the function that answers a request.
- **Schema (zod/JSON Schema):** the description of the inputs that a tool accepts.
- **Inspector:** a tool for trying out an MCP server.
- **Registry:** the place where images are stored.
- **Delegated token:** a token used on behalf of a signed-in user.
- **Scale to zero:** no running copies, and no compute cost, when nobody uses it.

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
**Also covered:** APIM route, user-delegated identity, catalogue.

---
**Previous:** [Transports and request flow](11-Transports-and-Request-Flow.md) · **Next:** [MCP security](13-MCP-Security.md) · [Learning path](../LEARNING-PATH.md)
