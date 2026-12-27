# 13 Compliance, privacy and data residency

**Step 125 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. This is architecture guidance, not legal advice; confirm obligations with legal/compliance.

## 1. Title and learning goals
- Translate regulations into architecture requirements.
- Use data classification, residency and key management.
- Gather evidence with policy and logs.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Azure landing zones and governance](../02%20Core%20Azure/01-Azure-Landing-Zones-and-Governance.md); [Hashing, encryption, key management](../04%20APIs%20Identity%20and%20Security/02-Hashing-Encryption-and-Key-Management.md).

## 4. Why
Non-compliance means fines, lost customers and blocked launches. Architecture decides what is possible to prove.

## 5. What it is
**Plain language.** Showing that data is handled according to the rules that apply to you.
**Technical definition.** Frameworks and laws such as GDPR (EU personal data), ISO 27001, SOC 2, PCI DSS (cards), HIPAA (US health data); *data residency* (where data is stored), *sovereignty* (whose laws apply), *data classification*, *DPIA* (data protection impact assessment).

## 6. How it works
1. Identify applicable obligations with legal.
2. Classify data (public, internal, confidential, regulated).
3. Map controls: residency (allowed regions policy), encryption (keys, customer-managed where required), access (RBAC, PIM), retention and deletion, logging, incident response.
4. Provider compliance offerings (audit reports) cover the provider's part; you evidence yours.
5. Continuous compliance: policy, Defender for Cloud regulatory dashboards, audits.

![Animated diagram: 6. How it works](../images/08-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Reg[Regulation] --> Req[Requirements] --> Ctl[Controls: policy, keys, RBAC, logs] --> Evid[Evidence: reports, audit logs] --> Audit[Audit]
    Audit -->|findings| Req
```

</details>

### In short: four rule sets an architect meets
**Full document:** [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md) (step 126).

This is orientation, not legal advice. Confirm with legal or compliance staff.

| Rule set | Covers | Design effect |
|---|---|---|
| **DPDP Act 2023 and Rules 2025 (India)** | Digital personal data | Clear notice and consent, easy withdrawal, erasure, security safeguards, breach notice to people and to the Data Protection Board, parental consent for under-18s |
| **GDPR (EU)** | Personal data of people in the EU | Legal basis, rights requests, impact assessment, notice to the regulator within 72 hours of becoming aware of a reportable breach |
| **PCI DSS** | Payment card data | Do not store card data if a provider can; separate and log what remains |
| **HIPAA (US)** | Health information | Signed agreement with suppliers (BAA), least access, audit trail |

**DPDP dates.** The Rules were notified in November 2025 and start in phases: the Board first, consent managers from November 2026, and the main duties for organisations from **May 2027**. A detailed breach report to the Board is due within 72 hours. Systems being designed now should therefore include consent records, erasure and breach reporting.

**Reusable building blocks:** a data map, a consent record (who, what, when, version), an erase job that also covers copies and search indexes, retention per data type, and a rehearsed breach process.

## 7. Need and when to use it
At design start for regulated data; retrofitting is expensive.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Compliance posture | Defender for Cloud regulatory compliance, Microsoft Purview | Security Hub, Audit Manager | Security Command Center | Vanta/Drata (verify) |
| Residency control | Azure Policy allowed locations | SCPs/Region controls | Org Policy resource locations | n/a |
| Customer-managed keys | Key Vault / Managed HSM | KMS / CloudHSM | Cloud KMS / HSM | HashiCorp Vault |
| Provider audit reports | Service Trust Portal | AWS Artifact | Compliance Reports Manager | n/a |
| Sovereign options | EU Data Boundary, sovereign clouds (verify offerings) | European Sovereign Cloud (verify) | Sovereign controls (verify) | n/a |

## 9. How to use it (hands-on, Azure first)
1. Assign the allowed-locations policy at the landing zone management group.
2. Tag and label data classes; use Purview for discovery (verify scope).
3. Enable customer-managed keys for storage/SQL if required; store keys in Key Vault with purge protection.
4. Turn on diagnostic logs to a central workspace with retention matching the requirement.
5. Enable a regulatory standard in Defender for Cloud and track findings.
6. Document data flows and complete a DPIA where required.

## 10. Architecture patterns and a reference scenario
EU customer data stays in EU:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    EU[EU users] --> FD[Front Door] --> AppEU[App in EU region] --> DBEU[(DB EU, CMK)]
    Policy[Policy: allowed regions = EU] -.enforces.-> AppEU & DBEU
    Log[(Central logs, EU workspace)]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | DR region must meet residency rules too. |
| Security | Core controls. |
| Cost | HSM, retention and compliance tooling add cost. |
| Operations | Evidence automation. |
| Performance | Regional placement may add latency. |

## 12. Security, governance and cost
Privacy by design; data subject requests (find, export, delete); processors and sub-processors list; breach notification process.

## 13. Common pitfalls and anti-patterns
- Assuming provider certification equals your compliance.
- Backups or analytics copies outside the allowed region.
- Personal data in logs.
- No deletion mechanism.

## 14. Solution Architect decision lens
**Trade-offs:** compliance rigidity vs agility and cost. **Ask:** Which laws apply? Where are users and data? Who is controller/processor? **Checklist:** [ ] obligations listed [ ] classification [ ] residency policy [ ] keys [ ] logs [ ] deletion process.

## 15. Glossary
- **GDPR:** the EU law on personal data.
- **DPIA:** a study of the risks to people before you use their data in a new way.
- **Residency:** where data is stored.
- **Sovereignty:** which country's laws and people control the data.
- **Controller:** the organisation that decides why personal data is used.
- **Processor:** the organisation that handles the data for the controller.
- **CMK:** an encryption key that you control.
- **HSM:** hardware security module: a device that keeps keys and never gives them out.
- **Retention:** how long data is kept.
- **Classification:** marking data by how sensitive it is, or sorting things into classes.

## 16. Self-check questions and an exercise
1. Residency vs sovereignty?
2. Does provider certification make you compliant?
3. Why include DR in residency?
**Exercise.** Map GDPR "right to erasure" to architecture.
**Answers.** 1) Where data sits vs which laws govern it. 2) No, shared responsibility. 3) Failover copies are still data. Exercise: identify all stores, backups, logs; build deletion workflow and retention.

## 17. Further reading
- [Microsoft Service Trust Portal](https://servicetrust.microsoft.com/); [GDPR text](https://eur-lex.europa.eu/eli/reg/2016/679/oj) ([eur-lex.europa.eu](https://eur-lex.europa.eu)); verify links.

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [High-performance computing on Azure](12-High-Performance-Computing-on-Azure.md) · **Next:** [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md) · [Learning path](../LEARNING-PATH.md)
