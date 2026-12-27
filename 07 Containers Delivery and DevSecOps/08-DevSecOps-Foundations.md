# 08 DevSecOps foundations: shift left, shift right, CIA and risk

**Step 102 of 218** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 2 h


> Information reflects December 2026. Azure/GitHub first.

## 1. Title and learning goals
- Explain DevSecOps and what "shift left" and "shift right" mean.
- Use the CIA triad and CVSS to reason about risk.
- State core principles: automation, least privilege, defence in depth.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Security](../03%20System%20Design/16-Security-and-Trust-Boundaries.md), [Deployment](../03%20System%20Design/21-Deployment-Evolution-and-Cost.md).

## 4. Why
Security added at the end finds problems when they are most expensive to fix; teams ship faster than separate security reviews can follow. Automation turns security checks into the same fast feedback as unit tests.

## 5. What it is
**Plain language.** Building security into every step of delivering software, owned by everyone.
**Analogy.** Quality checks on every station of an assembly line instead of one inspection at the exit.
**Technical definition.** DevSecOps integrates security controls into CI/CD: *shift left* (design, code, build checks early) and *shift right* (runtime protection, monitoring, incident response). *CIA*: Confidentiality, Integrity, Availability. *CVSS*: scoring (0–10) of vulnerability severity.

## 6. How it works
1. Plan: threat model, security requirements.
2. Code: secure coding, IDE and pre-commit checks.
3. Build/test: SAST, SCA, secret scan, container scan, IaC scan.
4. Release: signed artefacts, policy gates.
5. Run: WAF, runtime detection, logging, vulnerability management, incident response.
6. Feed learnings back into design.
Prioritise by exploitability and business impact, not CVSS alone (consider reachability and exposure).

![Animated diagram: 6. How it works](../images/07-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Plan: threat model] --> C[Code: pre-commit, IDE] --> B[Build: SAST, SCA, secrets] --> T[Test: DAST] --> R[Release: sign, gate] --> O[Operate: monitor, respond]
    O -.feedback.-> P
```

</details>

### Walk through it: one change, seven small checks
Ravi adds a new library to the shop and changes the login page.

| Moment | Check | Time | What it found |
|---|---|---|---|
| Design | Ten minutes: "what could go wrong?" | 10 min | A login page needs a limit on attempts |
| In the editor | Secret and code hints | seconds | Nothing |
| Pull request | Code scan | 5 min | User input in a redirect address |
| Pull request | Library check | 1 min | The new library has a known weakness, and a fixed version exists |
| Build | List of contents (SBOM), signature | 1 min | |
| Release | Is the image signed? | seconds | Yes, continue |
| In production | Alert on many failed logins | always | |

Each check is small. The expensive alternative is one security review two days before the launch, when nothing can be changed any more.

### Which finding first?
A scanner reports 300 findings. Do not start with the highest number. Ask:

1. Is it **used by attackers** right now? (Look at CISA's *Known Exploited Vulnerabilities* list.)
2. Can an attacker **reach** it from the internet?
3. Does our code really **use** the weak part?
4. What would be **lost**?

A medium finding on the public login page comes before a critical one in a tool that runs once a year on a closed machine.

## 7. Need and when to use it
All software delivery. Start small: secret scanning and dependency scanning, then expand. **Avoid** gates that block everything on low-severity noise.

## 8. Alternatives comparison
| Capability | Azure / Microsoft | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| CI/CD | GitHub Actions, Azure Pipelines | CodePipeline | Cloud Build | GitLab CI |
| Code security platform | GitHub Advanced Security, Defender for DevOps | Amazon Inspector | Security Command Center, Artifact Analysis | SonarQube, Semgrep |
| Posture and runtime | Defender for Cloud | Security Hub, GuardDuty | Security Command Center | Falco, Wazuh |
| Vulnerability scoring | CVSS, EPSS, CISA KEV (cross-cloud) | same | same | same |

## 9. How to use it (hands-on, Azure first)
1. Enable on a GitHub repo: Dependabot alerts, secret scanning with push protection, code scanning (CodeQL) (availability depends on plan).
2. Add a branch protection rule requiring checks.
3. Connect the repo to Defender for Cloud DevOps security (verify current onboarding).
4. Define severity SLAs (for example critical fixes within days; set with the business).
5. Track metrics: mean time to remediate, open critical findings.
- AWS: Amazon Inspector. GCP: Artifact Analysis + Cloud Build.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Dev --> Repo[GitHub: push protection] --> CI[Actions: SAST/SCA/IaC scan]
    CI --> Reg[(ACR: signed images)] --> AKS[AKS / Container Apps]
    AKS --> Def[Defender for Cloud] --> SIEM[Sentinel]
```

</details>

### Worked failure walkthrough: the scanner that everybody ignored
1. **What happened.** The company bought a scanner and turned on every rule. On the first day it reported 4,000 findings and blocked every build.
2. **Two weeks later** a developer switched off the blocking, "only for this release".
3. **Signal, half a year later.** An attacker used a weakness that had been on the list since day one, as number 2,713.
4. **Repair.** Block only **new** findings of high severity. Put the old ones on a list, and correct a fixed number every week, those with the most risk first.
5. **Make it bearable.** Fewer than one false alarm in ten, an answer within ten minutes, and a sentence that explains how to fix it.
6. **Prevent.** Give every finding an owner and a date. Look at two numbers each month: how long a serious finding stays open, and how many are too old.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fewer incidents from known flaws. |
| Security | Core. |
| Cost | Early fixes cost less; tools cost licences. |
| Operations | Automation and metrics. |
| Performance | Scans add pipeline time; run in parallel. |

## 12. Security, governance and cost
Policy-as-code (Azure Policy, OPA); exceptions with expiry and owner; audit trail of overrides. Check current pricing for GitHub Advanced Security and Defender plans.

## 13. Common pitfalls and anti-patterns
- Security as a final gate.
- Tool sprawl and unreviewed alerts.
- Blocking on every finding.
- No ownership of fixing.
- Treating CVSS as the only priority input.

## 14. Solution Architect decision lens
**Trade-offs:** speed vs gate strictness; build vs buy tooling. **Ask:** Risk appetite? Compliance? Team maturity? **Checklist:** [ ] secrets and dependency scan [ ] gates with exceptions [ ] metrics [ ] runtime monitoring [ ] incident process.

## 15. Glossary
- **DevSecOps:** security built into development and operations.
- **Shift left/right:** checking early in development (left), and also in production (right).
- **CIA triad:** confidentiality, integrity and availability.
- **CVSS:** a score for how severe a weakness is.
- **EPSS:** an estimate of how likely a weakness is to be used.
- **KEV:** a list of weaknesses that attackers are really using.
- **SAST:** testing the source code for weaknesses.
- **DAST:** testing the running application from outside.
- **SCA:** checking the libraries you use for known weaknesses.
- **Policy as code:** rules written in files and checked automatically.

## 16. Self-check questions and an exercise
1. What is shift right?
2. Why is CVSS not enough alone?
3. Give one automated check per stage.
**Exercise.** Define a minimum viable DevSecOps pipeline for a small team.
**Answers.** 1) Runtime protection and monitoring. 2) It ignores exposure and exploitation likelihood. 3) Commit: secrets; build: SCA/SAST; test: DAST; run: WAF/alerts. Exercise: push protection, Dependabot, CodeQL, container scan, branch protection.

## 17. Further reading
- OWASP DevSecOps Guideline ([owasp.org](https://owasp.org), verify).
- Microsoft Learn: DevSecOps on Azure (verify).
- FIRST CVSS ([first.org/cvss](https://first.org/cvss)).
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/) and [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (verify).

## 18. Gaps identified and filled
**Also covered:** Prioritisation beyond CVSS, metrics, policy as code.

**See also:** [Secure SDLC and NIST SSDF](17-Secure-SDLC-and-NIST-SSDF.md).

---
**Previous:** [Deployment strategies in depth: rolling, blue-green, canary, A/B, shadow, rings, flags](07-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) · **Next:** [Secure pipeline and tooling](09-Secure-Pipeline-and-Tooling.md) · [Learning path](../LEARNING-PATH.md)
