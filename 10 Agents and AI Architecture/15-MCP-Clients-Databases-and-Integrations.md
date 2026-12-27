# 15 MCP clients, databases, file systems and integrations

**Step 171 of 219** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. The notes follow the older handshake-based protocol; see [Transports and request flow](12-Transports-and-Request-Flow.md) for spec 2026-07-28. Azure first.

## 1. Title and learning goals
- Build a minimal MCP client.
- Integrate MCP with LangChain/LangGraph or direct HTTP.
- Expose databases and file systems safely through MCP.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[MCP documents](../TOPICS.md#mcp); [LangChain](06-LangChain-Essentials.md).

## 4. Why
Typical MCP client examples show a simple Python client, tool discovery, LangChain integration, database and file-system servers. Database and file-system servers are the highest-risk MCP servers; they need least privilege and read-only defaults.

## 5. What it is
**Plain language.** The client is the part inside the AI app that connects to MCP servers, lists their tools and calls them; database and file servers let the model read your data.
**Technical definition.** An MCP client connects over stdio or Streamable HTTP, discovers capabilities (`tools/list`, `resources/list`; in spec 2026-07-28 `server/discover`), and invokes `tools/call`. Servers wrap data sources: SQL queries, file reads, APIs.

**Analogy.** An interpreter between two people who speak different languages. The model says what it wants. The client translates this into a call, waits for the answer, and translates it back. The interpreter does not decide what is said, but may refuse to translate a threat.

## 6. How it works
![Animated: A client turns server tools into model tools](../images/10-15-1.svg)
1. Client connects and discovers tools (name, description, JSON schema).
2. Tools are converted to the model's tool format.
3. Model chooses a tool; client sends `tools/call` with arguments.
4. Server validates, executes, returns content.
5. Result goes back into the model context.
Example request: `{"jsonrpc":"2.0","id":1,"method":"tools/list"}`. Under 2026-07-28 these requests carry protocol version and capabilities per request and need `Mcp-Method` headers over HTTP.

### Walk through it: give a database to an assistant, safely
The support team wants to ask questions about orders. Here are four layers. If one fails, the next one holds:

1. **A view** with only the columns that are needed. No email address, no card.
```sql
CREATE VIEW support_orders AS
  SELECT id, customer_id, status, order_date FROM orders;
```
2. **An account that can only read,** and only this view.
```sql
CREATE USER 'mcp_support'@'%' IDENTIFIED BY '<strong-password>';
GRANT SELECT ON shop.support_orders TO 'mcp_support'@'%';
```
3. **Tools with a clear purpose:** `get_order_status(order_id)` and `list_recent_orders(days)`. The value is sent separately from the command, never built into the text.
4. **Limits:** at most 50 rows, at most 5 seconds.

**"But I want to ask free questions!"** Then give the assistant a **copy** of the data without personal details, on another server, with a time limit. Never the live system.

**The same for files:** one folder, read-only, and check the real path *after* it is resolved, so that `../../secrets` leads nowhere.

## 7. Need and when to use it
Use MCP when several apps/agents need the same tool or data connection. **Do not** expose a database with arbitrary SQL write access, or an unrestricted file system.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Tool integration | MCP via APIM, Copilot Studio connectors | MCP, Bedrock action groups | MCP, Vertex AI extensions | MCP SDKs, LangChain MCP adapters (verify) |
| Database access | Azure MCP server for Azure resources (verify), custom server with read-only role | custom server, RDS Data API | custom server, BigQuery tools | community DB servers (review first) |
| Gateway | API Management | API Gateway | Apigee | Envoy-based gateways |

Prefer curated, reviewed servers; for databases write a small custom server with fixed, parameterised queries instead of a generic SQL tool.

## 9. How to use it (hands-on, Azure first)
1. Minimal client (Python SDK v2 sketch for a Streamable HTTP server, verify against current docs):
```python
import asyncio
from mcp import Client

async def main():
    async with Client("http://localhost:8000/mcp") as client:
        tools = await client.list_tools()
        out = await client.call_tool("get_order_status", {"order_id": "A-1001"})
        print(out.structured_content)

asyncio.run(main())
```
No `initialize()` call is needed with modern servers. For servers that still use the handshake, the v2 client has a legacy mode (verify).
2. Database server: create a **read-only** database user limited to specific views; expose named tools (`get_order_status`, `list_recent_orders`) with parameterised SQL.
3. File-system server: allow-list one folder, read-only, deny path traversal (`..`), cap file size.
4. Connect through a LangChain/LangGraph MCP adapter or direct HTTP (verify package names).
5. Log tool calls with user identity.

## 10. Architecture patterns and a reference scenario
![Animated: Exposing data safely](../images/10-15-2.svg)
Scenario: support agent reads order status through a view-based tool; refunds go through a separate approval-gated tool.

### Worked failure walkthrough: a harmless question stopped the shop
1. **What happened.** The assistant had a tool for free SQL, "but read-only, so nothing can happen". Someone asked: "Which customers bought similar things?"
2. **The model** wrote a query that compared every order with every other. With 2 million orders, that is 4 trillion comparisons.
3. **Signal.** The website became slow at 11:20. The database was at 100 percent, because of one single query.
4. **Contain.** End the query by hand.
5. **Fix.** The assistant works on a replica, with a time limit of 5 seconds, set in the **database**.
6. **Prevent.** "Read-only" protects the data, but not the **availability**. Ask both questions for each tool: what can it change, and what can it use up?

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Timeouts and retries; stateless servers scale horizontally. |
| Security | Least privilege, allow-lists, validation ([MCP security](14-MCP-Security.md)). |
| Cost Optimization | Limit result sizes; cache read tools. |
| Operational Excellence | Catalogue servers in API Center; monitor calls. |
| Performance Efficiency | Fixed queries use indexes. |

## 12. Security, governance and cost
SQL injection and path traversal are the classic failures; return minimal columns; mask personal data; separate read and write tools.

## 13. Common pitfalls and anti-patterns
- Generic `run_sql` tool.
- Server using an admin connection string.
- Mounting the whole disk.
- Relying on the old initialize flow in new code without checking the spec version.

## 14. Solution Architect decision lens
**Trade-offs:** flexibility vs safety. **Stakeholder questions:** Which data may the model see? Who is accountable for write actions? **Checklist:** [ ] read-only default [ ] named queries [ ] allow-lists [ ] identity [ ] logging.

## 15. Glossary
- **MCP client:** the part that connects an application to an MCP server.
- **Host:** the AI application that the user sees.
- **Tool discovery:** asking a server which tools it has.
- **stdio:** talking to a local program through its standard input and output.
- **Streamable HTTP:** the HTTP way of talking to an MCP server.
- **JSON-RPC:** a simple format for calling functions with JSON.
- **Allow-list:** only what is on the list is permitted.
- **Path traversal:** using `../` to leave the allowed folder.
- **Parameterised query:** a query in which values are sent apart from the command.

## 16. Self-check questions and an exercise
1. Why not expose raw SQL?
2. What does a client do with `tools/list`?
3. How restrict a file-system server?

**Exercise.** Define three named tools for a customer database and their SQL parameters.

**Answers.** 1) Injection and excess data access. 2) Converts server tools into model-callable tools. 3) Allow-listed folder, read-only, size limits, no traversal. Exercise: `get_customer(id)`, `list_orders(customer_id, limit<=50)`, `order_status(order_id)`; each parameterised over a read-only view.

## 17. Further reading
- [modelcontextprotocol.io](https://modelcontextprotocol.io) (verify)
- Microsoft MCP security guide ([microsoft.github.io/mcp-azure-security-guide](https://microsoft.github.io/mcp-azure-security-guide))
- [Model Context Protocol: clients](https://modelcontextprotocol.io/docs/learn/client-concepts) (verify).

## 18. Gaps identified and filled
**Also covered:** spec update, read-only design, gateway pattern.

---
**Previous:** [MCP security](14-MCP-Security.md) · **Next:** [The Agent-to-Agent protocol (A2A)](16-Agent-to-Agent-Protocol-A2A.md) · [Learning path](../LEARNING-PATH.md)
