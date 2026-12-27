# 07 CI/CD and deployment strategies

**Step 18 of 204** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 3 h


> Information reflects December 2026. Pair with [Secure pipeline and tooling](../07%20Containers%20Delivery%20and%20DevSecOps/09-Secure-Pipeline-and-Tooling.md).

## 1. Title and learning goals
- Describe a CI/CD pipeline and environments.
- Compare rolling, blue-green, canary and feature flags.
- Use OIDC from GitHub Actions to Azure.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[IaC](06-Infrastructure-as-Code-Bicep-and-Terraform.md).

## 4. Why
Frequent small releases reduce risk; manual deployments are slow and error-prone.

## 5. What it is
**Plain language.** Automatic building, testing and releasing.
**Technical definition.** *CI*: build and test each commit. *CD*: deliver (or deploy) automatically through environments with gates.

## 6. How it works
1. Commit → build → unit tests → security scans.
2. Publish immutable artefact (container image with digest).
3. Deploy to dev → test → prod, with approvals as needed.
4. Release strategy: *rolling* (replace gradually), *blue-green* (switch traffic), *canary* (small percentage first), *feature flags* (separate deploy from release).
5. Rollback plan; database migrations backward-compatible (expand/contract).

![Animated diagram: 6. How it works](../images/02-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Commit] --> B[Build + test + scan] --> A[(Artefact registry)] --> D1[Dev] --> D2[Staging] --> Gate{Approval} --> P[Prod: canary → full]
    P -->|metrics bad| RB[Rollback]
```

</details>

### In short: Managed DevOps Pools
Build agents need patching, scaling and private network access. **Managed DevOps Pools** let Azure run agents for Azure DevOps inside your network settings, so that you do not maintain virtual machines yourself. Use Microsoft-hosted agents when builds need no private access, and self-hosted agents only for special hardware or software.

## 7. Need and when to use it
Always. Canary/blue-green for high-risk or high-traffic services.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Pipelines | GitHub Actions, Azure DevOps Pipelines | CodePipeline | Cloud Build | GitLab CI, Jenkins |
| Registry | Azure Container Registry | ECR | Artifact Registry | Harbor |
| Progressive delivery | Container Apps revisions, App Service slots | CodeDeploy | Cloud Deploy | Argo Rollouts, Flagger |
| Feature flags | Azure App Configuration | AppConfig | Firebase Remote Config | LaunchDarkly |

## 9. How to use it (hands-on, Azure first)
1. Create an Entra app registration with a federated credential for your repo (no client secret).
2. Grant it Contributor on the target resource group only.
3. Workflow sketch:
```yaml
on: { push: { branches: [main] } }
permissions: { id-token: write, contents: read }
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: azure/login@v3
        with: { client-id: ${{ vars.AZURE_CLIENT_ID }}, tenant-id: ${{ vars.AZURE_TENANT_ID }}, subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }} }
      - run: az deployment group create -g rg-app -f main.bicep
```
Action versions change often (verify). Use environment protection rules for approval.
- AWS: OIDC role assumption. GCP: Workload Identity Federation.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> FD[Front Door weighted routing] -->|95%| Stable[Revision v1]
    FD -->|5%| Canary[Revision v2]
    Canary --> Mon[Metrics + alerts] -->|auto promote or rollback| FD
```

</details>

### Worked failure walkthroughs: a release goes wrong

**Scenario 1: a canary release raises the error rate.**
1. The new version (v2) is deployed to 5% of traffic while 95% stays on v1.
2. Monitoring compares v2 with v1 for 10 minutes: HTTP 5xx rate, p95 latency, a business metric such as checkout success.
3. v2 shows 4% errors against 0.2% for v1. The **automated gate** fails.
4. **Rollback:** route 100% back to v1 (change the traffic weight, or swap the slot back). Users saw errors for at most 5% of requests for a few minutes.
5. Afterwards: keep v2 out of production, reproduce in staging, fix, redeploy.

**Scenario 2: a blue-green swap and the database.** Green (v2) is ready and you swap traffic. Then you notice v2 needs a database column that v1 does not know about, or the migration dropped a column v1 still uses. Rolling traffic back is easy; rolling the database back is not. **Rule: expand, then contract.** Release 1 adds the new column (v1 ignores it); release 2 starts using it; only a later release removes the old column once nothing reads it. Every schema change must be compatible with the version before and after it.

**Scenario 3: the pipeline itself fails.**
- A step fails after deploying to staging: the pipeline stops, production is untouched; fix and re-run.
- Deployment succeeds but the **health check fails**: the release should not move traffic (a slot swap should be blocked until the warm-up probe passes).
- A flaky test blocks every release: quarantine it, fix it within a deadline; do not teach people to click "re-run until green".

**Scenario 4: a bad release was missed and found hours later.** Roll back first, investigate second. Keep the previous artefact versions available and have a one-command or one-click rollback that has been practised.

![Animated diagram: Animated diagram: canary with automatic rollback](../images/02-07-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant D as Pipeline
    participant R as Traffic router
    participant V1 as v1 stable
    participant V2 as v2 canary
    participant M as Monitoring
    D->>V2: deploy v2
    D->>R: send 5 percent to v2
    R->>V1: 95 percent of requests
    R->>V2: 5 percent of requests
    M->>D: v2 error rate 4 percent, v1 0.2 percent
    D->>R: gate failed: 100 percent back to v1
    D->>V2: remove v2
```

</details>

| Strategy | Rollback speed | Main risk | Use when |
|---|---|---|---|
| Rolling | Medium: redeploy previous version gradually | Mixed versions run together | Stateless services, backwards-compatible changes |
| Blue-green | Fast: switch back | Double capacity cost; database compatibility | Need instant rollback |
| Canary | Fast: weight to 0 | Needs good metrics and traffic | Risky changes, large user base |
| Feature flag | Instant: turn the flag off | Flag debt, untested combinations | Decouple deploy from release |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Safe rollbacks, canaries. |
| Security | OIDC, signed artefacts, scans. |
| Cost | Ephemeral test environments. |
| Operations | Core. |
| Performance | Load tests before release. |

## 12. Security, governance and cost
Least privilege pipeline identities; protected branches; pinned action versions; audit trail.

## 13. Common pitfalls and anti-patterns
- Long-lived secrets in pipelines.
- Different artefacts per environment.
- Non-reversible database migrations.
- No post-deploy verification.

## 14. Solution Architect decision lens
**Trade-offs:** speed vs gates. **Ask:** Release frequency? Compliance approvals? **Checklist:** [ ] immutable artefacts [ ] OIDC [ ] strategy chosen [ ] rollback tested [ ] migrations safe.

## 15. Glossary
- **CI:** continuous integration: every change is built and tested automatically.
- **CD:** continuous delivery: every good change can be released automatically.
- **Artefact:** the built package that is released.
- **Canary:** giving a new version to a small share of users first.
- **Blue-green:** two full environments: switch traffic from the old one to the new one.
- **Feature flag:** a switch that turns a feature on or off without a release.
- **Rollback:** going back to the last good version.
- **Expand/contract:** add the new structure first, move over, and remove the old one later.
- **OIDC:** OpenID Connect: the standard for signing people in, built on OAuth 2.0.

## 16. Self-check questions and an exercise
1. Why not store cloud secrets in CI?
2. Canary vs blue-green?
3. What is expand/contract?
**Exercise.** Design a rollout for a payments API.
**Answers.** 1) Leakage risk; use federated identity. 2) Gradual percentage vs full switch. 3) Add new schema first, remove old later. Exercise: canary 1%→10%→100% with error-rate gates.

## 17. Further reading
- Microsoft Learn: [GitHub Actions for Azure](https://learn.microsoft.com/azure/developer/github/github-actions); Azure DevOps docs (verify).

## 18. Gaps identified and filled

**See also:** [Deployment strategies in depth](../07%20Containers%20Delivery%20and%20DevSecOps/07-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) for recreate, A/B, shadow, rings, feature flags and worked examples.

---
**Previous:** [IaC: Bicep and Terraform](06-Infrastructure-as-Code-Bicep-and-Terraform.md) · **Next:** [Cost management and FinOps](08-Cost-Management-and-FinOps.md) · [Learning path](../LEARNING-PATH.md)
