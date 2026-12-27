# 18 Data poisoning and model supply chain

**Step 141 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026.

## 1. Title and learning goals
- Explain poisoning and backdoor attacks.
- Secure datasets, models and ML libraries.
- Verify model provenance.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Threat modelling](17-Threat-Modelling-AI-Systems.md); [SCA](../07%20Containers%20Delivery%20and%20DevSecOps/14-SAST-and-Software-Composition-Analysis.md).

## 4. Why
Models inherit the quality and safety of their data and artefacts; downloaded weights can carry malicious code. Serialised model formats (for example Python pickle) can execute code on load.

## 5. What it is
**Plain language.** Poisoning corrupts what the model learns; supply-chain attacks hide in the files and libraries you download.
**Technical definition.** *Data poisoning*: inserting malicious or biased samples to degrade or backdoor a model. *Model supply chain*: pre-trained models, datasets, ML frameworks, containers and plugins.

## 6. How it works
Controls:
1. Data provenance and versioning; restrict write access to datasets.
2. Validate and sanitise training data; detect outliers and label flips.
3. Use safe formats (safetensors) and scan model files; never load untrusted pickles.
4. Pin and verify artefacts by hash/signature; use private registries; SBOM/ML-BOM.
5. Isolate training and evaluation environments; evaluate for backdoors and regressions before promotion.
6. For RAG: control who can add documents; review content sources.

![Animated diagram: 6. How it works](../images/09-18-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[Data sources] --> Val[Validate + provenance] --> Train[Isolated training] --> Eval[Eval + backdoor tests] --> Reg[(Signed model registry)] --> Deploy
    Ext[Public models/libs] --> Scan[Scan + hash pin] --> Reg
```

</details>

## 7. Need and when to use it
Any team training, fine-tuning or downloading models. Higher rigour for safety-critical systems.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Model registry | Azure ML registries, Foundry model catalog | SageMaker Model Registry | Vertex AI Model Registry | MLflow, Hugging Face (private) |
| Artefact scanning | Defender for Cloud, ACR scanning | ECR/Inspector | Artifact Analysis | Trivy, ModelScan, picklescan |
| Data lineage | Microsoft Purview | Glue Data Catalog / DataZone | Dataplex | OpenLineage |

## 9. How to use it (hands-on, Azure first)
1. Store datasets in Blob with versioning, immutable storage for gold sets, private endpoints.
2. Register models in Azure ML registry with metadata (dataset hash, code commit).
3. Scan: `modelscan -p ./model` (verify tool usage); prefer safetensors.
4. Pin Python dependencies with hashes (`pip install --require-hashes`).
5. Gate promotion on evaluation suite including adversarial samples.
- AWS: SageMaker registry approvals. GCP: Vertex registry.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-18-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Data[(Versioned data)] --> Pipe[Training pipeline: managed identity] --> Reg[(Registry: signed, scanned)]
    Reg -->|approval| Endpoint[Inference endpoint]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Reproducible pipelines. |
| Security | Core. |
| Cost | Rebuild cost after poisoning is high. |
| Operations | Lineage and approvals. |
| Performance | Eval gates add time. |

## 12. Security, governance and cost
Licence compliance for datasets and models; access reviews; retain lineage for audits.

## 13. Common pitfalls and anti-patterns
- Loading models from unknown hubs.
- Training on scraped data with no checks.
- Shared notebooks with production credentials.
- No rollback model.

## 14. Solution Architect decision lens
**Trade-offs:** openness (public models) vs control. **Ask:** Where does every artefact come from? **Checklist:** [ ] provenance [ ] safe formats [ ] hash pinning [ ] eval gates [ ] rollback.

## 15. Glossary
- **Poisoning:** harmful examples added to training data or a knowledge base.
- **Backdoor:** hidden behaviour that a secret signal switches on.
- **Provenance:** proof of where and how software was built.
- **Pickle:** a Python file format that can run code when it is opened.
- **safetensors:** a safer file format for model weights.
- **ML-BOM:** the list of data, models and libraries in an AI system.
- **Lineage:** where data came from and what was done to it.
- **Registry:** the place where images are stored.

## 16. Self-check questions and an exercise
1. Why is pickle risky?
2. What is a backdoor trigger?
3. Name two provenance controls.
**Exercise.** Design intake for a downloaded open model.
**Answers.** 1) Loading can run arbitrary code. 2) Hidden pattern causing malicious behaviour. 3) Signed registry, hashes. Exercise: quarantine, scan, evaluate in sandbox, register with metadata, approve, deploy.

## 17. Further reading
- OWASP LLM03 Supply Chain and LLM04 Data and Model Poisoning (genai.owasp.org).
- Hugging Face safetensors docs (verify).

## 18. Gaps identified and filled
**Also covered:** Safe formats, registries, RAG ingestion control.

---
**Previous:** [Threat modelling AI systems](17-Threat-Modelling-AI-Systems.md) · **Next:** [Model attacks and AI privacy](19-Model-Attacks-and-AI-Privacy.md) · [Learning path](../LEARNING-PATH.md)
