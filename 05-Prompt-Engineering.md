# 5. Prompt Engineering

Prompt engineering is the practice of crafting model inputs to encourage useful, predictable, or desired behavior.

This page covers common strategies.

## Strategy Overview

```mermaid
flowchart TD
    A["Prompt Engineering Strategies"] --> B["In-context learning"]
    A --> C["k-shot prompting"]
    A --> D["Chain-of-thought"]
    A --> E["Least-to-most"]
    A --> F["First-principles reasoning"]
```

## 1. In-Context Learning

**In-context learning** means providing examples of the desired task directly in the prompt.

Important: the model parameters do not change.

The model is not literally being retrained. Instead, it uses the examples in the input as guidance.

### Example

Goal: translate English to French.

```text
English: house
French: maison

English: table
French: table

English: cat
French:
```

The model sees the pattern and generates the likely continuation.

## 2. k-Shot Prompting

**k-shot prompting** means including `k` examples in the prompt.

| Type | Number of Examples |
|---|---:|
| Zero-shot | 0 |
| One-shot | 1 |
| Two-shot | 2 |
| Few-shot | Usually several |
| k-shot | Any number k |

### Example: Two-Shot Addition

```text
1 + 2 = 3
5 + 7 = 12
1 + 8 =
```

The model will not perform true arithmetic in the way a calculator does. It will predict the next likely token based on learned patterns.

## 3. Chain-of-Thought Prompting

**Chain-of-thought prompting** asks the model to show intermediate reasoning steps before giving the final answer.

This can help with multi-step tasks.

### Example Prompt Pattern

```text
Solve the problem step by step.
```

### Diagram

```mermaid
flowchart TD
    A["Complex question"] --> B["State known facts"]
    B --> C["Set up equations or relationships"]
    C --> D["Solve step by step"]
    D --> E["Give final answer"]
```

### Why It May Work

Two possible explanations:

1. The model may have seen similar step-by-step solutions during pretraining.
2. Breaking the problem into smaller pieces may make each subproblem easier for the model.

## 4. Least-to-Most Prompting

**Least-to-most prompting** asks the model to solve simpler subproblems first, then use those solutions to solve harder subproblems.

### Example Task

Given a list of words, concatenate the last letter of each word.

Words:

```text
think, machine, learning
```

Step-by-step approach:

1. Solve for the first word:
   - `think` → last letter `k`
2. Solve for the first two words:
   - `think` → `k`
   - `machine` → `e`
   - Combined: `ke`
3. Solve for all three words:
   - Previous result: `ke`
   - `learning` → `g`
   - Final: `keg`

### Diagram

```mermaid
flowchart LR
    A["Word 1"] --> B["Solve subproblem 1"]
    B --> C["Solve subproblem 2 using result"]
    C --> D["Solve subproblem n using result"]
    D --> E["Final answer"]
```

## 5. First-Principles Reasoning

For science, math, or engineering problems, asking the model to state the relevant principles or equations first can improve performance.

Example prompt pattern:

```text
List the relevant concepts or equations needed to solve this problem, then solve it.
```

### Diagram

```mermaid
flowchart TD
    A["Hard question"] --> B["Identify relevant concepts"]
    B --> C["Write relevant equations"]
    C --> D["Apply equations"]
    D --> E["Produce answer"]
```

## Prompt Design Space

Prompts can vary widely.

| Prompt Type | Example |
|---|---|
| Short instruction | “Summarize this paragraph.” |
| Few-shot examples | Several input-output examples |
| Structured instruction | “Follow these rules and output only JSON.” |
| Long detailed prompt | Many constraints, roles, and fallback instructions |
| Tool-use prompt | “Call the API if a calculation is needed.” |

## Cautions

Prompt engineering is powerful, but it has limits.

- Small changes can have large effects.
- A prompt may behave differently across models.
- The model may still produce incorrect or unsafe outputs.
- Prompting alone cannot fix every limitation.
- Training or system design may be needed for stronger guarantees.

## Key Takeaways

- In-context learning uses examples inside the prompt.
- k-shot prompting includes `k` examples.
- Chain-of-thought asks for step-by-step reasoning.
- Least-to-most solves subproblems in increasing difficulty.
- First-principles prompting asks for relevant concepts before solving.
- Prompt engineering is a practical but imperfect tool.

---

[← Previous: Prompting](04-Prompting) | [Home](README) | [Next: Safety and Prompt Injection →](06-Safety-and-Prompt-Injection)
