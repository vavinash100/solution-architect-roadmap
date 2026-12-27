# 04 Deep learning and neural networks

**Step 127 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain neurons, layers, activation, loss, backpropagation and gradient descent.
- Name main architectures (CNN, RNN/LSTM, Transformer).
- Plan GPU training and serving.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[ML algorithms](03-ML-Algorithms-and-Model-Evaluation.md); basic algebra.

## 4. Why
Deep Learning notes: neuron, forward propagation, loss functions, backpropagation, gradient descent, activation functions, regularisation. Almost all modern generative AI builds on these ideas, and architects must size GPU cost and data needs.

## 5. What it is
**Plain language.** Many simple units arranged in layers; training nudges their weights to reduce errors.
**Technical definition.** A neuron computes `a = f(w·x + b)`; layers stack neurons; *loss* measures error; *backpropagation* applies the chain rule to get gradients; *gradient descent* (SGD, Adam) updates weights.

## 6. How it works
1. Forward pass: inputs → hidden layers → output.
2. Compute loss (MSE for regression, cross-entropy for classification).
3. Backward pass: gradients via chain rule.
4. Update weights: `w ← w − η·∇L`.
5. Repeat over epochs and mini-batches; regularise (dropout, weight decay, early stopping).

![Animated diagram: 6. How it works](../images/09-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    X[Input] --> L1[Hidden layer 1] --> L2[Hidden layer 2] --> Y[Output] --> Loss[Loss]
    Loss -->|backpropagation: gradients| L2 --> L1
```

</details>
Activations: ReLU (default hidden), sigmoid (binary output), softmax (multi-class), tanh.

## 7. Need and when to use it
Use DL for unstructured data (images, audio, text) and very large datasets. **Avoid** for small tabular data where gradient boosting wins and is cheaper.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Training compute | Azure ML GPU clusters, AKS GPU nodes | SageMaker training, EC2 P/G instances | Vertex AI training, TPUs | On-premises GPUs |
| Frameworks | PyTorch, TensorFlow, ONNX Runtime | same | same, JAX | PyTorch, Keras |
| Managed vision/speech | Azure AI Vision, Speech | Rekognition, Transcribe | Vision AI, Speech-to-Text | open models |

GPU availability and quotas vary by region and provider: check current capacity before committing; consider managed model APIs instead of training.

## 9. How to use it (hands-on, Azure first)
1. Request GPU quota in the target region (portal → Quotas).
2. Create a GPU compute cluster in Azure ML (min nodes 0 to avoid idle cost).
3. Train a small PyTorch model; log loss curves with MLflow.
4. Export to ONNX and serve on a managed online endpoint.
- AWS/GCP: equivalent training jobs.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Data[(Labelled data in Blob)] --> Job[Training job on GPU cluster scale-to-zero] --> Reg[(Model registry)] --> Ep[Online endpoint autoscale] --> App
    Job --> Track[MLflow metrics]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Checkpoint training; handle node pre-emption. |
| Security | Isolate training data; scan model artefacts. |
| Cost Optimization | GPUs are the major cost: scale to zero, use spot where tolerant (check pricing). |
| Operational Excellence | Track experiments and seeds. |
| Performance Efficiency | Batch inference and quantisation raise throughput. |

## 12. Security, governance and cost
Treat model files as code (supply chain); restrict who can download models; control training data provenance.

## 13. Common pitfalls and anti-patterns
- Training from scratch when fine-tuning or an API suffices.
- No validation set → overfitting unnoticed.
- Idle GPU clusters.
- Ignoring vanishing/exploding gradients (use ReLU, normalisation).

## 14. Solution Architect decision lens
**Trade-offs:** build vs buy vs fine-tune. **Stakeholder questions:** How much labelled data exists? What latency and cost per prediction are acceptable? **Checklist:** [ ] data volume [ ] GPU plan [ ] baseline [ ] serving plan [ ] cost cap.

## 15. Glossary
- **Neuron:** a small unit that adds weighted inputs and passes on a result.
- **Weight:** a number that the model learns.
- **Bias:** a learned starting value, or an unfair tendency, depending on context.
- **Activation:** the function that decides what a neuron passes on.
- **Loss:** a number for how wrong the model is.
- **Backpropagation:** working out how much each weight added to the error.
- **Gradient descent:** changing the weights in small steps to reduce the error.
- **Epoch:** one pass through all training data.
- **Batch:** a small group of examples handled together.
- **Dropout:** switching off random neurons in training, to avoid overfitting.
- **CNN:** a network that is good with images.
- **RNN:** an older network for sequences.
- **LSTM:** a recurrent network with a better memory.
- **ONNX:** an open format for moving models between tools.

## 16. Self-check questions and an exercise
1. What does backpropagation compute?
2. Why ReLU over sigmoid in hidden layers?
3. How does dropout help?

**Exercise.** Compute a single neuron output for x=[1,2], w=[0.5,−0.25], b=0.1 with ReLU.

**Answers.** 1) Gradients of the loss with respect to weights. 2) Avoids vanishing gradients and is cheap. 3) Randomly disables units to reduce co-adaptation. Exercise: z=0.5−0.5+0.1=0.1; ReLU(0.1)=0.1.

## 17. Further reading
- Stanford CS231n and fast.ai course (verify)
- pytorch.org tutorials

## 18. Gaps identified and filled
**Also covered:** GPU, cost, serving and governance considerations.

---
**Previous:** [ML algorithms and model evaluation](03-ML-Algorithms-and-Model-Evaluation.md) · **Next:** [Natural language processing and text representation](05-NLP-and-Text-Representation.md) · [Learning path](../LEARNING-PATH.md)
