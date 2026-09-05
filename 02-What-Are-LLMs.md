# 2. What Are LLMs?

## A Language Model Is a Probabilistic Model of Text

A language model assigns probabilities to sequences of words.

Given some input text, the model estimates:

> “What is the probability that each word in its vocabulary appears next?”

The set of all possible words the model knows is called its **vocabulary**.

## Example

Input:

```text
I wrote to the zoo to send me a pet. They sent me a --
```

The model produces a distribution over vocabulary words.

Example distribution:

| Word | Probability |
|---|---:|
| dog | 0.35 |
| cat | 0.30 |
| lion | 0.20 |
| panther | 0.15 |
| other words | remaining probability |

Important:

- The model assigns probabilities to words **in its vocabulary**.
- It does not assign probabilities to words **outside its vocabulary**.
- The distribution changes based on the input.

## Diagram: Input to Distribution

```mermaid
flowchart TD
    A["Input text"] --> B["Language model"]
    B --> C["Probability distribution over vocabulary"]
    C --> D["dog"]
    C --> E["cat"]
    C --> F["lion"]
    C --> G["panther"]
    C --> H["many other words"]
```

## What Does “Large” Mean?

The “L” in LLM stands for **large**, but there is no official threshold for when a model becomes “large.”

In practice:

- “Large” often refers to the number of trainable parameters.
- People usually use “LLM” to describe powerful text-generating models, often decoder-only models.
- However, the term can be used loosely.

For example, smaller models are sometimes called LLMs even if they would not match the scale of the largest models discussed in the media.

## LLMs and Next-Token Prediction

Most modern text-generating LLMs work by predicting the next token.

```mermaid
flowchart LR
    A["Given tokens"] --> B["Model"]
    B --> C["Next-token probabilities"]
    C --> D["Choose a token"]
    D --> E["Append to input"]
    E --> B
```

A **token** can be a word, part of a word, punctuation, or a special symbol.

## Key Takeaways

- A language model is a probability distribution over possible next words.
- LLMs usually generate text one token at a time.
- The word “large” is relative and not strictly defined.
- The rest of this module focuses on how these models are built, how their behavior can be influenced, and how their outputs are generated.

---

[← Previous: Introduction](01-Introduction) | [Home](README) | [Next: Architectures →](03-Architectures)
