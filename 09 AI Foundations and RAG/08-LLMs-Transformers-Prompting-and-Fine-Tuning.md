# 08 LLMs: transformers, prompting and fine-tuning

**Step 143 of 218** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 5 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain tokens, embeddings, attention and the context window.
- Choose between prompting, RAG and fine-tuning (LoRA/QLoRA).
- Control output and cost.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[NLP](05-NLP-and-Text-Representation.md), [Generative AI](07-Generative-AI-Models-and-Types.md).

## 4. Why
This document covers tokenisation (BPE), pre-training, transformer layers, embeddings, fine-tuning, RAG, evaluation, tools/agents and a RAG-vs-fine-tuning-vs-prompting comparison. Cost, latency and safety trade-offs.

## 5. What it is
**Plain language.** A model trained on huge text to predict the next word, which turns out to do many language tasks.
**Technical definition.** Decoder-only *transformer*: tokens → embeddings → stacked layers of self-attention and feed-forward → probability over next token. Pre-training (self-supervised), then instruction tuning and preference tuning (RLHF/DPO).

## 6. How it works
1. Text → tokens (BPE).
2. Tokens → embeddings + positional information.
3. Self-attention mixes context; repeated over layers.
4. Output distribution; decoding (temperature, top-p, max tokens) selects the next token.
5. Loop until stop.

![Animated diagram: 6. How it works](../images/09-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T[Text] --> Tok[Tokenise] --> Emb[Embed] --> Blocks[Transformer blocks: attention + FFN] --> Logits --> Dec[Decode: temperature/top-p] --> Next[Next token]
    Next -->|append| Tok
```

</details>
Adaptation choices:
| Need | Use |
|---|---|
| Better instructions/format | Prompting (few-shot) |
| Fresh or private knowledge | RAG |
| Style, domain skill, smaller cheaper model | Fine-tuning (LoRA/QLoRA = parameter-efficient) |

### Six ideas explained with examples

**1. System prompt.** The standing instructions sent before the user's message: who the assistant is, what it may do, how to answer and what to do when it does not know.

| Weak | Better |
|---|---|
| "You are a helpful assistant." | "You answer questions about our leave policy. Use only the text provided. If the answer is not there, say so and name the HR mailbox. Reply in at most five sentences." |

It guides behaviour but is **not a security boundary**: a user or a document can try to override it, and it can leak. Never put secrets in it, and enforce permissions in code.

**2. Temperature.** The model scores every possible next token; temperature controls how strongly it favours the top ones.

![Animated diagram: Temperature](../images/09-08-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[The sky is] --> M[Model scores] --> Low[Low temperature: blue]
    M --> High[High temperature: more variety]
```
</details>

```python
import math

scores = {"blue": 4.0, "grey": 2.5, "falling": 1.0}      # illustrative model scores

for t in (0.2, 1.0, 1.5):
    e = {w: math.exp(s / t) for w, s in scores.items()}
    total = sum(e.values())
    print(t, {w: f"{v / total:.1%}" for w, v in e.items()})
```
Output:
```text
0.2 {'blue': '99.9%', 'grey': '0.1%', 'falling': '0.0%'}
1.0 {'blue': '78.6%', 'grey': '17.5%', 'falling': '3.9%'}
1.5 {'blue': '66.5%', 'grey': '24.5%', 'falling': '9.0%'}
```
**top-p** is the related setting: sample only from the most likely tokens whose probabilities add up to p. Change one of the two, not both. Reasoning models generally do not accept either (see [How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](09-How-Models-Reason-and-Run-Efficiently.md)).

**3. Context window.** The most tokens a model can handle in one call, counting your input and its output. The model remembers nothing between calls: a "chat memory" is your application sending history again.

![Animated diagram: Context window](../images/09-08-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[System prompt] --> W[Context window]
    H[History, trimmed] --> W
    R[Retrieved passages] --> W
    W --> A[Answer]
```
</details>

Example budget for an illustrative 16,000-token window: rules 1,000; retrieved text 8,000; history 4,000; answer 3,000. When history passes its share, drop the oldest turns or summarise them. Bigger is not automatically better: cost rises, and a key fact in the middle of a very long input is more easily missed.

**4. Attention.** For each token, the model weighs how much every other relevant token matters. In "The server rejected the token because **it** had expired", attention helps link "it" to "token" rather than "server". Each token compares with many others, so work grows roughly with the square of the length.

**5. Hallucination.** A fluent answer that is false or unsupported, such as an invented API parameter or a policy that does not exist. It happens because the model produces likely text, not verified facts.

| Reduce it by | Detect it by |
|---|---|
| Giving the source text (RAG) | Groundedness evaluation |
| Allowing "I don't know" | Checking that citations exist and support the claim |
| Asking for structured output and validating it | Running generated code and calls |
| Keeping a person in the loop for high impact | Sampling live answers |

It cannot be removed completely, so design for it.

**6. Reinforcement learning (RL).** Learning from a score instead of from correct answers: try, get a reward, adjust. For chat models it is used after pre-training and instruction tuning.

![Animated diagram: Reinforcement learning](../images/09-08-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    M[Model answers] --> C[Compare] --> R[Reward] --> U[Update] --> M
```
</details>

- **RLHF** (from human feedback): people compare answers, a reward model learns their preference, and the model is trained against it.
- **DPO** (direct preference optimisation): trains on the preference pairs without a separate reward model.
- **Reinforcement fine-tuning:** a grader you write scores the answers; offered for some models (verify).
- **The risk:** the model may learn to please the scorer, for example with long confident answers, rather than to be right.

## 7. Need and when to use it
Start with prompting, add RAG for knowledge, fine-tune last. **Avoid** fine-tuning to inject changing facts.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hosted models | Foundry (Azure OpenAI, others) | Bedrock | Gemini Enterprise Agent Platform (formerly Vertex AI) | Self-hosted Llama, Mistral |
| Fine-tuning | Foundry fine-tuning (verify per model) | Bedrock customisation, SageMaker | Vertex tuning | Hugging Face PEFT |
| Inference serving | Foundry, AKS with vLLM | SageMaker, EKS | Vertex, GKE | vLLM, Ollama |

Choose by model availability, residency, enterprise controls, price; self-host only with GPU skills and a clear reason.

## 9. How to use it (hands-on, Azure first)
1. Deploy a model in Foundry; set `temperature` low for factual tasks.
2. Use a system prompt with role, rules and output format; test with a fixed evaluation set.
3. Count tokens before sending (tokeniser library) to control cost.
4. If fine-tuning, prepare 100s–1000s of clean prompt/response pairs; evaluate against the base model.
```python
# sketch; SDK names vary (verify)
resp = client.chat.completions.create(model=DEPLOYMENT, temperature=0.2, max_tokens=500,
  messages=[{'role':'system','content':'Answer in JSON.'},{'role':'user','content':q}])
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Q[Question] --> Router{Simple?}
    Router -->|yes| Small[Small cheap model]
    Router -->|no| Large[Large model + RAG context]
    Small & Large --> Check[Output validation] --> A[Answer]
```

</details>

### Worked failure walkthrough: trained, and wrong with more confidence
1. **What happened.** The shop wanted its assistant to know the products. It fine-tuned a model with 3,000 product descriptions.
2. **Signal.** The assistant now sounds exactly like the shop, and it invents prices and products that do not exist.
3. **Why.** Fine-tuning mainly teaches **how** to speak, not reliable facts. The model learned what a product description *looks like*, and it can now write convincing new ones.
4. **Contain.** Go back to the original model.
5. **Fix.** Facts come from a search or from a tool (RAG). If the tone is still not right, first try better instructions with three examples. Only then think about fine-tuning, for the tone.
6. **Prevent.** Ask before each training: "Do I want to change its **knowledge** or its **behaviour**?" For knowledge, training is almost always the wrong way.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retry/backoff on rate limits; fallback model. |
| Security | Prompt injection and data leakage controls ([OWASP LLM Top 10 and prompt injection](20-OWASP-LLM-Top-10-and-Prompt-Injection.md)). |
| Cost Optimization | Tokens are the cost unit: shorten prompts, cache, route (check pricing). |
| Operational Excellence | Evaluation sets in CI ([LLMOps, evaluation and responsible AI](../10%20Agents%20and%20AI%20Architecture/21-LLMOps-Evaluation-and-Responsible-AI.md)). |
| Performance Efficiency | Streaming; smaller models for simple tasks. |

## 12. Security, governance and cost
No secrets in prompts; data processing terms; logging policy; per-user quotas.

## 13. Common pitfalls and anti-patterns
- Using high temperature for factual answers.
- Assuming the model knows recent facts.
- Fine-tuning on poor or leaked data.
- Ignoring context-window limits.

## 14. Solution Architect decision lens
**Trade-offs:** prompt vs RAG vs fine-tune; hosted vs self-hosted. **Stakeholder questions:** What accuracy is needed, how often does knowledge change, what are volumes? **Checklist:** [ ] approach justified [ ] evaluation set [ ] cost model [ ] guardrails.

## 15. Glossary
- **System prompt:** the instructions that the application gives to the model.
- **Reinforcement learning:** learning from rewards.
- **DPO:** training a model directly on "this answer is better than that one".
- **Token:** a piece of text, often part of a word, that a model reads and writes.
- **BPE:** a method for cutting text into tokens.
- **Context window:** how much text a model can look at in one go.
- **Attention:** the way a model decides which words matter for each other.
- **Temperature:** how varied the answers are; low means more predictable.
- **top-p:** limits the choice to the most likely next words.
- **Few-shot:** giving a few examples in the prompt.
- **LoRA:** fine-tuning by training only small added parts.
- **QLoRA:** the same with a compressed model, to save memory.
- **PEFT:** the family of methods that train only a small part.
- **RLHF:** training a model with human preferences.
- **Hallucination:** a confident answer that is not true.

## 16. Self-check questions and an exercise
1. Why is attention O(n²) in sequence length?
2. RAG or fine-tuning for a changing policy library?
3. What does LoRA train?

**Exercise.** Estimate tokens per request and monthly cost drivers (no prices) for 10,000 requests/day.

**Answers.** 1) Each token attends to every other. 2) RAG. 3) Small low-rank adapter matrices, base frozen. Exercise: input tokens (prompt+context) + output tokens per request × requests; drivers: context size, model tier, caching.

Next: [How models reason and run efficiently](09-How-Models-Reason-and-Run-Efficiently.md) for reasoning models, caching, quantisation, Mixture of Experts and distillation.

## 17. Further reading
- ['Attention Is All You Need'](https://arxiv.org/abs/1706.03762) (arXiv 1706.03762)
- [Hugging Face PEFT documentation](https://huggingface.co/docs/peft) (verify)

## 18. Gaps identified and filled
**Also covered:** cost model, routing, serving options, security links.

---
**Previous:** [Generative AI models and types](07-Generative-AI-Models-and-Types.md) · **Next:** [How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](09-How-Models-Reason-and-Run-Efficiently.md) · [Learning path](../LEARNING-PATH.md)
