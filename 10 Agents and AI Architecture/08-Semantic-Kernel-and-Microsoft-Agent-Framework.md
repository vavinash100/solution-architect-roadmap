# 08 Semantic Kernel: Microsoft's SDK for AI orchestration, and its path to Microsoft Agent Framework

**Step 164 of 219** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Semantic Kernel (SK) is in a transition: Microsoft describes Microsoft Agent Framework as its successor. Class names and package names below are sketches: verify against current documentation. No prices or limits are stated. Azure first.

## 1. Title and learning goals
- Explain what Semantic Kernel is and the problems it solves.
- Describe its building blocks: kernel, AI services (connectors), plugins and functions, prompt templates, memory and vector stores, agents, process framework.
- Understand where Semantic Kernel stands in December 2026 relative to Microsoft Agent Framework and decide what to use for new work.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[AI agents](02-AI-Agents-and-Agentic-AI-Fundamentals.md); [LangChain essentials](06-LangChain-Essentials.md) for comparison; basic C# ([.NET on Azure](../TOPICS.md#dotnet-on-azure)) or Python.

## 4. Why
Calling a model's API is easy. Building an application around it is not: you must manage prompts, call your own code and data as tools, switch model providers, add logging and safety filters, and keep state. Semantic Kernel is an open-source, model-agnostic SDK from Microsoft that gives .NET, Python and Java developers one consistent structure for all of that, with enterprise features such as dependency injection and telemetry. For a Microsoft-focused architect it is also the framework behind much existing Microsoft sample code, so you will meet it in real projects.

## 5. What it is
**Plain language.** Think of the kernel as a switchboard. On one side are AI models. On the other are your own capabilities (look up an order, send an email, query a database). The kernel connects them: the model decides *what* to do, and the kernel safely runs *your code* to do it.

**Technical definition.** An SDK whose central object, the *Kernel*, holds registered AI services and *plugins* (collections of functions). It supports prompt templates, automatic function calling, filters, memory through vector-store connectors, an agents framework, and a process framework for business workflows.

**Core building blocks**

| Block | Meaning |
|---|---|
| Kernel | The container and dependency-injection hub that ties services and plugins together. |
| AI service connector | Adapter to a model provider (Azure OpenAI, OpenAI, other hosted or local models). Swapping provider changes configuration, not application logic. |
| Plugin and function | Your code or a prompt exposed to the model as a described, callable tool. Can also be created from an OpenAPI description or an MCP server (verify current support). |
| Prompt template | Text with variables and function calls, reusable and versionable. |
| Function calling | The model picks functions and arguments; the kernel invokes them and returns results. This replaced the older "planner" classes. |
| Filters | Hooks before and after function or prompt execution for logging, approval, redaction and safety. |
| Memory and vector store connectors | Abstractions over stores such as Azure AI Search or Cosmos DB for retrieval. |
| Agents | Agent types built on the kernel, with threads and tools, including multi-agent orchestration (verify maturity). |
| Process framework | Event-driven, stateful workflows for business processes (verify status). |

## 6. How it works
![Animated diagram: 6. How it works](../images/10-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U["User request"] --> App["Your app, for example ASP.NET Core"]
    App --> K["Kernel"]
    K --> Svc["AI service connector, for example Azure OpenAI"]
    K --> Pl["Plugins: orders, email, search"]
    K --> Mem["Vector store connector, for example Azure AI Search"]
    Svc -->|"model asks to call a function"| K
    K -->|"runs your function"| Pl
    Pl -->|"result"| K
    K -->|"result sent back to the model"| Svc
    Svc --> Ans["Final answer"]
    Ans --> App
    F["Filters: log, approve, redact"] -.-> K
```

</details>
```python
# Python sketch (verify package and class names for your version)
import asyncio
from semantic_kernel import Kernel
from semantic_kernel.functions import kernel_function
from semantic_kernel.connectors.ai.open_ai import AzureChatCompletion

class OrderPlugin:
    @kernel_function(description="Get the status of an order by its id")
    def order_status(self, order_id: str) -> str:
        return f"Order {order_id}: shipped"   # replace with a real, authorised lookup

kernel = Kernel()
kernel.add_service(AzureChatCompletion(service_id="chat"))   # endpoint, deployment from env, Entra ID auth
kernel.add_plugin(OrderPlugin(), plugin_name="orders")
# invoke a prompt with automatic function calling enabled, then print the result
```
```csharp
// C# sketch (verify for your version)
var builder = Kernel.CreateBuilder();
builder.AddAzureOpenAIChatCompletion(deploymentName, endpoint, new DefaultAzureCredential());
builder.Plugins.AddFromType<OrderPlugin>();
var kernel = builder.Build();
```

## 7. Need and when to use it
- **Use Semantic Kernel** to maintain or extend an existing application already built on it, or when you need its stable connectors and enterprise patterns in .NET, Python or Java and the project is not agent-centric.
- **For new agent projects, prefer Microsoft Agent Framework.** Microsoft's own announcement describes it as the successor to Semantic Kernel (and AutoGen), built by the same team, and the documentation includes migration guides.
- **Avoid** pulling in a full orchestration SDK for a single prompt call; the provider's SDK or `Microsoft.Extensions.AI` abstractions may be enough.

**Where things stand (December 2026, verify).**

| Fact | Source and status |
|---|---|
| Microsoft Agent Framework is the successor to Semantic Kernel and AutoGen | Microsoft developer blogs and Learn overview |
| Agent Framework reached release candidate for .NET and Python in February 2026 | Microsoft devblog |
| Agent Framework reached version 1.0 in April 2026 | [Microsoft devblog, 3 April 2026](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/) |
| Semantic Kernel continues to receive critical bug and security fixes; most new features go to Agent Framework | Microsoft devblog FAQ (stated support horizon: verify) |

## 8. Alternatives comparison
| Capability | Azure / Microsoft | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Application-level AI orchestration SDK | Semantic Kernel (maintenance direction), Microsoft Agent Framework (new work) | Strands Agents SDK, Amazon Bedrock AgentCore | Agent Development Kit (verify) | LangChain, LangGraph, LlamaIndex |
| Managed agent hosting | Foundry Agent Service | Bedrock AgentCore (verify) | Vertex AI Agent Engine (verify) | Self-hosted on Kubernetes |
| Tool standard | MCP and OpenAPI plugins | MCP | MCP | MCP |
| Provider abstraction | Connectors; `Microsoft.Extensions.AI` | Bedrock Converse API | Vertex AI SDK | LiteLLM |

**Choosing.** Microsoft, .NET, Azure-first team starting now: Microsoft Agent Framework. Existing SK codebase that works: keep it, plan a migration when convenient. Python-first graph workflows with a large open-source ecosystem: [LangGraph](07-LangGraph-Stateful-Agent-Workflows.md) is a valid alternative.

## 9. How to use it (hands-on, Azure first)
1. Create an Azure OpenAI or Foundry model deployment and assign your identity the role needed to call it (no API keys in code).
2. Install the SDK for your language (`Microsoft.SemanticKernel` for .NET or `semantic-kernel` for Python, verify names).
3. Build a kernel, add the chat completion service using `DefaultAzureCredential`.
4. Write one plugin with a clearly described function; the **description text is what the model reads**, so make it precise.
5. Enable automatic function calling and ask a question that needs the function.
6. Add a filter that logs each function call and blocks a risky one until approved.
7. Add retrieval: connect Azure AI Search through a vector-store connector and expose a `search_docs` function.
8. Add telemetry (OpenTelemetry to Application Insights) and run [evaluations](25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md).
9. Host on Container Apps or App Service with a managed identity.

**Migration pointers (to Agent Framework).** Namespaces change from `Microsoft.SemanticKernel` to `Microsoft.Agents.AI`, agent creation is simplified, and the framework builds on `Microsoft.Extensions.AI` message types. Microsoft publishes .NET and Python migration guides: follow those rather than rewriting by hand.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web["Web or Teams client"] --> API["ASP.NET Core API on Container Apps"]
    API --> K["Semantic Kernel or Agent Framework"]
    K --> AOAI["Azure OpenAI or Foundry model"]
    K --> Tools["Plugins: ERP API, ticketing, calendar"]
    K --> Search["Azure AI Search"]
    API --> Store["Cosmos DB: threads and state"]
    API --> Obs["Application Insights"]
    MI["Managed identity"] -.-> AOAI
    MI -.-> Search
    MI -.-> Store
```

</details>
**Scenario.** An internal IT-helpdesk copilot: answers from policy documents (Azure AI Search), checks ticket status and creates tickets (plugins calling an internal API with the user's delegated token), and asks for approval via a filter before any write.

### Worked failure walkthrough: the helpdesk that closed everything
1. **What happened.** The assistant had two functions: `CloseTicket` ("Closes a ticket") and `ResolveTicket` ("Resolves a ticket"). When users wrote "Thanks, I will try it", it closed the ticket.
2. **Signal.** Many tickets are opened again the next day.
3. **Why.** The model sees only the names and descriptions. For it, "closes a ticket" fits a friendly goodbye.
4. **Contain.** Take away the function for closing. The assistant may only suggest it.
5. **Fix.** One function with a clear description: "Marks a ticket as solved. Use it only after the user has confirmed in words that the problem is gone. Never use it when the user says that they will try something." A filter asks for confirmation before each closing.
6. **Prevent.** Thirty short conversations as a test: in which of them **must** the function be called, and in which must it **not**?

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retries and timeouts on model and tool calls; persisted thread state. |
| Security | Managed identity; least-privilege tools; filters for approval and redaction; prompt-injection defences. |
| Cost Optimization | Limit tool-call loops and tokens; cache; choose smaller models for simple steps. |
| Operational Excellence | OpenTelemetry traces; prompt and plugin versioning; evals in CI. |
| Performance Efficiency | Streaming responses; parallel independent tool calls. |

## 12. Security, governance and cost
- A plugin is a capability handed to a model that can be manipulated by untrusted text: validate arguments, authorise per user, and never give broad credentials. See [Securing AI agents](17-Securing-AI-Agents.md).
- Do not log secrets or full personal data in traces.
- Model usage is billed per token: check current pricing; set budgets and alerts.
- Pin SDK versions: the library changes quickly, and plan the migration path to Agent Framework.

## 13. Common pitfalls and anti-patterns
- Starting a **new** agent project on Semantic Kernel without checking the successor's status.
- Vague function descriptions, so the model picks the wrong tool.
- Giving plugins access to destructive operations with no approval filter.
- Treating the old "planner" examples found online as current; function calling replaced them.
- No evaluation: prompt or model changes silently reduce quality.
- Copying sample code that hard-codes keys.

## 14. Solution Architect decision lens
- New or existing codebase? Existing and stable: keep and schedule a migration. New: Agent Framework.
- Language and platform standards (.NET, Python, Java), hosting and identity model.
- Support horizon and risk appetite for preview features.
- Where tool authorisation lives and who approves risky actions.
- How quality is measured and gated before release.

## 15. Glossary
- **Kernel:** the central object holding services and plugins.
- **Connector:** adapter to a model or data store.
- **Plugin / function:** callable capability exposed to a model.
- **Function calling:** model chooses a function and arguments; the host runs it.
- **Filter:** hook around function or prompt execution.
- **Prompt template:** reusable prompt text with variables.
- **Vector store:** database of embeddings for similarity search.
- **Agent:** a model-driven component that uses tools to reach a goal.
- **Process framework:** stateful, event-driven workflow component.
- **SDK:** software development kit. **MCP:** Model Context Protocol. **DI:** dependency injection.

## 16. Self-check questions and an exercise
1. What does the kernel do? *Answer: it connects AI services and plugins, runs functions the model requests, and applies filters.*
2. Why does a function's description matter? *Answer: the model chooses tools from the descriptions.*
3. How do you swap Azure OpenAI for another provider? *Answer: change the registered connector and its configuration, not the plugins.*
4. What is the relationship between Semantic Kernel and Microsoft Agent Framework? *Answer: Agent Framework is the announced successor, from the same team, and Semantic Kernel is in a maintenance direction.*
5. Name two security controls for plugins. *Answer: per-user authorisation and an approval filter before writes; validated arguments.*

**Exercise.** Build the helpdesk plugin above with two read-only functions and one write function. (1) Add an approval filter on the write function. (2) Ask five questions that need different tools. (3) Record which tool the model chose and why. (4) Read the migration guide and list three code changes you would make to move to Agent Framework. *Expected result:* working demo, a table of questions versus tools called, and a short migration plan.

## 17. Further reading
- Microsoft Learn: Semantic Kernel overview: verify.
- Microsoft Learn: Microsoft Agent Framework overview and "Migration guide from Semantic Kernel": verify.
- Microsoft developer blog: "Semantic Kernel and Microsoft Agent Framework" announcement FAQ: verify.
- Related here: [AI agents](02-AI-Agents-and-Agentic-AI-Fundamentals.md), [Multi-agent systems](05-Multi-Agent-Systems.md), [MCP](../TOPICS.md#mcp).

## 18. Gaps identified and filled
- **Also covered:** Semantic Kernel was not covered before.
- **Also covered:** Explicit successor status so readers do not start new projects on a maintenance-direction SDK without checking.
- Not verified here: exact current package names and versions, and the stated Semantic Kernel support horizon. Marked "verify".

**Self-review checklist:** 18 sections present ☑ diagrams labelled ☑ acronyms defined ☑ no prices or limits invented ☑ no secrets in examples ☑ unverified links marked "verify" ☑ date stated (December 2026) ☑

---
**Previous:** [LangGraph: stateful agent workflows](07-LangGraph-Stateful-Agent-Workflows.md) · **Next:** [What is MCP](09-What-is-MCP.md) · [Learning path](../LEARNING-PATH.md)
