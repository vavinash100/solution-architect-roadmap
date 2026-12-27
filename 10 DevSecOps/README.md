# DevSecOps

> Information reflects December 2026. GitHub/Azure first.

| # | Step | Document | Study time |
|---|---|---|---|
| 01 | 98 | [Foundations: shift left/right, CIA, CVSS](01-DevSecOps-Foundations.md) | 2 h |
| 02 | 99 | [Secure pipeline and tooling](02-Secure-Pipeline-and-Tooling.md) | 3 h |
| 03 | 101 | [OWASP Top 10:2025 and secure coding](03-OWASP-Top-10-and-Secure-Coding.md) | 3 h |
| 04 | 102 | [Threat modelling](04-Threat-Modelling.md) | 3 h |
| 05 | 103 | [Secrets management](05-Secrets-Management.md) | 2 h |
| 06 | 104 | [SAST and SCA](06-SAST-and-Software-Composition-Analysis.md) | 3 h |
| 07 | 105 | [DAST and runtime security](07-DAST-and-Runtime-Security.md) | 3 h |
| 08 | 107 | [Secure SDLC (SSDLC) and NIST SSDF](08-Secure-SDLC-and-NIST-SSDF.md) | 3 h |
| 09 | 100 | [Testing strategy: levels, pipeline gates, contract and load tests](09-Testing-Strategy.md) | 3 h |
| 10 | 106 | [Security operations: Defender for Cloud, Defender XDR and Sentinel](10-Security-Operations-Defender-and-Sentinel.md) | 3 h |

Total about 28 hours. Follow the **Step** numbers: they come from the [learning path](../LEARNING-PATH.md), which moves between folders so that each topic builds on the last.

**Corrections:** a commonly copied YAML line, `on: [pusb, pull_request]`, should read `push`. OWASP Top 10:2025 names were checked on owasp.org. The gitleaks pre-commit `rev` often quoted (`v8.30.1`) could not be verified; check the releases page.

**Status:** Written 10 of 10.
