# 01 The .NET platform for architects: runtimes, versions, project types, hosting and performance

**Step 64 of 218** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** the .NET support policy. A major version ships every November and is designated LTS or STS at release; LTS gets three years of patches, STS two; even-numbered versions are LTS. .NET 10 shipped 11 November 2025 as LTS, supported to 14 November 2028. .NET 8 and .NET 9 both reached end of support on 10 November 2026. Patches arrive monthly on the second Tuesday. Library versions and feature details marked "verify" were not checked. No prices are stated.

## 1. Title and learning goals
- Explain what .NET is today, how versions and support work, and why that drives upgrade planning.
- Choose a project type and hosting model, and know what ahead-of-time compilation and trimming buy and cost.
- Plan a migration from .NET Framework, and judge when .NET is the right stack and when it is not.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Python](../01%20Start%20Here/03-Python-for-Cloud-and-AI-Engineers.md) is not required; general programming experience is enough. Pairs with [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md).

## 4. Why
In a Microsoft estate, .NET is the default application platform, and the architect is expected to answer version, hosting and migration questions without hedging. Version support in particular is a planning constraint, not a developer detail: a release goes out of support on a published date whether or not the project is ready.

## 5. What it is
**Language, runtime, library, tooling: four different things.** *C#, F# and VB* are languages. The *runtime* (CoreCLR, or the WebAssembly and NativeAOT runtimes) executes the compiled intermediate language. The *base class library* is the standard library. The *SDK* is the build tooling and the `dotnet` command. People say '.NET' for all four, which is why conversations go in circles.

**Two families that are not the same product.**
| | **.NET** (the modern one) | **.NET Framework** |
|---|---|---|
| Platforms | Windows, Linux, macOS, containers, WebAssembly | Windows only |
| Versioning | A new major every November, side-by-side installs | 4.8 is the last version |
| Support | Modern lifecycle: LTS three years, STS two | Follows the lifecycle of the parent Windows operating system, and 4.8 continues to ship with Windows |
| Hosting | Kestrel, self-contained or framework-dependent | IIS and the Windows machine-wide framework |
| Future work | All new investment | Security and reliability fixes only |
Legacy Windows technologies such as ASP.NET Web Forms and WCF belong to .NET Framework. They do not exist in modern .NET, and that fact decides most migration plans.

**Version and support, the planning facts [Web-checked].**
| Fact | Consequence for an architect |
|---|---|
| A major version ships every November | Plan an annual upgrade slot, not an ad-hoc project |
| Even-numbered versions are LTS; odd-numbered are STS | Standardise on LTS unless a specific feature forces otherwise |
| LTS is patched for three years, STS for two | A two-year-old STS release is already unsupported |
| .NET 10 is the current LTS, supported to November 2028 | The safe default for new work in late 2026 |
| .NET 8 and .NET 9 ended support on 10 November 2026 | Anything still on them is unpatched today: treat as a finding, not a backlog item |
| Patches ship monthly on the second Tuesday | Pipelines must rebuild on the patched base image, not just on a tag |
| Versions install side by side | Upgrading one application does not force the others |
.NET 11 followed the November 2026 cadence as the next STS release: **verify its exact support dates before planning around it.**

**Project types you will meet.**
| Type | What it is | Typical target |
|---|---|---|
| ASP.NET Core web API or web app | HTTP services and server-rendered sites | App Service, Container Apps, AKS |
| Worker Service | A long-running background process with hosted services | Container Apps, AKS, VMs |
| Azure Functions (isolated worker) | Event-driven functions in their own process | [Functions deep dive](../06%20Integration%20and%20Microservices/02-Azure-Functions-and-Durable-Functions-Deep-Dive.md) |
| Blazor | Web UI in C# | Covered in [Aspire and Blazor: composing distributed applications and choosing a web UI model](10-Aspire-and-Blazor.md) |
| MAUI | Cross-platform native client applications | Devices, not servers |
| Class library | Shared code, published as a NuGet package | Internal feeds |
| gRPC service | High-performance service-to-service APIs | Container Apps, AKS |

**Deployment shapes.**
| Shape | What ships | Trade-off |
|---|---|---|
| Framework-dependent | Your code; the runtime comes from the host or base image | Smallest artefact; the host must have a matching runtime |
| Self-contained | Your code plus the runtime | Larger; runs anywhere; you own runtime patching inside the artefact |
| Single file | One executable | Convenient; still carries the runtime if self-contained |
| Trimmed | Unused library code removed | Smaller; breaks anything using reflection it cannot see |
| **Native AOT** | Compiled ahead of time to native code, no just-in-time compiler at run time | Fast start, low memory, small image; no runtime code generation, limited reflection, and not every library supports it |

## 6. How it works
**1. How code gets to running.**
![Animated diagram: 6. How it works](../images/05-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[C# source] --> Roslyn[Roslyn compiler] --> IL[Intermediate language in an assembly]
    IL --> Host{How is it published?}
    Host -->|framework-dependent or self-contained| JIT[CoreCLR loads the assembly and the just-in-time compiler produces machine code on first call]
    Host -->|Native AOT| AOT[Compiled to a native executable at build time]
    JIT --> Tiered[Tiered compilation: quick code first, then optimised code for hot paths]
    Tiered --> Run[Running process]
    AOT --> Run2[Running process with no just-in-time compiler]
```

</details>
The just-in-time model is why a .NET process is slower in its first seconds and faster afterwards. That matters for serverless cold start, for autoscale, and for benchmarks taken too early.

**2. Choosing a deployment shape.**
![Animated diagram: 6. How it works](../images/05-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Publishing an application] --> Q1{Is start-up time or memory the binding constraint?}
    Q1 -->|yes, serverless or scale-to-zero| Q2{Do all dependencies support Native AOT, and do you avoid runtime reflection and code generation?}
    Q2 -->|yes| AOT2[Native AOT]
    Q2 -->|no| Trim[Trimmed and ReadyToRun, measured]
    Q1 -->|no| Q3{Do you control the base image and its runtime version?}
    Q3 -->|yes, containers| FD[Framework-dependent on a patched Microsoft base image]
    Q3 -->|no, copied onto a machine you do not own| SC[Self-contained]
```

</details>
In containers, framework-dependent on a Microsoft base image is usually right: rebuilding on the patched image is how you consume the monthly runtime patches.

**3. Planning the annual upgrade.**
![Animated diagram: 6. How it works](../images/05-01-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    N[November: new major ships] --> A[Assess: breaking changes, library support, base images]
    A --> B[Upgrade non-production in a dedicated slot]
    B --> C[Run the test suite and a performance comparison]
    C --> D[Promote to production before the old version's support date]
    D --> E[Record the support end date of the new version in the backlog]
    E -.twelve months later.-> N
```

</details>
The upgrade cost is dominated by the libraries you depend on, not by your own code. Keep the dependency list short and current for exactly this reason.

**4. Migrating from .NET Framework.**
![Animated diagram: 6. How it works](../images/05-01-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    App[.NET Framework application] --> Q1{What does it use?}
    Q1 -->|ASP.NET Web Forms| WF[No direct path: rewrite the UI, commonly as Blazor or a JavaScript front end with an API]
    Q1 -->|WCF services| WC[Move to ASP.NET Core with gRPC or REST, or use the community WCF successor: verify]
    Q1 -->|ASP.NET MVC or Web API| MV[Port to ASP.NET Core: similar concepts, different hosting and configuration]
    Q1 -->|Windows-only APIs, COM, registry| WN[Keep on Windows: containerise on Windows, or modernise in place]
    Q1 -->|Class libraries with no Windows dependency| CL[Retarget and reuse]
    WF & WC & MV & CL --> Tools[Use the .NET Upgrade Assistant and dependency analysers to size the work: verify current tool names]
    Tools --> Strat{Strategy?}
    Strat -->|value in the existing logic| Strang[Strangler fig: new routes to the new application, old routes to the old one, behind one gateway]
    Strat -->|small application| Big[Rewrite in one step]
```

</details>
The *strangler fig* is the pattern that works at scale: put a gateway in front, move one route or module at a time, and keep both running until the old one is empty ([Cloud migration and modernisation](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Cloud-Migration-and-Modernisation.md)).

**5. Where .NET runs on Azure.**
![Animated diagram: 6. How it works](../images/05-01-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Code[.NET application] --> AS[App Service: simplest managed web hosting]
    Code --> CA[Container Apps: containerised services and jobs]
    Code --> AKS[AKS: when you need Kubernetes itself]
    Code --> FN[Azure Functions: event-driven, isolated worker model]
    Code --> VM[Virtual machines: lift and shift, or Windows-only dependencies]
    Code --> Batch[Azure Batch: large parallel compute]
```

</details>
**6. Performance characteristics worth knowing.** Modern .NET is fast on throughput and memory for server workloads; the garbage collector has server and workstation modes, and container-aware limits. The practical architect-level points: set the container memory limit so the garbage collector sizes itself correctly; prefer asynchronous I/O end to end so threads are not blocked; avoid synchronous-over-asynchronous calls, which cause thread-pool starvation and look like a mysterious latency cliff under load; and measure with a warm process, because the first requests include just-in-time compilation.

## 7. Need and when to use it
**Use .NET** when the team knows C#, when the estate is Microsoft, when you need strong typing and good performance per core, or when you are moving an existing .NET Framework application forward. **Use something else** when the ecosystem matters more than the language: Python for data science and machine learning, JavaScript or TypeScript where the front end dominates, Java where the organisation already runs a Java platform and team. **Avoid** starting new work on .NET Framework, standardising on an STS release for long-lived systems, and Native AOT before checking that every dependency supports it.

**Version policy for an organisation.**
| Decision | Recommendation |
|---|---|
| Default target | The current LTS, so you have three years of patches |
| When to adopt an STS | Only when a specific feature is needed and the team accepts a one-year upgrade cycle |
| Upgrade cadence | An annual slot, planned, not reactive |
| Base images | Microsoft-provided, rebuilt monthly for patches |
| Out-of-support versions | Treated as a security finding with an owner and a date |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed application runtime | .NET on App Service, Container Apps, AKS, Functions | Same code on Elastic Beanstalk, ECS, EKS, Lambda | App Engine, Cloud Run, GKE, Cloud Run functions | Any container host |
| Comparable server platforms | .NET with ASP.NET Core | Java with Spring Boot, Node.js, Go, Python | Same | Same |
| Ahead-of-time compilation | Native AOT | GraalVM native image for Java, Go's native compilation | Same | Rust and Go compile natively by default |
| Package management | NuGet, with Azure Artifacts for private feeds | CodeArtifact | Artifact Registry | GitHub Packages, JFrog Artifactory, MyGet |
| Base images | Microsoft Artifact Registry images for runtime, SDK, and chiselled or distroless variants (verify names) | Amazon Linux and ECR Public images | Distroless images | Alpine, Ubuntu, Chainguard |
| Upgrade tooling | .NET Upgrade Assistant, try-convert, analysers (verify) | n/a | n/a | OpenRewrite for Java |
| Windows-only legacy | .NET Framework on Windows containers or virtual machines, Azure App Service on Windows | EC2 Windows, ECS Windows containers | Compute Engine Windows | On-premises Windows Server |

**Choose Azure** for .NET: App Service and Container Apps support it first-class, Entra ID integration is built into the libraries, and Azure Hybrid Benefit applies where Windows licences exist. **Choose AWS or GCP** when the rest of the estate is there: .NET runs well on both, in containers, and the application code barely changes. The portability lever is to keep the output a container image and the configuration external, so the hosting decision stays reversible.

## 9. How to use it (hands-on, Azure first)
1. **Check what you are running.** On a developer machine and in a pipeline, run `dotnet --info` and `dotnet --list-sdks`, then compare the version against the support table. Anything on .NET 8 or 9 is now out of support.
2. **Pin the SDK** with a `global.json` so every machine and pipeline builds with the same SDK version:
```json
{ "sdk": { "version": "10.0.100", "rollForward": "latestFeature" } }
```
3. **Create the three common project types** and look at what each generates:
```bash
dotnet new webapi    -o SampleApi      # minimal API by default: verify the current template options
dotnet new worker    -o SampleWorker
dotnet new classlib  -o Sample.Domain
```
4. **Publish three ways** and compare artefact size and cold start: framework-dependent, self-contained trimmed, and Native AOT.
```bash
dotnet publish -c Release
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishTrimmed=true
dotnet publish -c Release -r linux-x64 -p:PublishAot=true
```
Record the numbers. This single exercise settles most arguments about packaging.
5. **Containerise without a Dockerfile** using the SDK's container publishing support, then with a Dockerfile on a Microsoft base image, and compare (verify current flags).
6. **Prove the patch path:** rebuild the image a month later with no code change and confirm the runtime patch version moved.
7. **Thread-pool starvation demonstration:** write an endpoint that calls `.Result` on an asynchronous call, load test it, and watch latency collapse. Then fix it with `await` and repeat. Keep the graphs: they are the best argument you will ever have in a code review.
8. **Upgrade rehearsal:** take a small application on an older version, run the upgrade tooling, fix the build, and time it. That time, multiplied by your application count, is your annual upgrade budget.
- AWS: the same publish artefacts on ECS Fargate. GCP: the same container on Cloud Run.

## 10. Architecture patterns and a reference scenario
**Reference scenario: a .NET estate with a managed upgrade path.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-01-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Repo[Repositories with central package management] --> CI[CI: build on the pinned SDK, run tests, scan dependencies]
    CI --> Img[Container image on a Microsoft base image, signed]
    Img --> ACR[(Azure Container Registry)]
    ACR --> CA2[Container Apps for services]
    ACR --> AKS2[AKS where Kubernetes is justified]
    ACR --> FN2[Functions on the isolated worker model]
    Legacy[.NET Framework application] --> GW[Gateway: API Management or Front Door]
    GW --> Legacy
    GW --> New[New ASP.NET Core services, route by route]
    New --> ACR
    Monthly[Monthly rebuild job] --> Img
    Annual[Annual upgrade slot] --> Repo
```

</details>
Patterns: *strangler fig for the legacy application*, *one pinned SDK per repository*, *central package management so versions move together*, *monthly rebuild for runtime patches*, *an annual upgrade slot in the plan rather than a crisis*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Side-by-side versions mean an upgrade is per application, not estate-wide; keep an inventory of versions and support dates; treat an out-of-support runtime as an availability risk because security fixes stop. |
| Security | Rebuild monthly on patched base images; scan dependencies; avoid self-contained deployments unless you own the patching of the embedded runtime; sign images; use the isolated worker model for Functions so the host and your code can move independently. |
| Cost Optimization | Native AOT and trimming cut memory and start time, which cuts the bill on consumption plans; the saving must be weighed against the engineering cost of dependency compatibility. Check current pricing for the hosting plan. |
| Operational Excellence | Pin the SDK with global.json; use central package management; keep a dependency inventory; put the support end date of the current runtime in the backlog the day you upgrade. |
| Performance Efficiency | Expect slower first requests because of just-in-time compilation; set container memory limits so the garbage collector sizes correctly; keep I/O asynchronous end to end; measure warm, not cold, unless cold start is the thing you are measuring. |

## 12. Security, governance and cost
Keep the runtime in support, because an unsupported runtime receives no security patches. Rebuild images monthly rather than relying on a tag. Restore packages from a controlled feed with upstream filtering, and scan for vulnerable and deprecated packages in CI ([SAST and SCA](../07%20Containers%20Delivery%20and%20DevSecOps/14-SAST-and-Software-Composition-Analysis.md)). Prefer framework-dependent deployment on maintained base images so the runtime is patched by the platform. For Windows-only legacy that cannot move, isolate it behind a gateway and plan its retirement with a date.

## 13. Common pitfalls and anti-patterns
- Running on a release that is already out of support, and calling it technical debt rather than a security finding.
- Standardising on an STS release for a system with a five-year life.
- Self-contained deployments that freeze an unpatched runtime inside the artefact.
- Native AOT adopted before checking library support, then unpicked late.
- Synchronous-over-asynchronous calls causing thread-pool starvation under load.
- No SDK pin, so the build differs between a developer machine and the pipeline.
- Treating .NET Framework and modern .NET as the same platform in a migration estimate.
- Benchmarking a cold process and concluding the platform is slow.

## 14. Solution Architect decision lens
**Trade-offs:** currency and support against upgrade effort: the annual cadence is cheap if you take it every year and expensive if you skip three. **Stakeholder questions:** Which runtime versions are in production today, and when does each lose support? Which applications still depend on Windows-only technologies? What is the annual upgrade budget, and who owns the slot? Does any workload's cold start or memory justify Native AOT? **Checklist:** [ ] runtime version inventory with support dates [ ] LTS as the default target [ ] SDK pinned per repository [ ] monthly rebuild for patches [ ] dependency scanning in CI [ ] deployment shape chosen deliberately [ ] legacy .NET Framework behind a gateway with a retirement date [ ] annual upgrade slot in the plan.

## 15. Glossary
- **CoreCLR:** the engine that runs .NET code.
- **Intermediate language:** the half-compiled code that .NET produces first.
- **Just-in-time compilation:** turning code into machine instructions while it runs.
- **Tiered compilation:** compile quickly first, then optimise the parts used most.
- **ReadyToRun:** code that is compiled in advance for a faster start.
- **Native AOT:** compiling the whole application in advance into one native program.
- **Trimming:** removing unused code from the published application.
- **Framework-dependent:** the application needs .NET installed on the machine.
- **Self-contained:** the application brings its own copy of .NET.
- **LTS and STS:** long-term and standard-term support: how long a version receives updates.
- **global.json:** the file that fixes which SDK version is used.
- **Central package management:** one file that sets package versions for all projects.
- **NuGet:** the package manager for .NET.
- **Base class library:** the standard code that comes with .NET.
- **SDK:** software development kit: the tools and libraries for building something.
- **Kestrel:** the web server inside ASP.NET Core.
- **Worker Service:** a .NET program that runs in the background.
- **Isolated worker model:** Azure Functions code that runs in its own process, apart from the host.
- **Strangler fig:** replacing an old system piece by piece until nothing is left of it.
- **Thread-pool starvation:** all threads are waiting, so new work cannot start.
- **Server garbage collector:** memory cleaning tuned for high throughput on servers.

## 16. Self-check questions and an exercise
1. How often does a new major .NET version ship, and how long is each supported?
2. Which .NET versions are supported today, and which have just fallen out of support?
3. What is the difference between .NET and .NET Framework, and which legacy technologies exist only in the latter?
4. What does Native AOT buy, and what does it cost?
5. When is a self-contained deployment the wrong choice, and why?
6. Why is a .NET process slower in its first seconds?
7. What is thread-pool starvation and what usually causes it?
8. What is the strangler fig pattern, and why does it suit .NET Framework migration?

**Exercise.** You inherit twelve .NET applications: four on .NET Framework 4.8, five on .NET 8, three on .NET 10. Write the version and upgrade plan, with priorities, risks and the controls you would add to stop it recurring.

**Answers.** 1) Every November; LTS releases get three years of patches and STS releases two. 2) .NET 10 is the current LTS to November 2028; .NET 8 and .NET 9 both ended support on 10 November 2026, and .NET 11 followed the November 2026 cadence as the next STS: verify its dates. 3) Modern .NET is cross-platform with a yearly cadence and side-by-side installs; .NET Framework is Windows-only and ended at 4.8, and ASP.NET Web Forms and WCF exist only there. 4) Fast start, low memory and a small image; it costs reflection and runtime code generation, and not every library supports it. 5) In containers where you control the base image, because the embedded runtime then has to be patched by you rather than by rebuilding on a maintained image. 6) The just-in-time compiler produces machine code on first call, and tiered compilation only optimises hot paths after they are hot. 7) Threads blocked waiting on synchronous calls over asynchronous work, so the pool cannot serve new requests; it is usually caused by `.Result` or `.Wait()` on an asynchronous call. 8) Routing traffic through a gateway and replacing the old application one route at a time, so the risky big-bang rewrite is avoided. Exercise: the five on .NET 8 are the priority because they are unpatched now, and moving to .NET 10 is a small step; the three on .NET 10 are compliant and get the annual slot; the four on .NET Framework need assessment by technology, with Web Forms treated as a rewrite and class libraries as quick wins, behind a gateway for the strangler fig; controls are a version inventory with support dates, an annual upgrade slot, SDK pinning, monthly rebuilds and a pipeline check that fails on an out-of-support target framework.

## 17. Further reading
- [dotnet.microsoft.com/platform/support/policy](https://dotnet.microsoft.com/platform/support/policy) (web-checked)
- [learn.microsoft.com/dotnet/core/releases-and-support](https://learn.microsoft.com/dotnet/core/releases-and-support) (web-checked)
- .NET Upgrade Assistant documentation ([learn.microsoft.com/dotnet/core/porting](https://learn.microsoft.com/dotnet/core/porting), verify)
- Native AOT deployment documentation ([learn.microsoft.com/dotnet/core/deploying/native-aot](https://learn.microsoft.com/dotnet/core/deploying/native-aot), verify)
- .NET container images on the Microsoft Artifact Registry (verify)

## 18. Gaps identified and filled
**Also covered:** the language, runtime, library and tooling distinction, the support cadence with its planning consequences, project types, deployment shapes including Native AOT, the just-in-time execution model and its performance implications, the .NET Framework migration decision tree, and an estate-level version policy.

---
**Previous:** [Hybrid and external identity: Entra Connect, B2B, External ID, devices](../04%20APIs%20Identity%20and%20Security/17-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md) · **Next:** [ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](02-ASP-NET-Core-Application-Architecture.md) · [Learning path](../LEARNING-PATH.md)
