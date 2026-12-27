# Solution Architect Learning Roadmap

**A free, structured, Microsoft and Azure first learning path for becoming a Solution Architect. It has 218 documents, about 713 study hours and 600+ diagrams. AWS and GCP equivalents are given wherever a cloud service is involved.**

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
| **Azure first, cloud neutral** | Technical topics have an alternatives table: Azure, AWS, GCP and other, with guidance on when another option is the better choice |
| **One teaching structure** | Every document has the same **18 sections**: goals, level path, prerequisites, why, what, how it works (with diagram), when to use it, alternatives, hands-on, patterns and a reference scenario, Well-Architected view, security and cost, pitfalls, decision lens, glossary, self-check questions with answers, further reading and gaps |
| **Visual** | 600+ animated diagrams that explain each flow step by step, with Mermaid source in the documents |
| **Honest about facts** | Prices and limits are never quoted ("check current pricing"). Links and commands that were not verified are marked **verify** |
| **Architect decisions, not just features** | Each document ends with a Solution Architect decision lens: trade-offs, questions to ask and what to check |
| **Hands-on** | Azure CLI, Bicep, C#, Python, YAML and policy examples with placeholders only. No secrets or real credentials |
| **Modern topics** | MCP 2026 specification, agentic AI, AI security, SSDLC and NIST SSDF, .NET 10, Aspire, deployment strategies, Azure service-to-service identity |

## How to use it
1. Open the **[learning path](LEARNING-PATH.md)** and start at step 1, or choose a shorter route (12-week core, AI, or interview). For the core route there is a [week-by-week plan](docs/STUDY-PLAN-12-WEEKS.md).
2. Follow the **Previous** and **Next** links at the end of each document. The step number is at the top.
3. Read the **Novice** sections first, then Practitioner, then Architect (section 2 of each document tells you which).
4. Do the **hands-on** section in a sandbox subscription with a budget alert, and delete the resources afterwards.
5. Answer the **self-check questions** before reading the answers, and do the **checkpoint** at the end of each stage.
6. Write one [decision record](templates/architecture-decision-record.md) per stage, and finish with the [capstones](11%20Architect%20Practice%20and%20Capstones/09-Capstone-Case-Studies.md).

## The roadmap
| Stage | You learn | Steps | Hours |
|---|---|---|---|
| [1. Start here](01%20Start%20Here/README.md) | What an architect works with: the cloud, code, data, HTTP and trade-offs. | 1 to 11 | 35 |
| [2. Core Azure](02%20Core%20Azure/README.md) | The Azure building blocks and the rules around them. | 12 to 24 | 46.5 |
| [3. System design](03%20System%20Design/README.md) | How systems stay fast, correct and available as they grow. | 25 to 46 | 70 |
| [4. APIs, identity and security](04%20APIs%20Identity%20and%20Security/README.md) | Good APIs, and who may call them. | 47 to 63 | 51 |
| [5. Building applications](05%20Building%20Applications/README.md) | Data services, .NET and the front end, seen as an architect. | 64 to 78 | 63 |
| [6. Integration and microservices](06%20Integration%20and%20Microservices/README.md) | Splitting systems and connecting the parts safely. | 79 to 94 | 54 |
| [7. Containers, delivery and DevSecOps](07%20Containers%20Delivery%20and%20DevSecOps/README.md) | Running and releasing safely. | 95 to 112 | 58 |
| [8. Data, hybrid, migration and other clouds](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/README.md) | The wider enterprise picture. | 113 to 135 | 72 |
| [9. AI foundations and RAG](09%20AI%20Foundations%20and%20RAG/README.md) | How models work, and how to ground them in your data. | 136 to 156 | 69 |
| [10. Agents and AI architecture](10%20Agents%20and%20AI%20Architecture/README.md) | Tools, agents, MCP, evaluation and running AI in production. | 157 to 185 | 90.5 |
| [11. Architect practice and capstones](11%20Architect%20Practice%20and%20Capstones/README.md) | The work around the design: money, people, decisions. | 186 to 198 | 44 |
| [12. Interview preparation](12%20Interview%20Preparation/README.md) | Practise explaining and deciding aloud. | 199 to 218 | 60 |

## Folders and topics
Each stage has its own folder, and the files inside are numbered in reading order, so you can also browse the repository from top to bottom. To look something up by subject, such as Kubernetes or MCP, use [documents by topic](TOPICS.md). For a quick choice, such as "Functions or Container Apps?", use the [one-page decision guides](docs/DECISION-GUIDES.md).

## Repository layout
```text
.
├── LEARNING-PATH.md                reading order: 218 steps, routes and progress checklist
├── TOPICS.md                       the same documents grouped by subject
├── 01 ... 12 .../                  one folder per stage, files numbered in reading order
├── templates/                      decision record, design, review, RFP and cost templates
├── docs/                           decision guides, 12-week plan, changelog, service changes, open gaps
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
Microsoft Fabric, Power Platform and Microsoft 365 have short introductions, not deep dives. An end-to-end project that grows with the roadmap is planned. See [docs/ROADMAP-AND-GAPS.md](docs/ROADMAP-AND-GAPS.md).

## Contributing
Corrections, updated facts, new topics and translations are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Use an issue for a factual correction ("this retired in ...") and a pull request for larger additions.

## License and citation
Released under the [MIT License](LICENSE) (c) 2026 Avinash Vadagaynavar. If you use it in training material, please credit the author and link back. A [CITATION.cff](CITATION.cff) is provided.
