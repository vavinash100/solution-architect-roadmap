# 01 Resources, URLs and HTTP methods

**Step 10 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Model an API around resources (nouns), not actions.
- Use HTTP methods with correct semantics (safe, idempotent).
- Design consistent, predictable URLs.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[System Design 04 Networking](../05%20System%20Design%20Concepts/04-Networking-and-the-Request-Path.md).

## 4. Why
Inconsistent URLs and misused methods make APIs hard to learn, cache and secure. Clients, proxies and gateways rely on method semantics; breaking them breaks retries and caching.

## 5. What it is
**Plain language.** A resource is a thing your API exposes (an order). The URL names it; the method says what to do with it.
**Analogy.** Library: the shelf location is the URL; "borrow/return/look" is the method.
**Technical definition.** REST-style HTTP APIs expose resources identified by URIs. Methods: GET (read, safe, idempotent), POST (create/process, not idempotent), PUT (replace, idempotent), PATCH (partial update; idempotency depends), DELETE (idempotent).

## 6. How it works
1. Use plural nouns: `/orders`, `/orders/42`, `/orders/42/items`.
2. Keep nesting shallow (max about two levels); use query parameters for filters: `/orders?status=paid`.
3. Never put verbs in paths for CRUD (`/getOrder`). For true actions, model a sub-resource or use a documented action: `POST /orders/42/cancellations`.
4. Lowercase, hyphen-separated, no file extensions, no trailing-slash ambiguity.
5. Use GET for reads (cacheable), never to change state.
6. Return `201 Created` + `Location` on POST creation.

![Animated diagram: 6. How it works](../images/06-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] -->|GET /orders/42| R[(Order 42)]
    C -->|PUT /orders/42| R
    C -->|DELETE /orders/42| R
    C -->|POST /orders| N[New order]
```

</details>

## 7. Need and when to use it
Always for HTTP APIs. **Exceptions:** RPC-style needs (see [07](07-REST-vs-GraphQL-vs-gRPC.md)); action endpoints where a noun does not fit, documented clearly.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Design-first / spec | OpenAPI + API Management, API Center, TypeSpec | OpenAPI + API Gateway | OpenAPI + Apigee | Stoplight, Swagger Editor |
| Linting | Spectral in pipelines | same | same | Spectral, Redocly |
| Mock/test | APIM mocking, Dev Proxy | API Gateway mock | Apigee | Postman, Prism |

## 9. How to use it (hands-on, Azure first)
1. Write OpenAPI 3.1:
```yaml
openapi: 3.1.0
info: { title: Orders API, version: "1.0.0" }
paths:
  /orders/{orderId}:
    get: { summary: Get an order, parameters: [{ name: orderId, in: path, required: true, schema: { type: string } }],
           responses: { "200": { description: OK }, "404": { description: Not found } } }
```
2. Lint: `npx @stoplight/spectral-cli lint openapi.yaml`.
3. Import into APIM and test in the portal.
4. Register in Azure API Center for discovery (verify current features).
- AWS: import into API Gateway. GCP: deploy spec to Apigee/API Gateway.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Spec[OpenAPI in repo] --> CI[CI: lint + contract tests]
    CI --> APIM[APIM]
    Spec --> Docs[Developer portal]
    Spec --> SDK[Generated client SDKs]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Correct idempotency enables safe retries. |
| Security | Predictable surface eases authorisation reviews. |
| Cost | Cacheable GETs cut load. |
| Operations | Consistent naming simplifies metrics by route. |
| Performance | Cache and conditional requests. |

## 12. Security, governance and cost
Do not expose database ids that leak sequence; use opaque ids or authorise every access. Publish API guidelines and review via lint rules.

## 13. Common pitfalls and anti-patterns
- Verbs in URLs; deep nesting.
- GET with side effects.
- POST for everything.
- Mixed naming styles.
- Exposing internal table names.

## 14. Solution Architect decision lens
**Trade-offs:** purity vs pragmatism for actions. **Ask:** Who are consumers? Cache requirements? Governance process? **Checklist:** [ ] resource model [ ] naming guide [ ] method semantics [ ] OpenAPI in CI.

## 15. Glossary
Resource; URI; idempotent; safe method; OpenAPI; HATEOAS; collection.

## 16. Self-check questions and an exercise
1. Which methods are idempotent?
2. Fix `POST /createUser`.
3. When return 201?
**Exercise.** Model "cancel an order".
**Answers.** 1) GET, PUT, DELETE (and HEAD/OPTIONS). 2) `POST /users`. 3) After creating a resource, with Location. Exercise: `POST /orders/42/cancellation` returning 201/202, or `PATCH` state with validation.

## 17. Further reading
- RFC 9110 HTTP Semantics (rfc-editor.org/rfc/rfc9110).
- Microsoft REST API Guidelines (github.com/microsoft/api-guidelines, verify).
- Microsoft Learn: Web API design best practices (verify).

## 18. Gaps identified and filled
**Also covered:** OpenAPI workflow, governance, id exposure.

---
**Previous:** [Networking and the request path](../05%20System%20Design%20Concepts/04-Networking-and-the-Request-Path.md) · **Next:** [Status codes and errors](02-Status-Codes-and-Errors.md) · [Learning path](../LEARNING-PATH.md)
