# Solution Architect Learning Roadmap

**A free, structured, Microsoft and Azure first learning path for becoming a Solution Architect. It has 194 documents, about 647 study hours and 570+ diagrams. AWS and GCP equivalents are in every topic.**

**Author:** Avinash Vadagaynavar  |  **Information reflects:** December 2026  |  **License:** [MIT](LICENSE)

---

## Who this is for
- **Developers and engineers** moving towards architecture roles, especially on the Microsoft stack (.NET, Azure, Entra ID).
- **Working architects** who want a gap check, a refresher or interview preparation.
- **Teams** that need one shared vocabulary and reading order for cloud, system design, security and AI architecture.
- **Learners of AI systems:** LLMs, RAG, agents, MCP, guardrails and AI security from an architect's point of view.

You do not need prior architecture experience. Every document starts at novice level and builds to architect level.

## What makes it different
| Feature | What you get |
|---|---|
| **Azure first, cloud neutral** | Each topic has an alternatives table: Azure, AWS, GCP and other, with guidance on when another option is the better choice |
| **One teaching structure** | Every document has the same **18 sections**: goals, level path, prerequisites, why, what, how it works (with diagram), when to use it, alternatives, hands-on, patterns and a reference scenario, Well-Architected view, security and cost, pitfalls, decision lens, glossary, self-check questions with answers, further reading and gaps |
| **Visual** | 570+ animated diagrams that explain each flow step by step, with Mermaid source in the documents |
| **Honest about facts** | Prices and limits are never quoted ("check current pricing"). Links and commands that were not verified are marked **verify** |
| **Architect decisions, not just features** | Each document ends with a Solution Architect decision lens: trade-offs, questions to ask and what to check |
| **Hands-on** | Azure CLI, Bicep, C#, Python, YAML and policy examples with placeholders only. No secrets or real credentials |
| **Modern topics** | MCP 2026 specification, agentic AI, AI security, SSDLC and NIST SSDF, .NET 10, Aspire, deployment strategies, Azure service-to-service identity |

## How to use it
1. Open the **[learning path](LEARNING-PATH.md)** and start at step 1, or choose a shorter route (12-week core, AI, or interview).
2. Follow the **Previous** and **Next** links at the end of each document. The step number is at the top.
3. Read the **Novice** sections first, then Practitioner, then Architect (section 2 of each document tells you which).
4. Do the **hands-on** section in a sandbox subscription with a budget alert, and delete the resources afterwards.
5. Answer the **self-check questions** before reading the answers, and do the **checkpoint** at the end of each stage.
6. Write one [decision record](templates/architecture-decision-record.md) per stage, and finish with the [capstones](21%20Solution%20Architect%20Practice/06-Capstone-Case-Studies.md).

## The roadmap
| Stage | You learn | Steps | Hours |
|---|---|---|---|
| [1. Start here](LEARNING-PATH.md#stage-1-start-here) | What an architect works with: the cloud, code, data, HTTP and trade-offs. | 1 to 11 | 35 |
| [2. Core Azure](LEARNING-PATH.md#stage-2-core-azure) | The Azure building blocks and the rules around them. | 12 to 23 | 44.5 |
| [3. System design](LEARNING-PATH.md#stage-3-system-design) | How systems stay fast, correct and available as they grow. | 24 to 42 | 61 |
| [4. APIs, identity and security](LEARNING-PATH.md#stage-4-apis-identity-and-security) | Good APIs, and who may call them. | 43 to 58 | 48 |
| [5. Building applications](LEARNING-PATH.md#stage-5-building-applications) | Data services, .NET and the front end, seen as an architect. | 59 to 72 | 59 |
| [6. Integration and microservices](LEARNING-PATH.md#stage-6-integration-and-microservices) | Splitting systems and connecting the parts safely. | 73 to 88 | 54 |
| [7. Containers, delivery and DevSecOps](LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) | Running and releasing safely. | 89 to 105 | 55 |
| [8. Data, hybrid, migration and other clouds](LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) | The wider enterprise picture. | 106 to 120 | 51 |
| [9. AI foundations and RAG](LEARNING-PATH.md#stage-9-ai-foundations-and-rag) | How models work, and how to ground them in your data. | 121 to 141 | 69 |
| [10. Agents and AI architecture](LEARNING-PATH.md#stage-10-agents-and-ai-architecture) | Tools, agents, MCP, evaluation and running AI in production. | 142 to 165 | 75.5 |
| [11. Architect practice and capstones](LEARNING-PATH.md#stage-11-architect-practice-and-capstones) | The work around the design: money, people, decisions. | 166 to 174 | 35 |
| [12. Interview preparation](LEARNING-PATH.md#stage-12-interview-preparation) | Practise explaining and deciding aloud. | 175 to 194 | 60 |

## Library by topic
The folders group documents by subject, for looking things up. For the reading order, use the learning path.

| # | Folder | Docs | Hours |
|---|---|---|---|
| 1 | [01 Cloud Architecture Foundations](01%20Cloud%20Architecture%20Foundations/README.md) | 21 | 80.5 |
| 2 | [02 Azure Platform Deep Dives](02%20Azure%20Platform%20Deep%20Dives/README.md): SQL, Cosmos DB, Functions, AVD, API Management, Logic Apps, scheduled jobs | 7 | 31 |
| 3 | [03 DotNET on Azure](03%20DotNET%20on%20Azure/README.md): platform, ASP.NET Core, EF Core, resilience, Aspire and Blazor | 5 | 24 |
| 4 | [04 Engineering Fundamentals](04%20Engineering%20Fundamentals/README.md): Git, Python, SQL, DSA, front end with React and Angular | 8 | 31 |
| 5 | [05 System Design Concepts](05%20System%20Design%20Concepts/README.md) | 24 | 77 |
| 6 | [06 API Design](06%20API%20Design/README.md) | 9 | 22 |
| 7 | [07 Auth And Security](07%20Auth%20And%20Security/README.md) | 9 | 28 |
| 8 | [08 Microservices](08%20Microservices/README.md) | 9 | 22 |
| 9 | [09 Containers and Kubernetes](09%20Containers%20and%20Kubernetes/README.md) | 3 | 13 |
| 10 | [10 DevSecOps](10%20DevSecOps/README.md) | 9 | 25 |
| 11 | [11 Data and Integration Architecture](11%20Data%20and%20Integration%20Architecture/README.md) | 8 | 28 |
| 12 | [12 Migration and Platform Topics](12%20Migration%20and%20Platform%20Topics/README.md) | 4 | 12 |
| 13 | [13 AWS for Solution Architects](13%20AWS%20for%20Solution%20Architects/README.md) | 3 | 11 |
| 14 | [14 AI and ML Foundations](14%20AI%20and%20ML%20Foundations/README.md) | 8 | 31 |
| 15 | [15 AI Security](15%20AI%20Security/README.md) | 7 | 18 |
| 16 | [16 MCP](16%20MCP/README.md) | 7 | 17.5 |
| 17 | [17 RAG and Vector Databases](17%20RAG%20and%20Vector%20Databases/README.md) | 6 | 20 |
| 18 | [18 Agentic AI and Frameworks](18%20Agentic%20AI%20and%20Frameworks/README.md) | 5 | 18 |
| 19 | [19 AI Solution Architecture](19%20AI%20Solution%20Architecture/README.md) | 7 | 22 |
| 20 | [20 AI Systems Design and Guardrails](20%20AI%20Systems%20Design%20and%20Guardrails/README.md) | 6 | 22 |
| 21 | [21 Solution Architect Practice](21%20Solution%20Architect%20Practice/README.md): role, business case, RFPs, governance, certifications, capstones with worked answers | 11 | 41 |
| 22 | [22 Interview Preparation](22%20Interview%20Preparation/README.md) | 18 | 53 |

## Repository layout
```text
.
├── LEARNING-PATH.md                reading order: 194 steps, routes and progress checklist
├── 01 ... 22 .../                  documents by topic, each folder with an index
├── templates/                      decision record, design, review, RFP and cost templates
├── docs/                           changelog, service changes, sources and corrections, open gaps
├── CONTRIBUTING.md  CODE_OF_CONDUCT.md  LICENSE  CITATION.cff
└── .github/                        issue and pull request templates
```

## Accuracy, verification and AI assistance
- **Date:** information reflects December 2026. Cloud services, preview features and retirements change quickly, so verify against the official documentation before you act. The [changelog](docs/CHANGELOG.md) lists the facts that were checked against public documentation.
- **Not guaranteed:** commands, SDK calls, policy snippets and links marked **verify** were not executed or opened. Test everything in a non-production environment.
- **Renamed and retired services:** see [docs/SERVICE-CHANGES.md](docs/SERVICE-CHANGES.md).
- **Prices and limits** are deliberately not stated. Use the official pricing pages and calculators.
- **AI assistance:** this material was drafted with the help of an AI assistant (Claude by Anthropic) from the author's study notes and public documentation, and curated by the author. Treat it as a well-structured study aid, not as official vendor guidance.
- **Sources and corrections:** see [docs/SOURCES-AND-CORRECTIONS.md](docs/SOURCES-AND-CORRECTIONS.md). Third-party source material that inspired some topics is **not** redistributed here.

## Known gaps
Microsoft Fabric, security operations, Power Platform and Microsoft 365 have short introductions, not deep dives. SAP on Azure, Azure VMware Solution, high-performance computing, industry architectures and chaos engineering in depth are not covered. See [docs/ROADMAP-AND-GAPS.md](docs/ROADMAP-AND-GAPS.md).

## Contributing
Corrections, updated facts, new topics and translations are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Use an issue for a factual correction ("this retired in ...") and a pull request for larger additions.

## License and citation
Released under the [MIT License](LICENSE) (c) 2026 Avinash Vadagaynavar. If you use it in training material, please credit the author and link back. A [CITATION.cff](CITATION.cff) is provided.
