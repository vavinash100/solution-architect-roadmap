# 02 AI landscape and the machine learning lifecycle

**Step 125 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain how AI, machine learning (ML) and deep learning (DL) relate.
- Describe the stages of an ML project from data to monitoring.
- Choose supervised, unsupervised or reinforcement learning for a problem.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None.

## 4. Why
This document covers AI history (Turing 1950, Dartmouth 1956, deep learning boom in the 2010s) and the ML workflow. An architect must know what ML can and cannot do, and what a model needs in production (data, retraining, monitoring), to size and de-risk AI projects.

## 5. What it is
**Plain language.** AI is the broad goal of machines doing tasks that need intelligence; ML is learning patterns from data instead of writing rules; DL is ML with many-layer neural networks.
**Technical definition.** *Narrow AI* (today's systems), *general AI* (research), *super AI* (hypothetical). ML types: *supervised* (labelled data), *unsupervised* (find structure), *semi-supervised*, *reinforcement* (reward-driven).

**Three ways to tell a computer that an email is spam:**

| Way | How | Good when |
|---|---|---|
| **Rules** | "If it contains *free money*, it is spam" | The rules are few and clear |
| **Machine learning** | Show it 100,000 emails with the right answer; it finds the pattern | There are many examples, and no one can write the rules |
| **A ready-made language model** | Ask: "Is this spam? Answer yes or no" | You need a quick start, or have few examples |

**Analogy.** Rules are a recipe. Machine learning is a child who learns what a dog is by seeing many dogs. Nobody ever explains "four legs and fur", and that is also why the child may call a cat a dog.

## 6. How it works
workflow, with operations steps:
1. Define the business problem and success metric.
2. Collect and understand data (sources, formats, quality).
3. Clean and preprocess (missing values, encoding, scaling).
4. Explore (EDA) and engineer features.
5. Train and tune models; evaluate on held-out data.
6. Deploy; monitor for drift; retrain.

![Animated diagram: 6. How it works](../images/09-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Define problem + metric] --> D[Collect data] --> C[Clean + preprocess] --> E[EDA + features] --> T[Train + tune] --> V[Evaluate] --> Dep[Deploy] --> M[Monitor + retrain]
    M --> D
```

</details>

### Walk through it: which customers will leave?
The shop loses customers and wants to know who will be next.

1. **The question first.** "Leaving" must be defined: no order for 90 days. And what will you *do* with the answer? Send a voucher. If there is nothing you would do, stop here.
2. **The data.** Two years of orders, visits and complaints. For each customer you know today whether they left. That is the **label**.
3. **The trap.** Someone adds "number of vouchers received". Vouchers were only sent to people who had already left, so the model looks perfect in the test and is useless in real life. This is **data leakage**: the answer is hidden in the question.
4. **Start simple.** A rule such as "has not visited for 30 days" is the *baseline*. The model must beat it, or you do not need the model.
5. **Try it small.** Half of the risky customers receive a voucher, and the other half do not. Did more of the first half stay?
6. **Watch it.** Customers change, and the model does not. After some months it gets worse (*drift*), and you train it again.

**Most of the work is in steps 1 to 3,** not in the model.

## 7. Need and when to use it
Use ML when rules are too complex to write, data exists, and an error rate is tolerable. **Do not** use ML for exact, rule-based logic (tax calculation), without data, or when you cannot explain or audit the decision but must.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| ML platform | Azure Machine Learning | SageMaker | Gemini Enterprise Agent Platform (formerly Vertex AI) | MLflow, Kubeflow |
| Notebooks | Azure ML notebooks, Fabric | SageMaker Studio | Vertex Workbench | Jupyter, Colab |
| Prebuilt AI APIs | Azure AI Services (Vision, Language, Speech) | Rekognition, Comprehend, Transcribe | Vision AI, Natural Language API | Hugging Face |
| Experiment tracking | Azure ML + MLflow | SageMaker Experiments | Vertex Experiments | MLflow, Weights & Biases |

**Choose Azure** with Microsoft data estate and Entra ID; **AWS** for broadest ML tooling and existing data on S3; **GCP** for BigQuery-centred analytics. Prefer prebuilt AI services before training your own model.

## 9. How to use it (hands-on, Azure first)
1. Create an Azure Machine Learning workspace: `az ml workspace create -n mlw-learn -g rg-learn -l westeurope` (verify extension `ml`).
2. Start a compute instance, open a notebook, load a sample CSV with pandas.
3. Train a baseline (see step 126) and log metrics with MLflow.
4. Delete compute when idle (cost).
- AWS: SageMaker Studio. GCP: Vertex AI Workbench.

## 10. Architecture patterns and a reference scenario
Reference scenario: churn prediction.
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Src[(CRM + billing data)] --> ETL[Pipeline: clean + features] --> Train[Train + evaluate] --> Reg[(Model registry)] --> Ep[Online endpoint] --> App[Retention app]
    Ep --> Mon[Monitoring: drift, accuracy] --> ETL
```

</details>

### Worked failure walkthrough: right in the test, wrong in the shop
1. **What happened.** The model found 92 percent of leaving customers in the test. In real use it found fewer than half.
2. **Signal.** Nobody noticed for five months, because nobody measured it after the launch.
3. **Look for the reason.** The model was trained on data up to June. In July the shop opened in three new cities, with younger customers who order differently.
4. **Fix.** Train again with new data, and compare results **per city**, not only the average.
5. **Prevent.** After the launch, compare predictions with reality every month. Set the limit in advance: "below 70 percent we train again". Keep the simple rule as a fallback.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Version data and models; roll back to a previous model. |
| Security | Protect training data (personal data), access via RBAC and private endpoints. |
| Cost Optimization | Stop idle compute; right-size GPUs (check current pricing). |
| Operational Excellence | Automate pipelines; track experiments. |
| Performance Efficiency | Choose simpler models if latency matters. |

## 12. Security, governance and cost
Data minimisation, consent and retention; fairness checks; model and data lineage for audit; budget alerts on compute.

## 13. Common pitfalls and anti-patterns
- Starting with a model before defining the metric.
- Data leakage (test data influencing training).
- No monitoring after launch.
- Using ML where a rule would do.

## 14. Solution Architect decision lens
**Trade-offs:** accuracy vs explainability vs cost. **Stakeholder questions:** What decision does the model support? What does a wrong prediction cost? Who owns the data? **Checklist:** [ ] metric [ ] data rights [ ] baseline [ ] monitoring [ ] retraining owner.

## 15. Glossary
- **AI:** artificial intelligence: software that does tasks that seem to need human thinking.
- **ML:** machine learning: finding rules from examples.
- **DL:** deep learning: machine learning with many-layered networks.
- **Feature:** one input value for a model.
- **Label:** the right answer in the training data.
- **Training set:** the examples a model learns from.
- **Test set:** examples kept aside to check it.
- **Overfitting:** the model remembers its examples and does badly on new ones.
- **Drift:** real data or behaviour slowly moves away from what the model was trained or tested on.
- **Model registry:** the list of model versions and their state.
- **MLOps:** running machine learning reliably: versions, tests, releases and monitoring.

## 16. Self-check questions and an exercise
1. How do AI, ML and DL relate?
2. Name the four ML paradigms.
3. Why hold out test data?

**Exercise.** Write a one-page problem definition for predicting late deliveries.

**Answers.** 1) DL ⊂ ML ⊂ AI. 2) Supervised, unsupervised, semi-supervised, reinforcement. 3) To estimate real-world performance. Exercise: state the target, metric (e.g. recall of late orders), data sources and the action taken on a prediction.

## 17. Further reading
- Microsoft Learn: Azure Machine Learning documentation (verify)
- Google 'Rules of Machine Learning' (verify)

- [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) (Google, free, verify).

## 18. Gaps identified and filled
**Also covered:** Lifecycle operations, platform comparison, cost and governance.

---
**Previous:** [When to use AI, and when something simpler is better](01-When-to-Use-AI.md) · **Next:** [ML algorithms and model evaluation](03-ML-Algorithms-and-Model-Evaluation.md) · [Learning path](../LEARNING-PATH.md)
