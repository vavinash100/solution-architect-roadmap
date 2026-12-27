# 05 Natural language processing and text representation

**Step 128 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Preprocess text and convert it to numbers.
- Compare bag-of-words, TF-IDF and embeddings.
- Trace the path from RNNs to attention.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Deep learning](04-Deep-Learning-and-Neural-Networks.md).

## 4. Why
This document covers preprocessing, TF-IDF, Word2Vec/GloVe, n-grams, RNN/LSTM and attention. These are the stepping stones to embeddings and LLMs used in RAG.

## 5. What it is
**Plain language.** Turning human language into something a computer can compare and learn from.
**Technical definition.** *Tokenisation*, *stemming/lemmatisation*, *stop-word removal*; representations: *bag-of-words*, *TF-IDF* (term frequency × inverse document frequency), *word embeddings* (dense vectors, Word2Vec, GloVe), *contextual embeddings* (transformers).

## 6. How it works
1. Clean text: lowercase, remove noise, tokenise.
2. Represent: sparse (BoW, TF-IDF) or dense (embeddings).
3. Model: classifier, sequence model, or transformer.
4. Evaluate: accuracy/F1, or BLEU/ROUGE for generation.

![Animated diagram: 6. How it works](../images/09-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Raw[Raw text] --> Pre[Tokenise + clean] --> Rep[TF-IDF / embeddings] --> Model[Classifier / transformer] --> Out[Label / summary / answer]
```

</details>
Attention lets each token weigh other tokens: scores = softmax(QKᵀ/√d)·V.

## 7. Need and when to use it
Classic NLP (TF-IDF + logistic regression) for simple classification with little data; transformers/APIs for semantics. **Avoid** training language models from scratch.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Language APIs | Azure AI Language | Amazon Comprehend | Natural Language API | spaCy, NLTK |
| Embeddings | Azure OpenAI/Foundry embeddings | Titan embeddings, Bedrock | Vertex AI text embeddings | sentence-transformers |
| Search | Azure AI Search | OpenSearch | Vertex AI Search | Elasticsearch |

Use managed language services for sentiment, entities and translation; use embeddings for semantic search.

## 9. How to use it (hands-on, Azure first)
```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
vec = TfidfVectorizer(stop_words='english')
clf = LogisticRegression(max_iter=1000).fit(vec.fit_transform(train_texts), train_labels)
```
Azure: call Azure AI Language sentiment endpoint with a managed identity (verify SDK name).

## 10. Architecture patterns and a reference scenario
Support-ticket triage:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Tk[Ticket] --> Lang[Language service: language, entities, sentiment] --> Cls[Classifier] --> Queue[Route to team]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallback if API is unavailable. |
| Security | Redact personal data before sending text to services. |
| Cost Optimization | API calls are priced per unit (check pricing); cache. |
| Operational Excellence | Monitor class drift. |
| Performance Efficiency | Batch processing. |

## 12. Security, governance and cost
Text often contains personal data: redact, set retention, choose region.

## 13. Common pitfalls and anti-patterns
- Removing stop words that carry meaning (negation).
- Stemming errors.
- Ignoring multilingual needs.
- Evaluating on training vocabulary only.

## 14. Solution Architect decision lens
**Trade-offs:** classic vs transformer: cost vs accuracy. **Stakeholder questions:** Languages, volume, accuracy needed, data sensitivity? **Checklist:** [ ] language coverage [ ] redaction [ ] metric [ ] fallback.

## 15. Glossary
- **Token:** a piece of text, often part of a word, that a model reads and writes.
- **Stemming:** cutting words to a rough root.
- **Lemmatisation:** turning words into their dictionary form.
- **n-gram:** a group of n neighbouring words.
- **TF-IDF:** a score for words that are frequent here and rare elsewhere.
- **Word2Vec:** an early method that turns words into vectors.
- **Embedding:** a list of numbers that stands for meaning; similar things have similar numbers.
- **Attention:** the way a model decides which words matter for each other.
- **BLEU:** a score that compares a translation with a reference.
- **ROUGE:** a score that compares a summary with a reference.

## 16. Self-check questions and an exercise
1. TF-IDF vs embeddings?
2. Why did attention replace RNNs for long text?
3. Stemming vs lemmatisation?

**Exercise.** Explain why 'bank' needs contextual embeddings.

**Answers.** 1) Sparse counts vs dense semantic vectors. 2) Parallel computation and direct long-range links. 3) Rule-based chopping vs dictionary base form. Exercise: same word, different meanings (river bank vs money bank); static vectors give one meaning.

## 17. Further reading
- Jurafsky & Martin, Speech and Language Processing (verify)
- spaCy docs

## 18. Gaps identified and filled
**Also covered:** managed services, privacy, evaluation.

---
**Previous:** [Deep learning and neural networks](04-Deep-Learning-and-Neural-Networks.md) · **Next:** [Data science workflow and MLOps](06-Data-Science-Workflow-and-MLOps.md) · [Learning path](../LEARNING-PATH.md)
