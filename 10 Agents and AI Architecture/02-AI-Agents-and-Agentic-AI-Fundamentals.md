# 02 AI agents and agentic AI fundamentals

**Step 158 of 219** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first. Agent frameworks change fast: every API shown is a sketch (verify against current docs).

## 1. Title and learning goals
- Define an agent and list its components (LLM, tools, memory, planning).
- Classify agent types.
- Choose agent design patterns: ReAct, plan-and-execute, reflection.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [LLMs: transformers, prompting and fine-tuning](../09%20AI%20Foundations%20and%20RAG/08-LLMs-Transformers-Prompting-and-Fine-Tuning.md). **Later, to go deeper:** [Agent patterns and orchestration](20-Agent-Patterns-and-Orchestration.md) (step 176).

## 4. Why
Notes define agents (perceive, reason, plan, act), list types (rule-based, model-based, goal-based, utility-based, learning), architecture, memory, tool use, monitoring and deployment. Guidance on when not to use autonomy.

## 5. What it is
**Plain language.** A program that uses a model to decide what to do next and uses tools to do it, until a goal is reached.
**Technical definition.** An agent = LLM (reasoning) + tools (actions) + memory (short-term context, long-term store) + planner/loop + guardrails. *Agentic AI* is the broader approach of goal-directed, tool-using systems.

### AI agent vs agentic AI
These terms are not formally standardised, and some vendors use them loosely. A useful working distinction: an **AI agent** is one worker; **agentic AI** is the whole system around one or more workers.

![Animated diagram: AI agent and agentic AI](../images/10-02-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Agent[AI agent]
        T[Task] --> A[One agent] --> Tools[Tools] --> A
    end
    subgraph System[Agentic AI]
        G[Goal] --> O[Orchestrator]
        O --> I[Identity agent] & D[Device agent] & X[Access agent]
        O --> S[(Shared state)]
    end
```
</details>

| | AI agent | Agentic AI system |
|---|---|---|
| Scope | One clear goal | A bigger goal with several parts |
| Made of | One model in a loop with tools | Orchestrator, specialist agents, shared state, rules |
| Context | One context window | A separate one for each agent |
| Control | Step limit and approvals | Also routing, hand-offs, ownership of each action |
| Example | "Fix my VPN access" | "Onboard a new employee": account, laptop, applications |
| Debugging | Follow one trace | Follow work across agents |
| Cost | Higher than chat | Much higher than a single agent |

Anthropic reported that in its own systems agents used about 4 times the tokens of a chat, and multi-agent systems about 15 times. It also reported its multi-agent research system scoring 90.2% better than a single agent on an internal research evaluation, and noted that tasks with shared context or many dependencies, including most coding, suit it less. These are one company's measurements, not a general rule.

**When to move from one agent to several:** there are too many tools for it to choose well; its context fills and quality falls; parts can run independently (research, checking several sources); or parts need different permissions. Keep actions that change data with one owner, because parallel writers can make conflicting assumptions. Route fixed steps with ordinary code rather than a model. See [Multi-agent systems](05-Multi-Agent-Systems.md).

## 6. How it works
loop: perceive → reason → plan → act → observe → repeat.

![Animated diagram: 6. How it works](../images/10-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    G[Goal] --> Think[LLM reasons / plans] --> Act[Tool call] --> Obs[Observation] --> Mem[(Memory)] --> Think
    Think -->|done| Out[Result]
```

</details>
Patterns: **ReAct** (reason and act interleaved), **plan-and-execute** (plan first, then run steps), **reflection** (self-critique), **tool routing**, **human-in-the-loop** (approval).
Agent type table: rule-based (no memory), model-based (internal state), goal-based (search/plan), utility-based (trade-offs), learning (improves from experience).

### In short: context engineering and memory
**Full document:** [Context engineering](03-Context-Engineering.md) (step 159) and [Agent memory](04-Agent-Memory.md) (step 160).

**Context engineering** means choosing what the model sees at each step: rules, the task, the right tools, a few relevant facts, and short results from earlier steps. More text is not better: it costs more and can hide the important part.

| Memory | Holds | Example | Watch |
|---|---|---|---|
| Working | The current task | Steps done so far | Summarise when long |
| Episodic | Past events | "Last reset failed on 3 May" | Needs dates |
| Semantic | Facts | "Prefers email" | Can become wrong |
| Procedural | How to do things | A saved runbook | Review before use |

Treat stored memory as untrusted input: a bad instruction saved today can act tomorrow. Keep it per user, let people see and delete it, and set an expiry.

## 7. Need and when to use it
Use agents for open-ended, multi-step tasks with variable paths. **Use workflows** for predictable steps; they are cheaper, testable and safer.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Agent service | Foundry Agent Service (verify), Copilot Studio | Amazon Bedrock AgentCore | Gemini Enterprise Agent Platform (formerly Vertex AI) | LangGraph, CrewAI |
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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-02-2.svg)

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

### Worked failure walkthrough: an agent for a job with three steps
1. **What happened.** Each evening, three things must happen: read the orders, make a table, send it by email. The team built an agent for this.
2. **Signal.** On most days it worked. On some days it sent the table twice, on one day without the numbers, and once it asked a friendly question to nobody at 11 p.m.
3. **Why.** The steps are always the same. The agent decides them anew every day, and every decision can be wrong.
4. **Fix.** A normal scheduled program with 40 lines. If a summary in words is wanted, it makes **one** call to a model at the end.
5. **Prevent.** Ask: "Could I draw the steps on paper **before** it starts?" If yes, use a program. An agent is for work in which the next step depends on what you find.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Limits and resumable state. |
| Security | Least-privilege identity; injection defences. |
| Cost Optimization | Step and token caps. |
| Operational Excellence | Tracing, evaluation sets. |
| Performance Efficiency | Parallel tool calls; small models for routing. |

## 12. Security, governance and cost
Excessive agency is the main risk ([Securing AI agents](17-Securing-AI-Agents.md)); separate identities per agent; kill switch; audit log.

## 13. Common pitfalls and anti-patterns
- Autonomous agent where a workflow works.
- Unlimited loops.
- Shared admin credential.
- No evaluation of tool-use accuracy.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs predictability. **Stakeholder questions:** What is the worst action the agent could take? Who approves? **Checklist:** [ ] limits [ ] approvals [ ] identity [ ] trace [ ] evaluation.

## 15. Glossary
- **Agent:** a program in which a model chooses steps and uses tools to reach a goal.
- **Tool:** a function that a model may ask to use.
- **Memory:** what an agent keeps between steps or conversations.
- **Planner:** the part that breaks a goal into steps.
- **ReAct:** a pattern in which the model thinks, acts, looks at the result, and repeats.
- **Reflection:** the model checks and improves its own work.
- **Function calling:** the model returns the name and values of a function to run.
- **Human-in-the-loop:** a person must approve before something happens.
- **Agentic AI:** systems in which models plan and act towards a goal.

## 16. Self-check questions and an exercise
1. Agent vs workflow?
2. What is ReAct?
3. Which agent type uses a utility function?

**Exercise.** Classify three tasks as workflow or agent and justify.

**Answers.** 1) Fixed vs model-chosen steps. 2) Alternating reasoning and actions. 3) Utility-based. Exercise: invoice approval = workflow; open-ended research = agent; ticket triage = workflow with an LLM step.

## 17. Further reading
- Anthropic, 'Building effective agents' (verify link)
- [Anthropic: how we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- OWASP Agentic Top 10 ([genai.owasp.org](https://genai.owasp.org))

## 18. Gaps identified and filled
**Also covered:** patterns, limits, security link, AI agent compared with agentic AI.

---
**Previous:** [LLM application architecture and RAG](01-LLM-Application-Architecture-and-RAG.md) · **Next:** [Context engineering](03-Context-Engineering.md) · [Learning path](../LEARNING-PATH.md)
