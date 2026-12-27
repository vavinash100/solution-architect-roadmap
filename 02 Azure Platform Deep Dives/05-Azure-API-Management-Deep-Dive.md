# 05 Azure API Management deep dive: the front door for your APIs

**Step 86 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 4 h


> Information reflects December 2026. Tier and multi-region facts were checked on Microsoft Learn in December 2026. No prices or limits are stated: check current pricing and the limits page.

## 1. Title and learning goals
- Explain what Azure API Management (APIM) does that a load balancer does not.
- Choose a tier from requirements.
- Write a policy that validates a token, limits traffic and protects a backend.
- Use APIM as an AI gateway in front of language models.
- Handle a slow or failing backend.

## 2. Level path
- **Novice:** sections 4 to 6 and 15. **Practitioner:** 7 to 9, 13 and 16. **Architect:** 10 to 14.

## 3. Prerequisites
HTTP basics, [API gateway pattern](../08%20Microservices/02-API-Gateway.md), and [tokens, scopes and audience](../07%20Auth%20And%20Security/08-Token-Issuance-Scopes-Audience-and-API-Access-Control.md).

## 4. Why
When ten teams publish APIs, each one ends up writing its own authentication checks, rate limits, logging and versioning, and each does it differently. A gateway moves those cross-cutting jobs to one place. Consumers get one address and one catalogue, and you can change or move a backend without changing the callers.

## 5. What it is
**Plain language.** A reception desk for your APIs: it checks who you are, decides whether you may come in, counts your visits and sends you to the right office.

**Technical definition.** A managed service with three parts:

| Part | What it does |
|---|---|
| Gateway (data plane) | Receives each call, runs policies, forwards it to the backend |
| Management plane | Where you define APIs, products, policies and users (portal, Bicep, REST) |
| Developer portal | A website where consumers find APIs, read documentation and get keys |

Key words: an **API** is a set of operations; a **product** bundles APIs with rules; a **subscription** is a consumer's key; a **policy** is an XML rule run on the request or response; a **backend** is the service behind the gateway.

## 6. How it works
![One request through API Management](../images/02-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    c["Client app"]
    g["Gateway: inbound policy"]
    b["Backend API"]
    id["Entra ID"]
    m["Azure Monitor"]
    c -->|"1 request"| g
    g -->|"2 keys"| id
    g -.->|"3 401"| c
    g -->|"4 call"| b
    b -.->|"5 200"| g
    g -.->|"6 logs"| m
```

</details>

A policy has four sections: `inbound` (before forwarding), `backend` (how to forward), `outbound` (before replying) and `on-error`. Scopes nest, and `<base />` says where the parent scope's policies run.

![What consumers subscribe to](../images/02-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    a1["Orders API: v1 and v2"]
    a2["Stock API"]
    p["Product: quota, approval"]
    s1["Partner A: subscription"]
    s2["Partner B: subscription"]
    a1 -->|"1"| p
    a2 -->|"2"| p
    s1 -->|"3"| p
    s2 -->|"4"| p
```

</details>

### The AI gateway
In front of language models, counting calls is not enough, because one request can use far more tokens than another. APIM has policies for this: [`llm-token-limit`](https://learn.microsoft.com/en-us/azure/api-management/llm-token-limit-policy) returns 429 when a rate is exceeded and 403 when a quota is used up, [`llm-emit-token-metric`](https://learn.microsoft.com/en-us/azure/api-management/llm-emit-token-metric-policy) records token use in Application Insights, and semantic caching can reuse answers to similar prompts using an external cache.

![The AI gateway: limit tokens, not only calls](../images/02-05-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    a["Apps and agents"]
    g["Gateway: token limit"]
    m1["Model, region 1"]
    m2["Model, region 2"]
    o["Token metrics"]
    a -->|"1 prompt"| g
    g -.->|"2 429"| a
    g -->|"3"| m1
    m1 -.->|"4 busy"| g
    g -->|"5 retry"| m2
    g -.->|"6"| o
```

</details>

## 7. Need and when to use it
| Use APIM when | Do not use it when |
|---|---|
| Several APIs or teams need the same security and limits | One service with one internal caller |
| External partners need keys, documentation and quotas | You only need to spread traffic: use a load balancer |
| You want to version and retire APIs without breaking callers | You only need global web routing and a firewall: use Front Door |
| Several teams share model deployments and you need token limits | The extra hop is unacceptable and you can prove it |

### Choosing a tier
| Tier | Fits | Note |
|---|---|---|
| Consumption | Small or spiky workloads | Serverless; fewer features |
| Developer | Learning and testing | No SLA: never for production |
| Basic v2 | Development and test with an SLA | |
| Standard v2 | Most production APIs with private backends | No multi-region |
| Premium v2 | Enterprise network isolation and scale | [No multi-region at present](https://learn.microsoft.com/en-us/azure/reliability/reliability-api-management) |
| Premium (classic) | Multi-region gateways, self-hosted gateway | Choose it when one instance must serve several regions |

Classic Basic and Standard also exist. The [v2 tiers](https://learn.microsoft.com/en-us/azure/api-management/v2-service-tiers-overview) differ in features, so check the [feature comparison](https://learn.microsoft.com/en-us/azure/api-management/api-management-features) before you commit.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Full API management | API Management | API Gateway (plus usage plans) | Apigee, API Gateway | Kong, Tyk, Gravitee, WSO2 |
| Gateway near your own services | Self-hosted gateway | (verify) | Apigee hybrid | Envoy, Kong, YARP |
| Kubernetes traffic | Application Gateway for Containers | AWS Load Balancer Controller | GKE Gateway | Envoy Gateway |
| AI model gateway | APIM AI gateway policies | Bedrock (verify gateway options) | Apigee (verify) | LiteLLM, Portkey |

**Which is better when.** Stay with APIM on an Azure estate that uses Entra ID. Choose Apigee for a large API-as-a-product programme on GCP. Choose Kong or Envoy when the gateway must be identical across clouds and you have a team to run it.

## 9. How to use it (hands-on, Azure first)
1. Create an instance (use the Developer tier for a lab). Placeholders only.
```bash
az apim create --name <apim-name> --resource-group <rg> \
  --publisher-name "<your-name>" --publisher-email <you@example.com> --sku-name Developer
```
2. Import your API from its OpenAPI file.
```bash
az apim api import --resource-group <rg> --service-name <apim-name> \
  --api-id orders --path orders --specification-format OpenApi \
  --specification-path ./orders.openapi.json
```
3. Add this API-level policy.
```xml
<policies>
  <inbound>
    <base />
    <validate-azure-ad-token tenant-id="<tenant-id>">
      <audiences><audience>api://<orders-api-client-id></audience></audiences>
      <required-claims>
        <claim name="scp" separator=" " match="any"><value>Orders.Read</value></claim>
      </required-claims>
    </validate-azure-ad-token>
    <rate-limit-by-key calls="100" renewal-period="60"
      counter-key="@(context.Subscription?.Id ?? context.Request.IpAddress)" />
    <set-backend-service backend-id="orders-backend" />
  </inbound>
  <backend>
    <forward-request timeout="10" />
  </backend>
  <outbound>
    <base />
    <set-header name="X-Powered-By" exists-action="delete" />
  </outbound>
  <on-error><base /></on-error>
</policies>
```
The numbers are examples, not recommendations. Rate limiting by key is not available in every tier: check the [policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies).

4. Test with and without a token. Expect 401 without one and 200 with one.
5. **Stop bypass.** Make the backend reachable only from the gateway (private endpoint or access restriction) and have it validate the token too.

**AWS equivalent:** API Gateway with a JWT or Lambda authorizer and usage plans. **GCP:** Apigee policies `VerifyJWT` and `SpikeArrest`.

## 10. Architecture patterns and a reference scenario
**Patterns:** gateway offloading; a facade over a legacy system; versioning by path, header or query; backend pools with a circuit breaker.

**Reference scenario.** A retailer exposes orders and stock to partners. Front Door with a web application firewall sits at the edge, APIM Standard v2 applies token checks and per-partner quotas, and App Service and Container Apps backends accept traffic only from the gateway. Bicep and the OpenAPI files live in Git and are deployed by the pipeline.

### Failure walkthrough: the orders backend slows down
![Failure: the backend is slow](../images/02-05-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    c["Callers"]
    g["Gateway"]
    b["Orders API"]
    f["Fallback or cache"]
    c -->|"1"| g
    g -.->|"2 timeouts"| b
    g -->|"3 trip"| b
    g -->|"4"| f
    g -.->|"5 503 retry later"| c
    g -->|"6 probe"| b
```

</details>

| Step | What happens | What to do |
|---|---|---|
| Detect | Gateway latency and 5xx rise; backend duration is the cause | Alert on backend duration, not only on errors |
| Contain | Short forward timeout stops calls piling up | Set the timeout to what the caller can bear |
| Protect | A backend circuit breaker rule stops sending calls | Return 503 with `Retry-After` |
| Recover | After the trip duration, traffic is tried again | Confirm with a synthetic check before closing the incident |
| Prevent | Load test and agree a capacity budget | Cache safe reads; queue slow writes |

## 11. Well-Architected view
| Pillar | Decision |
|---|---|
| Reliability | Zone redundancy; a second region only with a tier that supports it, or two instances behind Front Door |
| Security | Token validation, private backends, secrets in Key Vault through named values |
| Cost Optimization | Start with the smallest tier that meets network and SLA needs; review unused units |
| Operational Excellence | APIs and policies as code; one instance per environment |
| Performance Efficiency | Cache safe responses; watch gateway capacity metrics |

## 12. Security, governance and cost
- Treat a subscription key as identification, not as proof of a user. Use tokens for authorisation.
- Give the gateway a managed identity to call backends and read Key Vault. Never put secrets in policy text.
- Do not log request bodies that hold personal data.
- Name an owner for every API and publish a deprecation period.
- Cost grows with tier, units and regions: check current pricing.

## 13. Common pitfalls and anti-patterns
- **Business logic in policies.** It is hard to test. Keep policies to cross-cutting jobs.
- **Backend still open to the internet.** Callers go around the gateway.
- **One instance shared by test and production.** A bad policy breaks both.
- **Forgetting `<base />`.** Parent security policies silently stop running.
- **Caching authenticated responses without varying by caller.** One user sees another's data.
- **Editing in the portal only.** The next deployment overwrites it, or nobody knows what changed.

## 14. Solution Architect decision lens
**Trade-off:** central control against an extra hop, extra cost and a shared point of failure.

**Ask:** Who are the consumers? Must it be private? Must it run in several regions or on premises? Who owns the policies?

**Checklist:** [ ] tier matches network and region needs [ ] token validation [ ] backend locked down [ ] limits per consumer [ ] versioning rule [ ] policies in Git [ ] alerts on capacity and backend duration.

## 15. Glossary
- **Policy:** rule applied to a request or response.
- **Product:** bundle of APIs with terms and quota.
- **Subscription key:** identifies a consumer of a product.
- **Self-hosted gateway:** the gateway run as a container where your services are.
- **AI gateway:** gateway features for model traffic, such as token limits.
- **TPM:** tokens per minute.

## 16. Self-check questions and an exercise
1. Why is a subscription key not enough for authorisation?
2. What do 429 and 403 mean from `llm-token-limit`?
3. Which tier do you consider for one instance serving two regions?
4. What stops callers bypassing the gateway?

**Exercise.** Partners must call an orders API, at most a set number of calls per minute each, with no public access to the backend. Sketch the design.

**Answers.** 1) It shows which consumer, not which user or what they may do. 2) 429: rate exceeded; 403: quota used up. 3) Classic Premium. 4) Network restriction on the backend plus token validation there. Exercise: Front Door with WAF, APIM in a tier with virtual network support, a product per partner class, `validate-azure-ad-token`, limits keyed by subscription, private connectivity to the backend.

## 17. Further reading
- [API Management key concepts](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts)
- [AI gateway capabilities](https://learn.microsoft.com/en-us/azure/api-management/genai-gateway-capabilities)
- [Well-Architected guide for API Management](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-api-management)

## 18. Gaps identified and filled
**Also covered:** APIM was mentioned across the roadmap but had no document of its own. The CLI commands and policy are teaching sketches that have not been run: check them against current documentation.

---
**Previous:** [Idempotency and de-duplication](../08%20Microservices/08-Idempotency-and-Deduplication-in-Microservices.md) · **Next:** [Traffic management, gateways and networking primer](../01%20Cloud%20Architecture%20Foundations/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) · [Learning path](../LEARNING-PATH.md)
