# 06 Data science workflow and MLOps

**Step 129 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Run an end-to-end data science project.
- Explain MLOps: CI/CD for models, registry, monitoring.
- Deploy a model as an API.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Lifecycle](02-AI-Landscape-and-ML-Lifecycle.md), [Algorithms](03-ML-Algorithms-and-Model-Evaluation.md); [CI/CD](../02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md).

## 4. Why
Data science notes: cleaning, EDA, feature engineering, statistics, time series, deployment with Flask/FastAPI/Docker. The AI Engineering notes stress production, not notebooks. Most model value is lost between notebook and production without MLOps.

## 5. What it is
**Plain language.** Making model-building repeatable, tested and monitored like any software.
**Technical definition.** *MLOps*: data and model versioning, automated training pipelines, model registry, staged deployment (shadow, canary), monitoring for data drift, concept drift and performance, and retraining triggers.

**Analogy.** A cook at home and a restaurant kitchen. At home, one good meal is enough. A restaurant must cook the same meal 200 times, on a day when the cook is ill, and be able to say where the fish came from. **A notebook is the kitchen at home. MLOps is the restaurant.**

**What is different from normal software?** Three things can change, not one: the code, the **data** and the **model**. If you do not know all three versions, you cannot repeat a result.

## 6. How it works
![Animated diagram: 6. How it works](../images/09-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Code[Git: code + config] --> CI[CI: tests, lint] --> Pipe[Training pipeline] --> Reg[(Model registry)] --> Stage[Staging endpoint] --> Prod[Production endpoint]
    Prod --> Mon[Monitor: drift, latency, quality] -->|trigger| Pipe
    Data[(Versioned data)] --> Pipe
```

</details>
1. Package training as a pipeline (components with inputs/outputs).
2. Register each model with metrics and lineage.
3. Gate promotion on evaluation thresholds.
4. Deploy behind an API (FastAPI container or managed endpoint).
5. Monitor and retrain.

### Walk through it: a new model goes live safely
1. **Train** in a pipeline. It writes down: code version, data version, settings and result.
2. **Compare** with the model that is live now, on the same test data. If it is not better, stop.
3. **Register** it as version 8, "candidate".
4. **Shadow.** Version 8 receives the same requests as version 7, but customers only see version 7. Compare the answers for a week.
5. **Canary.** 5 percent of customers get version 8. Watch the technical numbers **and** the business number.
6. **All.** Version 7 stays ready, so that you can go back in minutes.

**What to watch after that:**

| Watch | Example | Notice within |
|---|---|---|
| Technology | Slow, errors | Minutes |
| Inputs | Suddenly 30 percent have no age | Hours |
| Predictions | It says "yes" twice as often as usual | A day |
| Reality | How many were right? | Weeks: the truth arrives late |

## 7. Need and when to use it
Any model used by a business process. **Do not** over-engineer a one-off analysis.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Pipelines + registry | Azure ML pipelines and registry | SageMaker Pipelines | Vertex AI Pipelines | MLflow, Kubeflow, DVC |
| Online serving | Managed online endpoints, Container Apps, AKS | SageMaker endpoints | Vertex endpoints | BentoML, KServe |
| Monitoring | Azure ML model monitoring, App Insights | SageMaker Model Monitor | Vertex Model Monitoring | Evidently |

Choose the platform where your data and identity already live.

## 9. How to use it (hands-on, Azure first)
1. Wrap the model in FastAPI:
```python
from fastapi import FastAPI
import joblib
app = FastAPI(); model = joblib.load('model.pkl')
@app.post('/predict')
def predict(x: list[float]): return {'score': float(model.predict_proba([x])[0][1])}
```
2. Build a container, push to Azure Container Registry, deploy to Container Apps (see [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md)).
3. Add Application Insights; alert on latency and error rate.
4. Schedule a retraining pipeline.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> APIM[API Management] --> Svc[Model API on Container Apps] --> Feat[(Feature store / DB)]
    Svc --> AI[App Insights + drift jobs]
```

</details>

### Worked failure walkthrough: two programs, two truths
1. **What happened.** A model for delivery times was good in the test and one hour wrong in production.
2. **Why.** In training, a Python script worked out "hours since the order". In the live system, a C# program did the same, but in another time zone. The model received numbers that it had never seen.
3. **Signal.** The live inputs had a different average from the training inputs. A simple comparison would have shown it on the first day.
4. **Fix.** Work out the feature in **one** place that both use.
5. **Prevent.** Take 100 real requests, send them through both ways, and compare the numbers. Run this as an automatic test.

This is called **training-serving skew**, and it is one of the most common mistakes in machine learning projects.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Canary deployments, rollback to previous model. |
| Security | Auth on endpoints; scan images; protect model files. |
| Cost Optimization | Autoscale; batch where real time is unneeded. |
| Operational Excellence | Pipelines as code; model cards. |
| Performance Efficiency | Right-size inference; cache. |

## 12. Security, governance and cost
Authenticate prediction APIs; log inputs without personal data; document model purpose, limits (model card); approvals before release.

## 13. Common pitfalls and anti-patterns
- Training/serving skew (different feature code).
- No drift monitoring.
- Manual model hand-off by email.
- Retraining without evaluation gates.

## 14. Solution Architect decision lens
**Trade-offs:** automation effort vs release speed. **Stakeholder questions:** Who owns the model in production? How often does data change? **Checklist:** [ ] pipeline [ ] registry [ ] gates [ ] monitoring [ ] rollback.

## 15. Glossary
- **MLOps:** running machine learning reliably: versions, tests, releases and monitoring.
- **Pipeline:** a chain of steps that runs automatically.
- **Registry:** the place where images are stored.
- **Feature store:** a shared place for model inputs, the same for training and live use.
- **Drift:** real data or behaviour slowly moves away from what the model was trained or tested on.
- **Shadow deployment:** a new version works on real traffic, but its answers are not used.
- **Canary:** giving a new version to a small share of users first.
- **Model card:** a short description of what a model is for and where it fails.
- **Training-serving skew:** the data in production differs from the data in training.

## 16. Self-check questions and an exercise
1. What is data drift?
2. Why version data?
3. What is shadow deployment?

**Exercise.** Design promotion criteria from staging to production for a credit model.

**Answers.** 1) Input distribution changes from training. 2) To reproduce and audit models. 3) New model receives live traffic but its output is not used. Exercise: metric thresholds, fairness checks, approval, canary %, rollback trigger.

## 17. Further reading
- Microsoft Learn: MLOps with Azure Machine Learning (verify)
- Google MLOps whitepaper (verify)

- [MLOps on Azure Machine Learning](https://learn.microsoft.com/azure/machine-learning/concept-model-management-and-deployment) (Microsoft Learn, verify) and [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) (Google, verify).

## 18. Gaps identified and filled
**Also covered:** MLOps automation, monitoring, governance.

---
**Previous:** [Natural language processing and text representation](05-NLP-and-Text-Representation.md) · **Next:** [Generative AI models and types](07-Generative-AI-Models-and-Types.md) · [Learning path](../LEARNING-PATH.md)
