# 08 What is the Model Context Protocol (MCP)?

**Step 152 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 1.5 h


> Information reflects December 2026. The latest stable MCP specification at that date is **2026-07-28** (checked on modelcontextprotocol.io and Microsoft's MCP security guide). Older material describes earlier versions; differences are flagged.

## 1. Title and learning goals
- Explain the N×M integration problem MCP solves.
- Describe MCP in one paragraph for a stakeholder.
- Decide when MCP is the right integration choice.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[REST vs GraphQL vs gRPC](../04%20APIs%20Identity%20and%20Security/08-REST-vs-GraphQL-vs-gRPC.md); [Foundations and attack surface](../09%20AI%20Foundations%20and%20RAG/15-AI-Security-Foundations-and-Attack-Surface.md).

## 4. Why
Without a standard, every AI application needs a custom connector for every tool or data source (N apps × M systems). With MCP it becomes N + M. It also gives one place to apply identity, policy and audit.

## 5. What it is
**Plain language.** A common plug shape that lets AI apps connect to tools and data in a uniform way.
**Analogy.** USB-C for AI integrations.
**Technical definition.** An open protocol using JSON-RPC 2.0 messages between *hosts/clients* (AI applications) and *servers* that expose *tools*, *resources* and *prompts*.

**Before and after.** You have 4 AI applications and 6 systems: orders, calendar, documents and so on. Without a standard, each application needs its own connection to each system: 4 × 6 = **24** pieces of code. With MCP, each application learns the standard once, and each system gets one server: 4 + 6 = **10**.

## 6. How it works
1. An AI application (host) runs one MCP client per server.
2. Each server describes its capabilities.
3. The model decides to call a tool; the host asks the user/policy; the client sends the request; the server executes and returns a result.
4. The result goes back into the model's context.

![Animated: Why MCP exists: N × M connectors become N + M](../images/10-08-1.svg)

### Walk through it: "How many books did we sell yesterday?"
An employee types this in an AI application that is connected to the shop's MCP server.

1. The application (**host**) already knows the server's list of tools. One is called `get_sales`, with the description "Total sales for one day. Read-only."
2. The **model** reads the question and the descriptions. It answers with a wish: "please call `get_sales` with `2026-12-26`". **The model cannot do anything by itself.** It only asks.
3. The host checks: is this tool allowed? Must the user agree?
4. The **client** sends the call to the **server**.
5. The server checks the rights of this user, asks the database, and returns `{"books": 214}`.
6. The model turns it into a sentence: "Yesterday we sold 214 books."

**Who protects what?** The host protects the user from unwanted actions. The server protects the data. If the server relies on the host for that, anyone with another host gets in.

**Is it the same as an API?** Your normal API stays. The MCP server is a thin layer in front, with fewer and better described functions, made for a reader that understands language and not programmers' documentation.

## 7. Need and when to use it
Use MCP when several AI clients need the same tools, or when you want a governed tool layer. **Prefer a plain API call** when a single app needs a single stable integration and no model-chosen tool use.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| MCP hosting / governance | API Management (REST API → MCP server; existing MCP server proxy), API Center registry, Functions/Container Apps hosting | Bedrock AgentCore gateway (verify), Lambda hosting | Cloud Run hosting (verify managed offerings) | MCP SDKs (TypeScript, Python, C#, Go…) |
| Other tool-calling approaches | OpenAPI tools in Foundry agents, function calling | Bedrock action groups | Vertex AI function calling | LangChain tools, OpenAI function calling |

## 9. How to use it (hands-on, Azure first)
1. Try an existing MCP server in an MCP-capable client (for example VS Code with GitHub Copilot, Claude) to see tools listed.
2. Use MCP Inspector to connect and call tools (`npx @modelcontextprotocol/inspector`, verify).
3. Next, expose a REST API in APIM as an MCP server (see [Building an MCP server](12-Building-an-MCP-Server.md)).
- AWS/GCP: host your server on Lambda/Cloud Run.

## 10. Architecture patterns and a reference scenario
![Animated: Where MCP sits in an enterprise](../images/10-08-2.svg)

### Worked failure walkthrough: 140 tools and the wrong one
1. **What happened.** The team turned every operation of its API into a tool: 140 of them. The model then often chose the wrong one, and each question became slow and expensive.
2. **Why.** The descriptions of all 140 tools are sent to the model with every question. And `getOrder`, `getOrderV2`, `fetchOrderDetails` look the same to it.
3. **Fix.** Think in tasks and not in operations. Eight tools were enough, such as `find_order`, `get_order_status` and `create_return_request`. Each has two sentences: what it does, and when **not** to use it.
4. **Prevent.** A test with 50 typical questions: is the right tool chosen? Run it after every change to a description. The description is part of the program.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Servers become dependencies; add timeouts. |
| Security | New attack surface (see [MCP security](13-MCP-Security.md)). |
| Cost | Fewer bespoke integrations. |
| Operations | Central catalogue and monitoring. |
| Performance | Tool catalogue size affects context use. |

## 12. Security, governance and cost
Approved server list, review before use, per-user authorisation, logging. Check current pricing for gateways.

## 13. Common pitfalls and anti-patterns
- Exposing every API endpoint as a tool.
- Treating MCP servers as trusted code.
- No ownership or catalogue.

## 14. Solution Architect decision lens
**Trade-offs:** standardisation vs new surface area. **Ask:** Which clients? Which data? Who approves servers? **Checklist:** [ ] use case [ ] catalogue [ ] auth [ ] audit.

## 15. Glossary
- **MCP:** an open standard for connecting AI applications to tools and data.
- **Host:** the AI application that the user sees.
- **Client:** the part inside the host that talks to one server.
- **Server:** the program that offers tools and data.
- **Tool:** a function that a model may ask to use.
- **Resource:** a thing that an API or MCP server makes available.
- **Prompt:** the text given to a model, or a ready-made template that a server offers.
- **JSON-RPC:** a simple format for calling functions with JSON.
- **N×M problem:** every application needs its own link to every tool; a standard removes this.

## 16. Self-check questions and an exercise
1. What problem does MCP solve?
2. What message format does it use?
3. When skip MCP?
**Exercise.** List three tools a support assistant would need via MCP.
**Answers.** 1) Many-to-many custom integrations. 2) JSON-RPC 2.0. 3) Single fixed integration. Exercise: find order, check status, create ticket (with approval).

## 17. Further reading
- [modelcontextprotocol.io](https://modelcontextprotocol.io) (checked).
- Microsoft Learn: API Management MCP server overview ([learn.microsoft.com/azure/api-management/mcp-server-overview](https://learn.microsoft.com/azure/api-management/mcp-server-overview), checked).
- [Model Context Protocol](https://modelcontextprotocol.io/) (official site, verify).

## 18. Gaps identified and filled
**Also covered:** Spec date, governance view. **Verify:** product names for AWS/GCP.

---
**Previous:** [Semantic Kernel and Microsoft Agent Framework](07-Semantic-Kernel-and-Microsoft-Agent-Framework.md) · **Next:** [Architecture: host, client, server](09-MCP-Architecture-Host-Client-Server.md) · [Learning path](../LEARNING-PATH.md)
