# 09 Capstone case studies: three architecture packs

**Step 194 of 218** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 8 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Produce a full architecture pack: requirements, context and container diagrams, ADRs, WAF review, risks.
- Practise trade-offs across the whole roadmap.
- Build portfolio evidence.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
Complete most folders; start with [ticketing capstone](../03%20System%20Design/22-Ticketing-Capstone.md).

## 4. Why
Integrating concepts is the real skill. These cases force choices among the topics studied.

## 5. What it is
**Plain language.** Three practice projects, each described as a customer brief you must design.
**Technical definition.** Each case supplies a brief, constraints and prompts; you deliver an architecture pack (see [Architecture documentation and stakeholder skills](../02%20Core%20Azure/11-Architecture-Documentation-and-Stakeholder-Skills.md)).

## 6. How it works
Pack contents:
1. Requirements (functional, quality attribute scenarios, constraints).
2. C4 context + container diagrams (Mermaid).
3. 5–8 ADRs with alternatives.
4. WAF review table per pillar.
5. Security and threat model summary ([Threat modelling](../07%20Containers%20Delivery%20and%20DevSecOps/12-Threat-Modelling.md)).
6. Cost drivers and TCO outline (no invented prices).
7. Risks, assumptions, open questions.

![Animated diagram: 6. How it works](../images/11-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Brief --> Req[Requirements] --> Ctx[C4 context] --> Cont[C4 containers] --> ADR[ADRs] --> WAF[WAF + security + cost] --> Review[Peer review]
```

</details>
**Case A: Retailer modernisation.** 200 stores, on-prem ERP and POS, e-commerce on a monolith, peak seasonal traffic x10. Goals: online scalability, nightly analytics, exit the datacentre in 18 months. Topics: migration ([Cloud migration and modernisation](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Cloud-Migration-and-Modernisation.md)), landing zone, integration, data platform, hybrid connectivity, DR.
**Case B: Regulated document assistant.** A healthcare provider wants a RAG assistant over clinical guidelines and internal policies; data must stay in-region; staff only see documents they may access. Topics: RAG, guardrails, compliance ([Compliance, privacy and data residency](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/13-Compliance-Privacy-and-Data-Residency.md)), Zero Trust, AI security, LLMOps.
**Case C: B2B SaaS analytics product.** 3,000 customers, tiered pricing, per-tenant dashboards, enterprise customers require dedicated data and customer-managed keys. Topics: multi-tenancy, data platform, API design, observability, FinOps, platform engineering.

**Worked answers (try first, then compare):** [A](10-Capstone-A-Worked-Answer-Retailer-Modernisation.md), [B](11-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md), [C](12-Capstone-C-Worked-Answer-B2B-SaaS-Analytics.md). Use the [templates](../templates/README.md) for your own pack.

## 7. Need and when to use it
Use after studying the relevant folders; time-box each case to 6–10 hours. **Avoid** reading solutions first: design, then compare with the reference architectures.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Reference architectures | Azure Architecture Center | AWS Architecture Center | Cloud Architecture Center | Open reference models |
| Diagramming | Mermaid, Visio | Mermaid | Mermaid | Structurizr, draw.io |
| Review practice | Peer review, Azure Well-Architected Review | AWS Well-Architected Tool | Architecture Framework | Mentor review |

Do each case on Azure first; then write a one-page note on what changes on AWS or GCP.

## 9. How to use it (hands-on, Azure first)
For each case:
1. Write clarifying questions and assumptions (do not wait for answers; state them).
2. List quality attribute scenarios with measurable targets.
3. Draw C4 context and container diagrams.
4. Decide key technology options and record ADRs.
5. Run the WAF table and a STRIDE threat model on the main flows.
6. List cost drivers; plan DR with RPO/RTO.
7. Present in 15 minutes; collect feedback; revise.

## 10. Architecture patterns and a reference scenario
Case B reference sketch:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Staff --> Entra[Entra ID + Conditional Access] --> App[Assistant app in-region]
    App --> Search[(AI Search with ACL filters)] & Model[Foundry in-region deployment]
    App --> Guard[Guardrails + audit log]
    Docs[(Document store, CMK)] --> Ingest --> Search
```

</details>

### Worked failure walkthrough: a beautiful pack that fell apart at one question
1. **What happened.** A candidate presented an excellent design, with clean diagrams and good services. The first question was: "What happens if the payment provider does not answer for an hour?"
2. **Silence.** The drawing showed an arrow to the provider, and nothing for the case that the arrow is broken.
3. **How to repair it.** Go along every arrow and write down: what if it is slow, what if it fails, what if the message comes twice? For the shop: accept the order, keep the payment in a queue, and tell the customer honestly.
4. **Prevent.** Before you present, ask a colleague to be unfriendly for 15 minutes. Collect the questions that you could not answer. **These questions are the most valuable part of the whole exercise.**

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Each pack states RPO/RTO and failure modes. |
| Security | Threat model and compliance mapping included. |
| Cost Optimization | Cost drivers and optimisation plan included. |
| Operational Excellence | Operating model: monitoring, runbooks, on-call. |
| Performance Efficiency | Performance targets with load assumptions. |

## 12. Security, governance and cost
Use fictional data only; do not use real customer information in practice packs.

## 13. Common pitfalls and anti-patterns
- Technology lists instead of decisions.
- No quality attribute numbers.
- Skipping risks and trade-offs.
- Overlong packs nobody can review.

## 14. Solution Architect decision lens
**Trade-offs:** breadth vs depth in time-boxed work. **Stakeholder questions:** What would you ask the customer next? Which decision is least reversible? **Checklist:** [ ] requirements [ ] diagrams [ ] ADRs [ ] WAF [ ] threats [ ] cost drivers [ ] risks.

## 15. Glossary
- **Architecture pack:** the set of documents that explains a design.
- **Quality attribute scenario:** a testable sentence about how the system must behave.
- **ADR:** architecture decision record: one decision, its reasons and its consequences.
- **C4:** a way to draw architecture at four levels: context, containers, components and code.
- **STRIDE:** a memory aid for threats: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
- **RPO/RTO:** how much data may be lost, and how long the service may be down.
- **Assumption:** something you treat as true but have not confirmed.
- **Trade-off:** you gain one thing and give up another.

## 16. Self-check questions and an exercise
1. Which decision in Case A is hardest to reverse?
2. How would Case B change if data could leave the region?
3. What tenancy model for Case C's enterprise tier?

**Exercise.** Complete Case A and present it to a peer.

**Answers.** 1) Choosing between rehost and refactor for the ERP-dependent systems / data migration cut-over. 2) Broader model choice and simpler DR; residency control relaxed but still need access control. 3) Dedicated database/stamp with customer-managed keys; pooled for small tenants. Exercise: use the pack contents list.

## 17. Further reading
- [Azure Architecture Center case studies](https://learn.microsoft.com/azure/architecture/browse/) and reference architectures (verify)
- step 46 ticketing capstone

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Presenting to executives](08-Presenting-to-Executives.md) · **Next:** [Capstone A worked answer: retailer modernisation](10-Capstone-A-Worked-Answer-Retailer-Modernisation.md) · [Learning path](../LEARNING-PATH.md)
