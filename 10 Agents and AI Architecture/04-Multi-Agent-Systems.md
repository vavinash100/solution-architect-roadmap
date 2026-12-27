# 04 Multi-agent systems

**Step 148 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Azure first. Agent frameworks change fast: every API shown is a sketch (verify against current docs).

## 1. Title and learning goals
- Describe orchestrator, planner, research and worker agents.
- Choose communication patterns.
- Evaluate cost and failure modes.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Agent fundamentals](02-AI-Agents-and-Agentic-AI-Fundamentals.md).

## 4. Why
This document covers multi-agent architecture, communication, orchestration, planner and research agents, frameworks, evaluation and challenges. More agents means more cost, latency and security surface; the benefit must be proven.

## 5. What it is
**Plain language.** Several specialised agents working together, coordinated by a manager.
**Technical definition.** *Multi-agent system (MAS)*: agents with roles, shared or passed state and a coordination pattern: hierarchical (orchestrator-workers), sequential pipeline, parallel fan-out, debate/critic, swarm/handoff.

## 6. How it works
![Animated diagram: 6. How it works](../images/10-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Task] --> O[Orchestrator]
    O --> P[Planner agent] --> O
    O --> R[Research agent] & C[Coder agent] & V[Reviewer agent]
    R & C & V --> O --> Out[Final result]
```

</details>
1. Orchestrator decomposes the task (planner agent produces steps).
2. Workers execute with their own tools and limited permissions.
3. Results pass back; reviewer checks quality.
4. Shared state (blackboard) or message passing; limits on rounds.

### In short: how agents connect
| Protocol | Connects | Use when |
|---|---|---|
| **MCP** (Model Context Protocol) | An agent to tools and data | You want reusable tools ([MCP](../TOPICS.md#mcp)) |
| **A2A** (Agent2Agent) | An agent to another agent, often of another team or company | The other side is a separate system with its own owner |
| **AG-UI** | An agent to a user interface | The screen must show progress and ask for approval |

With A2A, an agent publishes an *agent card* that describes its skills and how to sign in. The caller sends a task and receives updates and a result. Inside one application, a function call or a queue is simpler. Treat another company's agent like any external API: authenticate it, limit what it receives and validate what it returns.

## 7. Need and when to use it
Use when sub-tasks need different tools, skills or context sizes, or independent review improves quality. **Avoid** when one agent with good tools suffices.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Frameworks | Microsoft Agent Framework (successor to Semantic Kernel and AutoGen) | Strands Agents (verify), Bedrock multi-agent | ADK (verify) | LangGraph, CrewAI |
| Durable orchestration | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal |
| Messaging between agents | Service Bus, Event Grid | SQS/SNS | Pub/Sub | Kafka |

Prefer durable workflow engines for long-running coordination; frameworks for rapid prototyping.

## 9. How to use it (hands-on, Azure first)
1. Define roles and tool sets (planner: none; researcher: search; coder: sandbox).
2. Choose a pattern (orchestrator-workers).
3. Set `max_rounds`, token budget and timeouts per agent.
4. Log every inter-agent message with a trace ID.
5. Evaluate end-to-end on test tasks and per-agent quality.
- Implement with LangGraph (step 150) or an Azure-native framework.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Req[Request] --> Orch[Orchestrator] -->|queue| W1[Worker 1] & W2[Worker 2]
    W1 & W2 --> Store[(Shared state)] --> Orch
```

</details>
Scenario: market-research report with planner, researcher and writer, human sign-off before sending.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Isolate failures; retries per agent. |
| Security | Per-agent identity and tool allow-list. |
| Cost Optimization | Costs multiply with agents and rounds. |
| Operational Excellence | End-to-end traces; per-agent evaluation. |
| Performance Efficiency | Parallelise independent workers. |

## 12. Security, governance and cost
Prompt injection can spread between agents; validate messages between agents; restrict tools; approvals for external actions.

## 13. Common pitfalls and anti-patterns
- Agents talking endlessly.
- No clear ownership of the final answer.
- Same broad permissions for every agent.
- No per-agent metrics.

## 14. Solution Architect decision lens
**Trade-offs:** quality gain vs cost/complexity. **Stakeholder questions:** Can a single agent do it? What review is needed? **Checklist:** [ ] roles [ ] limits [ ] permissions [ ] metrics [ ] human gate.

## 15. Glossary
- **Orchestrator:** the part that gives work to others and collects the results.
- **Planner:** the part that breaks a goal into steps.
- **Worker:** an agent or process that does one part.
- **Handoff:** passing the task to another agent.
- **Blackboard:** a shared place where agents read and write results.
- **Swarm:** agents that pass work to each other without a leader.
- **Critic:** an agent that checks another's work.
- **Fan-out:** one message leads to many pieces of work.

## 16. Self-check questions and an exercise
1. When is multi-agent justified?
2. What is a handoff?
3. How limit runaway cost?

**Exercise.** Design agents for a code-review assistant.

**Answers.** 1) Different tools/skills/context or independent review. 2) Passing control and context to another agent. 3) Round, token and time budgets. Exercise: analyser, security reviewer, summariser; orchestrator merges findings.

## 17. Further reading
- LangGraph multi-agent docs (verify)
- Microsoft Agent Framework docs (verify)

## 18. Gaps identified and filled
**Also covered:** patterns, security, cost control.

---
**Previous:** [Context engineering](03-Context-Engineering.md) · **Next:** [LangChain essentials](05-LangChain-Essentials.md) · [Learning path](../LEARNING-PATH.md)
