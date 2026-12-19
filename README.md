# Solution Architect Learning Roadmap

**A free, structured, Microsoft and Azure first learning path for becoming a Solution Architect. It has 156 documents, about 520 study hours and 470+ diagrams. AWS and GCP equivalents are in every topic.**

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
| **Visual** | 470+ Mermaid diagrams (flows, sequences, decision trees) that render directly on GitHub |
| **Honest about facts** | Content is tagged `[From source]` or `[Added]`. Prices and limits are never quoted ("check current pricing"). Links and commands that were not verified are marked **verify** |
| **Architect decisions, not just features** | Each document ends with a Solution Architect decision lens: trade-offs, questions to ask and what to check |
| **Hands-on** | Azure CLI, Bicep, C#, Python, YAML and policy examples with placeholders only. No secrets or real credentials |
| **Modern topics** | MCP 2026 specification, agentic AI, AI security, SSDLC and NIST SSDF, .NET 10, Aspire, deployment strategies, Azure service-to-service identity |

## How to use it
1. **Start at folder 01 and go in numeric order.** The folder number is the step number. Documents inside a folder are numbered the same way.
2. Read the **Novice** sections first, then Practitioner, then Architect (each document's section 2 tells you which sections).
3. Do the **hands-on** section in a sandbox subscription with a budget alert and delete the resources afterwards.
4. Answer the **self-check questions** before reading the answers.
5. Write one **architecture decision record** per document ([Cloud 12](01%20Cloud%20Architecture%20Foundations/12-Architecture-Documentation-and-Stakeholder-Skills.md)) to practise the architect's craft.
6. Finish with the **capstones** ([Practice 06](21%20Solution%20Architect%20Practice/06-Capstone-Case-Studies.md)), which you can start in parallel from step 3.

**Prefer one file?** [`00 Consolidated Reading Pack`](00%20Consolidated%20Reading%20Pack) holds a single Word document (with diagrams as pictures and clickable contents) with every note in reading order.

## The roadmap
| Step | Folder | Docs | Hours | Origin |
|---|---|---|---|---|
| 1 | [01 Cloud Architecture Foundations](01%20Cloud%20Architecture%20Foundations/README.md) | 18 | 67.5 | Added |
| 2 | [02 Azure Platform Deep Dives](02%20Azure%20Platform%20Deep%20Dives/README.md): SQL, Cosmos DB, Functions, AVD | 4 | 19 | Added |
| 3 | [03 DotNET on Azure](03%20DotNET%20on%20Azure/README.md): platform, ASP.NET Core, EF Core, resilience, Aspire and Blazor | 5 | 24 | Added |
| 4 | [04 Engineering Fundamentals](04%20Engineering%20Fundamentals/README.md): Git, Python, SQL, DSA | 4 | 18 | AI Learning Notes |
| 5 | [05 System Design Concepts](05%20System%20Design%20Concepts/README.md) | 23 | 73 | Twitter Learnings, plus Added: architectural styles, architectural patterns, design patterns |
| 6 | [06 API Design](06%20API%20Design/README.md) | 9 | 22 | Twitter Learnings |
| 7 | [07 Auth And Security](07%20Auth%20And%20Security/README.md) | 7 | 21 | Twitter Learnings |
| 8 | [08 Microservices](08%20Microservices/README.md) | 8 | 17 | Twitter Learnings |
| 9 | [09 Containers and Kubernetes](09%20Containers%20and%20Kubernetes/README.md) | 2 | 8 | AI Learning Notes |
| 10 | [10 DevSecOps](10%20DevSecOps/README.md) | 8 | 22 | Twitter Learnings |
| 11 | [11 Data and Integration Architecture](11%20Data%20and%20Integration%20Architecture/README.md) | 8 | 28 | Added |
| 12 | [12 Migration and Platform Topics](12%20Migration%20and%20Platform%20Topics/README.md) | 3 | 10 | Added |
| 13 | [13 AWS for Solution Architects](13%20AWS%20for%20Solution%20Architects/README.md) | 3 | 11 | AI Learning Notes + Added |
| 14 | [14 AI and ML Foundations](14%20AI%20and%20ML%20Foundations/README.md) | 7 | 27 | AI Learning Notes |
| 15 | [15 AI Security](15%20AI%20Security/README.md) | 7 | 18 | Twitter Learnings |
| 16 | [16 MCP](16%20MCP/README.md) | 7 | 17.5 | Twitter Learnings + AI Learning Notes |
| 17 | [17 RAG and Vector Databases](17%20RAG%20and%20Vector%20Databases/README.md) | 6 | 20 | AI Learning Notes |
| 18 | [18 Agentic AI and Frameworks](18%20Agentic%20AI%20and%20Frameworks/README.md) | 4 | 15 | AI Learning Notes |
| 19 | [19 AI Solution Architecture](19%20AI%20Solution%20Architecture/README.md) | 5 | 16 | Added |
| 20 | [20 AI Systems Design and Guardrails](20%20AI%20Systems%20Design%20and%20Guardrails/README.md) | 4 | 16 | AI Learning Notes |
| 21 | [21 Solution Architect Practice](21%20Solution%20Architect%20Practice/README.md): role, business case, RFPs, governance, certifications, capstones | 8 | 29 | Added |
| 22 | [22 AI Interview Preparation](22%20AI%20Interview%20Preparation/README.md) | 4 | 12 | AI Learning Notes |

Dependencies: Cloud 01 → everything; System Design → Microservices and Data/Integration; API Design + Auth → Microservices and DevSecOps; AI and ML Foundations → RAG → Agentic AI → AI Solution Architecture; AI Security + MCP → Agentic AI security; Capstones (Practice 06) are best started in parallel from step 3 onward.

## Repository layout
```text
.
├── 00 Consolidated Reading Pack/   one Word file with everything in reading order
├── 01 ... 22 .../                  learning steps, each with README.md and numbered documents
├── docs/                           changelog, sources and corrections, open gaps
├── CONTRIBUTING.md  CODE_OF_CONDUCT.md  LICENSE  CITATION.cff
└── .github/                        issue and pull request templates
```

## Accuracy, verification and AI assistance
- **Date:** information reflects December 2026. Cloud services, preview features and retirements change quickly, so verify against the official documentation before you act. The [changelog](docs/CHANGELOG.md) lists the facts that were checked against public documentation.
- **Not guaranteed:** commands, SDK calls, policy snippets and links marked **verify** were not executed or opened. Test everything in a non-production environment.
- **Prices and limits** are deliberately not stated. Use the official pricing pages and calculators.
- **AI assistance:** this material was drafted with the help of an AI assistant (Claude by Anthropic) from the author's study notes and public documentation, and curated by the author. Treat it as a well-structured study aid, not as official vendor guidance.
- **Sources and corrections:** see [docs/SOURCES-AND-CORRECTIONS.md](docs/SOURCES-AND-CORRECTIONS.md). The original social-media cards and PDFs that inspired some topics are **not** redistributed here.

## Known gaps
Power Platform and Dataverse, Microsoft 365 and Copilot extensibility, Microsoft Fabric in depth, security operations (Defender, Sentinel), testing and chaos engineering and industry architectures are not yet covered. See [docs/ROADMAP-AND-GAPS.md](docs/ROADMAP-AND-GAPS.md).

## Contributing
Corrections, updated facts, new topics and translations are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Use an issue for a factual correction ("this retired in ...") and a pull request for larger additions.

## License and citation
Released under the [MIT License](LICENSE) (c) 2026 Avinash Vadagaynava. If you use it in training material, please credit the author and link back. A [CITATION.cff](CITATION.cff) is provided.
