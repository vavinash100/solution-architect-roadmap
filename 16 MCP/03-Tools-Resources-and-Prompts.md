# 03 What servers expose: tools, resources and prompts

> Information reflects December 2026. Source: "what servers expose" card.

## 1. Title and learning goals
- Tell tools, resources and prompts apart.
- Write good tool descriptions and schemas.
- Control which primitive suits which job.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[02 Architecture](02-MCP-Architecture-Host-Client-Server.md).

## 4. Why
[From source] Each primitive has a different controller: the model, the application or the user. **[Added]** Mis-using them wastes context and creates security gaps.

## 5. What it is
**Plain language.** Tools do things, resources are things to read, prompts are reusable templates.
**Technical definition.**
- *Tools* (model-controlled): functions with JSON Schema inputs; side effects possible.
- *Resources* (application-controlled): readable data identified by URI (files, records).
- *Prompts* (user-controlled): parameterised message templates (for example slash commands).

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

![Animated diagram: 6. How it works](../images/16-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[MCP server] --> T[Tools: actions]
    S --> R[Resources: data by URI]
    S --> P[Prompts: templates]
    M[Model] --> T
    A[App] --> R
    U[User] --> P
```

</details>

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Server[Orders MCP server] --> T1[tool: get_order_status read-only]
    Server --> T2[tool: refund_order destructive, approval]
    Server --> R1[resource: orders://schema]
    Server --> P1[prompt: summarise-open-orders]
```

</details>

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
Tool; resource; prompt; JSON Schema; URI; annotation; tool poisoning.

## 16. Self-check questions and an exercise
1. Who controls tools vs prompts?
2. Why split read and write tools?
3. What is tool poisoning?
**Exercise.** Design tools for a calendar assistant.
**Answers.** 1) Model vs user. 2) Different approval levels. 3) Malicious text in tool metadata influencing the model. Exercise: list_events (read), find_free_time (read), create_event (write, approval).

## 17. Further reading
- modelcontextprotocol.io specification: server features (verify path).
- Microsoft Learn: API Management MCP limitations (checked).

## 18. Gaps identified and filled
**[From source]** Primitives card. **[Added]** Controllers, poisoning risk, APIM limits.
