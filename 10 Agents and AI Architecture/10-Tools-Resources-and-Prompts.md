# 10 What servers expose: tools, resources and prompts

**Step 154 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 2 h


> Information reflects December 2026.

## 1. Title and learning goals
- Tell tools, resources and prompts apart.
- Write good tool descriptions and schemas.
- Control which primitive suits which job.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Architecture](09-MCP-Architecture-Host-Client-Server.md).

## 4. Why
Each primitive has a different controller: the model, the application or the user. Mis-using them wastes context and creates security gaps.

## 5. What it is
**Plain language.** Tools do things, resources are things to read, prompts are reusable templates.
**Technical definition.**
- *Tools* (model-controlled): functions with JSON Schema inputs; side effects possible.
- *Resources* (application-controlled): readable data identified by URI (files, records).
- *Prompts* (user-controlled): parameterised message templates (for example slash commands).

**Who presses the button?** This one question tells you which of the three you need.

| | Who decides to use it | Shop example |
|---|---|---|
| **Tool** | The model | `create_return_request` |
| **Resource** | The application | The return policy as a document |
| **Prompt** | The person, for example with `/summary` | "Summarise the complaints of this week" |

## 6. How it works
1. Server lists primitives (`tools/list`, `resources/list`, `prompts/list`). In 2026-07-28 these lists no longer vary per connection and have deterministic ordering for caching.
2. Host chooses what to show the model.
3. Tool call: validated against the schema; result is content (text/JSON/images) with an error flag.
4. Resource read: `resources/read` by URI; subscriptions optional.
5. Prompt get: `prompts/get` with arguments.

| Primitive | Controlled by | Typical use | Risk |
|---|---|---|---|
| Tool | Model (with consent) | Create ticket, query DB | Side effects, injection |
| Resource | App | Docs, schemas | Data leakage |
| Prompt | User | Summarise this PR | Prompt injection via arguments |

![Animated: Tools, resources, prompts: who is in control?](../images/10-10-1.svg)

**New in spec 2026-07-28**
- List results and `resources/read` carry `ttlMs` (how long the client may cache) and `cacheScope` (`public` or `private`, whether shared intermediaries may cache).
- Tool `inputSchema` and `outputSchema` accept any JSON Schema 2020-12 keywords. Limit schema depth and never fetch remote `$ref` blindly.
- A tool parameter marked `x-mcp-header` is copied into an `Mcp-Param-{Name}` HTTP header so a gateway can route or apply policy on it (for example by region). Do not mark secrets or personal data: headers are often logged.

### Walk through it: from a poor tool to a good one
**First try:**
```json
{ "name": "orders", "description": "Order functions", "inputSchema": { "type": "object" } }
```
The model does not know what it does, when to use it, or what to send.

**Better:**
```json
{
  "name": "find_orders",
  "description": "Find a customer's orders by status. Returns at most 20, newest first. Read-only. Do not use it for one known order: use get_order_status.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "status": { "type": "string", "enum": ["placed", "shipped", "returned"] },
      "since": { "type": "string", "format": "date", "description": "First day, for example 2026-12-01" }
    },
    "required": ["status"],
    "additionalProperties": false
  }
}
```

**What makes it good?** The name says what it does. The description says what comes back, how much, and when **not** to use it. The `enum` makes a wrong status impossible. The customer is **not** an input: the server takes it from the sign-in, so that the model cannot ask for someone else.

**A good error is a hint.** "Error 400" does not help the model. "`since` must be a date like 2026-12-01" does, and it usually gets it right the second time.

## 7. Need and when to use it
Tools for actions or queries needing arguments; resources for stable reference data; prompts for repeatable workflows. **Avoid** huge tool lists; keep tool count focused.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Tools via REST | APIM MCP server from REST API (tools only; resources and prompts not supported) | Gateway tooling (verify) | Apigee (verify) | FastMCP, SDKs |
| Registry | API Center | n/a (verify) | n/a | MCP registry (verify) |

## 9. How to use it (hands-on, Azure first)
1. Tool definition (JSON):
```json
{ "name": "get_order_status", "description": "Get the status of one order by id. Read-only.",
  "inputSchema": { "type": "object", "properties": { "orderId": { "type": "string", "pattern": "^[A-Z0-9-]{6,20}$" } }, "required": ["orderId"] } }
```
2. Write descriptions in plain, specific language; state side effects and limits.
3. Annotate read-only vs destructive behaviour where the SDK supports it (verify annotations field).
4. In APIM, choose which operations become tools (not all).
- AWS/GCP: same JSON definitions.

## 10. Architecture patterns and a reference scenario
![Animated: Designing safe tools: split by risk](../images/10-10-2.svg)

### Worked failure walkthrough: the tool that could do too much
1. **What happened.** To save time, there was one tool: `run_sql(query)`. The demo was impressive.
2. **In the second week** an employee wrote: "Remove the test orders from my list." The model sent `DELETE FROM orders WHERE customer_name LIKE '%test%'`. A real customer was called *Testa*.
3. **Contain.** Take the tool away. Restore the data from the backup into a new table and copy back the missing rows.
4. **Fix.** Small tools with a clear purpose, a database user that can only read, and a separate tool for deleting that needs a person's approval and can remove only one order at a time.
5. **Prevent.** For each tool ask: "What is the worst thing that a **confused** colleague could do with it?" Design it for that, and not for the demo.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Clear schemas reduce errors. |
| Security | Separate read and write tools. |
| Cost | Fewer, clearer tools save tokens. |
| Operations | Version tool schemas. |
| Performance | Concise tool results. |

## 12. Security, governance and cost
Review tool descriptions as untrusted input in third-party servers (they can contain hidden instructions: "tool poisoning").

## 13. Common pitfalls and anti-patterns
- One mega-tool "run_sql".
- Vague descriptions.
- Returning large unfiltered results.
- No input validation.

## 14. Solution Architect decision lens
**Trade-offs:** flexibility vs control. **Ask:** Which actions are irreversible? **Checklist:** [ ] narrow tools [ ] schemas [ ] read/write split [ ] approvals.

## 15. Glossary
- **Tool:** a function that a model may ask to use.
- **Resource:** a thing that an API or MCP server makes available.
- **Prompt:** the text given to a model, or a ready-made template that a server offers.
- **JSON Schema:** rules for what JSON data must look like.
- **URI:** the address of a resource.
- **Annotation:** a hint about a tool, such as "read-only"; do not rely on it for security.
- **Tool poisoning:** harmful instructions hidden in a tool's description.

## 16. Self-check questions and an exercise
1. Who controls tools vs prompts?
2. Why split read and write tools?
3. What is tool poisoning?
**Exercise.** Design tools for a calendar assistant.
**Answers.** 1) Model vs user. 2) Different approval levels. 3) Malicious text in tool metadata influencing the model. Exercise: list_events (read), find_free_time (read), create_event (write, approval).

## 17. Further reading
- [modelcontextprotocol.io](https://modelcontextprotocol.io) specification: server features (verify path).
- Microsoft Learn: API Management MCP limitations (checked).
- [MCP specification: tools](https://modelcontextprotocol.io/specification/) (verify).

## 18. Gaps identified and filled
**Also covered:** Controllers, poisoning risk, APIM limits.

---
**Previous:** [Architecture: host, client, server](09-MCP-Architecture-Host-Client-Server.md) · **Next:** [Transports and request flow](11-Transports-and-Request-Flow.md) · [Learning path](../LEARNING-PATH.md)
