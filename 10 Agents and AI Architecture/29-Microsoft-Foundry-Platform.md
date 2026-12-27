# 29 Microsoft Foundry: the platform for AI apps and agents

**Step 185 of 218** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Foundry changes quickly and many features are in preview: check the status of each feature on Microsoft Learn before you design around it. No prices or limits are quoted here; check current pricing and quotas.

## 1. Title and learning goals
- Explain Microsoft Foundry and its five pillars in two minutes.
- Choose an agent type and a model deployment type.
- Design a secured, observable agent solution and know the AWS and GCP equivalents.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[LLM application architecture and RAG](01-LLM-Application-Architecture-and-RAG.md); [Agent patterns](20-Agent-Patterns-and-Orchestration.md); [MCP](../TOPICS.md#mcp).

## 4. Why
A working agent needs much more than a model: knowledge, tools, orchestration, identity, safety checks, tracing and cost control. Assembling these yourself is slow and easy to get wrong. Foundry provides them as one Azure platform.

## 5. What it is
**Plain language.** Azure's workshop for building AI assistants: pick a model, give it your documents and tools, run it safely and watch what it does.
**Analogy.** A kitchen with staff, pantry, tools and a health inspector, not only a stove.
**Technical definition.** An Azure resource (of type `Microsoft.CognitiveServices/accounts`) containing projects, with a model catalog, Foundry Agent Service, Foundry IQ knowledge retrieval, a tool catalog, and governance, evaluation and tracing capabilities. It was previously called Azure AI Foundry. Portal: ai.azure.com.

![Animated: Microsoft Foundry on one page](../images/10-29-1.svg)

| Pillar | What you get | Architect's question |
|---|---|---|
| **Models** | Catalog from several providers, model router, deployment types, managed compute, fine-tuning | Which model, where is data processed, how do we pay? |
| **Agents** | Prompt, hosted and voice agents; Responses API; A2A | Configuration or our own code? |
| **Knowledge** | Foundry IQ knowledge bases (Azure AI Search), file search, SharePoint and other sources | Can each user only see what they are allowed to? |
| **Tools** | MCP servers, OpenAPI, function calling, web search, code interpreter, toolboxes | What is the worst thing each tool can do? |
| **Control plane** (now described as Foundry governance, verify naming) | Identity, guardrails, evaluations, tracing, quota and cost views | Who can see, stop and audit an agent? |

## 6. How it works
![Animated: One agent request with safety checks](../images/10-29-2.svg)

1. The user's input passes a guardrail check.
2. The agent runtime loads instructions and conversation state.
3. The model plans: answer, retrieve, or call a tool.
4. **Retrieval:** Foundry IQ can split a complex question into sub-queries, search several sources in parallel, rerank, apply the caller's permissions and return cited content.
5. **Tools:** the call runs with a defined identity (agent identity, project managed identity, or the user via on-behalf-of).
6. The output is checked and returned; the whole run is traced.

Tool-call and tool-response guardrail checks were in preview at the time of writing, so do not treat them as your only control.

## 7. Need and when to use it
**Use Foundry when** you want managed agents, several model providers, enterprise identity and network controls, and evaluation and tracing in one place.
**Consider something else when** business users want low-code assistants inside Microsoft 365 (Copilot Studio), you only need one model call from an app (a plain model deployment is enough), or you must run everything in your own cluster (AKS with open-source serving).

![Animated: Which kind of agent](../images/10-29-3.svg)

| | Prompt agent | Hosted agent | Responses API only |
|---|---|---|---|
| You write | Instructions and tool choice | Code (Agent Framework, LangGraph, other) | Code that owns the loop |
| Runs on | Foundry | Foundry-managed sandbox | Your compute |
| Identity | Microsoft Entra | Dedicated identity per agent | Your app's identity |
| Choose it when | Standard assistant behaviour | Custom orchestration or framework | You want no agent resource in Foundry |

**Preview and retirement traps:** some agent features (for example the optimizer and some voice options) are preview. The visual **Workflows** designer was scheduled to retire on 1 December 2026 without a generally available release, and the old Assistants API has been sunset. Check the current migration guidance before using older samples.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Model access | Foundry Models | Amazon Bedrock | Vertex AI Model Garden | Provider APIs, Hugging Face |
| Managed agent runtime | Foundry Agent Service | Bedrock AgentCore | Vertex AI Agent Engine (verify current name) | LangGraph Platform, self-hosted |
| Managed retrieval | Foundry IQ (Azure AI Search) | Bedrock Knowledge Bases | Vertex AI Search (verify current name) | LlamaIndex, vector databases |
| Guardrails | Foundry guardrails / Content Safety | Bedrock Guardrails | Model Armor | NeMo Guardrails |
| Evaluation and tracing | Foundry evaluations, Application Insights | Bedrock Evaluations, CloudWatch | Vertex evaluation, Cloud Trace | Ragas, DeepEval, OpenTelemetry |

**When another cloud fits better:** your data and identity already live there, or a model you require is only offered there.

## 9. How to use it (hands-on, Azure first)
1. Create a Foundry resource and a project (in a development subscription). Use role-based access, not keys.
2. Deploy a model. Choose the deployment type deliberately:

![Animated: Model deployment types](../images/10-29-4.svg)

| Need | Deployment type |
|---|---|
| No data-residency rule, variable load | Global Standard |
| Processing must stay in the US, EU or APAC zone | Data Zone Standard or Provisioned |
| Steady high volume, predictable latency | Provisioned (PTU); billed per hour even when idle |
| Large jobs that can wait | Batch |

3. Create a prompt agent with clear instructions. Add one read-only tool first.
4. Call it from code with Microsoft Entra authentication (Python sketch, verify names against the current SDK):
```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(endpoint="https://<resource>.services.ai.azure.com/api/projects/<project>",
                          credential=DefaultAzureCredential())
client = project.get_openai_client()
reply = client.responses.create(model="<deployment-name>", input="Summarise our returns policy.")
print(reply.output_text)
```
5. Add a Foundry IQ knowledge base; give the project identity read access to the search service only.
6. Turn on tracing, write 20 test questions, and run an evaluation before anyone else uses it ([Evals](25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md)).

- **AWS:** enable model access in Bedrock, create an agent in AgentCore, attach a Knowledge Base and a Guardrail.
- **GCP:** pick a model in Vertex AI, deploy the agent to the managed agent runtime, attach search grounding and Model Armor.

## 10. Architecture patterns and a reference scenario
**Scenario: internal HR and IT assistant.**
- Front end in App Service behind Front Door and WAF; users sign in with Entra ID.
- One prompt agent; Foundry IQ over SharePoint with permission trimming; one MCP tool through API Management to create a ticket, with user approval.
- Private endpoints for search and storage; traces to Application Insights; cost alerts.

**Patterns:** start with one agent; add specialist agents only when one agent's instructions and tools become unmanageable. Put an AI gateway (API Management) in front of models when several teams share capacity.

## 11. Well-Architected view
| Pillar | Design points |
|---|---|
| Reliability | Plan for throttling and regional failure; keep a degraded mode |
| Security | Entra ID, managed identity, private networking, least-privilege tools |
| Cost | Right deployment type, model router, token budgets, delete idle provisioned capacity |
| Operations | Version agents, evaluate before release, trace everything |
| Performance | Smaller models for simple steps, streaming, limit retrieval size |

### Worked failure walkthrough: throttled at the worst moment
![Animated: Handling 429 from a model](../images/10-29-5.svg)

| Step | Symptom | Action |
|---|---|---|
| 1 | Requests return 429 during a peak | Read `Retry-After`; do not retry immediately |
| 2 | Provisioned capacity is full | Spill over to a standard deployment (built-in spillover or gateway routing) |
| 3 | Standard is also throttled | Exponential backoff **with jitter** and a retry cap |
| 4 | Still failing | Open a circuit breaker; answer from cache or say the assistant is busy |
| 5 | Afterwards | Set per-application token limits at the gateway and review capacity |

## 12. Security, governance and cost
- Private Link secures inbound access; agent outbound traffic needs its own network design. Private networking is not air-gapping.
- Give each tool the least permission; require approval for actions that change data.
- Treat documents and tool results as untrusted (indirect prompt injection).
- Cost and compliance views give visibility. A cost threshold may not stop a call already in progress.
- Track model retirement dates and test the replacement early.
- **Agent 365** is Microsoft's separate admin-side control plane for agents across the organisation; Foundry governance is for the people who build them.

## 13. Common pitfalls and anti-patterns
- Designing around a preview feature with no fallback.
- One shared key for every app.
- Indexing documents without permission trimming.
- Choosing Global deployment when the data may not leave a region or zone.
- Leaving provisioned capacity running unused.
- No evaluation set, so every change is a guess.

## 14. Solution Architect decision lens
**Trade-offs:** managed speed vs control and portability; global capacity vs data boundary; reserved capacity vs flexibility.
**Questions for stakeholders:** Where may data be processed? Which actions can the agent take alone? Who owns quality after go-live? What happens when the model is retired?
**Checklist:** [ ] agent type [ ] deployment type [ ] identity per tool [ ] network design [ ] guardrails [ ] evaluation gate [ ] tracing [ ] quota and budget [ ] exit or fallback plan.

## 15. Glossary
- **Foundry resource and project:** the Azure resource, and the working area for one team or use case inside it.
- **Prompt agent:** an agent defined by instructions and tools, with no code.
- **Hosted agent:** your own agent code, run by Foundry.
- **Responses API:** the API for getting model answers with tools and state.
- **Foundry IQ:** Foundry's service for giving agents knowledge from many sources.
- **Agentic retrieval:** a model plans several searches for one question.
- **PTU (provisioned throughput unit):** reserved model capacity.
- **Model router:** picks a suitable model for each request.
- **Guardrail:** a check that stops unsafe input, output or actions.
- **A2A (agent-to-agent protocol):** an open standard with which agents talk to each other.
- **MCP (Model Context Protocol):** an open standard for connecting AI applications to tools and data.
- **Entra ID:** Microsoft's cloud directory for users and applications.

## 16. Self-check questions and an exercise
1. Name the five pillars.
2. When do you choose a hosted agent over a prompt agent?
3. EU-only processing: which deployment types?
4. Why is a guardrail not enough to secure a tool?

**Exercise.** Design an assistant for insurance claim handlers: choose agent type, deployment type, knowledge source, tools and two failure responses.

**Answers.** 1) Models, Agents, Knowledge, Tools, Control plane. 2) When you need your own code or framework. 3) Data Zone (EU) Standard or Provisioned, or a regional type. 4) It filters content but does not grant or limit permissions; identity and least privilege do. Exercise (one good answer): prompt agent; Data Zone Standard; Foundry IQ with permission trimming; read claim (free), approve payment (human approval); on 429 back off then degrade; on retrieval failure say so and do not guess.

## 17. Further reading
- [learn.microsoft.com/azure/foundry/agents/overview](https://learn.microsoft.com/azure/foundry/agents/overview) (checked).
- [learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq) (checked).
- [learn.microsoft.com/azure/foundry/foundry-models/concepts/deployment-types](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/deployment-types) (checked).
- [learn.microsoft.com/azure/foundry/concepts/capability-reference](https://learn.microsoft.com/azure/foundry/concepts/capability-reference) (verify).

## 18. Gaps identified and filled
**Also covered:** the starter notes had no dedicated Foundry page. Verify before use: feature status (GA or preview), portal naming for governance, SDK method names and AWS/GCP product names.

---
**Stage 10 checkpoint.** Give an agent two tools, make one need approval, and pass a 20-question evaluation before release.

**Previous:** [AIDLC: the AI development lifecycle](28-AI-Development-Lifecycle-AIDLC.md) · **Next:** [Quality attribute requirements: scenarios, ranking and tests](../11%20Architect%20Practice%20and%20Capstones/01-Quality-Attribute-Requirements.md) · [Learning path](../LEARNING-PATH.md)
