# 01 AI security foundations and attack surface

**Step 135 of 194** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 2 h


> Information reflects December 2026. Azure first (Microsoft Foundry, formerly Azure AI Foundry).

## 1. Title and learning goals
- Describe the AI system lifecycle and where it can be attacked.
- Apply core principles: least privilege, defence in depth, treat model output as untrusted.
- Draw an AI-specific attack-surface map.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[System Design 17 Security](../05%20System%20Design%20Concepts/17-Security-and-Trust-Boundaries.md); [DevSecOps 01](../10%20DevSecOps/01-DevSecOps-Foundations.md).

## 4. Why
AI adds new assets (training data, models, prompts, embeddings, tools) and new failure modes on top of normal application risks. Most real incidents combine a classic flaw (over-privileged tool, leaked key) with an AI-specific one (prompt injection).

## 5. What it is
**Plain language.** Securing everything around an AI system: the data it learns from, the model, the prompts, the tools it can use and the people who use it.
**Analogy.** A new employee who reads everything they are given and sometimes follows instructions hidden inside documents.
**Technical definition.** AI security covers confidentiality, integrity and availability of data, models and inference pipelines, plus safety of outputs and actions.

## 6. How it works
Attack surface by stage:
1. **Data:** collection, labelling, storage (poisoning, leakage).
2. **Training/fine-tuning:** pipelines, compute (tampering, theft).
3. **Model supply chain:** pre-trained weights, libraries (malicious artefacts).
4. **Inference/API:** prompts, plugins, retrieval (injection, extraction, abuse).
5. **Agents/tools:** actions, memory (excessive agency).
6. **Operations:** logging, monitoring (privacy, cost abuse).
Principles: least privilege for models and tools; separate trusted and untrusted content; validate and constrain outputs; human approval for high-impact actions; monitor and rate limit.

![Animated diagram: 6. How it works](../images/15-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D[Data] --> T[Training] --> M[Model registry] --> I[Inference API] --> A[Agent + tools]
    U[User / documents] --> I
    I --> O[Output → downstream systems]
    classDef risk fill:#fee,stroke:#c00;
    class D,M,U,A risk;
```

</details>
*Highlighted nodes are the most common entry points.*

## 7. Need and when to use it
Any system using ML or LLMs, especially with tools, private data or user-generated content.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| AI platform | Microsoft Foundry (Azure OpenAI/models, agents) | Amazon Bedrock, SageMaker | Gemini Enterprise Agent Platform (formerly Vertex AI) | Hugging Face, self-hosted |
| Content safety / guardrails | Azure AI Content Safety, Prompt Shields, Foundry guardrails | Bedrock Guardrails | Vertex AI safety filters, Model Armor (verify) | NeMo Guardrails, Llama Guard |
| AI posture | Defender for Cloud AI workloads (verify) | Security Hub, Bedrock monitoring | Security Command Center AI (verify) | Garak, PyRIT |

Prompt Shields detect direct jailbreak and indirect (document) attacks (checked on Microsoft docs, December 2026).

## 9. How to use it (hands-on, Azure first)
1. Inventory AI assets (models, datasets, prompts, tools, keys) in a register.
2. Deploy models in a Foundry project with private networking and managed identity; disable key auth where possible.
3. Enable content filters and Prompt Shields on deployments.
4. Draw the data-flow diagram, mark trust boundaries around retrieval and tools.
5. Red-team with PyRIT or Garak before launch (verify tool setup).
- AWS: Bedrock Guardrails + VPC endpoints. GCP: Vertex AI + VPC Service Controls.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/15-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    User --> APIM[APIM: auth, limits] --> App[App / orchestrator]
    App -->|Prompt Shields + filters| LLM[Foundry model deployment]
    App --> RAG[(AI Search: ACL-trimmed)]
    App -->|least-privilege tools, approval| Tools
    LLM --> Log[Logs: prompts + outputs, redacted]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Model/provider outages; fallbacks. |
| Security | Core. |
| Cost | Unbounded consumption; quotas. |
| Operations | Evaluation, monitoring, red-teaming. |
| Performance | Filters add latency. |

## 12. Security, governance and cost
AI use policy, data classification before sending to models, vendor/data-residency review, audit trails. Check current pricing for tokens and safety services.

## 13. Common pitfalls and anti-patterns
- Treating model output as trusted.
- One over-privileged key for all.
- Sensitive data in prompts without review.
- No ownership for AI risk.

## 14. Solution Architect decision lens
**Trade-offs:** capability vs risk of autonomy; central guardrails vs product agility. **Ask:** What data and actions can the model reach? Who approves? **Checklist:** [ ] asset inventory [ ] DFD [ ] guardrails [ ] least privilege [ ] monitoring [ ] red team.

## 15. Glossary
Model; inference; fine-tuning; RAG; embedding; agent; guardrail; red teaming; attack surface.

## 16. Self-check questions and an exercise
1. Name three assets unique to AI systems.
2. Why treat output as untrusted?
3. What principle limits agent damage?
**Exercise.** List trust boundaries in a support chatbot with RAG and a refund tool.
**Answers.** 1) Training data, model weights, prompts/embeddings. 2) It can carry injected or wrong content into other systems. 3) Least privilege plus human approval. Exercise: user→app, documents→model, model→tool, app→provider.

## 17. Further reading
- Microsoft Learn: Responsible AI and Foundry safety documentation (verify).
- NIST AI RMF (nist.gov/itl/ai-risk-management-framework).

## 18. Gaps identified and filled
**Also covered:** Lifecycle map, Prompt Shields check, tooling table.

---
**Previous:** [Types of RAG systems (25 variants)](../17%20RAG%20and%20Vector%20Databases/06-Types-of-RAG-Systems.md) · **Next:** [Frameworks and governance](02-AI-Security-Frameworks-and-Governance.md) · [Learning path](../LEARNING-PATH.md)
