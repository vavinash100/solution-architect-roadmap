# 08 Platform engineering and internal developer platforms

**Step 108 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Explain platform engineering, golden paths and self-service.
- Design an internal developer platform (IDP) on Azure.
- Measure with DORA metrics and developer experience.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud 07 IaC](../01%20Cloud%20Architecture%20Foundations/07-Infrastructure-as-Code-Bicep-and-Terraform.md); [Cloud 08 CI/CD](../01%20Cloud%20Architecture%20Foundations/08-CI-CD-and-Deployment-Strategies.md); [Cloud 02 landing zones](../01%20Cloud%20Architecture%20Foundations/02-Azure-Landing-Zones-and-Governance.md).

## 4. Why
At scale, every team solving infrastructure, security and pipelines separately is slow and risky. Platforms provide paved roads with guardrails built in.

## 5. What it is
**Plain language.** A product built by a platform team that lets developers create environments, deploy and observe their apps with a few clicks or commands.
**Technical definition.** *IDP*: portal/CLI/APIs over templates, pipelines, policies and observability; *golden paths* (opinionated, supported routes); *team topologies* (platform team serves stream-aligned teams). *DORA metrics*: deployment frequency, lead time for changes, change failure rate, time to restore.

## 6. How it works
![Animated diagram: 6. How it works](../images/11-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[Developer] --> Portal[Portal / CLI: Backstage or similar] --> Tpl[Templates: repo + pipeline + IaC]
    Tpl --> Git[Git repo] --> CI[CI/CD] --> Env[Environments: Container Apps/AKS]
    Pol[Policy + landing zone guardrails] -.enforce.-> Env
    Env --> Obs[Observability + cost per team]
```

</details>
1. Discover developer pain (surveys, DORA).
2. Build thin golden paths (for example 'new web API on Container Apps').
3. Provide self-service environments with policy guardrails and cost tags.
4. Offer docs, catalogue and support; treat the platform as a product with a roadmap.
5. Measure adoption and outcomes.

## 7. Need and when to use it
Use when many teams duplicate effort or compliance needs consistency. **Avoid** for small organisations (a template repo and a pipeline suffice) or mandating a platform nobody wants.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Developer portal | Backstage on AKS or Container Apps; Windows 365 for developer desktops | Backstage | Backstage | Port, Cortex, Humanitec |
| Self-service environments | Bicep or Terraform templates run from a pipeline | Service Catalog | Infrastructure Manager (verify) | HCP Terraform, Crossplane |
| GitOps | Flux, Azure DevOps/GitHub | Argo CD, Flux | Config Sync, Argo CD | Argo CD |
| Policy | Azure Policy, Defender for Cloud | Config, SCPs | Org Policy | OPA/Gatekeeper, Kyverno |

Reuse your Git/CI platform and landing zone; add a portal only when the catalogue and templates prove their value.

## 9. How to use it (hands-on, Azure first)
> **Retirements, checked December 2026:** **Azure Deployment Environments retires on 22 February 2027.** Do not start new work on it. If you use it, inventory environments, catalogs, identities and role assignments, move provisioning to Bicep or ARM templates run by CI/CD workflows, and clean up before that date. No single replacement product is offered. **Microsoft Dev Box** has a separate retirement date of 18 September 2028. See [Microsoft's notice](https://learn.microsoft.com/azure/deployment-environments/maintenance-mode).

1. Choose one golden path (for example containerised API).
2. Create a template repository: app skeleton, Dockerfile, Bicep, pipeline with OIDC, observability defaults, `CODEOWNERS`.
3. Use a pipeline with approved Bicep or Terraform templates to create dev/test environments on demand with expiry (cost control).
4. Register services in a catalogue with owner, tier and runbook.
5. Track DORA metrics and survey developers quarterly.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    T1[Team A] & T2[Team B] --> GP[Golden path template]
    GP --> Pipe[Standard pipeline: tests, scans, deploy]
    Pipe --> LZ[Landing zone subscriptions with policies]
    Plat[Platform team] -.owns.-> GP & Pipe & LZ
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Standard, tested deployment and rollback paths. |
| Security | Guardrails by default; least-privilege identities for pipelines. |
| Cost Optimization | Auto-expiry of environments; cost visibility per team. |
| Operational Excellence | Core: consistency and automation. |
| Performance Efficiency | Faster feedback loops. |

## 12. Security, governance and cost
Platform is high-privilege infrastructure: protect pipeline identities, templates and the portal; review changes to templates.

## 13. Common pitfalls and anti-patterns
- Platform built without user research.
- Forcing one path for all needs.
- Ticket-based 'platform' with no self-service.
- No product ownership or support.

## 14. Solution Architect decision lens
**Trade-offs:** standardisation vs team autonomy. **Stakeholder questions:** How many teams? Which pains cost most? Who funds the platform team? **Checklist:** [ ] golden paths [ ] self-service [ ] guardrails [ ] metrics [ ] product owner.

## 15. Glossary
- IDP; golden path; platform team; DORA; Backstage; GitOps; self-service; developer experience.

## 16. Self-check questions and an exercise
1. What is a golden path?
2. Name the four DORA metrics.
3. Why treat the platform as a product?

**Exercise.** Write the vision and first three capabilities for a platform team.

**Answers.** 1) A supported, opinionated route that makes the right way the easy way. 2) Deployment frequency, lead time, change failure rate, time to restore. 3) Users have choices; adoption depends on usefulness and support. Exercise: e.g. create service from template, ephemeral environments, standard observability.

## 17. Further reading
- Team Topologies (book)
- DORA research (dora.dev, verify)
- backstage.io docs

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Stage 7 checkpoint.** Take one service from commit to a canary release, with scanning, tests and a rollback you have tried.

**Previous:** [Secure SDLC (SSDLC) and NIST SSDF](../10%20DevSecOps/08-Secure-SDLC-and-NIST-SSDF.md) · **Next:** [Data platform and analytics architecture](01-Data-Platform-and-Analytics-Architecture.md) · [Learning path](../LEARNING-PATH.md)
