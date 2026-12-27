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

**Analogy.** A counter in a government office. The employee behind the window has a short list of services on the wall. You say what you want, they check your identity card, go into the archive themselves, and bring you **one** sheet. They never let you walk into the archive.

## 6. How it works
1. Choose scope: 3–10 well-described tools for one domain.
2. Define input schemas; implement handlers calling your existing service code.
3. Return concise, structured results; map errors to tool errors.
4. Pick the transport; add authentication for remote servers.
5. Test with MCP Inspector; add unit tests for handlers.
6. Deploy and register in a catalogue.

![Animated: Building a server: five moves](../images/10-12-1.svg)

### Walk through it: the inside of one tool
The SDK handles the protocol. **Your** work is what happens inside the function. The order matters:
```python
import re

ORDERS = {"A-1001": {"owner": "asha", "status": "shipped", "card": "****1111"}}


def get_order_status(order_id: str, signed_in_user: str) -> dict:
    if not re.fullmatch(r"[A-Z]-\d{4}", order_id):          # 1. is the input in the right form?
        return {"error": "order_id must look like A-1001"}
    order = ORDERS.get(order_id)
    if order is None or order["owner"] != signed_in_user:   # 2. may this person see it?
        return {"error": f"no order {order_id} for you"}
    return {"order_id": order_id, "status": order["status"]}  # 3. only what is needed


print(get_order_status("A-1001", "asha"))
print(get_order_status("A-1001", "ravi"))
print(get_order_status("1001", "asha"))
```
```text
{'order_id': 'A-1001', 'status': 'shipped'}
{'error': 'no order A-1001 for you'}
{'error': 'order_id must look like A-1001'}
```
Ravi gets the same answer whether the order does not exist or is not his. The card number is never returned, because nobody asked for it.

**Test this function without MCP and without a model.** It is normal code. Only then connect it, and try it in the Inspector.

**Local or remote?**

| | Local (stdio) | Remote (HTTP) |
|---|---|---|
| Runs | On the user's computer | On a server |
| Good for | A developer's own tools | A team or customers |
| Sign-in | The rights of the user's computer | OAuth, checked at every call |
| Updates | Everyone installs by themselves | Once, for all |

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

### Worked failure walkthrough: the server that said nothing
1. **What happened.** The new server worked on its own. Connected to an application, it gave only "connection failed".
2. **Why.** A developer had added `print("server started")`. With **stdio**, everything on the standard output is read as a protocol message. This line is not one, so the conversation broke.
3. **Fix.** Write logs to the *error* output: `print("server started", file=sys.stderr)`, or use the logging module.
4. **Prevent.** A test that starts the server as a real client does, and asks for the list of tools.

**A second failure: 4 MB in one answer.** `list_products` returned all 12,000 products. The model's context was full, and it forgot the question. **Fix:** at most 20 results, only three fields each, and a note: "There are 11,980 more. Use a filter."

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
- [modelcontextprotocol.io](https://modelcontextprotocol.io) docs: build a server (verify).
- Microsoft Learn: Expose REST API in API Management as an MCP server (checked).
- [Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server) (official guide, verify).

## 18. Gaps identified and filled
**Also covered:** APIM route, user-delegated identity, catalogue.

---
**Previous:** [Transports and request flow](11-Transports-and-Request-Flow.md) · **Next:** [MCP security](13-MCP-Security.md) · [Learning path](../LEARNING-PATH.md)
