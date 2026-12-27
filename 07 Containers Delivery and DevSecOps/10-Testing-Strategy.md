# 10 Testing strategy: what to test, where, and what blocks a release

**Step 100 of 204** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026. Azure and GitHub first. No prices or limits are stated: check current pricing.

## 1. Title and learning goals
- Choose test levels from risk, not habit.
- Place each test in the pipeline and decide what blocks a release.
- Use contract tests so services can release independently.
- Plan load and resilience testing against targets.
- Deal with flaky tests.

## 2. Level path
- **Novice:** sections 4 to 6 and 15. **Practitioner:** 7 to 9, 13 and 16. **Architect:** 10 to 14.

## 3. Prerequisites
[CI/CD and deployment strategies](../02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md) and [secure pipeline](09-Secure-Pipeline-and-Tooling.md).

## 4. Why
A bug found on a developer's machine costs minutes; the same bug in production costs an incident. Architects are accountable for the qualities that only tests can show: performance, resilience, security and compatibility. A strategy says which risk each test covers, so effort goes where failure hurts.

## 5. What it is
**Plain language.** An agreed set of checks, run at set times, that tell you whether a change is safe to release.

**Technical definition.**

| Level | Checks | Typical tools |
|---|---|---|
| Unit | One function or class, no network | xUnit, NUnit, Jest, pytest |
| Integration | Code with a real database, queue or cache | Testcontainers, WebApplicationFactory |
| Contract | Request and response promises between services | Pact, OpenAPI checks |
| End to end | A whole user journey in a browser | Playwright |
| Load | Behaviour at expected and peak traffic | Azure Load Testing, k6, JMeter |
| Resilience | Behaviour when something breaks | Azure Chaos Studio, fault injection |
| Security | Known weaknesses | [SAST and SCA](14-SAST-and-Software-Composition-Analysis.md), [DAST](15-DAST-and-Runtime-Security.md) |

## 6. How it works
![The test pyramid](../images/07-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    u["Unit: thousands, seconds"]
    i["Integration: real database"]
    c["Contract: API promises"]
    e["End to end: a few journeys"]
    u -->|"1"| i
    i -->|"2"| c
    c -->|"3"| e
```

</details>

The pyramid is a guide, not a law. A service that is mostly database queries needs more integration tests than one full of calculation rules.

![Where each test gates the pipeline](../images/07-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    pr["Pull request"]
    b["Build: unit, scan"]
    t["Test: integration"]
    st["Staging: e2e, load"]
    pd["Production: canary"]
    pr -->|"1"| b
    b -->|"2"| t
    t -->|"3"| st
    st -->|"4"| pd
    pd -.->|"5 roll back"| st
```

</details>

| Gate | Blocks on |
|---|---|
| Pull request | Unit failure, build warning you have chosen to treat as error, secret found |
| After build | Integration or contract failure |
| Before production | Failed critical journey, performance budget missed, severe vulnerability |
| During rollout | Error rate or latency worse than the current version |

![Contract tests catch breaking changes early](../images/07-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    w["Web app: consumer"]
    k["Contract: fields, codes"]
    o["Orders API: provider"]
    ci["Provider build"]
    w -->|"1 publish"| k
    ci -->|"2 fetch"| k
    ci -->|"3 verify"| o
    ci -.->|"4 fails"| w
```

</details>

### In short: mutation testing
Coverage shows which lines ran, not whether a test would notice a fault. **Mutation testing** makes small changes, such as `>` to `>=`, and runs the tests again. If they still pass, a test is missing. It is slow, so use it on important rules such as pricing. Tools: Stryker (.NET, JavaScript), PIT (Java), mutmut (Python).

## 7. Need and when to use it
| Situation | Put effort into |
|---|---|
| Rich business rules | Unit tests |
| Many services released separately | Contract tests |
| Data heavy | Integration tests with a real engine |
| Seasonal peaks | Load and soak tests before the season |
| Strict availability target | Resilience tests and failover drills |

**Avoid** chasing a coverage percentage. Coverage shows which lines ran, not whether anything was checked.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Pipeline | GitHub Actions, Azure Pipelines | CodeBuild, CodePipeline | Cloud Build | Jenkins, GitLab CI |
| Load testing | Azure Load Testing (part of Azure App Testing) | Distributed Load Testing on AWS (verify) | Partner or self-hosted tools | k6, JMeter, Locust, Gatling |
| Browser testing at scale | Playwright Workspaces | Device Farm | Firebase Test Lab | Selenium Grid, self-hosted Playwright |
| Fault injection | Azure Chaos Studio | Fault Injection Service | Verify current options | Chaos Mesh, LitmusChaos |

Microsoft Playwright Testing was [retired on 8 March 2026](https://azure.microsoft.com/en-us/updates?id=499860); Playwright Workspaces replaces it.

## 9. How to use it (hands-on, Azure first)
1. An integration test against a real SQL engine in a container (.NET).
```csharp
public class OrderTests : IAsyncLifetime
{
    private readonly MsSqlContainer _sql = new MsSqlBuilder().Build();
    public Task InitializeAsync() => _sql.StartAsync();
    public Task DisposeAsync() => _sql.DisposeAsync().AsTask();

    [Fact]
    public async Task Saved_order_can_be_read_back()
    {
        var repo = new OrderRepository(_sql.GetConnectionString());
        await repo.MigrateAsync();
        await repo.SaveAsync(new Order("A-1", 40m));
        Assert.Equal(40m, (await repo.GetAsync("A-1"))!.Total);
    }
}
```
2. Run tests in GitHub Actions.
```yaml
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with: { dotnet-version: '10.0.x' }
      - run: dotnet test --configuration Release
```
3. A load test with a pass mark (k6).
```javascript
import http from 'k6/http';
export const options = {
  vus: 50, duration: '5m',
  thresholds: { http_req_duration: ['p(95)<500'], http_req_failed: ['rate<0.01'] },
};
export default function () { http.get('https://<test-host>/orders'); }
```
The thresholds are examples. Take yours from your service level objective, and test only systems you are allowed to load.

These samples are sketches that have not been compiled or run. `OrderRepository` and `Order` stand for your own types.

## 10. Architecture patterns and a reference scenario
**Patterns:** test data built by the test and thrown away; ephemeral environments per pull request; production checks with canary release and synthetic monitoring.

**Reference scenario.** A web app and three APIs. Pull requests run unit and contract tests. A merge deploys to test and runs integration tests. A nightly run does browser journeys for sign-in, search and checkout. Before a sales event a load test runs at the forecast peak plus headroom, and a failover drill is timed.

### Failure walkthrough: a flaky test blocks a release
![Failure: a flaky test blocks releases](../images/07-10-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    t["Test run"]
    f["Flaky test"]
    q["Quarantine: owner, deadline"]
    r["Root cause"]
    g["Release gate"]
    t -.->|"1"| f
    f -->|"2"| q
    f -->|"3"| r
    r -->|"4 fixed"| g
```

</details>

| Step | What happens | What to do |
|---|---|---|
| Detect | The same commit passes and fails | Record pass and fail history per test |
| Contain | Releases stall and people start re-running | Quarantine with an owner and a date |
| Cover | The risk is now unchecked | Add a temporary manual or monitoring check |
| Fix | Root cause: timing, shared data, real race | Wait for conditions, not fixed sleeps; isolate data |
| Prevent | Flakiness grows if ignored | Set a limit for quarantined tests and act when it is reached |

## 11. Well-Architected view
| Pillar | What testing contributes |
|---|---|
| Reliability | Proves recovery, not only normal running |
| Security | Scans and abuse cases before release |
| Cost Optimization | Turn test environments off; size load tests to the question |
| Operational Excellence | Automated gates and fast feedback |
| Performance Efficiency | Budgets checked on every release |

## 12. Security, governance and cost
- Do not copy real personal data into test environments without masking and permission.
- Test accounts and secrets live in a vault, with least access.
- Keep evidence of test runs where audits require it.
- Load tests cost money and can trip protections: agree a window and check current pricing.

## 13. Common pitfalls and anti-patterns
- **Ice-cream cone:** mostly manual and end-to-end tests. Slow feedback.
- **Mocking everything:** tests pass while the real integration is broken.
- **Shared test database:** tests fail because of each other.
- **Load testing an environment unlike production,** then trusting the numbers.
- **Testing only the happy path:** timeouts, retries and duplicates are never tried.
- **Re-running until green.**

## 14. Solution Architect decision lens
**Trade-off:** confidence against speed and upkeep.

**Ask:** Which failure would hurt most? How fast must we release? What are the latency and availability targets? Who fixes a broken test?

**Checklist:** [ ] risks mapped to test levels [ ] gates defined [ ] performance budget [ ] failover drill scheduled [ ] test data rule [ ] flaky-test policy.

## 15. Glossary
- **Gate:** a check that must pass before the next stage.
- **Contract test:** checks that a provider still meets what its consumer expects.
- **Canary:** a small share of traffic on the new version.
- **Soak test:** long run to find leaks and slow decline.
- **Flaky:** passes and fails without a code change.
- **p95:** 95 percent of requests are at least this fast.

## 16. Self-check questions and an exercise
1. When is a contract test better than an end-to-end test?
2. Why is high coverage not proof of quality?
3. What should block a production rollout?
4. First action for a flaky test in a release gate?

**Exercise.** Write the test plan for a payments API used by two client apps.

**Answers.** 1) When the risk is compatibility between independently released services. 2) Lines can run with no useful assertion. 3) Failed critical journeys, missed performance budget, severe vulnerabilities, worse error rate in canary. 4) Quarantine it with an owner and deadline, and cover the risk. Exercise: unit tests for amounts and rounding, integration tests for idempotency (the same request twice charges once), contract tests for both clients, load test at peak, resilience test for a payment provider timeout, security scans, canary with automatic rollback.

## 17. Further reading
- [learn.microsoft.com/azure/app-testing](https://learn.microsoft.com/azure/app-testing) (verify)
- [learn.microsoft.com/azure/chaos-studio](https://learn.microsoft.com/azure/chaos-studio) (verify)
- [docs.pact.io](https://docs.pact.io) (verify)
- [playwright.dev](https://playwright.dev) (verify)

## 18. Gaps identified and filled
**Also covered:** Testing was spread across the roadmap with no single strategy. Links marked "verify" were not opened.

---
**Previous:** [Secure pipeline and tooling](09-Secure-Pipeline-and-Tooling.md) · **Next:** [OWASP Top 10:2025 and secure coding](11-OWASP-Top-10-and-Secure-Coding.md) · [Learning path](../LEARNING-PATH.md)
