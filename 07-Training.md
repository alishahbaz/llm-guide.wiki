# 7. Training

Prompting changes the input.

**Training** changes the model’s parameters.

When model parameters change, the model’s probability distribution over words can change as well.

## High-Level Training Process

```mermaid
flowchart LR
    A["Input"] --> B["Model makes prediction"]
    B --> C["Compare with desired output"]
    C --> D["Update parameters"]
    D --> B
```

In simple terms:

1. The model sees an input.
2. It makes a prediction.
3. The prediction is compared with a target.
4. The model parameters are adjusted.
5. The model is expected to perform better next time.

## Why Training May Be Needed

Prompting can be limited.

Training may be needed when:

- The model needs to adapt to a new domain
- The model must learn a specialized format
- Prompting alone is not stable enough
- The model needs stronger task-specific behavior
- The model must reduce certain failure modes

## Training Methods

| Method | Changes Parameters? | Cost | Typical Use |
|---|---|---:|---|
| Full fine-tuning | Yes, all parameters | High | Task-specific adaptation |
| Parameter-efficient fine-tuning | Yes, small subset or added parameters | Lower | Cost-effective adaptation |
| Soft prompting | Yes, learned prompt vectors | Lower | Task guidance through learned inputs |
| Continual pretraining | Yes, all parameters | High | Domain adaptation without labels |

## 1. Full Fine-Tuning

In full fine-tuning, the model is trained on labeled data for a specific task.

Example:

- Start with a pretrained model.
- Provide labeled examples.
- Update all model parameters.

Advantages:

- Can be very effective
- Model adapts deeply to the task

Disadvantages:

- Expensive
- Can be hard to scale
- May overfit if data is limited

## 2. Parameter-Efficient Fine-Tuning

Parameter-efficient methods train only a small number of parameters or add a small number of new parameters.

### Example: LoRA

**LoRA** stands for **Low-Rank Adaptation**.

In LoRA:

- The base model parameters are kept fixed.
- Small additional parameters are learned.
- These added parameters help adapt the model to a task.

Advantages:

- Cheaper than full fine-tuning
- Easier to deploy
- Less likely to destroy useful pretrained knowledge

## 3. Soft Prompting

Soft prompting adds learned parameters to the prompt.

Instead of using human-readable words, the model learns special numeric vectors that guide behavior.

```mermaid
flowchart LR
    A["Learned prompt vectors"] --> B["Model input"]
    C["Actual task input"] --> B
    B --> D["Model"]
    D --> E["Task output"]
```

Important difference from normal prompting:

- Normal prompts are human-readable text.
- Soft prompts are learned numeric parameters.

## 4. Continual Pretraining

Continual pretraining is similar to fine-tuning, but it usually does not require labeled task data.

Instead, the model continues to perform next-token prediction on new domain data.

Example:

- General model trained on broad web text.
- Continue training on scientific papers.
- The model adapts to scientific language and facts.

Advantages:

- Useful for domain adaptation
- Does not require labeled examples for every task

Disadvantages:

- Expensive
- Requires large amounts of high-quality domain data
- Can be risky if data is noisy or biased

## Cost Overview

Training costs vary widely, but a rough picture is:

| Task | Approximate Cost | Hardware Example |
|---|---:|---|
| Inference | Low | 1 GPU for smaller models, more for large models |
| Soft prompting | Moderate | 1 to a few GPUs |
| Parameter-efficient fine-tuning | Moderate | A handful of GPUs |
| Full fine-tuning | High | Many GPUs, hours to days |
| Pretraining | Very high | Hundreds or thousands of GPUs, many days |

Important: exact costs depend on model size, data size, training duration, hardware, precision, and framework.

## Diagram: Training Approaches

```mermaid
flowchart TD
    A["Adapt an LLM"] --> B["Use prompting only"]
    A --> C["Use training"]

    B --> B1["Zero-shot"]
    B --> B2["Few-shot"]
    B --> B3["Chain-of-thought"]

    C --> C1["Full fine-tuning"]
    C --> C2["LoRA / PEFT"]
    C --> C3["Soft prompting"]
    C --> C4["Continual pretraining"]
```

## Key Takeaways

- Prompting changes input; training changes parameters.
- Training can produce deeper adaptation than prompting.
- Full fine-tuning is powerful but expensive.
- Parameter-efficient methods offer cheaper adaptation.
- Continual pretraining helps models adapt to new domains.

---

[← Previous: Safety and Prompt Injection](06-Safety-and-Prompt-Injection) | [Home](README) | [Next: Decoding →](08-Decoding)
