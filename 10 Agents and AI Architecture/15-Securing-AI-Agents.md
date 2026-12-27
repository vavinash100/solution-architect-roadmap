# 15 Securing AI agents (OWASP Agentic Top 10, 2026)

**Step 159 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. ASI01 "Agent Goal Hijack" was confirmed; verify the other ASI names on genai.owasp.org.

## 1. Title and learning goals
- Explain what makes agents riskier than chatbots.
- Apply identity, permission, memory and tool controls.
- Design human oversight and kill switches.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[LLM Top 10](../09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md); [Security](13-MCP-Security.md).

## 4. Why
Agents plan, remember and act with delegated authority, so one hijacked goal can cause real actions at machine speed. Multi-agent systems add trust questions between agents.

## 5. What it is
**Plain language.** An agent is an AI that decides steps and uses tools to get things done on your behalf.
**Technical definition.** A loop of model reasoning, tool calls and memory under an identity with permissions. Risk categories (OWASP Agentic 2026, ASI01–ASI10) include goal hijack, tool misuse, identity and privilege abuse, supply chain, unexpected code execution, memory poisoning, insecure inter-agent communication, cascading failures, human-trust exploitation and rogue agents (verify exact names).

## 6. How it works
Controls:
1. **Identity:** each agent has its own workload identity; act on behalf of users with delegated, scoped, short-lived tokens (OAuth on-behalf-of).
2. **Permissions:** least privilege per tool; read-only first; separate tools for risky actions.
3. **Tools:** allow-list; validate arguments server-side; sandbox code execution; network egress limits.
4. **Memory:** treat stored memory as untrusted input; provenance and expiry; per-user isolation.
5. **Oversight:** approval gates, budgets, rate limits, kill switch.
6. **Observability:** trace each step; immutable audit trail; anomaly alerts.
7. **Multi-agent:** authenticate and authorise messages between agents; no implicit trust.

![Animated diagram: 6. How it works](../images/10-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> A[Agent: own identity] -->|OBO token, scoped| T1[Tool: read]
    A -->|approval required| T2[Tool: write/pay]
    A --> Mem[(Memory: isolated, expiring)]
    A --> Aud[(Audit trail)]
    K[Kill switch / budget] -.controls.-> A
```

</details>

## 7. Need and when to use it
Any agentic workflow. Start with narrow scope and expand with evidence.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Agent platform | Microsoft Foundry Agent Service, Copilot Studio | Amazon Bedrock AgentCore | Gemini Enterprise Agent Platform (formerly Vertex AI) | LangGraph, Microsoft Agent Framework |
| Agent identity | Entra ID (agent identities; verify naming), managed identities | IAM roles | Service accounts | SPIFFE |
| Sandbox execution | Container Apps dynamic sessions | Lambda/Fargate sandboxes | Cloud Run jobs | gVisor, Firecracker |
| Tool governance | API Management as MCP/tool gateway, API Center | API Gateway | Apigee | MCP gateways |

## 9. How to use it (hands-on, Azure first)
1. Register each agent with its own Entra identity; grant narrow roles.
2. Expose tools through APIM (rate limits, auth, logging).
3. Implement approvals (Logic Apps or Teams approval) for write actions.
4. Run code in Container Apps dynamic sessions (verify) with no network or restricted egress.
5. Tracing with OpenTelemetry; alert on tool-call volume anomalies.
6. Test with PyRIT/Promptfoo agent scenarios.
- AWS/GCP: equivalent identity, sandbox and gateway pieces.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    User --> Agent
    Agent --> GW[APIM tool gateway: auth, limits, schema checks]
    GW --> Read[Read tools]
    GW --> Appr[Approval service] --> Write[Write tools]
    Agent --> Sandbox[Sandbox: code, no secrets]
    GW --> Log[(Audit)]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Cascading failures; budgets and circuit breakers. |
| Security | Core. |
| Cost | Token and tool budgets. |
| Operations | Traces, eval suites. |
| Performance | Approval latency trade-off. |

## 12. Security, governance and cost
Agent inventory and owners; periodic access reviews for agent identities; incident playbooks for rogue behaviour.

## 13. Common pitfalls and anti-patterns
- Agents using the developer's personal credentials.
- Persistent memory shared across users.
- Unlimited loops and spending.
- Trusting another agent's messages.
- Approvals that users click through (approval fatigue).

## 14. Solution Architect decision lens
**Trade-offs:** autonomy and speed vs oversight. **Ask:** Which actions are irreversible? Who is accountable for the agent? **Checklist:** [ ] identity [ ] least privilege [ ] approvals [ ] sandbox [ ] budgets [ ] audit [ ] kill switch.

## 15. Glossary
- **Agent:** a program in which a model chooses steps and uses tools to reach a goal.
- **Tool:** a function that a model may ask to use.
- **Delegated authority:** an agent acts with rights that a person gave to it.
- **On-behalf-of (OBO):** an API exchanges the user's token for a new one, to call the next API for that user.
- **Goal hijack:** an attacker changes what the agent is trying to do.
- **Memory poisoning:** false information placed in an agent's memory.
- **Sandbox:** a closed area where code can do no harm.
- **Kill switch:** a quick way to stop an agent.
- **Approval fatigue:** people say yes without reading, because they are asked too often.

## 16. Self-check questions and an exercise
1. Why does an agent need its own identity?
2. What limits runaway agents?
3. Why isolate memory per user?
**Exercise.** Design controls for an agent that files expense reports.
**Answers.** 1) Accountability and scoped permissions. 2) Budgets, step limits, kill switch. 3) Prevents cross-user leakage and poisoning spread. Exercise: read receipts, draft only, amount caps, manager approval, audit.

## 17. Further reading
- genai.owasp.org: OWASP Top 10 for Agentic Applications for 2026 (checked).
- Microsoft Learn: Foundry Agent Service (verify).

## 18. Gaps identified and filled
**Also covered:** Full control set and example architecture.

---
**Previous:** [MCP clients, databases and integrations](14-MCP-Clients-Databases-and-Integrations.md) · **Next:** [Voice agents](16-Voice-Agents.md) · [Learning path](../LEARNING-PATH.md)
