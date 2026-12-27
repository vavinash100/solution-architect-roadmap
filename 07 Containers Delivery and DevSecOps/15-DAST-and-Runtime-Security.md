# 15 DAST and runtime security (shift right)

**Step 109 of 218** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026.

## 1. Title and learning goals
- Run dynamic scans against a running app safely.
- Add runtime protection and detection.
- Close the loop with incident response.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[SAST and SCA](14-SAST-and-Software-Composition-Analysis.md), [Web attack vectors and defences](../04%20APIs%20Identity%20and%20Security/16-Web-Attack-Vectors-and-Defences.md).

## 4. Why
Some flaws only appear when the app runs (misconfiguration, auth flows, headers). Runtime visibility catches what pre-release tests miss.

## 5. What it is
**Plain language.** DAST attacks a running copy like a hacker would; runtime security watches production for attacks.
**Technical definition.** *DAST* (for example OWASP ZAP) crawls and probes HTTP endpoints. *RASP/WAF/CWPP/SIEM* provide runtime defence and detection.

## 6. How it works
1. Deploy to an isolated staging environment with test data.
2. Run ZAP baseline (passive, quick) on every PR/deploy; full active scan nightly.
3. Provide authentication context so protected routes are tested.
4. Fail the build on agreed risk levels; triage false positives.
5. In production: WAF, Defender for Cloud, Sentinel analytics, alerts and playbooks.

![Animated diagram: 6. How it works](../images/07-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Deploy[Staging deploy] --> ZAP[ZAP baseline/active scan] --> Report[SARIF/HTML report] --> Gate{High findings?}
    Gate -->|yes| Block
    Gate -->|no| Prod[Prod] --> Mon[WAF + Defender + Sentinel] --> IR[Incident response]
```

</details>

### In short: security operations with Defender and Sentinel
| Tool | Question it answers |
|---|---|
| **Defender for Cloud** | What is badly configured or exposed, and is a workload under attack? |
| **Defender XDR** | What is happening across devices, email, identities and apps? |
| **Microsoft Sentinel** (SIEM and SOAR) | What do all the logs say together, and what should run automatically? |

SIEM collects and connects security logs. SOAR runs response steps. **Incident steps:** prepare, detect, contain, remove, recover, learn. Decide in advance who may disable an account or isolate a server at 3 a.m.

**Example rule (KQL):** many failed sign-ins followed by a success from the same address.
```kusto
let failed = SigninLogs
  | where TimeGenerated > ago(1h) and ResultType != "0"
  | summarize failures = count(), lastFail = max(TimeGenerated) by IPAddress, UserPrincipalName
  | where failures >= 10;
SigninLogs
| where TimeGenerated > ago(1h) and ResultType == "0"
| join kind=inner failed on IPAddress, UserPrincipalName
| where TimeGenerated > lastFail
| project TimeGenerated, UserPrincipalName, IPAddress, failures
```
Collect logs for a reason, because volume is the main cost. Test each rule, and close or tune the ones nobody acts on.

## 7. Need and when to use it
Web apps and APIs. **Never scan** systems without permission; do not run active scans against production without a plan.

## 8. Alternatives comparison
| Capability | Azure / GitHub | AWS | GCP | Other |
|---|---|---|---|---|
| DAST | ZAP (Action), Azure Load/Chaos not DAST | Inspector (limited), partners | Web Security Scanner | ZAP, Burp, Nuclei |
| Runtime protection | Defender for Containers/App Service, Front Door WAF | GuardDuty, WAF | Security Command Center, Cloud Armor | Falco |
| SIEM/SOAR | Microsoft Sentinel | Security Lake, Detective | Chronicle (Google SecOps) | Splunk, Elastic |

## 9. How to use it (hands-on, Azure first)
1. ZAP baseline in Actions:
```yaml
- name: ZAP baseline
  uses: zaproxy/action-baseline@v0.12.0   # verify current version
  with: { target: 'https://staging.example.com', fail_action: true }
```
2. For APIs: `zap-api-scan.py -t openapi.json -f openapi`.
3. Enable Defender for Cloud plans for your workload types; send logs to Sentinel; create an analytic rule for repeated 401/403 bursts.
4. Write a runbook: detect, contain, eradicate, recover, review.
- AWS: GuardDuty + WAF. GCP: Web Security Scanner + Cloud Armor.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Pipeline --> Stg[Staging] --> ZAP
    Prod --> FD[Front Door WAF] --> LA[Log Analytics] --> Sentinel --> Playbook[Logic App playbook: block IP, notify]
```

</details>

### Worked failure walkthroughs: finding and handling problems in a running system

**Scenario 1: a DAST scan finds a missing authorisation check.**
1. The dynamic scan against the staging site (never production without approval) logs in as user A and requests `/orders/1002`, which belongs to user B. It receives the data: an **insecure direct object reference**.
2. **Fix:** check ownership on the server for every request (`order.CustomerId == currentUser.Id`), return 404 or 403 otherwise. Add an automated test with two users.
3. Re-run the scan; the finding disappears. Add the test to the pipeline so it cannot return.

**Scenario 2: a runtime alert fires.** Defender for Cloud or a similar tool raises "suspicious process in container". Response outline:
1. **Contain:** isolate the workload (network policy deny, scale to zero, or cordon the node), preserve evidence (snapshot, logs).
2. **Investigate:** what ran, from which image, with which identity, what did it reach.
3. **Eradicate and recover:** rebuild from a clean image, rotate credentials the workload could access, redeploy.
4. **Learn:** fix the entry point, add detection, update the runbook.

**Scenario 3: a WAF rule blocks legitimate users (false positive).** Check the WAF log for the rule id and the request. Run the rule in detection mode, add a narrow exclusion for that parameter or path, re-enable prevention mode. Do not disable the whole rule set.

**Scenario 4: a scan crashes the staging system or floods data.** Scans send unusual input. Use a dedicated test environment with disposable data, set scan rate limits, and avoid destructive endpoints (or provide test-only accounts).

![Animated diagram: Animated diagram: runtime incident response](../images/07-15-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Runtime alert"] --> B["Contain: isolate workload, keep evidence"]
    B --> C["Investigate: process, identity, network"]
    C --> D["Eradicate: rebuild clean, rotate secrets"]
    D --> E["Recover: redeploy and monitor"]
    E --> F["Review: fix cause, add detection"]
```

</details>

| Situation | First action | Do not |
|---|---|---|
| DAST finding on staging | Reproduce, fix, add regression test | Ignore because "it is only staging" |
| Suspected compromise | Contain and preserve evidence | Delete everything immediately |
| WAF false positive | Narrow exclusion | Turn the WAF off |
| Leaked credential | Rotate | Only delete the commit |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Scans can load systems; isolate. |
| Security | Core. |
| Cost | Sentinel ingestion; scope logs. |
| Operations | Runbooks, on-call. |
| Performance | Schedule scans off-peak. |

## 12. Security, governance and cost
Written authorisation for scans; synthetic test data only; retention of security logs per policy. Check current pricing for Defender and Sentinel.

## 13. Common pitfalls and anti-patterns
- Unauthenticated scans that never reach protected areas.
- Active scans on production.
- Ignoring alerts, no playbooks.
- Treating DAST as complete coverage.

## 14. Solution Architect decision lens
**Trade-offs:** depth vs duration; log volume vs cost. **Ask:** SOC capacity? Regulated logging requirements? **Checklist:** [ ] authenticated DAST [ ] gates [ ] WAF [ ] detection rules [ ] runbook.

## 15. Glossary
- **DAST:** testing the running application from outside.
- **ZAP:** a free tool for testing a running web application.
- **WAF:** a firewall that filters harmful web requests.
- **SIEM:** collects security logs and finds attacks in them.
- **SOAR:** automates the response to security alerts.
- **CWPP:** protection for servers and containers while they run.
- **RASP:** protection built into the running application.
- **Incident response:** the steps from detection to recovery.
- **Playbook:** prepared steps for one kind of incident.
- **SARIF:** a common file format for scan results.

## 16. Self-check questions and an exercise
1. DAST vs SAST?
2. Why give ZAP credentials?
3. Name two runtime controls.
**Exercise.** Create an alert for credential stuffing.
**Answers.** 1) Black-box on running app vs source analysis. 2) To reach authenticated functionality. 3) WAF and SIEM detection. Exercise: KQL on sign-in failures per IP/user over 10 minutes with threshold.

## 17. Further reading
- [zaproxy.org](https://zaproxy.org) documentation.
- Microsoft Learn: [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/) (verify).

## 18. Gaps identified and filled
**Also covered:** Runtime/shift-right, SIEM playbook, authorisation.

---
**Previous:** [SAST and SCA](14-SAST-and-Software-Composition-Analysis.md) · **Next:** [Security operations: Defender for Cloud, Defender XDR and Sentinel](16-Security-Operations-Defender-and-Sentinel.md) · [Learning path](../LEARNING-PATH.md)
