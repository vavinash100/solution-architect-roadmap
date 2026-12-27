# 03 ML algorithms and model evaluation

**Step 138 of 218** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Pick an algorithm family for regression, classification and clustering.
- Compute and interpret evaluation metrics.
- Recognise overfitting and class imbalance.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[AI landscape](02-AI-Landscape-and-ML-Lifecycle.md).

## 4. Why
This document covers linear/logistic regression, decision trees, SVM, naive Bayes, k-means and metrics. Choosing the wrong metric (accuracy on imbalanced data) is the commonest way ML projects mislead stakeholders.

## 5. What it is
**Plain language.** Different tools for predicting numbers, picking categories or grouping similar items; metrics tell you how good they are.
**Technical definition.** *Regression* (continuous target: linear, ridge, lasso), *classification* (logistic regression, trees, random forest, gradient boosting, SVM, naive Bayes, k-NN), *clustering* (k-means, hierarchical, DBSCAN), *dimensionality reduction* (PCA).

**Analogy.** A smoke alarm. If it rings for every slice of toast, people take the battery out (low **precision**). If it stays silent in a real fire, it is useless (low **recall**). You cannot make both perfect, so you decide which mistake is worse.

| Question | Type | Simple first choice |
|---|---|---|
| How much will we sell tomorrow? | Regression: a number | Linear regression |
| Is this payment fraud? | Classification: a category | Logistic regression, then gradient boosting |
| Which customers are alike? | Clustering: no right answer known | k-means |

## 6. How it works
1. Split data into train / validation / test (stratified for classes).
2. Fit a simple baseline first.
3. Tune hyperparameters with cross-validation.
4. Evaluate with the right metric: regression (MAE, RMSE, R²); classification (precision, recall, F1, ROC-AUC, confusion matrix).
5. Regularise (L1/L2) if overfitting; address imbalance (class weights, resampling).

![Animated diagram: 6. How it works](../images/09-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    T{Target type?} -->|number| R[Regression: linear, ridge, GBM]
    T -->|category| C[Classification: logistic, trees, GBM]
    T -->|no label| U[Clustering / PCA]
    R & C --> M[Metric + cross-validation]
```

</details>
Precision = TP/(TP+FP); recall = TP/(TP+FN); F1 = harmonic mean of both.

### Walk through it: why 99 percent can be worthless
The shop has 1,000 payments, and 10 of them are fraud.

**Model A** always says "no fraud". It is right 990 times: **99 percent accuracy**, and it finds nothing.

**Model B** raises 20 alarms, and 8 of them are real.

| | Really fraud | Really fine |
|---|---|---|
| Alarm | 8 (found) | 12 (false alarm) |
| No alarm | 2 (missed) | 978 |

- Accuracy: (8 + 978) / 1,000 = **98.6 percent**. Lower than model A!
- **Precision:** of the 20 alarms, 8 were right: **40 percent**.
- **Recall:** of the 10 frauds, 8 were found: **80 percent**.

Model B is clearly better, and accuracy says the opposite. **When one answer is rare, do not use accuracy.**

**Where to set the limit?** The model gives a number between 0 and 1, and you choose from which value it raises an alarm. A missed fraud costs 5,000, and checking a false alarm costs 50. So accept many false alarms and set the limit low. This is a **business decision**, not a mathematical one.

## 7. Need and when to use it
Start with linear/logistic models and gradient-boosted trees for tabular data; deep learning for images, text, audio. **Avoid** complex models when a baseline meets the need.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Training service | Azure ML (AutoML, designer) | SageMaker Autopilot | Vertex AI AutoML | scikit-learn, XGBoost, LightGBM |
| Hyperparameter tuning | Azure ML sweep jobs | SageMaker tuning | Vertex Vizier | Optuna |
| Explainability | Responsible AI dashboard | SageMaker Clarify | Vertex Explainable AI | SHAP, LIME |

Choose the platform that matches your data location; the algorithms are the same everywhere.

## 9. How to use it (hands-on, Azure first)
```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.metrics import classification_report
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)
model = GradientBoostingClassifier().fit(X_tr, y_tr)
print(classification_report(y_te, model.predict(X_te)))
```
Run in an Azure ML notebook; log metrics with `mlflow.log_metric`.
- AWS/GCP: same code on SageMaker or Vertex notebooks.

## 10. Architecture patterns and a reference scenario
Fraud detection where positives are rare:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Tx[Transactions] --> F[Features] --> M[Model: gradient boosting + class weights] --> S[Risk score] --> Rule{Score > threshold?}
    Rule -->|yes| Review[Manual review] 
    Rule -->|no| Pass[Approve]
```

</details>
Threshold chosen from the precision/recall trade-off, not default 0.5.

### Worked failure walkthrough: the test that knew the answers
1. **What happened.** A model that recognises returned goods reached 97 percent in the test and 71 percent in the warehouse.
2. **Why.** Each product had ten photos. The photos were mixed and then divided into training and test. So the model had seen **nine photos of the same product** before the test. It recognised the product, not the damage.
3. **Fix.** Divide by *product*, so that all photos of one product are on one side. For data with dates, train on the past and test on the future.
4. **Prevent.** Use the test set only once, at the very end. If you look at it after every change, you slowly fit your model to it.

**A second failure: good on average, bad for some.** The total was fine, but for payments from one region the number of false alarms was five times higher. **Fix:** always look at the result for each important group.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Validate on fresh data before release. |
| Security | Guard against adversarial inputs and data poisoning (see [Data poisoning and model supply chain](18-Data-Poisoning-and-Model-Supply-Chain.md)). |
| Cost Optimization | Simpler models cost less to train and serve. |
| Operational Excellence | Reproducible training runs. |
| Performance Efficiency | Latency matters for online scoring. |

## 12. Security, governance and cost
Do not use protected attributes unjustifiably; keep audit trail of training data and versions; mask personal data in notebooks.

## 13. Common pitfalls and anti-patterns
- Accuracy as the only metric on imbalanced data.
- Tuning on the test set.
- Scaling after splitting incorrectly (leakage).
- Ignoring calibration of probabilities.

## 14. Solution Architect decision lens
**Trade-offs:** recall vs precision depends on cost of misses vs false alarms. **Stakeholder questions:** What is a false positive/negative cost? Who reviews flagged cases? **Checklist:** [ ] baseline [ ] metric agreed [ ] CV [ ] threshold rationale [ ] explainability.

## 15. Glossary
- **Regression:** predicting a number.
- **Classification:** marking data by how sensitive it is, or sorting things into classes.
- **Clustering:** finding groups without being told what they are.
- **Precision:** of those flagged, how many were right.
- **Recall:** of those that should be found, how many were.
- **F1:** one number that balances precision and recall.
- **ROC-AUC:** how well a model ranks positives above negatives.
- **Cross-validation:** testing several times on different parts of the data.
- **Regularisation:** keeping a model simple, so that it does not overfit.
- **Overfitting:** the model remembers its examples and does badly on new ones.
- **Class imbalance:** one answer is much rarer than the other.
- **Hyperparameter:** a setting you choose before training.

## 16. Self-check questions and an exercise
1. Why is accuracy misleading for fraud?
2. What does L1 regularisation do?
3. When pick recall over precision?

**Exercise.** Given 10 frauds in 1,000 cases and a model flagging 20 (8 correct), compute precision and recall.

**Answers.** 1) Predicting 'no fraud' gives 99% accuracy. 2) Pushes some weights to zero (feature selection). 3) When missing a positive is costly (disease screening). Exercise: precision 8/20 = 0.40; recall 8/10 = 0.80.

## 17. Further reading
- scikit-learn user guide ([scikit-learn.org](https://scikit-learn.org))
- Microsoft Learn: Responsible AI dashboard (verify)
- [scikit-learn user guide: metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) (verify).

## 18. Gaps identified and filled
**Also covered:** decision flow, thresholds, imbalance handling, platform mapping.

---
**Previous:** [AI landscape and the machine learning lifecycle](02-AI-Landscape-and-ML-Lifecycle.md) · **Next:** [Deep learning and neural networks](04-Deep-Learning-and-Neural-Networks.md) · [Learning path](../LEARNING-PATH.md)
