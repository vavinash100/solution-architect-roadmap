# 20 AI system design: lifecycle, data, training and serving

**Step 164 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Design the end-to-end ML system: data, training, validation, deployment, monitoring.
- Choose a serving pattern: batch, online, streaming, edge.
- Plan scaling and feedback loops.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[MLOps](../09%20AI%20Foundations%20and%20RAG/06-Data-Science-Workflow-and-MLOps.md); [Scalability and load balancing](../01%20Start%20Here/08-Scalability-and-Load-Balancing.md).

## 4. Why
This document covers data pipelines, model training pipeline, validation, deployment, monitoring and feedback, serving and inference architecture, edge inference. Interviewers and customers judge the system, not only the model.

## 5. What it is
**Plain language.** The blueprint of everything around a model so it works reliably for real users.
**Technical definition.** Data ingestion and validation → feature engineering/feature store → training pipeline → evaluation → registry → serving (batch/online/stream/edge) → monitoring → feedback and retraining.

**Analogy.** A bakery. *Batch* bakes everything at 4 a.m., and customers only take it from the shelf. *Online* bakes when someone orders: fresh, but the customer waits, and the oven must always be hot. Most good bakeries do both.

## 6. How it works
![Animated diagram: 6. How it works](../images/10-20-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[(Sources)] --> Ing[Ingest + validate] --> FS[(Feature store)] --> Train[Training pipeline] --> Eval[Validation + evaluation] --> Reg[(Registry)]
    Reg --> Batch[Batch scoring] & Online[Online API] & Edge[Edge device]
    Online --> Mon[Monitoring + feedback] --> Ing
```

</details>
Serving patterns:
| Pattern | Use | Latency |
|---|---|---|
| Batch | Nightly scores, reports | hours |
| Online (request/response) | Recommendations, fraud | tens–hundreds ms |
| Streaming | Real-time events | seconds |
| Edge | Offline/low-latency devices | ms, no network |

### Walk through it: "Customers also bought"
The shop wants to recommend books.

**Question 1: how fresh must it be?** Recommendations from last night are fine for the home page. For the page "you have just put this in your basket", they are not.

**Question 2: how many?** 200,000 customers and 50,000 books. Scoring every pair is 10 billion calculations. That is possible at night, and impossible while someone waits.

**So use two steps:**
1. **At night (batch):** for each customer, find 200 books that could fit, and save them.
2. **When the page opens (online):** sort these 200 by what the customer is doing right now. 200 calculations take a few milliseconds.

**Question 3: what about new customers?** There is nothing at night to calculate for them. Show the popular books. This is the *cold start*, and forgetting it is the most common gap in a design.

**Question 4: what if it fails?** Show the popular books too. **A shop without recommendations still sells. A shop that waits ten seconds for recommendations does not.**

Then close the circle: save what was shown and what was clicked. Without this you cannot learn.

## 7. Need and when to use it
Use this thinking for every ML feature that must run in production. **Avoid** real-time serving when batch meets the need (cheaper).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Pipelines | Azure ML, Data Factory, Fabric | SageMaker, Glue, Step Functions | Vertex AI Pipelines, Dataflow | Airflow, Kubeflow |
| Feature store | Azure ML managed feature store, Fabric | SageMaker Feature Store | Vertex Feature Store | Feast |
| Online serving | Managed online endpoints, AKS | SageMaker endpoints | Vertex endpoints | KServe, Triton |
| Edge | Azure IoT Edge, ONNX Runtime | IoT Greengrass | Edge TPU, Vertex Edge | TensorFlow Lite |

Pick the cloud that holds the data; use managed endpoints unless you need custom serving.

## 9. How to use it (hands-on, Azure first)
1. Define SLAs: p95 latency, throughput, freshness of features.
2. Choose batch vs online per use case.
3. Build the training pipeline as code; register model; deploy canary.
4. Add monitoring (latency, drift, business KPI) and a feedback table of predictions vs outcomes.
5. Load-test the endpoint; set autoscaling and a rate limit.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-20-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Client --> APIM --> EP[Model endpoint autoscale] --> Cache[(Redis cache)]
    EP --> Feat[(Online features)]
    EP --> Log[(Prediction log)] --> Drift[Drift + quality jobs] --> Retrain[Retrain trigger]
```

</details>
Scenario: product recommendations, precomputed nightly with online re-ranking.

### Worked failure walkthrough: the model that taught itself
1. **What happened.** After half a year, everyone saw the same twenty books.
2. **Why.** The model learns from clicks. People can only click on what they are shown. What was shown got clicks, was shown more often, and got more clicks. New books had no chance. This is a **feedback loop**.
3. **Signal.** The number of *different* books sold falls, although the click rate looks good.
4. **Fix.** Keep a small part, for example 5 percent, for books that the model would not have chosen. That costs a little today and gives you knowledge.
5. **Prevent.** Measure not only clicks, but also variety, returns and satisfaction. One number alone will lead you astray.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallback to a default or older model. |
| Security | Secure features and endpoints. |
| Cost Optimization | Batch and cache to cut GPU cost. |
| Operational Excellence | Pipelines, registry, rollbacks. |
| Performance Efficiency | Quantisation, batching, autoscale. |

## 12. Security, governance and cost
Feature data privacy; authenticated endpoints; model and prediction logs may contain personal data.

## 13. Common pitfalls and anti-patterns
- Training/serving skew.
- No feedback loop.
- Real-time everything.
- Ignoring cold start.

## 14. Solution Architect decision lens
**Trade-offs:** latency vs cost vs freshness. **Stakeholder questions:** What happens if the model is down? How is quality measured after launch? **Checklist:** [ ] SLA [ ] serving pattern [ ] fallback [ ] monitoring [ ] retraining.

## 15. Glossary
- **Feature store:** a shared place for model inputs, the same for training and live use.
- **Batch inference:** many predictions at once, not in a hurry.
- **Online inference:** a prediction while the user waits.
- **Edge inference:** the model runs on or near the device.
- **Drift:** real data or behaviour slowly moves away from what the model was trained or tested on.
- **Canary:** giving a new version to a small share of users first.
- **Skew:** the data in production differs from the data in training.
- **Autoscaling:** adding and removing capacity automatically.

## 16. Self-check questions and an exercise
1. Batch or online for nightly churn scores?
2. What is training-serving skew?
3. Why log predictions?

**Exercise.** Design serving for fraud scoring with 100 ms budget.

**Answers.** 1) Batch. 2) Features computed differently in training and serving. 3) To compare with outcomes and detect drift. Exercise: online endpoint, precomputed features in Redis, fallback rules if model times out.

## 17. Further reading
- Microsoft Learn: ML at scale / Azure ML endpoints (verify)
- Google 'Machine Learning Design Patterns' (book, verify)

- [Architecture design for AI workloads](https://learn.microsoft.com/azure/architecture/ai-ml/) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Also covered:** SLAs, fallback, patterns.

---
**Previous:** [LLMOps, evaluation and responsible AI](19-LLMOps-Evaluation-and-Responsible-AI.md) · **Next:** [LLM and agentic system components deep dive](21-LLM-and-Agentic-System-Components.md) · [Learning path](../LEARNING-PATH.md)
