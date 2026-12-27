# 15 Microservices on Azure App Service: Application Gateway, Front Door, API Management and service-to-service authentication

**Step 89 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** App Service built-in authentication ("Easy Auth") can restrict callers by client application, by identity and by tenant. The `roles` claim is emitted for service principals, the `groups` claim is not, so app roles are the supported way to authorise managed identities, and assigning an app role to a managed identity is done through Microsoft Graph, PowerShell or CLI rather than the portal. API Management has `validate-jwt`, `validate-azure-ad-token` and `authentication-managed-identity` policies. Standard v2 and Premium v2 tiers add outbound VNet integration, Premium v2 adds VNet injection, and several tiers support inbound private endpoints. **Front Door Premium can reach App Service and API Management origins privately through Private Link, and Front Door adds an `X-Azure-FDID` header that an origin should check. Private endpoint support for the API Management Standard v2 tier as a Front Door origin was in limited preview in one page checked, so verify the current status.** **Application Gateway JWT validation exists but was labelled Preview with no SLA in the page copy checked (Nov 2026), so this design does not depend on it.** Code, CLI and policy snippets use placeholders only and are marked "verify" where exact syntax matters. No prices or limits are quoted: check current pricing.

## 1. Title and learning goals
- Design the front door for 6 to 7 microservices on 2 to 3 App Service plans, and decide when Application Gateway, **Front Door**, API Management or a combination is needed.
- Explain the roles of an **app registration** (the API's identity and audience), a **managed identity** (a credential-less caller) and an **app role** (the permission) and how they fit together.
- Set up service-to-service authentication with managed identities and app roles, with no client secrets, and enforce it both in App Service and in code.
- Lock the network so that apps accept traffic only from the gateway or from their private callers.
- Choose between forwarding the user's token, using the gateway's own identity, and on-behalf-of, for each hop.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[API Gateway](06-API-Gateway.md), [SSO, OAuth2, OIDC, JWT and API keys](../04%20APIs%20Identity%20and%20Security/10-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md), [Tokens](../04%20APIs%20Identity%20and%20Security/11-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) and [Traffic management](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md). You should know what a JWT, an access token and a VNet are.

## 4. Why
You have 6 to 7 small services that must call each other and share data. Three questions follow, and getting them wrong is how most internal breaches and outages start:

1. **Who may reach the services from the internet?** (edge security)
2. **How does service A prove to service B that it really is service A?** (service identity)
3. **What is service A allowed to do in service B?** (authorisation)

**The old answers do not scale:** shared API keys in app settings, one shared database login, or "it is inside our network so we trust it". Keys leak and never rotate, a shared database login turns every service into every other service, and network position says nothing about *who* is calling.

**Analogy for a novice: an office building.**

| Building | Azure |
|---|---|
| Street entrance with security scanners | **Application Gateway with WAF** (blocks malicious traffic) |
| Reception desk that checks visitor badges, logs visits and directs people to floors | **API Management** (checks tokens, applies limits, routes to the right service) |
| Staff badge issued by HR, no one writes the PIN on a sticky note | **Managed identity** (Azure issues and rotates the credential, you never see it) |
| The list of rooms each badge may open | **App roles** (for example "Orders service may reserve inventory") |
| Door lock on each room that reads the badge itself | **The service validating the token** (defence in depth, even if reception is bypassed) |
| Corridors that only staff can enter | **Private network: VNet integration and private endpoints** |

The rest of this document builds exactly this, one layer at a time.

## 5. What it is
**The six words that cause the most confusion.** Learn this table before anything else.

| Term | What it is | In our example |
|---|---|---|
| **App registration** | The *definition* of an application in Microsoft Entra ID. For an API it carries the **Application ID URI** (the audience), the **app roles** and the **scopes** it exposes | One per service, for example `orders-api` exposing `api://<orders-app-id>` |
| **Enterprise application (service principal)** | The *instance* of that app in your tenant. Role assignments and "assignment required" live here | Created automatically with the registration or with `az ad sp create` |
| **Managed identity (MI)** | A service principal that Azure creates and rotates for an Azure resource. **No secret exists for you to leak.** It can only be *used* by the resource it belongs to. System-assigned lives and dies with the app, user-assigned is a separate resource that several apps can share | The web app `orders-api` has a system-assigned MI used when it *calls* `inventory-api` |
| **Audience (`aud`)** | Who the token is *for*. The receiving service must check it is itself | `inventory-api` rejects a token made for `payments-api` |
| **App role** | A named permission defined by an API and **assigned** to calling applications (or users). It appears in the token's `roles` claim | `Inventory.Reserve` assigned to the `orders-api` MI |
| **Scope (`scp`)** | A permission a **user** delegates to a client app. It appears in the `scp` claim of user tokens | `orders.read` on the public Shop API |

**The key idea, in one sentence:** *the app registration is the lock on the receiving service, and the managed identity is the key held by the calling service.* You register every service (so it has an audience and roles) and give every service an MI (so it has a secret-free caller identity).

**Application Gateway versus API Management versus both.**

| | **Application Gateway (WAF_v2)** | **API Management** |
|---|---|---|
| Layer and job | Regional layer 7 load balancer with a web application firewall | API front door and policy engine |
| Strong at | TLS termination, WAF rules (OWASP), path and host routing, private backend access | Token validation, rate limits and quotas, per-API versions, request and response transformation, backend routing, developer portal, analytics |
| Does not do | Understand your API contract, per-consumer quotas, rich token policy. (A JWT validation feature exists but was in preview when checked: verify) | Replace a WAF. Some APIM tiers can be reached publicly by default and benefit from a WAF in front |
| Typical cost behaviour | Capacity-unit based. Check current pricing | Per-tier and per-unit. Check current pricing |

**Can Azure Front Door be used for this use case? Yes.** Front Door is a **global** layer 7 entry point with a WAF, TLS, caching and routing. With the **Premium** tier it can connect to **App Service** and **API Management** origins over **Private Link**, so the apps need no public endpoint at all. Treat Front Door and Application Gateway as two alternatives for the **edge** slot. (Microsoft's load-balancing guidance is that Front Door is global layer 7 and Application Gateway is regional layer 7, see [Traffic management, gateways and networking primer](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).)

| | **Front Door (Premium)** | **Application Gateway (WAF_v2)** |
|---|---|---|
| Scope | **Global**, runs at Microsoft edge locations | **Regional**, runs inside your VNet in one region |
| Best when | Users in several regions, multi-region failover, caching or acceleration, no VNet needed for the edge | Single region, you want the entry point **inside your VNet** with a private frontend, or you need traffic inspected in the VNet |
| Reaches private origins by | **Private Link** to App Service or APIM (Premium tier) | Normal VNet routing to private backends |
| Origin lock-down | Private Link, or check the `X-Azure-FDID` header plus the `AzureFrontDoor.Backend` service tag | NSG or access restriction to the gateway subnet |
| WAF | Managed rules and bot protection in Premium (verify tier differences) | WAF policy on WAF_v2 |
| Combine | Front Door **in front of** Application Gateway or APIM is a known pattern when you need both a global edge and an in-VNet gateway | Application Gateway in front of APIM is a documented pattern |

**Recommended defaults for 6 to 7 services with external callers.**

| Your situation | Edge | API layer |
|---|---|---|
| One region, strong VNet integration needs | **Application Gateway WAF_v2** | **APIM** (private) |
| Several regions or global users, or you want the apps with no public endpoint and no VNet edge to manage | **Front Door Premium** with Private Link | **APIM** (private endpoint) or direct to the apps |
| Global **and** in-VNet inspection needed | Front Door, then Application Gateway | APIM |
| Small system, same team, no per-consumer limits | Front Door or Application Gateway alone | Token validation inside each service |

**Do not stack more edge layers than you need.** Each layer adds cost, latency and a place to debug. A typical good answer is *one* edge (Front Door **or** Application Gateway) plus APIM.

**Where Traffic Manager and Azure Load Balancer fit.** They sit at different layers, and for **App Service** you usually need neither inside one region.

| Service | Layer and job | Fits this design? |
|---|---|---|
| **Azure Load Balancer** | **Layer 4** (TCP and UDP), regional, spreads connections across VMs or instances | **Not in front of App Service.** The App Service platform already spreads requests across your plan's instances. Use a Load Balancer only where you run VMs, AKS node pools or an internal API Management in a VNet, and mostly as something the platform uses for you. If you add VMs or AKS services later, an *internal* Load Balancer is how other services reach them privately |
| **Traffic Manager** | **DNS-based**, global. It answers DNS queries with the healthiest or nearest endpoint. It **does not carry traffic**, has no WAF and reacts at DNS speed | **Optional.** Use it above **several regional entry points** (for example one Application Gateway or APIM per region) when you cannot use Front Door, or when endpoints are not HTTP. Microsoft's guidance is that it fails over more slowly than Front Door, so for HTTP workloads **Front Door normally replaces it** |
| **Front Door** | Global layer 7, proxies traffic | The global edge in this design |
| **Application Gateway** | Regional layer 7 with WAF | The regional edge in this design |

**Simple rule:** *Traffic Manager chooses the region by DNS. Front Door or Application Gateway inspects and routes the request. Load Balancer spreads raw connections across machines you manage.* If a request goes through all of them it is usually over-built.

**Layers for a multi-region version of this system (pick one global option, not both):**

![Animated diagram: 5. What it is](../images/06-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users] --> G{Global entry}
    G -->|option A, HTTP workloads| FD[Front Door Premium: global L7, WAF, failover]
    G -->|option B, DNS level| TM[Traffic Manager: DNS answers with the healthiest region]
    FD --> R1[Region 1 entry: APIM or App Gateway]
    FD --> R2[Region 2 entry: APIM or App Gateway]
    TM --> R1
    TM --> R2
    R1 --> A1[App Services in region 1: platform balances instances]
    R2 --> A2[App Services in region 2: platform balances instances]
    A1 -.only for VMs or AKS.-> LB1[Internal Load Balancer]
```

</details>

**Multi-region caveats:** the **data** must follow the traffic. Per-region App Services need a plan for the database (geo-replication or multi-region writes), for Service Bus (paired namespaces or geo-recovery), and for Entra app registrations (global, no change needed). Managed identities are per resource, so create each regional app's identity and role assignments in code. Test failover, because DNS caching, health probes and warm-up all affect recovery time ([Circuit breakers, resilience, DR](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md)).

**Two kinds of traffic need two kinds of authentication.**

| Direction | Who calls | Credential | Token type |
|---|---|---|---|
| **North-south** (client into the system) | A signed-in **user** through a web or mobile app | OAuth 2.0 authorisation code with PKCE, issued by Entra ID | Delegated token with `scp` |
| **East-west** (service to service) | A **service** with its own identity | **Managed identity** requesting a token for the target API | App-only token with `roles` |

## 6. How it works
![Request path and the three locks for microservices on App Service](../images/ms-request-path.svg)

*Figure: user traffic (solid) and service-to-service calls (dashed), with the network, token and role locks.*

![Service-to-service call with a managed identity](../images/ms-s2s-token-flow.svg)

*Figure: how a caller gets a token from Entra ID and how the target validates it.*

**1. The target architecture.** Seven services on three App Service plans. Only the gateway chain is reachable from the internet.

![Animated diagram: 6. How it works](../images/06-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users: web and mobile apps] -->|HTTPS| AGW[Application Gateway with WAF]
    subgraph VNET[Virtual network]
        AGW -->|private| APIM[API Management: validates user tokens, rate limits]
        subgraph PLAN1[App Service plan: edge]
            BFF[storefront-bff]
            CAT[catalog-api]
        end
        subgraph PLAN2[App Service plan: core]
            ORD[orders-api]
            INV[inventory-api]
            PAY[payments-api]
        end
        subgraph PLAN3[App Service plan: support]
            PRO[profile-api]
            NOT[notifications-worker]
        end
        APIM -->|private endpoint| BFF
        APIM -->|private endpoint| CAT
        APIM -->|private endpoint| ORD
        ORD -->|MI token with app role| INV
        ORD -->|MI token with app role| PAY
        BFF -->|MI token with app role| PRO
        ORD -->|RBAC, no token to manage| SB[[Service Bus topic]]
        SB --> NOT
    end
    ENTRA[Microsoft Entra ID] -.issues tokens.-> APIM
    ENTRA -.issues tokens.-> ORD
```

</details>

**1b. The same design with Front Door Premium as the edge.** Front Door reaches APIM (or an app) through a private endpoint that it creates and you **approve**.

![Animated diagram: 6. How it works](../images/06-15-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users worldwide] -->|HTTPS| FD[Front Door Premium with WAF]
    FD -->|Private Link, approved private endpoint| APIM[API Management: validates user tokens]
    subgraph VNET[Virtual network]
        APIM -->|private endpoint| BFF[storefront-bff]
        APIM -->|private endpoint| ORD[orders-api]
        ORD -->|MI token with app role| INV[inventory-api]
    end
    FD -.optional direct route.-> BFF
    ENTRA[Microsoft Entra ID] -.issues tokens.-> APIM
```

</details>

The east-west part (managed identity and app roles) is **identical**, because the edge only decides how traffic *enters*.

**2. East-west authentication, step by step** (`orders-api` calls `inventory-api`). **No secret is stored anywhere.**

![Animated diagram: 6. How it works](../images/06-15-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant O as orders-api with its managed identity
    participant E as Microsoft Entra ID
    participant I as inventory-api
    O->>E: 1. Give me a token for api://inventory-app-id using my managed identity
    E->>E: 2. Is this MI assigned an app role on inventory? Is assignment required?
    E-->>O: 3. Access token with aud inventory and roles Inventory.Reserve
    O->>I: 4. POST /reservations with Authorization Bearer token
    I->>I: 5. Validate signature, issuer, audience, expiry, then check the roles claim
    I-->>O: 6. 200 OK or 403 Forbidden
```

</details>

Steps 1 to 3 happen inside the Azure SDK, which also caches the token. Step 5 is **your** responsibility: the platform proves who the caller is, the service decides what that caller may do.

**3. Which credential for which hop.**

![Animated diagram: 6. How it works](../images/06-15-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q1{Who is the original caller?} -->|a signed-in user| Q2{Does the next service need to know the user?}
    Q1 -->|a service or a background job| MI[Managed identity token with app role]
    Q2 -->|no, only to know the gateway is trusted| GW[Gateway validates user token, calls backend with its own MI]
    Q2 -->|yes, to apply per-user rules| Q3{How many hops?}
    Q3 -->|one| FWD[Forward the user token, backend validates audience and scope]
    Q3 -->|several| OBO[On-behalf-of flow: each service exchanges the token]
    MI --> NET[Always combine with private networking]
    GW --> NET
    FWD --> NET
    OBO --> NET
```

</details>

**4. Three independent locks on every service.** An attacker must defeat all three.

![Animated diagram: 6. How it works](../images/06-15-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    R[Request] --> N[Lock 1 Network: private endpoint, access restrictions]
    N --> I[Lock 2 Identity: App Service authentication checks token, caller app and audience]
    I --> A[Lock 3 Authorisation: code checks the roles claim and business rules]
    A --> OK[Business logic runs]
```

</details>

## 7. Need and when to use it
**Choose the shape from your real needs, not from the maximum design.**

| Your situation | Use | Why |
|---|---|---|
| External consumers, several APIs, need rate limits, versions or a portal | **App Gateway + APIM** | Each does what it is best at |
| Only your own web app calls the backends, no per-consumer limits | **Application Gateway only**, token validation in each service | APIM is extra cost and an extra moving part |
| No WAF requirement and a small public surface | **APIM only** with strict policies and access restrictions on the apps | Fewer components |
| Global users, multi-region | **Front Door Premium** (APIM or apps behind it over Private Link) | Global entry, edge WAF and failover |
| Single region, entry point must live in your VNet | **Application Gateway** | Regional, VNet-native |
| Want zero public endpoints on apps without building a VNet edge | **Front Door Premium + Private Link** | Origins are reached privately and public access is disabled |
| Two or three simple services, same team | Direct calls with MI, maybe no gateway for east-west | Do not route internal calls through a gateway without a reason |

**East-west calls: direct or through the gateway?**

| Option | Use when | Trade-off |
|---|---|---|
| **Direct service to service** (private endpoint plus MI token) | Default for most synchronous calls | Fewer hops and lower latency. Policies are enforced in each service |
| **Through APIM** (internal calls routed via the gateway) | You need central rate limiting, logging or a single audit point between services | Extra hop and cost. The gateway becomes a dependency of every call |
| **Asynchronous with Service Bus** | Sharing data or notifying without needing an immediate answer | Authenticate with MI and Azure RBAC roles, no app roles needed. See [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) |

**Sharing data between services.** Do **not** share a database or a database login. Either call the owning service's API (synchronous), or publish an event and let consumers keep their own copy (asynchronous, [Data ownership, saga and CQRS](10-Data-Ownership-Saga-and-CQRS.md)).

**Do not use:** shared API keys, shared client secrets, or "VNet only" as your only protection.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Edge WAF and public entry | Application Gateway WAF_v2, Front Door | ALB + AWS WAF, CloudFront | Cloud Load Balancing + Cloud Armor | NGINX, HAProxy, Cloudflare |
| API gateway with token policy | API Management | API Gateway | API Gateway, Apigee | Kong, Envoy, YARP |
| Workload identity with no secrets | Managed identity | IAM roles for compute (for example task or instance roles) | Service accounts and workload identity | SPIFFE and SPIRE, Kubernetes service accounts |
| API identity and permissions | App registration with app roles and scopes | Cognito resource servers and scopes, IAM policies on API Gateway | IAM roles and audiences on IAP or API Gateway | Keycloak, Auth0, Okta |
| Private connectivity to apps | VNet integration and private endpoints | VPC endpoints and PrivateLink | Private Service Connect, serverless VPC access | Service mesh with mTLS |
| Asynchronous data sharing | Service Bus, Event Grid | SQS, SNS, EventBridge | Pub/Sub | Kafka, RabbitMQ |
| Central secrets | Key Vault with managed identity | Secrets Manager | Secret Manager | HashiCorp Vault |

**Decision rule:** use the identity system native to the platform that runs the service. On Azure that is a **managed identity for the caller plus an app registration with app roles for the callee**. Choose another cloud's equivalent only when the service runs there. Never invent your own token scheme.

## 9. How to use it (hands-on, Azure first)
**Goal:** build the target architecture step by step. **Placeholders** appear in angle brackets. **Verify** every command against the current Azure CLI and Microsoft Graph documentation before use. No secrets appear anywhere.

**Service names:** `storefront-bff`, `catalog-api`, `orders-api`, `inventory-api`, `payments-api`, `profile-api`, `notifications-worker`.

**Step 1. Network.** One VNet with four subnets: `snet-appgw` (Application Gateway only), `snet-apim` (API Management), `snet-integration` (App Service regional VNet integration, delegated), `snet-pe` (private endpoints). Follow [Azure networking fundamentals](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md) for address planning.

**Step 2. App Service plans and apps, with managed identity.**

```bash
RG=rg-shop-prod; LOC=<region>
az group create -n $RG -l $LOC
for P in edge core support; do
  az appservice plan create -g $RG -n plan-$P --sku <sku> --is-linux
done
# one app per service, each on a plan, each with a system-assigned managed identity
az webapp create -g $RG -p plan-core -n <unique>-orders-api --runtime "DOTNETCORE:10.0"
az webapp identity assign -g $RG -n <unique>-orders-api
# repeat for the other six apps. Check your runtime string with az webapp list-runtimes (verify).
```

**Step 3. Private access for each app.** Turn on VNet integration (outbound), add a private endpoint (inbound) and disable public network access.

```bash
az webapp vnet-integration add -g $RG -n <unique>-orders-api --vnet <vnet> --subnet snet-integration
az network private-endpoint create -g $RG -n pe-orders --vnet-name <vnet> --subnet snet-pe \
   --private-connection-resource-id $(az webapp show -g $RG -n <unique>-orders-api --query id -o tsv) \
   --group-id sites --connection-name orders
az webapp update -g $RG -n <unique>-orders-api --set publicNetworkAccess=Disabled   # verify the property name
# Create the private DNS zone privatelink.azurewebsites.net and link it to the VNet so names resolve privately.
```

*If you cannot use private endpoints yet:* use **access restrictions** that allow only the APIM or Application Gateway subnet through a service endpoint. Treat the service tag `ApiManagement` alone as weak, because any API Management instance in Azure falls inside that tag, so **always add token validation** in the app.

**Step 4. One app registration per service, exposing app roles.** Example for `inventory-api` (repeat for each service that has callers).

```json
[
  { "allowedMemberTypes": ["Application"], "displayName": "Reserve inventory",
    "description": "Allows a service to reserve stock", "isEnabled": true,
    "value": "Inventory.Reserve", "id": "<new-guid>" }
]
```
```bash
APPID=$(az ad app create --display-name inventory-api --app-roles @roles.json --query appId -o tsv)
az ad app update --id $APPID --identifier-uris "api://$APPID"
az ad sp create --id $APPID           # creates the enterprise application (service principal)
```
`allowedMemberTypes: Application` is what lets a **service** (not a user) hold the role.

**Step 5. Require assignment (a strong switch).** On the **enterprise application** of each API, set *Assignment required* to Yes. Entra will then refuse to issue a token for this API to any caller that has not been assigned a role.

```bash
SPOID=$(az ad sp show --id $APPID --query id -o tsv)
az rest --method PATCH --uri "https://graph.microsoft.com/v1.0/servicePrincipals/$SPOID" \
        --body '{"appRoleAssignmentRequired": true}'
```

**Step 6. Give each caller's managed identity its role.** This is done through Microsoft Graph (PowerShell or CLI), **not** the portal. The caller `orders-api` gets `Inventory.Reserve` on `inventory-api`.

```bash
MI_OID=$(az webapp identity show -g $RG -n <unique>-orders-api --query principalId -o tsv)
ROLE_ID=<the id of Inventory.Reserve from roles.json>
az rest --method POST \
  --uri "https://graph.microsoft.com/v1.0/servicePrincipals/$SPOID/appRoleAssignedTo" \
  --body "{\"principalId\":\"$MI_OID\",\"resourceId\":\"$SPOID\",\"appRoleId\":\"$ROLE_ID\"}"
```
Keep the full call matrix (section 10) in your infrastructure code so that role assignments are reviewed like any other change.

**Step 7. The caller: get a token with the managed identity.** `Azure.Identity` handles the token and caches it.

```csharp
// orders-api: call inventory-api with its own managed identity
builder.Services.AddSingleton<TokenCredential>(new DefaultAzureCredential());

public sealed class ServiceTokenHandler(TokenCredential cred, string scope) : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage req, CancellationToken ct)
    {
        var token = await cred.GetTokenAsync(new TokenRequestContext(new[] { scope }), ct);
        req.Headers.Authorization = new("Bearer", token.Token);
        return await base.SendAsync(req, ct);
    }
}

builder.Services.AddHttpClient("inventory", c =>
        c.BaseAddress = new Uri(builder.Configuration["Inventory:BaseUrl"]!))
    .AddHttpMessageHandler(sp => new ServiceTokenHandler(
        sp.GetRequiredService<TokenCredential>(), builder.Configuration["Inventory:Scope"]!)); // "api://<inventory-app-id>/.default"
```
Locally, `DefaultAzureCredential` falls back to your developer sign-in, so the same code runs on your machine. Add resilience as in [Production readiness: resilience, observability, configuration, secrets, feature flags](../05%20Building%20Applications/09-Resilience-Observability-and-Configuration-on-Azure.md).

**Step 8. The callee, option A: App Service built-in authentication (Easy Auth).** It rejects callers before your code runs. Settings (portal: Authentication, Microsoft provider): require authentication, *return HTTP 401* for unauthenticated requests, set the allowed audience to the API's Application ID URI, **client application requirement = specific client applications** and **identity requirement = specific identities**, with the caller MI's client ID and object ID.

```json
{
  "globalValidation": { "requireAuthentication": true, "unauthenticatedClientAction": "Return401" },
  "identityProviders": { "azureActiveDirectory": { "enabled": true,
    "registration": { "openIdIssuer": "https://sts.windows.net/<tenant-id>/v2.0", "clientId": "<inventory-app-id>" },
    "validation": { "allowedAudiences": ["api://<inventory-app-id>"],
      "defaultAuthorizationPolicy": {
        "allowedApplications": ["<orders-MI-client-id>"],
        "allowedPrincipals": { "identities": ["<orders-MI-object-id>"] } } } } }
}
```
(Schema shown for orientation: confirm the exact property names in the current `authsettingsV2` reference.) Easy Auth checks **who** the caller is. It does **not** check roles, so Step 9 is still needed for per-operation rules.

**Step 9. The callee, option B or addition: validate the token and the role in code.**

```csharp
// Program.cs of inventory-api, using Microsoft.Identity.Web (verify package and options)
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("CanReserve", p => p.RequireRole("Inventory.Reserve"));   // roles claim

app.MapPost("/reservations", (ReserveRequest r) => Results.Ok())
   .RequireAuthorization("CanReserve");
```
```json
// appsettings: values come from configuration, not code
"AzureAd": { "Instance": "https://login.microsoftonline.com/", "TenantId": "<tenant-id>",
             "ClientId": "<inventory-app-id>", "Audience": "api://<inventory-app-id>" }
```
**Token-format trap:** managed identity tokens and the app's configured token version can differ (v1 or v2 issuer, and `aud` as the URI or as the client GUID). Decode a *test* token and accept the exact `aud` and `iss` you observe. Never paste production tokens into online decoders.

**Step 10. API Management: validate the user token, then call the backend as the gateway.** Order matters: the second statement **overwrites** the Authorization header, so validate first.

```xml
<inbound>
  <base />
  <validate-jwt header-name="Authorization" failed-validation-httpcode="401"
                failed-validation-error-message="Unauthorized">
    <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
    <audiences><audience>api://<shop-api-app-id></audience></audiences>
    <required-claims>
      <claim name="scp" match="any"><value>orders.read</value></claim>
    </required-claims>
  </validate-jwt>
  <rate-limit-by-key calls="<n>" renewal-period="60" counter-key="@(context.Request.Headers.GetValueOrDefault('Authorization','anon'))" />
  <authentication-managed-identity resource="api://<orders-app-id>" />   <!-- APIM's own MI, role: Gateway.Invoke -->
  <set-header name="X-Caller-Oid" exists-action="override">
    <value>@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Claims.GetValueOrDefault("oid",""))</value>
  </set-header>
</inbound>
```
(Policy expressions are shown for orientation: verify them in the APIM policy reference. `validate-azure-ad-token` is an Entra-specific alternative.) **Security note:** anyone who can edit APIM policies can use `authentication-managed-identity` to obtain tokens as the gateway, and APIM does not check where the token is sent. Restrict who edits policies and fix the backend with a backend entity.

**Step 11. Application Gateway.** Create a WAF_v2 gateway in `snet-appgw` with a public IP, an HTTPS listener and certificate, a backend pool pointing at the APIM private address or private-endpoint FQDN, a custom probe on the APIM health endpoint (path `/status-0123456789abcdef`: verify), HTTPS backend settings with host name override to the APIM host name, and a WAF policy in **Detection** first, then **Prevention** after tuning false positives on JSON bodies. Use the Azure CLI or Bicep from [IaC: Bicep and Terraform](../02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md) for the full resource set.

**Step 11b. Front Door Premium instead of Application Gateway.** Create a **Premium** profile, an origin group, and an origin that points at APIM (or directly at an app) with **Private Link enabled**. Front Door creates a private endpoint request that you must **approve** on the origin. Verify every flag against the current Azure CLI reference.

```bash
az afd profile create -g $RG --profile-name fd-shop --sku Premium_AzureFrontDoor
az afd endpoint create -g $RG --profile-name fd-shop --endpoint-name shop --enabled-state Enabled
az afd origin-group create -g $RG --profile-name fd-shop --origin-group-name og-apim    --probe-request-type GET --probe-protocol Https --probe-path /status-0123456789abcdef    --sample-size 4 --successful-samples-required 3 --additional-latency-in-milliseconds 50
az afd origin create -g $RG --profile-name fd-shop --origin-group-name og-apim --origin-name apim    --host-name <apim-gateway-host> --origin-host-header <apim-gateway-host> --enabled-state Enabled    --enable-private-link true --private-link-resource <apim-resource-id>    --private-link-location <region> --private-link-sub-resource-type Gateway    --private-link-request-message "Front Door to APIM"
# Then approve the pending private endpoint connection on the APIM instance (portal: Network, inbound private endpoints,
# or: az network private-endpoint-connection approve ...). Add a route and a WAF security policy to the endpoint.
```
**Lock the origin to your Front Door.** With Private Link, App Service disables its public endpoint automatically. If you do **not** use Private Link, do both: allow only the `AzureFrontDoor.Backend` service tag **and** reject any request whose `X-Azure-FDID` header is not your profile's ID, because the service tag is shared by every Front Door customer. In APIM, the header check is one policy statement:

```xml
<check-header name="X-Azure-FDID" failed-check-httpcode="403" failed-check-error-message="Forbidden" ignore-case="true">
  <value><your-front-door-id></value>
</check-header>
```
**Caching and timeouts:** turn **caching off** on API routes unless a response is truly public and cacheable, and check the Front Door origin timeout against your slowest API. For APIM Standard v2 as a Private Link origin, verify the current support status first.

**Step 12. Test the locks (do not skip).**
1. Call `orders-api` directly from the internet: must fail (network).
2. Call through the gateway with no token: `401` (APIM).
3. Call `inventory-api` from a local machine with a valid developer token but no role: `403` (code) or no token at all (Entra, if assignment required).
4. Call `inventory-api` from `payments-api` (not assigned): token request fails or `403`.
5. Remove the `Inventory.Reserve` assignment from `orders-api` and confirm calls fail within the token lifetime.

**AWS and GCP equivalents.** AWS: ALB + WAF, API Gateway, ECS or Lambda task roles, VPC endpoints. GCP: Cloud Load Balancing + Cloud Armor, API Gateway, service accounts with workload identity, Private Service Connect.

## 10. Architecture patterns and a reference scenario
**Reference scenario: the call matrix.** Write this down first. It becomes your role assignments, your tests and your audit evidence.

| Caller (identity) | Target | App role or RBAC role | Why |
|---|---|---|---|
| APIM (its MI) | `storefront-bff`, `catalog-api`, `orders-api`, `profile-api` | `Gateway.Invoke` on each | The gateway may call public-facing services only |
| `storefront-bff` | `catalog-api` | `Catalog.Read` | Product lists |
| `storefront-bff` | `profile-api` | `Profile.Read` | Show profile |
| `orders-api` | `inventory-api` | `Inventory.Reserve` | Reserve stock |
| `orders-api` | `payments-api` | `Payments.Charge` | Take payment |
| `orders-api` | Service Bus topic `order-events` | Azure RBAC **Data Sender** | Publish events |
| `notifications-worker` | Service Bus subscription | Azure RBAC **Data Receiver** | Consume events |
| Every service | Key Vault | Azure RBAC **Key Vault Secrets User** on only its own vault or secrets | Read its own secrets |

**Least privilege in practice:** `payments-api` has **no** role on `inventory-api`, so a compromised payments service cannot reserve or drain stock.

**Three ways to carry the user through, compared.**

| Pattern | How it works | Choose when | Weakness |
|---|---|---|---|
| **Trusted gateway** (recommended default) | APIM validates the user token and scopes, then calls the backend with the **gateway's MI** and passes the verified user id as a header | Backends need to know the user but do not need to re-verify the token | The backend trusts the gateway. Header spoofing is prevented only because the backend accepts calls solely from the gateway's identity and network |
| **Forward the user token** | The same token goes to the backend, which validates audience and scope | One hop, strong end-to-end identity | Every service must accept the shared audience or each needs its own scopes |
| **On-behalf-of (OBO)** | Service A exchanges the user's token for a token to service B | Several hops with per-user rules | Needs a confidential client for the exchange. A client secret or certificate must be avoided, so use workload identity federation with the MI as the credential (verify the current support for your scenario) |

**Combined flow for one request: "place order".**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-15-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client app
    participant G as App Gateway WAF
    participant M as APIM
    participant O as orders-api
    participant I as inventory-api
    participant S as Service Bus
    C->>G: 1. POST /orders with user token
    G->>M: 2. Forward over private link
    M->>M: 3. validate-jwt, check scope orders.write, rate limit
    M->>O: 4. Call with gateway MI token and X-Caller-Oid
    O->>O: 5. Validate token, role Gateway.Invoke
    O->>I: 6. Reserve stock with orders MI token, role Inventory.Reserve
    I-->>O: 7. Reserved
    O->>S: 8. Publish OrderPlaced with RBAC Data Sender
    O-->>M: 9. 202 Accepted
    M-->>C: 10. 202 Accepted
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Private endpoints plus retries and timeouts on every call. Token caching so a short Entra outage does not break every request. Health probes that do not call dependencies. Zone-redundant plans and gateway where needed. |
| Security | Three locks per service (network, identity, authorisation). No secrets. App roles for least privilege. WAF in front. Restricted who can edit APIM policies. |
| Cost Optimization | Right-size plans and share a plan between small services. APIM and Application Gateway are the main fixed costs: choose the tier from the networking needs and the traffic. Check current pricing. |
| Operational Excellence | Role assignments, app registrations and gateway rules as code. Central logging with correlation ids from the gateway to every service. Runbook for rotating certificates and for onboarding a new service. |
| Performance Efficiency | Direct east-west calls avoid an extra hop. Cache tokens (the SDK does). Keep the WAF rule set tuned to avoid false positives on large JSON bodies. |

## 12. Security, governance and cost
- **No secrets for service identity.** Managed identity removes client secrets from app settings and repositories. If a library insists on a secret, use a certificate in Key Vault or workload identity federation ([Secrets management](../07%20Containers%20Delivery%20and%20DevSecOps/13-Secrets-Management.md)).
- **Check the audience every time.** A token for `payments-api` must never be accepted by `inventory-api`. Missing audience checks are one of the most common service-to-service flaws.
- **App roles, not groups.** Service principals do not receive the `groups` claim, so authorise services with app roles.
- **Assignment required = Yes** on every API's enterprise application. Without it, any application in the tenant that can ask may receive a token for your API, and only your code stands in the way.
- **Do not share one managed identity across many services.** A shared identity means shared permissions. Use one identity per service. A user-assigned identity is useful only when you must pre-provision role assignments before the app exists.
- **Policy editors are powerful.** In APIM anyone who can edit policies could use the gateway identity to obtain tokens and send them to an unintended backend. Restrict access, review policy changes and pin backends.
- **Front Door origin protection.** Prefer Private Link. Otherwise check `X-Azure-FDID` as well as the service tag, since the tag covers every Front Door customer. Approve private endpoint connections only for your own profile.
- **Network is a layer, not the proof.** Never skip token validation because a service is "private".
- **Logging.** Log the caller identity (`oid` or `appid`) and the role used for every decision. Never log tokens.
- **Governance.** Tag apps by owner. Use Azure Policy to deny public network access and require managed identity on App Service ([Azure governance: management groups, Policy, RBAC and ARM internals](../02%20Core%20Azure/12-Azure-Governance-Policy-RBAC-and-ARM-Internals.md)).
- **Cost.** Put several small services on one plan until isolation or scale says otherwise. Track plan utilisation. Do not assume any price: check current pricing for App Service, Application Gateway and API Management.

## 13. Common pitfalls and anti-patterns
- **Using the managed identity's client ID as the audience.** The token audience is the **target API** (its Application ID URI), not the caller.
- **Forgetting to assign the app role.** The token request succeeds or fails depending on assignment-required, but the `roles` claim is empty and the call returns 403.
- **Front Door origin left public.** Anyone who finds the origin URL bypasses the WAF unless you use Private Link or check `X-Azure-FDID`.
- **Front Door Standard when you need Private Link or managed WAF rules.** Check which tier has which feature before choosing (verify).
- **Caching an authenticated API response** at the edge. Disable caching on API routes.
- **Stacking Front Door, Application Gateway and APIM** without a reason. Each layer adds cost and latency.
- **Trying to assign the role in the portal.** App role assignment to a managed identity is done with Graph, PowerShell or CLI.
- **Checking `scp` for service calls.** App-only tokens carry `roles`, user tokens carry `scp`. Check the right claim for each flow.
- **Skipping the audience check or accepting any issuer.** Accept only the tenant and audience you expect.
- **APIM policy order.** `authentication-managed-identity` before `validate-jwt` overwrites the incoming token, and validation then fails.
- **Relying on the `ApiManagement` service tag alone** for access restriction.
- **One shared managed identity** for all services, which collapses least privilege.
- **Routing every internal call through APIM** and making the gateway a single point of failure and extra cost.
- **Sharing a database** instead of an API or an event for data sharing.
- **Treating Easy Auth as full authorisation.** It checks who, not what. Roles and business rules still belong in code.
- **Token version surprises.** v1 and v2 issuers and audiences differ. Test with real decoded test tokens.
- **Not testing the negative cases.** A lock that has never refused anyone has not been proven.

## 14. Solution Architect decision lens
**Trade-offs:** Central policy at the gateway versus defence in each service. Fewer hops versus single audit point. Strong per-user identity end to end versus simplicity of a trusted gateway. Fixed cost of APIM versus the cost of building the same controls in every service. **Stakeholder questions:** Which callers exist and which hop needs the user's identity? Who edits gateway policy? What happens if Entra or the gateway is unavailable? How is a new service onboarded and how is a role revoked? Can a compromised service reach anything it should not? **Checklist:** Call matrix written and reviewed. App registration plus MI for every service. Assignment required on. Audience and role checked in code. Public access disabled on all apps. Negative tests automated. Policy editors restricted. Logs carry caller identity and correlation id.

## 15. Glossary
- **App registration:** the definition of an application in Entra ID, including its audience, app roles and scopes.
- **Enterprise application (service principal):** the tenant's instance of an application, where role assignments live.
- **Managed identity:** an Azure-managed service principal for an Azure resource, with no secret for you to handle.
- **System-assigned and user-assigned identity:** tied to one resource, or a separate resource usable by several.
- **App role:** a named permission defined by an API and assigned to applications or users, issued in the `roles` claim.
- **Scope (`scp`):** a delegated permission a user grants to a client app.
- **Audience (`aud`):** the intended recipient of a token.
- **Client credentials flow:** an app obtains a token with its own identity, with no user.
- **On-behalf-of (OBO) flow:** a service exchanges a user's token for another token to call a downstream API.
- **Easy Auth:** App Service built-in authentication and authorisation.
- **Private endpoint:** a private IP address in your VNet for a PaaS resource.
- **VNet integration:** lets an app's outbound traffic enter your VNet.
- **WAF:** web application firewall that blocks common web attacks.
- **Defence in depth:** several independent controls so one failure is not a breach.

## 16. Self-check questions and an exercise
1. Why do you need both an app registration and a managed identity for each service?
2. What does `orders-api` put in the `scope` of its token request to call `inventory-api`, and why?
3. Why can you not authorise a managed identity with a group, and what do you use instead?
4. What does *Assignment required* do and why is it valuable?
5. Why must `validate-jwt` come before `authentication-managed-identity` in the policy?
6. A private endpoint is in place. Why should the service still validate tokens?
7. When should two services talk through Service Bus instead of HTTP?
8. Where would Traffic Manager and Azure Load Balancer sit, and why do you normally not put a Load Balancer in front of App Service?
9. Can Front Door replace Application Gateway here? Name two things to configure so the apps are reachable only through it.

**Exercise.** Your system has `web-bff`, `catalog`, `orders` and `billing` on two App Service plans. Orders calls billing, and the web BFF calls catalog and orders. (a) Draw the architecture with gateway, APIM and private networking. (b) Write the call matrix with app roles. (c) List the steps to onboard a new service `reports` that reads orders. (d) Write five negative tests. (e) Say what you would change if the budget does not allow APIM.

**Answers.** 1) The app registration defines the service as a target (audience, roles). The managed identity is its secret-free identity as a caller. 2) `api://<inventory-app-id>/.default`, because the token must be issued for the inventory API as audience and `.default` requests the roles assigned to the caller. 3) Service principals do not receive the groups claim, so use app roles, which appear in the roles claim. 4) Entra refuses to issue a token for the API to any caller that has not been assigned a role, so unassigned applications are stopped before they reach your code. 5) The second policy overwrites the Authorization header with the gateway's own token, so validation of the user's token would then fail or validate the wrong token. 6) Network position does not identify the caller. A compromised neighbour inside the network would otherwise be trusted. 7) When the sender does not need an immediate answer, when work can be retried or buffered, or when several consumers need the same fact. 8) Traffic Manager is a DNS layer above several regional entry points and is mostly replaced by Front Door for HTTP. A Load Balancer works at layer 4 for VMs, AKS nodes or an internal APIM, and App Service already balances its own instances. 9) Yes, when Front Door Premium is used. It is global, so choose it for multi-region users or when you want a private origin without a VNet edge. Use Private Link to the origin (public access then disabled) or, without Private Link, allow only the AzureFrontDoor.Backend tag and check the X-Azure-FDID header. Exercise sketch: (a) Internet, Application Gateway WAF, APIM, private endpoints to four apps, MI calls orders to billing and web-bff to catalog and orders. (b) web-bff to catalog Catalog.Read, web-bff to orders Orders.Read, orders to billing Billing.Charge, APIM to web-bff and orders Gateway.Invoke. (c) Create app registration and MI, define roles, add the role assignment of the reports MI on orders (Orders.Read), add private endpoint and DNS, add to the call matrix and tests. (d) Direct internet call fails, no token gives 401, wrong audience rejected, caller without role gets 403, removed assignment stops calls. (e) Use Application Gateway only with token validation and rate limiting in the apps, or APIM only without a WAF if the threat model allows.

## 17. Further reading
- Microsoft Learn, Configure Microsoft Entra authentication for App Service: [learn.microsoft.com/azure/app-service/configure-authentication-provider-aad](https://learn.microsoft.com/azure/app-service/configure-authentication-provider-aad) (web-checked)
- Microsoft Learn, Assign a managed identity access to an application role: [learn.microsoft.com/entra/identity/managed-identities-azure-resources/how-to-assign-app-role-managed-identity](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/how-to-assign-app-role-managed-identity) (web-checked)
- Azure Architecture Center, Restrict communications between services (service-to-service): [learn.microsoft.com/azure/architecture/example-scenario/service-to-service/restrict-communications](https://learn.microsoft.com/azure/architecture/example-scenario/service-to-service/restrict-communications) (web-checked)
- Microsoft Learn, API Management validate-jwt policy: [learn.microsoft.com/azure/api-management/validate-jwt-policy](https://learn.microsoft.com/azure/api-management/validate-jwt-policy) (web-checked)
- Microsoft Learn, API Management authentication-managed-identity policy: [learn.microsoft.com/azure/api-management/authentication-managed-identity-policy](https://learn.microsoft.com/azure/api-management/authentication-managed-identity-policy) (web-checked)
- Microsoft Learn, API Management virtual network concepts: [learn.microsoft.com/azure/api-management/virtual-network-concepts](https://learn.microsoft.com/azure/api-management/virtual-network-concepts) (web-checked)
- Microsoft Learn, API Management private endpoint: [learn.microsoft.com/azure/api-management/private-endpoint](https://learn.microsoft.com/azure/api-management/private-endpoint) (web-checked)
- Microsoft Learn, [Load-balancing options in Azure](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview): [learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview) (verify the URL)
- Microsoft Learn, Front Door Private Link to an origin: [learn.microsoft.com/azure/frontdoor/private-link](https://learn.microsoft.com/azure/frontdoor/private-link) (web-checked)
- Microsoft Learn, Front Door origin security and X-Azure-FDID: [learn.microsoft.com/azure/frontdoor/origin-security](https://learn.microsoft.com/azure/frontdoor/origin-security) (web-checked)
- Microsoft Learn, Connect Front Door Premium to API Management with Private Link: [learn.microsoft.com/azure/frontdoor/standard-premium/how-to-enable-private-link-apim](https://learn.microsoft.com/azure/frontdoor/standard-premium/how-to-enable-private-link-apim) (web-checked, verify tier status)
- Microsoft Learn, Application Gateway JSON web token overview (Preview when checked): [learn.microsoft.com/azure/application-gateway/json-web-token-overview](https://learn.microsoft.com/azure/application-gateway/json-web-token-overview) (web-checked, verify status)
- Azure Networking Blog, Integrating Application Gateway v2 with API Management (Nov 2025) on [techcommunity.microsoft.com](https://techcommunity.microsoft.com) (web-checked, verify)

## 18. Gaps identified and filled
**Also covered:** the app registration versus managed identity model, the three-lock design, a call matrix, 12 hands-on steps with Graph role assignment, Easy Auth, code validation and APIM policy, the trusted-gateway versus forward versus OBO comparison and a negative-test list. **Verified by web search:** Front Door Premium Private Link to App Service and APIM and the X-Azure-FDID check, Easy Auth caller restrictions, app roles for managed identities, APIM policies and tier networking, and the Application Gateway JWT preview. **Not verified:** exact CLI flags, authsettingsV2 property names, APIM policy expressions, the APIM health probe path, token version behaviour in your tenant, and OBO with managed-identity federation. **Added in this edit:** where Front Door, Traffic Manager and Load Balancer fit (layer 4 vs DNS vs layer 7). **Not covered here:** App Service Environment, multi-region active-active design with Front Door in depth, and mutual TLS between services.

---
**Previous:** [Real-time communication: simplex, duplex, SSE, WebSockets](14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md) · **Next:** [Multi-region architecture: active-passive, active-active and failover](16-Multi-Region-Architecture.md) · [Learning path](../LEARNING-PATH.md)
