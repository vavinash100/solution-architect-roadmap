# 20 Chaos engineering and fault injection

**Step 44 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain chaos engineering without making it sound reckless.
- Write a hypothesis, limit the damage and stop an experiment in time.
- Run a first experiment in code, and a game day with a team.
- Use Azure Chaos Studio and know what is still in preview.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Circuit breakers, resilience, DR](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md), [Observability and SLOs](17-Observability-and-SLOs.md) and [Incident management and post-incident review](19-Incident-Management-and-Post-Incident-Review.md).

## 4. Why
The shop has two servers, retries, a circuit breaker and a backup. On paper it survives anything. Nobody has ever checked. The first real test will be on the busiest day of the year, with customers watching.

Chaos engineering moves that test to a quiet Tuesday, with the whole team ready and a stop button on the table. **You do not create the weakness. You find it before your customers do.**

## 5. What it is
**Plain language.** Breaking a small thing on purpose, in a controlled way, to learn whether the system copes.

**Analogy.** A fire drill. Nobody sets the building on fire. You ring the bell, watch what happens, and discover that the back door is locked. Better today than during a fire.

**Technical definition.** Chaos engineering is a scientific experiment on a system: you state what normal looks like, predict what a fault will do, inject the fault within limits, and compare.

| It is | It is not |
|---|---|
| A planned experiment with a prediction | Switching things off at random |
| Small, and it grows step by step | A start in production on the first day |
| Stopped as soon as a limit is reached | "Let us see what happens" |
| A way to test people and alerts too | Only a test of servers |

**Compared with other tests:** a load test asks "how much?", a disaster recovery test asks "can we come back?", and a chaos experiment asks "**what do we believe that is not true?**"

## 6. How it works
![Animated diagram: Five steps of a chaos experiment](../images/03-20-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Normal: orders per minute"]
    B["Hypothesis: what we expect"]
    C["Limits: where, how long, stop"]
    D["Inject: one small fault"]
    E["Watch: do customers notice?"]
    F["Learn: repair or go bigger"]
    A -->|"1. Know the healthy value first"| B
    B -->|"2. Write one sentence that can be wrong"| C
    C -->|"3. Decide the stop value before you start"| D
    D -->|"4. Inject the fault and watch the customer's number"| E
    E -->|"5. Right or wrong, you know more than before"| F
    F -.->|"6. Next experiment, a little larger"| B
```

</details>

*You need a prediction and a stop rule before you break anything.*

### The five steps
1. **Normal.** Choose one number that shows that customers are fine, for example *orders per minute*. Not the processor load.
2. **Hypothesis.** "If the email service does not answer, orders continue without a change, and emails arrive later."
3. **Limits.** Where, how long, for how many users, and **at which value do we stop?**
4. **Inject** the fault, and watch.
5. **Learn.** If the hypothesis was right, make the experiment bigger. If it was wrong, congratulations: you have found a problem on a Tuesday.

### Which faults are worth trying first?
| Fault | Real cause | What you often discover |
|---|---|---|
| A service answers slowly | Overload, network | No timeout anywhere |
| A service does not answer | Release, crash | An error page in place of a smaller answer |
| One copy dies | Update, hardware | Requests in progress are lost |
| A whole zone is gone | Power, cooling | Everything was in that zone after all |
| The cache is empty | Restart | The database cannot carry the load |
| A certificate or secret is invalid | Forgotten renewal | Nobody gets an alert |

**Slow is often worse than dead.** A dead service usually fails at once. A slow one holds your connections until nothing is left. So start with a delay.

## 7. Need and when to use it
**Start when** you have monitoring that shows what customers feel, at least two copies of important parts, and a way back.

**Do not start when** you already know that it will fail. Repair that first: an experiment with a known result is only an outage. Do not start either without the agreement of the people who will be called at night.

**Test or production?** Begin in the test environment. Move to production only after several good runs, for a small share of users and at a quiet time. Some problems exist only in production, but that is step ten and not step one.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Open source |
|---|---|---|---|---|
| Managed fault injection | Chaos Studio | Fault Injection Service | No direct equivalent (verify) | Chaos Mesh, LitmusChaos |
| Ready-made scenarios | Chaos Studio Workspaces (**preview**) | FIS scenario library | n/a | Chaos Mesh workflows |
| Faults inside your code | Polly chaos strategies for .NET | Same | Same | Toxiproxy |
| Load during the experiment | Azure Load Testing | Distributed Load Testing on AWS | n/a | k6, Locust |

**Status, checked December 2026.** Chaos Studio has two models. *Experiments (classic)* gives detailed control over single faults. *Workspaces and Scenarios* is newer and starts from an outage, such as "zone down" or "cache stampede". It has been in public preview since July 2026 and is not meant for production use yet.

## 9. How to use it (hands-on, Azure first)
**Goal:** find out in five minutes whether a small service survives a slow neighbour. It runs on your computer.

**1. A checkout that calls an email service.** Save this as `chaos.py`.
```python
import random
import time
from concurrent.futures import ThreadPoolExecutor, TimeoutError

random.seed(7)
pool = ThreadPoolExecutor(20)


def email_service(fault: bool) -> str:
    if fault:
        time.sleep(0.5)                       # the injected fault: a slow answer
    return "sent"


def checkout(fault: bool, timeout: float | None) -> str:
    call = pool.submit(email_service, fault)
    try:
        call.result(timeout=timeout)
        return "ok"
    except TimeoutError:
        return "ok, email later"              # the order still goes through


def experiment(name, share, timeout):
    worst = 0.0
    for order in range(1, 21):
        start = time.perf_counter()
        checkout(random.random() < share, timeout)
        worst = max(worst, time.perf_counter() - start)
        if worst > 0.3:                       # the stop rule: customers would notice
            return f"{name}: STOPPED at order {order}, slowest over 0.3 s"
    return f"{name}: finished 20 orders, slowest under 0.3 s"


print(experiment("no fault     ", 0.0, None))
print(experiment("no timeout   ", 0.3, None))
print(experiment("timeout 0.1 s", 0.3, 0.1))
```
```text
no fault     : finished 20 orders, slowest under 0.3 s
no timeout   : STOPPED at order 2, slowest over 0.3 s
timeout 0.1 s: finished 20 orders, slowest under 0.3 s
```
**Read the result.** The hypothesis "a slow email service does not hurt the checkout" was wrong for the version without a timeout. One small change, a timeout with a sensible answer, made it true.

**2. In Azure.** Open *Chaos Studio*, choose a **test** resource group, give the experiment's managed identity only the rights it needs, and start with one fault for five minutes. Keep the *Stop* button and the dashboard next to each other.

**3. A game day for a team, in two hours.**

| Time | What |
|---|---|
| 0:00 | Show the system, the normal number and the stop rule |
| 0:15 | Everyone writes down what they expect |
| 0:25 | First fault: delay. Watch, stop, talk |
| 0:55 | Second fault: one copy dies |
| 1:25 | Third fault, or repeat one that surprised you |
| 1:45 | Three improvements with a name and a date |

- AWS: start with an FIS template and a CloudWatch alarm as the stop condition.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** Before the Christmas sale, the shop tests one sentence: "If one zone fails, orders continue." The team runs the zone experiment in the test environment with load. The website continues. The **background job** for invoices does not: it was running once, in the failed zone, and nobody received an alert.

### Worked failure walkthrough: the experiment that became an outage
![Animated diagram: An experiment without limits](../images/03-20-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T["Delay fault: all customers"]
    P["Payment: slow"]
    W["Shop: connections wait"]
    C["Customers: nothing works"]
    S["Stop rule: was missing"]
    T -.->|"1. The delay hits every payment"| P
    W -.->|"2. Without a timeout, connections pile up"| P
    W -.->|"3. The whole shop stops, not only payment"| C
    S -->|"4. A limit on orders per minute would have ended it"| P
```

</details>

*The weakness was real. The missing stop rule made it an outage.*

1. **What happened.** A team injected a delay into the payment service in production, "for two minutes".
2. **Signal.** After one minute the whole shop was down, not only payment.
3. **Why.** Without a timeout, all connections of the shop waited for payment. That was exactly the weakness, but the experiment had no stop rule and included **all** customers.
4. **It got worse.** The person with the rights to stop it had gone to lunch.
5. **Contain.** Stop the experiment, and restart the web servers to free the connections.
6. **Fix the system:** a timeout and a limit on parallel calls to payment.
7. **Prevent, by fixing the method:** 1 percent of the users, an automatic stop when orders per minute fall by 10 percent, two people who can stop it, and support is told in advance.

**The lesson is not "never again".** The weakness was real and would have come back. The lesson is: limits first, then the fault.

## 11. Well-Architected view
| Pillar | What chaos engineering adds |
|---|---|
| Reliability | Proof in place of hope |
| Security | Shows whether checks fail closed when a service is missing |
| Cost optimization | Finds expensive safety that does not work |
| Operational excellence | People practise alerts and runbooks in daylight |
| Performance efficiency | Shows the behaviour under delay, not only under load |

## 12. Security, governance and cost
- **The tool can do harm.** Its identity may stop servers. Give it rights for one resource group, and only while it is needed.
- **Get permission** from the owner of the system, and tell support and the on-call team.
- **No experiments** during sales, month-end closing or an open incident.
- **Keep the reports.** Some rules, such as the EU's DORA for financial firms, ask for resilience testing.
- **Cost drivers:** experiment minutes, extra load and people's time. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| No hypothesis | You see something and learn nothing | One sentence before you start |
| No automatic stop | An experiment becomes an outage | A limit on a customer number |
| Only killing servers | The easy case is tested | Delay, wrong answers, missing secrets |
| Findings without an owner | The same weakness next year | Three tasks with names |
| Once, and never again | The system changes every week | Small experiments in the pipeline |

## 14. Solution Architect decision lens
**Trade-offs.** Realism against risk. Many small experiments against one large game day.

**Ask:** What would hurt us most? What do we **believe** about it? How would we notice? Who may stop it?

**Checklist:**
- [ ] A normal value that customers would feel.
- [ ] A hypothesis in one sentence.
- [ ] Place, time, share of users and stop rule written down.
- [ ] Two people who can stop it.
- [ ] Findings with owners; the experiment repeated after the repair.

## 15. Glossary
- **Chaos engineering:** planned experiments that test how a system copes with faults.
- **Fault injection:** causing a fault on purpose.
- **Steady state:** the normal behaviour, shown by a number.
- **Hypothesis:** what you expect to happen.
- **Blast radius:** how much can be affected.
- **Stop condition:** the value at which the experiment ends by itself.
- **Game day:** a planned exercise in which a team practises a failure.
- **Zone down:** a test in which one availability zone is missing.
- **Preview:** a feature that is not meant for production yet.

## 16. Self-check questions and an exercise
1. Why start with a delay and not with a dead service?
2. What are the two most important things to decide before the first fault?
3. When is an experiment pointless?
4. Your hypothesis was wrong. Is that a failure?

**Exercise.** Write an experiment for the shop: "the cache is empty". Include the normal value, the hypothesis, the limits and the stop rule.

**Answers.** 1) Slow services hold connections and often do more harm. 2) How to limit the effect, and when to stop. 3) When you already know that it will fail. 4) No, it is the most useful result. Exercise, one good answer: normal is 40 orders per minute. Hypothesis: orders stay above 36 and the pages load in under 2 seconds. Test environment, 10 minutes, with normal load. Stop when the database is above 90 percent for one minute, or orders fall below 30.

## 17. Further reading
- [Principles of chaos engineering](https://principlesofchaos.org/) (verify).
- [Azure Chaos Studio overview](https://learn.microsoft.com/azure/chaos-studio/chaos-studio-overview) and [Workspaces](https://learn.microsoft.com/azure/chaos-studio/chaos-studio-workspaces-overview) (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** a stop rule in code, a game day plan, and an experiment that went wrong. The Python example was run. No experiment was run in Azure.
**Verify:** whether Workspaces has left preview, and which faults your services support.

---
**Previous:** [Incident management and post-incident review](19-Incident-Management-and-Post-Incident-Review.md) · **Next:** [Deployment, evolution and cost](21-Deployment-Evolution-and-Cost.md) · [Learning path](../LEARNING-PATH.md)
