# 11 Status codes and errors (RFC 9457)

**Step 11 of 218** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h

> Information reflects December 2026. Azure first. RFC 9457 obsoletes RFC 7807 (checked).

## 1. Title and learning goals
You will be able to:
- Choose the right status code, and explain why it matters.
- Tell 401 from 403, and 400 from 409 and 422.
- Return errors that a program can act on and a person can understand.
- Decide which errors a client should retry.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Resources, URLs and HTTP methods](10-Resources-URLs-and-HTTP-Methods.md). Section 9 extends the small API from that step.

## 4. Why
One night the shop's payments stopped working for three hours. The dashboard was green the whole time. The API had answered like this:
```text
HTTP/1.1 200 OK

{"success": false, "error": "Payment provider not available"}
```
To the monitoring, 200 means "all good". So nobody was woken up, the app did not try again, and a cache could even have stored the failure. **The status code is not decoration. Machines act on it.**

## 5. What it is
**Plain language.** The status code is the headline. The body of the error is the article.

**Analogy.** A letter returned by the post office. "Address does not exist" means correct it. "Nobody at home" means try again tomorrow. "Something went wrong" helps nobody.

**Technical definition.** A status code is a three-digit number, and the first digit gives the class. **Problem Details** ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457), which replaced RFC 7807) is a standard JSON format for errors.

| Class | Means | Who should act |
|---|---|---|
| 2xx | It worked | Nobody |
| 3xx | Look somewhere else, or use your copy | The client, automatically |
| 4xx | **The request** has a problem | The caller must change something, or wait |
| 5xx | **The server** has a problem | The team that runs the server |

## 6. How it works
### The codes you will really use
| Code | Name | Use it when | Shop example |
|---|---|---|---|
| 200 | OK | It worked, and here is the answer | Read an order |
| 201 | Created | Something new exists (add `Location`) | New order |
| 202 | Accepted | Work has started and will finish later | A large export |
| 204 | No Content | It worked, and there is nothing to say | Order deleted |
| 304 | Not Modified | Your saved copy is still right | Product picture |
| 400 | Bad Request | I cannot even read this | Broken JSON |
| 401 | Unauthorized | I do not know **who you are** | No token, or an expired one |
| 403 | Forbidden | I know you, and you **may not** | A customer opens the admin page |
| 404 | Not Found | It does not exist, or I will not tell you | Unknown order |
| 409 | Conflict | It clashes with the current state | Cancelling a shipped order |
| 412 | Precondition Failed | It changed since you last read it | Two people edit one product |
| 415 | Unsupported Media Type | I do not accept this format | XML instead of JSON |
| 422 | Unprocessable Content | I can read it, but a value is not acceptable | Quantity 0 |
| 429 | Too Many Requests | Slow down (add `Retry-After`) | A script that runs wild |
| 500 | Internal Server Error | We made a mistake | A bug |
| 502, 504 | Bad Gateway, Gateway Timeout | Something behind me failed, or was too slow | The payment provider |
| 503 | Service Unavailable | Not now, try later (add `Retry-After`) | Maintenance, overload |

**The name of 401 is misleading.** "Unauthorized" really means "not signed in". Think: **401 = who are you? 403 = not you.**

**400 or 422?** Both are used for bad values, and good APIs differ. Choose one rule, write it down and keep it. This roadmap uses 400 for "cannot read it" and 422 for "read it, but the values are wrong".

### Which one? Ask in this order
![Animated diagram: 6. How it works](../images/01-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    R[Request] --> A{Authenticated?}
    A -->|no| E1[401]
    A -->|yes| P{Permitted?}
    P -->|no| E2[403 or 404]
    P -->|yes| V{Valid?}
    V -->|no| E3[400 / 422]
    V -->|yes| S{Conflict?}
    S -->|yes| E4[409]
    S -->|no| OK[2xx]
```

</details>

Check who is calling **before** you check the data. Otherwise a stranger can learn from your error messages how your system works.

### A good error body
```json
{
  "type": "https://api.example.com/problems/already-shipped",
  "title": "Order already shipped",
  "status": 409,
  "detail": "A shipped order cannot be cancelled. Start a return instead.",
  "traceId": "00-b77c4a06cd1549411e4e5545405f1585-0858e7b8327ee436-00"
}
```

| Field | For whom | Rule |
|---|---|---|
| `type` | The program | A fixed address for this kind of problem. Code checks **this**, never the text |
| `title` | People | Short, and the same every time |
| `status` | Both | The same as the real status code |
| `detail` | People | What happened this time, and **what to do now** |
| `instance` | Support | Which request or item, if useful |
| `traceId` | Support | Your own addition: the link to the logs |

Send it with `Content-Type: application/problem+json`. You may add your own fields, such as `errors` with a list of wrong values.

## 7. Need and when to use it
**Always** for HTTP APIs, including internal ones. Your colleagues are clients too.

**404 instead of 403.** If a stranger opens `/orders/43` and gets 403, they learn that order 43 exists. When that is a secret, answer 404 for both cases.

**Do not invent codes,** and do not use rare ones to be clever. If a client does not know a code, it falls back to the class: an unknown 4xx is treated like 400.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Problem Details in code | ASP.NET Core `AddProblemDetails()` | Your framework | Your framework (Google's own APIs use their own error model) | Spring `ProblemDetail` |
| Change errors at the gateway | API Management `on-error` policy | API Gateway responses | Apigee fault rules | NGINX, Envoy |
| Follow an error through the system | Application Insights | X-Ray, CloudWatch | Cloud Trace | OpenTelemetry, Jaeger |

**Other styles have other rules.** GraphQL often returns 200 with an `errors` list, and gRPC has its own set of codes. Monitor them differently.

## 9. How to use it (hands-on, Azure first)
**Goal:** give the orders API from step 10 proper errors, and check each one.

**1. Replace `Program.cs`** with this version:
```csharp
using System.Collections.Concurrent;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();          // error bodies in the standard format
var app = builder.Build();
app.UseExceptionHandler(new ExceptionHandlerOptions
{
    // unreadable input is the caller's mistake (400), everything else is ours (500)
    StatusCodeSelector = error => error is BadHttpRequestException bad ? bad.StatusCode : 500
});
app.UseStatusCodePages();                      // an empty 404 or 405 gets a body too

var orders = new ConcurrentDictionary<string, Order>();

app.MapGet("/orders/{id}", (string id) =>
    orders.TryGetValue(id, out var order) ? Results.Ok(order) : OrderNotFound(id));

app.MapPost("/orders", (NewOrder input) =>
{
    if (input.Quantity < 1)
        return Results.ValidationProblem(
            new Dictionary<string, string[]> { ["quantity"] = ["Must be 1 or more."] },
            statusCode: 422);
    var order = new Order(Guid.NewGuid().ToString("N")[..8], input.Item, input.Quantity, "placed");
    orders[order.Id] = order;
    return Results.Created($"/orders/{order.Id}", order);
});

app.MapPost("/orders/{id}/shipment", (string id) =>
    orders.TryGetValue(id, out var order)
        ? Results.Ok(orders[id] = order with { Status = "shipped" })
        : OrderNotFound(id));

app.MapPost("/orders/{id}/cancellation", (string id) =>
{
    if (!orders.TryGetValue(id, out var order)) return OrderNotFound(id);
    if (order.Status == "shipped")
        return Results.Problem(
            title: "Order already shipped", statusCode: 409,
            detail: "A shipped order cannot be cancelled. Start a return instead.",
            type: "https://api.example.com/problems/already-shipped");
    return Results.Ok(orders[id] = order with { Status = "cancelled" });
});

// a bug, on purpose: the message holds details that nobody outside may see
app.MapGet("/bug", string () => throw new InvalidOperationException("Server=db1;User=admin"));

app.Run();

static IResult OrderNotFound(string id) => Results.Problem(
    title: "Order not found", statusCode: 404, detail: $"There is no order {id}.",
    type: "https://api.example.com/problems/order-not-found");

record NewOrder(string Item, int Quantity);
record Order(string Id, string Item, int Quantity, string Status);
```

**2. Test every error, not only the happy path.**

| Request | Status |
|---|---|
| `POST /orders` with `{"item":"book","quantity":2}` | 201 |
| `GET /orders/nothing` | 404 |
| `POST /orders` with `{"item":"book","quantity":0}` | 422 |
| `POST /orders` with `{bad` | 400 |
| `POST /orders` with `Content-Type: text/plain` | 415 |
| `PATCH /orders` | 405 (this method is not allowed here) |
| `POST /orders/{id}/shipment`, then `/cancellation` | 200, then 409 |
| `GET /bug` | 500 |

**3. Look closely at the last one.**
```json
{"type":"https://tools.ietf.org/html/rfc9110#section-15.6.1","title":"An error occurred while processing your request.","status":500,"traceId":"00-e9a1d9e702109d04ddded439864f1d01-e1fa6c86300b8a1c-00"}
```
The caller does not see `Server=db1`. The team finds the full error in the log, with the same trace id.

**A surprise we found while testing.** Without the `StatusCodeSelector`, broken JSON returned **400 in Production but 500 in Development**. In development, ASP.NET Core throws an exception for unreadable input, and the exception handler turns it into a 500. Test errors in the same environment setting that you run in production.

**4. In Azure.** Put API Management in front, and use the `on-error` policy so that the gateway's own errors, such as an expired token or too many calls, have the same shape.
- AWS: adjust Gateway Responses. GCP: Apigee fault rules.

## 10. Architecture patterns and a reference scenario
**Pattern: one error shape everywhere, with a trace id.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App -->|problem+json| APIM -->|passes through| Client
    App -->|trace id in extension| Logs[(App Insights)]
```

</details>

**Reference scenario.** A customer calls: "I cannot cancel my order." The app shows the text and a short code. Support searches for the trace id and finds, in one minute, that the order had been shipped at 14:02. No developer is needed.

### What should the client do?
![Animated diagram: What should the client do with an error?](../images/01-11-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    E[Error: read the status] --> A[400, 403, 404, 422] --> W[Stop: fix the request]
    E --> B[401] --> X[Sign in again, then once more]
    E --> C[409] --> Y[Read again, then decide]
    E --> D[429, 502, 503, 504] --> Z[Wait and retry, longer each time]
```

</details>

| Answer | Retry? | Why |
|---|---|---|
| 400, 403, 404, 422 | **No** | The same request will fail again |
| 401 | Once, after signing in again | The token may have expired |
| 409 | Read again, then decide | The situation has changed |
| 429 | Yes, after `Retry-After` | You were asked to wait |
| 500 | Carefully: a few times at most | It may be a bug that never goes away |
| 502, 503, 504, no answer | Yes, with growing waits | Often short problems |

**One more condition.** Retry only when the call is safe to repeat. After a 504 you **do not know** whether the order was saved. For a `POST`, use the idempotency key from [step 10](10-Resources-URLs-and-HTTP-Methods.md).

### Worked failure walkthrough: the retry storm
1. **What happened.** The payment provider was slow for two minutes. The API answered 500 to everything.
2. **It got worse.** Every phone tried again at once, three times. The traffic became four times higher, just when the system was weakest.
3. **Signal.** The number of requests goes **up** while the number of successful orders goes **down**.
4. **Stop it now.** Limit the calls at the gateway with 429 and `Retry-After`, so that the system can breathe.
5. **Fix it.** Answer 503 with `Retry-After: 30` when a dependency is down. In the app, wait longer after each attempt, add randomness, and give up after a few tries.
6. **Prevent it.** Add a circuit breaker, which stops calling a system that is failing ([Circuit breakers, resilience, DR](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md), step 38).

### A second failure: the error that said too much
A login page answered "This email does not exist" or "Wrong password". An attacker tried a million addresses and got a list of real customers. **Fix:** the same sentence and the same status for both: "Email or password is not correct."

## 11. Well-Architected view
| Pillar | What good errors give |
|---|---|
| Reliability | Clients retry only what can succeed |
| Security | No server names, SQL or stack traces outside |
| Cost optimization | Fewer support calls and fewer useless retries |
| Operational excellence | Alerts on 5xx mean something; the trace id leads to the log |
| Performance efficiency | Bad input is refused early and cheaply |

## 12. Security, governance and cost
- **Never return** stack traces, SQL, server names or library versions.
- **Do not reveal whether something exists** when that is private.
- **Limit failed sign-ins,** and answer 429.
- **Do not put personal data in `detail`.** Errors are copied into logs and support tickets.
- **Keep a list of all problem types** next to the API documentation.
- **Cost drivers:** log volume. Keep errors, and sample successes. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| 200 with `"success": false` | Monitoring is blind | A real status code |
| 500 for the caller's mistake | You are woken up for nothing | 4xx |
| 401 and 403 mixed up | The app asks people to sign in again and again | 401 = who are you, 403 = not you |
| Clients that read the `title` text | A better wording breaks them | Check `type` |
| A different error shape per team | Every client needs special code | One shape for the company |
| Retry everything | A small problem becomes an outage | The table in section 10 |

## 14. Solution Architect decision lens
**Trade-offs.** Helpful details against leaking information. One general rule against exact codes for every case.

**Ask:** What should the caller do next, and does the error say so? Which errors should wake someone up? Can support find the log entry in a minute? What do gateway errors look like?

**Checklist:**
- [ ] No 200 for failures.
- [ ] Problem Details everywhere, also at the gateway.
- [ ] A trace id in every error.
- [ ] `Retry-After` with 429 and 503.
- [ ] Nothing internal in the text.
- [ ] A test for every error.

## 15. Glossary
- **Status code:** the three-digit result of an HTTP request.
- **4xx:** the request has a problem. **5xx:** the server has a problem.
- **Authentication:** proving who you are. **Authorisation:** what you may do.
- **Problem Details:** the standard error format of RFC 9457.
- **Validation error:** the request can be read, but a value breaks a rule.
- **Trace id (correlation id):** a value that connects one request with all its log entries.
- **`Retry-After`:** a header that says how long to wait.
- **Retry storm:** many clients repeating calls at once and making a problem worse.
- **Stack trace:** the list of code lines where an error happened.
- **RFC (request for comments):** a published internet standard or proposal.

## 16. Self-check questions and an exercise
1. A signed-in customer opens the admin page. Which code?
2. The JSON is broken. Which code? The quantity is 0. Which code?
3. Which codes tell a client to wait and try again?
4. Why should code check `type` and not `title`?
5. After a 504 on `POST /orders`, is it safe to try again?

**Exercise.** Write the full error, status and body, for "This email is already registered". Then explain when this answer would be a security problem, and what you would do instead.

**Answers.** 1) 403. 2) 400 and 422. 3) 429 and 503, best with `Retry-After`; also 502 and 504 when the call is safe to repeat. 4) The text may change; the type is part of the contract. 5) Only with an idempotency key: the order may have been saved. Exercise: 409 with type `.../email-in-use`, a clear title, and a detail such as "Sign in, or reset your password." It is a problem when it must stay secret that someone is a customer, for example at a clinic. Then always answer "Check your inbox", and send an email that fits the case.

## 17. Further reading
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457).
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110), section 15 on status codes.
- [Handle errors in ASP.NET Core APIs](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api) (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** which errors to retry, a retry storm, errors that reveal too much, and a difference between Development and Production in ASP.NET Core. The code was run with .NET 10, and every status in section 9 was checked.
**Verify:** how your gateway shapes its own errors.

---
**Stage 1 checkpoint.** Explain what happens between typing a web address and seeing the page, and estimate requests per second for a small shop.

**Previous:** [Resources, URLs, HTTP methods](10-Resources-URLs-and-HTTP-Methods.md) · **Next:** [Azure landing zones and governance](../02%20Core%20Azure/01-Azure-Landing-Zones-and-Governance.md) · [Learning path](../LEARNING-PATH.md)
