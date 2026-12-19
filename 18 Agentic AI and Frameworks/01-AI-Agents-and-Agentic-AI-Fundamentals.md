# 01 AI agents and agentic AI fundamentals

> Information reflects December 2026. Source: your study-note PDFs; items from them are tagged **[From source]**, my additions **[Added]**. Azure first. Agent frameworks change fast: every API shown is a sketch (verify against current docs).

## 1. Title and learning goals
- Define an agent and list its components (LLM, tools, memory, planning).
- Classify agent types.
- Choose agent design patterns: ReAct, plan-and-execute, reflection.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[AI and ML Foundations 07](../14%20AI%20and%20ML%20Foundations/07-LLMs-Transformers-Prompting-and-Fine-Tuning.md); [AI Solution Architecture 02](../19%20AI%20Solution%20Architecture/02-Agent-Patterns-and-Orchestration.md).

## 4. Why
[From source] Notes define agents (perceive, reason, plan, act), list types (rule-based, model-based, goal-based, utility-based, learning), architecture, memory, tool use, monitoring and deployment. **[Added]** Guidance on when not to use autonomy.

## 5. What it is
**Plain language.** A program that uses a model to decide what to do next and uses tools to do it, until a goal is reached.
**Technical definition.** An agent = LLM (reasoning) + tools (actions) + memory (short-term context, long-term store) + planner/loop + guardrails. *Agentic AI* is the broader approach of goal-directed, tool-using systems.

## 6. How it works
[From source] loop: perceive → reason → plan → act → observe → repeat.

![Animated diagram: 6. How it works](../images/18-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    G[Goal] --> Think[LLM reasons / plans] --> Act[Tool call] --> Obs[Observation] --> Mem[(Memory)] --> Think
    Think -->|done| Out[Result]
```

</details>
Patterns: **ReAct** (reason and act interleaved), **plan-and-execute** (plan first, then run steps), **reflection** (self-critique), **tool routing**, **human-in-the-loop** (approval).
Agent type table [From source]: rule-based (no memory), model-based (internal state), goal-based (search/plan), utility-based (trade-offs), learning (improves from experience).

## 7. Need and when to use it
Use agents for open-ended, multi-step tasks with variable paths. **Use workflows** for predictable steps; they are cheaper, testable and safer.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Agent service | Foundry Agent Service (verify), Copilot Studio | Bedrock Agents / AgentCore (verify) | Vertex AI Agent Builder (verify) | LangGraph, CrewAI, AutoGen |
| Tool protocol | MCP, OpenAPI tools, function calling | MCP, action groups | MCP, extensions | MCP |
| Memory store | Cosmos DB, AI Search, Redis | DynamoDB, OpenSearch | Firestore, Vertex | Postgres, Redis |

Choose managed agent services for speed and governance; frameworks for control and portability.

## 9. How to use it (hands-on, Azure first)
1. List the goal and the minimal tools (each with a narrow JSON schema).
2. Implement the loop with `max_steps`, timeout and token budget.
3. Mark write actions as needing approval.
4. Persist state and trace each step.
```python
# sketch of an agent loop (verify SDK)
for step in range(MAX_STEPS):
    msg = llm(messages, tools=TOOLS)
    if not msg.tool_calls: break
    for call in msg.tool_calls:
        result = run_tool(call)  # validate args, enforce permissions
        messages.append(tool_result(call, result))
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/18-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    User --> Agent[Agent runtime on Container Apps]
    Agent --> LLM[Model endpoint]
    Agent --> Tools[MCP servers / APIs via APIM]
    Agent --> State[(Cosmos DB: state)]
    Agent --> Trace[OpenTelemetry]
```

</details>
Scenario: IT-helpdesk agent resets passwords only after human approval.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Limits and resumable state. |
| Security | Least-privilege identity; injection defences. |
| Cost Optimization | Step and token caps. |
| Operational Excellence | Tracing, evaluation sets. |
| Performance Efficiency | Parallel tool calls; small models for routing. |

## 12. Security, governance and cost
Excessive agency is the main risk ([AI Security 07](../15%20AI%20Security/07-Securing-AI-Agents.md)); separate identities per agent; kill switch; audit log.

## 13. Common pitfalls and anti-patterns
- Autonomous agent where a workflow works.
- Unlimited loops.
- Shared admin credential.
- No evaluation of tool-use accuracy.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs predictability. **Stakeholder questions:** What is the worst action the agent could take? Who approves? **Checklist:** [ ] limits [ ] approvals [ ] identity [ ] trace [ ] evaluation.

## 15. Glossary
- Agent; tool; memory; planner; ReAct; reflection; function calling; human-in-the-loop; agentic AI.

## 16. Self-check questions and an exercise
1. Agent vs workflow?
2. What is ReAct?
3. Which agent type uses a utility function?

**Exercise.** Classify three tasks as workflow or agent and justify.

**Answers.** 1) Fixed vs model-chosen steps. 2) Alternating reasoning and actions. 3) Utility-based. Exercise: invoice approval = workflow; open-ended research = agent; ticket triage = workflow with an LLM step.

## 17. Further reading
- Anthropic, 'Building effective agents' (verify link)
- OWASP Agentic Top 10 (genai.owasp.org)

## 18. Gaps identified and filled
**[From source]** agent concepts, types, architecture. **[Added]** patterns, limits, security link.
