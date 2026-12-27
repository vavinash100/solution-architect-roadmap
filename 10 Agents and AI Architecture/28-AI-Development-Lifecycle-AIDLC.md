# 28 AIDLC: the AI development lifecycle, two meanings (building AI systems, and building software with AI)

**Step 184 of 218** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. **Web-checked:** AWS's AI-Driven Development Life Cycle (AI-DLC) methodology: three phases (Inception, Construction, Operations), 'Mob Elaboration' and 'Mob Construction' rituals, 'bolts' instead of sprints and 'Units of Work' instead of epics, persistent context stored in the repository, humans making key decisions; NIST SP 800-218A (July 2024) for generative-AI secure development. Part A (lifecycle of ML and LLM systems) is general industry practice and is not a single vendor standard. Tool names marked "verify" were not checked.

## 1. Title and learning goals
- Explain the two common meanings of 'AIDLC' and which one a conversation means.
- Describe the lifecycle of an ML or LLM system from use case to retirement, with the controls at each stage.
- Describe AWS's AI-DLC (AI-driven software delivery), its phases and rituals, and when AI-assisted development needs extra governance.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[LLM application architecture and RAG](01-LLM-Application-Architecture-and-RAG.md) and [LLMOps, evaluation and responsible AI](21-LLMOps-Evaluation-and-Responsible-AI.md); [Secure SDLC](../07%20Containers%20Delivery%20and%20DevSecOps/17-Secure-SDLC-and-NIST-SSDF.md).

## 4. Why
'AIDLC' is used for two different things, which causes confusion in meetings. A solution architect must know both: how to run projects that *build AI features* (data, models, evaluation, drift) and how teams are starting to *build all software with AI as a teammate*. Each changes roles, risks and what you ask for in a design review.

## 5. What it is
**Two meanings (say which one you mean).**
| | Meaning A: lifecycle of AI/ML/LLM systems | Meaning B: AI-Driven Development Life Cycle (AI-DLC) |
|---|---|---|
| What it is | The stages to build, ship and run a model or LLM application | A software delivery methodology where AI plans, builds and tests, humans decide |
| Who defined it | Industry practice (MLOps, LLMOps, NIST AI RMF, NIST SP 800-218A) | AWS (blog and methodology pages, [web-checked]) |
| Unique concerns | Data quality, evaluation, bias, drift, prompt injection, cost per token | Human oversight, context management, traceability, AI-generated code risk |
| Compare with | SDLC for ordinary software | Agile/Scrum, classic SDLC |

**Analogies (novice).** A: raising a child: you teach with data, test them, set rules, release them into the world and keep supervising. B: a design studio where an AI assistant drafts plans and builds, but the senior architect approves each important decision.

**Part A: stages of an AI system.**
| Stage | Key questions | Outputs |
|---|---|---|
| 1 Frame the problem | Is AI the right tool? What is success? What harm is possible? | Use case, success metrics, risk tier |
| 2 Data | What data, rights, quality, privacy, bias? | Data catalogue, consent and lineage, splits |
| 3 Build or choose model | Build, fine-tune, or call a hosted model? Prompt, RAG or agent? | Prototype, model card draft |
| 4 Evaluate | Accurate, safe, fair, robust enough? | Test sets, metrics, red-team report |
| 5 Secure and govern | Prompt injection, data leakage, access control, compliance | Threat model, guardrails, approvals |
| 6 Deploy | Infrastructure, gateway, rollout, rollback | Versioned model, prompts, indexes, CI/CD |
| 7 Monitor | Quality, drift, cost, abuse, incidents | Dashboards, alerts, feedback loop |
| 8 Improve or retire | When to retrain, replace, shut down? | Retraining plan, deprecation notice |

**Part B: AWS AI-DLC [Web-checked].**
- **Inception phase:** AI turns business intent into requirements, user stories and *units of work* through **Mob Elaboration**: the whole team validates the AI's questions and proposals together.
- **Construction phase:** AI proposes the logical architecture, domain models, code and tests through **Mob Construction**, with the team clarifying technical decisions in real time.
- **Operations phase:** AI applies accumulated context to manage infrastructure as code and deployments, with team oversight.
- Terminology shift: sprints become **bolts** (hours or days), epics become **Units of Work**.
- AI keeps **persistent context** (plans, requirements, design artefacts) in the project repository so work continues across sessions.
- Principle: AI creates plans, asks for clarification and implements; **humans make the critical decisions**. AWS contrasts this with *AI-assisted* (AI helps with isolated tasks) and *AI-autonomous* (AI generates whole applications unsupervised) approaches. Tools named by AWS include Kiro and Amazon Q Developer.

## 6. How it works
**1. Meaning A: the lifecycle loop.**
![Animated diagram: 6. How it works](../images/10-28-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    F[1 Frame problem and risk tier] --> D[2 Data: rights, quality, lineage]
    D --> M[3 Choose or build model: prompt, RAG, fine-tune]
    M --> E[4 Evaluate: accuracy, safety, bias, red team]
    E -->|fails| M
    E -->|passes| G[5 Governance and security sign-off]
    G --> P[6 Deploy with gateway, guardrails, rollback]
    P --> O[7 Monitor: drift, quality, cost, abuse]
    O -->|feedback and incidents| M
    O --> R[8 Retrain, replace or retire]
```

</details>
**2. Meaning A: what changes between classic and AI software.**
![Animated diagram: 6. How it works](../images/10-28-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Classic[Classic software]
        C1[Code + tests] --> C2[Deterministic output] --> C3[Fix bugs by editing code]
    end
    subgraph AI[AI system]
        A1[Code + data + model + prompts] --> A2[Probabilistic output] --> A3[Fix by changing data, prompts, retrieval, model or guardrails]
        A3 --> A4[Continuous evaluation against a test set]
    end
```

</details>
**3. Meaning B: AI-DLC flow [Web-checked].**
![Animated diagram: 6. How it works](../images/10-28-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Inception
        I1[Business intent] --> I2[AI drafts requirements, stories, units of work] --> I3[Mob Elaboration: team validates and corrects]
    end
    subgraph Construction
        C1[AI proposes architecture, domain model] --> C2[Mob Construction: team decides technical choices] --> C3[AI writes code and tests in bolts] --> C4[Human review and approval]
    end
    subgraph Operations
        O1[AI prepares IaC and deployment] --> O2[Team approves] --> O3[Run, monitor, feed context back]
    end
    I3 --> C1
    C4 --> O1
    O3 -.new requirements.-> I1
    REPO[(Repository: plans, requirements, design artefacts as persistent context)] -.read and write.-> I2
    REPO -.-> C1
    REPO -.-> O1
```

</details>
**4. Who does what (Meaning B).**
![Animated diagram: 6. How it works](../images/10-28-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor Team as Product owner, architect, developers
    participant AI as AI agent
    participant Repo as Repository context
    Team->>AI: business intent
    AI->>Team: clarifying questions
    Team-->>AI: answers (Mob Elaboration)
    AI->>Repo: save requirements and units of work
    AI->>Team: proposed design and plan for the next bolt
    Team-->>AI: approve or change
    AI->>Repo: code, tests, decisions log
    AI->>Team: results for review
    Team-->>AI: accept, or request changes
```

</details>
**5. Governance gates for AI-assisted coding (any approach).**
![Animated diagram: 6. How it works](../images/10-28-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[AI-generated change] --> T[Automated tests + SAST + SCA + secret scan]
    T --> H[Human code review: logic, security, licences]
    H --> A[Architecture check against standards]
    A --> M[Merge via normal pipeline: SSDLC gates]
```

</details>

### In short: AI-assisted and spec-driven development
Coding agents such as GitHub Copilot and Claude Code can plan, edit files, run tests and open pull requests. They work best with clear intent and quick checks.

**Spec-driven development** keeps the written specification as the source of truth:
1. **Specify** what and why, with examples and limits.
2. **Plan** the design and the files involved.
3. **Split** into small tasks, each with a test.
4. **Build** one task at a time and review each change.

| Rule | Reason |
|---|---|
| Keep an instructions file in the repository | The agent follows the same standards as the team |
| Let tests and scanners decide, not confidence | Generated code can look right and be wrong |
| Use small pull requests with a human owner | Large ones are not really reviewed |
| No production credentials; run in a sandbox | A mistake or a hidden instruction can cause damage |
| Check new packages | Invented or malicious names exist |

Measure results by delivery time, defects and rework, not by lines generated.

## 7. Need and when to use it
**Use Meaning A's lifecycle** for any product with a model or LLM component, scaled by risk (a marketing text helper needs lighter governance than a credit-decision model). **Consider Meaning B (AI-DLC or similar AI-native methods)** when a team has strong requirements discipline, good automated tests and architects ready to review AI output; it is not a replacement for engineering judgement. **Avoid** AI-autonomous generation of production systems without review, and avoid adopting a new methodology label without changing roles, rituals and controls.

| Question | If yes | If no |
|---|---|---|
| Does the product contain a model or LLM? | Apply Part A stages and the controls in [LLMOps, evaluation and responsible AI](21-LLMOps-Evaluation-and-Responsible-AI.md) | Standard SDLC/SSDLC |
| Do developers use AI coding tools? | Add the governance gates in diagram 5 and update policy | Review policy so shadow use is not invisible |
| Does the organisation want AI to lead planning and construction? | Pilot an AI-DLC-style approach on one low-risk product, measure, then expand | Keep AI-assisted use inside the existing process |
| Is the system high risk (people, money, safety)? | Add impact assessment, human-in-the-loop, auditing | Lighter controls but keep evaluation |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| AI coding assistants and agents | GitHub Copilot (including agent features, verify), Visual Studio and VS Code integration | Kiro, Amazon Q Developer (named in the AWS AI-DLC material) | Gemini Code Assist (verify) | Claude Code, Cursor, JetBrains AI, Cline (verify) |
| Model and prompt lifecycle | Microsoft Foundry (prompt and model management, evaluation, tracing), Azure Machine Learning MLOps | SageMaker (MLOps), Bedrock evaluations | Vertex AI (pipelines, model registry, evaluation) | MLflow, Weights & Biases, Langfuse, DVC |
| Evaluation and red teaming | Foundry evaluations, AI red teaming tools (PyRIT, verify), Content Safety | Bedrock evaluations and Guardrails | Vertex AI evaluation services, Model Armor (verify) | promptfoo, Ragas, garak, NeMo Guardrails |
| Responsible AI governance | Microsoft Responsible AI Standard, Purview, Foundry content filters, model cards | SageMaker Model Cards, Clarify, Bedrock Guardrails | Vertex Model Cards (verify), Explainable AI | NIST AI RMF, ISO/IEC 42001 (verify), Fairlearn |
| Data lineage and quality | Microsoft Purview, Fabric | Glue Data Catalog, DataZone (verify) | Dataplex | OpenLineage, Great Expectations, Marquez |
| Delivery pipeline | GitHub Actions, Azure Pipelines, Bicep/Terraform | CodePipeline, CDK | Cloud Build, Cloud Deploy | GitLab CI, Argo CD |
| Persistent context for AI agents | Repository files such as markdown plans and architecture decision records, agent instruction files | Kiro specs and steering files (verify) | Repository files | Any repository with ADRs and requirement docs |

**Choose Azure** where GitHub, Microsoft Foundry and Azure ML already hold your code, models and governance. **Choose AWS** if you want to follow AI-DLC as AWS defines it with Kiro or Amazon Q Developer and run models on Bedrock/SageMaker. **Choose GCP** where Vertex AI is the model platform. The *methods* (evaluation sets, review gates, persistent context in the repo) are tool-independent.

## 9. How to use it (hands-on, Azure first)
**Part A (build an AI feature the lifecycle way).**
1. Write a one-page use-case brief: users, success metric, harms, risk tier.
2. List data sources with owner, permission, personal-data flag.
3. Create an evaluation set of 30 realistic questions with expected answers and 10 adversarial prompts (injection, off-topic, sensitive).
4. Build the simplest version (prompt only), score it, then add RAG or other changes one at a time and re-score.
5. Put the evaluation in CI so every prompt, model or index change reports a score.
6. Add guardrails and logging; run a small red-team session; record findings.
7. Deploy behind a gateway with rollback; set alerts on quality, cost and abuse; schedule a monthly review.

**Part B (try an AI-DLC style cycle).**
8. Pick a small, low-risk feature. Write the business intent in 5 lines.
9. Ask your AI tool to produce clarifying questions, requirements and units of work as markdown files in the repository; review and correct them as a team (a mini Mob Elaboration).
10. Ask it to propose the design and tests for one unit of work; decide, then let it implement in a short time-boxed 'bolt'.
11. Run the normal pipeline gates (tests, scans, review) before merge.
12. Record time saved, defects found and what the AI got wrong; decide whether to widen use.
- AWS: Kiro or Amazon Q Developer + Bedrock. GCP: Gemini Code Assist + Vertex AI.

## 10. Architecture patterns and a reference scenario
**Reference scenario: claims-triage assistant built with both meanings.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-28-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Delivery[Meaning B: how we build]
        Bi[Intent and risk tier] --> Br[AI drafts requirements and units of work] --> Bt[Team reviews] --> Bc[AI codes and tests in bolts] --> Bg[Pipeline gates]
    end
    subgraph Product[Meaning A: what we build]
        Pd[Data and consent] --> Pm[RAG + model] --> Pe[Evaluation and red team] --> Pr[Release with guardrails] --> Pn[Monitoring and feedback]
    end
    Bg --> Pr
    Pn -.new requirements.-> Bi
    Bt -.decisions log.-> Rp[(Repository context)]
```

</details>
Patterns: *evaluation as a test suite*, *human-in-the-loop for high-impact decisions*, *model and prompt registry*, *decision log in the repo*, *progressive rollout and shadow mode*.

### Worked failure walkthrough: 4,000 new lines, and nobody has read them
1. **What happened.** With an AI assistant, a team built in one week what had been planned for a month. The tests were green.
2. **Signal.** In the fourth week, every small change breaks something else. When asked "why is it done like this?", nobody knows the answer.
3. **Look closer.** The AI had also written the tests. They check what the code **does**, and not what it **should** do. The same calculation of a discount exists in five variants.
4. **Contain.** No new functions for one week. Each part gets a person who reads it, understands it and simplifies it.
5. **Fix.** Small pieces: at most what one person can really read in 20 minutes. First a person writes in simple sentences what must be true, then the AI writes the code.
6. **Prevent.** The rule for every pull request: whoever submits it must be able to explain each part, no matter who or what wrote it.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallbacks for model outages, version pinning, rollback of prompts and indexes; human review path for AI-built code. |
| Security | Prompt-injection and data-leakage defences, least-privilege tools, secret-free prompts, SSDLC gates on AI-generated code, supply-chain checks for AI dependencies. |
| Cost Optimization | Token and compute spend per request and per developer seat; test-time compute and long contexts can be costly; check current pricing. |
| Operational Excellence | Versioned evaluation sets, traces, incident playbooks, decision logs, onboarding for new roles. |
| Performance Efficiency | Right-size models, cache, batch, and keep bolts small so review stays effective. |

## 12. Security, governance and cost
Apply [NIST SP 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/final) (verify link) practices for generative-AI development: protect training data and model weights, track provenance, scan for poisoning, secure prompts and tools. For AI-written code: never paste secrets or proprietary data into unapproved tools, check licences of suggested code, require human review for security-relevant changes, restrict agent permissions (read-only by default, no production credentials), and treat repository files read by agents as an injection surface.

## 13. Common pitfalls and anti-patterns
- Using 'AIDLC' without saying which meaning.
- Shipping without an evaluation set.
- Treating the model as the product and ignoring data, prompts, retrieval and monitoring.
- Letting AI-generated code bypass review because it 'looks right'.
- Persistent context files that nobody maintains and agents trust blindly.
- Adopting rituals (mob sessions, bolts) without changing roles or definition of done.
- No retirement plan for models and prompts.

## 14. Solution Architect decision lens
**Trade-offs:** speed and capability vs control: AI shortens cycles but moves effort to specification, review and evaluation. **Stakeholder questions:** What is the risk tier? How do we measure quality? Who approves AI-made decisions and changes? What context do agents may see? How do we audit what AI did? **Checklist:** [ ] meaning clarified [ ] risk tier [ ] evaluation set in CI [ ] data rights [ ] guardrails and red team [ ] review gates for AI-written code [ ] decision log [ ] monitoring and retirement plan.

## 15. Glossary
- **AIDLC:** AI development life cycle: the steps for building an AI system.
- **AI-DLC:** AWS's method for building software with AI in every step.
- **Inception:** the first phase: agree on what to build.
- **Construction:** the second phase: design, code and test.
- **Operations:** the third phase: release and run.
- **Mob Elaboration:** the whole team refines requirements together with AI.
- **Mob Construction:** the whole team builds together with AI.
- **Bolt:** a very short work cycle of hours or days.
- **Unit of Work:** a set of changes that is saved together.
- **Persistent context:** project knowledge kept in files that the AI reads every time.
- **MLOps:** running machine learning reliably: versions, tests, releases and monitoring.
- **LLMOps:** the same for systems built on language models.
- **Evaluation set:** questions with good answers, used to test every change.
- **Drift:** real data or behaviour slowly moves away from what the model was trained or tested on.
- **Red teaming:** attacking your own system to find its weak points.
- **Model card:** a short description of what a model is for and where it fails.
- **Human-in-the-loop:** a person must approve before something happens.
- **AI-assisted vs AI-autonomous:** a person leads and AI helps, or AI works alone within limits.

## 16. Self-check questions and an exercise
1. Give both meanings of AIDLC.
2. What are the three AI-DLC phases and the ritual in each of the first two?
3. Why is an evaluation set the AI equivalent of a test suite?
4. What is a bolt and how does it differ from a sprint?
5. Which SSDLC gates still apply to AI-written code?
6. Why does AI-DLC store plans in the repository?

**Exercise.** Write a one-page governance policy for AI-assisted coding in your team (allowed tools, data rules, review rules, logging, escalation) and a lifecycle checklist for one AI feature.

**Answers.** 1) Lifecycle of building AI/ML/LLM systems; AWS's AI-Driven Development Life Cycle methodology for building software with AI. 2) Inception (Mob Elaboration), Construction (Mob Construction), Operations. 3) Because outputs are probabilistic, you need a repeatable scored set of cases to detect regressions. 4) A bolt is a short, intense work cycle of hours or days; a sprint is weeks. 5) All: SAST, SCA, secrets, tests, review, signing, deployment gates. 6) So AI and humans share persistent context across sessions and decisions stay traceable. Exercise: policy must cover approved tools, no secrets or customer data in prompts, mandatory human review, licence check, audit trail.

## 17. Further reading
- [aws.amazon.com/blogs/devops/ai-driven-development-life-cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle) (web-checked)
- [aws.amazon.com/lp/ai-dlc](https://aws.amazon.com/lp/ai-dlc) (web-checked)
- NIST SP 800-218A ([csrc.nist.gov](https://csrc.nist.gov), web-checked)
- NIST AI Risk Management Framework ([nist.gov](https://nist.gov), verify)
- OWASP Top 10 for LLM Applications ([genai.owasp.org](https://genai.owasp.org), verify)

## 18. Gaps identified and filled
**Also covered:** both meanings of AIDLC, the stage-by-stage AI system lifecycle, AWS AI-DLC phases and rituals, governance gates for AI-written code, links to SSDLC and NIST SP 800-218A.

---
**Previous:** [The modern AI ecosystem: tool map](27-Modern-AI-Ecosystem-Tool-Map.md) · **Next:** [Microsoft Foundry: the platform for AI apps and agents](29-Microsoft-Foundry-Platform.md) · [Learning path](../LEARNING-PATH.md)
