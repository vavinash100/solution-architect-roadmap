# 14 SAST and software composition analysis (SCA)

**Step 104 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026.

## 1. Title and learning goals
- Understand what static analysis and dependency scanning find.
- Triage findings and reduce noise.
- Manage supply-chain risk with SBOMs and update policies.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[OWASP and secure coding](11-OWASP-Top-10-and-Secure-Coding.md), [Pipeline](09-Secure-Pipeline-and-Tooling.md).

## 4. Why
Own code and third-party code both carry vulnerabilities; most applications are mostly dependencies. Supply chain failures are now a top-three category in the OWASP 2025 list.

## 5. What it is
**Plain language.** SAST reads your source for risky patterns; SCA lists your libraries and flags known-vulnerable versions.
**Technical definition.** *SAST* analyses code/AST/dataflow without running it. *SCA* matches dependencies (and transitive ones) against vulnerability databases (CVE/GHSA/OSV) and licence policies.

## 6. How it works
1. SAST in PRs with incremental scans; deeper scans nightly.
2. SCA from lockfiles; generate an SBOM (CycloneDX/SPDX).
3. Triage by severity, reachability, exploitability (EPSS/KEV) and exposure.
4. Fix: upgrade, patch, replace, or mitigate; record accepted risks with expiry.
5. Automate updates (Dependabot/Renovate) with tests.

![Animated diagram: 6. How it works](../images/07-14-1.svg)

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
| SAST | CodeQL (GitHub code scanning) | Amazon Inspector code security (verify) | n/a | Semgrep, SonarQube |
| SCA | Dependabot, dependency review, Defender for DevOps | Inspector | Artifact Analysis | Trivy, Grype, Snyk, OSV-Scanner |
| SBOM | GitHub dependency graph export, Syft | Inspector SBOM | Artifact Analysis | Syft, CycloneDX tools |

## 9. How to use it (hands-on, Azure first)
1. `.github/dependabot.yml`: ecosystems `nuget`, `npm`, `docker`, weekly.
2. CodeQL workflow (see [Secure pipeline and tooling](09-Secure-Pipeline-and-Tooling.md)) with `build-mode` set per language.
3. Dependency review action on PRs to block newly added vulnerable packages.
4. Generate SBOM: `syft dir:. -o cyclonedx-json > sbom.json`.
5. Triage board: findings by severity and age; weekly 30-minute review.
- AWS: Inspector for ECR/Lambda. GCP: Artifact Analysis scanning.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    PR --> CodeQL & DepReview
    Main --> Build --> SBOM[(SBOM stored with image)]
    SBOM --> Monitor[Continuous re-scan for new CVEs]
```

</details>

### Worked failure walkthroughs: the scanner finds something

**Scenario 1: a vulnerable dependency is found (software composition analysis).**
1. The pipeline's SCA scan on a pull request reports `lib-x 2.3.1` has a **critical** known vulnerability, fixed in 2.3.4.
2. **Triage questions:** Is the vulnerable function actually used (reachability)? Is the service internet-facing? Is there a known exploit? Is a fix available?
3. **Action:** upgrade to 2.3.4, run tests, merge. If no fixed version exists: mitigate (configuration, WAF rule, feature off), record an accepted risk with an owner and an expiry date, and watch for a fix.
4. The build **fails** on critical and high findings with a fix available; lower severities create tickets with due dates by severity.

**Scenario 2: a transitive dependency.** The vulnerable package is not in your manifest but is pulled in by another library. Use the dependency tree to find the parent, upgrade the parent, or pin and override the transitive version if compatible.

**Scenario 3: SAST (code scan) reports a SQL injection.** The finding points to a line that concatenates user input into a query. Fix by using parameterised queries; add a unit test with a malicious input; re-scan. If you believe it is a false positive, document why (for example the input is a constant) and suppress that rule on that line with a comment and reviewer approval, not globally.

**Scenario 4: a secret is found in the repository.** Treat the secret as compromised the moment it was pushed. **Rotate it first**, then remove it from code and consider cleaning history; add secret scanning and push protection.

**Scenario 5: too many findings, the team ignores them.** Start with a baseline: fail only on *new* critical and high issues in the changed code, work down the old backlog in planned sprints, tune noisy rules.

![Animated diagram: Animated diagram: triage of a scanner finding](../images/07-14-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A["Scanner finding"] --> B{"Real and reachable?"}
    B -->|"no, false positive"| C["Document and suppress narrowly"]
    B -->|"yes"| D{"Fix available?"}
    D -->|"yes"| E["Upgrade or patch, test, merge"]
    D -->|"no"| F["Mitigate and record risk with owner and expiry"]
    E --> G["Re-scan, close ticket"]
    F --> G
    C --> G
```

</details>

| Finding | Typical action | Deadline guide (set your own policy) |
|---|---|---|
| Critical, exploitable, internet-facing | Fix or mitigate immediately | Days |
| High | Fix in the current sprint | Weeks |
| Medium | Backlog with owner | Quarter |
| Low or informational | Track, fix opportunistically | Best effort |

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
- **SAST:** testing the source code for weaknesses.
- **SCA:** checking the libraries you use for known weaknesses.
- **SBOM:** software bill of materials: the list of everything inside your software.
- **CVE:** the public number of one known weakness.
- **Transitive dependency:** a library that your library uses.
- **Reachability:** whether your code really uses the weak part.
- **EPSS:** an estimate of how likely a weakness is to be used.
- **KEV:** a list of weaknesses that attackers are really using.
- **Dependency confusion:** a public package with the name of your private one is installed by mistake.

## 16. Self-check questions and an exercise
1. SAST vs SCA?
2. Why does reachability matter?
3. What is a transitive dependency?
**Exercise.** Define a policy for critical vulnerabilities in dependencies.
**Answers.** 1) Own code vs third-party components. 2) Unreachable code paths lower real risk. 3) A dependency of a dependency. Exercise: fix or mitigate within an agreed SLA, exceptions require owner and expiry.

## 17. Further reading
- OSV ([osv.dev](https://osv.dev)); CycloneDX ([cyclonedx.org](https://cyclonedx.org)); SPDX ([spdx.dev](https://spdx.dev)).
- GitHub Docs: Code scanning, Dependabot (verify).

## 18. Gaps identified and filled
**Also covered:** Reachability triage, SBOM, dependency confusion.

---
**Previous:** [Secrets management](13-Secrets-Management.md) · **Next:** [DAST and runtime security](15-DAST-and-Runtime-Security.md) · [Learning path](../LEARNING-PATH.md)
