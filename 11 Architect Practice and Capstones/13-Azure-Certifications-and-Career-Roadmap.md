# 13 Azure certifications and career roadmap

**Step 184 of 204** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 2 h


> Information reflects December 2026. Certification names, codes and prerequisites change often (exams are retired and replaced): verify every item on Microsoft Learn before booking. Not career advice. Information reflects December 2026.

## 1. Title and learning goals
- Map certifications to this roadmap.
- Plan a sequence for a Microsoft-background learner targeting Solution Architect.
- Use hands-on projects as evidence.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None.

## 4. Why
Certifications structure learning and signal knowledge; for a solution architect they complement real design experience.

## 5. What it is
**Plain language.** A suggested exam path that matches the study folders.
**Technical definition.** Role-based Microsoft certifications (Fundamentals, Associate, Expert, Specialty), plus optional AWS/GCP architect certifications and TOGAF for enterprise architecture.

## 6. How it works
Suggested path (verify codes):
| Stage | Certification (verify) | Matches roadmap |
|---|---|---|
| Foundation | AZ-900 Azure Fundamentals | steps 1, 12 |
| Admin core | AZ-104 Azure Administrator | steps 13–19, 67 |
| Architect | AZ-305 Azure Solutions Architect Expert | System Design, steps 20 and 21, Data and Integration |
| Security | SC-500 Cloud and AI Security Engineer (replaced AZ-500, retired 31 August 2026), SC-100 Cybersecurity Architect | Auth, DevSecOps, Zero Trust |
| AI | AI-901 (Azure AI Fundamentals exam, replaced AI-900), AI-103 Azure AI Apps and Agents Developer (replaced AI-102, retired 30 June 2026) | AI folders |
| Data | DP-600/DP-700 (Fabric) or successors | Data Platform |
| Developer (optional) | AI-200 Azure AI Cloud Developer (replaced AZ-204, retired 31 July 2026) | DotNET, steps 15, 23, 123 |
| DevOps | AZ-400 | steps 17 and 18, Platform |
| Multi-cloud | AWS Solutions Architect Associate/Professional; Google Professional Cloud Architect | AWS folder |
| Enterprise | TOGAF Foundation/Certified | step 22 |

![Animated diagram: 6. How it works](../images/11-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    AZ900[AZ-900] --> AZ104[AZ-104] --> AZ305[AZ-305] --> SC100[SC-100 / specialty]
    AZ104 --> AZ400[AZ-400]
    AZ305 -.optional.-> AWS[AWS SAA] & GCP[GCP PCA]
```

</details>

## 7. Need and when to use it
Take exams after hands-on practice in the matching folder. **Avoid** collecting certificates without projects.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Architect certification | AZ-305 | AWS Solutions Architect Associate/Professional | Professional Cloud Architect | TOGAF |
| Learning platform | Microsoft Learn | AWS Skill Builder | Google Cloud Skills Boost | Pluralsight, A Cloud Guru (verify) |
| Practice | Learn sandboxes, free account | Free tier | Free tier | Home lab |

With Microsoft experience, start at AZ-104/AZ-305; add AWS/GCP associate level to speak credibly about alternatives.

## 9. How to use it (hands-on, Azure first)
1. Check each exam's skills outline on Microsoft Learn; map to roadmap documents.
2. Schedule study blocks from the hours in each README.
3. Build a portfolio: three architecture packs (C4 + ADRs + WAF review) from the capstones.
4. Use official practice assessments; keep a gap log.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Study[Roadmap folder] --> Lab[Hands-on lab] --> Pack[Architecture pack in portfolio] --> Exam[Exam] --> Real[Real project]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Plan study buffer. |
| Security | Never share exam content or use dumps. |
| Cost Optimization | Exam fees and time are a cost: plan (check current fees). |
| Operational Excellence | Weekly review habit. |
| Performance Efficiency | Spaced repetition. |

## 12. Security, governance and cost
Exam integrity rules; do not use cheating material.

## 13. Common pitfalls and anti-patterns
- Exam dumps.
- Studying only the exam outline, not building.
- Ignoring retirement dates: AZ-204, AZ-500 and AI-102 all retired in 2026, so older study guides point to exams you can no longer book.
- No portfolio.

## 14. Solution Architect decision lens
**Trade-offs:** breadth vs depth. **Stakeholder questions:** Which employers value which certifications? What is the timeline? **Checklist:** [ ] target role [ ] exam list verified [ ] study calendar [ ] portfolio.

## 15. Glossary
- **Fundamentals:** the entry level of Microsoft certification.
- **Associate:** the level for people who do the job.
- **Expert:** the highest role-based level.
- **Specialty:** a certificate for one narrow area.
- **Skills outline:** the official list of exam topics.
- **Renewal:** the free yearly online check that keeps a certificate valid.
- **Portfolio:** examples of your work that you can show.

## 16. Self-check questions and an exercise
1. Which exam suits the Azure Solutions Architect Expert?
2. Why build a portfolio?
3. How verify a current exam code?

**Exercise.** Create a 6-month study plan from the READMEs.

**Answers.** 1) AZ-305 (verify prerequisites). 2) Demonstrates applied skill. 3) Microsoft Learn certification pages. Exercise: month 1 cloud foundations, 2 system design, 3 security, 4 data/AI, 5 practice exams, 6 capstone and exam.

## 17. Further reading
- [Microsoft Learn: exam and assessment lab retirement](https://learn.microsoft.com/en-us/credentials/support/retired-certification-exams)
- aws.amazon.com/certification (verify)

## 18. Gaps identified and filled
**Also covered:** marked for verification because exams change.

---
**Stage 11 checkpoint.** Present one capstone in 15 minutes, using the templates, to someone who will challenge it.

**Previous:** [Capstone C worked answer: B2B SaaS analytics](12-Capstone-C-Worked-Answer-B2B-SaaS-Analytics.md) · **Next:** [System design for AI apps: scaling, caching, deployment and interview guide](../12%20Interview%20Preparation/01-System-Design-Interview-for-AI-Apps.md) · [Learning path](../LEARNING-PATH.md)
