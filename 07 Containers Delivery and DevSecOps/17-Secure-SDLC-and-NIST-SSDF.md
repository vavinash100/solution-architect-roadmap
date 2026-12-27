# 17 Secure SDLC (SSDLC) and the NIST Secure Software Development Framework

**Step 107 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026. **Web-checked (Dec 2026):** NIST SP 800-218 v1.1 (Feb 2022) is still the final SSDF; draft v1.2 (SP 800-218 Rev. 1) was published 17 Dec 2025 and its comment period closed 30 Jan 2026; SP 800-218A (July 2024) is the generative-AI community profile. Practice IDs below are from v1.1; v1.2 may renumber or add (sources differ on whether the new update practice is PS.4 or PW.10: verify). Tool names marked "verify" were not checked.

## 1. Title and learning goals
- Explain what a Secure SDLC is and how security fits each phase of delivery.
- Use the four NIST SSDF groups (Prepare, Protect, Produce, Respond) as a checklist.
- Map security activities and tools to Azure/GitHub, AWS and GCP pipelines and know what evidence auditors expect.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[DevSecOps foundations](08-DevSecOps-Foundations.md); then use the other DevSecOps documents as the detailed 'how' for each activity here.

## 4. Why
Security bolted on at the end finds problems when they are most expensive to fix. A Secure SDLC (SSDLC; you wrote 'SSLDC') builds security into every phase so defects are prevented or caught early, and gives you evidence for customers and regulators. Customers and governments increasingly ask suppliers to show SSDF-aligned practices, and many frameworks require evidence of secure development.

## 5. What it is
**Building-inspection analogy (novice).** A building is inspected at the plan stage (is the design safe?), during construction (are the welds good?), before opening (fire drill) and after (maintenance, incident response). A **Secure SDLC** adds those inspections to software delivery. **SDLC** = the stages software goes through; **SSDLC** = the same stages with security tasks in each.

**The phases and the security task in each.**
| Phase | Normal activity | Security activity (the SSDLC addition) | Detail document |
|---|---|---|---|
| 1 Plan and requirements | Gather needs | Security and privacy requirements, abuse cases, risk rating, compliance mapping | [Foundations: shift left/right, CIA, CVSS](08-DevSecOps-Foundations.md) |
| 2 Design | Architecture | Threat modelling, secure design review, choose approved patterns and components | [Threat modelling](12-Threat-Modelling.md) |
| 3 Code | Write code | Secure coding standards, IDE and pre-commit checks, secrets prevention, peer review | [OWASP Top 10:2025 and secure coding](11-OWASP-Top-10-and-Secure-Coding.md), [Secrets management](13-Secrets-Management.md) |
| 4 Build | Compile, package | SAST, dependency scanning (SCA), SBOM, signed artefacts, hardened build agents | [SAST and SCA](14-SAST-and-Software-Composition-Analysis.md), [Secure pipeline and tooling](09-Secure-Pipeline-and-Tooling.md) |
| 5 Test | Functional tests | DAST, API security tests, fuzzing, container and IaC scanning, penetration test | [DAST and runtime security](15-DAST-and-Runtime-Security.md) |
| 6 Release | Deploy | Security gates, approvals, signature verification, secure configuration baselines | [Secure pipeline and tooling](09-Secure-Pipeline-and-Tooling.md) |
| 7 Operate and respond | Run, patch | Monitoring, vulnerability management, incident response, root-cause analysis, feedback to design | [DAST and runtime security](15-DAST-and-Runtime-Security.md) |

**NIST SSDF (SP 800-218): four groups [Web-checked].** The SSDF is a set of outcome-based practices, not a checklist and not a certification.
| Group | Meaning | v1.1 practices |
|---|---|---|
| PO Prepare the Organisation | People, process and tools are ready | PO.1 define security requirements; PO.2 roles and responsibilities; PO.3 supporting toolchains; PO.4 define and use criteria for security checks; PO.5 implement and maintain secure environments |
| PS Protect the Software | Keep code and releases safe from tampering | PS.1 protect all code from unauthorised access and tampering; PS.2 provide a way to verify release integrity (signing, hashes); PS.3 archive and protect each release (including provenance and SBOM) |
| PW Produce Well-Secured Software | Few vulnerabilities at release | PW.1 design to meet security requirements and mitigate risk; PW.2 review the design; PW.4 reuse existing well-secured software; PW.5 create source code by secure practices; PW.6 configure compilers and build tools securely; PW.7 review and analyse code; PW.8 test executable code; PW.9 secure default settings |
| RV Respond to Vulnerabilities | Find, fix, learn | RV.1 identify and confirm vulnerabilities continuously; RV.2 assess, prioritise and remediate; RV.3 analyse root causes and improve |

**Related frameworks (know the names).** *Microsoft SDL* (Security Development Lifecycle), *OWASP SAMM* (Software Assurance Maturity Model: governance, design, implementation, verification, operations), *BSIMM* (what other firms actually do), *SLSA* (supply-chain levels), *OWASP ASVS* (verification requirements), *ISO/IEC 27034* and *IEC 62443-4-1* (verify) for industry settings.

## 6. How it works
**1. The lifecycle with security gates.**
![Animated diagram: 6. How it works](../images/07-17-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[1 Requirements: security and privacy needs] --> B[2 Design: threat model]
    B --> C[3 Code: secure coding, secrets checks]
    C --> D[4 Build: SAST, SCA, SBOM, sign]
    D --> E[5 Test: DAST, fuzz, IaC and container scan]
    E --> F[6 Release: gates and approvals]
    F --> G[7 Operate: monitor, patch, respond]
    G -->|lessons learned, new threats| A
    B -.gate: design review passed.-> C
    D -.gate: no critical findings.-> E
    E -.gate: risk accepted or fixed.-> F
```

</details>
**2. The same flow as a pipeline.**
![Animated diagram: 6. How it works](../images/07-17-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Dev[Developer commits] --> Pre[Pre-commit: secret scan, lint]
    Pre --> PR[Pull request: peer review + CODEOWNERS]
    PR --> CI[CI: build, unit tests, SAST, dependency scan, licence check]
    CI --> IaC[IaC and container image scan]
    IaC --> SBOM[Generate SBOM, sign image and provenance]
    SBOM --> Stg[Deploy to staging: DAST and API tests]
    Stg --> Gate{Policy gate: severity thresholds, approvals}
    Gate -->|pass| Prod[Deploy to production: verify signatures, admission policy]
    Gate -->|fail| Fix[Fix or documented risk acceptance]
    Prod --> Mon[Runtime protection, vulnerability management, incident response]
    Mon --> Dev
```

</details>
**3. How SSDF groups sit on the lifecycle.**
![Animated diagram: 6. How it works](../images/07-17-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    PO[PO Prepare: policy, roles, toolchain, environments] --> PW[PW Produce: design, code, review, test]
    PW --> PS[PS Protect: source integrity, signing, SBOM, archive]
    PS --> RV[RV Respond: find, prioritise, fix, root cause]
    RV -.improves.-> PO
```

</details>
**4. Evidence trail (what an auditor or customer asks to see).**
![Animated diagram: 6. How it works](../images/07-17-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    R[Requirement ids] --> T[Threat model] --> Cd[Reviewed pull requests] --> S[Scan reports] --> Ar[Signed artefacts + SBOM] --> Rel[Release approvals] --> Inc[Vulnerability and incident records]
```

</details>

## 7. Need and when to use it
**Use** a Secure SDLC for every system that handles customer data, money, identity, safety or regulated information; it is also the way to answer customer security questionnaires, government supplier requirements and many compliance regimes. **Scale it by risk:** a prototype needs secret scanning and dependency checks; a payments API needs the full set. **Avoid** treating SSDF as a certificate (there is none) or turning every gate into a manual approval that teams bypass.

**Maturity ladder (novice to advanced).**
| Level | What exists |
|---|---|
| 1 Basic | Code review, secret scanning, dependency alerts, HTTPS everywhere |
| 2 Managed | SAST and SCA in CI, secure coding standard, threat model for key systems, patch SLAs |
| 3 Defined | Security requirements per project, gates, DAST, IaC and container scanning, SBOMs, training by role |
| 4 Measured | Metrics (mean time to fix, escape rate), signed provenance (SLSA), policy as code |
| 5 Optimising | Continuous threat modelling, red team, root-cause feedback into standards |

Pick a target from OWASP SAMM scoring instead of guessing.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Source control and code review | GitHub or Azure Repos with branch policies and CODEOWNERS | CodeCommit or GitHub with AWS integrations | Cloud Source Repositories (closed to new customers) or GitHub/GitLab | GitLab, Bitbucket |
| SAST, secrets, dependency scanning | GitHub Advanced Security (CodeQL, secret scanning, Dependabot), Defender for Cloud DevOps security | Amazon Inspector, GitHub integrations | Artifact Analysis, Security Command Center, third-party scanners | SonarQube, Semgrep, Snyk, Trivy, Gitleaks, OWASP Dependency-Check |
| Threat modelling | Microsoft Threat Modeling Tool, STRIDE | AWS threat modelling guidance (verify), Threat Composer | Google threat modelling guidance (verify) | OWASP Threat Dragon, IriusRisk, pytm |
| Pipeline and policy gates | Azure Pipelines or GitHub Actions + environments with approvals, Azure Policy | CodePipeline/CodeBuild, Service Control Policies, AWS Config | Cloud Build, Cloud Deploy, Organisation Policy | Open Policy Agent, Kyverno, Conftest |
| Artefact signing and provenance | Azure Container Registry with signing (Notation, verify), GitHub artifact attestations | AWS Signer, ECR signing (verify) | Binary Authorization, Artifact Registry attestations | Sigstore cosign, SLSA generators, in-toto |
| SBOM | Microsoft SBOM tool, GitHub dependency graph export, Defender for Cloud | Inspector SBOM export | Artifact Analysis SBOM | Syft, CycloneDX, SPDX, Trivy |
| DAST and runtime | Defender for Cloud, WAF, Container Apps and AKS runtime protection | GuardDuty, Inspector, WAF | Security Command Center, Cloud Armor | OWASP ZAP, Falco, Wazuh |
| Vulnerability management | Defender Vulnerability Management, Update Manager, Azure Advisor | Inspector, Security Hub, Systems Manager Patch Manager | Security Command Center, VM Manager patch | DefectDojo, Dependency-Track |

**Choose Azure/GitHub** when the team is on Microsoft tooling: GitHub Advanced Security plus Defender for Cloud gives code-to-cloud visibility in one place. **Choose AWS** if builds and runtime are on AWS (Inspector, Security Hub). **Choose GCP** where Binary Authorization and Artifact Analysis fit a Cloud Run/GKE estate. **Choose open source** (Semgrep, Trivy, ZAP, Dependency-Track) for portability and low cost; budget for triage time.

## 9. How to use it (hands-on, Azure first)
1. **Baseline assessment:** score one project against the SSDF groups (PO, PS, PW, RV) with a simple table: practice, evidence, gap, owner.
2. **Requirements:** add three security requirements to a user story (for example 'password reset tokens expire in 15 minutes') plus one abuse case.
3. **Design:** run a one-hour STRIDE session ([Threat modelling](12-Threat-Modelling.md)) on one data flow diagram and record mitigations as backlog items.
4. **Repository protection:** enable branch protection, required reviews and secret scanning with push protection (GitHub Advanced Security or your platform's equivalent).
5. **Pipeline:** add SAST, dependency scanning, container scan and IaC scan steps; fail on *new* critical findings; produce an SBOM.
6. **Sign and verify:** sign the container image (Notation or cosign, verify) and enforce verification at deploy using an admission policy.
7. **Test:** run DAST against staging and keep the report as release evidence.
8. **Respond:** define severity-based fix times (set by your policy), a vulnerability intake process and a post-incident root-cause template; test it with a tabletop exercise.
- AWS: CodeBuild + Inspector + Security Hub. GCP: Cloud Build + Artifact Analysis + Binary Authorization.

## 10. Architecture patterns and a reference scenario
**Reference scenario: customer portal on Azure.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-17-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Req[Backlog with security requirements and abuse cases] --> TM[Threat model on data flow diagram]
    TM --> Repo[GitHub repo: protected main, CODEOWNERS, secret push protection]
    Repo --> Act[GitHub Actions: CodeQL, dependency review, Trivy, IaC scan, SBOM]
    Act --> ACR[Azure Container Registry: signed image + provenance]
    ACR --> Env[Environment approvals + Azure Policy admission]
    Env --> CA[Container Apps in production]
    CA --> Mon[Defender for Cloud + Azure Monitor + vulnerability management]
    Mon --> Req
```

</details>
Patterns: *shift-left plus shift-right*, *policy as code*, *paved road templates* (secure-by-default repositories and pipelines), *security champions* in each team, *risk-based gates*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Gates must not block incident fixes: provide an expedited, logged path. |
| Security | This is the pillar: least privilege on pipelines, protected branches, signed artefacts, secret hygiene, SBOM, vulnerability SLAs. |
| Cost Optimization | Scanner licences and compute add up; run heavy scans on a schedule and light ones per commit; check current pricing. |
| Operational Excellence | Automate evidence collection; templates and paved roads; measure time to remediate and escape rate. |
| Performance Efficiency | Incremental scans, caching and parallel stages keep pipelines fast so developers do not bypass them. |

## 12. Security, governance and cost
Treat the pipeline as production: separate duties, short-lived credentials (workload identity federation), no long-lived secrets in CI, pinned and verified third-party actions, isolated build agents, signed commits where appropriate, audit logs retained. Define who may accept risk and record the decision with an expiry date. Align data handling to [Compliance, privacy and residency](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Compliance-Privacy-and-Data-Residency.md).

## 13. Common pitfalls and anti-patterns
- Buying scanners without triage ownership (alert fatigue).
- Gates that fail on every legacy finding instead of new findings.
- Threat model done once and never updated.
- Security as one team's job, not the developers'.
- Ignoring third-party and open-source components.
- No process for emergency fixes.
- Calling SSDF 'compliance' when it is a framework.

## 14. Solution Architect decision lens
**Trade-offs:** risk reduction vs delivery speed: well-placed automation reduces both risk and friction; manual gates reduce speed and get bypassed. **Stakeholder questions:** What data and impact does this system have? Which regulations apply? What do customers ask us to attest? What can we automate? Who owns triage? **Checklist:** [ ] requirements and abuse cases [ ] threat model current [ ] protected repos and reviews [ ] SAST, SCA, secrets, IaC, container scans [ ] SBOM and signing [ ] DAST before release [ ] vulnerability SLAs and incident process [ ] evidence retained.

## 15. Glossary
- **SDLC:** software development life cycle: from the idea to the end of use.
- **SSDLC:** the same cycle with security in every step.
- **SSDF:** NIST's Secure Software Development Framework.
- **Shift left:** checking early in development (left), and also in production (right).
- **Abuse case:** a story about how someone could misuse a feature.
- **Threat model:** a list of what can go wrong and what you do about it.
- **STRIDE:** a memory aid for threats: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
- **SAST:** testing the source code for weaknesses.
- **DAST:** testing the running application from outside.
- **SCA:** checking the libraries you use for known weaknesses.
- **SBOM:** software bill of materials: the list of everything inside your software.
- **SLSA:** levels that say how well a build is protected.
- **Provenance:** proof of where and how software was built.
- **Attestation:** a signed statement about an artefact.
- **Policy as code:** rules written in files and checked automatically.
- **Vulnerability management:** finding, ranking and fixing weaknesses all the time.
- **Root-cause analysis:** finding the real reason behind a problem.
- **Secure by default:** safe without any extra settings.

## 16. Self-check questions and an exercise
1. What is the difference between SDLC and SSDLC?
2. Name the four SSDF groups and one practice in each.
3. Why fail pipelines only on new critical findings?
4. What does signing an artefact prove?
5. Where does threat modelling fit?
6. Is there an SSDF certification?

**Exercise.** Take a recent project and fill the SSDF gap table (practice, evidence, gap, owner). Propose a 90-day plan that adds three controls with the highest risk reduction.

**Answers.** 1) SSDLC adds security tasks to each SDLC phase. 2) PO (PO.1 requirements), PS (PS.2 verify release integrity), PW (PW.7 review and analyse code), RV (RV.2 assess, prioritise, remediate). 3) Failing on legacy findings blocks all work and invites bypass; baseline old findings and burn them down separately. 4) That the artefact came from your pipeline and was not altered since signing. 5) Design phase, and again when architecture or data flows change. 6) No: SSDF is a framework; organisations attest or map to it. Exercise: typical top three are secret scanning with push protection, dependency scanning plus SBOM, and branch protection with required reviews.

## 17. Further reading
- [csrc.nist.gov/projects/ssdf](https://csrc.nist.gov/projects/ssdf) (web-checked), NIST SP 800-218 and SP 800-218A ([nvlpubs.nist.gov](https://nvlpubs.nist.gov), web-checked)
- OWASP SAMM ([owaspsamm.org](https://owaspsamm.org), verify)
- OWASP ASVS ([owasp.org/www-project-application-security-verification-standard](https://owasp.org/www-project-application-security-verification-standard), verify)
- SLSA ([slsa.dev](https://slsa.dev), verify)
- Microsoft Security Development Lifecycle ([microsoft.com/securityengineering/sdl](https://microsoft.com/securityengineering/sdl), verify)

## 18. Gaps identified and filled
**Also covered:** the Secure SDLC as a whole: phases, SSDF groups and practice IDs, maturity ladder, evidence trail, cloud tool mapping, gap-assessment exercise, and the status of SSDF v1.2 and SP 800-218A.

---
**Previous:** [Security operations: Defender for Cloud, Defender XDR and Sentinel](16-Security-Operations-Defender-and-Sentinel.md) · **Next:** [Platform engineering and internal developer platforms](18-Platform-Engineering-and-Internal-Developer-Platforms.md) · [Learning path](../LEARNING-PATH.md)
