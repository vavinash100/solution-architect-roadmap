# 14 Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA

**Step 126 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Say which of four important rule sets could apply to a project.
- Turn a sentence from a law into a control, a test and a piece of evidence.
- Design notice, deletion and incident reporting so that they work on a bad day.
- Know where your work ends and the lawyer's begins.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Compliance, privacy and data residency](13-Compliance-Privacy-and-Data-Residency.md) and [Hashing, encryption, key management](../04%20APIs%20Identity%20and%20Security/02-Hashing-Encryption-and-Key-Management.md).

## 4. Why
"Are we compliant?" is a question that nobody can answer. "Can we delete Mr Rao's data from every system within the deadline, and prove it?" can be tested.

The architect's job is to turn the first question into many of the second kind. Laws use words such as "reasonable" and "appropriate". Systems need decisions. **This document explains the technical side. It is not legal advice, and the decision about what applies to you belongs to a lawyer or a privacy officer.**

## 5. What it is
**Plain language.** Compliance means keeping to the rules that apply to you, **and being able to prove it**.

**Analogy.** Food safety in a restaurant. It is not enough that the fridge is cold. There is a limit (*requirement*), a fridge (*control*), a thermometer (*test*) and a list with times and signatures (*evidence*). Without the list, the inspector must assume that nobody looked.

**Four rule sets**

| | DPDP | GDPR | PCI DSS | HIPAA |
|---|---|---|---|---|
| What | Data protection law, India | Data protection law, EU | Security standard of the card industry | Health data law, USA |
| Protects | Digital personal data | Personal data | Card data | Health information that can be linked to a person |
| Applies to | Processing in India, and services offered to people there | Organisations in the EU, and services offered to people there | Everyone who stores, processes or transmits card data | Health providers, insurers and their service partners |
| Comes from | The state | The state | Contracts with banks and card brands | The state |

**It is where the people are that counts,** and often not where your company or your server is.

**Two roles you must know.** The one who decides why and how data is used (*controller*; in India *data fiduciary*), and the one who processes it on their behalf (*processor*). The cloud provider is usually a processor. The responsibility stays with you.

## 6. How it works
![Animated diagram: From a sentence in a law to proof](../images/08-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    R["Rule: delete when not needed"]
    D["Decision: 90 days, by legal"]
    C["Control: daily job deletes"]
    T["Test: anything older?"]
    E["Evidence: cannot be changed"]
    A["Auditor: a stranger can check"]
    R -->|"1. Legal and the owner turn words into a number"| D
    D -->|"2. The team builds a control for it"| C
    C -->|"3. Every night a test looks for data that is too old"| T
    T -->|"4. The result is stored with its date"| E
    E -->|"5. The auditor sees proof and not a promise"| A
```

</details>

*A rule becomes a decision, a control, a test and evidence.*

### The path of one requirement
| Step | Example |
|---|---|
| Rule | "Data is erased when it is no longer needed" |
| Decision | Delivery addresses: 90 days after delivery. Invoices: as long as tax law asks |
| Control | A daily job deletes; the backup expires after 35 days |
| Test | Every night: are there addresses older than 90 days? |
| Evidence | The result of the test, stored where nobody can change it |

### What the four ask of the architecture
| Topic | DPDP | GDPR | PCI DSS | HIPAA |
|---|---|---|---|---|
| Permission | Consent with a clear notice, or a listed legitimate use | One of six legal grounds | n/a | Rules for use and disclosure |
| Rights of people | Access, correction, erasure, complaint, nominating someone | Access, correction, erasure, portability, objection | n/a | Access, amendment |
| Reporting a breach | To the Board without delay, with details within 72 hours, and to the people concerned | To the authority within 72 hours if there is a risk; to people if the risk is high | To the bank and card brands, by contract | To people without unreasonable delay, at most 60 days |
| Contract with suppliers | Yes | Data processing agreement | Written responsibilities | Business associate agreement (BAA) |

**Status, checked December 2026.**
- **DPDP:** the Rules were published in November 2025. The part about consent managers has applied since 13 November 2026. The main duties apply from **13 May 2027**.
- **HIPAA:** a stricter Security Rule was **proposed** in January 2025. It is still not final, although many websites say so. Encrypt and use strong sign-in anyway.
- **PCI DSS:** version 4.0.1 is the current one (verify).

## 7. Need and when to use it
**Find out what applies, with five questions**
1. Whose data is it, and where do these people live?
2. Which kinds: health, cards, children, location?
3. Do we decide about the use, or do we work for somebody else?
4. Where is it stored, and **from where is it accessed**?
5. Which contracts demand more than the law?

**The best control is less data.** What you never collect, you need not protect, report or delete. The strongest example is a card payment: if the customer enters the number on the payment provider's page, most of PCI DSS does not reach your systems.

## 8. Alternatives comparison
| Need | Azure and Microsoft | AWS | GCP |
|---|---|---|---|
| Reports of the provider's own audits | Service Trust Portal | AWS Artifact | Compliance Reports Manager |
| Checks against a standard | Defender for Cloud, Azure Policy | Security Hub, Config, Audit Manager | Security Command Center |
| Finding personal data | Microsoft Purview | Macie | Sensitive Data Protection |
| Requests from people | Microsoft Priva | Partner products | Partner products |
| Records that cannot be changed | Blob Storage with immutability | S3 Object Lock | Bucket Lock |
| Own keys | Key Vault, Managed HSM | KMS, CloudHSM | Cloud KMS, Cloud HSM |

**A provider's certificate covers the provider's part.** The bank vault may be certified. If you leave the door open, that does not help you.

## 9. How to use it (hands-on, Azure first)
**Goal:** a test that finds old data, and evidence that can be shown to an auditor.
```python
from datetime import date

TODAY = date(2026, 12, 27)
RULES = {                                          # decided with legal, not by developers
    "delivery_address": (90, "R-07"),
    "support_chat": (365, "R-09"),
    "invoice": (8 * 365, "R-12"),
}
records = [
    ("delivery_address", "C-104", date(2026, 11, 30), False),
    ("delivery_address", "C-088", date(2026, 7, 2), False),
    ("support_chat", "C-051", date(2025, 3, 1), True),       # True = legal hold
    ("invoice", "C-088", date(2024, 5, 9), False),
    ("photo", "C-104", date(2026, 1, 5), False),
]


def decide(kind, created, hold):
    if kind not in RULES:
        return "NO RULE: ask the owner"
    days, rule = RULES[kind]
    if (TODAY - created).days <= days:
        return f"keep ({rule})"
    return f"keep, legal hold ({rule})" if hold else f"DELETE ({rule})"


for kind, customer, created, hold in records:
    print(f"{TODAY} {customer} {kind:17} {decide(kind, created, hold)}")
```
```text
2026-12-27 C-104 delivery_address  keep (R-07)
2026-12-27 C-088 delivery_address  DELETE (R-07)
2026-12-27 C-051 support_chat      keep, legal hold (R-09)
2026-12-27 C-088 invoice           keep (R-12)
2026-12-27 C-104 photo             NO RULE: ask the owner
```
**Look at the last line.** Photos have no rule. In most companies this is the most valuable result: data that nobody decided about.

**In Azure**
1. Assign the initiative for your standard in *Azure Policy*, first with the effect *Audit*.
2. Classify the databases with *Purview*.
3. Store the results of the tests in a container with an immutability policy.
4. Download the provider's reports from the Service Trust Portal, and read the part "**what the customer must do**".

## 10. Architecture patterns and a reference scenario
**Reference scenario.** The shop sells to India and the EU. Decisions: one design that follows the stricter rule in each case. EU data stays in an EU region, and Indian data in India. Card numbers never touch the shop (payment page of the provider). Each table has an owner, a purpose and a period. A deletion request starts one workflow that calls all systems and collects their confirmations.

### Worked failure walkthrough: deleted, but not gone
![Animated diagram: One request must reach every copy](../images/08-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P["Customer: please delete me"]
    W["Workflow: list of all systems"]
    S["Shop: account"]
    M["Marketing: often forgotten"]
    I["Search, exports: often forgotten"]
    B["Backup: expires; repeat on restore"]
    P -->|"1. One request starts one workflow"| W
    W -->|"2. The account is removed"| S
    W -->|"3. The marketing tool confirms too"| M
    S -->|"4. Search index and exported files follow"| I
    B -.->|"5. A restored backup can bring the data back"| M
```

</details>

*Deleting the account is only the first of five places.*

1. **What happened.** A customer asked for deletion. Support deleted the account and confirmed it.
2. **Signal.** Three months later she received an advertisement. She complained to the authority.
3. **Why.** Her address was still in the marketing tool, in the search index and in a spreadsheet for a campaign. Later, a restored backup had even brought back the account.
4. **Contain.** Stop all campaigns to her, and answer the authority on time and truthfully.
5. **Fix.** Delete in all five places. Keep a *suppression list* with a fingerprint of the address, so that she is not added again.
6. **Prevent.** One workflow with a list of all systems. **After every restore, all deletions since the backup are repeated.** Exports expire after 30 days.

**A second failure: the clock for reporting.** A breach was found on Friday evening, and the privacy officer heard about it on Tuesday. The 72 hours had almost passed. **Fix:** the runbook for incidents asks in the first hour: "Could personal data be involved?" If yes, the privacy officer is called, also at night.

## 11. Well-Architected view
| Pillar | Contribution |
|---|---|
| Reliability | Backups, and deletions that survive a restore |
| Security | Encryption, narrow access, records |
| Cost optimization | Less data costs less to store and to protect |
| Operational excellence | Tests every night in place of a panic before the audit |
| Performance efficiency | Smaller tables; location limits which regions you can use |

## 12. Security, governance and cost
- **Three people belong in the project from the first week:** legal or privacy, security, and the owner of the data.
- **Test data is real data** if it came from production. Mask it or generate it.
- **Logs contain personal data** surprisingly often: email addresses, tokens, whole requests.
- **Support from abroad** can count as a transfer to another country, even if the server stays at home.
- **Cost drivers:** audits, tools, long storage of evidence and people's time. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| "Azure is certified, so we are too" | Your part is missing | Read the shared responsibilities |
| Consent for everything | People are asked too often, and it may be the wrong ground | Choose the ground for each purpose |
| Encryption as the answer to every question | Access rights stay too wide | Encryption and access and deletion |
| Evidence collected once a year | Two months of panic | Automatically, every day |
| Copying a rule from a blog | Wrong dates and invented duties | The original text and a lawyer |

## 14. Solution Architect decision lens
**Trade-offs.** Keeping data for analysis against the duty to delete. One global system against rules for each country.

**Ask:** Which rule asks for this? Who decided the period? How would we prove it to a stranger? What happens after a restore?

**Checklist:**
- [ ] A list of data with purpose, ground, owner, place and period.
- [ ] A table: rule, control, test, evidence.
- [ ] Deletion tested end to end, including after a restore.
- [ ] A reporting path with telephone numbers, also for weekends.
- [ ] Contracts with every supplier that sees the data.

## 15. Glossary
- **Personal data:** information about a person who can be identified.
- **Controller (data fiduciary):** decides why and how data is used.
- **Processor:** handles data on somebody's behalf.
- **Legal ground:** the reason that makes the use lawful, such as a contract or consent.
- **DPDP:** India's Digital Personal Data Protection Act.
- **GDPR:** the EU's General Data Protection Regulation.
- **PCI DSS:** the security standard for card data.
- **HIPAA:** the US law on health information.
- **PHI (protected health information):** health data that can be linked to a person, under HIPAA.
- **BAA:** the contract with a service partner under HIPAA.
- **Control:** a measure that fulfils a requirement.
- **Evidence:** proof that a control works.
- **Legal hold:** data that must not be deleted because of a legal case.
- **Suppression list:** a list of people who must not be contacted or added again.

## 16. Self-check questions and an exercise
1. Your company is in India and sells to people in France. Which law could apply in addition?
2. What is missing if you have a control but no evidence?
3. How does a payment page of the provider help with PCI DSS?
4. A backup is restored. What must happen with the deletions?

**Exercise.** Take this requirement: "Only authorised people may see health data." Write a control, a test and a piece of evidence.

**Answers.** 1) GDPR. 2) You cannot prove that it works. 3) Card numbers do not reach your systems, so far fewer requirements apply to you. 4) All deletions since the backup are repeated. Exercise, one good answer: control: access only through the group "Treatment team", with approval and an end date of 90 days. Test: every night, compare the members with the list of the personnel department. Evidence: the result with date, stored unchangeably, and the monthly signature of the head of department.

## 17. Further reading
- [GDPR, official text](https://eur-lex.europa.eu/eli/reg/2016/679/oj) (EUR-Lex, verify).
- [Digital Personal Data Protection Act and Rules](https://www.meity.gov.in/) (Ministry of Electronics and IT, India; search there for the text, verify).
- [PCI DSS document library](https://www.pcisecuritystandards.org/document_library/) (PCI SSC, verify).
- [HIPAA for professionals](https://www.hhs.gov/hipaa/for-professionals/index.html) (US HHS, verify).
- [Microsoft Service Trust Portal](https://servicetrust.microsoft.com/).

## 18. Gaps identified and filled
**Also covered:** a retention test in code, dates as of December 2026, and a deletion that was undone by a restore. The Python example was run; its periods are invented examples.
**Verify:** every date, period and duty with your legal department.

---
**Previous:** [Compliance, privacy and data residency](13-Compliance-Privacy-and-Data-Residency.md) · **Next:** [Industry architecture: financial services](15-Industry-Architecture-Financial-Services.md) · [Learning path](../LEARNING-PATH.md)
