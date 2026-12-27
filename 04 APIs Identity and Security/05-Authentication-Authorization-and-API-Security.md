# 05 Authentication, authorisation and API security

**Step 49 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first. Deepens with [Auth And Security](../TOPICS.md#auth-and-security).

## 1. Title and learning goals
- Authenticate callers and authorise per object.
- Recognise BOLA, mass assignment and SSRF and prevent them.
- Apply limits, validation and safe defaults.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Errors](../01%20Start%20Here/11-Status-Codes-and-Errors.md); [Security](../03%20System%20Design/16-Security-and-Trust-Boundaries.md).

## 4. Why
APIs expose business logic directly; the common failures are missing object-level checks, over-trusting input and unbounded use. OWASP's API Security Top 10 lists these as leading causes.

## 5. What it is
**Plain language.** Prove who the caller is, check that they may touch this specific thing, and refuse unsafe input.
**Technical definition.** *BOLA* (broken object-level authorisation): the caller accesses another user's object by changing an id. *Mass assignment*: binding client JSON directly to internal fields (`isAdmin`). *SSRF*: the server fetches an attacker-chosen URL, reaching internal resources.

**Analogy.** A hotel. Reception checks who you are (authentication). Your card opens your floor (authorisation by role). But the important lock is on the **room door**: your card must open room 214 and not room 215. In APIs, the room door is the lock that is most often missing.

## 6. How it works
1. Authenticate with OAuth 2.0/OIDC bearer tokens (short-lived); 401 on missing/invalid.
2. Authorise every request at object level: `order.ownerId == token.sub` (or policy); 403/404 otherwise.
3. Use explicit DTOs with allow-listed fields; ignore or reject unknown fields.
4. Validate input (type, length, range, format); reject early; parameterise queries.
5. SSRF: allow-list destinations, block private ranges and metadata endpoints, disable redirects, resolve then validate IPs.
6. Rate limit by identity and cost class; return 429.
7. Return minimal data (field-level authorisation); never expose secrets.

![Animated diagram: 6. How it works](../images/04-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    R[Request + token] --> AN{Token valid?}
    AN -->|no| X1[401]
    AN -->|yes| OB{Owns object / policy allows?}
    OB -->|no| X2[403/404]
    OB -->|yes| IN{Input valid, fields allow-listed?}
    IN -->|no| X3[400/422]
    IN -->|yes| H[Handle]
```

</details>

### Walk through it: three attacks on one small API
The shop has `GET /orders/{id}` and `PUT /profile`. Asha is signed in correctly.

**Attack 1: change the number (BOLA).** Asha opens `/orders/42`, her own order. She types 43. If the code only asks "is she signed in?", she now reads Ravi's address.
*Defence:* search for the order **and** the owner in one step, so that nobody can forget the check:
```csharp
var order = await db.Orders.SingleOrDefaultAsync(o => o.Id == id && o.OwnerId == userId);
return order is null ? Results.NotFound() : Results.Ok(order);
```

**Attack 2: send one field too many (mass assignment).** The form sends `{"name":"Asha"}`. She sends `{"name":"Asha","isAdmin":true}`. If the code copies all fields into the database object, she is an administrator.
*Defence:* a separate input type that has no `isAdmin`.

**Attack 3: let the server do the walking (SSRF).** The profile picture can be loaded from an address. She enters `http://169.254.169.254/...`, an internal address where a cloud server can ask for its own access tokens.
*Defence:* allow only known sites, block internal address ranges, and do not follow redirects.

In all three cases she was signed in, and every request was well formed. **A firewall sees nothing wrong.** Only the code knows who owns order 43.

## 7. Need and when to use it
Every endpoint. Higher rigor for money, personal data and admin actions.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Token validation at edge | APIM `validate-jwt` | API Gateway JWT authoriser / Cognito | API Gateway/Apigee | Envoy, Kong |
| Identity provider | Entra ID, Entra External ID (verify naming) | Cognito | Identity Platform | Auth0, Keycloak |
| Fine-grained authz | App code + policy engines (OPA), Azure RBAC for control plane | Verified Permissions (Cedar) | IAM Conditions | OPA, OpenFGA |
| Egress control (SSRF) | Azure Firewall FQDN rules, NSG | Network Firewall | Cloud NGFW | proxy allow-lists |

## 9. How to use it (hands-on, Azure first)
1. Register the API in Entra ID, define scopes (`orders.read`).
2. APIM `validate-jwt` (see step 80).
3. Object-level check in code:
```csharp
var order = await db.Orders.FindAsync(id);
if (order is null || order.OwnerId != User.FindFirst("oid")?.Value) return Results.NotFound();
```
4. DTO allow-list: `record CreateOrderRequest(string SeatId)`; never bind entities.
5. Test with authorisation matrix: user A requests user B's ids; expect 404/403.
6. For URL-fetch features, route through an egress proxy with allow-list.
- AWS: Cognito + Verified Permissions. GCP: Identity Platform.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U --> FD[Front Door WAF] --> APIM[APIM: JWT, limits, schema]
    APIM --> API[API: object-level authz + DTOs]
    API --> Proxy[Egress proxy allow-list] --> Ext[Allowed external hosts]
    API --> SQL[(SQL)]
```

</details>

### Worked failure walkthrough: 40,000 invoices in one night
1. **What happened.** Invoices had the numbers 1, 2, 3. A signed-in customer wrote a small script and downloaded all of them.
2. **Signal.** None at first: every answer was 200. A week later someone offered the data for sale.
3. **Contain.** Turn off the endpoint. A customer can wait a day for an invoice.
4. **Find.** Search the logs for one user who read invoices of many different owners. This needs logs that hold the user **and** the item, so check today that yours do.
5. **Fix.** The ownership check from above, on every endpoint that takes an id. Look for others with the same mistake: there is rarely only one.
6. **Report.** This is a data breach. Tell the legal contact at once, because the deadlines are short.
7. **Prevent.** For each endpoint, an automatic test in which user A asks for user B's item and must get 404. Add an alert when one user reads hundreds of different items.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Rate limits protect capacity. |
| Security | Core. |
| Cost | Avoids abuse cost. |
| Operations | Security tests in CI; audit logs. |
| Performance | Edge validation saves origin work. |

## 12. Security, governance and cost
Short token lifetimes; rotate keys; audit access to sensitive objects; keep an API inventory (shadow APIs). Check current pricing for WAF/APIM tiers.

## 13. Common pitfalls and anti-patterns
- Authentication without object checks (BOLA).
- Binding JSON to entities.
- Predictable ids as only protection.
- Verbose errors.
- Unauthenticated internal endpoints "because internal".
- API keys as sole authentication.

## 14. Solution Architect decision lens
**Trade-offs:** security friction vs developer experience. **Ask:** Data sensitivity? Third-party consumers? Tenancy model? **Checklist:** [ ] scopes [ ] object-level tests [ ] DTOs [ ] SSRF controls [ ] limits [ ] inventory.

## 15. Glossary
- **BOLA/IDOR:** a caller changes an id in the address and sees someone else's data.
- **Mass assignment:** the API accepts fields that the caller must not set, such as `isAdmin`.
- **SSRF:** tricking a server into calling an address that the attacker chooses.
- **OAuth scope:** the named right that a token carries, such as `orders.read`.
- **JWT:** JSON Web Token: a signed text with facts about the caller.
- **Least privilege:** giving only the rights that are needed.
- **Allow-list:** only what is on the list is permitted.

## 16. Self-check questions and an exercise
1. What is BOLA?
2. Why use DTOs?
3. How do you stop SSRF?
**Exercise.** Review `GET /invoices/{id}` for flaws.
**Answers.** 1) Accessing others' objects via ids. 2) To control which fields a client may set. 3) Allow-list destinations, block private ranges, egress proxy. Exercise: check ownership/tenant, return minimal fields, rate limit, audit.

## 17. Further reading
- OWASP API Security Top 10 ([owasp.org/API-Security](https://owasp.org/API-Security)).
- Microsoft Learn: Protect APIs with Entra ID in API Management (verify).
- [OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/) (OWASP, verify).

## 18. Gaps identified and filled
**Also covered:** Policy engines, egress control, test matrix.

**See also:** [ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](../05%20Building%20Applications/02-ASP-NET-Core-Application-Architecture.md) for protecting an ASP.NET Core API with Entra ID.

---
**Previous:** [OAuth 2.0, OIDC, access control](04-OAuth2-OIDC-and-Access-Control.md) · **Next:** [Reliability, caching, async, bulk](06-Reliability-Caching-Async-and-Bulk.md) · [Learning path](../LEARNING-PATH.md)
