# 04 Domain-driven design and event storming

**Step 28 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 4 h


> Information reflects December 2026. Azure first. The method is vendor neutral. The C# sample was compiled and run on .NET 10.

## 1. Title and learning goals
- Run an event storming workshop and turn the result into boundaries.
- Use the main ideas of domain-driven design (DDD): shared language, bounded contexts, aggregates.
- Decide how contexts talk to each other, and when DDD is too much.

## 2. Level path
- **Novice:** sections 4 to 6 and 15. **Practitioner:** 7 to 10 and 16. **Architect:** 6.2, 10 to 14.

## 3. Prerequisites
[Application architecture and boundaries](02-Application-Architecture-and-Boundaries.md) and [architectural styles](03-Architectural-Styles.md).

## 4. Why
Most failed microservice projects drew the lines in the wrong place: one business change then touches five services. Good boundaries come from the business, not from the database. Event storming finds them in days rather than months.

## 5. What it is
**Plain language.** DDD means the software uses the same words and rules as the business. Event storming is a workshop where people put sticky notes on a long wall to tell the story of the business as a series of events.

| Idea | Meaning | Insurance example |
|---|---|---|
| **Ubiquitous language** | One agreed word for one thing, also used in code | "Claim", not "ticket" |
| **Bounded context** | An area where a word has one meaning | "Claim" in Fraud means a score to calculate |
| **Entity** | Has an identity that lasts | Claim number C-1042 |
| **Value object** | Defined only by its values | Money: 500 EUR |
| **Aggregate** | A small group changed together, with rules always true | Claim with its assessment |
| **Domain event** | Something that happened, in past tense | `ClaimApproved` |
| **Core, supporting, generic** | Where to invest | Core: claims. Generic: email |

## 6. How it works
### 6.1 Event storming in six steps
![Animated diagram: Event storming](../images/03-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    E[1 Events] --> C[2 Commands and actors] --> R[3 Rules] --> H[4 Hot spots] --> B[5 Boundaries] --> S[6 Candidate services]
```
</details>

1. **Events (orange).** Everyone writes things that happen, in past tense, in time order.
2. **Commands (blue) and actors (yellow).** What caused each event, and who or what asked for it?
3. **Rules (purple).** "Whenever a claim is submitted, check the policy."
4. **Hot spots (pink).** Mark arguments, delays and unknowns. Do not solve them yet.
5. **Boundaries.** Look for places where words change meaning, another team takes over, or work waits.
6. **Aggregates and services.** Name what decides each command, then group.

Practical set-up: 6 to 12 people who do or fund the work, a long wall or an online whiteboard, half a day for the big picture. Colours are a convention, not a rule.

### 6.2 The result: a context map
![Animated diagram: Insurance claim context map](../images/03-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Policy -->|cover facts| Claims
    Claims -->|assess| Fraud
    Claims -->|ClaimApproved| Payments
    Payments -->|translation layer| Bank
    Claims -->|updates| Notify
```
</details>

| Relationship | Meaning | Use when |
|---|---|---|
| Customer and supplier | One context's needs influence the other's plan | Teams cooperate |
| Conformist | You accept their model as it is | You cannot influence them and it is good enough |
| **Anti-corruption layer** | You translate their model into yours | A legacy or external system would leak in |
| Published language | A documented, shared contract | Many consumers |
| Shared kernel | A small model owned together | Rarely: it couples teams |
| Separate ways | No integration | The link is not worth its cost |

## 7. Need and when to use it
**Use** the full approach for complex, changing business rules and several teams. **Use only the language and boundaries** for medium systems. **Skip tactical DDD** (aggregates, repositories) for simple data entry: it adds code without benefit. A bounded context is a candidate for a service, not a command to create one: begin with modules in one deployment when a single team owns them.

## 8. Alternatives comparison
| Need | Option | Better when |
|---|---|---|
| Discover a process | Event storming | Many people hold parts of the story |
| | BPMN process modelling | A formal, stable process must be documented |
| | Domain storytelling | A small group explains real cases step by step |
| Split a system | Business capability map | You need a stable, company-wide view |

| Building block | Azure | AWS | GCP |
|---|---|---|---|
| Events between contexts | Service Bus, Event Grid | SNS and SQS, EventBridge | Pub/Sub, Eventarc |
| Data per context | Azure SQL, Cosmos DB | Aurora, DynamoDB | Cloud SQL, Firestore |

## 9. How to use it (hands-on, Azure first)
**Worked example: motor insurance claims.** The wall after steps 1 to 3:

| Actor or system | Command | Event | Rule that follows |
|---|---|---|---|
| Customer | Submit claim | ClaimSubmitted | Check the policy |
| Policy system | Confirm cover | CoverConfirmed | Ask for a fraud score |
| Fraud system | Score claim | ClaimScored | High score: refer to a person |
| Assessor | Assess damage | DamageAssessed | Within limit: may approve |
| Assessor | Approve claim | ClaimApproved | Start payment, tell the customer |
| Payments | Pay | PaymentSent | Close the claim |

**Hot spots found:** "What if the policy ended on the day of the accident?" "Who may approve above the limit?" These questions are worth more than the diagram.

**The rules become code inside one aggregate.**
```csharp
public enum ClaimStatus { Submitted, Assessed, Approved, Rejected }

public readonly record struct Money(decimal Amount, string Currency);

public interface IDomainEvent;
public sealed record ClaimApproved(Guid ClaimId, Money Amount) : IDomainEvent;

public sealed class Claim(Guid id, Money coverLimit)
{
    private readonly List<IDomainEvent> _events = [];

    public Guid Id { get; } = id;
    public ClaimStatus Status { get; private set; } = ClaimStatus.Submitted;
    public Money? Assessed { get; private set; }
    public IReadOnlyList<IDomainEvent> Events => _events;

    public void Assess(Money amount)
    {
        if (Status != ClaimStatus.Submitted)
            throw new InvalidOperationException("Only a submitted claim can be assessed.");
        if (amount.Currency != coverLimit.Currency)
            throw new InvalidOperationException("Currency must match the policy.");
        Assessed = amount;
        Status = ClaimStatus.Assessed;
    }

    public void Approve()
    {
        if (Status != ClaimStatus.Assessed || Assessed is not { } amount)
            throw new InvalidOperationException("Assess the claim before approval.");
        if (amount.Amount > coverLimit.Amount)
            throw new InvalidOperationException("Above the cover limit: refer to a manager.");
        Status = ClaimStatus.Approved;
        _events.Add(new ClaimApproved(Id, amount));
    }
}
```
Nobody outside can set `Status` directly, so the rule cannot be bypassed. Save the claim and its event in one transaction with an [outbox](13-Workflows-Sagas-and-Outbox.md), then publish the event to Service Bus.

**Aggregate rules of thumb:** keep it small, change one per transaction, refer to others by id, and use events to update the rest.

## 10. Architecture patterns and a reference scenario
- **Modular monolith first:** one deployment, one module and schema per context, communication through interfaces and events.
- **Extract later:** when a context needs its own scaling, release rhythm or team.
- **Anti-corruption layer** around the old policy system, so its codes never enter Claims.
- **Vertical slices:** organise code by feature ("Approve claim") rather than by technical layer. This works well inside a context.

**Reference scenario.** The insurer has three teams. Claims and Payments start as modules in one Container App with separate schemas. Fraud is a separate service because it uses another language and scales differently. Notifications are bought. After a year, Payments is extracted because of audit needs, with no change to Claims beyond moving the event from in-process to Service Bus.

### Failure walkthrough: a boundary in the wrong place
1. Every change to the claim form needs releases of Claims, Documents and Validation together.
2. The team lists the last ten changes: eight touched all three services.
3. They always change together, so they are one context that was split by technical step.
4. Fix: merge them into one module, keep the outside contract, and delete two pipelines.

**Lesson:** use your change history to test your boundaries.

## 11. Well-Architected view
- **Reliability:** contexts connected by events keep working when a neighbour is down.
- **Security:** each context exposes only what others need, which limits personal data spread.
- **Cost:** fewer, better services cost less to run; workshops cost days, wrong splits cost years.
- **Operations:** ownership is clear for alerts and releases.
- **Performance:** fewer chatty calls between services.

## 12. Security, governance and cost
Mark personal data during the workshop. Record each boundary as a decision record with its owner. Do not put real customer cases on a shared online board.

## 13. Common pitfalls and anti-patterns
- One company-wide "Customer" model for everybody.
- Splitting by technical layer or by table.
- Aggregates that load half the database.
- Classes with only getters and setters, and all rules in services (an *anaemic model*) in a complex domain.
- Events named as commands, such as `SendPayment`.
- A workshop with developers only.

## 14. Solution Architect decision lens
Ask: where does the same word mean two things? Which part gives the business its advantage? Which changes always travel together? Who owns each context? Could this be a module today and a service later?

## 15. Glossary
- **Domain:** the area of business that the software serves.
- **Subdomain:** one part of that area, such as pricing.
- **Ubiquitous language:** the same words used by business people, in conversation and in code.
- **Bounded context:** the area in which a word has exactly one meaning.
- **Context map:** a picture of the contexts and how they depend on each other.
- **Aggregate:** a group of objects that is changed and saved as one.
- **Invariant (a rule that is always true):** for example, "stock is never below zero".
- **Entity:** a thing with an identity that stays the same while its details change.
- **Value object:** a thing defined only by its values, such as an amount of money.
- **Domain event:** something important that happened in the business.
- **Anti-corruption layer:** a translator that keeps another system's model out of yours.
- **Event storming:** a workshop that maps what happens in the business, with sticky notes in order of time.
- **Vertical slice:** a thin feature that goes through every layer.

## 16. Self-check questions and an exercise
1. What tense are domain events written in, and why?
2. What is the sign of a context boundary?
3. Must each bounded context be a microservice?
4. What does an anti-corruption layer protect?
5. Why change only one aggregate per transaction?

**Exercise.** Do a mini event storm for "a library lends a book": write six events, one rule, one hot spot and two contexts.

**Answers.** 1) Past tense, because they are facts that already happened. 2) A word changes meaning or another team takes over. 3) No, it can be a module. 4) Your model, from someone else's. 5) It keeps locks small and lets parts be separated later. Exercise, one possible answer: BookReserved, BookLent, LoanExtended, BookOverdue, BookReturned, FineCharged; rule: when overdue, charge a fine; hot spot: what if the book is lost?; contexts: Lending and Catalogue.

## 17. Further reading
- Eric Evans, *Domain-Driven Design* (2003); Vaughn Vernon, *Implementing Domain-Driven Design* (2013)
- Alberto Brandolini, *Introducing EventStorming*
- Microsoft Learn: [domain analysis for microservices](https://learn.microsoft.com/azure/architecture/microservices/model/domain-analysis) (verify link)

## 18. Gaps identified and filled
This document was written to fill a gap in the roadmap.

---
**Previous:** [Architectural styles](03-Architectural-Styles.md) · **Next:** [Data modelling and database choice](05-Data-Modelling-and-Database-Choice.md) · [Learning path](../LEARNING-PATH.md)
