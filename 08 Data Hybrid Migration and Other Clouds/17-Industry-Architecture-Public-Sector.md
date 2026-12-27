# 17 Industry architecture: public sector

**Step 129 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 2 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain what is different when a citizen cannot choose another provider.
- Read a tender and find the requirements that decide the architecture.
- Choose between public cloud, government cloud and own data centre.
- Plan for a deadline on which everyone comes at once.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Compliance, privacy and data residency](13-Compliance-Privacy-and-Data-Residency.md), [Azure landing zones and governance](../02%20Core%20Azure/01-Azure-Landing-Zones-and-Governance.md). **Later:** [RFPs, proposals and client engagement](../11%20Architect%20Practice%20and%20Capstones/05-RFP-Proposal-and-Client-Engagement.md).

## 4. Why
Whoever dislikes a shop goes to another one. Nobody can change their tax office. **So a public service must work for everyone:** for the student with a new phone, for the farmer with a slow connection, for a blind person and for someone who has no email address.

The money comes from taxes, so every decision must be open and explainable, also ten years later. And the whole country often comes on the same day: the last one before the deadline.

## 5. What it is
**Plain language.** Public sector architecture means building services that are fair, open to inspection and long-lasting, within strict rules for purchasing and data.

**Analogy.** A public library compared with a bookshop. The library must have a ramp, must treat everyone equally, must publish its rules, and will still be there in fifty years.

**What is different here?**

| Topic | Company | Public body |
|---|---|---|
| Users | Chosen customers | Everyone, without an alternative |
| Purchasing | Free choice | Tender, equal treatment, appeals |
| Budget | Can move | Fixed for the year |
| Change of supplier | A business decision | Must be possible, often by law |
| Transparency | Internal | Requests for information, audits, press |
| Life of a system | 3 to 7 years | Often 10 to 20 |

**Building blocks that many countries share:** a digital identity, a payment service, a register of basic data and a way to exchange documents. In India these are, for example, Aadhaar, UPI and DigiLocker. **Use such building blocks where the law allows it, and do not build your own.**

## 6. How it works
![Animated diagram: First classify, then choose the place](../images/08-17-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D["Data: what damage if it leaks?"]
    C["Classify: by real damage"]
    P["Public cloud: public information"]
    L["Cloud with limits: personal data"]
    G["Government cloud: where required"]
    O["Own data centre: highly sensitive"]
    D -->|"1. Ask what would happen if it became public"| C
    C -->|"2. Opening hours need no special cloud"| P
    C -->|"3. Fixed region, own keys, limited support access"| L
    P -->|"4. Some rules demand a separate cloud"| G
    L -->|"5. A small part stays under own control"| O
```

</details>

*The sensitivity of the data decides where it may live.*

### Where may the data be?
| Form | Meaning | Suitable for |
|---|---|---|
| Public cloud, normal region | The same service that companies use | Public information, much everyday work |
| Public cloud with extra limits | Fixed regions, own keys, limited support | Personal data, if the rules allow it |
| Government cloud | A separate area for public bodies | Where it is required |
| Own or national data centre | Under the state's control | Highly sensitive data |
| Separated from every network | No connection to the outside | Secret information |

**First classify the data, then choose the place.** Not the other way round. If everything is classified as "secret", even the opening hours will be expensive.

**India:** providers are *empanelled* by the ministry MeitY after an audit by STQC, and services for public bodies are hosted in the country. The national programme is called *MeghRaj* (GI Cloud). **Check whether the exact service and region that you plan to use are on the list,** not only the name of the provider (verify). **USA:** look for *FedRAMP*. **EU:** look at national rules and sovereignty offers.

### Requirements in tenders that change everything
- "Hosted in the country, **including backups and support access**."
- "The source code belongs to the authority."
- "Usable with a screen reader" (standard: WCAG 2.2, level AA, or the version that your law names).
- "Handover to another supplier within 90 days."
- "Available in all official languages."

## 7. Need and when to use it
**These principles apply** to ministries, cities, schools and state companies, and to suppliers who work for them.

**Build, buy or share?** First ask whether another authority already has it. Two states with the same task need one solution and not two.

**Digital is not the only way.** A telephone number and a counter remain part of the architecture. People without a smartphone also have rights.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP |
|---|---|---|---|
| Separate cloud for US authorities | Azure Government | AWS GovCloud | Assured Workloads |
| Control over location | Azure Policy, EU Data Boundary, sovereign cloud offers | Control Tower, European Sovereign Cloud | Assured Workloads, sovereign offers |
| Own keys | Managed HSM, customer-managed keys | CloudHSM, KMS external key store | Cloud External Key Manager |
| Without a connection | Azure Local, disconnected operation (check status) | Outposts, Snow family (check status) | Distributed Cloud air-gapped |
| Queue before a rush | Front Door with an own waiting room | Partner or own solution | Partner or own solution |

## 9. How to use it (hands-on, Azure first)
**Goal:** a waiting room that treats people fairly when everyone comes on the last day.
```python
from collections import deque


class WaitingRoom:
    """Lets in as many people as the system can serve. First come, first served."""

    def __init__(self, places):
        self.places, self.inside, self.queue = places, set(), deque()

    def arrive(self, person):
        if person in self.inside:
            return "already inside"
        if person not in self.queue:
            self.queue.append(person)            # a reload never loses the place
        self.fill()
        return "come in" if person in self.inside else f"place {self.queue.index(person) + 1}"

    def leave(self, person):
        self.inside.discard(person)
        self.fill()

    def fill(self):
        while self.queue and len(self.inside) < self.places:
            self.inside.add(self.queue.popleft())


room = WaitingRoom(places=2)
for person in ("asha", "ravi", "meera", "john", "meera"):
    print(f"{person:6}", room.arrive(person))
room.leave("asha")
print("after asha leaves:")
print("meera ", room.arrive("meera"))
print("john  ", room.arrive("john"))
```
```text
asha   come in
ravi   come in
meera  place 1
john   place 2
meera  place 1
after asha leaves:
meera  already inside
john   place 1
```
**Why this is better than an error page:** people see where they stand, those who are inside can finish, and nobody gains anything by reloading.

**For a real service**
1. A static page outside your own servers shows the queue, for example behind Front Door.
2. Assign a place with a signed token, so that it cannot be invented.
3. Save forms after every step. If someone is interrupted, nothing is lost.
4. Test with **ten times** the normal load, two months before the deadline.
5. Test with a screen reader, a keyboard only, and a slow connection.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** A state introduces an online application for scholarships. 400,000 students, one deadline. Decisions: hosted in the country, on empanelled services only. Sign-in through the national identity, plus a way through the school for those without one. The form is saved after every step. Documents come from DigiLocker, not as photos. The rules for the decision are published. The code belongs to the state.

### Worked failure walkthrough: the last evening
![Animated diagram: The whole country on the last evening](../images/08-17-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P["240,000 people: after 20:00"]
    W["Waiting room: was missing"]
    S["Portal: processor at 40%"]
    I["Identity service: limit reached"]
    T["Ministry: 48 hours more"]
    P -->|"1. Most people come on the last evening"| W
    W -->|"2. Without a waiting room, all go through at once"| S
    S -.->|"3. The external service refuses more requests"| I
    S -.->|"4. People reload, and the load grows"| P
    T -->|"5. More time and a fair queue calm everything"| W
```

</details>

*The servers were fine. A limit nobody had tested stopped everyone.*

1. **What happened.** At 20:00 on the last day, 60 percent of all applications arrived. The portal gave errors from 20:10.
2. **Signal.** Calls, posts, then television. The monitoring showed "processor at 40 percent", so all looked well.
3. **Why.** The sign-in used an external identity service with a limit on requests. Nobody had asked about this limit. People reloaded the page, and this made everything worse.
4. **Contain.** Turn on the waiting room, switch off everything that is not needed, **and extend the deadline by 48 hours, publicly**. This was a decision by the ministry, not by IT.
5. **Fix.** Agree on a higher limit with the identity service. After sign-in, the session stays valid for the whole form.
6. **Prevent.** A load test that includes **all external services**. Staggered deadlines by region. Reminders two weeks before.

**The best improvement was not technical:** without a single common deadline, there is no peak.

**A second failure: excluded by design.** The form asked for a mobile number, as a required field. 7 percent of the applicants had none of their own. **Fix:** a second way through the school. **Test with real people** from villages, too, not only with colleagues.

## 11. Well-Architected view
| Pillar | Particular importance |
|---|---|
| Reliability | Deadlines, elections, disasters: just when everyone comes |
| Security | Attacks by states, and by insiders |
| Cost optimization | Fixed budgets; scaling needs an upper limit that was agreed |
| Operational excellence | Documentation that a new supplier understands |
| Performance efficiency | Fast on an old phone with a poor connection |

## 12. Security, governance and cost
- **Purchasing law is part of the architecture.** Talking to one bidder before the tender can make it invalid. Follow the procedure.
- **Equal treatment:** requirements describe the need, not a product name, unless there is a reason that you can prove.
- **AI in decisions about people:** explain it, let a person decide, and allow an objection.
- **Records** must be kept and later handed to an archive.
- **Reporting duties:** in India, CERT-In requires certain incidents to be reported within a few hours, and logs to be stored (check the current directions).
- **Cost drivers:** operation in the country, support in several languages, audits, long contracts. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Only a smartphone app | People are excluded | Web, counter and telephone |
| Accessibility at the end | Expensive rebuilding | From the first screen |
| Everything classified as secret | Slow and expensive | Classify by real damage |
| One deadline for all | An overload that you planned yourself | Stagger, and remind |
| The supplier owns the knowledge | No change possible | Code, documents and handover in the contract |

## 14. Solution Architect decision lens
**Trade-offs.** Sovereignty against the number of services. Equal access against speed. Transparency against protection.

**Ask:** Who cannot use this service? What happens on the last day? Could another supplier take over? Could we explain this decision to a journalist?

**Checklist:**
- [ ] Data classified, place chosen from that.
- [ ] The exact services and regions checked against the official list.
- [ ] Accessibility tested with people who depend on it.
- [ ] A way without a smartphone.
- [ ] A load test with all external services.
- [ ] Ownership of code and data, and the handover, in the contract.

## 15. Glossary
- **Tender:** a public invitation to make an offer, with fixed rules.
- **Empanelment:** acceptance on an official list of approved providers (India).
- **MeitY:** India's Ministry of Electronics and Information Technology.
- **STQC:** the Indian body that audits quality and security for the government.
- **MeghRaj (GI Cloud):** the cloud programme of the Indian government.
- **FedRAMP:** the US programme for approving cloud services for authorities.
- **Data sovereignty:** the state keeps legal and practical control over its data.
- **Air-gapped:** without any connection to other networks.
- **Accessibility (WCAG):** usable for people with disabilities; WCAG is the standard.
- **Digital public infrastructure:** shared building blocks such as identity and payment.
- **Waiting room:** a fair queue in front of an overloaded service.
- **Vendor lock-in:** you can hardly leave a supplier.

## 16. Self-check questions and an exercise
1. What is decided first: where the data is, or how sensitive it is?
2. Why is "provider X is approved" not enough?
3. What was the real cause of the failure on the last evening?
4. Name two people who cannot use a service that exists only as an app.

**Exercise.** Write three requirements for a tender that make a later change of supplier possible.

**Answers.** 1) How sensitive it is. 2) Approval usually applies to certain services and regions. 3) A limit of an external service that nobody had tested, and one deadline for all. 4) For example, someone without a smartphone, or a blind person if the app does not support a screen reader. Exercise, one good answer: all code and infrastructure files are handed over monthly to the authority's repository. All data can be exported in an open, documented format, tested once a year. At the end of the contract, the supplier works with the successor for 90 days, at a price agreed now.

## 17. Further reading
- [Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/) (W3C, verify).
- [Azure for government customers](https://learn.microsoft.com/azure/azure-government/documentation-government-welcome) (Microsoft Learn, verify).
- [Ministry of Electronics and IT, India](https://www.meity.gov.in/) (search there for "cloud service provider empanelment", verify).
- [UK Service Manual](https://www.gov.uk/service-manual) (a good open guide to public services, verify).

## 18. Gaps identified and filled
**Also covered:** a fair waiting room in code, and a deadline that overloaded a portal. The Python example was run. The scholarship portal is an invented example.
**Verify:** current lists of approved services, reporting duties and accessibility law in your country.

---
**Previous:** [Industry architecture: healthcare](16-Industry-Architecture-Healthcare.md) · **Next:** [Power Platform and Microsoft 365 for architects](18-Power-Platform-and-Microsoft-365-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
