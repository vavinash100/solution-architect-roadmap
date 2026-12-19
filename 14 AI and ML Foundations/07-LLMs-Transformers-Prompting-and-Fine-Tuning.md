# 07 LLMs: transformers, prompting and fine-tuning

> Information reflects December 2026. Source: your study-note PDFs; items from them are tagged **[From source]**, my additions **[Added]**. Azure first.

## 1. Title and learning goals
- Explain tokens, embeddings, attention and the context window.
- Choose between prompting, RAG and fine-tuning (LoRA/QLoRA).
- Control output and cost.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[04 NLP](04-NLP-and-Text-Representation.md), [06 Generative AI](06-Generative-AI-Models-and-Types.md).

## 4. Why
[From source] LLM notes cover tokenisation (BPE), pre-training, transformer layers, embeddings, fine-tuning, RAG, evaluation, tools/agents and a RAG-vs-fine-tuning-vs-prompting comparison. **[Added]** Cost, latency and safety trade-offs.

## 5. What it is
**Plain language.** A model trained on huge text to predict the next word, which turns out to do many language tasks.
**Technical definition.** Decoder-only *transformer*: tokens → embeddings → stacked layers of self-attention and feed-forward → probability over next token. Pre-training (self-supervised), then instruction tuning and preference tuning (RLHF/DPO).

## 6. How it works
1. Text → tokens (BPE).
2. Tokens → embeddings + positional information.
3. Self-attention mixes context; repeated over layers.
4. Output distribution; decoding (temperature, top-p, max tokens) selects the next token.
5. Loop until stop.

![Animated diagram: 6. How it works](../images/14-07-1.svg)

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

## 7. Need and when to use it
Start with prompting, add RAG for knowledge, fine-tune last. **Avoid** fine-tuning to inject changing facts.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hosted models | Foundry (Azure OpenAI, others) | Bedrock | Vertex AI | Self-hosted Llama, Mistral |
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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/14-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Q[Question] --> Router{Simple?}
    Router -->|yes| Small[Small cheap model]
    Router -->|no| Large[Large model + RAG context]
    Small & Large --> Check[Output validation] --> A[Answer]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retry/backoff on rate limits; fallback model. |
| Security | Prompt injection and data leakage controls ([AI Security 06](../15%20AI%20Security/06-OWASP-LLM-Top-10-and-Prompt-Injection.md)). |
| Cost Optimization | Tokens are the cost unit: shorten prompts, cache, route (check pricing). |
| Operational Excellence | Evaluation sets in CI ([AI Solution Architecture 03](../19%20AI%20Solution%20Architecture/03-LLMOps-Evaluation-and-Responsible-AI.md)). |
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
- Token; BPE; context window; attention; temperature; top-p; few-shot; LoRA; QLoRA; PEFT; RLHF; hallucination.

## 16. Self-check questions and an exercise
1. Why is attention O(n²) in sequence length?
2. RAG or fine-tuning for a changing policy library?
3. What does LoRA train?

**Exercise.** Estimate tokens per request and monthly cost drivers (no prices) for 10,000 requests/day.

**Answers.** 1) Each token attends to every other. 2) RAG. 3) Small low-rank adapter matrices, base frozen. Exercise: input tokens (prompt+context) + output tokens per request × requests; drivers: context size, model tier, caching.

## 17. Further reading
- 'Attention Is All You Need' (arXiv 1706.03762)
- Hugging Face PEFT documentation (verify)

## 18. Gaps identified and filled
**[From source]** LLM fundamentals. **[Added]** cost model, routing, serving options, security links.
