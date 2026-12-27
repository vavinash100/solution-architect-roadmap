# 04 Deep learning and neural networks

**Step 139 of 218** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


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

**Analogy.** Tuning an old radio. You turn the button a little, listen whether the noise gets less, and turn a little more. A neural network has millions of buttons (**weights**). *Loss* is the noise, and *gradient descent* is the turning.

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

### Walk through it: a network with one weight
The computer should learn that the right answer is always 3 times the input. It begins with a wrong guess: 0.
```python
examples = [(1, 3), (2, 6), (3, 9)]
weight, step = 0.0, 0.05

for epoch in range(1, 6):
    slope = sum(2 * (weight * x - y) * x for x, y in examples) / len(examples)
    weight -= step * slope
    loss = sum((weight * x - y) ** 2 for x, y in examples) / len(examples)
    print(f"round {epoch}: weight {weight:.2f}, error {loss:.2f}")
```
```text
round 1: weight 1.40, error 11.95
round 2: weight 2.15, error 3.40
round 3: weight 2.54, error 0.97
round 4: weight 2.76, error 0.27
round 5: weight 2.87, error 0.08
```
Nobody told it the number 3. It found the direction in which the error gets smaller, and took small steps. Large models do the same with billions of weights. That is why they need so much computing power, and why nobody can point to "the weight that knows cats".

**The step size matters.** Too small: it takes for ever. Too large: it jumps over the goal, and the error grows. Try `step = 0.3` and see what happens.

**What does an architect decide?** Rarely the layers. Mostly this:

| Question | Usual answer |
|---|---|
| Do we train a network from zero? | Almost never |
| Do we adapt an existing one? | Sometimes, with a few thousand good examples |
| Do we use a ready-made service? | Usually the best start |
| Do we need a GPU for using it? | For large models, yes; small ones often run without |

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

### Worked failure walkthrough: the GPU that ran all weekend
1. **What happened.** On Friday afternoon a training job crashed after ten minutes. The expensive machine with four GPUs kept running until Monday.
2. **Signal.** The cost alert, on Monday morning.
3. **Contain.** Stop the machine. Check for other machines that do nothing.
4. **Fix.** Use a training cluster with a **minimum of zero machines**. It starts for a job and disappears after it.
5. **Prevent.** A maximum run time for every job, checkpoints every 30 minutes so that a crash does not cost everything, and a short test on a small part of the data before the long run.

**A second failure: the network learned the wrong thing.** A model for "wolf or dog" was very good, until someone saw that all wolf photos had snow in the background. It had learned snow. **Fix:** look at the mistakes, and at *why* it decides, not only at the score.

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
- [pytorch.org](https://pytorch.org) tutorials
- [Neural networks, a visual introduction](https://www.3blue1brown.com/topics/neural-networks) (3Blue1Brown, verify).

## 18. Gaps identified and filled
**Also covered:** GPU, cost, serving and governance considerations.

---
**Previous:** [ML algorithms and model evaluation](03-ML-Algorithms-and-Model-Evaluation.md) · **Next:** [Natural language processing and text representation](05-NLP-and-Text-Representation.md) · [Learning path](../LEARNING-PATH.md)
