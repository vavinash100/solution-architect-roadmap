# 07 MCP clients, databases, file systems and integrations

> Information reflects December 2026. Source: your `MCP.pdf` study notes (20 pages: intro, architecture, components, flow, client in Python, advanced features, integration, databases, file system) tagged **[From source]**; additions **[Added]**. The notes follow the older handshake-based protocol; see [04](04-Transports-and-Request-Flow.md) for spec 2026-07-28. Azure first.

## 1. Title and learning goals
- Build a minimal MCP client.
- Integrate MCP with LangChain/LangGraph or direct HTTP.
- Expose databases and file systems safely through MCP.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[01–06 MCP](README.md); [Agentic AI 03 LangChain](../18%20Agentic%20AI%20and%20Frameworks/03-LangChain-Essentials.md).

## 4. Why
[From source] Chapters 8–12 of the source notes show a simple Python client, tool discovery, LangChain integration, database and file-system servers. **[Added]** Database and file-system servers are the highest-risk MCP servers; they need least privilege and read-only defaults.

## 5. What it is
**Plain language.** The client is the part inside the AI app that connects to MCP servers, lists their tools and calls them; database and file servers let the model read your data.
**Technical definition.** An MCP client connects over stdio or Streamable HTTP, discovers capabilities (`tools/list`, `resources/list`; in spec 2026-07-28 `server/discover`), and invokes `tools/call`. Servers wrap data sources: SQL queries, file reads, APIs.

## 6. How it works
![Animated diagram: 6. How it works](../images/16-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App[Agent app / LangGraph] --> Client[MCP client] -->|stdio or HTTP| Srv[MCP server]
    Srv --> DB[(Database: read-only role)]
    Srv --> FS[Allow-listed folder]
    Srv --> API[Business API]
```

</details>
1. Client connects and discovers tools (name, description, JSON schema).
2. Tools are converted to the model's tool format.
3. Model chooses a tool; client sends `tools/call` with arguments.
4. Server validates, executes, returns content.
5. Result goes back into the model context.
[From source] Example request: `{"jsonrpc":"2.0","id":1,"method":"tools/list"}`. **[Added]** Under 2026-07-28 these requests carry protocol version and capabilities per request and need `Mcp-Method` headers over HTTP.

## 7. Need and when to use it
Use MCP when several apps/agents need the same tool or data connection. **Do not** expose a database with arbitrary SQL write access, or an unrestricted file system.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Tool integration | MCP via APIM, Copilot Studio connectors | MCP, Bedrock action groups | MCP, Vertex extensions | MCP SDKs, LangChain MCP adapters (verify) |
| Database access | Azure MCP server for Azure resources (verify), custom server with read-only role | custom server, RDS Data API | custom server, BigQuery tools | community DB servers (review first) |
| Gateway | API Management | API Gateway | Apigee | Envoy-based gateways |

Prefer curated, reviewed servers; for databases write a small custom server with fixed, parameterised queries instead of a generic SQL tool.

## 9. How to use it (hands-on, Azure first)
1. Minimal client (Python SDK sketch, verify names):
```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
params = StdioServerParameters(command='python', args=['server.py'])
async with stdio_client(params) as (r, w):
    async with ClientSession(r, w) as s:
        await s.initialize()          # older spec; newer spec may not need it
        tools = await s.list_tools()
        out = await s.call_tool('get_order_status', {'orderId': 'A-1001'})
```
2. Database server: create a **read-only** database user limited to specific views; expose named tools (`get_order_status`, `list_recent_orders`) with parameterised SQL.
3. File-system server: allow-list one folder, read-only, deny path traversal (`..`), cap file size.
4. Connect through a LangChain/LangGraph MCP adapter or direct HTTP (verify package names).
5. Log tool calls with user identity.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Agent --> GW[APIM gateway: auth, limits]
    GW --> M1[Orders MCP server] --> V[(SQL views, read-only)]
    GW --> M2[Docs MCP server] --> Blob[(Blob container)]
```

</details>
Scenario: support agent reads order status through a view-based tool; refunds go through a separate approval-gated tool.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Timeouts and retries; stateless servers scale horizontally. |
| Security | Least privilege, allow-lists, validation ([06 MCP security](06-MCP-Security.md)). |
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
- MCP client; host; tool discovery; stdio; Streamable HTTP; JSON-RPC; allow-list; path traversal; parameterised query.

## 16. Self-check questions and an exercise
1. Why not expose raw SQL?
2. What does a client do with `tools/list`?
3. How restrict a file-system server?

**Exercise.** Define three named tools for a customer database and their SQL parameters.

**Answers.** 1) Injection and excess data access. 2) Converts server tools into model-callable tools. 3) Allow-listed folder, read-only, size limits, no traversal. Exercise: `get_customer(id)`, `list_orders(customer_id, limit<=50)`, `order_status(order_id)`; each parameterised over a read-only view.

## 17. Further reading
- modelcontextprotocol.io (verify)
- Microsoft MCP security guide (microsoft.github.io/mcp-azure-security-guide)

## 18. Gaps identified and filled
**[From source]** client, discovery, integration, DB and file system chapters. **[Added]** spec update, read-only design, gateway pattern.
