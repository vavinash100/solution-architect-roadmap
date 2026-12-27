# 11 OWASP Top 10:2025 and secure coding

**Step 105 of 219** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026. The OWASP Top 10:2025 list was checked against owasp.org.

## 1. Title and learning goals
- Name the ten 2025 categories and what changed from 2021.
- Apply secure-coding habits per category.
- Use the list as a testing and review checklist.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Foundations](08-DevSecOps-Foundations.md); [Web attack vectors and defences](../04%20APIs%20Identity%20and%20Security/16-Web-Attack-Vectors-and-Defences.md).

## 4. Why
A shared vocabulary for the most common web risks speeds triage and training. The 2025 edition shifted towards root causes and added supply chain and exception handling.

## 5. What it is
**Plain language.** A ranked awareness list of the most critical web application security risk categories.
**Technical definition.** Ten categories, each a group of CWEs, ranked using data and a community survey.

## 6. How it works
| # | Category (2025) | Developer habit |
|---|---|---|
| A01 | Broken Access Control (now includes SSRF) | Deny by default; per-object checks |
| A02 | Security Misconfiguration | Hardened baselines, IaC scans |
| A03 | Software Supply Chain Failures (new) | SCA, SBOM, pinned dependencies, signing |
| A04 | Cryptographic Failures | Modern algorithms, managed keys |
| A05 | Injection | Parameterised queries, output encoding |
| A06 | Insecure Design | Threat modelling, secure patterns |
| A07 | Authentication Failures | MFA, rate limits, secure sessions |
| A08 | Software or Data Integrity Failures | Signed artefacts, safe deserialisation |
| A09 | Logging & Alerting Failures | Log security events, alert on them |
| A10 | Mishandling of Exceptional Conditions (new) | Fail safe/closed, handle errors explicitly |
Secure-coding principles: validate input, encode output, least privilege, fail securely, no secrets in code, keep dependencies updated.

![Animated diagram: 6. How it works](../images/07-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    I[Input] --> V[Validate] --> L[Logic: authz + safe errors] --> O[Encode output] --> R[Response]
    L --> Log[Log security events]
```

</details>

### Walk through it: the three that hurt most, in the shop
**A01, broken access control.** `GET /orders/43` shows Ravi's order to Asha. The page hides the link, and that is no protection. *Habit:* every query contains the owner. *Test:* sign in as A and ask for B's item.

**A03, supply chain.** The shop has 30 libraries, and these bring 400 more. One of them, five levels down, is taken over. *Habit:* a lock file, automatic update suggestions, few libraries, and an SBOM, so that you can answer "do we use it?" in a minute.

**A10, mishandling of exceptional conditions.** Look at this code:
```csharp
bool allowed = true;
try { allowed = await permissions.CheckAsync(user, order); }
catch (Exception e) { log.LogError(e, "Check failed"); }
if (allowed) await Refund(order);
```
If the permission service is down, everyone may give refunds. One word makes the difference: start with `allowed = false`. **When in doubt, refuse.** This is called *failing closed*.

**How to use the list.** It is for learning and for talking, not a test that you can pass. For a real check, use OWASP's *ASVS*, which has clear requirements at several levels.

## 7. Need and when to use it
Use as design-review and test checklist, training syllabus, and scanner mapping. It is not a complete standard; use ASVS for depth.

## 8. Alternatives comparison
| Capability | Azure / GitHub | AWS | GCP | Other |
|---|---|---|---|---|
| Static analysis | CodeQL, Defender for DevOps | Amazon Inspector code security (verify) | n/a | Semgrep, SonarQube |
| Reference standards | OWASP ASVS, MS SDL | same | same | NIST SSDF |
| Training | Microsoft Learn, GitHub Skills | AWS Skill Builder | Google Cloud Skills | OWASP Juice Shop |

## 9. How to use it (hands-on, Azure first)
1. Map each CodeQL query pack to categories; review the alerts per category weekly.
2. Practise on OWASP Juice Shop locally (`docker run -p 3000:3000 bkimminich/juice-shop`).
3. Add an A09 check: ensure auth failures and access denials are logged to Log Analytics with alerts.
4. A10 practice: unit-test error paths (exceptions must not grant access or leak data).
- AWS/GCP: same code practices; use native log services.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Code --> PR[PR review checklist per A01–A10] --> CI[CodeQL, SCA] --> Test[Security tests] --> Prod[Prod logging + alerts]
```

</details>

### Worked failure walkthrough: fixed once, broken twelve times
1. **What happened.** A tester found that customers could read other people's invoices. The team corrected that one address on the same day and closed the ticket.
2. **Three months later** the next test found the same mistake in returns, reviews and downloads.
3. **Why.** The **instance** was fixed, and not the **class**. Every developer still had to remember the check.
4. **Fix.** Put the ownership filter in one place, for example a rule in the data layer that is added to every query. Now forgetting is not possible any more.
5. **Prevent.** For each finding, ask three questions: Where else do we do this? How can the framework make it impossible? Which test would have found it?

**A second failure: the login attack that nobody saw (A09).** 50,000 failed logins in one night were in the log. Nobody had set an alert. **Fix:** log failed logins and refused actions, and alert on unusual numbers.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fail-safe error handling (A10). |
| Security | Core. |
| Cost | Cheaper to prevent than to patch. |
| Operations | Logging and alerting (A09). |
| Performance | Validation cost minimal. |

## 12. Security, governance and cost
Track findings by category; set remediation SLAs; train developers annually; include in definition of done.

## 13. Common pitfalls and anti-patterns
- Treating the Top 10 as a compliance checklist only.
- Fixing one instance and missing the class.
- Ignoring supply chain (A03).
- Catch-all exception handlers that continue unsafely (A10).

## 14. Solution Architect decision lens
**Trade-offs:** training investment vs tooling; scanner noise vs coverage. **Ask:** Which categories dominate our findings? **Checklist:** [ ] review checklist [ ] scanner mapping [ ] logging/alerts [ ] training.

## 15. Glossary
- **OWASP:** a non-profit project with free guidance on application security.
- **CWE:** a list of kinds of software weakness.
- **ASVS:** OWASP's checklist for verifying the security of an application.
- **Supply chain:** everything that goes into your software from outside.
- **Fail closed:** when a check fails, access is refused.
- **Injection:** input that is run as a command.
- **Misconfiguration:** a wrong or missing setting.

## 16. Self-check questions and an exercise
1. Which two categories are new in 2025?
2. Where did SSRF go?
3. What is "fail closed"?
**Exercise.** Review a login handler against A01, A07, A09, A10.
**Answers.** 1) Supply Chain Failures and Mishandling of Exceptional Conditions. 2) Merged into Broken Access Control. 3) On error, deny access. Exercise: check object auth, rate limits/MFA, log failures, errors deny and do not leak.

## 17. Further reading
- [owasp.org/Top10/2025/](https://owasp.org/Top10/2025/) (checked).
- OWASP ASVS ([owasp.org/www-project-application-security-verification-standard](https://owasp.org/www-project-application-security-verification-standard)).
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (verify).

## 18. Gaps identified and filled
**Also covered:** Verified 2025 names; checklist mapping; verification: names confirmed in December 2026 against owasp.org.

---
**Previous:** [Testing strategy: levels, pipeline gates, contract and load tests](10-Testing-Strategy.md) · **Next:** [Threat modelling](12-Threat-Modelling.md) · [Learning path](../LEARNING-PATH.md)
