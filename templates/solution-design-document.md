# Solution design: <name>

- **Version and date:** <0.1, YYYY-MM-DD>  |  **Author:** <name>  |  **Reviewers:** <names>
- **Status:** Draft | In review | Approved

## 1. Summary
<Five sentences: the problem, the users, the solution, the biggest risk, the decision you need.>

## 2. Scope
| In scope | Out of scope |
|---|---|
| <...> | <...> |

**Assumptions:** <numbered, so that people can challenge them>

## 3. Requirements
**Must do:** <short list of user outcomes>

| Quality | Target | How we will measure it |
|---|---|---|
| Availability | <99.9% a month> | <uptime test> |
| Speed | <95% under 2 s> | <load test> |
| Recovery | <RTO, RPO> | <restore test> |
| Load | <normal and peak> | <load test> |
| Security and privacy | <data class, region, rules> | <review> |

## 4. Design
**Context diagram:** <users and outside systems>

**Main parts**
| Part | Job | Technology | Owner |
|---|---|---|---|
| <...> | <...> | <...> | <...> |

**One important flow, step by step:** <1, 2, 3 ...>

## 5. Data
<What is stored, where, how long, who owns it, how it is deleted.>

## 6. Security
<Sign-in, permissions, service identities, secrets, network, main threats and controls.>

## 7. What can fail
| Failure | What users see | What we do |
|---|---|---|
| <...> | <...> | <...> |

## 8. Delivery and operation
<Environments, pipeline, release and rollback, monitoring, alerts, on-call, support.>

## 9. Cost
<Drivers and range. Link the cost estimate.>

## 10. Decisions, risks and open questions
| Item | Type | Owner | Due |
|---|---|---|---|
| <...> | Decision, risk or question | <...> | <...> |
