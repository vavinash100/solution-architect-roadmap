# 05 AI evals: Azure AI Evaluation SDK, Foundry evaluations, AWS and GCP equivalents, Ragas and DeepEval

**Step 161 of 194** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Evaluation tooling changes quickly: SDK versions, preview labels and metric names below are a sketch. Check each vendor's current documentation ("verify") before relying on a name or a feature. No prices or limits are stated: check current pricing. Azure first.

## 1. Title and learning goals
- Explain what an "eval" is and why AI applications need them the way normal software needs tests.
- Choose between managed evaluation services (Azure, AWS, GCP) and open-source frameworks (Ragas, DeepEval).
- Build a small evaluation loop: dataset → run the app → score with evaluators → decide pass or fail → gate a release.
- Design the evaluation strategy for a RAG or agent solution as a Solution Architect.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG and Vector Databases](../17%20RAG%20and%20Vector%20Databases/README.md); [01 AI agents fundamentals](../18%20Agentic%20AI%20and%20Frameworks/01-AI-Agents-and-Agentic-AI-Fundamentals.md); [04 AI guardrails](04-AI-Guardrails-Architecture-and-Implementation.md). Basic Python helps for section 9.

## 4. Why
A language model gives a different answer each time, can sound confident while being wrong, and changes behaviour when you swap the model, edit a prompt or change the retrieval settings. Normal unit tests ("2 + 2 must equal 4") cannot judge "is this summary faithful to the document?". Evals are the repeatable way to measure answer quality, safety and agent behaviour **before** release and **after** release in production.

## 5. What it is
**Plain language.** An eval is a quiz for your AI application. You prepare questions (and sometimes model answers), let the application answer, and have a grader score each answer. The grader is a formula, a second AI model acting as a judge ("LLM-as-a-judge"), or a human.

**Technical definition.** An evaluation run applies one or more *evaluators* (metric functions) to rows of a *dataset* (query, context, response, optional ground truth), producing scores and pass or fail results that are stored and compared across versions.

Three kinds of evaluator:

| Kind | Example | Needs ground truth? | Cost and speed |
|---|---|---|---|
| Computation-based (math) | F1 score, BLEU, ROUGE, exact match | Yes | Cheap, fast, shallow |
| AI-assisted (LLM-as-judge) | Groundedness, relevance, coherence, faithfulness | Often no | Costs judge-model tokens, slower |
| Safety or risk evaluators | Violence, hate, self-harm, jailbreak and protected-material checks | No | Usually a managed classifier service |

## 6. How it works
![Animated diagram: 6. How it works](../images/20-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D["Eval dataset: queries, context, expected answers"] --> R["Run your app or agent"]
    R --> O["Responses, retrieved context, tool calls"]
    O --> E["Evaluators: math, LLM judge, safety"]
    E --> S["Scores and pass or fail per row"]
    S --> G{"Meets thresholds?"}
    G -->|yes| P["Release or promote"]
    G -->|no| F["Fix prompt, retrieval or model"]
    F --> R
    P --> M["Production: sample traces and keep scoring"]
    M --> D
```

</details>
The loop has an inner part (offline, before release) and an outer part (online, on sampled production traffic). Failures found in production become new rows in the dataset.

## 7. Need and when to use it
- **Use** whenever a model, prompt, retrieval setting, tool or guardrail changes; before each release; and continuously on sampled production traffic.
- **Use early** for RAG and agents, where the number of moving parts is high.
- **Do not** treat a single average score as proof of quality. A judge model has biases and noise (see pitfalls).
- **Do not** skip human review for high-stakes domains (medical, legal, financial).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed evaluation service | Microsoft Foundry evaluations (portal and SDK, cloud evaluation) | Amazon Bedrock Evaluations (model evaluation, RAG evaluation) | Gen AI evaluation service in Gemini Enterprise Agent Platform (formerly Vertex AI) | Braintrust, LangSmith (platforms) |
| Local SDK | `azure-ai-evaluation` (Python) | Boto3 Bedrock evaluation job APIs | Vertex AI SDK for Python (GenAI client `evals`) | Ragas, DeepEval, TruLens, Promptfoo |
| LLM-as-judge | AI-assisted evaluators with your Azure OpenAI deployment | Curated judge models managed by Bedrock, or your own | Rubric-based and adaptive-rubric metrics, pointwise and pairwise | Any model you choose |
| RAG metrics | Groundedness, retrieval, relevance evaluators | Knowledge Bases retrieve and retrieve-and-generate evaluation: correctness, completeness, faithfulness, citation metrics (verify list) | Rubric and custom metrics (verify RAG-specific set) | Ragas: faithfulness, context precision, context recall, answer relevancy |
| Safety and red team | Risk and safety evaluators; automated red-team runs | Bedrock Guardrails plus responsible-AI metrics such as harmfulness (verify) | Safety rubric metrics (verify) | Promptfoo red-team, DeepEval safety metrics |
| Agent evaluation | Agent evaluators such as tool-call accuracy; agent target and response evaluation | Agent evaluation features (verify current status) | Agent evaluation with traces | DeepEval agent metrics |
| Human review | Human-in-the-loop through your own workflow | Bedrock human evaluation workflow | Human rating through your workflow | Label Studio, spreadsheets |
| Bring your own responses | Dataset evaluation of pre-computed JSONL | Yes: evaluate models or RAG hosted anywhere | Yes: supply predictions as input | All open-source frameworks |

**Choosing.** Stay inside your cloud's service when data residency, role-based access control and a single portal matter. Pick open-source frameworks when you want the same tests to run in CI on any model or cloud, or when you need a metric the managed service lacks. Many teams use both: managed service for governance and dashboards, DeepEval in pull requests, Ragas for retrieval diagnosis.

## 9. How to use it (hands-on, Azure first)
**A. Local, in your development environment (Azure AI Evaluation SDK).**
1. Install: `pip install azure-ai-evaluation`.
2. Prepare a JSONL file with one row per test: `query`, `context`, `response`, optional `ground_truth`.
3. Create a judge configuration that points to your Azure OpenAI deployment (endpoint and deployment name from environment variables; authenticate with `DefaultAzureCredential`, never keys in code).
4. Instantiate evaluators and call `evaluate(...)` over the dataset.
```python
# sketch (verify class names and arguments for your SDK version)
import os
from azure.ai.evaluation import evaluate, GroundednessEvaluator, RelevanceEvaluator, F1ScoreEvaluator

model_config = {
    "azure_endpoint": os.environ["AZURE_OPENAI_ENDPOINT"],
    "azure_deployment": os.environ["AZURE_OPENAI_DEPLOYMENT"],
    # use Microsoft Entra ID auth, no api_key in code
}
result = evaluate(
    data="eval_rows.jsonl",
    evaluators={
        "groundedness": GroundednessEvaluator(model_config),
        "relevance": RelevanceEvaluator(model_config),
        "f1": F1ScoreEvaluator(),
    },
    # azure_ai_project=<your Foundry project>  # optional: log results to the project
)
print(result["metrics"])
```
5. Optionally log the run to a Foundry project so the team sees results in the portal.

**B. In the cloud (Foundry evaluations).** Using the Foundry SDK (`azure-ai-projects`, version 2.0 or later per current documentation) you create an evaluation with a data source and then run it. Documented data sources include: a JSONL dataset of pre-computed responses; model target runs (queries sent to a model at run time); agent target runs; agent responses fetched by response ID; traces already captured in Application Insights; synthetic data generation (preview); and automated red-team runs. You need an Azure OpenAI chat deployment for AI-assisted evaluators and the Azure AI User role on the project. Evaluations can be scheduled, and continuous evaluation can sample production agent responses. Several of these features are in public preview: verify status before production use.

**C. Open source, same idea, any cloud.**
```python
# Ragas sketch (verify imports for your version)
from ragas import evaluate, EvaluationDataset
from ragas.metrics import faithfulness, context_precision, context_recall, answer_relevancy
# dataset rows: user_input, retrieved_contexts, response, reference
```
```python
# DeepEval sketch, pytest style (verify imports for your version)
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric, FaithfulnessMetric

def test_refund_answer():
    case = LLMTestCase(input="What is the refund window?",
                       actual_output=app_answer,
                       retrieval_context=retrieved_chunks)
    assert_test(case, [AnswerRelevancyMetric(threshold=0.7), FaithfulnessMetric(threshold=0.7)])
```
Run DeepEval with `pytest` in your CI pipeline so a quality regression fails the build, like any failing unit test.

**D. AWS and GCP equivalents.**
1. *AWS:* in Amazon Bedrock Evaluations create a model evaluation job (LLM-as-judge or human workflow) or a RAG evaluation job for a Knowledge Base or your own pipeline. Provide the dataset in S3, choose the judge model and metrics, and give Bedrock an IAM service role. You can bring your own inference responses to evaluate systems hosted elsewhere.
2. *GCP:* use the Gen AI evaluation service through the Vertex AI SDK. Define metrics (rubric-based, adaptive rubrics, or computation-based such as ROUGE and BLEU, or custom Python functions), supply a dataset with prompts and responses, and run the evaluation. The managed judge is a Gemini model.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/20-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Dev["Developer pull request"] --> CI["CI pipeline"]
    CI --> Fast["Fast eval: DeepEval or SDK on 50 golden rows"]
    Fast -->|pass| Stage["Deploy to staging"]
    Fast -->|fail| Block["Block merge"]
    Stage --> Full["Full cloud eval: Foundry evaluations on large dataset plus red team"]
    Full -->|pass| Prod["Production release"]
    Full -->|fail| Block
    Prod --> Trace["Traces in Application Insights"]
    Trace --> Online["Continuous evaluation on sampled traffic"]
    Online --> Dash["Dashboard and alerts"]
    Online --> Golden["Add failures to golden dataset"]
    Golden --> Fast
```

</details>
**Scenario.** A bank's policy-assistant (RAG over internal documents on Azure AI Search). Golden set: 200 questions written with the compliance team, each with the expected source document. Gates: groundedness and retrieval relevance above agreed thresholds, zero critical safety failures, no drop against the previous release. Ragas or the retrieval evaluators diagnose *where* a failure arose (retrieval or generation); the compliance team spot-checks a sample each release.

**RAG failure diagnosis table**

| Symptom | Likely layer | Metric to look at |
|---|---|---|
| Right documents missing from context | Retrieval | Context recall, retrieval evaluator |
| Irrelevant chunks crowd the context | Retrieval | Context precision |
| Answer contains claims not in context | Generation | Groundedness or faithfulness |
| Answer is true but does not address the question | Generation | Answer relevancy |
| Unsafe or policy-violating output | Guardrails | Safety evaluators, red team |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Regression gates catch quality drops from model or prompt changes. |
| Security | Red-team and safety evaluations find jailbreaks before attackers do; eval data may hold sensitive text. |
| Cost Optimization | Judge-model tokens add up: small fast sets in CI, large sets nightly, sample in production. |
| Operational Excellence | Versioned datasets, repeatable runs, dashboards and alerts. |
| Performance Efficiency | Compare models and settings on your own data, not a public leaderboard. |

## 12. Security, governance and cost
- Treat evaluation datasets as sensitive data: they can contain customer questions and internal documents. Apply the same access control, retention and masking as production data.
- Use managed identities and role assignments for the judge model and the project; no keys in notebooks.
- Judge-model calls are billed like any model usage and are subject to quota: check current pricing and rate limits, and schedule large runs off-peak.
- Record the evaluator version, judge model and dataset version with every result so scores stay comparable.
- Responsible AI: keep a human in the loop for high-risk decisions; evaluations do not replace governance.

## 13. Common pitfalls and anti-patterns
- **Vibe checks only.** Reading a few outputs and saying "looks fine".
- **Judge bias.** LLM judges can favour longer answers, their own model family, or the first option shown. Calibrate against human labels and keep the judge fixed between compared runs.
- **Tiny or unrepresentative datasets.** Include hard, ambiguous, adversarial and out-of-scope questions.
- **Optimising the metric.** If you tune until scores rise, refresh the dataset or you will overfit to it.
- **Mixing up component and end-to-end evaluation.** Score retrieval and generation separately, then together.
- **Ignoring production.** Offline scores do not capture real traffic; sample and score live traces.
- **Unversioned prompts and datasets.** You cannot explain why a score changed.

## 14. Solution Architect decision lens
- Which failures are unacceptable (safety, legal), and which are tolerable (style)? Set thresholds per risk.
- Who owns the golden dataset and who approves changes to it?
- Managed service, open source or both? Decide on data residency, CI portability, metric coverage and audit needs.
- Budget: judge-model cost per run × runs per day.
- Where do human reviewers fit, and how are their labels fed back to calibrate the judge?
- What is the rollback trigger if online scores fall?

## 15. Glossary
- **Eval / evaluation:** a repeatable measurement of AI output quality or safety.
- **Evaluator / metric:** the function that produces a score.
- **Golden dataset:** curated test rows with trusted expected answers or sources.
- **Ground truth:** the known correct answer or source.
- **LLM-as-a-judge:** using a language model to grade another model's output.
- **Groundedness / faithfulness:** the answer's claims are supported by the retrieved context.
- **Context precision / recall:** how relevant the retrieved chunks are / whether all needed information was retrieved.
- **Answer relevancy:** the answer addresses the question.
- **Pointwise / pairwise:** score one response / pick the better of two.
- **Red teaming:** deliberate adversarial testing to find unsafe behaviour.
- **Synthetic data:** test rows generated by a model.
- **Regression:** a quality drop after a change.
- **RAG:** retrieval-augmented generation. **CI:** continuous integration.

## 16. Self-check questions and an exercise
1. Why can't ordinary unit tests judge a summary? *Answer: the output is open-ended and varies; you need graded or judged quality measures, not exact equality.*
2. Name the three evaluator kinds. *Answer: computation-based, AI-assisted (LLM judge) and safety or risk evaluators.*
3. A RAG app gives true answers that ignore the question. Which metric fails? *Answer: answer relevancy, a generation-side problem.*
4. Retrieved chunks are mostly irrelevant. Which metric? *Answer: context precision (retrieval).*
5. Give two risks of LLM-as-a-judge. *Answer: bias toward length or own family, and noise; calibrate with human labels and fix the judge model.*
6. Why run evals in CI and in production? *Answer: CI blocks regressions before release; production sampling catches real-world drift and new failure modes.*

**Exercise.** Take a small RAG app. (1) Write 30 questions with expected source documents, including 5 out-of-scope and 5 adversarial ones. (2) Score with the Azure AI Evaluation SDK groundedness and relevance evaluators. (3) Score the same rows with Ragas or DeepEval. (4) Compare the two reports and list where they disagree. (5) Change the chunk size, rerun, and write down which metric moved. *Expected result:* a table of metric by configuration, with one justified recommendation, and at least one disagreement between judges that you explain.

## 17. Further reading
- Microsoft Learn: Azure AI Evaluation client library for Python (search "azure-ai-evaluation"): verify.
- Microsoft Learn: Microsoft Foundry, "Run evaluations from the SDK" and "Built-in evaluators": verify.
- AWS: Amazon Bedrock Evaluations page and the "Evaluate models or RAG systems using Amazon Bedrock Evaluations" blog post: verify.
- Google Cloud: Gen AI evaluation service overview in the Vertex AI documentation: verify.
- Ragas documentation and DeepEval documentation: verify.
- Next: [Testing AI agents with evals](06-Testing-AI-Agents-with-Evals.md) covers what to test, graders, trials and release gates.
- Related here: [RAG types](../17%20RAG%20and%20Vector%20Databases/README.md), [AI guardrails](04-AI-Guardrails-Architecture-and-Implementation.md), [Securing AI agents](../15%20AI%20Security/07-Securing-AI-Agents.md).

## 18. Gaps identified and filled
- **Also covered:** evals were not covered earlier.
- **Also covered:** Cloud mapping for Azure, AWS and GCP plus open source, with a decision guide.
- **Also covered:** RAG failure diagnosis table and CI plus production evaluation architecture.
- Not verified here: exact current metric lists on AWS and GCP, agent-evaluation maturity outside Azure, and preview status of individual Foundry features. Marked "verify".

**Self-review checklist:** 18 sections present ☑ diagrams labelled ☑ acronyms defined ☑ no prices or limits invented ☑ no secrets in examples ☑ unverified links marked "verify" ☑ date stated (December 2026) ☑

---
**Previous:** [AI guardrails: architecture and implementation](04-AI-Guardrails-Architecture-and-Implementation.md) · **Next:** [Testing AI agents with evals: traces, graders, trials and release gates](06-Testing-AI-Agents-with-Evals.md) · [Learning path](../LEARNING-PATH.md)
