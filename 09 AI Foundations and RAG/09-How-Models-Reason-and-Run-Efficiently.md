# 09 How models reason and run efficiently: reasoning models, caching, quantisation, experts and distillation

**Step 144 of 218** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first. **Web-checked (Dec 2026):** reasoning model behaviour in Azure OpenAI, and prompt caching, on Microsoft Learn. Model support, parameters and limits change often: verify for the model you deploy. No prices are stated.

## 1. Title and learning goals
- Explain what a reasoning model does differently and when it is worth it.
- Explain KV cache and prompt caching, and structure prompts to benefit.
- Explain quantisation, Mixture of Experts and distillation, and what each trades away.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[LLMs](08-LLMs-Transformers-Prompting-and-Fine-Tuning.md): tokens, attention and the context window.

## 4. Why
These five ideas explain most of the bill and the waiting time of an AI system: why one model answers in a second and another in a minute, why the same prompt can cost less the second time, and why a small model can sometimes replace a large one.

## 5. What it is
| Term | Plain meaning | Who controls it |
|---|---|---|
| Reasoning model | Works through hidden steps before answering | You choose the model and effort |
| KV cache | Saved attention results, so earlier tokens are not recomputed while generating | The serving engine |
| Prompt caching | Reusing that saved work across requests that start the same way | The provider; you shape the prompt |
| Quantisation | Storing the model's numbers with fewer bits | Whoever hosts the model |
| Mixture of Experts (MoE) | Only some parts of the model work on each token | The model's designer |
| Distillation | Training a small model to imitate a large one | You or the model's designer |

## 6. How it works
**1. Reasoning models.**
![Animated diagram: A reasoning model](../images/09-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Question and effort] --> M[Model] --> T[Hidden reasoning tokens] --> A[Answer]
    T --> B[Billed as output]
```
</details>

In Azure OpenAI these models spend **reasoning tokens** that you do not see. They are counted and billed with the output, and reported in the usage details. You steer the amount with `reasoning_effort`. Several familiar settings, such as `temperature` and `top_p`, are not supported, and the output limit parameter is different (`max_completion_tokens`, or `max_output_tokens` in the Responses API).

**How this relates to chain of thought:** asking an ordinary model to "think step by step" is a prompting technique. A reasoning model is trained to do it, so give it the goal and the constraints rather than a script of steps.

**2. KV cache.** A model generates one token at a time. For attention it needs a *key* and a *value* for every earlier token. Instead of recomputing them at each step, the server keeps them in memory: the **KV cache**. It makes generation much faster, and it uses memory that grows with the length of the conversation and the number of users.

Illustrative size, for a model with 32 layers, 8 key-value heads of 128 values each, stored in 16 bits:

`2 (key and value) × 32 × 8 × 128 × 2 bytes = 128 KB per token`, so a 32,000-token conversation needs about **4.1 GB** for one user. This is why long contexts limit how many users a GPU can serve.

**3. Prompt caching.**
![Animated diagram: Prompt caching](../images/09-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant App
    participant Model
    App->>Model: rules + question A
    Model-->>App: answer (prefix state kept)
    App->>Model: same rules + question B
    Model-->>App: answer, prefix reused (cached_tokens > 0)
```
</details>

In Azure OpenAI caching is automatic on supported models. The prompt must be at least **1,024 tokens** and start **identically**. The response reports `cached_tokens`, and cached input is charged at a lower rate (check current pricing). The cache is temporary.

**4. Quantisation.** Model weights are numbers. Storing each in fewer bits makes the model smaller and often faster, with some loss of precision. For a model with 7 billion weights, the weights alone need about:

| Format | Bytes per weight | Approximate size |
|---|---|---|
| 16-bit (FP16) | 2 | 14 GB |
| 8-bit (INT8) | 1 | 7 GB |
| 4-bit (INT4) | 0.5 | 3.5 GB |

The KV cache and overheads come on top.

**5. Mixture of Experts.**
![Animated diagram: Mixture of Experts](../images/09-09-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T[Token] --> R{Router}
    R -->|chosen| E1[Expert 1] --> O[Combine]
    R -->|chosen| E2[Expert 2] --> O
    R -.->|idle| E3[Expert 3]
```
</details>

The "experts" are sub-networks, not subject specialists with names. The router learns where to send each token.

**6. Distillation.**
![Animated diagram: Distillation](../images/09-09-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T[Teacher: large model] --> D[(Prompt and answer pairs)] --> S[Student: small model] --> E{Passes evals?}
    E -->|yes| P[Production]
    E -->|no| D
```
</details>

**In short: small language models (SLMs).** These models are small enough for a laptop, phone or modest server, such as the Phi, Gemma and small Llama or Mistral families. They suit classification, extraction, offline use and private data. They know less and follow long instructions less reliably, so give them narrow tasks and test them. A common design sends easy requests to the small model and the rest to a large one.

## 7. Need and when to use it
| You want | Try | Think twice when |
|---|---|---|
| Better answers to hard multi-step problems | A reasoning model | The task is lookup, classification or chat |
| Lower cost and latency with long, repeated instructions | Prompt caching | Every request starts differently |
| To run a model on smaller hardware | A quantised model | Accuracy is critical and untested |
| Capacity from a very large open model | An MoE model | You cannot hold the whole model in memory |
| A cheap model for one high-volume task | Distillation | Volume is low, or the task keeps changing |

**Order of effort:** first shorten and reorder prompts, then route easy requests to a small model, then consider distillation or self-hosting.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Reasoning models | Azure OpenAI and other models in Microsoft Foundry | Amazon Bedrock | Gemini Enterprise Agent Platform (formerly Vertex AI) | Open-weight reasoning models |
| Prompt caching | Azure OpenAI automatic caching | Bedrock prompt caching (verify) | Vertex context caching (verify) | vLLM prefix caching |
| Distillation | Stored completions and fine-tuning in Foundry (verify) | Bedrock Model Distillation (verify) | Vertex tuning (verify) | Hugging Face libraries |
| Quantised self-hosting | AKS with vLLM; Foundry Local on devices (verify) | SageMaker, EKS | GKE | Ollama, llama.cpp, vLLM |

## 9. How to use it (hands-on, Azure first)
**Call a reasoning model and read what it used** (sketch; verify SDK and model support):

```python
resp = client.chat.completions.create(
    model=DEPLOYMENT,
    messages=[{"role": "user", "content": question}],
    reasoning_effort="medium",
    max_completion_tokens=4000,
)
u = resp.usage
print(u.completion_tokens_details.reasoning_tokens, "reasoning tokens")
print(u.prompt_tokens_details.cached_tokens, "cached input tokens")
```

**Order a prompt for caching.**
```text
1. System rules              (same for everyone)
2. Tool definitions          (same for everyone)
3. Reference documents       (same for many requests)
4. Conversation history      (grows)
5. The new question, date, user name   (changes every time)
```
A timestamp or user name placed at the top makes every request different, and nothing is reused.

**See what quantisation does, with no libraries.**
```python
weights = [0.82, -1.27, 0.003, 0.41, -0.55]

scale = max(abs(w) for w in weights) / 127        # int8 range is -127..127
stored = [round(w / scale) for w in weights]      # one byte each
restored = [round(q * scale, 3) for q in stored]

print("stored  ", stored)
print("restored", restored)
print("largest error", round(max(abs(a - b) for a, b in zip(weights, restored)), 4))
```
Output:
```text
stored   [82, -127, 0, 41, -55]
restored [0.82, -1.27, 0.0, 0.41, -0.55]
largest error 0.003
```
The tiny weight 0.003 became zero. Across billions of weights such losses can change answers, so evaluate the quantised model on your own test set.

## 10. Architecture patterns and a reference scenario
- **Model router:** a cheap step decides whether a request needs the small, the large or the reasoning model.
- **Cache-friendly prompt layout:** stable first, variable last.
- **Distil, then fall back:** the small model answers, and low-confidence or failed checks go to the large one.
- **Asynchronous reasoning:** long reasoning calls run as background jobs, with a status for the user.

**Reference scenario: a support desk.** Most tickets are classified by a small distilled model. A shared 3,000-token policy preamble sits at the start of every prompt, so it is cached. Disputed refunds, a small share, go to a reasoning model in the background and a person approves the result.

### Worked failure walkthrough: a genius for "yes" and "no"
1. **What happened.** To be safe, the team used the strongest reasoning model at the highest effort for everything, including the question "Is this email a complaint?"
2. **Signal.** Each email takes 25 seconds. The bill is thirty times higher than planned. The result is no better than before.
3. **Look at the usage.** The visible answer has 1 token: "yes". The invisible thinking has 2,000, and it is paid for.
4. **Fix.** Sort the tasks. *Simple sorting:* a small model without long thinking. *Writing:* a medium one. *Difficult planning or calculation:* the strong one.
5. **Prevent.** For each task, test the smallest model first with 50 examples. Go up only when it is measurably too weak. Watch the thinking tokens separately in the cost report.

## 11. Well-Architected view
- **Reliability:** set timeouts that suit reasoning calls; keep a fallback model.
- **Security:** hidden reasoning is not a safety control; validate outputs and actions.
- **Cost:** watch reasoning and cached tokens separately; set budgets per feature.
- **Operations:** re-run evaluations when you change model, effort level or quantisation.
- **Performance:** stream where possible; cache; use the smallest model that passes.

## 12. Security, governance and cost
Self-hosting moves patching, scaling and safety filtering to you. Before training on a model's output, check the provider's terms. Treat prompts and stored completions as business data with a retention rule. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Pitfall | Why it hurts | Better |
|---|---|---|
| Reasoning model for everything | Slow and expensive | Route by difficulty |
| Very small output limit on a reasoning call | Hidden tokens use it up and the answer is empty or cut | Leave generous room |
| Sending `temperature` to a reasoning model | The request fails | Use the supported settings |
| Variable text at the start of the prompt | No cache hits | Move it to the end |
| Trusting a quantised or distilled model without tests | Quality drops unnoticed | Compare on the same evaluation set |
| Assuming MoE saves memory | All experts must be loaded | Size for the whole model |

## 14. Solution Architect decision lens
Ask: how hard is the typical request? What latency will users accept? How much of each prompt repeats? What volume justifies training a small model? Who will operate a self-hosted model? How will we know quality has not dropped?

## 15. Glossary
- **Reasoning token:** text that a model produces to think before it answers; you usually pay for it.
- **Reasoning effort:** a setting for how long the model thinks.
- **Chain of thought:** working through a problem step by step.
- **KV cache:** saved work on earlier tokens, so that the next one is faster.
- **Prompt (prefix) caching:** reusing the work for a part of the prompt that stays the same.
- **Cache hit:** the saved work or answer could be used.
- **Quantisation:** storing model numbers with less precision, to save memory.
- **FP16, INT8, INT4:** number formats from more to less precise.
- **Mixture of Experts:** a model with several parts, of which only some work on each token.
- **Router:** chooses the right model, tool or path.
- **Distillation:** training a small model to copy a large one.
- **Teacher:** the large model that is copied.
- **Student:** the small model that learns.

## 16. Self-check questions and an exercise
1. Why can a reasoning call cost much more than its visible answer suggests?
2. What is the difference between KV cache and prompt caching?
3. Where should the user's name go in a cached prompt?
4. About how large are 7 billion weights at 4 bits?
5. Does MoE reduce the memory needed to load a model?
6. What must you do before replacing a large model with a distilled one?

**Exercise.** A chatbot sends 5,000 tokens of rules and documents, then a 100-token question, 50,000 times a day. List three changes that lower cost, in order.

**Answers.** 1) Hidden reasoning tokens are billed as output. 2) KV cache reuses work within one generation; prompt caching reuses it across requests with the same start. 3) At the end. 4) About 3.5 GB, for the weights alone. 5) No. 6) Test both on the same evaluation set. Exercise: put the stable 5,000 tokens first so they are cached; retrieve only the relevant passages; route simple questions to a smaller model.

## 17. Further reading
- [Azure OpenAI reasoning models](https://learn.microsoft.com/azure/foundry/openai/how-to/reasoning)
- [Prompt caching](https://learn.microsoft.com/azure/foundry/openai/how-to/prompt-caching)
- 'Distilling the Knowledge in a Neural Network' (arXiv 1503.02531)

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [LLMs: transformers, prompting and fine-tuning](08-LLMs-Transformers-Prompting-and-Fine-Tuning.md) · **Next:** [RAG fundamentals and pipeline](10-RAG-Fundamentals-and-Pipeline.md) · [Learning path](../LEARNING-PATH.md)
