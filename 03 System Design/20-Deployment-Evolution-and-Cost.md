# 20 Deployment, evolution and cost

**Step 43 of 204** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first. Check current pricing; none is quoted here.

## 1. Title and learning goals
You will be able to:
- Choose a safe release strategy (rolling, blue/green, canary, feature flags).
- Evolve schemas without downtime (expand/contract).
- Estimate and control cloud cost as part of design.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Observability](17-Observability-and-SLOs.md), [Scalability](../01%20Start%20Here/08-Scalability-and-Load-Balancing.md).

## 4. Why
Designs live for years; deployments and changes are how they evolve or fail. Many outages are self-inflicted by changes; unplanned cost is a failure mode too.

## 5. What it is
**Plain language.** Deployment strategy decides how new code reaches users; evolution is how you change without breaking; cost design keeps the bill predictable.
**Analogy.** Changing a plane's engine in flight, one engine at a time, with a spare ready.
**Technical definition.** *Rolling*: replace instances gradually. *Blue/green*: switch traffic between two full environments. *Canary*: expose a small slice first. *Feature flag*: toggle behaviour at runtime. *Expand/contract*: add new schema, migrate, then remove old.

## 6. How it works
1. Build once, promote the same artefact through environments.
2. Deploy with a strategy matched to risk; automate rollback on SLO breach.
3. Database changes in steps: expand (add nullable column) → deploy code writing both → backfill → switch reads → contract (drop old).
4. Tag resources (owner, environment, cost centre); set budgets and alerts.
5. Review cost per transaction; right-size; use reservations for steady load.

![Animated diagram: 6. How it works](../images/03-20-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Git --> CI[CI: build, test, scan] --> Art[(Artifact registry)]
    Art --> Stg[Staging] --> Can[Canary 5%] --> Full[100%]
    Can -.SLO breach.-> RB[Auto rollback]
```

</details>
*Same artefact, progressive exposure, automated retreat.*

## 7. Need and when to use it
**Canary/blue-green** for user-facing, high-impact services. **Rolling** for stateless low-risk services. **Feature flags** to decouple deploy from release.
**Do not** run schema changes that break the old code version during a rolling deploy.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| CI/CD | GitHub Actions, Azure Pipelines | CodePipeline, CodeBuild | Cloud Build, Cloud Deploy | GitLab CI, Jenkins, Argo CD |
| Traffic splitting | Container Apps revisions, App Service deployment slots, Front Door | CodeDeploy, ALB weighted | Cloud Run traffic split | Argo Rollouts, Flagger |
| Feature flags | Azure App Configuration feature management | AppConfig | Firebase Remote Config (verify fit) | LaunchDarkly, Unleash |
| Cost tools | Microsoft Cost Management, Budgets, Advisor | Cost Explorer, Budgets | Cloud Billing, Budgets | Infracost, OpenCost |
| IaC | Bicep, Terraform | CloudFormation, CDK, Terraform | Deployment Manager (verify), Terraform | Pulumi |

## 9. How to use it (hands-on, Azure first)
1. Deployment slot swap (App Service):
```bash
az webapp deployment slot create -g rg-demo-weu -n app-demo --slot staging
az webapp deployment slot swap -g rg-demo-weu -n app-demo --slot staging --target-slot production
```
2. Container Apps canary: set revision mode to multiple, then
`az containerapp ingress traffic set -g rg-demo-weu -n ca-orders --revision-weight ca-orders--v2=5 ca-orders--v1=95`.
3. GitHub Actions deploy gate with an SLO check step (query Application Insights before promotion).
4. Budget alert:
```bash
az consumption budget create --budget-name monthly-app --amount <amount> --category cost \
  --time-grain monthly --start-date 2027-01-01 --end-date 2027-12-31 --resource-group rg-demo-weu
```
(verify flags; amount is a placeholder).
5. Tag policy: require `owner` and `env` tags (Azure Policy).
- AWS: CodeDeploy blue/green. GCP: Cloud Deploy pipelines.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-20-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Dev --> GH[GitHub Actions]
    GH --> ACR[(Container registry)]
    ACR --> CAv2[Container Apps revision v2: 5%]
    ACR --> CAv1[Revision v1: 95%]
    CAv2 --> AI[(App Insights)]
    AI -->|SLO check| GH
```

</details>
*Promotion is data-driven.*

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Safer releases; rollback. |
| Security | Signed artefacts, scans, least-privilege deploy identities. |
| Cost optimization | Core: budgets, tags, right-sizing, reservations. |
| Operational excellence | Core: automation, IaC, runbooks. |
| Performance efficiency | Evaluate canary performance before full rollout. |

## 12. Security, governance and cost
- Use OIDC federation from GitHub to Azure (no stored credentials).
- Protect production environments with approvals.
- Cost drivers: compute hours, data egress, logs, idle environments. **Tip:** schedule non-production shutdowns; review monthly. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Big-bang releases.
- Breaking schema changes during rolling deploys.
- Manual portal changes (drift).
- No tags, so cost has no owner.
- Canary without metrics to judge it.

## 14. Solution Architect decision lens
**Trade-offs:** release speed vs safety; duplicate environments (cost) vs rollback speed.
**Ask:** Release frequency? Tolerance for partial rollouts? Data migration size? Budget owner?
**Checklist:**
- [ ] Single artefact promoted.
- [ ] Rollback tested.
- [ ] Expand/contract for DB changes.
- [ ] IaC in repo; drift detection.
- [ ] Budgets and tags in place.

## 15. Glossary
- **Rolling / blue-green / canary.** **Feature flag.** **Expand/contract.**
- **IaC (infrastructure as code).** **Drift.**
- **FinOps:** practice of managing cloud cost.
- **Reservation / savings plan:** commitment discounts.

## 16. Self-check questions and an exercise
1. Why must old and new code both work with the schema during a rolling update?
2. Canary vs blue/green?
3. What gives cost an owner?
4. Why deploy and release separately?

**Exercise.** Plan the safe rename of a database column.

**Answers.** 1) Instances of both versions run at once. 2) Canary exposes a slice; blue/green switches entire environments. 3) Tags and budgets with an accountable person. 4) Flags let you deploy dormant code and enable it gradually. Exercise: add new column, dual-write, backfill, switch reads, stop writing old, drop later.

## 17. Further reading
- Microsoft Learn: [Safe deployment practices](https://learn.microsoft.com/azure/well-architected/operational-excellence/safe-deployments); [Cost Management docs](https://learn.microsoft.com/azure/cost-management-billing/) (verify).
- Martin Fowler: [Expand-contract / Parallel change](https://martinfowler.com/bliki/ParallelChange.html) (verify).
- FinOps Foundation ([finops.org](https://finops.org)).

## 18. Gaps identified and filled
**Also covered:** Expand/contract, OIDC federation, budgets, tooling map.
**Verify:** CLI flags; Deployment Manager status.

---
**Previous:** [Incident management and post-incident review](19-Incident-Management-and-Post-Incident-Review.md) · **Next:** [Ticketing capstone](21-Ticketing-Capstone.md) · [Learning path](../LEARNING-PATH.md)
