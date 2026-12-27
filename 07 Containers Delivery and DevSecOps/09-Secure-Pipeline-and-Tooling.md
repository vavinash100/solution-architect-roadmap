# 09 Secure pipeline and tooling map

**Step 103 of 219** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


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

**Analogy.** An airport. Everyone passes the same checks in the same order: ticket, luggage, body scan. Nobody is allowed to walk around them, not even the captain. And the staff who check the luggage do not have the keys to the aeroplane.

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

### Walk through it: why this order?
1. **Secrets first.** It takes seconds, and a leaked key is the most urgent problem.
2. **Libraries and code next.** Minutes. They need no running system.
3. **Build once.** The result, an image with a fingerprint, is the thing that will reach production. Never build again for the next environment.
4. **List and sign it.** The SBOM says what is inside. The signature says who built it.
5. **Attack a test copy (DAST).** Slower, so do it at night for the whole application, and only for the changed part in each pull request.
6. **Release the same image.** The cluster refuses everything without a valid signature.

**When should a check stop the build?** When it is certain, serious and new. Everything else becomes a comment or a ticket. A pipeline that cries wolf will be switched off.

**The pipeline is a target too.** It can write to production, so it is as valuable as an administrator's account:

| Protection | Why |
|---|---|
| Sign in with OIDC, no stored key | Nothing to steal |
| Pin actions to a commit | Someone else's update cannot change your build |
| No secrets for pull requests from outside | A stranger's code must not read them |
| Rights for one resource group only | A mistake stays small |
| A second person approves production | One stolen account is not enough |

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
on: [push, pull_request]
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

### Worked failure walkthrough: the action that changed overnight
1. **What happened.** The pipeline used a popular third-party action by its tag, `@v3`. The author's account was stolen, and the attacker moved the tag to new code.
2. **The new code** printed all secrets of the build into the log. The build itself stayed green.
3. **Signal.** The project published a warning two days later.
4. **Contain.** Replace **every** secret that the pipeline could see, not only those you find in the log. Stop the pipelines that use the action.
5. **Fix.** Pin to the full commit fingerprint: `uses: owner/action@<40-character-sha>`. A tag can move, and a commit cannot. Let a bot suggest updates, so that a person looks at them.
6. **Prevent.** Use federated sign-in, so that there is hardly anything to steal. Allow only approved actions in the organisation's settings.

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
- SLSA framework ([slsa.dev](https://slsa.dev), verify).
- [Security hardening for GitHub Actions](https://docs.github.com/actions/security-for-github-actions) (GitHub Docs, verify).

## 18. Gaps identified and filled
**Also covered:** Signing, admission policy, pinning, typo fix.

---
**Previous:** [Foundations: shift left/right, CIA, CVSS](08-DevSecOps-Foundations.md) · **Next:** [Testing strategy: levels, pipeline gates, contract and load tests](10-Testing-Strategy.md) · [Learning path](../LEARNING-PATH.md)
