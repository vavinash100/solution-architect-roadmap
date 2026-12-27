# Scenario questions: enterprise, industry and newer topics

**Step 219 of 219** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 4 h


> Information reflects December 2026. All 20 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 20 situation-based questions on resilience tests, post-quantum readiness, mobile apps, shared data, special workloads, compliance, three industries and agents that remember and cooperate.
- Ask about constraints before proposing a design.
- Give a recommendation, its trade-off and how it can fail.

## 2. Level path
- **Novice:** read each situation, then open the answer. **Practitioner:** answer aloud first. **Architect:** add cost, operations and an alternative.

## 3. Prerequisites
The study document linked under each scenario.

## 4. Why
Definition questions test memory. Scenario questions test judgement: what you ask, what you do first and what you give up.

## 5. What it is
**Plain language.** A short story about a system with a problem or a goal, followed by the question an interviewer would ask.
**Technical definition.** Situation, question, expected points, follow-up, a sign of a weak answer and a study link.

## 6. How it works
1. Read the situation and restate it in your own words.
2. Ask about users, scale, limits and what must not happen.
3. Offer two options and recommend one.
4. Say what it costs and how it fails.
5. Invite the follow-up.

![Animated diagram: answering a scenario question](../images/12-21-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[Read the situation] --> C[Ask about constraints] --> O[Offer options] --> R[Recommend and give the trade-off] --> F[Say how it can fail]
    F -.follow-up.-> C
```

</details>

## 7. Need and when to use it
Use after studying the linked topics, and again a week later. Do not memorise the bullets.

## 8. Alternatives comparison
When a scenario uses Azure names, be ready with these equivalents.

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Fault injection | Chaos Studio | Fault Injection Service | Verify current options | Chaos Mesh |
| VMware as a service | Azure VMware Solution | Elastic VMware Service | VMware Engine | Own data centre |
| Large calculations | Batch, CycleCloud | Batch, ParallelCluster | Batch, Cluster Toolkit | Slurm |
| Health data | Azure Health Data Services | HealthLake | Cloud Healthcare API | HAPI FHIR |
| Catalog for data | Microsoft Purview | DataZone, SageMaker Catalog | Dataplex Universal Catalog | DataHub |

## 9. How to use it (hands-on, Azure first)
1. Set a timer for five minutes per scenario.
2. Draw the design before speaking about products.
3. Build a small lab for one scenario you struggled with and break it on purpose. Delete the resources afterwards.

## 10. Architecture patterns and a reference scenario
### Scenario 1: Prove that it survives

**Situation.** The team says the shop survives the loss of one zone. Nobody has ever tested it, and the sale starts in six weeks.

**Question.** How do you find out without causing an outage?

<details><summary>What a strong answer covers</summary>

- Choose one customer number, such as orders per minute, and write a hypothesis.
- Start in the test environment with load. Limit the time, and set a value at which the experiment stops by itself.
- Look for parts that exist only once, such as background jobs.
- Repair, repeat, and only then consider a small test in production.

**Follow-up:** Why begin with a delay and not with a crash?<br>**Answer:** Slow services hold connections, and this often does more harm than a clean failure.

**Weak answer:** Switches off servers in production to see what happens.

**Study:** [Chaos engineering and fault injection](../03%20System%20Design/20-Chaos-Engineering-and-Fault-Injection.md)

</details>

### Scenario 2: The two-minute experiment

**Situation.** A fault injected into the payment service "for two minutes" took the whole shop down.

**Question.** What went wrong in the method, and what in the system?

<details><summary>What a strong answer covers</summary>

- Method: no stop rule, all customers included, and one person who could stop it.
- System: no timeout and no limit on parallel calls to payment.
- Next time: 1 percent of users, automatic stop, support informed.

**Follow-up:** Should the team stop doing such tests?<br>**Answer:** No. The weakness was real. Set the limits first and repeat it.

**Weak answer:** Forbids all experiments.

**Study:** [Chaos engineering and fault injection](../03%20System%20Design/20-Chaos-Engineering-and-Fault-Injection.md)

</details>

### Scenario 3: Harvest now, decrypt later

**Situation.** A clinic must keep patient files secret for 30 years. The board asks if quantum computers are a problem today.

**Question.** What do you answer, and what do you do first?

<details><summary>What a strong answer covers</summary>

- Recorded traffic can be kept and opened later, so data with a long life is at risk now.
- Key exchange and signatures change. AES-256 stays strong.
- Make an inventory, rank it by how long the data must stay secret, and start with hybrid key exchange.

**Follow-up:** How do you compare systems?<br>**Answer:** Years secret plus years needed for the change, against the years until the risk.

**Weak answer:** Says that everything encrypted is already broken, or that it can wait.

**Study:** [Post-quantum readiness and crypto agility](../04%20APIs%20Identity%20and%20Security/03-Post-Quantum-Readiness-and-Crypto-Agility.md)

</details>

### Scenario 4: Algorithm in forty places

**Situation.** The name of an encryption algorithm is written in forty places in the code. It must be replaced.

**Question.** How do you make sure that this happens only once?

<details><summary>What a strong answer covers</summary>

- One library or service decides, controlled by a setting.
- Every stored record says which key and method were used.
- Allow room for larger keys and signatures.
- Test the way back, and test with the oldest devices.

**Follow-up:** Why did 30 branches lose their connection after such a change?<br>**Answer:** The first message became larger, and old firewalls dropped the second packet.

**Weak answer:** Searches and replaces the text in all forty places.

**Study:** [Post-quantum readiness and crypto agility](../04%20APIs%20Identity%20and%20Security/03-Post-Quantum-Readiness-and-Crypto-Agility.md)

</details>

### Scenario 5: The delivery app in the tunnel

**Situation.** Drivers lose the network for up to an hour. They must still scan and confirm deliveries.

**Question.** Design the app.

<details><summary>What a strong answer covers</summary>

- The screen reads from a local database, and actions go into an outbox.
- Each action carries its own key, so that sending twice is safe.
- A conflict rule for each kind of data.
- The server stores when it happened and when it arrived.

**Follow-up:** The app sent an order and got no answer. What now?<br>**Answer:** Keep it and send it again with the same key.

**Weak answer:** Shows an error and asks the driver to try later.

**Study:** [Mobile application architecture](../05%20Building%20Applications/15-Mobile-Application-Architecture.md)

</details>

### Scenario 6: You cannot take an app back

**Situation.** After an API change, orders through the app fell by 60 percent. The website is fine.

**Question.** What do you do in the first ten minutes, and afterwards?

<details><summary>What a strong answer covers</summary>

- Bring the old field back on the server. A new app would take days.
- Send both fields until almost nobody uses the old one.
- Test the server against every supported app version, and measure calls per version.

**Follow-up:** May a secret key be stored in the app if it is hidden well?<br>**Answer:** No. Everything in an app can be read. Secrets stay on the server.

**Weak answer:** Forces all users to update immediately.

**Study:** [Mobile application architecture](../05%20Building%20Applications/15-Mobile-Application-Architecture.md)

</details>

### Scenario 7: Two numbers for one question

**Situation.** Sales counts 10,420 customers, and marketing 13,900. Each report is "right".

**Question.** How do you solve it for good?

<details><summary>What a strong answer covers</summary>

- Agree on what a customer is, and decide which system owns the truth.
- Link records that belong together, with a link that can be undone.
- Send doubtful matches to a person.
- Start with one kind of data, not with a large programme.

**Follow-up:** Which error is worse: two records for one person, or one record for two people?<br>**Answer:** One record for two people. It shows someone the data of a stranger.

**Weak answer:** Buys a tool for master data and expects it to decide.

**Study:** [Data mesh, data contracts and master data](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/02-Data-Mesh-Data-Contracts-and-Master-Data.md)

</details>

### Scenario 8: The renamed column

**Situation.** The warehouse team renamed a column. Three reports showed zero for a week.

**Question.** How do you prevent this?

<details><summary>What a strong answer covers</summary>

- A data contract with owner, meaning, quality and a rule for changes.
- Check it in the producer's pipeline, before the release.
- Announce removals in advance, and allow additions at any time.

**Follow-up:** The company wants a data mesh. It has 30 employees. What do you say?<br>**Answer:** Start with a few contracts and one database. Mesh solves a problem of many teams.

**Weak answer:** Asks everybody to be more careful.

**Study:** [Data mesh, data contracts and master data](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/02-Data-Mesh-Data-Contracts-and-Master-Data.md)

</details>

### Scenario 9: Nine months to leave the building

**Situation.** 400 VMware machines, and the data centre contract ends in nine months. There is no time to rebuild.

**Question.** What do you propose?

<details><summary>What a strong answer covers</summary>

- Delete unused machines first.
- Consider Azure VMware Solution for what cannot change, and normal virtual machines for the rest.
- Clarify the VMware licence: new nodes need your own subscription.
- Plan waves by application, and give the network extension an end date.
- Start a second list for modernisation on day one.

**Follow-up:** The company has only 25 ordinary machines. Same answer?<br>**Answer:** No. Three nodes would be mostly empty. Move them directly to Azure virtual machines.

**Weak answer:** Moves everything as it is and calls it finished.

**Study:** [Azure VMware Solution](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/10-Azure-VMware-Solution.md)

</details>

### Scenario 10: Slow after a good move

**Situation.** The web servers were moved to Azure, and the database will follow next month. Pages now take nine seconds.

**Question.** Why, and what do you do?

<details><summary>What a strong answer covers</summary>

- Many small calls travel between two sites for each page.
- Move the web servers back for now, and move both together later.
- Count the calls between machines before planning the waves.

**Follow-up:** What else can cause a detour?<br>**Answer:** A gateway that is still in the old building.

**Weak answer:** Orders larger machines.

**Study:** [Azure VMware Solution](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/10-Azure-VMware-Solution.md)

</details>

### Scenario 11: The shop that stopped the accounts

**Situation.** A new web shop asks SAP for the stock on every page view. On sale day, accounting cannot work.

**Question.** Repair the design.

<details><summary>What a strong answer covers</summary>

- Nothing with unlimited users talks to SAP directly.
- Keep a copy of the stock in a cache, updated by events.
- Put orders in a queue, and let an adapter book them.
- Check the licence rules for indirect access.

**Follow-up:** How do you make an SAP system highly available?<br>**Answer:** Every layer twice in two zones, with a cluster for the central services, and a database copy kept in step.

**Weak answer:** Asks for a larger SAP server.

**Study:** [SAP on Azure](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/11-SAP-on-Azure.md)

</details>

### Scenario 12: 300 machines, no speed

**Situation.** A simulation runs on 300 machines and is slower than on 80. The processors are 12 percent busy.

**Question.** What do you check?

<details><summary>What a strong answer covers</summary>

- Storage: do all machines read the same file at once?
- Network: does the program talk constantly, and do the machines have InfiniBand?
- The part that cannot be divided limits the speed.
- Measure 1, 4, 16 and 64 nodes, and choose the size from that.

**Follow-up:** When are cheap machines that can be taken away suitable?<br>**Answer:** For separate tasks, or when intermediate results are saved regularly.

**Weak answer:** Adds more machines.

**Study:** [High-performance computing on Azure](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/12-High-Performance-Computing-on-Azure.md)

</details>

### Scenario 13: "Are we compliant?"

**Situation.** The managing director asks this in a meeting. The company sells to India and the EU and accepts cards.

**Question.** How do you turn this into work?

<details><summary>What a strong answer covers</summary>

- Ask whose data it is, where people live, and which contracts apply.
- For each rule: a decision, a control, a test and evidence.
- Keep card numbers out by using the provider's payment page.
- Legal decides what applies. You make it testable.

**Follow-up:** The cloud provider is certified. Is that enough?<br>**Answer:** No. It covers the provider's part, not your configuration or your application.

**Weak answer:** Answers yes or no.

**Study:** [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md)

</details>

### Scenario 14: Deleted, and back again

**Situation.** A customer's data was deleted. Three months later she receives an advertisement.

**Question.** What happened, and how do you prevent it?

<details><summary>What a strong answer covers</summary>

- Copies remained in the marketing tool, the search index and exports, or a backup was restored.
- One workflow reaches every system and collects confirmations.
- After each restore, repeat all deletions since the backup.
- A suppression list with a fingerprint prevents new contact.

**Follow-up:** A breach is found on Friday evening. What is the first question?<br>**Answer:** Could personal data be involved? If so, call the privacy officer now, because reporting periods are short.

**Weak answer:** Deletes only the account.

**Study:** [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md)

</details>

### Scenario 15: A payment without an answer

**Situation.** The payment network does not answer within ten seconds. The service sends the order again.

**Question.** When is this safe?

<details><summary>What a strong answer covers</summary>

- Only with the same key, and after asking for the status.
- A timeout means "unknown", not "failed".
- Keep a visible state "unclear" with an owner.
- Compare both lists regularly.

**Follow-up:** A wrong amount was booked. Do you correct it with an update?<br>**Answer:** No. Add a reversal and a new posting, so that everything stays visible.

**Weak answer:** Sends it again with a new number.

**Study:** [Industry architecture: financial services](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/15-Industry-Architecture-Financial-Services.md)

</details>

### Scenario 16: Leaving a supplier

**Situation.** A supervisor asks a bank: "What do you do if your cloud provider fails, or you have to leave?"

**Question.** What belongs in a good answer?

<details><summary>What a strong answer covers</summary>

- A register of suppliers with their criticality.
- Recovery times that were tested.
- An exit plan with data formats, duration and people, rehearsed with real volumes.
- An honest view of how much depends on one provider.

**Follow-up:** Does this mean that everything must run on two clouds?<br>**Answer:** Not necessarily. Decide by criticality. Two clouds cost much and add risk of their own.

**Weak answer:** Points to the provider's availability promise.

**Study:** [Industry architecture: financial services](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/15-Industry-Architecture-Financial-Services.md)

</details>

### Scenario 17: The number without a unit

**Situation.** A new laboratory is connected. A glucose value of 5.4 appears, and yesterday it was 97. There was no error.

**Question.** What is wrong, and how do you design against it?

<details><summary>What a strong answer covers</summary>

- Two units: mmol/L and mg/dL. The number was passed on without its unit.
- Unit and code are required. A result without them goes to a person.
- Clinical staff test the meaning, not only the transfer.

**Follow-up:** Security wants to remove emergency access. Your opinion?<br>**Answer:** Keep it. It opens at once with a reason, and every use is reviewed afterwards.

**Weak answer:** Adds a check for unusually low numbers only.

**Study:** [Industry architecture: healthcare](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/16-Industry-Architecture-Healthcare.md)

</details>

### Scenario 18: The last evening

**Situation.** 400,000 students, one deadline. The portal failed at 20:10 on the last day, with the processor at 40 percent.

**Question.** What do you look for, and what do you change?

<details><summary>What a strong answer covers</summary>

- An external service with a limit, such as the sign-in.
- A fair waiting room, and forms that are saved after each step.
- A load test that includes all external services.
- Staggered deadlines, which remove the peak.

**Follow-up:** What decides where the data may be?<br>**Answer:** How sensitive it is. Classify first, then check the exact service and region on the official list.

**Weak answer:** Doubles the number of servers.

**Study:** [Industry architecture: public sector](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/17-Industry-Architecture-Public-Sector.md)

</details>

### Scenario 19: The assistant that remembers too much

**Situation.** An assistant read a web page. Weeks later it still tells every colleague that one customer always gets free shipping.

**Question.** What is this, and how do you stop it?

<details><summary>What a strong answer covers</summary>

- Memory poisoning: external text was stored as a fact.
- Every entry has a source, a scope and an expiry date. External text may not write.
- Prices and rights come from the real system, never from memory.
- Users can see, correct and delete what is stored.

**Follow-up:** Where do you separate the users?<br>**Answer:** In the query, with the identity from the sign-in. Never in the prompt.

**Weak answer:** Adds a sentence to the prompt that forbids it.

**Study:** [Agent memory](../10%20Agents%20and%20AI%20Architecture/04-Agent-Memory.md)

</details>

### Scenario 20: Hiring another company's agent

**Situation.** Your agent should ask a parcel company's agent for a delivery day. Someone proposes A2A.

**Question.** When is it right, and which limits do you set?

<details><summary>What a strong answer covers</summary>

- First ask whether an ordinary API is enough.
- A2A connects agents of different owners. MCP connects an agent with its tools.
- Own list of partners, checked signatures, and limits on rounds, time, money and data in code.
- A result from outside is data and not an order.

**Follow-up:** Two agents exchanged 4,100 messages over a weekend. What was missing?<br>**Answer:** A limit on rounds and budget, and somebody responsible for ending the talk.

**Weak answer:** Connects all agents inside one application with A2A.

**Study:** [The Agent-to-Agent protocol (A2A)](../10%20Agents%20and%20AI%20Architecture/16-Agent-to-Agent-Protocol-A2A.md)

</details>

## 11. Well-Architected view
| Pillar | What to mention in any answer |
|---|---|
| Reliability | What fails, what the user sees, how it recovers. |
| Security | Who can do what, and what is untrusted. |
| Cost Optimization | The main cost driver (check current pricing). |
| Operational Excellence | How you deploy, monitor and roll back. |
| Performance Efficiency | The first bottleneck as load grows. |

## 12. Security, governance and cost
Never use real customer data or confidential details of an employer in an answer.

## 13. Common pitfalls and anti-patterns
- Naming products before asking about the need.
- One design with no alternative.
- No mention of failure, cost or operations.
- Claiming experience you do not have. Say how you would find out.

## 14. Solution Architect decision lens
Interviewers listen for what you would ask, what you would do first and what you would deliberately not do.

## 15. Glossary
- **Hypothesis:** what you expect to happen in a test, written before it starts.
- **Hybrid key exchange:** an old and a new method used together.
- **Outbox:** a list of actions that still have to be sent.
- **Data contract:** a checkable promise about form, meaning and quality of data.
- **Evidence:** proof that a control works.
- **Reversal:** a posting that cancels an earlier one.
- **Exit plan:** how you leave a supplier without stopping the service.
- **Memory poisoning:** false entries that an agent stores and uses later.

## 16. Self-check questions and an exercise
1. Which of these scenarios need a lawyer, a doctor or a privacy officer at the table?
2. Which scenario could you not answer without notes?

**Exercise.** Take scenario 9 and change one fact: the company has three years in place of nine months. Answer again.

**Answers.** 1) Scenarios 3, 13, 14, 16, 17 and 18, at least. You make the rule testable; they decide what it means. 2) Study its linked document, then retry in a week. Exercise: with three years, most applications can go directly to virtual machines or managed services, and Azure VMware Solution is needed only for special cases.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents did not cover these topics. This document adds situation-based questions on resilience tests, post-quantum readiness, mobile apps, shared data, special workloads, compliance, three industries and agents that remember and cooperate.

---
**Stage 12 checkpoint.** Do two timed mock interviews: one design, one behavioural.

**Previous:** [RAG interview questions](20-RAG-Interview-Questions.md) · [Learning path](../LEARNING-PATH.md)
