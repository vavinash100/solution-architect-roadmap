# 13 Secrets management and secret scanning

**Step 107 of 218** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 2 h


> Information reflects December 2026. **Verify:** examples often pin gitleaks `rev: v8.30.1`; the README retrieved showed `v8.24.2`. Check the releases page for the current tag before pinning.

## 1. Title and learning goals
- Prevent secrets from entering Git and respond when one leaks.
- Use pre-commit, CI and push-protection scanning.
- Move to short-lived identity-based access.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Pipeline](09-Secure-Pipeline-and-Tooling.md); [Service and API security](../04%20APIs%20Identity%20and%20Security/15-Service-and-API-Security.md).

## 4. Why
Once a secret is committed, it lives in history and forks; bots scrape public repos within minutes. Deleting the commit is not remediation; the secret must be revoked.

## 5. What it is
**Plain language.** Keeping passwords, keys and tokens out of code and catching them if they slip in.
**Technical definition.** Secret scanners match patterns and entropy in diffs and history; push protection blocks pushes containing known secret formats.

**Analogy.** A key under the doormat. Everybody knows that it is a bad idea, and it is convenient. A password in the code is the same: one key, in a well-known place, copied every time someone clones the repository.

**From worst to best:**

| Where is the secret? | Problem |
|---|---|
| In the code | Everyone with the code has it, for ever |
| In a settings file on the server | It ends up in backups and images |
| In an environment variable | It appears in crash reports and logs |
| In Key Vault, read at start | Good: controlled, recorded, replaceable |
| **There is no secret** (managed identity) | Best: nothing can leak |

## 6. How it works
1. Developer machine: pre-commit hook scans staged changes.
2. Server: push protection and CI scan the full history periodically.
3. If a secret leaks: revoke/rotate first, then clean history if needed, then review logs for misuse.
4. Prevention: Key Vault references, managed identities, `.env` in `.gitignore`, templates with placeholders.

![Animated diagram: 6. How it works](../images/07-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[git commit] --> Hook[pre-commit: gitleaks] -->|clean| Push[git push] --> PP[Push protection] --> CI[CI scan] --> Repo
    Hook -.secret found.-> Block[Blocked]
    Repo -.leak found.-> Rotate[Rotate secret, audit use]
```

</details>

### Walk through it: replace a key without downtime
A payment provider gives the shop a key. It must be replaced every 90 days, while customers are buying. The trick is that **two keys are valid at the same time**:

1. Create key B at the provider. Key A still works.
2. Store key B in Key Vault as a new version.
3. The application reads the new version, by itself within minutes or after a restart.
4. Watch the provider's page until nobody uses key A any more.
5. Delete key A.

If you delete the old key first, you cause an outage. If you never do step 5, you have changed nothing. If a system allows only one key at a time, plan a short maintenance window.

## 7. Need and when to use it
All repositories. Pair detection with elimination (identity-based access).

## 8. Alternatives comparison
| Capability | Azure / GitHub | AWS | GCP | Other |
|---|---|---|---|---|
| Scanner | GitHub secret scanning + push protection, Defender for DevOps | Third-party scanner; Amazon Macie for data in S3 | Sensitive Data Protection (data, not repos) | gitleaks, TruffleHog, detect-secrets |
| Store | Key Vault | Secrets Manager | Secret Manager | Vault |
| Rotation | Key Vault rotation policies, Event Grid | Secrets Manager rotation | Secret Manager rotation | Vault dynamic secrets |

## 9. How to use it (hands-on, Azure first)
1. `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.x.y        # replace with the current release tag (verify)
    hooks:
      - id: gitleaks
```
2. `pip install pre-commit && pre-commit install`.
3. Add a custom allow-list file `.gitleaks.toml` only for reviewed false positives.
4. Enable GitHub push protection in repo/org settings.
5. Leak runbook: revoke, rotate, check Key Vault/Sign-in logs, notify owners, then rewrite history only if required.
- AWS: Secrets Manager rotation with Lambda. GCP: Secret Manager versions.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App -->|managed identity| KV[Key Vault]
    Dev --> Hook[gitleaks pre-commit]
    CI --> Scan[gitleaks + push protection]
    KV -->|near expiry| EG[Event Grid] --> Rot[Rotation]
```

</details>

### Worked failure walkthrough: the key that was public for 11 minutes
1. **10:02.** Ravi pushes a commit to a public repository. It contains a storage key.
2. **10:04.** A robot finds it. Attackers scan public code all the time, and two minutes is realistic.
3. **10:13.** Ravi sees it, deletes the line and pushes again. He is relieved. **The key is still valid, and it is still in the history.**
4. **Signal, next morning.** Large downloads from an unknown country.

**The right order:**
1. **Make the key useless.** Replace it now, even if something breaks for a moment.
2. **Look at what happened.** Check the access logs from the time of the commit.
3. **Tell** the owner of the data and the security contact.
4. **Clean the history,** only if there is a reason. It protects nothing, because copies exist.
5. **Prevent.** Push protection, so that the push is refused at 10:02. And better still: a managed identity, so that there is no key.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Rotation must not break apps; test it. |
| Security | Core. |
| Cost | Low. |
| Operations | Leak runbook, exceptions process. |
| Performance | Hook runs seconds. |

## 12. Security, governance and cost
Inventory secrets; owners and expiry; ban shared accounts; review allow-lists.

## 13. Common pitfalls and anti-patterns
- "We deleted the commit."
- Bypassing hooks with `--no-verify` habitually.
- Secrets in CI logs.
- Real secrets in example files.

## 14. Solution Architect decision lens
**Trade-offs:** developer friction vs leak risk. **Ask:** Which secrets cannot be replaced by identity? **Checklist:** [ ] hook [ ] push protection [ ] CI scan [ ] rotation [ ] runbook.

## 15. Glossary
- **Secret:** a value that must stay hidden, such as a password.
- **Entropy:** how random a text is; secrets have high entropy.
- **Push protection:** blocks a push that contains a secret.
- **Rotation:** replacing a key or token regularly.
- **Managed identity:** an identity that Azure creates and looks after for your application, with no password to store.
- **Allow-list:** only what is on the list is permitted.
- **History rewrite:** removing something from every old commit.

## 16. Self-check questions and an exercise
1. First action after a leak?
2. Why not just delete the file?
3. What replaces many secrets?
**Exercise.** Write the leak runbook steps.
**Answers.** 1) Revoke/rotate. 2) History and clones retain it. 3) Managed identities/OIDC. Exercise: revoke, rotate, audit, notify, clean history, add prevention.

## 17. Further reading
- GitHub Docs: Secret scanning (verify).
- gitleaks repository README ([github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)).
- [About push protection](https://docs.github.com/code-security/secret-scanning/introduction/about-push-protection) (GitHub Docs, verify) and [Azure Key Vault best practices](https://learn.microsoft.com/azure/key-vault/general/best-practices) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** Leak runbook, rotation, version pin caveat.

---
**Previous:** [Threat modelling](12-Threat-Modelling.md) · **Next:** [SAST and SCA](14-SAST-and-Software-Composition-Analysis.md) · [Learning path](../LEARNING-PATH.md)
