# 10 Resources, URLs and HTTP methods

**Step 10 of 218** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Read an HTTP request and response line by line.
- Design addresses (URLs) around things, not actions.
- Choose the right method, and say which ones are safe to repeat.
- Explain why a retry can create two orders, and how to stop it.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Networking and the request path](09-Networking-and-the-Request-Path.md). Section 9 uses C# and the .NET SDK. You can follow it without knowing C#.

## 4. Why
The shop's first API had these addresses:
```text
POST /getOrder
GET  /deleteOrder?id=42
POST /order_update_v2_final
```
It worked, until three things happened. A search engine followed the links and **deleted orders**, because `GET` is supposed to be harmless. Nothing could be cached, because reading used `POST`. And every new developer asked the same question: "what is it called this time?"

HTTP already has clear rules. Browsers, caches, gateways and libraries all depend on them. Follow the rules, and you get caching, safe retries and predictable behaviour for free.

## 5. What it is
**Plain language.** An API is a menu for programs. The **URL** says which thing you mean. The **method** says what you want to do with it.

**Analogy.** A library. The shelf mark is the URL. "Look at", "add", "replace" and "remove" are the methods. The shelf mark does not change when you do something different with the book.

**Technical definition.** A **resource** is anything worth naming: an order, a customer, a list of orders. It has a **URI** (its address). A **representation**, usually JSON, is what travels over the network. This style is known as **REST**.

### One request, line by line
```text
POST /orders HTTP/1.1                      <- method, path, version
Host: api.example.com                      <- which site
Content-Type: application/json             <- what I am sending
Authorization: Bearer <token>              <- who I am

{"item":"book","quantity":2}               <- the body
```
```text
HTTP/1.1 201 Created                       <- the status: did it work?
Location: /orders/7023399c                 <- where the new thing lives
Content-Type: application/json

{"id":"7023399c","item":"book","quantity":2,"status":"placed"}
```

## 6. How it works
### The methods
| Method | Means | Safe? (changes nothing) | Idempotent? (repeating adds nothing) | Shop example |
|---|---|---|---|---|
| `GET` | Read | Yes | Yes | `GET /orders/42` |
| `POST` | Create, or start some work | No | **No** | `POST /orders` |
| `PUT` | Replace the whole thing | No | Yes | `PUT /orders/42` |
| `PATCH` | Change a part | No | Not guaranteed | `PATCH /orders/42` |
| `DELETE` | Remove | No | Yes | `DELETE /orders/42` |

**Two words worth learning well.**
- **Safe:** you can do it without changing anything, like looking through a window.
- **Idempotent:** doing it five times leaves the same result as doing it once, like pressing a lift button. The *result* is the same, but the *answer* may differ: the second `DELETE` may return 404, and the order is just as gone.

![Animated diagram: 6. How it works](../images/01-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] -->|GET /orders/42| R[(Order 42)]
    C -->|PUT /orders/42| R
    C -->|DELETE /orders/42| R
    C -->|POST /orders| N[New order]
```

</details>

### Designing the addresses
1. **Name things, in the plural.** `/orders`, `/orders/42`.
2. **Show belonging, but not too deep.** `/orders/42/items` is good. `/customers/7/orders/42/items/3/price` is not: `/order-items/3` is easier.
3. **Filter with a query string.** `/orders?status=paid&city=Pune`.
4. **No verbs for normal work.** `DELETE /orders/42`, not `/deleteOrder`.
5. **Actions become things.** Cancelling is more than a change of one field: it may trigger a refund. So create a cancellation: `POST /orders/42/cancellation`.
6. **Choose one style** and keep it: lowercase, words separated by hyphens.

**Try it.** Improve these three. Answers below.
```text
a) GET  /getAllOrdersForCustomer?id=7
b) POST /orders/42/delete
c) GET  /orders/42/sendReceipt
```
*Answers: a) `GET /customers/7/orders`, or `GET /orders?customerId=7`. b) `DELETE /orders/42`. c) `POST /orders/42/receipts`. The last one sends an email, so it must not be a `GET`.*

## 7. Need and when to use it
**Use this style** for almost every HTTP API, above all when other teams or companies will call it.

**Choose something else when**
- two of your own services call each other very often: gRPC is faster;
- a mobile app needs many different views in one call: GraphQL may help;
- the server must push messages: look at WebSocket or server-sent events.

[REST vs GraphQL vs gRPC](../04%20APIs%20Identity%20and%20Security/09-REST-vs-GraphQL-vs-gRPC.md) compares them.

**Be practical.** If nobody can agree on the noun, a clear and documented action such as `POST /orders/42/recalculate` is better than a clever name.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Publish and protect an API | API Management | API Gateway | Apigee, API Gateway | Kong |
| List all the APIs in a company | API Center | n/a (tags, developer portal) | Apigee API hub | Backstage |
| Describe an API | OpenAPI file | OpenAPI file | OpenAPI file | OpenAPI, TypeSpec |
| Check the style automatically | Spectral in the pipeline | Same | Same | Spectral, Redocly |
| Test by hand | `.http` files in Visual Studio | Same | Same | Postman, Bruno, `curl` |

## 9. How to use it (hands-on, Azure first)
**Goal:** build a small orders API and see the rules at work.

**1. Create the project** and replace the content of `Program.cs`:
```bash
dotnet new web -n OrdersApi
cd OrdersApi
```
```csharp
using System.Collections.Concurrent;

var app = WebApplication.CreateBuilder(args).Build();
var orders = new ConcurrentDictionary<string, Order>();    // in memory, for learning only

app.MapGet("/orders/{id}", (string id) =>
    orders.TryGetValue(id, out var order) ? Results.Ok(order) : Results.NotFound());

app.MapGet("/orders", (string? status) =>
    orders.Values.Where(o => status is null || o.Status == status));

app.MapPost("/orders", (NewOrder input) =>
{
    var order = new Order(Guid.NewGuid().ToString("N")[..8], input.Item, input.Quantity, "placed");
    orders[order.Id] = order;
    return Results.Created($"/orders/{order.Id}", order);
});

app.MapPut("/orders/{id}", (string id, NewOrder input) =>
    orders.TryGetValue(id, out var old)
        ? Results.Ok(orders[id] = old with { Item = input.Item, Quantity = input.Quantity })
        : Results.NotFound());

app.MapPost("/orders/{id}/cancellation", (string id) =>
    orders.TryGetValue(id, out var order)
        ? Results.Ok(orders[id] = order with { Status = "cancelled" })
        : Results.NotFound());

app.MapDelete("/orders/{id}", (string id) =>
{
    orders.TryRemove(id, out _);
    return Results.NoContent();                            // the same answer the second time
});

app.Run();

record NewOrder(string Item, int Quantity);
record Order(string Id, string Item, int Quantity, string Status);
```

**2. Run it** with `dotnet run --urls http://localhost:5000`, and open a second terminal. (In Windows PowerShell, use `curl.exe`, or put these calls in an `.http` file.)

**3. Create an order.** `-i` shows the status and the headers.
```bash
curl -i -X POST http://localhost:5000/orders \
  -H "Content-Type: application/json" -d '{"item":"book","quantity":2}'
```
```text
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Location: /orders/7023399c

{"id":"7023399c","item":"book","quantity":2,"status":"placed"}
```

**4. Repeat each method, and watch the difference.** Put your own id in the address.

| Call, sent twice | Result |
|---|---|
| `PUT /orders/7023399c` with quantity 3 | The same order, with quantity 3, both times |
| `DELETE /orders/7023399c` | 204 both times. The order is gone |
| `POST /orders` | **Two orders** with different ids |

**5. Describe it.** An OpenAPI file is the contract that others read:
```yaml
openapi: 3.1.0
info: { title: Orders API, version: "1.0.0" }
paths:
  /orders/{orderId}:
    get:
      summary: Get one order
      parameters:
        - { name: orderId, in: path, required: true, schema: { type: string } }
      responses:
        "200": { description: The order }
        "404": { description: There is no such order }
```

**6. In Azure.** Import the file into API Management. Callers then get one address, a documentation page, keys and limits, and your code stays private behind it.
- AWS: import the file into API Gateway. GCP: use it with Apigee or API Gateway.

## 10. Architecture patterns and a reference scenario
**Pattern: contract first.** Agree on the OpenAPI file before anyone writes code. The website team and the API team can then work at the same time.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Spec[OpenAPI in repo] --> CI[CI: lint + contract tests]
    CI --> APIM[APIM]
    Spec --> Docs[Developer portal]
    Spec --> SDK[Generated client SDKs]
```

</details>

**Reference scenario.** A delivery company will read the shop's orders. The two teams agree on `GET /deliveries?status=ready` and `POST /deliveries/{id}/confirmation`. They do not share the shop's database tables, so the shop can still change them.

### Worked failure walkthrough: one click, two orders
![Animated diagram: One click, two orders](../images/01-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant API as Orders API
    participant DB as Database
    App->>API: 1. POST /orders
    API->>DB: 2. Save order 1
    API--xApp: 3. The answer is lost
    App->>API: 4. POST /orders again
    API->>DB: 5. Save order 2 (a duplicate)
```

</details>

1. **What happened.** On a train, Asha taps "Buy". The API saves the order. The connection drops before the answer arrives.
2. **The app tries again.** From its side, the call failed. `POST` is not idempotent, so a second order is created.
3. **Signal.** Customers write "you charged me twice", mostly from mobile phones.
4. **Wrong fixes.** *Disable the button:* it does not help when the network or a library repeats the call. *Reject equal orders:* some people do want two books.
5. **Right fix: an idempotency key.** The app creates a random key for each **purchase**, and sends the same key with every attempt:
```text
POST /orders
Idempotency-Key: 5b1f0c9e-6d1e-4b0e-9a36-2f0d2f8f7c11
```
   The server stores the key together with the order. When it sees the key again, it returns the first answer and creates nothing.
6. **The detail that people miss.** Save the key and the order in **one database transaction**. Otherwise two attempts at the same moment can both get through.

You will build this fully in [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md) (step 36).

### A second failure: the helpful robot
An internal page had the link `GET /orders/42/approve`. A browser add-on that loads links in advance opened the page and approved forty orders. **Lesson:** a `GET` must never change anything. Someone, or something, will follow it.

## 11. Well-Architected view
| Pillar | What good API design gives |
|---|---|
| Reliability | Clients know what they can safely repeat |
| Security | Predictable addresses make access rules easy to write and to review |
| Cost optimization | `GET` answers can be cached, so fewer calls reach your servers |
| Operational excellence | Clear names make logs and dashboards readable |
| Performance efficiency | Small answers, pages and caching |

## 12. Security, governance and cost
- **Check permission on every single item.** Changing `/orders/42` to `/orders/43` must not show someone else's order. This is one of the most common API weaknesses. A hard-to-guess id helps a little, but it does not replace the check.
- **Never put secrets or personal data in a URL.** URLs end up in logs and browser history.
- **Return a page, not everything:** `/orders?limit=50`.
- **Write a one-page style guide** and check it automatically.
- **Cost drivers:** number of calls, data sent, gateway size. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| `GET` that changes data | Robots and caches cause changes | `POST`, `PUT`, `PATCH` or `DELETE` |
| `POST` for everything | No caching, no safe retries | Use the methods |
| Verbs in addresses | A new name for every action | Name the thing |
| Table names in addresses (`/tbl_ord_hdr`) | You can never change the database | Name what the caller understands |
| `PUT` with only some fields | The missing fields may be erased | `PATCH` for a part |
| Mixed styles | Everybody guesses | One guide, checked in the pipeline |

## 14. Solution Architect decision lens
**Trade-offs.** Pure rules against practical names. One general API for all against a tailored one for each client.

**Ask:** Who calls this, and can we update them? What happens if a call arrives twice? What may be cached, and for how long? How will we change it in two years?

**Checklist:**
- [ ] Resources named with the business, not from the tables.
- [ ] No `GET` changes anything.
- [ ] Every `POST` that costs money accepts an idempotency key.
- [ ] Permission checked per item.
- [ ] OpenAPI file in Git, checked in the pipeline.

## 15. Glossary
- **API (application programming interface):** the agreed way for one program to use another.
- **Resource:** a thing the API exposes, such as an order.
- **URI and URL:** the address of a resource. In daily work people use the two words for the same thing.
- **Method:** the action you ask for, such as `GET` or `POST`.
- **Header:** extra information about a request or response.
- **Body:** the content that is sent.
- **JSON:** a simple text format for data.
- **Safe:** the call changes nothing.
- **Idempotent:** repeating the call leaves the same result as doing it once.
- **Idempotency key:** a unique value that lets the server recognise a repeated call.
- **REST:** a style of API built on resources and standard methods.
- **OpenAPI:** a standard file format that describes an HTTP API.
- **Query string:** the part of an address after the `?`.

## 16. Self-check questions and an exercise
1. Which methods are idempotent?
2. `DELETE` returns 204 the first time and 404 the second. Is it still idempotent?
3. Improve `POST /createUser`.
4. Why does disabling the "Buy" button not solve double orders?
5. What is wrong with `GET /orders/42/approve`?

**Exercise.** Design the addresses and methods for a library: search for books, reserve a book, cancel a reservation, extend a loan. Mark which calls need an idempotency key.

**Answers.** 1) `GET`, `PUT` and `DELETE` (also `HEAD` and `OPTIONS`). 2) Yes: the result is the same, and only the answer differs. 3) `POST /users`. 4) The network or a library can also repeat the call. 5) It changes data with a method that must be safe. Exercise, one good answer: `GET /books?title=...`; `POST /reservations`; `DELETE /reservations/{id}`; `POST /loans/{id}/extensions`. The two `POST` calls need a key: a repeated extension would add the days twice.

## 17. Further reading
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110), section 9 on methods.
- [Web API design best practices](https://learn.microsoft.com/azure/architecture/best-practices/api-design) (Azure Architecture Center).
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) (GitHub, verify).

## 18. Gaps identified and filled
**Also covered:** a request read line by line, double orders, and a working API. The C# code and the calls were run with .NET 10, and the outputs are real (some headers left out).
**Verify:** the import steps in your gateway.

---
**Previous:** [Networking and the request path](09-Networking-and-the-Request-Path.md) · **Next:** [Status codes and errors](11-Status-Codes-and-Errors.md) · [Learning path](../LEARNING-PATH.md)
