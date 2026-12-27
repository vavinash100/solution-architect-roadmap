# 09 Secure pipeline and tooling map

**Step 99 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026. GitHub Actions + Azure first.

## 1. Title and learning goals
- Map each security tool to a pipeline stage.
- Build a GitHub Actions pipeline with scans and gates.
- Sign and verify artefacts.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Foundations](08-DevSecOps-Foundations.md).

## 4. Why
Tools only help when wired into a repeatable flow with clear pass/fail. Pin and least-privilege your CI itself; it is an attack target.

## 5. What it is
**Plain language.** One automated path from commit to production with security checks at each stop.
**Technical definition.** A pipeline running secret scan, SAST, SCA, IaC/container scan, build, sign, DAST and deploy, with quality gates.

## 6. How it works
| Stage | Check | Example tools |
|---|---|---|
| Pre-commit | Secrets | gitleaks |
| Pull request | SAST, SCA, IaC | CodeQL, Semgrep, Dependabot, Trivy, Checkov |
| Build | SBOM, container scan, sign | Syft, Trivy, cosign |
| Test | DAST | OWASP ZAP |
| Deploy | Policy admission | Azure Policy, Gatekeeper/Kyverno |
| Run | Detection | Defender for Cloud, Falco |

![Animated diagram: 6. How it works](../images/07-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Commit] --> S[Secrets] --> A[SAST + SCA + IaC] --> B[Build + SBOM + sign] --> D[DAST on staging] --> G{Gate} --> P[Deploy]
```

</details>

## 7. Need and when to use it
Every repository deployed to production. Tune: fast checks on PRs, slow scans nightly.

## 8. Alternatives comparison
| Capability | Azure / GitHub | AWS | GCP | Other |
|---|---|---|---|---|
| Pipeline | GitHub Actions, Azure Pipelines | CodeBuild | Cloud Build | GitLab CI |
| Registry + scan | ACR + Defender for Containers | ECR scanning | Artifact Registry + Artifact Analysis | Harbor + Trivy |
| Signing | Notation / cosign with Key Vault | AWS Signer | Binary Authorization | cosign, Sigstore |
| Admission control | Azure Policy for AKS | OPA Gatekeeper | Binary Authorization | Kyverno |

## 9. How to use it (hands-on, Azure first)
```yaml
name: ci
on: [push, pull_request]          # source had a typo: "pusb"
permissions: { contents: read, security-events: write, id-token: write }
jobs:
  secure-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - name: Secret scan
        uses: gitleaks/gitleaks-action@v3        # check licence terms for organisations
      - name: CodeQL init
        uses: github/codeql-action/init@v4
        with: { languages: csharp }
      - name: Build
        run: dotnet build --configuration Release
      - name: CodeQL analyze
        uses: github/codeql-action/analyze@v4
      - name: Dependency scan
        run: trivy fs --exit-code 1 --severity HIGH,CRITICAL .
      - uses: azure/login@v3        # OIDC, no stored secret
        with: { client-id: ${{ vars.AZURE_CLIENT_ID }}, tenant-id: ${{ vars.AZURE_TENANT_ID }}, subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }} }
```
Pin actions to commit SHAs for production; verify current action versions. Use OIDC federation with a federated credential on an Entra app.
- AWS: CodeBuild buildspec with `aws-actions/configure-aws-credentials` OIDC. GCP: Workload Identity Federation.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    GH[GitHub Actions] -->|OIDC| Entra --> ACR[(ACR)]
    GH --> Scan[CodeQL, Trivy]
    ACR -->|Notation signature| AKS
    AKS -->|Policy: only signed images| Run[Pods]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Reproducible builds. |
| Security | Supply-chain integrity. |
| Cost | Parallelise; cache. |
| Operations | Central templates (reusable workflows). |
| Performance | Fast PR checks. |

## 12. Security, governance and cost
Least-privilege `GITHUB_TOKEN`; protected environments with approvals; avoid third-party actions without pinning; audit workflow changes.

## 13. Common pitfalls and anti-patterns
- Long-lived cloud credentials in CI secrets.
- Unpinned third-party actions.
- Scans that never fail or always fail.
- No SBOM or signature.
- Running untrusted PR code with secrets.

## 14. Solution Architect decision lens
**Trade-offs:** gate strictness vs developer velocity. **Ask:** Compliance evidence needed? Monorepo or many repos? **Checklist:** [ ] OIDC [ ] pinned actions [ ] scans mapped to stages [ ] SBOM [ ] signing [ ] admission policy.

## 15. Glossary
- **CI/CD:** building, testing and releasing automatically.
- **SBOM:** software bill of materials: the list of everything inside your software.
- **cosign:** a tool that signs container images.
- **Sigstore:** a free project for signing and checking software.
- **OIDC federation:** signing in to the cloud with a short-lived token instead of a stored secret.
- **Admission controller:** checks each request before Kubernetes accepts it.
- **Quality gate:** a check that must pass before the next step.

## 16. Self-check questions and an exercise
1. Why OIDC instead of stored secrets?
2. What does an SBOM list?
3. Why pin actions to SHAs?
**Exercise.** Add a gate failing on critical vulnerabilities only.
**Answers.** 1) Short-lived tokens, nothing to leak. 2) Components and versions in the build. 3) Tags can be moved. Exercise: Trivy `--severity CRITICAL --exit-code 1`.

## 17. Further reading
- GitHub Docs: Security hardening for GitHub Actions (verify).
- SLSA framework (slsa.dev, verify).

## 18. Gaps identified and filled
**Also covered:** Signing, admission policy, pinning, typo fix.

---
**Previous:** [Foundations: shift left/right, CIA, CVSS](08-DevSecOps-Foundations.md) · **Next:** [Testing strategy: levels, pipeline gates, contract and load tests](10-Testing-Strategy.md) · [Learning path](../LEARNING-PATH.md)
