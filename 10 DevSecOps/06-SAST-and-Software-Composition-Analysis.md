# 06 SAST and software composition analysis (SCA)

> Information reflects December 2026. Source: pages 9–10.

## 1. Title and learning goals
- Understand what static analysis and dependency scanning find.
- Triage findings and reduce noise.
- Manage supply-chain risk with SBOMs and update policies.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[03 OWASP and secure coding](03-OWASP-Top-10-and-Secure-Coding.md), [02 Pipeline](02-Secure-Pipeline-and-Tooling.md).

## 4. Why
[From source] Own code and third-party code both carry vulnerabilities; most applications are mostly dependencies. **[Added]** Supply chain failures are now a top-three category in the OWASP 2025 list.

## 5. What it is
**Plain language.** SAST reads your source for risky patterns; SCA lists your libraries and flags known-vulnerable versions.
**Technical definition.** *SAST* analyses code/AST/dataflow without running it. *SCA* matches dependencies (and transitive ones) against vulnerability databases (CVE/GHSA/OSV) and licence policies.

## 6. How it works
1. SAST in PRs with incremental scans; deeper scans nightly.
2. SCA from lockfiles; generate an SBOM (CycloneDX/SPDX).
3. Triage by severity, reachability, exploitability (EPSS/KEV) and exposure.
4. Fix: upgrade, patch, replace, or mitigate; record accepted risks with expiry.
5. Automate updates (Dependabot/Renovate) with tests.

![Animated diagram: 6. How it works](../images/10-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Code --> SAST[SAST: CodeQL / Semgrep] --> Findings
    Lock[Lockfiles] --> SCA[SCA: Dependabot / Trivy] --> Findings
    Findings --> Triage{Exploitable & reachable?}
    Triage -->|yes| Fix[Fix/upgrade]
    Triage -->|no| Accept[Accept with expiry]
```

</details>

## 7. Need and when to use it
Always on first-party and dependency code. **Avoid** failing builds on unreviewed low findings; start in report mode.

## 8. Alternatives comparison
| Capability | Azure / GitHub | AWS | GCP | Other |
|---|---|---|---|---|
| SAST | CodeQL (GitHub code scanning) | CodeGuru Security (verify) | n/a | Semgrep, SonarQube |
| SCA | Dependabot, dependency review, Defender for DevOps | Inspector | Artifact Analysis | Trivy, Grype, Snyk, OSV-Scanner |
| SBOM | GitHub dependency graph export, Syft | Inspector SBOM | Artifact Analysis | Syft, CycloneDX tools |

## 9. How to use it (hands-on, Azure first)
1. `.github/dependabot.yml`: ecosystems `nuget`, `npm`, `docker`, weekly.
2. CodeQL workflow (see 02) with `build-mode` set per language.
3. Dependency review action on PRs to block newly added vulnerable packages.
4. Generate SBOM: `syft dir:. -o cyclonedx-json > sbom.json`.
5. Triage board: findings by severity and age; weekly 30-minute review.
- AWS: Inspector for ECR/Lambda. GCP: Artifact Analysis scanning.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    PR --> CodeQL & DepReview
    Main --> Build --> SBOM[(SBOM stored with image)]
    SBOM --> Monitor[Continuous re-scan for new CVEs]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Updates tested by CI. |
| Security | Core. |
| Cost | Fewer breaches; scanner licences. |
| Operations | Triage workload management. |
| Performance | Scan time vs depth. |

## 12. Security, governance and cost
Licence compliance; private package feeds with allow-lists; protect against dependency confusion (scoped registries).

## 13. Common pitfalls and anti-patterns
- Alert fatigue with no triage.
- Pinning forever and never updating.
- Ignoring transitive dependencies.
- Scanning only at release.

## 14. Solution Architect decision lens
**Trade-offs:** coverage vs noise; update velocity vs stability. **Ask:** Languages? Regulatory SBOM requirements? **Checklist:** [ ] SAST in PR [ ] SCA + SBOM [ ] triage SLA [ ] auto-updates.

## 15. Glossary
SAST; SCA; SBOM; CVE; transitive dependency; reachability; EPSS; KEV; dependency confusion.

## 16. Self-check questions and an exercise
1. SAST vs SCA?
2. Why does reachability matter?
3. What is a transitive dependency?
**Exercise.** Define a policy for critical vulnerabilities in dependencies.
**Answers.** 1) Own code vs third-party components. 2) Unreachable code paths lower real risk. 3) A dependency of a dependency. Exercise: fix or mitigate within an agreed SLA, exceptions require owner and expiry.

## 17. Further reading
- OSV (osv.dev); CycloneDX (cyclonedx.org); SPDX (spdx.dev).
- GitHub Docs: Code scanning, Dependabot (verify).

## 18. Gaps identified and filled
**[From source]** Pages 9–10. **[Added]** Reachability triage, SBOM, dependency confusion.
