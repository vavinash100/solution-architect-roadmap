# 12 Threat modelling (STRIDE)

**Step 102 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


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
- Threat Modeling Manifesto (threatmodelingmanifesto.org).

## 18. Gaps identified and filled
**Also covered:** Worked ticketing example, LINDDUN, tracking.

---
**Previous:** [OWASP Top 10:2025 and secure coding](11-OWASP-Top-10-and-Secure-Coding.md) · **Next:** [Secrets management](13-Secrets-Management.md) · [Learning path](../LEARNING-PATH.md)
