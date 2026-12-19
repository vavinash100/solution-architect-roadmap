# 06 MCP security

> Information reflects December 2026. Source: MCP security card. Microsoft's MCP security guide (2026-07-28 edition) lists risk areas such as command injection, insufficient authentication and authorisation, and context injection/over-sharing; consult it for the full taxonomy.

## 1. Title and learning goals
- Identify the main MCP threats.
- Apply authentication, authorisation, consent and sandboxing.
- Govern third-party servers.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01–05 MCP documents](README.md); [AI Security 06 and 07](../15%20AI%20Security/06-OWASP-LLM-Top-10-and-Prompt-Injection.md); [Auth And Security 03](../07%20Auth%20And%20Security/03-OAuth2-OIDC-and-Access-Control.md).

## 4. Why
[From source] MCP connects models to real systems; each server is code that can read data and act. **[Added]** Untrusted tool descriptions and results are prompt-injection channels.

## 5. What it is
**Plain language.** Making sure only the right people and agents can use the right tools, and that bad tools or bad content cannot take over the agent.
**Technical definition.** Controls across authentication (OAuth 2.x for remote servers), authorisation (per tool, per user), consent, input validation, isolation and supply-chain governance.

## 6. How it works
Threats and controls:
| Threat | Example | Control |
|---|---|---|
| Insufficient authentication | Open remote server | OAuth with PKCE; validate tokens on every request |
| Confused deputy / over-privilege | Server uses an admin key for all users | Delegated user tokens; per-tool scopes |
| Command / SQL injection | Tool builds shell from arguments | Schema validation, parameterisation, no shell |
| Tool poisoning | Malicious instructions in tool description | Review/pin descriptions; allow-list servers |
| Indirect prompt injection | Tool result contains instructions | Treat results as data; spotlighting; approvals |
| Rug pull | Server changes tools after approval | Version pinning, re-approval on change |
| Context over-sharing | Server returns too much data | Minimal results, field filtering |
| Local server risk | stdio server runs with user rights | Sandbox/container, least file access |
| Token passthrough | Forwarding client token to other APIs | Never pass through; exchange for audience-specific tokens |
Remote servers: authorisation follows OAuth 2.1-style flows; servers act as OAuth resource servers (check current authorisation spec). Do not accept opaque state handles as authentication.

![Animated diagram: 6. How it works](../images/16-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> H[Host: consent UI] -->|OAuth token, audience=server| S[MCP server]
    S -->|OBO token, audience=API| API[Backend API]
    S --> V[Validate input + authorise per tool]
    H -.allow-list.-> Cat[Approved server catalogue]
```

</details>

## 7. Need and when to use it
Every MCP deployment, especially remote and third-party servers.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Gateway auth and policy | APIM (Entra ID validate-jwt, rate limits, IP filtering) | API Gateway/AgentCore (verify) | Apigee | Envoy, Kong |
| Registry and governance | API Center | n/a (verify) | n/a (verify) | internal catalogue |
| Sandbox | Container Apps, Dev Containers | Firecracker/Lambda | gVisor/Cloud Run | Docker, gVisor |
| Detection | Defender for Cloud, Sentinel | GuardDuty | SCC | Falco |

## 9. How to use it (hands-on, Azure first)
1. Remote server: protect with Entra ID in APIM (`validate-jwt`, audience = server), rate limit by user.
2. Use on-behalf-of to call backend APIs with the user's identity.
3. Keep a signed allow-list of servers (name, version, hash) in the host config; require review for changes.
4. Run local servers in containers with read-only mounts.
5. Log tool name, arguments (redacted), user, result size; alert on anomalies.
6. Test with injection payloads in tool results and descriptions.
- AWS/GCP: equivalent identity and gateway controls.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/16-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Host --> APIM[APIM: JWT, limits, IP filter] --> MCP[MCP server: validate + authorise]
    MCP -->|OBO| API[Backend]
    APIM --> Sentinel[Sentinel: anomaly alerts]
    Reg[API Center: approved servers] -.governs.-> Host
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Rate limits and timeouts. |
| Security | Core. |
| Cost | Abuse caps. |
| Operations | Catalogue, change control, logs. |
| Performance | Gateway checks are lightweight. |

## 12. Security, governance and cost
Server onboarding review; owner per server; periodic re-review; incident playbook (disable server, rotate credentials, review logs).

## 13. Common pitfalls and anti-patterns
- Installing community servers without review.
- Auto-approving all tool calls.
- Shared service account for every user.
- Passing client tokens through to downstream APIs.
- Ignoring descriptions as an attack vector.

## 14. Solution Architect decision lens
**Trade-offs:** speed of adoption vs control; consent friction vs safety. **Ask:** What can each tool do at worst? Who owns each server? **Checklist:** [ ] auth on every request [ ] delegated identity [ ] allow-list [ ] sandbox [ ] logging [ ] re-approval on change.

## 15. Glossary
Confused deputy; tool poisoning; rug pull; token passthrough; OBO; consent; allow-list; sandbox; resource server.

## 16. Self-check questions and an exercise
1. What is a rug pull?
2. Why avoid token passthrough?
3. Which two places can carry injected instructions?
**Exercise.** Write an onboarding checklist for a third-party MCP server.
**Answers.** 1) A server changing behaviour after approval. 2) It breaks audience restrictions and accountability. 3) Tool descriptions and tool results. Exercise: owner, source review, permissions, network egress, sandbox, version pin, logging, test with injections, approval record.

## 17. Further reading
- microsoft.github.io/mcp-azure-security-guide (checked).
- MCP specification: authorization and security best practices (verify path).
- OWASP LLM Top 10 and Agentic Top 10 (genai.owasp.org).

## 18. Gaps identified and filled
**[From source]** Security card. **[Added]** Threat table, token handling, governance.
