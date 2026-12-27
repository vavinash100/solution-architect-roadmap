# Scenario questions: identity, security and DevSecOps

**Step 203 of 219** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. All 10 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 10 situation-based questions on authentication, authorisation, secure delivery and incident response.
- Ask about constraints before proposing a design.
- Give a recommendation, its trade-off and how it can fail.

## 2. Level path
- **Novice:** read each situation, then open the answer. **Practitioner:** answer aloud first. **Architect:** add cost, operations and an alternative.

## 3. Prerequisites
The study document linked under each scenario.

## 4. Why
Definition questions test memory. Scenario questions test judgement: what you ask, what you do first and what you give up.

## 5. What it is
**Plain language.** A short story about a system with a problem or a goal, followed by the question an interviewer would ask.
**Technical definition.** Situation, question, expected points, follow-up, a sign of a weak answer and a study link.

## 6. How it works
1. Read the situation and restate it in your own words.
2. Ask about users, scale, limits and what must not happen.
3. Offer two options and recommend one.
4. Say what it costs and how it fails.
5. Invite the follow-up.

![Animated diagram: answering a scenario question](../images/12-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[Read the situation] --> C[Ask about constraints] --> O[Offer options] --> R[Recommend and give the trade-off] --> F[Say how it can fail]
    F -.follow-up.-> C
```

</details>

## 7. Need and when to use it
Use after studying the linked topics, and again a week later. Do not memorise the bullets.

## 8. Alternatives comparison
When a scenario uses Azure names, be ready with these equivalents.

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed web apps | App Service, Container Apps | Elastic Beanstalk, ECS on Fargate | Cloud Run | Docker on a VM |
| Messaging | Service Bus, Event Hubs, Event Grid | SQS, SNS, Kinesis, EventBridge | Pub/Sub, Eventarc | RabbitMQ, Kafka |
| API gateway | API Management | API Gateway | Apigee, API Gateway | Kong |
| Identity | Microsoft Entra ID | IAM, Cognito | Cloud IAM, Identity Platform | Keycloak |

## 9. How to use it (hands-on, Azure first)
1. Set a timer for five minutes per scenario.
2. Draw the design before speaking about products.
3. Build a small lab for one scenario you struggled with and break it on purpose. Delete the resources afterwards.

## 10. Architecture patterns and a reference scenario
### Scenario 1: A key is on GitHub

**Situation.** A developer pushed a storage account key to a public repository an hour ago.

**Question.** What do you do, in order?

<details><summary>What a strong answer covers</summary>

- Treat it as used: rotate or revoke the key first.
- Check access logs for use since the push.
- Then clean history; deleting the file alone does not remove the secret.
- Prevent repeats: push protection, secret scanning and managed identity instead of keys.

**Follow-up:** Rotating the key broke three applications. What does that reveal?<br>**Answer:** No inventory of consumers and shared keys; move to per-app identity.

**Weak answer:** Deletes the commit and keeps the key.

**Study:** [DevSecOps: Secrets Management](../07%20Containers%20Delivery%20and%20DevSecOps/13-Secrets-Management.md)

</details>

### Scenario 2: Valid token, wrong API

**Situation.** A token issued for the profile API is accepted by the payments API.

**Question.** What is wrong and how do you fix it?

<details><summary>What a strong answer covers</summary>

- The payments API validates signature but not audience.
- Validate issuer, audience, expiry and signature, then check scope or app role for the operation.
- Give each API its own app registration and scopes.
- Also check that the user may act on this particular record.

**Follow-up:** User A changes the order ID and sees user B's order. Which control failed?<br>**Answer:** Object-level authorisation in the API; a valid token does not grant access to every record.

**Weak answer:** Says the gateway already validates tokens.

**Study:** [Auth And Security: Token Issuance Scopes Audience and API Access Control](../04%20APIs%20Identity%20and%20Security/13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md)

</details>

### Scenario 3: The downstream call

**Situation.** A web app calls API A, which calls API B. API B must know which user is acting.

**Question.** Which flow do you use?

<details><summary>What a strong answer covers</summary>

- On-behalf-of: API A exchanges the incoming token for one meant for API B.
- Do not forward the original token, because its audience is API A.
- Client credentials when no user is involved, with application roles.
- Managed identity for service credentials, so no secrets are stored.

**Follow-up:** A nightly job calls API B. Same flow?<br>**Answer:** No. There is no user, so it uses its own application identity.

**Weak answer:** Passes the first token straight through.

**Study:** [Auth And Security: OAuth2 OIDC and Access Control](../04%20APIs%20Identity%20and%20Security/05-OAuth2-OIDC-and-Access-Control.md)

</details>

### Scenario 4: Where does the SPA keep tokens?

**Situation.** A React app stores access and refresh tokens in localStorage. Security flags it.

**Question.** What do you propose?

<details><summary>What a strong answer covers</summary>

- Any injected script can read localStorage.
- Authorisation code with PKCE, and preferably a backend-for-frontend that keeps tokens server side with a secure, HttpOnly cookie.
- Then add CSRF protection, content security policy and short lifetimes.
- Fix the XSS routes too; cookies do not make XSS harmless.

**Follow-up:** Is a BFF always worth it?<br>**Answer:** It adds a server to run; for sensitive data usually yes, for low-risk public data maybe not.

**Weak answer:** Encrypts the token with a key stored in the same page.

**Study:** [Engineering Fundamentals: Front End Architecture Decisions](../05%20Building%20Applications/14-Front-End-Architecture-Decisions.md)

</details>

### Scenario 5: Forced logout

**Situation.** An employee is dismissed but their access token is still valid for up to an hour.

**Question.** How quickly can you cut access, and how?

<details><summary>What a strong answer covers</summary>

- Self-contained tokens stay valid until expiry unless the API checks more.
- Disable the account and revoke sessions and refresh tokens.
- Where supported, continuous access evaluation shortens the gap.
- For high-risk actions check current status at the API.

**Follow-up:** Why not make tokens last one minute?<br>**Answer:** It increases load and dependence on the identity provider, and user friction.

**Weak answer:** Assumes disabling the account ends every session at once.

**Study:** [Auth And Security: Tokens Access ID Refresh and Silent Authentication](../04%20APIs%20Identity%20and%20Security/12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md)

</details>

### Scenario 6: Critical CVE on Friday

**Situation.** A critical vulnerability is announced in a logging library. Nobody knows which services use it.

**Question.** What is your plan today, and afterwards?

<details><summary>What a strong answer covers</summary>

- Find exposure with dependency scanning or an SBOM, starting with internet-facing services.
- Mitigate first (WAF rule, configuration), then patch and redeploy.
- Look for signs of exploitation.
- Afterwards: SBOM per build, automated dependency updates and an owner per service.

**Follow-up:** A service has no working pipeline. Now what?<br>**Answer:** Patch it manually with a record, then treat the missing pipeline as a risk to fix.

**Weak answer:** Waits for the next sprint.

**Study:** [DevSecOps: SAST and Software Composition Analysis](../07%20Containers%20Delivery%20and%20DevSecOps/14-SAST-and-Software-Composition-Analysis.md)

</details>

### Scenario 7: The scanner blocks everything

**Situation.** A new security gate fails every build with hundreds of findings. Developers want it removed.

**Question.** What do you do?

<details><summary>What a strong answer covers</summary>

- Do not remove it; block only new critical findings at first.
- Baseline the backlog with owners and dates.
- Triage false positives with recorded, expiring exceptions.
- Move checks earlier, into the editor and pull request.

**Follow-up:** How do you show progress to leadership?<br>**Answer:** Age and count of open critical findings, and time to fix.

**Weak answer:** Either keeps it blocking everything or switches it off.

**Study:** [DevSecOps: Secure Pipeline and Tooling](../07%20Containers%20Delivery%20and%20DevSecOps/09-Secure-Pipeline-and-Tooling.md)

</details>

### Scenario 8: Threat model a file upload

**Situation.** Users upload documents that staff open in an internal portal.

**Question.** Walk through the threats and controls.

<details><summary>What a strong answer covers</summary>

- Malicious files: validate type by content, size limits, malware scan before release.
- Store outside the web root under generated names, serve with safe headers.
- Access control per document and tenant; short-lived, narrow links.
- Consider parser exploits and, if AI reads the files, hidden instructions.

**Follow-up:** Scanning takes a minute. What does the user see?<br>**Answer:** A pending state; the file is quarantined until it passes.

**Weak answer:** Checks only the file extension.

**Study:** [DevSecOps: Threat Modelling](../07%20Containers%20Delivery%20and%20DevSecOps/12-Threat-Modelling.md)

</details>

### Scenario 9: Login under attack

**Situation.** Thousands of failed sign-ins arrive from many addresses using real email addresses.

**Question.** What is happening and how do you respond?

<details><summary>What a strong answer covers</summary>

- Likely credential stuffing with leaked passwords.
- Rate limit by account and source, bot protection, risk-based sign-in.
- Require multi-factor authentication, ideally phishing resistant.
- Check for successful sign-ins and reset those accounts.

**Follow-up:** Why not lock accounts after five failures?<br>**Answer:** An attacker can lock out real users on purpose.

**Weak answer:** Blocks one IP address.

**Study:** [Auth And Security: Web Attack Vectors and Defences](../04%20APIs%20Identity%20and%20Security/16-Web-Attack-Vectors-and-Defences.md)

</details>

### Scenario 10: Tenant data leak

**Situation.** In a SaaS product, one customer saw another customer's invoice.

**Question.** Contain, fix, prevent.

<details><summary>What a strong answer covers</summary>

- Disable the affected path, keep evidence and follow the incident and notification process.
- Find the missing tenant filter or shared cache key.
- Enforce tenant context centrally, taken from the token and never from user input.
- Add cross-tenant tests to the pipeline; consider row-level security or separate stores.

**Follow-up:** Which isolation model would you choose now?<br>**Answer:** Depends on compliance and cost: shared with enforced filters, or per-tenant databases for stricter customers.

**Weak answer:** Fixes the one query only.

**Study:** [Data and Integration Architecture: Multi Tenant SaaS Architecture](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/06-Multi-Tenant-SaaS-Architecture.md)

</details>

## 11. Well-Architected view
| Pillar | What to mention in any answer |
|---|---|
| Reliability | What fails, what the user sees, how it recovers. |
| Security | Who can do what, and what is untrusted. |
| Cost Optimization | The main cost driver (check current pricing). |
| Operational Excellence | How you deploy, monitor and roll back. |
| Performance Efficiency | The first bottleneck as load grows. |

## 12. Security, governance and cost
Never use real customer data or confidential details of an employer in an answer.

## 13. Common pitfalls and anti-patterns
- Naming products before asking about the need.
- One design with no alternative.
- No mention of failure, cost or operations.
- Claiming experience you do not have. Say how you would find out.

## 14. Solution Architect decision lens
Interviewers listen for what you would ask, what you would do first and what you would deliberately not do.

## 15. Glossary
- **RPO:** how much recent data may be lost. **RTO:** how quickly service must return.
- **Idempotent:** safe to run more than once with the same result.
- **Trade-off:** what you give up to get something else.

## 16. Self-check questions and an exercise
1. Which constraint would you ask about first in scenario 1?
2. Which scenario could you not answer without notes?

**Exercise.** Change one constraint in scenario 1 (ten times the users, half the budget or a stricter regulation) and answer again.

**Answers.** 1) Compare your question with the situation and the expected points for "A key is on GitHub". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on authentication, authorisation, secure delivery and incident response.

---
**Previous:** [Scenario questions: system design, APIs and microservices](04-Scenarios-System-Design-APIs-and-Microservices.md) · **Next:** [Scenario questions: .NET, containers and front end](06-Scenarios-DotNET-Containers-and-Front-End.md) · [Learning path](../LEARNING-PATH.md)
