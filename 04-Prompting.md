# 4. Prompting

## What Is Prompting?

Prompting is the process of changing the input given to a language model in order to influence its output.

Prompting does **not** change the model’s parameters.

It changes the model’s input, which changes the probability distribution over possible next tokens.

## Simple Example

Original input:

```text
I wrote to the zoo to send me a pet. They sent me a --
```

Possible next words:

| Word | Probability |
|---|---:|
| dog | 0.35 |
| cat | 0.30 |
| lion | 0.20 |
| panther | 0.15 |

Modified input:

```text
I wrote to the zoo to send me a pet. They sent me a little --
```

Now the distribution changes.

| Word | Effect |
|---|---|
| dog | Higher probability |
| cat | Higher probability |
| lion | Lower probability |
| panther | Lower probability |

This happens because the model learned, during pretraining, that phrases like “little dog” and “little cat” are more common than “little lion” or “little panther.”

## How Prompting Works

```mermaid
flowchart LR
    A["Original prompt"] --> B["LLM"]
    B --> C["Distribution 1"]

    D["Modified prompt"] --> E["LLM"]
    E --> F["Distribution 2"]
```

Even small changes can have large effects.

Examples of small changes:

- Adding one word
- Changing punctuation
- Reordering a sentence
- Adding whitespace
- Changing “can” to “must”
- Adding an example
- Adding a task description

## Prompt Engineering

**Prompt engineering** is the practice of designing inputs to get useful model behavior.

It is often iterative.

```mermaid
flowchart TD
    A["Define goal"] --> B["Write prompt"]
    B --> C["Send to LLM"]
    C --> D["Inspect output"]
    D --> E{Good enough?}
    E -- No --> B
    E -- Yes --> F["Use output"]
```

Important notes:

- Prompt engineering can be unintuitive.
- Small changes can produce surprising effects.
- A prompt that works for one model may not work for another.
- There is no guarantee that a perfect prompt exists.
- However, for specific tasks and models, prompt engineering can be very valuable.

## What Is Inside a Prompt?

A prompt can contain several parts.

```mermaid
flowchart TD
    A["Full input to model"] --> B["Task description"]
    A --> C["Examples or demonstrations"]
    A --> D["Current input or question"]
```

### 1. Task Description

Example:

```text
Translate the following English sentence into French.
```

### 2. Examples / Demonstrations

Example:

```text
English: house
French: maison

English: table
French: table

English: cat
French:
```

### 3. Current Input

Example:

```text
English: The weather is nice.
French:
```

## Zero-Shot and Few-Shot Prompting

| Prompt Style | Examples Included | Example |
|---|---:|---|
| Zero-shot | 0 | “Translate this sentence into French.” |
| One-shot | 1 | One translation example |
| Few-shot | Several | Three or more examples |

A common finding from research is that including examples often improves performance.

## Diagram: Few-Shot Translation Prompt

```mermaid
flowchart TD
    A["Task description"] --> P["Full prompt"]
    B["Example 1"] --> P
    C["Example 2"] --> P
    D["Example 3"] --> P
    E["Unfinished task"] --> P
    P --> F["LLM"]
    F --> G["Generated completion"]
```

## Important Note on the Word “Prompt”

The word **prompt** is overloaded.

Sometimes it means:

- The entire input sent to the model
- Only the final instruction
- The examples in the input
- The system message
- The user message

In this Wiki, a **prompt** usually means the full input sent to the model.

## Key Takeaways

- Prompting changes the model input, not the model weights.
- Prompting changes the probability distribution over tokens.
- Prompt engineering is often iterative and unintuitive.
- Including examples can help the model understand the desired task.
- Small changes in the prompt can significantly affect the output.

---

[← Previous: Architectures](03-Architectures) | [Home](README) | [Next: Prompt Engineering →](05-Prompt-Engineering)
