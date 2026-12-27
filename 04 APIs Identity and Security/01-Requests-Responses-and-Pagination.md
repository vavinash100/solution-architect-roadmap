# 01 Requests, responses and pagination

**Step 45 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Design request and response bodies and field naming.
- Support filtering, sorting and field selection.
- Choose offset or cursor pagination.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md), [Status codes and errors](../01%20Start%20Here/11-Status-Codes-and-Errors.md); [Indexing](../03%20System%20Design/06-Indexing-and-Connection-Pooling.md).

## 4. Why
Unbounded lists and ad-hoc shapes hurt performance and make clients fragile. Offset pagination skips or repeats rows when data changes and gets slow on deep pages.

## 5. What it is
**Plain language.** Agree on how data is sent and how big lists are split into pages.
**Technical definition.** *Offset*: `?limit=20&offset=40`. *Cursor (keyset)*: `?limit=20&after=<opaque cursor>` based on an ordered unique key.

## 6. How it works
1. Use JSON with consistent casing (camelCase or snake_case; pick one); ISO 8601 UTC dates; strings for large ids and money amounts as integer minor units or decimal strings with currency.
2. Return the resource itself (no needless envelope) for single items; for lists, return `items` plus paging links/cursor.
3. Support `fields=`, `sort=-createdAt`, filters; allow-list sortable fields.
4. Always cap `limit` (default 20, maximum 100; set what suits you).
5. Cursor pagination: encode last sort key + id; query `WHERE (created_at, id) < (@c, @i) ORDER BY created_at DESC, id DESC LIMIT n`.

![Animated diagram: 6. How it works](../images/04-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    Client->>API: GET /orders?limit=2
    API-->>Client: items[2], next="c1"
    Client->>API: GET /orders?limit=2&after=c1
    API-->>Client: items[2], next=null
```

</details>

## 7. Need and when to use it
**Offset** for small, stable, UI-page-number lists. **Cursor** for large, fast-changing feeds. Always paginate collections.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Native cursor support | Cosmos DB continuation tokens; Azure AI Search `@odata.nextLink` | DynamoDB `LastEvaluatedKey` | Firestore cursors, Spanner keyset | Relay-style GraphQL connections |
| OData filtering | ASP.NET OData / Cosmos queries | AppSync | n/a | JSON:API, OData |

## 9. How to use it (hands-on, Azure first)
1. SQL keyset query (see above) with composite index `(created_at DESC, id DESC)`.
2. Opaque cursor: base64url JSON `{ "t": "...", "i": "..." }`, optionally signed (HMAC) to prevent tampering.
3. Return `Link: <...>; rel="next"` or `{ "items": [], "next": "..." }`.
4. Load-test deep pages comparing offset and cursor.
- AWS: DynamoDB tokens. GCP: Firestore `startAfter`.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C --> API --> SQL[(SQL: index created_at,id)]
    API -->|signed cursor| C
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Bounded responses. |
| Security | Validate sort/filter fields (injection). |
| Cost | Smaller payloads. |
| Operations | Metrics by page size. |
| Performance | Keyset avoids deep scans. |

## 12. Security, governance and cost
Do not trust sort field names; parameterise queries; do not leak total counts if sensitive. Limit expensive `count(*)`.

## 13. Common pitfalls and anti-patterns
- Unlimited lists.
- Offset on large changing tables.
- Non-unique sort key in cursor.
- Floats for money.
- Different shapes per endpoint.

## 14. Solution Architect decision lens
**Trade-offs:** random page access vs stability and speed. **Ask:** Data volume? Need page numbers? **Checklist:** [ ] limit cap [ ] stable sort [ ] index [ ] cursor signed.

## 15. Glossary
Pagination; offset; cursor/keyset; envelope; sparse fieldset; ISO 8601.

## 16. Self-check questions and an exercise
1. Why does offset break when rows are inserted?
2. Why include id in the cursor?
3. How do you stop cursor tampering?
**Exercise.** Paginate `/messages` newest first.
**Answers.** 1) Rows shift so items repeat or vanish. 2) To make the order unique. 3) Sign or encrypt it, and validate. Exercise: order by `(sent_at DESC, id DESC)`.

## 17. Further reading
- Microsoft REST API Guidelines (verify).
- Use The Index, Luke: pagination (use-the-index-luke.com/no-offset).

## 18. Gaps identified and filled
**Also covered:** Keyset SQL, signed cursor, money handling.

---
**Previous:** [Ticketing capstone](../03%20System%20Design/21-Ticketing-Capstone.md) · **Next:** [Hashing, encryption, key management](02-Hashing-Encryption-and-Key-Management.md) · [Learning path](../LEARNING-PATH.md)
