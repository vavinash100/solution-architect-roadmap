# 12 Threat modelling (STRIDE)

**Step 106 of 218** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026.

## 1. Title and learning goals
- Run a lightweight threat-modelling session.
- Apply STRIDE to a data-flow diagram.
- Turn threats into tracked mitigations.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Foundations](08-DevSecOps-Foundations.md); [Security and trust boundaries](../03%20System%20Design/16-Security-and-Trust-Boundaries.md).

## 4. Why
Many flaws are design flaws no scanner can find. An hour of modelling early avoids weeks of rework.

## 5. What it is
**Plain language.** Asking "what can go wrong?" before building.
**Technical definition.** A structured analysis of a system's assets, entry points and trust boundaries to find threats and choose mitigations. *STRIDE*: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.

**Analogy.** Before a holiday you walk around the house: door, windows, garage, the neighbour with the key. For each one you ask, "how could someone get in, and what do I do about it?" That is threat modelling. You do not need to be a burglar to do it well.

## 6. How it works
Four questions: What are we building? What can go wrong? What will we do about it? Did we do a good job?
1. Draw a data-flow diagram (processes, stores, external entities, flows, trust boundaries).
2. For each element and flow, walk STRIDE.
3. Rate risk (likelihood × impact; or DREAD-like, simple high/med/low).
4. Choose mitigations: prevent, detect, accept, transfer; create backlog items.
5. Review at design changes.

| STRIDE | Violates | Typical mitigation |
|---|---|---|
| Spoofing | Authentication | MFA, mTLS |
| Tampering | Integrity | Signatures, TLS, validation |
| Repudiation | Non-repudiation | Audit logs |
| Information disclosure | Confidentiality | Encryption, access control |
| Denial of service | Availability | Rate limits, scaling |
| Elevation of privilege | Authorisation | Least privilege, checks |

![Animated diagram: 6. How it works](../images/07-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User: external] -->|HTTPS| W[Web app]
    W -->|SQL| D[(Database)]
    W -->|API| P[Payment provider: external]
    subgraph TB1[Trust boundary: internet to app]
      U
    end
```

</details>

### Walk through it: 30 minutes for the password reset
The shop adds "I forgot my password". The customer enters an email address and receives a link.

**1. Draw it.** Browser → website → database. Website → email service → the customer's inbox. The **trust boundaries** are between the browser and the website, and between the website and the email service.

**2. Ask the six STRIDE questions.**

| Threat | In this feature | What we do |
|---|---|---|
| **S**poofing | Someone resets another person's password | The link goes only to the stored address |
| **T**ampering | Changing the user id in the link | The link holds only a random code, no id |
| **R**epudiation | "I never changed it" | Log the event, and send a message after the change |
| **I**nformation disclosure | "This email is unknown" tells who is a customer | The same answer in both cases |
| **D**enial of service | 10,000 reset emails to one person | A limit per address and per hour |
| **E**levation of privilege | An old link still works after a year | Valid for 30 minutes, and only once |

**3. Decide.** Six risks and six small tasks, each with a name next to it. It took half an hour, and all of it could still be changed easily, because nothing was built.

**When to do it:** for new features that touch money, personal data, sign-in or an outside connection, and when a boundary changes. Not for a new button colour.

## 7. Need and when to use it
New systems, major changes, handling sensitive data. Keep it light for small changes.

## 8. Alternatives comparison
| Capability | Azure / Microsoft | AWS | GCP | Other |
|---|---|---|---|---|
| Tools | Microsoft Threat Modeling Tool (verify current status), Threat Dragon | AWS Threat Composer | n/a | OWASP Threat Dragon, IriusRisk, pytm |
| Methods | STRIDE, PASTA, LINDDUN (privacy) | same | same | same |

## 9. How to use it (hands-on, Azure first)
1. Gather architects, developers, a tester; 60–90 minutes.
2. Draw the DFD (Threat Dragon or whiteboard).
3. Table: element | threat | STRIDE | mitigation | owner | ticket.
4. Add the highest risks to the backlog; mark accepted risks with an approver.
5. Store the model in the repo (`docs/threat-model.md` or JSON).
- AWS: Threat Composer. GCP: same method with any tool.

## 10. Architecture patterns and a reference scenario
Ticketing checkout: spoofing of buyer (mitigation: Entra login, MFA), tampering with price (server-side pricing), repudiation of payment (audit log), disclosure of card data (tokenised provider), DoS at sale (waiting room, limits), elevation via admin API (separate role, PIM).

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    DFD --> STRIDE[STRIDE per element] --> Risks[Rated risks] --> Backlog[Mitigation tickets] --> Review[Re-review on change]
```

</details>

### Worked failure walkthrough: the forgotten boundary
1. **What happened.** The team modelled the whole shop with care, except for the "small" monthly export to an accountant, because it was "only a file".
2. **The file** was sent by email and contained names, addresses and orders.
3. **Signal.** The accountant's mailbox was broken into. The shop heard about it from the newspaper.
4. **Why.** The export was not on the diagram, so nobody asked a question about it.
5. **Fix.** Send no file: give the accountant a login with a read-only report. Leave out names, which the accountant never needed.
6. **Prevent.** Begin every session with the question: "**Where does data leave our system?** Include files, emails, backups, logs and support tools."

**A second failure: a list without owners.** 40 threats were found and none was handled. **Fix:** at the end of the meeting, every accepted risk has a name and every task has a ticket. Otherwise the meeting is not over.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | DoS threats feed resilience. |
| Security | Core. |
| Cost | Cheapest at design time. |
| Operations | Detection requirements from repudiation threats. |
| Performance | Limits sized from DoS analysis. |

## 12. Security, governance and cost
Keep models versioned; link to risk register; privacy review (LINDDUN) for personal data.

## 13. Common pitfalls and anti-patterns
- One-off model never updated.
- No trust boundaries on the diagram.
- Listing threats without owners.
- Security team alone, not developers.

## 14. Solution Architect decision lens
**Trade-offs:** depth vs time. **Ask:** What are the crown jewels? Who are the adversaries? **Checklist:** [ ] DFD [ ] STRIDE pass [ ] ranked risks [ ] tickets [ ] review trigger.

## 15. Glossary
- **Threat:** something that could cause harm.
- **Vulnerability:** a weakness that a threat can use.
- **Risk:** how likely harm is, and how bad it would be.
- **DFD:** data flow diagram: where data comes from, goes to and is stored.
- **Trust boundary:** the line where data moves between areas of different trust.
- **STRIDE:** a memory aid for threats: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
- **Mitigation:** an action that makes a risk smaller.
- **Residual risk:** the risk that is left after your actions.

## 16. Self-check questions and an exercise
1. Which STRIDE letter is "pretending to be someone else"?
2. Where do threats concentrate?
3. What is residual risk?
**Exercise.** Threat-model a password reset flow.
**Answers.** 1) Spoofing. 2) At trust-boundary crossings and data stores. 3) Risk remaining after mitigation. Exercise: enumeration, token guessing, email takeover, replay, rate limits; mitigations include single-use expiring tokens.

## 17. Further reading
- Adam Shostack, *Threat Modeling: Designing for Security* (book).
- OWASP Threat Modeling Cheat Sheet.
- Threat Modeling Manifesto ([threatmodelingmanifesto.org](https://threatmodelingmanifesto.org)).
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) and the [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/) (verify).

## 18. Gaps identified and filled
**Also covered:** Worked ticketing example, LINDDUN, tracking.

---
**Previous:** [OWASP Top 10:2025 and secure coding](11-OWASP-Top-10-and-Secure-Coding.md) · **Next:** [Secrets management](13-Secrets-Management.md) · [Learning path](../LEARNING-PATH.md)
