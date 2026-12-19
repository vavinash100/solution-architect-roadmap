# 08 CI/CD and deployment strategies

> Information reflects December 2026. **[Added]** topic. Pair with [DevSecOps 02](../10%20DevSecOps/02-Secure-Pipeline-and-Tooling.md).

## 1. Title and learning goals
- Describe a CI/CD pipeline and environments.
- Compare rolling, blue-green, canary and feature flags.
- Use OIDC from GitHub Actions to Azure.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[07 IaC](07-Infrastructure-as-Code-Bicep-and-Terraform.md).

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

![Animated diagram: 6. How it works](../images/01-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Commit] --> B[Build + test + scan] --> A[(Artefact registry)] --> D1[Dev] --> D2[Staging] --> Gate{Approval} --> P[Prod: canary → full]
    P -->|metrics bad| RB[Rollback]
```

</details>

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
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with: { client-id: ${{ vars.AZURE_CLIENT_ID }}, tenant-id: ${{ vars.AZURE_TENANT_ID }}, subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }} }
      - run: az deployment group create -g rg-app -f main.bicep
```
Action versions change often (verify). Use environment protection rules for approval.
- AWS: OIDC role assumption. GCP: Workload Identity Federation.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> FD[Front Door weighted routing] -->|95%| Stable[Revision v1]
    FD -->|5%| Canary[Revision v2]
    Canary --> Mon[Metrics + alerts] -->|auto promote or rollback| FD
```

</details>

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
CI; CD; artefact; canary; blue-green; feature flag; rollback; expand/contract; OIDC.

## 16. Self-check questions and an exercise
1. Why not store cloud secrets in CI?
2. Canary vs blue-green?
3. What is expand/contract?
**Exercise.** Design a rollout for a payments API.
**Answers.** 1) Leakage risk; use federated identity. 2) Gradual percentage vs full switch. 3) Add new schema first, remove old later. Exercise: canary 1%→10%→100% with error-rate gates.

## 17. Further reading
- Microsoft Learn: GitHub Actions for Azure; Azure DevOps docs (verify).

## 18. Gaps identified and filled
**[Added]** Whole document.


**See also:** [Deployment strategies in depth](19-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) for recreate, A/B, shadow, rings, feature flags and worked examples.
