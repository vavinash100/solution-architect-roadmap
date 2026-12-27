# 04 Git and collaboration workflows

**Step 2 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Use core Git commands, branching, merging and rebasing.
- Run a pull-request workflow with protected branches.
- Choose a branching strategy.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None. **Later, to go deeper:** [IaC: Bicep and Terraform](../01%20Cloud%20Architecture%20Foundations/07-Infrastructure-as-Code-Bicep-and-Terraform.md) (step 17).

## 4. Why
This document covers Git features, setup, workflow, commands, branching/merging, remotes, stash, config, .gitignore, diff, rebase, tags/releases, submodules and workflows. Git is the source of truth for code, infrastructure and documentation (GitOps, ADRs).

## 5. What it is
**Plain language.** A tool that records every change to files so you can compare, undo and collaborate.
**Technical definition.** Distributed version control: commits form a graph; branches are movable pointers; remotes sync repositories.

## 6. How it works
![Animated diagram: 6. How it works](../images/04-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
gitGraph
    commit id: "init"
    branch feature/login
    checkout feature/login
    commit id: "add login"
    commit id: "tests"
    checkout main
    merge feature/login
    commit id: "release v1.0" tag: "v1.0"
```

</details>
Core flow: `git clone` → `git switch -c feature/x` → edit → `git add` → `git commit` → `git push` → pull request → review/CI → merge.
Merge preserves history; rebase rewrites a branch onto a new base for linear history (never rebase shared branches).

## 7. Need and when to use it
Always. Trunk-based development with short-lived branches suits CI/CD; GitFlow suits scheduled releases.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hosting | GitHub, Azure Repos | CodeCommit (verify availability), GitHub | Cloud Source Repositories (closed to new customers), GitHub | GitLab, Bitbucket |
| CI | GitHub Actions, Azure Pipelines | CodePipeline, GitHub Actions | Cloud Build | Jenkins, GitLab CI |
| Policy | Branch policies, CODEOWNERS | same via GitHub | same via GitHub | branch protection |

Use GitHub or Azure Repos with branch protection and required reviews; verify current status of provider-native repos before adopting.

## 9. How to use it (hands-on, Azure first)
```bash
git clone https://github.com/<org>/<repo>.git
git switch -c feature/add-docs
git add docs/ && git commit -m "Add architecture decision record"
git push -u origin feature/add-docs
git stash; git stash pop      # park work temporarily
git tag -a v1.0.0 -m "First release"
```
Set `.gitignore` for `.env`, `.venv`, build output; enable branch protection (PR + status checks) on `main`.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[Feature branch] --> PR[Pull request] --> CI[Checks: tests, scans] --> Rev[Review] --> Main[main] --> Deploy[Deploy pipeline]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Tags and releases allow rollback. |
| Security | Protected branches, signed commits, secret scanning. |
| Cost Optimization | Shallow clones and LFS for big files. |
| Operational Excellence | Conventional commits, templates. |
| Performance Efficiency | Monorepo vs multi-repo trade-offs. |

## 12. Security, governance and cost
Never commit secrets (rotate if you do; history keeps them); enable secret scanning; least-privilege repo access.

## 13. Common pitfalls and anti-patterns
- Force-pushing shared branches.
- Giant commits.
- Committing binaries/secrets.
- Long-lived branches.

## 14. Solution Architect decision lens
**Trade-offs:** branching strategy vs release cadence. **Stakeholder questions:** How many teams? Release frequency? Compliance approvals? **Checklist:** [ ] branch protection [ ] CI gates [ ] CODEOWNERS [ ] secret scanning.

## 15. Glossary
- Commit; branch; merge; rebase; remote; pull request; tag; stash; fork; submodule.

## 16. Self-check questions and an exercise
1. Merge vs rebase?
2. What does `git stash` do?
3. Why branch protection?

**Exercise.** Resolve a merge conflict in a practice repository and document the steps.

**Answers.** 1) Preserve history vs linear history by rewriting. 2) Temporarily shelves uncommitted changes. 3) Enforces review and passing checks. Exercise: merge, edit conflict markers, `git add`, `git commit`.

## 17. Further reading
- git-scm.com/book (Pro Git)
- GitHub docs: protected branches (verify)

## 18. Gaps identified and filled
**Also covered:** branching strategy, security, CI link.

---
**Previous:** [Cloud fundamentals and shared responsibility](../01%20Cloud%20Architecture%20Foundations/01-Cloud-Fundamentals-and-Shared-Responsibility.md) · **Next:** [Python for cloud and AI engineers](01-Python-for-Cloud-and-AI-Engineers.md) · [Learning path](../LEARNING-PATH.md)
