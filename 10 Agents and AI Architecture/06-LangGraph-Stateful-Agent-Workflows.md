# 06 LangGraph: stateful agent workflows

**Step 150 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first. Agent frameworks change fast: every API shown is a sketch (verify against current docs).

## 1. Title and learning goals
- Model an agent as a graph of nodes and edges with state.
- Use conditional routing, human-in-the-loop and checkpoints.
- Build RAG and multi-agent graphs.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[LangChain](05-LangChain-Essentials.md); [Agents](02-AI-Agents-and-Agentic-AI-Fundamentals.md).

## 4. Why
This document covers core concepts, state management, LLM and tool integration, conditional routing, memory, human-in-the-loop, multi-agent graphs, RAG, deployment and debugging. Explicit graphs give control, resumability and testability that free-running loops lack.

## 5. What it is
**Plain language.** A flowchart you can run: boxes (nodes) do work, arrows (edges) decide what comes next, and a shared notebook (state) travels along.
**Technical definition.** `StateGraph` with typed state, *nodes* (functions), *edges* (fixed or conditional), *checkpointer* (persist state per thread), *interrupts* (pause for humans), *subgraphs*.

**Chain or graph?** A chain is a street: from A to B to C. A graph is a town: you can turn, go in a circle, wait at a traffic light, and tomorrow continue where you stopped today.

## 6. How it works
![Animated diagram: 6. How it works](../images/10-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[START] --> Plan[plan node] --> Tool[tool node] --> Check{enough info?}
    Check -->|no| Plan
    Check -->|yes| Approve{needs approval?}
    Approve -->|yes| Human[interrupt: human review] --> Final
    Approve -->|no| Final[answer node] --> E[END]
```

</details>
```python
# sketch (verify API for your version)
g = StateGraph(State)
g.add_node('plan', plan); g.add_node('tool', run_tool); g.add_node('answer', answer)
g.add_edge(START, 'plan'); g.add_conditional_edges('plan', route, {'tool':'tool','done':'answer'})
g.add_edge('tool', 'plan'); g.add_edge('answer', END)
app = g.compile(checkpointer=checkpointer)
```

### Walk through it: a refund with a pause
A customer wants money back. The steps: read the request, look up the order, propose an amount, **wait for a person**, pay.

The difficult step is the waiting. The employee may answer in two minutes or on Monday. You cannot keep a program running for so long. So the state is saved, and the program ends. This small version in plain Python shows the idea:
```python
import json

saved = {}                                    # in real life: a database


def run(thread_id, approved=None):
    state = json.loads(saved.get(thread_id, '{"step": "propose"}'))
    if state["step"] == "propose":
        state = {"step": "wait", "amount": 450}
    elif state["step"] == "wait" and approved is not None:
        state["step"] = "pay" if approved else "refused"
    if state["step"] == "pay":
        state["step"] = "done"                # here you would call the payment service
    saved[thread_id] = json.dumps(state)
    return state


print(run("order-42"))                        # Friday
print(run("order-42", approved=True))         # Monday, after a restart
```
```text
{'step': 'wait', 'amount': 450}
{'step': 'done', 'amount': 450}
```
LangGraph gives you this in a solid form: the *checkpointer* saves the state, the *thread id* finds it again, and an *interrupt* is the pause.

**What belongs in the state?** Facts that the next step needs: order number, amount, decision. Not the whole conversation, and not a 5 MB document. Save a reference to it.

## 7. Need and when to use it
Use for multi-step, branching or long-running agent flows needing pause/resume and audit. **Avoid** for one-shot prompts.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Graph orchestration | Durable Functions, Logic Apps, Agent Framework workflows (verify) | Step Functions | Cloud Workflows | LangGraph, Temporal |
| Checkpoint store | Cosmos DB, PostgreSQL, Redis | DynamoDB, RDS | Firestore, Cloud SQL | Postgres, SQLite (dev) |
| Hosting | Container Apps, AKS, LangGraph Platform (verify) | ECS/EKS | Cloud Run | Docker |

Choose LangGraph for Python agent graphs; durable workflow engines when workflows span days and need enterprise SLAs.

## 9. How to use it (hands-on, Azure first)
1. Define typed state (messages, plan, results).
2. Implement nodes as small pure functions; call tools through validated wrappers.
3. Add conditional edges for routing and loops with a counter limit.
4. Compile with a PostgreSQL/Cosmos-backed checkpointer; use `thread_id` per conversation.
5. Insert an interrupt before risky tools; resume after approval.
6. Trace runs; unit-test nodes and routes separately.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Sup[Supervisor node] --> A1[Research subgraph] & A2[Writer subgraph]
    A1 & A2 --> Sup --> End[END]
    CP[(Checkpoint DB)] -.persist.-> Sup
```

</details>
Scenario: refund agent: classify → fetch order → propose refund → human approval → call payment API (idempotent).

### Worked failure walkthrough: paid twice after a crash
1. **What happened.** The program called the payment service. The money was sent. Then the server restarted, **before** the state was saved.
2. **After the restart** the graph continued from the last saved point, which was before the payment. It paid again.
3. **Signal.** The finance team finds two payments with the same order number.
4. **Why.** A checkpoint is saved *after* a step. Between "done" and "saved" there is always a small gap.
5. **Fix.** Send a key with the payment, for example `refund-order-42`. The payment service recognises it the second time and pays only once. This is **idempotency** again, from [Resources, URLs and HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md).
6. **Prevent.** Test it: kill the program directly after the payment call. Do this for every step that changes something outside.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Resume after failure from checkpoints. |
| Security | Approval nodes before writes; permissions per tool. |
| Cost Optimization | Loop and token limits. |
| Operational Excellence | Graph visualisation and traces in debugging. |
| Performance Efficiency | Parallel branches. |

## 12. Security, governance and cost
Checkpoints contain conversation data: encrypt and set retention; authenticate thread access.

## 13. Common pitfalls and anti-patterns
- Cycles without exit conditions.
- Huge unstructured state.
- Side effects in nodes without idempotency.
- No tests for routers.

## 14. Solution Architect decision lens
**Trade-offs:** control vs flexibility. **Stakeholder questions:** What must pause for humans? How long can a run live? **Checklist:** [ ] state schema [ ] limits [ ] checkpoints [ ] approvals [ ] tests.

## 15. Glossary
- **StateGraph:** LangGraph's workflow of nodes that share state.
- **Node:** one machine in a cluster.
- **Edge:** computing close to where the data is made.
- **Conditional edge:** a connection that is chosen by the current state.
- **Checkpoint:** the saved position up to which work is done.
- **Interrupt:** a pause that waits for a person.
- **Thread:** the saved state of one conversation.
- **Subgraph:** a workflow used inside another.
- **Supervisor:** the part that gives work to others and collects the results.

## 16. Self-check questions and an exercise
1. What does a checkpointer give?
2. How add a human approval?
3. Why limit loops?

**Exercise.** Draw a graph for an expense-claim agent with human approval above a threshold.

**Answers.** 1) Persisted state, resume and memory per thread. 2) Interrupt before the node, resume with the decision. 3) Prevent infinite cost. Exercise: extract → validate → policy check → [amount > limit → human] → pay (idempotent).

## 17. Further reading
- LangGraph documentation ([langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph), verify)
- [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview) (verify).

## 18. Gaps identified and filled
**Also covered:** durable alternatives, security, testing.

---
**Previous:** [LangChain essentials](05-LangChain-Essentials.md) · **Next:** [Semantic Kernel and Microsoft Agent Framework](07-Semantic-Kernel-and-Microsoft-Agent-Framework.md) · [Learning path](../LEARNING-PATH.md)
