# 8. Decoding

Decoding is the process of converting the model’s probability distribution into actual generated text.

The most important idea:

> LLMs generate text one token at a time.

## The Decoding Loop

```mermaid
flowchart TD
    A["Input text"] --> B["LLM"]
    B --> C["Probability distribution over vocabulary"]
    C --> D["Select one token"]
    D --> E["Append token to input"]
    E --> B
    B --> F{"Stop token selected?"}
    F -- No --> B
    F -- Yes --> G["Return generated text"]
```

The model does not usually generate an entire sentence or document in one step.

It generates one token, then repeats.

## Greedy Decoding

**Greedy decoding** selects the highest-probability token at each step.

### Example

Input:

```text
I wrote to the zoo to send me a pet. They sent me a --
```

Probabilities:

| Word | Probability |
|---|---:|
| dog | 0.42 |
| cat | 0.31 |
| lion | 0.18 |
| panther | 0.09 |

Greedy decoding chooses:

```text
dog
```

Now the input becomes:

```text
I wrote to the zoo to send me a pet. They sent me a dog --
```

The model may then assign a high probability to a special token called **EOS**.

**EOS** means End Of Sequence.

Final output:

```text
I wrote to the zoo to send me a pet. They sent me a dog.
```

## Sampling Decoding

In sampling, the model chooses a token randomly, but usually weighted by probability.

This can produce more varied outputs.

### Example

Input:

```text
I wrote to the zoo to send me a pet. They sent me a --
```

Suppose the model samples:

```text
small
```

New input:

```text
I wrote to the zoo to send me a pet. They sent me a small --
```

Now the model updates probabilities.

It may then sample:

```text
red
```

New input:

```text
I wrote to the zoo to send me a pet. They sent me a small red --
```

Now “panda” may become more likely because “red panda” is a known animal.

Final output:

```text
I wrote to the zoo to send me a pet. They sent me a small red panda.
```

## Temperature

**Temperature** controls how sharp or flat the probability distribution becomes.

### Low Temperature

Low temperature makes the distribution more peaked.

The model is more likely to choose the most probable token.

| Word | Original | Low Temperature |
|---|---:|---:|
| dog | 0.35 | 0.65 |
| cat | 0.30 | 0.20 |
| lion | 0.20 | 0.10 |
| panther | 0.15 | 0.05 |

Effect:

- More predictable
- More typical
- Less creative

### High Temperature

High temperature flattens the distribution.

| Word | Original | High Temperature |
|---|---:|---:|
| dog | 0.35 | 0.34 |
| cat | 0.30 | 0.27 |
| lion | 0.20 | 0.20 |
| panther | 0.15 | 0.12 |

Effect:

- More varied
- More creative
- More risk of strange or incorrect output

Important:

- Temperature changes probability magnitudes.
- It does not change the relative ranking if the same distribution shape is used.
- The highest-probability word remains the highest-probability word.

## Choosing a Decoding Strategy

| Task | Suggested Strategy |
|---|---|
| Factoid questions | Greedy or low temperature |
| Summarization | Low to medium temperature |
| Code completion | Usually low temperature |
| Creative writing | Higher temperature |
| Storytelling | Medium to high temperature |
| Classification | Greedy or constrained decoding |

## Common Decoding Methods

| Method | Description |
|---|---|
| Greedy decoding | Always pick the most likely next token |
| Random sampling | Pick a token from the probability distribution |
| Nucleus sampling | Sample only from the smallest set of tokens that covers a target probability mass |
| Beam search | Generate multiple candidate sequences and keep the most likely ones |

## Beam Search

Beam search does not choose only the best next token at each step.

Instead, it keeps multiple possible sequences and continually prunes less likely ones.

```mermaid
flowchart TD
    A["Input"] --> B["Candidate token 1"]
    A --> C["Candidate token 2"]
    A --> D["Candidate token 3"]
    B --> E["Expand candidates"]
    C --> E
    D --> E
    E --> F["Keep highest-scoring beams"]
    F --> E
```

Beam search can produce sequences with higher overall probability than greedy decoding.

## Key Takeaways

- Decoding turns probabilities into text.
- Generation happens one token at a time.
- Greedy decoding is deterministic and chooses the most likely token.
- Sampling introduces randomness.
- Temperature controls how sharp or flat the distribution is.
- Different tasks need different decoding strategies.

---

[← Previous: Training](07-Training) | [Home](README) | [Next: Hallucination →](09-Hallucination)
