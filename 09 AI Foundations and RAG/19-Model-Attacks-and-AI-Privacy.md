# 19 Model attacks and AI privacy

**Step 142 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026.

## 1. Title and learning goals
- Describe model extraction, inversion, membership inference and evasion.
- Apply privacy-preserving controls.
- Decide what data may reach a model.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Threat modelling](17-Threat-Modelling-AI-Systems.md).

## 4. Why
Models can leak what they learned and be copied or fooled through their public interface. Privacy regulation applies to training data and prompts that contain personal data.

## 5. What it is
**Plain language.** Attackers can steal a model by querying it, work out whether a person's record was in training, reconstruct private inputs, or craft inputs that fool it.
**Technical definitions.**
- *Extraction/theft:* approximating the model from many queries.
- *Inversion:* recovering training features from outputs.
- *Membership inference:* deciding whether a record was in the training set.
- *Evasion (adversarial examples):* small input changes causing wrong outputs.

## 6. How it works
Defences:
1. Rate limit and monitor query patterns; authenticate; return minimal outputs (labels over full probabilities).
2. Reduce memorisation: de-duplicate data, regularise, differential privacy where feasible.
3. Minimise and de-identify data before training; consent and retention rules; purpose limitation.
4. Adversarial testing and robust training for classifiers; input validation.
5. For LLMs: filter sensitive output, avoid training on secrets, keep private data in retrieval (with ACLs) rather than weights where possible.

![Animated diagram: 6. How it works](../images/09-19-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Atk[Attacker] -->|many queries| API[Model API] -->|outputs| Atk
    API --> RL[Rate limit + anomaly detection]
    Data[(Training data)] --> DP[Minimise + de-identify + DP] --> Model
```

</details>

## 7. Need and when to use it
Higher priority for models trained on personal or proprietary data, or exposed publicly.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| PII detection | Azure AI Language PII detection, Purview | Comprehend PII, Macie | Sensitive Data Protection | Presidio |
| Differential privacy | Open-source SmartNoise (verify) | Libraries | TensorFlow Privacy | Opacus, OpenDP |
| Monitoring | APIM analytics, Defender for Cloud | CloudWatch, GuardDuty | Cloud Monitoring | custom |
| Confidential compute | Confidential VMs/containers, Azure confidential AI (verify) | Nitro Enclaves | Confidential VMs | open-source TEEs |

## 9. How to use it (hands-on, Azure first)
1. Run PII detection/redaction on data before fine-tuning and on prompts logged for analytics.
2. Put the model behind APIM with per-key quotas; alert on high-volume systematic queries.
3. Test membership inference risk with open-source audit tools (verify) before releasing a fine-tuned model.
4. Keep logs of prompts redacted and access-controlled; set retention.
- AWS: Macie + Comprehend. GCP: Sensitive Data Protection.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-19-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Raw[(Raw data)] --> Redact[PII redaction] --> Train[Fine-tune in private network] --> Model
    User --> APIM[Quota + auth] --> Model
    Model --> OutFilter[Output filter] --> User
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Rate limits protect capacity. |
| Security | Core. |
| Cost | Theft by query drives cost; quotas help. |
| Operations | Privacy reviews, DSAR handling. |
| Performance | Filters add latency. |

## 12. Security, governance and cost
Data protection impact assessments; honour deletion requests (hard once in weights; plan retraining policy); vendor terms on training with your data.

## 13. Common pitfalls and anti-patterns
- Fine-tuning on raw customer records.
- Returning full confidence vectors publicly.
- Unlimited anonymous access.
- Assuming "anonymised" data cannot be re-identified.

## 14. Solution Architect decision lens
**Trade-offs:** model utility vs privacy; transparency vs leakage. **Ask:** What personal data enters training or prompts? Legal basis? **Checklist:** [ ] data minimisation [ ] redaction [ ] query limits [ ] output filters [ ] retention plan.

## 15. Glossary
- **Model extraction:** copying a model by asking it many questions.
- **Model inversion:** getting private training data back out of a model.
- **Membership inference:** finding out whether a person's data was used in training.
- **Adversarial example:** input changed slightly so that the model gets it wrong.
- **Differential privacy:** adding noise so that no single person can be recognised.
- **PII:** personal data that points to one person.
- **Memorisation:** the model repeats parts of its training data.
- **DPIA:** a study of the risks to people before you use their data in a new way.

## 16. Self-check questions and an exercise
1. What does membership inference reveal?
2. Why limit output detail?
3. Why is deletion hard for trained models?
**Exercise.** Choose controls for a medical-triage model.
**Answers.** 1) Whether a record was used in training. 2) Detailed scores help attackers copy or probe. 3) Data influences weights; may need retraining. Exercise: strong minimisation, DP or isolation, access control, legal review, audit.

## 17. Further reading
- NIST AI 100-2 adversarial machine learning taxonomy (verify).
- OWASP LLM02 Sensitive Information Disclosure (genai.owasp.org).

## 18. Gaps identified and filled
**Also covered:** Deletion challenge, tooling, DPIA.

---
**Previous:** [Data poisoning and model supply chain](18-Data-Poisoning-and-Model-Supply-Chain.md) · **Next:** [OWASP LLM Top 10 and prompt injection](20-OWASP-LLM-Top-10-and-Prompt-Injection.md) · [Learning path](../LEARNING-PATH.md)
