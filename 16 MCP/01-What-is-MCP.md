# 01 What is the Model Context Protocol (MCP)?

> Information reflects December 2026. The latest stable MCP specification at that date is **2026-07-28** (checked on modelcontextprotocol.io and Microsoft's MCP security guide). The source cards pre-date it; differences are flagged. Source: MCP card 1.

## 1. Title and learning goals
- Explain the N×M integration problem MCP solves.
- Describe MCP in one paragraph for a stakeholder.
- Decide when MCP is the right integration choice.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[API Design 07](../06%20API%20Design/07-REST-vs-GraphQL-vs-gRPC.md); [AI Security 01](../15%20AI%20Security/01-AI-Security-Foundations-and-Attack-Surface.md). Next: [02 Architecture](02-MCP-Architecture-Host-Client-Server.md).

## 4. Why
[From source] Without a standard, every AI application needs a custom connector for every tool or data source (N apps × M systems). With MCP it becomes N + M. **[Added]** It also gives one place to apply identity, policy and audit.

## 5. What it is
**Plain language.** A common plug shape that lets AI apps connect to tools and data in a uniform way.
**Analogy.** USB-C for AI integrations.
**Technical definition.** An open protocol using JSON-RPC 2.0 messages between *hosts/clients* (AI applications) and *servers* that expose *tools*, *resources* and *prompts*.

## 6. How it works
1. An AI application (host) runs one MCP client per server.
2. Each server describes its capabilities.
3. The model decides to call a tool; the host asks the user/policy; the client sends the request; the server executes and returns a result.
4. The result goes back into the model's context.

![Animated diagram: 6. How it works](../images/16-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Before[N × M custom connectors]
      A1[App 1] --- S1[Tool A]
      A1 --- S2[Tool B]
      A2[App 2] --- S1
      A2 --- S2
    end
    subgraph After[N + M with MCP]
      B1[App 1] --- P((MCP))
      B2[App 2] --- P
      P --- T1[Tool A]
      P --- T2[Tool B]
    end
```

</details>

## 7. Need and when to use it
Use MCP when several AI clients need the same tools, or when you want a governed tool layer. **Prefer a plain API call** when a single app needs a single stable integration and no model-chosen tool use.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| MCP hosting / governance | API Management (REST API → MCP server; existing MCP server proxy), API Center registry, Functions/Container Apps hosting | Bedrock AgentCore gateway (verify), Lambda hosting | Cloud Run hosting (verify managed offerings) | MCP SDKs (TypeScript, Python, C#, Go…) |
| Other tool-calling approaches | OpenAPI tools in Foundry agents, function calling | Bedrock action groups | Vertex function calling | LangChain tools, OpenAI function calling |

## 9. How to use it (hands-on, Azure first)
1. Try an existing MCP server in an MCP-capable client (for example VS Code with GitHub Copilot, Claude) to see tools listed.
2. Use MCP Inspector to connect and call tools (`npx @modelcontextprotocol/inspector`, verify).
3. Next, expose a REST API in APIM as an MCP server (see [05](05-Building-an-MCP-Server.md)).
- AWS/GCP: host your server on Lambda/Cloud Run.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    IDE[AI app: host + clients] --> GW[APIM: MCP gateway]
    GW --> S1[Orders MCP server]
    GW --> S2[Docs MCP server]
    S1 --> API[Orders API]
    GW --> Log[(Audit + metrics)]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Servers become dependencies; add timeouts. |
| Security | New attack surface (see 06). |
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
MCP; host; client; server; tool; resource; prompt; JSON-RPC; N×M problem.

## 16. Self-check questions and an exercise
1. What problem does MCP solve?
2. What message format does it use?
3. When skip MCP?
**Exercise.** List three tools a support assistant would need via MCP.
**Answers.** 1) Many-to-many custom integrations. 2) JSON-RPC 2.0. 3) Single fixed integration. Exercise: find order, check status, create ticket (with approval).

## 17. Further reading
- modelcontextprotocol.io (checked).
- Microsoft Learn: API Management MCP server overview (learn.microsoft.com/azure/api-management/mcp-server-overview, checked).

## 18. Gaps identified and filled
**[From source]** Card 1 (N×M vs N+M). **[Added]** Spec date, governance view. **Verify:** product names for AWS/GCP.
