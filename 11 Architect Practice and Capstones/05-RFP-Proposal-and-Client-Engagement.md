# 05 RFPs, proposals and client engagement

**Step 176 of 204** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 3 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Analyse an RFP and write a solution response.
- Run discovery workshops and manage requirements.
- Define scope, assumptions, risks and commercial models.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Business case](03-Business-Case-TCO-and-Estimation.md); [Architecture documentation and stakeholder skills](../02%20Core%20Azure/10-Architecture-Documentation-and-Stakeholder-Skills.md).

## 4. Why
Pre-sales and consulting architects win or lose work on clarity of scope, honesty about assumptions and credibility of the design.

## 5. What it is
**Plain language.** Understanding what a customer needs, proposing a solution, and agreeing what will and will not be delivered.
**Technical definition.** *RFP/RFI/RFQ*; *SOW* (statement of work); *assumptions*, *constraints*, *dependencies*; commercial models: fixed price, time and materials, capped T&M, managed service; *SLA*/*SLO* commitments.

**Analogy.** Renovating a kitchen. You say "a new kitchen". The builder thinks of cupboards, and you think of cupboards, floor, light and new pipes. A good offer writes down **what is not included**. It is less friendly on the first day, and it saves the friendship.

## 6. How it works
![Animated diagram: 6. How it works](../images/11-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    RFP[RFP received] --> Qual[Qualify: bid / no-bid] --> Disc[Discovery + clarifying questions] --> Sol[Solution design + estimate] --> Prop[Proposal + SOW] --> Rev[Peer + risk review] --> Sub[Submit] --> Neg[Negotiate]
```

</details>
1. Bid/no-bid: fit, capability, risk, margin.
2. Extract requirements into a traceability matrix (requirement → design element → test).
3. Ask clarifying questions in writing.
4. Design options with a recommended one; state assumptions explicitly.
5. Estimate with ranges, risks and contingencies.
6. Peer review (security, delivery, commercial).
7. Submit; manage change requests after award.

### Walk through it: a sentence in the request
The request says: "The system must be fast and always available."

You cannot build or test this sentence. Turn it into questions, in writing:

| Question | Answer from the customer |
|---|---|
| Fast for what? | The search |
| How fast, and for how many people at once? | Under 2 seconds, 500 people |
| "Always": also on Sunday at 3 a.m.? | No. 6:00 to 22:00 |
| What does one hour of downtime cost you? | "We would send people home" |

Now you can write: "95 percent of searches answer in under 2 seconds with 500 users at the same time. Available 99.9 percent of the time between 6:00 and 22:00, measured each month." This can be designed, priced and tested.

**Check the promise with arithmetic.** Your solution uses three services in a row, each with 99.9 percent. Together: 0.999 × 0.999 × 0.999 = **99.7 percent**. You cannot promise 99.9 with this design. Better to find out now.

**Write assumptions as sentences that can be wrong:** "We assume that the customer delivers the product data by 1 March in the agreed format." If this does not happen, you have a reason to talk about time and money.

## 7. Need and when to use it
Use for any formal engagement. **Avoid** committing to fixed price on unclear scope without discovery, or promising SLAs the design cannot meet (compute composite SLA first).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Partner programmes/programmes | Microsoft partner resources (verify) | AWS Partner Network | Google Cloud Partner Advantage | Independent consulting |
| Reference architectures | Azure Architecture Center | AWS Architecture Center | Cloud Architecture Center | Industry accelerators |
| Requirements tools | Azure DevOps/GitHub Projects, Jira | same | same | Confluence, Notion |

Use the provider's reference architectures to speed credible designs; state when you deviate and why.

## 9. How to use it (hands-on, Azure first)
1. Build a requirements matrix with ID, source, priority (MoSCoW), type (functional/non-functional), acceptance criteria.
2. Prepare 15 discovery questions (users, volumes, SLAs, data residency, integrations, constraints, timeline, budget).
3. Draft the solution section: context diagram, container diagram, key decisions, risks.
4. Write the assumption list and exclusions.
5. Compute composite SLA: multiply component availabilities (for example two 99.9% in series ≈ 99.8%).

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Cust[Customer needs] --> Matrix[Requirements matrix] --> Design[Solution + ADRs] --> Est[Estimate + risks] --> SOW[SOW + assumptions]
    SOW -->|change request process| Delivery
```

</details>

### Worked failure walkthrough: "but that was obvious!"
1. **What happened.** Fixed price, six months. In month five the customer asked: "And when do the ten years of old orders come into the new system?"
2. **The offer** said nothing about it. The customer thought that it was obvious, and so did the team, in the other direction.
3. **What now?** Do not argue about who was right. Estimate it, and offer three ways: only two years, all of them later, or all of them now with a change request.
4. **The cost.** Even with a good solution, six weeks of trust are gone.
5. **Prevent.** A fixed list for every offer, with yes or no for each: data migration, training, old interfaces, test data, support after the start, languages, accessibility. And a section "**Not included**", which you read aloud together in the meeting.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Availability promises backed by design and tested DR. |
| Security | Security requirements traced to controls. |
| Cost Optimization | Cost model transparent; run costs separated from build. |
| Operational Excellence | Operating model and handover defined. |
| Performance Efficiency | Performance targets and test approach. |

## 12. Security, governance and cost
Protect customer confidential information; contract terms on data processing, IP and liability go through legal.

## 13. Common pitfalls and anti-patterns
- Accepting requirements as given without challenge.
- Unstated assumptions.
- Over-promising SLAs.
- No change control.

## 14. Solution Architect decision lens
**Trade-offs:** win probability vs delivery risk; fixed price vs flexibility. **Stakeholder questions:** What outcome does the customer value? What is out of scope? **Checklist:** [ ] bid decision [ ] requirement matrix [ ] assumptions [ ] SLA maths [ ] review done.

## 15. Glossary
- **RFP:** request for proposal: a customer asks for offers.
- **RFI:** request for information: an earlier, looser question.
- **SOW:** statement of work: what will be delivered, when and for how much.
- **MoSCoW:** must, should, could and won't have: a way to rank needs.
- **Traceability matrix:** a table that connects each requirement with design and test.
- **Assumption:** something you treat as true but have not confirmed.
- **Change request:** a formal change to what was agreed.
- **SLA:** service level agreement: the provider's promise, with a credit if it is missed.
- **Fixed price:** one price for an agreed result.
- **T&M:** time and materials: you pay for the hours used.

## 16. Self-check questions and an exercise
1. What goes in a SOW?
2. Why list assumptions?
3. How compute availability of serial components?

**Exercise.** Write five clarifying questions for an RFP stating 'highly available, secure, cheap'.

**Answers.** 1) Scope, deliverables, timeline, responsibilities, acceptance, assumptions, commercial terms. 2) They define when scope or price changes. 3) Multiply availabilities. Exercise: target availability and RTO/RPO? data classification? peak users? budget range? existing systems/integrations?

## 17. Further reading
- Microsoft partner and Azure Architecture Center resources (verify)
- PMI/BABOK guides for requirements (verify)

- [Templates in this repository](../templates/README.md): RFP response and cost estimate.

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Microsoft licensing, agreements and commercial models](04-Microsoft-Licensing-Agreements-and-Commercial-Models.md) · **Next:** [Architecture governance and technical debt](06-Architecture-Governance-and-Technical-Debt.md) · [Learning path](../LEARNING-PATH.md)
