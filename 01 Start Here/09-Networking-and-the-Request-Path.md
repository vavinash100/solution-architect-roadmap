# 09 Networking and the request path

**Step 9 of 218** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 3 h


> Information reflects December 2026 (names checked where marked, otherwise June 2026). Azure first.

## 1. Title and learning goals
You will be able to:
- Follow a request from the browser through DNS, TLS, the edge, the load balancer and the application.
- Say what a CDN, a reverse proxy and a load balancer each do, and where each can fail.
- Diagnose a failing request one layer at a time and set safe timeouts.

## 2. Level path
- **Novice:** sections 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Scalability and load balancing](08-Scalability-and-Load-Balancing.md).

## 4. Why
Understand what happens before your handler runs. Many "application" outages are really DNS caching, expired certificates, proxy timeouts or blocked ports. Without a layered view, teams debug code that was never reached.

## 5. What it is
**Plain language.** Before your code runs, the client looks up an address, builds a secure connection and passes through edge servers.
**Analogy.** Sending a parcel: look up the address (DNS), seal the box and verify the recipient (TLS), drop at a local depot (CDN/edge), a sorting centre picks the truck (load balancer), delivery (app).
**Technical definition.** DNS maps names to records (A, AAAA, CNAME). TLS authenticates the server and encrypts the connection. HTTP/1.1 and HTTP/2 commonly run over TCP; HTTP/3 uses QUIC over UDP with integrated TLS.

## 6. How it works
- **Resolve a name first.** Answers are cached; the DNS time to live (TTL) controls freshness, so a routing change is not instantly global. Draw name resolution separately from the HTTP path.
- **Protect the connection with TLS.** Validate the certificate and encrypt between TLS endpoints. A proxy may terminate TLS, so protect proxy-to-origin explicitly too.
- **Know each edge job.** A CDN serves eligible cached content near users and forwards misses to the origin. A reverse proxy routes by path and applies limits. A load balancer chooses a backend. One managed product may do several, but each has its own policy and failure modes.
- **Reuse connections and bound waiting.** Reuse avoids repeated setup; pools limit costly concurrent connections. Use an end-to-end deadline with shorter dependency timeouts so abandoned work stops. Connection, TLS and response timeouts cover different phases.
- **Diagnose one layer at a time.** Separate DNS errors, connection failures, certificate errors and application responses. Measure from real user regions. A timeout means the outcome may be unknown, so retry writes only with a safe retry contract.

![Animated diagram: 6. How it works](../images/01-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    DNS[DNS resolver: address lookup] -.query/answer.-> B[Browser]
    B -->|HTTPS| E[Edge / CDN: TLS endpoint]
    E -->|re-encrypted to origin| L[Load balancer]
    L --> A[App]
```

</details>
*DNS provides an address; application requests then follow the HTTPS path.*

## 7. Need and when to use it
**Use** this model for every design review and incident triage. **Do not** assume the edge is "just networking": its caching, TLS and timeout settings change application behaviour.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Public DNS | Azure DNS | Route 53 | Cloud DNS | Cloudflare DNS, PowerDNS |
| Private DNS | Azure Private DNS Zones / DNS Private Resolver | Route 53 private hosted zones | Cloud DNS private zones | CoreDNS |
| Global edge/CDN + WAF | Azure Front Door (Standard/Premium) | CloudFront + AWS WAF | Cloud CDN + Cloud Armor | Cloudflare, Fastly |
| Regional L7 + WAF | Application Gateway (WAF v2) | ALB + AWS WAF | Regional Application LB + Cloud Armor | NGINX + ModSecurity |
| Private connectivity to PaaS | Private Link / private endpoints | AWS PrivateLink | Private Service Connect | n/a |
| Certificates | Key Vault certificates, Front Door managed certs | AWS Certificate Manager | Certificate Manager | Let's Encrypt, cert-manager |

Azure CDN classic offerings have been moving toward Front Door; **verify** the current status of any "Azure CDN" SKU before choosing one.
**Choose Azure when** you need Entra-integrated private endpoints and Front Door in one tenant; **AWS** for CloudFront-heavy media delivery; **GCP** for a single global anycast load balancer.

## 9. How to use it (hands-on, Azure first)
1. **Create a DNS zone and record.**
```bash
az network dns zone create -g rg-demo-weu -n example.com
az network dns record-set a add-record -g rg-demo-weu -z example.com -n www -a 203.0.113.10
```
2. **Check resolution and TTL** from your machine: `nslookup www.example.com` or `dig +noall +answer www.example.com`.
3. **Create a Front Door profile** in the portal (Standard/Premium), add the origin group with a health probe, enable the managed certificate for your custom domain.
4. **Verify TLS to the origin:** set the origin to HTTPS only, and match the host header to the certificate name.
5. **Trace by layer:**
```bash
curl -v --resolve www.example.com:443:203.0.113.10 https://www.example.com/healthz
curl -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" -o /dev/null -s https://www.example.com/
```
6. **Set timeouts:** edge idle/origin response timeout slightly above the app deadline; app deadline above its dependency timeouts.
- AWS: Route 53 + CloudFront + ALB. GCP: Cloud DNS + global Application Load Balancer.

## 10. Architecture patterns and a reference scenario
**Scenario.** Ticketing site with global users, private backend.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[User] --> D[Azure DNS]
    U --> FD[Front Door + WAF + cache]
    FD -->|Private Link| ILB[Internal load balancer]
    ILB --> APP[App subnet]
    APP -->|private endpoint| SQL[(Azure SQL)]
```

</details>
*Public edge, private origin and private data path.*

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multiple edge locations, health probes, low DNS TTL for failover plans. |
| Security | TLS everywhere, WAF at the edge, private endpoints for origins. |
| Cost optimization | Cache hit ratio lowers origin load and egress. |
| Performance efficiency | CDN, connection reuse, HTTP/2 or HTTP/3 cut latency. |
| Operational excellence | Per-layer telemetry shortens triage. |

## 12. Security, governance and cost
- Enforce HTTPS only and modern TLS versions; automate certificate renewal (expired certificates are a common outage).
- Use NSGs and private endpoints; do not expose databases publicly.
- RBAC on DNS zones: only platform owners edit records (prevents takeover via dangling records).
- Cost drivers: egress, edge requests, WAF rules, certificates. **Tip:** raise cache hit ratio first. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Raising TTL right before a planned cutover (or leaving it high).
- Terminating TLS at the edge and sending plain HTTP over the network to the origin.
- Timeout stack where the edge times out before the app, creating retries and duplicate work.
- Dangling DNS records pointing at deleted resources.
- Caching private (per-user) responses at a shared edge.

## 14. Solution Architect decision lens
**Trade-offs:** edge caching speed vs freshness; managed edge simplicity vs vendor lock-in; low TTL agility vs more DNS queries.
**Ask:** Where are the users? Which content is cacheable? What compliance rules affect where TLS terminates? Who owns DNS and certificates?
**Checklist:**
- [ ] DNS owner and TTL plan.
- [ ] TLS version and certificate renewal automated.
- [ ] Edge vs origin responsibilities written down.
- [ ] Timeouts nested correctly.
- [ ] Per-layer monitoring in place.

## 15. Glossary
- **DNS:** the system that maps names to addresses. **TTL:** how long an answer may be cached.
- **TLS:** protocol that authenticates and encrypts a connection.
- **CDN (content delivery network):** edge servers that cache content.
- **Reverse proxy:** accepts client requests and forwards them to backends.
- **QUIC:** UDP-based transport used by HTTP/3.
- **Origin:** the server behind the edge that owns the content.
- **WAF (web application firewall):** filters malicious HTTP traffic.

## 16. Self-check questions and an exercise
1. Why is a DNS change not instant everywhere?
2. What risk appears if TLS ends at the edge and the origin link is plain HTTP?
3. Which timeout should be longest: edge, app or database?
4. How do you tell a DNS failure from a certificate failure?

**Exercise.** A user in Mumbai reports 8-second loads. List the layers you would measure.

**Answers.** 1) Resolvers cache answers until TTL expires. 2) Traffic is readable on the internal path. 3) Edge > app deadline > database. 4) DNS fails before connecting; a certificate error occurs during the TLS handshake. Exercise: DNS lookup, TCP connect, TLS, time to first byte, edge cache status, origin latency, and the path from a Mumbai probe.

## 17. Further reading
- Microsoft Learn: [Azure Front Door overview](https://learn.microsoft.com/azure/frontdoor/front-door-overview) (verify URL).
- Microsoft Learn: [Azure DNS overview](https://learn.microsoft.com/azure/dns/dns-overview) (verify).
- AWS: [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/) (verify).
- Google Cloud: [Cloud CDN docs](https://docs.cloud.google.com/cdn/docs) (verify).
- MDN: HTTP overview ([developer.mozilla.org/docs/Web/HTTP](https://developer.mozilla.org/docs/Web/HTTP)).

## 18. Gaps identified and filled
**Also covered:** Cloud mapping; DNS/curl commands; private-origin scenario; certificate and DNS takeover risks; pillars; exercises.
**Verify:** Azure CDN SKU status; Front Door tier features.

---
**Previous:** [Scalability and load balancing](08-Scalability-and-Load-Balancing.md) · **Next:** [Resources, URLs, HTTP methods](10-Resources-URLs-and-HTTP-Methods.md) · [Learning path](../LEARNING-PATH.md)
