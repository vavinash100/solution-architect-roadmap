# 07 Generative AI models and types

**Step 130 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Describe GANs, VAEs, diffusion, autoregressive and multimodal models.
- Match model type to use case.
- List risks: ethics, copyright, hallucination.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Deep learning](04-Deep-Learning-and-Neural-Networks.md).

## 4. Why
The 50-page notes cover history, model types, applications, limitations, GAN/diffusion/transformer architectures and ethics. Architects must select between hosted models, open models and bespoke training.

## 5. What it is
**Plain language.** Systems that create new text, images, audio, video or code that resemble their training data.
**Technical definition.** *Autoregressive* (predict next token: GPT, Llama), *diffusion* (denoise noise into an image), *GAN* (generator vs discriminator), *VAE* (latent space), *multimodal* (text+image+audio).

**Analogy.** Two artists. The first writes a story word by word and always asks, "what would come next?" That is an **autoregressive** model, used for text. The second has a photo covered with snow and removes the snow little by little, until a picture appears. That is a **diffusion** model, used for images.

## 6. How it works
| Model | Idea | Typical use | Weakness |
|---|---|---|---|
| GAN | Generator and discriminator compete | Image synthesis | Training instability, mode collapse |
| VAE | Encode to latent space, decode | Variation, anomaly detection | Blurrier output |
| Diffusion | Learn to remove noise step by step | Images, video | Slow sampling |
| Autoregressive transformer | Predict next token | Text, code | Hallucination |

![Animated diagram: 6. How it works](../images/09-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Noise[Noise] --> D1[Denoise step] --> D2[Denoise step] --> Img[Image]
    Prompt[Text prompt] -.guides.-> D1 & D2
```

</details>

### Walk through it: how a sentence is made
You ask: "The capital of France is".

1. The model gives every possible next piece of text a probability: *Paris* 92 percent, *a* 2 percent, *located* 1 percent, and so on.
2. It chooses one. With a low **temperature** it nearly always takes the most likely. With a high one it sometimes surprises you.
3. The chosen piece is added, and everything starts again.

Now ask: "The capital of the country Zubrowka is". This country is invented. The model still gives every next piece a probability and still chooses one. **It does not have a drawer called "I do not know".** That is where hallucinations come from: not from a fault, but from the way it works.

**What follows from this?**

| Because | You should |
|---|---|
| It produces likely text, not checked facts | Give it the facts (RAG) and ask for sources |
| The same question can get different answers | Test with many examples, not with one |
| It writes wrong things in a confident tone | Let a person check whatever is important |
| Each piece costs time and money | Ask for short answers |

## 7. Need and when to use it
Use generative AI for drafting, summarising, search, code assistance, content variation. **Avoid** for decisions needing guaranteed accuracy without review.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hosted LLM/multimodal | Microsoft Foundry models | Amazon Bedrock | Vertex AI (Gemini) | Open models via Hugging Face |
| Image generation | Foundry image models (verify availability) | Bedrock image models | Imagen on Vertex | Stable Diffusion |
| Speech | Azure AI Speech | Polly, Transcribe | Speech-to-Text/TTS | Whisper |

Choose by model catalogue, data residency, enterprise controls and price (check current pricing).

## 9. How to use it (hands-on, Azure first)
1. In Foundry, deploy a chat model; test in the playground.
2. Call through the SDK with Entra ID auth.
3. Add content filters; log prompts without personal data.
4. Compare two models on your own test prompts.
- AWS: Bedrock playground. GCP: Vertex AI Studio.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    User --> App --> GW[AI gateway: auth, quotas, logging] --> M1[Model A] & M2[Model B]
    GW --> Filter[Content safety]
```

</details>

### Worked failure walkthrough: the invented discount
1. **What happened.** The shop's chat assistant told a customer: "Students get 20 percent off." There is no such discount.
2. **Why.** Many shops have a student discount, so the sentence is *likely*.
3. **The customer** had a screenshot and insisted. The shop paid. In similar cases, courts have held companies to what their assistant said.
4. **Contain.** Turn off answers about prices, and send these questions to a person.
5. **Fix.** Prices and discounts come **only** from the shop's own system through a tool. If the system returns nothing, the answer is: "I cannot find such an offer."
6. **Prevent.** A list of 100 questions, including ones about offers that do not exist. The right answer to those is "no", and this is tested before each release.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallback model; retry on throttling. |
| Security | Filters, data protection, access control. |
| Cost Optimization | Token cost, caching, smaller models for simple tasks. |
| Operational Excellence | Prompt versioning and evaluation. |
| Performance Efficiency | Streaming responses; right model size. |

## 12. Security, governance and cost
Copyright and licence of training data/outputs; watermarking and provenance for generated media; privacy; misuse policy.

## 13. Common pitfalls and anti-patterns
- Treating output as fact.
- No human review for high-impact content.
- Ignoring model licence terms.
- Sending sensitive data to unapproved services.

## 14. Solution Architect decision lens
**Trade-offs:** quality vs cost vs control. **Stakeholder questions:** Which content is allowed? Who is accountable for output? **Checklist:** [ ] use-case risk rating [ ] filters [ ] review step [ ] licence check.

## 15. Glossary
- **GAN:** two networks that compete to make realistic images.
- **VAE:** a network that compresses data and creates new examples from it.
- **Diffusion:** making an image by removing noise step by step.
- **Autoregressive:** producing one piece at a time, each based on the ones before.
- **Latent space:** the compressed inner world of a model, where similar things are close.
- **Multimodal:** works with several kinds of data, such as text and images.
- **Hallucination:** a confident answer that is not true.
- **Mode collapse:** a GAN that keeps producing the same few results.
- **Watermark:** a mark that says up to where data has been processed.

## 16. Self-check questions and an exercise
1. How do GANs train?
2. Why can diffusion models be slow?
3. What is mode collapse?

**Exercise.** Choose a model type for generating product images and list two risks.

**Answers.** 1) Generator and discriminator in a minimax game. 2) Many denoising steps. 3) Generator outputs limited variety. Exercise: diffusion; risks: copyright similarity, brand-unsafe images.

## 17. Further reading
- Hugging Face diffusion course (verify)
- Microsoft Responsible AI Standard (verify)

- [Transparency and responsible AI for generative models](https://learn.microsoft.com/azure/foundry/responsible-ai/openai/overview) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** gateway pattern, selection guidance, licences.

---
**Previous:** [Data science workflow and MLOps](06-Data-Science-Workflow-and-MLOps.md) · **Next:** [LLMs: transformers, prompting and fine-tuning](08-LLMs-Transformers-Prompting-and-Fine-Tuning.md) · [Learning path](../LEARNING-PATH.md)
