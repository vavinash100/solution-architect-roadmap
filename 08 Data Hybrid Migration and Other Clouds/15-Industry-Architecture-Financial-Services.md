# 15 Industry architecture: financial services

**Step 127 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Name what makes a bank or insurer different from a shop.
- Design a payment flow in which no money is lost or created.
- Explain what supervisors expect from cloud use: control, exit and proof.
- Combine an old core system with modern services.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Transactions and concurrency](../03%20System%20Design/07-Transactions-and-Concurrency.md), [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md) and [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md).

## 4. Why
If the shop shows a wrong number of books, somebody is annoyed. If a bank shows a wrong balance, somebody cannot pay the rent, and a supervisor asks questions. **In this industry, "nearly always right" is wrong.**

At the same time customers expect payments within seconds, at any hour. And in the middle there is often a core system that is thirty years old and works very well. The architect's task is to bring these three together.

## 5. What it is
**Plain language.** Financial architecture is about three things: money must always add up, every step must be provable, and the service must continue even if a supplier fails.

**Analogy.** An old bookkeeper with ink. Nothing is ever erased. A mistake is corrected with a second line. Every amount appears twice: where it comes from and where it goes. At the end of the day, the sum must be zero.

**What is different here?**

| Topic | Online shop | Bank or insurer |
|---|---|---|
| Wrong data | Correct it | Never overwrite; add a correction |
| Answer to an error | Try again | First find out whether the first attempt worked |
| Proof | Useful | Required for years |
| Suppliers | A contract | A register, control, and a plan for leaving |
| Fraud | Some | A permanent, inventive opponent |
| Changes | Several times a day | Possible too, but with approval by a second person and proof |

**Words that you will hear:** *core banking* (accounts and postings), *ledger* (the book of all postings), *settlement* (the real transfer between banks), *reconciliation* (comparing two lists), *KYC* (know your customer), *AML* (preventing money laundering).

## 6. How it works
![Animated diagram: An instant payment, step by step](../images/08-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C["Customer: pay 40.20"]
    G["Payment API: key k2"]
    F["Fraud check: milliseconds"]
    L["Ledger: only adds lines"]
    N["Payment network: other bank"]
    R["Reconciliation: both lists equal?"]
    C -->|"1. The order carries a key that never changes"| G
    G -->|"2. Fraud rules decide quickly"| F
    G -->|"3. The amount is reserved in the ledger"| L
    F -->|"4. The order goes to the network"| N
    N -.->|"5. The reservation becomes a posting"| L
    L -->|"6. Every 15 minutes, both lists are compared"| R
```

</details>

*Check, reserve, send, confirm. Every step is written down.*

### Four rules for money
1. **Double entry.** Every posting has two sides, and the sum is zero.
2. **Only add.** A posting is never changed. A mistake gets a reversal.
3. **Every order has a key.** The same key twice means one posting.
4. **Whole units or decimals, never floating point.** `0.1 + 0.2` is not exactly `0.3` in a floating-point number.

### What supervisors expect from cloud use
The names differ, but the topics are nearly the same everywhere:

| Topic | Question of the supervisor | Your answer in the architecture |
|---|---|---|
| Responsibility | Who decides, at the top? | A policy approved by the board |
| Register | Which suppliers are used for what? | An inventory with criticality |
| Audit | May we and you look inside? | Audit rights in the contract, reports |
| Location | Where is the data? | Regions fixed by policy |
| Resilience | What happens if it fails? | Tested recovery with times |
| **Exit** | How do you leave? | A plan, data formats, a rehearsal |
| Concentration | Does everything depend on one? | Known, judged, reduced where necessary |

**Examples:** in the EU, *DORA* has applied since January 2025. In India, the *Reserve Bank of India* has rules on IT outsourcing, which it published again for each type of institution in November 2025, and rules on storing payment data in India (verify details).

## 7. Need and when to use it
**This level of care is necessary for** payments, accounts, lending, insurance claims, trading, and for suppliers of these companies.

**It is too much for** the bank's careers page or the canteen menu. **Classify your systems first**, and spend the effort on the critical ones. If everything is critical, nothing is.

**Replace the old core?** Rarely in one step. Usually, new services are built around it, and functions move out one by one. See [Cloud migration and modernisation](09-Cloud-Migration-and-Modernisation.md).

## 8. Alternatives comparison
| Need | Azure | AWS | GCP |
|---|---|---|---|
| Ledger with proof | Azure SQL Database ledger tables | Aurora or RDS with own design (QLDB has ended) | Spanner with own design |
| Events in order | Event Hubs, Service Bus with sessions | Kinesis, SQS FIFO | Pub/Sub with ordering keys |
| Keys in own hardware | Managed HSM, Payment HSM (check availability) | CloudHSM, Payment Cryptography | Cloud HSM |
| Detecting fraud | Azure Machine Learning, Fabric Real-Time Intelligence | SageMaker, Fraud Detector (check status) | Vertex AI, AML AI |
| Isolation | Private endpoints, confidential computing | PrivateLink, Nitro Enclaves | Private Service Connect, Confidential VMs |
| Mainframe connection | Host Integration Server, Logic Apps connectors, partners | Partners | Partners |

## 9. How to use it (hands-on, Azure first)
**Goal:** a small ledger that survives a repeated order and always adds up.
```python
from decimal import Decimal


class Ledger:
    def __init__(self):
        self.lines, self.done = [], {}

    def balance(self, account):
        return sum((amount for _, acc, amount in self.lines if acc == account), Decimal(0))

    def transfer(self, key, source, target, amount):
        amount = Decimal(amount)
        if key in self.done:
            return self.done[key] + " (already known)"
        if amount <= 0:
            result = "refused: amount"
        elif source != "bank" and self.balance(source) < amount:
            result = "refused: not enough money"
        else:
            self.lines += [(key, source, -amount), (key, target, amount)]
            result = "booked"
        self.done[key] = result
        return result


book = Ledger()
print(book.transfer("k1", "bank", "asha", "100.10"))
print(book.transfer("k2", "asha", "ravi", "40.20"))
print(book.transfer("k2", "asha", "ravi", "40.20"))
print(book.transfer("k3", "asha", "ravi", "60.00"))
print("asha", book.balance("asha"), "| ravi", book.balance("ravi"))
print("sum of all lines:", sum(line[2] for line in book.lines))
```
```text
booked
booked
booked (already known)
refused: not enough money
asha 59.90 | ravi 40.20
sum of all lines: 0.00
```
**What is still missing for real use?** The check of the balance and the two lines must be in **one database transaction**, with a lock or a version check. Otherwise two simultaneous orders can both see 59.90. And the key must have a unique index in the database.

**In Azure**
1. Azure SQL Database with *ledger* tables: later changes can be discovered.
2. Private endpoints only; administrators work through Privileged Identity Management.
3. Every release needs a second person, and the pipeline stores the proof.
4. Reconciliation as a daily job, with an alert for a difference of one cent.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** A bank wants to offer instant payments. The old core knows the accounts, but it is closed at night for two hours. Solution: a new payment service with its own ledger holds a reserved amount for each account. At night it decides on this basis. In the morning, both sides are compared. The core stays the truth for the account, and the payment service for the payment order.

### Worked failure walkthrough: paid twice
![Animated diagram: A timeout does not mean no](../images/08-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    B["Bank: waits 10 seconds"]
    N["Network: booked it, answer late"]
    X["New key: paid twice"]
    K["Same key: ask for status"]
    B -->|"1. The network receives the order and books it"| N
    N -.->|"2. The answer comes too late"| B
    N -.->|"3. A new number looks like a new order"| X
    N -->|"4. The same key is recognised and booked once"| K
```

</details>

*Sending again with a new number paid the money twice.*

1. **What happened.** The interface to the payment network answered slowly. The bank's service waited 10 seconds, reported an error, and sent the orders **again with a new number**.
2. **Signal.** Customers report double debits. The daily comparison shows 1,140 orders that the network has twice.
3. **Why.** No answer was treated as "failed". But a timeout means "**I do not know**".
4. **Contain.** Stop automatic retries. Inform customers before they notice.
5. **Fix.** Post reversals, not deletions. Return the money on the same day.
6. **Prevent.** The order keeps **the same key** in every attempt. After a timeout, the service first asks for the status. There is a visible state "unclear" with an owner. The comparison runs every 15 minutes instead of once a day.

**A second failure: the exit that existed only on paper.** The plan for leaving a supplier said "export the data". When it was tried, the export took nine days and the signatures of the documents were missing. **Fix:** rehearse the exit once a year with real volumes.

## 11. Well-Architected view
| Pillar | Particular importance |
|---|---|
| Reliability | Continues in a limited way when the core or a supplier is missing |
| Security | Separation of duties, own keys, watching insiders too |
| Cost optimization | Classify: the highest level only for what is critical |
| Operational excellence | Proof is produced by the pipeline, not by hand |
| Performance efficiency | Fraud checks have only a few hundred milliseconds |

## 12. Security, governance and cost
- **Separation of duties:** nobody can both create and approve a payment, or both write and release code.
- **AI for lending decisions** is treated as high-risk in the EU. Decisions must be explainable, and a person must be able to correct them.
- **Card data:** keep PCI DSS away from as many systems as possible. Use tokens.
- **Storage periods** often last for years. Plan formats that will still be readable.
- **Cost drivers:** HSMs, duplicated environments, long storage, audits. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| A timeout counts as a failure | Paid twice | Ask for the status, keep the same key |
| Money in floating-point numbers | Cents disappear | Decimals or whole cents |
| Correcting with `UPDATE` | No proof | Reversal and a new line |
| Replacing the core in one weekend | High risk, no way back | Step by step around it |
| Exit plan without a rehearsal | Surprises at the worst moment | Try it every year |

## 14. Solution Architect decision lens
**Trade-offs.** Always available against always exact. Speed of change against proof.

**Ask:** Which number must never be wrong? What do we do when we do not know the result? How long can we work without the core? How do we leave this supplier?

**Checklist:**
- [ ] Systems classified by criticality.
- [ ] Every order with a key that stays the same.
- [ ] Reconciliation with an owner and an alert.
- [ ] A state "unclear", with a process behind it.
- [ ] Supplier register and a rehearsed exit.
- [ ] Rules of the supervisor turned into controls and tests.

## 15. Glossary
- **Core banking system:** the central system for accounts and postings.
- **Ledger:** the complete book of all postings.
- **Double entry:** every amount is recorded with its source and its target.
- **Reversal:** a posting that cancels an earlier one.
- **Reconciliation:** comparing two lists to find differences.
- **Settlement:** the actual exchange of money between banks.
- **KYC (know your customer):** checking who a customer is.
- **AML (anti-money laundering):** measures against money laundering.
- **DORA:** the EU regulation on the digital resilience of financial firms.
- **RBI:** the Reserve Bank of India, the central bank and supervisor.
- **Concentration risk:** the danger that too much depends on one supplier.
- **Exit plan:** how you leave a supplier without interrupting the service.
- **Separation of duties:** critical steps need two different people.

## 16. Self-check questions and an exercise
1. A payment call ends in a timeout. What do you know?
2. Why is a posting never changed?
3. What does the sum of all lines have to be?
4. Name three things that a supervisor wants to know about your cloud provider.

**Exercise.** The daily comparison finds a payment in the bank's list that the network does not know. List the possible reasons and the next step.

**Answers.** 1) Only that you do not know the result. 2) So that everyone can see what happened, including the mistake. 3) Zero. 4) Where the data is, how it is controlled, and how you leave. Exercise: possible reasons are that it was never sent, is still on its way, was sent with a different key, or belongs to the next day because of the cut-off time. Next step: ask the network for the status with the key. Only if it is certainly unknown is it sent again, with the **same** key.

## 17. Further reading
- [Azure SQL Database ledger](https://learn.microsoft.com/sql/relational-databases/security/ledger/ledger-overview) (Microsoft Learn, verify).
- [Digital Operational Resilience Act](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) (EUR-Lex, verify).
- [Reserve Bank of India](https://www.rbi.org.in/) (search there for "outsourcing of information technology services", verify).
- [Microsoft for Financial Services](https://learn.microsoft.com/azure/architecture/industries/finance) (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** a ledger in code, the state "unclear", and an exit rehearsal. The Python example was run.
**Verify:** all legal duties with the compliance department, and the status of the services named.

---
**Previous:** [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md) · **Next:** [Industry architecture: healthcare](16-Industry-Architecture-Healthcare.md) · [Learning path](../LEARNING-PATH.md)
