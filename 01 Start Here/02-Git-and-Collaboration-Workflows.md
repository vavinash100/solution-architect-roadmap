# 02 Git and collaboration workflows

**Step 2 of 219** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain a commit, a branch and a merge to someone who has never used Git.
- Work safely with other people through branches and pull requests.
- Resolve a merge conflict, and get back work you thought you had lost.
- Choose a branching strategy for a team.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
None. Install [Git](https://git-scm.com/downloads) to follow along. **Later, to go deeper:** [IaC: Bicep and Terraform](../02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md) (step 17).

## 4. Why
Without Git, a team shares files like `price-final.xlsx`, `price-final-2.xlsx` and `price-final-REALLY.xlsx`. Nobody knows which one is live, who changed what, or how to go back.

Git answers three questions: **what changed, who changed it, and why**. Architects need it for more than code. Infrastructure definitions, API contracts, diagrams and decision records all belong in Git, where a change can be reviewed before it is real.

## 5. What it is
**Plain language.** Git is a save button with a memory. Each save has a message, and you can return to any of them.

**Analogy.** Think of a book written by several authors. The printed book is `main`. Each author takes a copy home and works on a chapter (a **branch**). When the chapter is ready, the others read it (a **pull request**). Then it goes into the book (a **merge**).

**Technical definition.** Git is a *distributed version control system*. Every person has a full copy of the history. A **commit** is a snapshot of your files that points to the commit before it. A **branch** is a movable name for one commit.

**Git and GitHub are different things.** Git is the tool on your computer. GitHub, Azure Repos and GitLab are websites that host a shared copy and add reviews, checks and permissions.

## 6. How it works
### The four places a change can be
| Place | What it holds | Command that moves the change on |
|---|---|---|
| Working folder | The files you are editing | `git add` |
| Staging area | What will go into the next commit | `git commit` |
| Local repository | Your commits, on your computer | `git push` |
| Remote repository | The shared copy, for example on GitHub | (others `git pull` it) |

**The staging area** confuses many beginners. It lets you change five files but commit only the two that belong together.

### A branch, step by step
![Animated diagram: 6. How it works](../images/01-02-1.svg)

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

A branch is cheap: it is only a name. Create one for each piece of work, keep it short, and delete it after the merge.

### Merge or rebase?
Both bring two lines of work together.

| | Merge | Rebase |
|---|---|---|
| What it does | Adds a commit that joins the two lines | Replays your commits on top of the latest `main` |
| History | Shows what really happened | A straight line, easier to read |
| Risk | None to others | It **rewrites commits** |
| Rule | Always safe | Only on a branch that nobody else uses |

### The commands you use every day
| I want to | Command |
|---|---|
| See what I changed | `git status`, then `git diff` |
| Start new work | `git switch -c feature/name` |
| Save a step | `git add <file>`, then `git commit -m "Why, in one line"` |
| Share it | `git push -u origin feature/name` |
| Get other people's work | `git pull` |
| Put work aside for a moment | `git stash`, later `git stash pop` |
| See the history | `git log --oneline --graph` |

**Good commit messages say why.** "Fix bug" helps nobody. "Round tax to two decimals, invoices were rejected" helps the person who reads it in two years.

## 7. Need and when to use it
Use Git for every text file that more than one person, or your future self, will need.

**Which branching strategy?**

| Strategy | How it works | Suits |
|---|---|---|
| **Trunk-based** | Short branches, merged into `main` within a day or two | Teams that release often. The best default |
| **GitHub flow** | One branch per change, a pull request, then deploy | Small teams and web applications |
| **GitFlow** | Long-lived `develop`, `release` and `hotfix` branches | Products with several supported versions, such as installed software |

**Do not** store passwords in Git, or large files such as videos (use Git LFS or storage).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Hosted Git | GitHub, Azure Repos | CodeCommit, GitHub | Secure Source Manager, GitHub | GitLab, Bitbucket |
| Build and deploy | GitHub Actions, Azure Pipelines | CodePipeline, CodeBuild | Cloud Build | Jenkins, GitLab CI |
| Protect `main` | Branch rules, required reviewers | Approval rules | Branch protection | GitLab protected branches |

**Status notes, checked December 2026.** AWS closed CodeCommit to new customers in 2024 and [opened it again in November 2025](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability). Google's older Cloud Source Repositories has been closed to new customers since June 2024.

**How to choose.** Use the host your organisation already has. On Azure, new teams often pick GitHub; Azure Repos is a good choice when the team already plans work in Azure DevOps.

## 9. How to use it (hands-on, Azure first)
**Goal:** cause a merge conflict on purpose, and fix it. Everything runs on your own computer.

**1. Create a repository with one file.**
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

git init -b main shop
cd shop
echo "delivery_fee = 40" > prices.txt
git add prices.txt
git commit -m "Add delivery fee"
```

**2. Change the same line in two places.**
```bash
git switch -c feature/free-delivery
echo "delivery_fee = 0" > prices.txt
git commit -am "Make delivery free"

git switch main
echo "delivery_fee = 50" > prices.txt
git commit -am "Raise delivery fee"
```

**3. Merge, and read what Git says.**
```bash
git merge feature/free-delivery
```
```text
Auto-merging prices.txt
CONFLICT (content): Merge conflict in prices.txt
Automatic merge failed; fix conflicts and then commit the result.
```

**4. Open `prices.txt`.** Git shows both versions:
```text
<<<<<<< HEAD
delivery_fee = 50
=======
delivery_fee = 0
>>>>>>> feature/free-delivery
```
The top part is the branch you are on. The bottom part is the branch coming in. **Git is not broken. It is asking you a business question:** what should delivery cost? Ask the two people.

**5. Keep the right line, delete the three marker lines, and finish.**
```bash
echo "delivery_fee = 0" > prices.txt
git add prices.txt
git commit -m "Merge free delivery"
git log --oneline --graph
```
```text
*   ddb8d9f Merge free delivery
|\
| * cc2df94 Make delivery free
* | 82dc3aa Raise delivery fee
|/
* 8752470 Add delivery fee
```
Your commit codes will be different. To give up in the middle of a merge, use `git merge --abort`.

**On GitHub or Azure Repos,** push the branch and open a pull request instead of merging on your computer. Then protect `main`: require a pull request, at least one approval, and passing checks.

## 10. Architecture patterns and a reference scenario
**Pattern: nothing reaches `main` without checks and a second person.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[Feature branch] --> PR[Pull request] --> CI[Checks: tests, scans] --> Rev[Review] --> Main[main] --> Deploy[Deploy pipeline]
```

</details>

**One repository or many?**

| | One repository (monorepo) | One per service |
|---|---|---|
| Change across services | One pull request | Several, in the right order |
| Permissions | Harder to separate | Simple |
| Build time | Needs tools that build only what changed | Naturally small |
| Suits | Closely related parts, one team | Independent teams |

**Reference scenario.** The shop has four developers. It uses one repository with folders `web`, `api`, `infra` and `docs/decisions`. Branches live for a day or two. A `CODEOWNERS` file asks the lead to review every change in `infra`.

### Worked failure walkthroughs
![Animated diagram: How a merge conflict happens](../images/01-02-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    B[main: fee is 40] -->|1| A[Asha: fee is 50]
    B -->|2| R[Ravi: fee is 0]
    A -->|3| G{Git merge}
    R -->|4| G
    G -->|5. conflict| H[A person decides]
    H -->|6. commit| M[Fee is 0]
```

</details>

**1. "I lost my work."** Someone runs `git reset --hard HEAD~1` and a commit disappears from the log.
- *Do not panic, and do not close the folder.* Git keeps a private diary of where you have been.
```bash
git reflog
```
```text
82dc3aa HEAD@{0}: reset: moving to HEAD~1
ddb8d9f HEAD@{1}: commit (merge): Merge free delivery
```
- *Recover:* `git branch rescue ddb8d9f` puts a name on the lost commit. It is back.
- *Limit:* this saves commits. Changes that were never committed are gone. Commit often.

**2. A bad change is already on `main`.**
- *Wrong fix:* resetting `main` and force-pushing. Everyone else now has a different history.
- *Right fix:* `git revert <commit>` adds a new commit that undoes the old one. For a merge commit, use `git revert -m 1 <commit>`.
- *Watch out:* after you revert a merge, merging the same branch again brings nothing back. Revert the revert first.

**3. A password was committed.**
- *Wrong fix:* deleting it in the next commit. It is still in the history, and may already be copied.
- *Right order:* (1) **replace the password now**, (2) check the logs for use of the old one, (3) only then clean the history if you must, (4) turn on secret scanning with push protection.

## 11. Well-Architected view
| Pillar | What Git gives you |
|---|---|
| Reliability | A known good version to return to |
| Security | Reviewed changes, and a record of who did what |
| Cost optimization | Small changes are cheaper to fix than large ones |
| Operational excellence | Infrastructure and documents change the same way as code |
| Performance efficiency | Small repositories and shallow clones keep builds fast |

## 12. Security, governance and cost
- **Turn on multifactor authentication** for every account that can push.
- **Give the least access:** read for most, write for the team, admin for two or three.
- **Use secret scanning** and block pushes that contain secrets.
- **Let pipelines sign in with federated identity,** not with a stored password. You will meet this in [CI/CD and deployment strategies](../02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md).
- **Remove people the day they leave.**
- **Cost drivers:** user licences, build minutes and large file storage. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Force push to a shared branch | Other people's commits vanish | Block force push on `main` |
| Branches that live for weeks | Painful merges | Merge small parts every day or two |
| One huge commit called "changes" | Nobody can review it | One idea per commit |
| Passwords or `.env` files in Git | A leak that stays in the history | `.gitignore` and secret scanning |
| Approving without reading | The check exists only on paper | Keep pull requests small enough to read |

## 14. Solution Architect decision lens
**Trade-offs.** More checks mean safer changes and slower flow. One repository makes wide changes easy; many make teams independent.

**Ask:** How often do we release? How many versions do we support? Must an auditor see who approved what? How large is a normal pull request?

**Checklist:**
- [ ] `main` protected: pull request, approval, checks, no force push.
- [ ] A branching strategy written down in one paragraph.
- [ ] Secret scanning on.
- [ ] Owners set for sensitive folders.
- [ ] Decision records kept next to the code.

## 15. Glossary
- **Repository:** a folder whose history Git keeps.
- **Commit:** a saved snapshot with a message.
- **Branch:** a movable name for a line of work.
- **HEAD:** where you are now, usually the latest commit of your branch.
- **Staging area:** the changes chosen for the next commit.
- **Remote:** a shared copy of the repository, often named `origin`.
- **Clone:** a full copy of a repository on your computer.
- **Fork:** your own copy of someone else's repository on the server.
- **Merge:** joining two lines of work.
- **Rebase:** replaying your commits on top of another branch.
- **Merge conflict:** two changes to the same lines that a person must settle.
- **Pull request:** a request to merge, with review and checks.
- **Tag:** a fixed name for one commit, often a release such as `v1.0.0`.
- **Reflog:** Git's private record of where HEAD has been.
- **Revert:** a new commit that undoes an earlier one.

## 16. Self-check questions and an exercise
1. What is the difference between Git and GitHub?
2. When is it safe to rebase?
3. Why does Git report a conflict instead of choosing for you?
4. You committed a password five minutes ago. What is the first thing to do?
5. How do you undo a bad commit that others already have?

**Exercise.** Follow section 9. Then run `git reset --hard HEAD~1` and recover the merge with `git reflog`. Write the steps down as a short guide for a colleague.

**Answers.** 1) Git is the tool; GitHub hosts a shared copy and adds reviews. 2) When nobody else uses the branch. 3) Both changes touch the same lines, and only people know which is right. 4) Replace the password. 5) `git revert`, not a reset and force push. Exercise: find the merge in the reflog, then `git branch rescue <code>` or `git reset --hard <code>`.

## 17. Further reading
- [Pro Git](https://git-scm.com/book/en/v2), the free official book. Chapters 2 and 3 are enough to start.
- [About protected branches](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) (GitHub Docs, verify).
- [Trunk-based development](https://trunkbaseddevelopment.com/) (verify).

## 18. Gaps identified and filled
**Also covered:** recovering lost commits, undoing a merge, and leaked passwords. The commands in section 9 and the reset and recovery in section 10 were run with Git, and the outputs are real.
**Verify:** the names of branch rules on your Git host.

---
**Previous:** [Cloud fundamentals and shared responsibility](01-Cloud-Fundamentals-and-Shared-Responsibility.md) · **Next:** [Python for cloud and AI engineers](03-Python-for-Cloud-and-AI-Engineers.md) · [Learning path](../LEARNING-PATH.md)
