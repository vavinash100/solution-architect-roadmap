# Scenario questions: SOLID, design patterns and architectural patterns

**Step 194 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. 16 scenarios on when to apply a principle or pattern, what to consider and when not to. Written for practice; not collected from real interviews, and not a description of how any real company builds its system.

## 1. Title and learning goals
- Apply each SOLID principle to a concrete code problem.
- Choose a design or architectural pattern and say what it costs.

## 2. Level path
- **Novice:** read the diagram and situations. **Practitioner:** answer aloud first. **Architect:** change a constraint and answer again.

## 3. Prerequisites
[Design patterns and principles](../05%20System%20Design%20Concepts/24-Design-Patterns-and-Principles.md); basic C#.

## 4. Why
Interviewers give a familiar product and watch how you find the hard parts and choose a design.

## 5. What it is
**Plain language.** Problems a real system meets, with ways to reason about each one.
**Technical definition.** Requirements, pattern choices with conditions, and failure-based questions.

## 6. How it works
1. Name the problem in one sentence.
2. Ask what changes often and what must not break.
3. Try the simplest design first.
4. Add one pattern only if it removes that problem.

![Animated diagram: Scenario questions: SOLID, design patterns and architectural patterns](../images/22-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Problem] --> C[What changes often] --> S[Simplest design] --> N{Enough?}
    N -->|yes| K[Keep it]
    N -->|no| A[Add one pattern] --> M[Measure and review]
```

</details>

## 7. Need and when to use it
Use a pattern only when you can name the problem it solves here. Each choice below also says when not to use it.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Publish and subscribe | Service Bus topics, Event Grid | SNS, EventBridge | Pub/Sub | RabbitMQ |
| Workflow and saga | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal |
| Gateway and BFF hosting | API Management, Container Apps | API Gateway, Fargate | Apigee, Cloud Run | YARP, Kong |

## 9. How to use it (hands-on, Azure first)
1. Draw the design from memory, then compare.
2. Build the riskiest part as a small lab and force the failure.
3. Delete the lab resources afterwards.

## 10. Architecture patterns and a reference scenario
### SOLID principles

### Scenario 1: Single responsibility: the 900-line OrderService

**Situation.** One class validates orders, calculates tax, saves to the database and sends email. Every change breaks something else.

**Question.** What do you change, and how far do you go?

<details><summary>What a strong answer covers</summary>

- Split by reason to change: validation, pricing, persistence, notification.
- Keep a thin application service that coordinates them.
- Put tests around current behaviour before moving code.
- Do not create a class per method; cohesion matters more than size.

**Follow-up:** Is a long class always a violation?<br>**Answer:** No. A long class with one reason to change can be fine.

**Weak answer:** Splits it into many tiny classes with no clear purpose.

</details>

### Scenario 2: Open/closed: a new payment method every month

**Situation.** A switch statement on payment type is copied in five places.

**Question.** How do you make adding a method safe?

<details><summary>What a strong answer covers</summary>

- Define a payment interface and one implementation per provider.
- Register implementations with dependency injection and pick one by key.
- A new method adds a class and a registration, not edits in five places.
- Keep a plain switch if there are two cases that rarely change.

**Follow-up:** Which pattern is this?<br>**Answer:** Strategy, often with a small factory to select it.

**Weak answer:** Adds an abstraction for every possible future need.

</details>

### Scenario 3: Liskov substitution: the refund that throws

**Situation.** GiftCardPayment inherits from Payment, but its Refund method throws NotSupportedException.

**Question.** What is wrong and what do you do?

<details><summary>What a strong answer covers</summary>

- Callers cannot use the subtype wherever the base type is expected.
- Separate the capability: an IRefundable interface for methods that can refund.
- Prefer composition over an inheritance tree built for code reuse.

**Follow-up:** How would a test catch this?<br>**Answer:** Run the same behaviour tests against every implementation of the base type.

**Weak answer:** Catches the exception at the call site.

</details>

### Scenario 4: Interface segregation: the repository with 30 methods

**Situation.** A read-only report service must implement or mock create, delete and bulk methods it never uses.

**Question.** How do you redesign the contract?

<details><summary>What a strong answer covers</summary>

- Split into small interfaces based on what each client needs.
- For example a reader and a writer; one class may implement both.
- Do not split so finely that every class needs ten dependencies.

**Follow-up:** What does this have to do with CQRS?<br>**Answer:** Both separate reads from writes; this is at code level, CQRS at model or service level.

**Weak answer:** Leaves unused methods throwing errors.

</details>

### Scenario 5: Dependency inversion: cannot test without the cloud

**Situation.** Business logic creates a Service Bus client directly, so tests need a real namespace.

**Question.** How do you fix it?

<details><summary>What a strong answer covers</summary>

- The business layer declares an interface in its own terms, such as IOrderEvents.
- Infrastructure implements it with Service Bus.
- Inject it; use a fake in unit tests and a real resource in a few integration tests.

**Follow-up:** Should every class have an interface?<br>**Answer:** No. Add one at boundaries or where there is more than one real implementation.

**Weak answer:** Mocks the SDK types everywhere.

</details>

Strategy for the second scenario in C#:

```csharp
public interface IPaymentMethod
{
    string Key { get; }
    Task<PaymentResult> PayAsync(Order order, CancellationToken ct);
}

public sealed class Checkout(IEnumerable<IPaymentMethod> methods)
{
    public Task<PaymentResult> PayAsync(string key, Order order, CancellationToken ct) =>
        methods.Single(m => m.Key == key).PayAsync(order, ct);
}
```

### Design patterns

### Scenario 6: Three delivery partners, three strange APIs

**Situation.** Each courier returns different status codes and formats.

**Question.** Which pattern keeps your domain clean?

<details><summary>What a strong answer covers</summary>

- Adapter: one internal interface, one adapter per partner.
- Map their statuses to yours at the edge.
- Add timeouts and a circuit breaker per partner.

**Follow-up:** Adapter or facade?<br>**Answer:** Adapter changes an interface to the one you need; facade simplifies a complex subsystem.

**Weak answer:** Spreads partner codes through the business logic.

</details>

### Scenario 7: Logging, retry and caching everywhere

**Situation.** Every repository method repeats the same cross-cutting code.

**Question.** How do you remove the duplication?

<details><summary>What a strong answer covers</summary>

- Decorator around the interface, or middleware and pipeline behaviours.
- Use a resilience library for retry rather than hand-written loops.
- Keep the order clear, because retry outside or inside caching behaves differently.

**Follow-up:** When is a decorator a bad idea?<br>**Answer:** When the chain becomes hard to follow or debug.

**Weak answer:** Copies the code into a base class.

</details>

### Scenario 8: Order status rules in if statements

**Situation.** Cancelled orders sometimes get shipped.

**Question.** What structure prevents illegal moves?

<details><summary>What a strong answer covers</summary>

- State machine: allowed states and transitions defined in one place.
- Apply the change with a version check so two updates cannot both win.
- Publish an event on each transition.

**Follow-up:** Do you need one class per state?<br>**Answer:** Only if behaviour differs a lot by state; a transition table is often enough.

**Weak answer:** Adds more boolean flags.

</details>

### Scenario 9: Many things happen after checkout

**Situation.** Email, loyalty points, analytics and warehouse all react to an order.

**Question.** How do you stop checkout depending on all of them?

<details><summary>What a strong answer covers</summary>

- Publish an OrderPlaced event; each consumer subscribes (observer, at system level pub/sub).
- Use an outbox so the event is not lost.
- Keep synchronous only what the user must know now.

**Follow-up:** What do you lose?<br>**Answer:** Immediate consistency and an easy view of the whole flow, so add tracing.

**Weak answer:** Calls all four services in a row.

</details>

### Scenario 10: Is the singleton the problem?

**Situation.** A hand-written static cache causes strange test failures and stale data.

**Question.** What do you recommend?

<details><summary>What a strong answer covers</summary>

- Register one instance through dependency injection instead of static state.
- Make it thread safe and give entries an expiry.
- With several app instances use a distributed cache.

**Follow-up:** Is singleton an anti-pattern?<br>**Answer:** A single instance is often right; hidden global mutable state is the problem.

**Weak answer:** Adds locks around everything.

</details>

### Scenario 11: Patterns for the sake of patterns

**Situation.** A simple CRUD service has a generic repository, unit of work, mediator and factories. New developers are lost.

**Question.** What do you do?

<details><summary>What a strong answer covers</summary>

- Ask what problem each layer solves.
- EF Core already provides repository and unit-of-work behaviour.
- Remove layers gradually with tests; keep those that isolate real change.

**Follow-up:** How do you prevent it happening again?<br>**Answer:** Require a short decision record that names the problem before adding a pattern.

**Weak answer:** Adds documentation and keeps all layers.

</details>

### Choosing an architectural pattern

### Scenario 12: Startup with three developers

**Situation.** A new marketplace must launch in four months with unclear demand.

**Question.** Which architecture?

<details><summary>What a strong answer covers</summary>

- Modular monolith with clear module boundaries and one database with separate schemas.
- A queue for slow work such as email and image processing.
- Extract services later where load or team ownership demands it.

**Follow-up:** What makes later extraction possible?<br>**Answer:** No cross-module table access; modules talk through interfaces or events.

**Weak answer:** Starts with fifteen microservices.

</details>

### Scenario 13: Reads are a thousand times writes

**Situation.** Product pages are read constantly and changed rarely.

**Question.** CQRS or caching?

<details><summary>What a strong answer covers</summary>

- Start with caching and a read replica.
- Use CQRS with a separate read model when queries need a different shape, such as search.
- Accept and explain the delay between write and read.

**Follow-up:** Do CQRS and event sourcing go together?<br>**Answer:** They can, but neither requires the other.

**Weak answer:** Applies CQRS to every service.

</details>

### Scenario 14: An auditor wants the full history

**Situation.** A wallet service must show how every balance was reached.

**Question.** Is event sourcing justified?

<details><summary>What a strong answer covers</summary>

- It can be: the events are the record and balances are derived.
- A ledger table with append-only entries is a simpler option.
- Plan for schema changes, snapshots and erasure of personal data.

**Follow-up:** What is hard about it?<br>**Answer:** Changing event formats and querying current state without projections.

**Weak answer:** Uses it because it is modern.

</details>

### Scenario 15: One API for mobile and web

**Situation.** The mobile app makes twelve calls to draw one screen.

**Question.** Which pattern?

<details><summary>What a strong answer covers</summary>

- Backend for frontend: one aggregating API per client type.
- Call services in parallel with timeouts and partial results.
- A gateway handles cross-cutting concerns, not business logic.

**Follow-up:** GraphQL instead?<br>**Answer:** Reasonable when clients need flexible shapes; add query cost limits and authorisation per field.

**Weak answer:** Puts aggregation logic into the gateway.

</details>

### Scenario 16: Testing needs a database for everything

**Situation.** Business rules are mixed with controllers and SQL.

**Question.** What structure helps?

<details><summary>What a strong answer covers</summary>

- Hexagonal or clean architecture: rules in the centre, ports and adapters outside.
- Apply it where rules are rich; a simple CRUD area does not need it.
- Migrate one use case at a time.

**Follow-up:** Layered versus hexagonal?<br>**Answer:** In layered, business code often depends on data access; hexagonal inverts that.

**Weak answer:** Rewrites the whole application.

</details>

## 11. Well-Architected view
| Pillar | What to mention |
|---|---|
| Reliability | Retries, idempotency and what the user sees during failure. |
| Security | Authorisation per record, protected payment and personal data. |
| Cost Optimization | The busiest path and biggest storage or transfer cost (check current pricing). |
| Operational Excellence | Business measures as well as errors and latency. |
| Performance Efficiency | The first hot spot and how you partition it. |

## 12. Security, governance and cost
Use made-up data in labs. Keep secrets out of code and documents.

## 13. Common pitfalls and anti-patterns
- Choosing microservices or a broker before naming the requirement.
- Ignoring duplicates, late messages and hot keys.
- Promising exactly-once delivery instead of idempotent handling.

## 14. Solution Architect decision lens
State the constraint, two options, your choice, what you give up and the signal that would make you change it.

## 15. Glossary
- **Idempotent:** safe to repeat. **Saga:** steps with compensations. **CQRS:** separate write and read models. **Fan-out:** one event copied to many receivers.

## 16. Self-check questions and an exercise
1. Which choice here would you reverse for a team of three?
2. Which failure is the most costly to the business?

**Exercise.** Take a class you wrote and list its reasons to change.

**Answers.** 1) Usually the split into many services: a modular monolith keeps the boundaries with less to operate. 2) State it with money or trust lost, then point to the scenario that covers it.

## 17. Further reading
- [Architectural styles](../05%20System%20Design%20Concepts/22-Architectural-Styles.md)
- [Architectural patterns](../05%20System%20Design%20Concepts/23-Architectural-Patterns.md)
- [Design patterns and principles](../05%20System%20Design%20Concepts/24-Design-Patterns-and-Principles.md)

## 18. Gaps identified and filled
**Also covered:** Scenario practice for design choices and real-time challenges.

---
**Previous:** [Scenario questions: working as a Solution Architect](11-Scenarios-Solution-Architect-Practice.md) · **Next:** [Real-time case study: e-commerce platform](13-Real-Time-Case-Study-E-Commerce.md) · [Learning path](../LEARNING-PATH.md)
