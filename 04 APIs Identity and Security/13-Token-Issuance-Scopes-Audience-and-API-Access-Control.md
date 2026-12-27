# 13 Token issuance, scopes, audience validation and controlling who can call which API

**Step 59 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 5 h


> Information reflects December 2026. Azure (Microsoft Entra ID) first. All IDs, secrets and tokens below are placeholders.

## 1. Title and learning goals
After this document you can:
- Explain how an access token is created, step by step, for Web-to-API and API-to-API calls.
- Design scopes and app roles and name them consistently.
- Validate audience, issuer, scope and role in every API.
- Give some callers one API, some callers all APIs and others a chosen combination.

## 2. Level path
Beginner: sections 4 to 6. Intermediate: sections 7 to 9. Architect: sections 10 to 14.

## 3. Prerequisites
[Tokens explained](12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md). Basic C# helps with the code.

## 4. Why
"The token is valid" is not the same as "this caller may do this". Many breaches come from an API that checks the signature and nothing else, so any token from the same identity provider opens it.

## 5. What it is
**Analogy.** A conference badge. The registration desk (identity provider) prints it. The badge names one building (**audience**), the rooms you may enter (**scopes** and **roles**) and when it expires. Each door checks the badge for itself.

| Claim | Meaning | Who sets it | API must |
|---|---|---|---|
| `iss` | Issuer: who created the token | Identity provider | Match the trusted tenant |
| `aud` | Audience: the one API this token is for | From the resource you asked for | Equal its own ID |
| `exp`, `nbf` | Validity window | Identity provider | Reject outside it |
| `scp` | Delegated scopes, a space-separated string. A user is present | Consent | Check for the operation |
| `roles` | App roles (for an application) or user roles | Role assignment | Check for the operation |
| `azp` (v2) / `appid` (v1) | Client application that asked for the token | Identity provider | Optionally allow-list |
| `oid`, `tid` | Object ID of the user or application; tenant ID | Identity provider | Use for data-level checks |
| `idtyp` | `app` for app-only tokens (optional claim; turn it on) | Identity provider | Tell apps from users |

**Three words that are often mixed up**

| Term | Answers | Example |
|---|---|---|
| Audience | *Which API?* | the Orders API client ID |
| Scope (delegated) | *What may this app do for the signed-in user?* | `Orders.Read` |
| App role (application) | *What may this app do as itself?* | `Orders.Read.All` |

## 6. How it works

### 6.1 How a token is generated (Web to API, user signed in)
![Animated: how a token is issued and checked](../images/04-13-1.svg)

1. The API is registered. It **exposes scopes** (for example `Orders.Read`).
2. The web app is registered and is granted permission to those scopes (user or admin consent).
3. The user signs in with Authorization Code plus PKCE. The app asks for `api://<orders-api-id>/Orders.Read`.
4. Entra ID authenticates the user, applies Conditional Access and checks consent and assignments.
5. Entra ID builds the claims and **signs** the token with its private key.
6. The app sends `Authorization: Bearer <token>` to the API.
7. The API downloads the public keys once (JSON Web Key Set, **JWKS**), then checks signature, `iss`, `aud`, expiry, scope and the user's own rights to the record.

A decoded token (placeholders):

```json
{
  "iss": "https://login.microsoftonline.com/<tenant-id>/v2.0",
  "aud": "<orders-api-client-id>",
  "azp": "<web-app-client-id>",
  "scp": "Orders.Read Orders.Write",
  "roles": ["Orders.Approver"],
  "oid": "<user-object-id>",
  "tid": "<tenant-id>",
  "exp": 1798300000
}
```

**Audience format.** For version 2.0 access tokens Entra ID puts the API's **client ID** in `aud`. Version 1.0 tokens may carry the App ID URI (`api://...`). Set `api.requestedAccessTokenVersion` to `2` in the API's manifest and validate the client ID. A gateway policy that lists only `api://...` will reject v2 tokens.

### 6.2 How a token is generated (service to service, no user)
The calling service authenticates with a **managed identity** (preferred), certificate or federated credential and asks for `api://<orders-api-id>/.default`. `.default` means "every application permission already granted to me on this API". The token carries `roles`, never `scp`.

```http
POST https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=<worker-client-id>
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<signed-jwt-from-certificate-or-federation>
&scope=api://<orders-api-id>/.default
```

### 6.3 API to API: do not pass the token on
![Animated: API to API with on-behalf-of](../images/04-13-2.svg)

The token your API received was made **for your API**. The next API must reject it. Get a new one:

| Situation | Flow | Downstream token carries |
|---|---|---|
| The next API needs to know the user | **On-behalf-of (OBO)** | `scp`, user `oid`, `aud` = next API |
| Background or system work | **Client credentials / managed identity** | `roles`, no user, `aud` = next API |
| Non-Entra or multi-provider | **Token exchange** (RFC 8693), if the provider supports it | New audience and reduced scope |

### 6.4 What the API validates, in order

| Check | Failure | HTTP |
|---|---|---|
| Token present, signature valid, algorithm expected | Forged or altered | 401 |
| `iss` and `tid` trusted | Another directory's token | 401 |
| `aud` is this API | Token for another API replayed here | 401 |
| `exp` / `nbf` | Old token | 401 |
| `scp` or `roles` covers the operation | Caller lacks permission | 403 |
| `azp` allowed for this operation (if you restrict) | Unexpected application | 403 |
| The record belongs to this user or tenant | Reading another customer's order | 403 or 404 |

## 7. Need and when to use it
Use this for every API, internal ones included. **Scopes** when a user is present. **App roles** when an application acts alone. **Data checks** always: no token claim says "order 1001 belongs to this user" unless you design for it.

**Scope naming rules**
- `Resource.Action` or `Resource.Action.All`: `Orders.Read`, `Orders.Write`, `Payments.Refund`.
- Separate read from write, and isolate dangerous actions in their own permission.
- Name what the caller can do, not a screen or a team.
- Aim for few, meaningful permissions. Hundreds make consent meaningless and tokens large.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Identity provider | Entra ID, Entra External ID | Cognito, IAM Identity Center | Identity Platform, Cloud IAM | Okta, Auth0, Keycloak |
| Define API permissions | Scopes and app roles | Cognito resource servers and custom scopes | OAuth scopes, IAM roles | Scopes, client roles |
| Workload identity | Managed identity | IAM roles | Service accounts, Workload Identity | SPIFFE/SPIRE |
| Validate at the gateway | API Management `validate-azure-ad-token` | API Gateway JWT or Cognito authorizer | API Gateway, Apigee | Kong, Envoy |

**Gateway or API?** Both. The gateway rejects bad callers early. The API still validates, because traffic can reach it another way.

## 9. How to use it (hands-on, Azure first)

### 9.1 Declare permissions on the API (app manifest fragment)
```json
"api": {
  "requestedAccessTokenVersion": 2,
  "oauth2PermissionScopes": [
    { "id": "<guid-1>", "value": "Orders.Read", "type": "User", "isEnabled": true,
      "adminConsentDisplayName": "Read orders", "adminConsentDescription": "Read orders for the signed-in user" },
    { "id": "<guid-2>", "value": "Orders.Write", "type": "Admin", "isEnabled": true,
      "adminConsentDisplayName": "Change orders", "adminConsentDescription": "Create and change orders" }
  ]
},
"appRoles": [
  { "id": "<guid-3>", "value": "Orders.Read.All", "allowedMemberTypes": ["Application"], "isEnabled": true,
    "displayName": "Read all orders", "description": "Service reads any order" }
]
```

### 9.2 Grant access
1. **Delegated:** client registration, API permissions, add the scope, grant consent. `type: Admin` scopes need an administrator.
2. **Application:** assign the app role to the client's service principal. For a managed identity, use Microsoft Graph:
```bash
az rest --method POST \
  --url "https://graph.microsoft.com/v1.0/servicePrincipals/<managed-identity-object-id>/appRoleAssignments" \
  --body '{"principalId":"<managed-identity-object-id>","resourceId":"<api-service-principal-object-id>","appRoleId":"<guid-3>"}'
```
3. On the API's enterprise application set **Assignment required** to **Yes**, so that a client with no role assignment cannot obtain a token at all.
4. **Pre-authorised applications** only remove the consent prompt for trusted first-party clients. They are not a restriction on who else may ask.

### 9.3 Protect the API (.NET, Microsoft.Identity.Web)
`appsettings.json`
```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "<tenant-id>",
    "ClientId": "<orders-api-client-id>"
  },
  "Access": {
    "ReadCallers":  [ "<web-bff-client-id>", "<partner-client-id>", "<ops-client-id>", "<worker-client-id>" ],
    "WriteCallers": [ "<web-bff-client-id>", "<ops-client-id>" ]
  }
}
```
`Program.cs`
```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.Identity.Web;
using System.Security.Claims;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd")) // signature, issuer, audience, lifetime
    .EnableTokenAcquisitionToCallDownstreamApi()                              // needed for OBO
    .AddInMemoryTokenCaches();                                                // use a distributed cache with several instances

builder.Services.Configure<JwtBearerOptions>(JwtBearerDefaults.AuthenticationScheme, o =>
{
    o.MapInboundClaims = false;                      // keep the short names: scp, roles, azp
    o.TokenValidationParameters.RoleClaimType = "roles";
});

var read  = builder.Configuration.GetSection("Access:ReadCallers").Get<string[]>()!;
var write = builder.Configuration.GetSection("Access:WriteCallers").Get<string[]>()!;

builder.Services.AddAuthorization(o =>
{
    o.AddPolicy("Orders.Read",  p => p.RequireAssertion(c => Allowed(c.User, read,  "Orders.Read",  "Orders.Read.All")));
    o.AddPolicy("Orders.Write", p => p.RequireAssertion(c => Allowed(c.User, write, "Orders.Write", "Orders.Write.All")));
    o.FallbackPolicy = new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build(); // deny by default
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/orders/{id}", (string id, ClaimsPrincipal user) =>
{
    // data-level check goes here: is this order visible to user.FindFirst("oid") in user.FindFirst("tid")?
    return Results.Ok(new { id });
}).RequireAuthorization("Orders.Read");

app.MapPost("/orders", () => Results.Accepted()).RequireAuthorization("Orders.Write");
app.Run();

static bool Allowed(ClaimsPrincipal user, string[] callers, string scope, string appRole)
{
    var client = user.FindFirst("azp")?.Value;
    if (client is null || !callers.Contains(client)) return false;         // which application?

    var scp = user.FindFirst("scp")?.Value;
    if (scp is not null)                                                   // a user is present
        return scp.Split(' ').Contains(scope);

    return user.FindFirst("idtyp")?.Value == "app" && user.IsInRole(appRole); // application acting alone
}
```

### 9.4 Call the next API (API to API)
```csharp
app.MapGet("/orders/{id}/stock", async (string id, ITokenAcquisition tokens, IHttpClientFactory http) =>
{
    // On-behalf-of: a new token whose audience is the Inventory API
    var token = await tokens.GetAccessTokenForUserAsync(new[] { "api://<inventory-api-id>/Stock.Read" });
    var client = http.CreateClient("inventory");
    using var req = new HttpRequestMessage(HttpMethod.Get, $"stock/{id}");
    req.Headers.Authorization = new("Bearer", token);
    using var res = await client.SendAsync(req);
    return Results.Content(await res.Content.ReadAsStringAsync(), "application/json", statusCode: (int)res.StatusCode);
}).RequireAuthorization("Orders.Read");
```
Add `using Microsoft.Identity.Web;` (already present) and register `builder.Services.AddHttpClient("inventory", c => c.BaseAddress = new("https://inventory.example.internal/"));` before `Build()`. OBO needs a credential for this API, preferably a certificate or federated credential in `AzureAd:ClientCredentials`.

A background worker with a managed identity:
```csharp
using Azure.Core;
using Azure.Identity;

var credential = new ManagedIdentityCredential(ManagedIdentityId.SystemAssigned);
var token = await credential.GetTokenAsync(
    new TokenRequestContext(new[] { "api://<orders-api-id>/.default" }), default);
```

### 9.5 Web to API from a browser app
```javascript
const { accessToken } = await msalInstance.acquireTokenSilent({
  scopes: ["api://<orders-api-id>/Orders.Read"],   // one API per token
  account: msalInstance.getActiveAccount()
});
await fetch("/api/orders/1001", { headers: { Authorization: `Bearer ${accessToken}` } });
```
On `InteractionRequiredAuthError`, sign the user in again. A backend-for-frontend (BFF) that keeps tokens on the server is safer for sensitive applications.

## 10. Architecture patterns and a reference scenario

### Some callers get one API, some get all, some get a mix
![Animated: different callers, different APIs](../images/04-13-3.svg)

| Caller | Orders | Payments | Inventory | How |
|---|---|---|---|---|
| Partner system | Read | no | no | One app role on Orders |
| Web portal (BFF) | Read, Write | no | Read | Delegated scopes on two APIs |
| Billing worker | Read | Charge | no | App roles on two APIs |
| Operations tool | all | all | all | Every role, held through one reviewed assignment list |

**Three ways to model the audience**

| Model | What "all access" means | Good | Risk |
|---|---|---|---|
| **A. One audience per API** (recommended default) | The caller holds roles on each API and fetches one token per API | A stolen token opens one API only | More registrations and grants |
| **B. One shared "platform" audience** with scopes per API (`Orders.Read`, `Payments.Charge`) | One token with many scopes | Simple for clients, one registration | A token works on many APIs; every API shares one permission list |
| **C. Domain audiences** (for example `sales-api`, `finance-api`) | Roles on each domain | Balance of A and B | Needs clear domain boundaries |

Avoid a single `api.full_access` permission. It cannot be reviewed and it grows silently when APIs are added.

**Enforce in three layers**

| Layer | Controls | Where |
|---|---|---|
| Identity provider | Who can get a token, with which roles | Assignment required, role grants, consent |
| Gateway | Which applications reach which API | APIM policy per API |
| API | Which operation and which data | Policies and code |

APIM policy for the Orders API (inbound):
```xml
<validate-azure-ad-token tenant-id="{{tenant-id}}" header-name="Authorization" failed-validation-httpcode="401">
  <client-application-ids>
    <application-id>{{web-bff-client-id}}</application-id>
    <application-id>{{partner-client-id}}</application-id>
    <application-id>{{billing-worker-client-id}}</application-id>
    <application-id>{{ops-tool-client-id}}</application-id>
  </client-application-ids>
  <audiences><audience>{{orders-api-client-id}}</audience></audiences>
</validate-azure-ad-token>
```
Add `required-claims` per operation where the gateway should also check `scp` (with `separator=" "`) or `roles`.

**Managing it over time:** keep the matrix above in source control, apply it with infrastructure as code or a script, require approval for changes, and review assignments every quarter.

### Worked failure walkthrough: a partner token refunds an order
1. **Symptom:** a refund appears, called by the partner integration, which should only read.
2. **Cause:** the API used `[Authorize]` alone. Any valid token with the right audience passed.
3. **Find:** logs show `azp` = partner, `roles` = `Orders.Read.All` on `POST /refunds`.
4. **Fix:** a write policy that requires `Orders.Write.All` and an allowed `azp`; deny by default with a fallback policy.
5. **Prevent:** an automated test that calls every endpoint with a read-only token and expects 403.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Security | One audience per API, least privilege, deny by default, managed identities |
| Reliability | Cache tokens; the identity provider is a dependency |
| Performance Efficiency | Reuse tokens until near expiry; do not fetch per request |
| Cost Optimization | Fewer secrets and rotations to run; check current pricing for Entra features and APIM tiers |
| Operational Excellence | Permissions as code, access reviews, tests for 401 and 403 |

## 12. Security, governance and cost
Never log whole tokens. Log `azp`, `oid`, `tid`, the decision and a correlation ID. Role changes apply only to **new** tokens, so plan for the remaining lifetime when removing access. For high-risk APIs consider Continuous Access Evaluation or sender-constrained tokens (mutual TLS, DPoP; check provider support).

## 13. Common pitfalls and anti-patterns
- Validating signature but not `aud`.
- Forwarding the incoming token to the next API.
- Treating "no `scp`" as "trusted service" without requiring a role.
- Using an ID token to call an API.
- Secrets in `appsettings.json` when a managed identity would work.
- Trusting an `X-User-Id` header from a caller.

## 14. Solution Architect decision lens
**Trade-off:** fewer audiences are easier to use and riskier to lose. **Ask:** Which callers are machines and which act for users? Which actions move money or delete data? Who approves a new grant? How fast must access be removed? **Checklist:** [ ] audience per API or domain [ ] scopes and roles named [ ] assignment required [ ] per-operation policy [ ] data-level check [ ] OBO or managed identity downstream [ ] 401/403 tests [ ] access matrix reviewed.

## 15. Glossary
- **Audience:** who the token is meant for; an API must refuse tokens made for others.
- **Issuer:** who made the token.
- **Scope:** the limits of a right: what a token or an assignment covers.
- **App role:** a role defined by your application, such as "Approver".
- **Delegated permission:** a right that an application uses on behalf of a signed-in user.
- **Application permission:** a right that an application has by itself, with no user.
- **Consent:** agreeing that an application may use certain rights.
- **Client credentials:** the way a service signs in as itself, with no user.
- **On-behalf-of (OBO):** an API exchanges the user's token for a new one, to call the next API for that user.
- **Token exchange:** giving one token and receiving another for a different target.
- **Managed identity:** an identity that Azure creates and looks after for your application, with no password to store.
- **JWKS:** the public keys that are used to check token signatures.
- **`.default`:** asks for all the permissions already granted to the application.
- **BFF (backend for frontend):** a small server made for one user interface; it also keeps tokens out of the browser.
- **PKCE (Proof Key for Code Exchange):** a one-time secret that protects the sign-in code from being stolen.

## 16. Self-check questions and an exercise
1. A token has the right signature but `aud` is another API. Response?
2. Which claim tells you a user is present?
3. Why can one Entra token not call two separate APIs?
4. Does pre-authorising a client stop other clients?
5. You remove a role. Why can the caller still succeed for a while?

**Exercise.** A reporting tool must read Orders and Inventory, and never write. Design the grants.

**Answers.** 1) 401. 2) `scp` for delegated access (an app-only token has `idtyp` = `app` when that claim is enabled). 3) A token has a single audience. 4) No, it only skips consent. 5) Already issued tokens remain valid until expiry. **Exercise:** read-only app roles on each API, assignment required, a managed identity or certificate, two cached tokens, gateway allow-list on both APIs, a test that expects 403 on writes.

## 17. Further reading
- Microsoft Learn: protected web API, verify scopes and app roles ([learn.microsoft.com/entra/identity-platform](https://learn.microsoft.com/entra/identity-platform))
- Microsoft Learn: Microsoft.Identity.Web authorization ([learn.microsoft.com/entra/msidweb](https://learn.microsoft.com/entra/msidweb))
- Microsoft Learn: API Management `validate-azure-ad-token` policy (verify)
- IETF [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) (JWT access tokens), [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) (token exchange), [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) (resource indicators)

## 18. Gaps identified and filled
**Also covered:** issuance step by step, audience format, scope and role design, .NET and gateway code, API-to-API flows, access models for one, some or all APIs, and a failure walkthrough. The code has not been compiled or run against a tenant; test it and check current package versions.

**See also:** [Protocols compared](14-Auth-Protocols-Compared.md) and [Microservices on App Service: Application Gateway, Front Door, APIM and service-to-service auth](../06%20Integration%20and%20Microservices/15-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md).

---
**Previous:** [Tokens: access, ID, refresh and silent authentication](12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) · **Next:** [Authentication protocols compared](14-Auth-Protocols-Compared.md) · [Learning path](../LEARNING-PATH.md)
