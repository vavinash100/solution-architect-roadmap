# 03 Design patterns and principles: code-level building blocks with C# and Python examples

**Step 63 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. The 23 classic design patterns come from the 1994 book *Design Patterns* by Gamma, Helm, Johnson and Vlissides (the "Gang of Four", GoF). That catalogue is stable. Enterprise patterns (Repository, Unit of Work, Specification, Options, Result) and the SOLID principles are tagged from the wider literature. .NET class names reflect .NET 10 LTS (supported to November 2028 per the earlier web check in [The .NET platform for architects: runtimes, versions, project types, hosting](01-NET-Platform-Fundamentals-for-Architects.md)) and are marked "verify" where an exact API matters. No prices or limits are quoted. This document was **not** web-researched for this round because the subject is stable, so treat library names and licences as "verify".

## 1. Title and learning goals
- State the SOLID principles and four supporting rules (DRY, KISS, YAGNI, composition over inheritance) and the code smell each prevents.
- Describe all 23 GoF patterns in one sentence each, with the place you already meet each in .NET.
- Implement the nine patterns architects meet most (Strategy, Factory, Builder, Decorator, Chain of Responsibility, Observer, Adapter, State, Repository with Unit of Work) in C#, with Python equivalents for three.
- Map each design pattern to its architectural-pattern and cloud-service cousin, and refactor from a code smell towards the right pattern.
- Spot over-engineering and the classic anti-patterns.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
Know what a class, an interface and an object are. [ASP.NET Core application architecture](02-ASP-NET-Core-Application-Architecture.md) is useful for dependency injection. For Python, see [Python for cloud and AI engineers](../01%20Start%20Here/03-Python-for-Cloud-and-AI-Engineers.md). Also read [Architectural styles](../03%20System%20Design/03-Architectural-Styles.md) for the three levels.

## 4. Why
Design patterns are the **bottom row** of the three levels in [Architectural styles](../03%20System%20Design/03-Architectural-Styles.md): they structure classes **inside one component**. A solution architect rarely writes them daily, but must read them in code reviews, recognise them in frameworks, and notice when they are missing or overused.

**Analogy for a novice: sentence shapes in writing.** Good writers reuse proven shapes: a question followed by an answer, a list of three, a comparison. They do not invent a new sentence structure each time. Design patterns are proven shapes for code. Two programmers who both say "this is a Decorator" understand each other in four words.

**The most valuable skill is not memorising 23 names.** It is recognising that the **same idea repeats at three scales**: in code (design pattern), across components (architectural pattern) and across a platform (cloud service). Once you see that, the whole catalogue becomes one idea told three ways (see the table in section 10).

**The warning that goes with every pattern:** a pattern is a *solution to a problem you actually have*. Applied without the problem it is clutter. Many famous patterns exist because older languages lacked features that C# and Python now have built in.

## 5. What it is
**A design pattern is a named, reusable arrangement of classes and objects that solves a common problem in software design.** It is a *template for a solution*, not finished code.

**Part 1. Principles first.** Patterns are applications of these.

| Principle | One-line meaning | Smell it prevents | Tiny example |
|---|---|---|---|
| **S: Single Responsibility** | A class has one reason to change | A 2,000-line `OrderManager` that prices, saves, emails and logs | Separate `PriceCalculator`, `OrderRepository`, `EmailSender` |
| **O: Open/Closed** | Add behaviour by adding code, not editing tested code | A growing `switch` on type that every new feature edits | New discount = new class implementing `IDiscountStrategy` |
| **L: Liskov Substitution** | A subtype must work wherever its base type is expected | A subclass that throws `NotSupportedException` for a base method | A `ReadOnlyList` that inherits from `List` breaks callers |
| **I: Interface Segregation** | Prefer small, focused interfaces | An interface with 20 methods where each implementer uses three | Split `IRepository` into `IReader` and `IWriter` |
| **D: Dependency Inversion** | High-level code depends on abstractions, not concrete classes | Business logic that calls `new SqlConnection(...)` directly | Constructor takes `IOrderRepository`. Container supplies the real one |
| **DRY** | Each piece of knowledge lives in one place | Copy-pasted validation that drifts apart | One validator reused. **But** do not merge things that only *look* alike |
| **KISS** | Prefer the simplest design that works | Layers and factories for a 50-line script | A function beats a class hierarchy |
| **YAGNI** | Do not build for needs you do not have | Plugin systems nobody asked for | Add the abstraction when the **second** use appears |
| **Composition over inheritance** | Assemble behaviour from parts instead of deep class trees | Fragile base classes. Subclass explosion | Give an object a `Strategy` instead of subclassing for each variant |

**Part 2. The 23 GoF patterns in three groups.** "System cousin" is the same idea at architecture scale (see [Architectural patterns](../03%20System%20Design/15-Architectural-Patterns.md)).

**Creational: how objects get made**

| Pattern | Intent | You already see it in .NET (verify) | System cousin |
|---|---|---|---|
| **Factory Method** | Let a method decide which concrete class to create | `ILoggerFactory.CreateLogger`, `IHttpClientFactory.CreateClient` | Provider selection per tenant |
| **Abstract Factory** | Create families of related objects | ADO.NET `DbProviderFactory` (connection, command, adapter) | A deployment stamp that creates a full set of resources |
| **Builder** | Build a complex object step by step | `WebApplication.CreateBuilder`, `StringBuilder`, `UriBuilder` | Bicep or Terraform composing resources |
| **Prototype** | Create new objects by copying an existing one | C# `record` `with` expressions | Cloning a template environment |
| **Singleton** | One instance for the whole app | DI `AddSingleton` lifetime (preferred over a static singleton) | A single shared cache or leader |

**Structural: how objects fit together**

| Pattern | Intent | You already see it in .NET (verify) | System cousin |
|---|---|---|---|
| **Adapter** | Make one interface look like another | `StreamReader` adapts a byte `Stream` to text | Anti-Corruption Layer |
| **Bridge** | Vary abstraction and implementation separately | `ILogger` abstraction with swappable logging providers | Cloud-neutral abstraction over several clouds |
| **Composite** | Treat one item and a group of items the same | `CompositeFileProvider`, configuration providers combined into one view | A folder or management-group hierarchy |
| **Decorator** | Wrap an object to add behaviour without changing it | `GZipStream` wrapping another `Stream`. `DelegatingHandler` | **Sidecar**, service mesh |
| **Facade** | One simple front to a complex subsystem | `File.ReadAllText` over streams and readers | API gateway aggregation, **BFF** |
| **Flyweight** | Share common data between many objects | `string.Intern` | Shared cache entries, CDN edge copies |
| **Proxy** | A stand-in that controls access to the real object | EF Core lazy-loading proxies, `Lazy<T>` | Ambassador, reverse proxy, API gateway |

**Behavioural: how objects talk and share work**

| Pattern | Intent | You already see it in .NET (verify) | System cousin |
|---|---|---|---|
| **Chain of Responsibility** | Pass a request along handlers until one handles it | ASP.NET Core **middleware**, `DelegatingHandler` chains, Azure SDK pipeline policies, credential chains | API Management policy pipeline |
| **Command** | Turn a request into an object | Message-handler request types, `ICommand` in UI frameworks | A queue message carrying a command |
| **Interpreter** | Evaluate sentences of a small language | LINQ `Expression<T>` trees, regular expressions | Rules engines, policy languages |
| **Iterator** | Walk a collection without exposing its structure | `IEnumerable<T>`, `yield return`, `IAsyncEnumerable<T>` | Paged API results with continuation tokens |
| **Mediator** | Objects talk through a middleman, not directly | In-process mediator libraries (third party: check licence terms) | Orchestrator or message bus |
| **Memento** | Capture and restore an object's state | Undo stacks, editor snapshots | Event-sourcing snapshots, backups |
| **Observer** | Tell dependents when something changes | `event`, `IObservable<T>`, `INotifyPropertyChanged` | **Pub/sub**, Event Grid |
| **State** | Behaviour changes with internal state | A state machine for an order or ticket | Saga state, Durable Functions orchestration |
| **Strategy** | Swap an algorithm at run time | `IComparer<T>` passed to a sort, DI choosing an implementation | Feature flags, routing rules, pluggable pricing |
| **Template Method** | Fix the skeleton, let subclasses fill steps | `BackgroundService.ExecuteAsync` override | Pipeline templates with extension points |
| **Visitor** | Add operations to a structure without changing it | Roslyn syntax walkers, `ExpressionVisitor` | Policy or lint walkers over a resource tree |

**Part 3. Enterprise patterns architects meet daily.**

| Pattern | Meaning | Note |
|---|---|---|
| **Dependency Injection (DI) and Inversion of Control** | Objects receive their dependencies instead of creating them | Built into ASP.NET Core. The base that makes most other patterns testable |
| **Repository** | Collection-like access to data hiding storage details | EF Core's `DbSet` already acts like one. Wrap it only for a reason |
| **Unit of Work** | Group changes and commit them together | EF Core's `DbContext.SaveChanges` is one. Do not wrap it twice |
| **Specification** | A reusable, combinable query rule as an object | Useful when the same filters repeat |
| **Options pattern** | Strongly typed configuration via `IOptions<T>` | See [Production readiness: resilience, observability, configuration, secrets, feature flags](09-Resilience-Observability-and-Configuration-on-Azure.md) |
| **Result pattern** | Return success or failure as a value instead of throwing for *expected* failures | Exceptions stay for the unexpected |
| **Null Object** | A do-nothing object instead of `null` | Removes null checks |
| **Active Record vs Data Mapper** | Object saves itself, or a separate mapper saves it | EF Core is a Data Mapper |
| **Domain Event** | An object saying 'something happened in the domain' | Bridges to outbox and messaging |

## 6. How it works
**1. The mechanism behind most patterns: program to an interface.** The caller knows only the abstraction. The container or a factory provides the implementation. Swapping the implementation never touches the caller.

![Animated diagram: 6. How it works](../images/05-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    CL[Caller: CheckoutService] -->|depends on| IF[Interface: IDiscountStrategy]
    IF -.implemented by.-> S1[PercentageDiscount]
    IF -.implemented by.-> S2[BuyOneGetOne]
    IF -.implemented by.-> S3[LoyaltyDiscount]
    DI[DI container] -->|chooses and supplies| CL
```

</details>

**2. Strategy: swap the algorithm.**

![Animated diagram: 6. How it works](../images/05-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
classDiagram
    class CheckoutService {
        -IDiscountStrategy strategy
        +Total(order) decimal
    }
    class IDiscountStrategy {
        <<interface>>
        +Apply(order) decimal
    }
    class PercentageDiscount
    class LoyaltyDiscount
    CheckoutService --> IDiscountStrategy
    IDiscountStrategy <|.. PercentageDiscount
    IDiscountStrategy <|.. LoyaltyDiscount
```

</details>

**3. Decorator: wrap to add behaviour, same interface in and out.**

![Animated diagram: 6. How it works](../images/05-03-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Caller] --> D2[LoggingDecorator]
    D2 --> D1[CachingDecorator]
    D1 --> R[SqlProductRepository: the real one]
```

</details>

The caller still sees one `IProductRepository`. Logging and caching are added without changing the repository. Compare this picture with the Sidecar in [Architectural patterns](../03%20System%20Design/15-Architectural-Patterns.md): it is the same idea one level up.

**4. Chain of Responsibility: the ASP.NET Core middleware pipeline.** Each handler may act, pass on, or stop.

![Animated diagram: 6. How it works](../images/05-03-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    RQ[Request] --> M1[Exception handling]
    M1 --> M2[HTTPS and auth]
    M2 --> M3[Rate limiting]
    M3 --> M4[Endpoint: your code]
    M4 --> M3
    M3 --> M2
    M2 --> M1
    M1 --> RS[Response]
```

</details>

The response travels back through the same handlers in reverse. **Order matters**: putting authentication after the endpoint would be a security defect.

**5. Observer: publish a change, many reactions.**

![Animated diagram: 6. How it works](../images/05-03-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant O as Order aggregate
    participant E as Event dispatcher
    participant M as Email handler
    participant S as Stock handler
    participant A as Audit handler
    O->>E: 1. OrderPlaced
    E->>M: 2. Notify
    E->>S: 3. Notify
    E->>A: 4. Notify
```

</details>

The order does not know who listens. Add a handler without touching the order. When handlers move to other services, this exact shape becomes Service Bus topics.

**6. State: an order's allowed moves.**

![Animated diagram: 6. How it works](../images/05-03-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid: payment succeeded
    Created --> Cancelled: customer cancels
    Paid --> Shipped: warehouse dispatches
    Paid --> Refunded: refund issued
    Shipped --> Delivered: carrier confirms
    Delivered --> [*]
    Cancelled --> [*]
    Refunded --> [*]
```

</details>

A State pattern (or a small transition table) makes illegal moves, such as shipping a cancelled order, impossible by construction.

## 7. Need and when to use it
**Refactor from a code smell towards a pattern. Do not start with the pattern.**

| What you see in the code | Likely fix | Why |
|---|---|---|
| A long `if/else` or `switch` on a type or mode that grows with each feature | **Strategy** (swap behaviour) or **State** (behaviour depends on state) | Open/Closed |
| A constructor with eight parameters, many optional | **Builder** | Readable, validated construction |
| `new ConcreteThing()` scattered across business code | **Factory** or DI | Dependency Inversion, testability |
| Logging, caching, retry or authorisation copy-pasted into many methods | **Decorator** or **Chain of Responsibility** (middleware) | One place for cross-cutting behaviour |
| One change triggers manual calls to five other things | **Observer** or domain events | Remove hidden coupling |
| A third-party API's odd shape leaks into your domain | **Adapter** (and an Anti-Corruption Layer at larger scale) | Protect the domain |
| Many callers need the same awkward sequence of calls | **Facade** | One simple entry |
| The same long loop logic with small step differences | **Template Method** or a function parameter | Reuse the skeleton |
| Tests need a real database to run | **Dependency Injection** plus an interface (Repository) | Seams for fakes |

**Do not use a pattern when:**
- there is one implementation and no second one in sight (an interface per class is clutter, *YAGNI*)
- a plain function or lambda solves it (Strategy in C# can simply be a `Func<Order, decimal>`)
- the language already provides it (iterators, events, `record` copies, DI lifetimes)
- the pattern's name is used in class names to impress (`OrderProcessingStrategyFactoryManager`)

**Architect's role:** set the *few* patterns the whole codebase will use consistently (DI, Options, Result, middleware) in a short decision note, and review for over-abstraction rather than for missing patterns.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Chain of Responsibility in SDKs | Azure SDK HTTP pipeline policies. `DefaultAzureCredential` tries sources in order | AWS SDK default credential provider chain and request handlers | Application Default Credentials lookup order, client interceptors | Polly pipelines, Envoy filter chains |
| Decorator and interceptor | API Management policies, SDK pipeline policies, `DelegatingHandler` | AWS SDK handlers and interceptors, API Gateway mapping | gRPC and HTTP client interceptors | Castle DynamicProxy, Scrutor decoration, Python decorators |
| Observer (event notification) | Event Grid, Service Bus topics, Azure Web PubSub | SNS, EventBridge | Pub/Sub, Eventarc | Kafka, RabbitMQ, MQTT |
| Command (queued request) | Service Bus queue message, Storage Queue | SQS | Cloud Tasks, Pub/Sub | RabbitMQ, Hangfire, MassTransit |
| State machine | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal, Stateless library, MassTransit sagas |
| Strategy via configuration | App Configuration feature flags, keyed DI services | AppConfig feature flags | Firebase Remote Config, Config Controller | LaunchDarkly, Unleash, OpenFeature |
| Adapter and facade | API Management, Azure Functions wrappers | API Gateway, Lambda wrappers | API Gateway, Cloud Run wrappers | Hand-written adapters, OpenAPI-generated clients |
| Builder and infrastructure assembly | Bicep modules, `WebApplication.CreateBuilder` | CDK constructs | Config Connector, Terraform modules | Terraform, Pulumi |
| Repository and data access | EF Core with Azure SQL or Cosmos DB provider, Dapper | EF Core or SDK with RDS, DynamoDB Mapper | EF Core or client libraries with Cloud SQL, Firestore | Hibernate, SQLAlchemy, Django ORM |

**Decision rule:** design patterns are *language-level*, not cloud-level, so the cloud columns above show where the **same idea** reappears as a service or SDK feature. When a managed capability already exists (a credential chain, a retry policy, a state machine service), use it before writing your own implementation of the pattern.

## 9. How to use it (hands-on, Azure first)
**Goal:** implement nine patterns with short, realistic C# and three Python equivalents. All snippets use placeholders and no secrets. Keyed services, `IAsyncEnumerable` and framework details are marked "verify".

**1. Strategy with dependency injection.** Add a new discount by adding a class and one registration. No existing code changes (Open/Closed).

```csharp
public interface IDiscountStrategy { decimal Apply(Order order); }

public sealed class PercentageDiscount(decimal percent) : IDiscountStrategy
{
    public decimal Apply(Order o) => o.Subtotal * percent / 100m;
}
public sealed class LoyaltyDiscount : IDiscountStrategy
{
    public decimal Apply(Order o) => o.Customer.Tier == Tier.Gold ? 5m : 0m;
}

// Registration (keyed services need a recent .NET: verify)
builder.Services.AddKeyedSingleton<IDiscountStrategy>("percent10", new PercentageDiscount(10m));
builder.Services.AddKeyedSingleton<IDiscountStrategy, LoyaltyDiscount>("loyalty");

public sealed class CheckoutService([FromKeyedServices("percent10")] IDiscountStrategy discount)
{
    public decimal Total(Order o) => o.Subtotal - discount.Apply(o);
}
```
*Simplest form:* a `Func<Order, decimal>` parameter. Use a class when the strategy has its own state or dependencies.

**2. Factory.** Do not call `new HttpClient()` yourself. The factory manages connection lifetime.

```csharp
builder.Services.AddHttpClient<ICatalogClient, CatalogClient>(c =>
    c.BaseAddress = new Uri(builder.Configuration["Catalog:BaseUrl"]!));   // value from configuration

public sealed class CatalogClient(HttpClient http) : ICatalogClient
{
    public Task<Product?> GetAsync(int id, CancellationToken ct) =>
        http.GetFromJsonAsync<Product>($"/products/{id}", ct);
}
```

**3. Builder.** Validate at the end, not scattered across the system.

```csharp
public sealed class OrderBuilder
{
    private readonly List<OrderLine> _lines = new();
    private CustomerId? _customer;
    public OrderBuilder ForCustomer(CustomerId id) { _customer = id; return this; }
    public OrderBuilder AddLine(string sku, int qty) { _lines.Add(new(sku, qty)); return this; }
    public Order Build()
    {
        if (_customer is null) throw new InvalidOperationException("Customer is required.");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line is required.");
        return new Order(_customer.Value, _lines.ToArray());
    }
}
// var order = new OrderBuilder().ForCustomer(id).AddLine("SKU-1", 2).Build();
```

**4. Decorator.** Add caching around a repository without touching it.

```csharp
public interface IProductRepository { Task<Product?> GetAsync(int id, CancellationToken ct); }

public sealed class CachedProductRepository(IProductRepository inner, IMemoryCache cache) : IProductRepository
{
    public Task<Product?> GetAsync(int id, CancellationToken ct) =>
        cache.GetOrCreateAsync($"product:{id}", e =>
        {
            e.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            return inner.GetAsync(id, ct);
        });
}

// Registration: the decorator wraps the real one. The Scrutor library can automate this (verify).
services.AddScoped<SqlProductRepository>();
services.AddScoped<IProductRepository>(sp =>
    new CachedProductRepository(sp.GetRequiredService<SqlProductRepository>(), sp.GetRequiredService<IMemoryCache>()));
```

**5. Chain of Responsibility: custom middleware.** A correlation ID travels with every request and its logs.

```csharp
app.Use(async (ctx, next) =>
{
    var id = ctx.Request.Headers["X-Correlation-Id"].FirstOrDefault() ?? Guid.NewGuid().ToString("N");
    ctx.Response.Headers["X-Correlation-Id"] = id;
    using (logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
    {
        await next(ctx);                 // pass to the next handler
    }
});
```
Remember: **order of registration is order of execution** ([ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](02-ASP-NET-Core-Application-Architecture.md)).

**6. Observer with plain events (in-process).**

```csharp
public sealed class OrderService
{
    public event EventHandler<OrderPlaced>? Placed;
    public async Task PlaceAsync(Order o, CancellationToken ct)
    {
        await repo.SaveAsync(o, ct);
        Placed?.Invoke(this, new OrderPlaced(o.Id));   // handlers subscribed elsewhere
    }
}
```
Caution: in-process events are lost if the process dies after saving. Across processes use a broker with an outbox ([Architectural patterns](../03%20System%20Design/15-Architectural-Patterns.md)).

**7. Adapter around a vendor SDK.**

```csharp
public interface ISmsSender { Task SendAsync(string phone, string text, CancellationToken ct); }

internal sealed class VendorSmsAdapter(VendorSdkClient sdk) : ISmsSender
{
    public async Task SendAsync(string phone, string text, CancellationToken ct)
    {
        var req = new VendorSendRequest { To = phone, Body = text };   // vendor's own shape
        var res = await sdk.DispatchAsync(req, ct);
        if (!res.Accepted) throw new SmsFailedException(res.ErrorCode);
    }
}
```
Switching vendor means one new adapter. Tests use a fake `ISmsSender`.

**8. State: a transition table.** Simple and testable, and often enough instead of a class per state.

```csharp
public enum OrderState { Created, Paid, Shipped, Delivered, Cancelled, Refunded }

public static class OrderRules
{
    private static readonly Dictionary<OrderState, OrderState[]> Allowed = new()
    {
        [OrderState.Created] = [OrderState.Paid, OrderState.Cancelled],
        [OrderState.Paid]    = [OrderState.Shipped, OrderState.Refunded],
        [OrderState.Shipped] = [OrderState.Delivered],
    };
    public static bool CanMove(OrderState from, OrderState to) =>
        Allowed.TryGetValue(from, out var next) && next.Contains(to);
}
```

**9. Repository and Unit of Work: when to wrap EF Core.** `DbContext` is already a Unit of Work and `DbSet<T>` already behaves like a repository. Wrap them only to hide query details behind **domain-meaningful methods** or to isolate the data technology:

```csharp
public interface IOrderRepository
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct);
    Task AddAsync(Order order, CancellationToken ct);
}
internal sealed class EfOrderRepository(ShopDbContext db) : IOrderRepository
{
    public Task<Order?> GetAsync(OrderId id, CancellationToken ct) =>
        db.Orders.Include(o => o.Lines).FirstOrDefaultAsync(o => o.Id == id, ct);
    public async Task AddAsync(Order order, CancellationToken ct) => await db.Orders.AddAsync(order, ct);
}
// The application layer calls db.SaveChangesAsync once per request: that is the Unit of Work.
```
Anti-pattern to avoid: a generic `IRepository<T>` with `GetAll()` that returns `IQueryable` everywhere. It leaks the data technology and removes the benefit.

**Python equivalents** (function-first design, so several patterns shrink):

```python
# Strategy: functions are first-class, so no class is needed
def percentage(pct):
    return lambda subtotal: subtotal * pct / 100
discount = percentage(10)
total = 100 - discount(100)

# Decorator: built into the language
import functools, logging
def logged(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        logging.info("calling %s", fn.__name__)
        return fn(*args, **kwargs)
    return wrapper

@logged
def place_order(order_id): ...

# Factory: a registry dictionary
READERS = {"csv": CsvReader, "json": JsonReader}
def make_reader(kind): return READERS[kind]()
```

**AWS and GCP equivalents.** These patterns are language-level and identical on every cloud. The cloud SDKs use the same ideas: credential provider chains (Chain of Responsibility), retry policies (Strategy) and request interceptors (Decorator).

## 10. Architecture patterns and a reference scenario
**Reference scenario: checkout pricing and notification in an online shop, with six patterns.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-03-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    API[Checkout endpoint] --> MW[Middleware chain: correlation, auth, rate limit]
    MW --> SVC[CheckoutService]
    SVC --> FAC[Factory: pick discount strategy for the customer tier]
    FAC --> STR[IDiscountStrategy]
    SVC --> REPO[CachedProductRepository: decorator over SqlProductRepository]
    SVC --> SM[Order state rules: allowed transitions]
    SVC --> EVT[Domain event: OrderPlaced]
    EVT --> H1[Email handler]
    EVT --> H2[Stock handler]
    EVT --> H3[Outbox writer]
    H3 --> BUS[[Service Bus]]
```

</details>

| Step | Pattern | What would go wrong without it |
|---|---|---|
| Request enters | Chain of Responsibility | Auth and rate limit code copied into every endpoint |
| Choose pricing | Factory + Strategy | A growing `switch` edited for every new promotion |
| Load products | Decorator over Repository | Caching mixed into data-access code and tests |
| Move through states | State rules | An order shipped after it was cancelled |
| Announce the result | Observer / domain events | `PlaceOrder` hard-wired to email, stock and audit |
| Leave the process | Outbox (architectural pattern) | A saved order whose event is lost after a crash |

**The same idea at three scales.** Knowing this table is more valuable than knowing 23 names.

| Idea | Code level (design pattern) | Component level (architectural pattern) | Platform level (cloud service) |
|---|---|---|---|
| Wrap to add behaviour | **Decorator** | **Sidecar** | Service mesh |
| Ordered handlers | **Chain of Responsibility** (middleware) | Gateway offloading | API Management policy pipeline |
| Translate between models | **Adapter** | **Anti-Corruption Layer** | Integration layer in an API gateway or Logic Apps connector |
| Notify many parties | **Observer** | **Publisher/Subscriber** | Event Grid, Service Bus topics |
| Request as an object | **Command** | Queue-based work item | Service Bus message, Cloud Tasks |
| Behaviour depends on state | **State** | Saga state | Durable Functions, Step Functions |
| One simple front | **Facade** | **BFF**, Gateway Aggregation | API Management, Front Door |
| Stand-in for the real thing | **Proxy** | **Ambassador** | Reverse proxy, Application Gateway |
| Swap an algorithm | **Strategy** | Feature-flagged routing | App Configuration flags, traffic splitting |
| Build step by step | **Builder** | Pipeline templates | Bicep modules, CDK |

### Worked failure walkthrough: a pattern for every line
1. **What happened.** After a course on design patterns, a team built a factory, a strategy and a decorator for the calculation of a delivery fee. There was one rule: 50, or free above 1,000.
2. **Signal.** A new colleague needs two days to change 50 to 60. The number is in the seventh of nine files.
3. **Why.** A pattern is an answer. Here, nobody had asked the question "**what will change?**"
4. **Fix.** One function with four lines. If a second and a third rule appear, for example by region or by weight, *then* a strategy is useful.
5. **Prevent.** In the review, ask for each additional layer: "Which change becomes easier with it, and has this change ever happened?" If there is no answer, leave it out.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Null Object, Result and Decorator-based retry reduce failure paths. State rules prevent illegal transitions. Hidden global state (Singleton misuse) harms reliability. |
| Security | Middleware and decorators centralise authorisation and validation. Logging decorators can leak secrets or personal data. A shared mutable Singleton is a concurrency and data-leak risk. |
| Cost Optimization | Clear patterns reduce long-term maintenance cost. Over-abstraction increases it. Pattern use has no direct cloud price. Check current pricing for any cloud service the same idea maps to. |
| Operational Excellence | Consistent patterns make code reviewable and testable. DI and interfaces enable fast unit tests. Over-engineering slows delivery. |
| Performance Efficiency | Flyweight and caching decorators help performance. Excess indirection and reflection-heavy proxies have small costs. Measure before optimising. |

## 12. Security, governance and cost
- **Authorisation belongs in a consistent place.** Use middleware or decorators for cross-cutting authorisation, but still check *resource-level* permissions where the data is touched. A missing middleware is a silent hole.
- **Decorators and logs.** A logging decorator that records arguments will record passwords, tokens and personal data unless redaction is designed in.
- **Singleton and shared state.** A singleton holding user-specific state serves one user's data to another. Hold no per-request data in singletons.
- **Prototype and deep copy.** Copying objects can copy secrets or tenant identifiers into the wrong place. Review what is copied.
- **Command pattern and audit.** Commands as objects make audit trails easy. Record who issued what.
- **Deserialisation.** Pattern-heavy plugin designs often deserialise unknown types. Restrict to known types ([Web attack vectors](../04%20APIs%20Identity%20and%20Security/15-Web-Attack-Vectors-and-Defences.md)).
- **Dependency risk.** Third-party pattern libraries (mediators, decorators, mappers) can change licence or lose maintenance. Check current licence terms and maintenance status before adopting, and prefer language features where adequate.
- **Cost.** No cloud cost arises from the patterns themselves. The cost is engineering time: unnecessary abstraction is the expensive part.

## 13. Common pitfalls and anti-patterns
- **Singleton as global variable.** Hidden shared state, hard tests, thread-safety bugs. Prefer a DI singleton lifetime for stateless services.
- **Service Locator.** Calling `serviceProvider.GetService<T>()` throughout business code hides dependencies. Use constructor injection.
- **Interface for every class.** One implementation, no second in sight. Add the interface when the second need appears (YAGNI).
- **Generic `IRepository<T>` with `IQueryable` leakage.** Query logic spreads everywhere and the abstraction protects nothing.
- **Wrapping EF Core twice** (repository over `DbSet`, unit of work over `DbContext`) with no added value.
- **God class** that does everything. Break by responsibility.
- **Deep inheritance trees.** Prefer composition.
- **Pattern names in class names** to look sophisticated (`OrderStrategyFactoryManager`).
- **Premature DRY.** Merging code that only looks the same couples unrelated features. Wait for the third repetition.
- **Exceptions for normal control flow** instead of a Result for expected failures.
- **Anemic domain model.** Entities with only getters and setters while all rules live in services scattered around.

## 14. Solution Architect decision lens
**Trade-offs:** Flexibility now versus simplicity now. Abstraction for future change versus code you can read in one sitting. Framework features versus hand-built patterns. Team familiarity versus textbook purity. **Stakeholder questions:** What change are we trying to make cheap? Will a second implementation really exist? Who will maintain this and do they know the pattern? Is a language or framework feature already doing this? What does it cost to test? **Checklist:** Problem named before the pattern. A written list of the few team-wide patterns (DI, Options, Result, middleware). Interfaces only where a seam is needed. No secrets in logging decorators. Per-request state kept out of singletons. Review for over-abstraction as well as under-abstraction.

## 15. Glossary
- **Design pattern:** a named, reusable arrangement of classes and objects solving a common design problem.
- **GoF:** the 'Gang of Four', authors of the 1994 *Design Patterns* book with 23 patterns.
- **SOLID:** five object-oriented design principles (Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion).
- **Dependency Injection (DI):** supplying an object's dependencies from outside rather than creating them inside.
- **Inversion of Control (IoC):** a framework or container calls your code, instead of your code driving everything.
- **Abstraction:** a simplified interface that hides detail.
- **Coupling and cohesion:** coupling is how much parts depend on each other (keep low). Cohesion is how closely a part's contents belong together (keep high).
- **Composition over inheritance:** build behaviour by combining objects instead of subclassing.
- **Middleware:** a handler in an ordered request pipeline.
- **Domain event:** an object stating that something meaningful happened in the domain.
- **Aggregate:** a cluster of objects treated as one unit for changes (Domain-Driven Design term).
- **Anti-pattern:** a common response to a problem that looks sensible and causes harm.
- **Seam:** a place where behaviour can be replaced without editing code, such as an interface used in tests.

## 16. Self-check questions and an exercise
1. Which SOLID principle does Strategy support most directly and why?
2. Why is `DefaultAzureCredential` an example of Chain of Responsibility?
3. When is a Repository over EF Core useful and when is it clutter?
4. What is the difference between a Decorator and a Proxy?
5. Why can an in-process Observer lose events and how does an architecture fix it?
6. A switch on `customer.Type` appears in nine files. Which patterns would you consider first?

**Exercise.** Take a small function that calculates an order total with a six-branch `if/else` for customer types and also logs and caches the result. (a) Name each smell. (b) Refactor on paper to Strategy for the rules, Decorator for logging and caching, and a Factory (or keyed DI) to choose the strategy. (c) Draw the class or flow diagram. (d) Write one sentence saying where you would **not** add an interface, and why. (e) State the architectural-pattern and cloud-service cousin of each pattern you used.

**Answers.** 1) Open/Closed: new behaviour arrives as a new class, with no edit to tested code. 2) It tries a list of credential sources in order and stops at the first that works. Each source either handles the request or passes on. 3) Useful when it hides query detail behind domain-named methods or isolates the data technology. Clutter when it only re-exposes DbSet methods, since DbContext is already a Unit of Work and DbSet already acts like a repository. 4) A Decorator adds behaviour to an object while keeping the same interface. A Proxy controls access to the object (lazy loading, remote access, permission checks). They look alike structurally, and intent differs. 5) If the process stops after saving but before handlers run, nothing is recorded. Across processes use a transactional outbox and a broker, with idempotent consumers. 6) Strategy (per-type behaviour), Factory (choose it), possibly Polymorphism (a method on the type), and State if the type changes over time. Exercise sketch: smells are a long switch (Open/Closed), mixed responsibilities (Single responsibility) and cross-cutting code in business logic. Use IDiscountStrategy per type, CachingDecorator and LoggingDecorator over the calculator, keyed DI or a factory to select. Do not add an interface for the logger formatting helper with a single use. Cousins: Strategy to feature flags, Decorator to Sidecar and service mesh, Factory to provider selection per tenant.

## 17. Further reading
- Gamma, Helm, Johnson, Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software* (verify current edition)
- Refactoring Guru design patterns catalogue: refactoring.guru/design-patterns (verify)
- Microsoft Learn, .NET dependency injection and ASP.NET Core middleware documentation on [learn.microsoft.com](https://learn.microsoft.com) (verify page paths)
- Robert C. Martin, *Clean Architecture* (verify current edition)
- Martin Fowler, *Patterns of Enterprise Application Architecture* and [martinfowler.com/eaaCatalog](https://martinfowler.com/eaaCatalog) (verify)
- Eric Evans, *Domain-Driven Design* (verify current edition)
- Azure Architecture Center, cloud design patterns: [learn.microsoft.com/azure/architecture/patterns](https://learn.microsoft.com/azure/architecture/patterns) (web-checked in [Architectural patterns](../03%20System%20Design/15-Architectural-Patterns.md))

## 18. Gaps identified and filled
**Also covered:** SOLID and supporting rules, all 23 GoF patterns in three tables with .NET and system-scale cousins, enterprise patterns (DI, Repository, Unit of Work, Options, Result), nine C# implementations and three Python equivalents, a smell-to-pattern guide, six diagrams, and the three-scale mapping table. **Not covered here:** every GoF pattern with full code (only the nine most useful), functional-programming alternatives in depth, and DDD tactical design beyond a glossary. **Not web-checked:** library names, licences and exact .NET API signatures, which are marked verify.

---
**Previous:** [ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](02-ASP-NET-Core-Application-Architecture.md) · **Next:** [Azure SQL: Database, Managed Instance, tiers, resilience and security](04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md) · [Learning path](../LEARNING-PATH.md)
