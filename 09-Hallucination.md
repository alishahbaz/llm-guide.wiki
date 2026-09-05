# 9. Hallucination

## What Is Hallucination?

For this module, **hallucination** means generated text that is not grounded in:

- The data the model was trained on
- The input provided to the model
- Reliable external evidence

In other words, the model may produce fluent text that is unsupported or false.

## Types of Hallucination

| Type | Description |
|---|---|
| Factual error | The model states something that is not true |
| Unsupported claim | The model says something with no evidence in the input |
| Invented details | The model adds details that were not present in the source |
| Subtle error | The model changes one adjective, number, date, or name incorrectly |

## Example

Incorrect statement:

```text
In the United States, people gradually adopted the practice of driving on the left side of the road.
```

This is factually incorrect in the United States.

A hallucination can be obvious, but it can also be subtle.

Subtle example:

```text
Barack Obama was the first president of the United States.
```

This is fluent but wrong.

## Why Hallucinations Are Dangerous

Hallucinations are dangerous because the output can sound confident and natural.

A model may generate:

- Fluent grammar
- Plausible tone
- Correct-looking structure
- One small factual mistake

This is especially risky when the user does not know the domain well enough to verify the answer.

## Important Perspective

Some people describe LLMs as resembling chameleons:

> The model tries to produce text that blends in with human-generated text, whether or not it is true. It only needs to sound true.

Another strong perspective is:

> All LLM-generated text is potentially hallucinated unless it is grounded and verified.

## There Is No 100% Fix

There is currently no known method that eliminates hallucination with complete certainty.

However, there are useful mitigations.

## Mitigation Strategies

| Strategy | How It Helps |
|---|---|
| Retrieval-augmented generation | Provides external context the model can rely on |
| Groundedness checking | Tests whether a document supports a generated sentence |
| Natural language inference | Predicts whether a premise entails a hypothesis |
| Citations | Requires the model to cite supporting sources |
| Constrained generation | Restricts output to allowed entities, numbers, or formats |
| Human review | Catches errors in high-stakes settings |
| Evaluation harnesses | Measures hallucination rates systematically |

## Retrieval-Augmented Generation as a Mitigation

RAG can reduce hallucination by giving the model relevant documents to use as evidence.

```mermaid
flowchart TD
    A["User question"] --> B["Retrieve relevant documents"]
    B --> C["Provide documents to LLM"]
    A --> D["LLM"]
    C --> D
    D --> E["Grounded answer"]
```

This does not eliminate hallucination, but it can reduce it.

## Groundedness Checking

A groundedness checker asks:

> Does the provided supporting document support the generated sentence?

This can be modeled as a natural language inference task.

Given:

- Premise: supporting text
- Hypothesis: generated sentence

The model predicts whether the premise entails the hypothesis.

| Prediction | Meaning |
|---|---|
| Entailment | The document supports the sentence |
| Contradiction | The document conflicts with the sentence |
| Neutral | The document neither supports nor contradicts it |

## Key Takeaways

- Hallucination means unsupported or incorrect generated text.
- Hallucinations can be obvious or subtle.
- Fluent text is not the same as accurate text.
- No method fully eliminates hallucination.
- RAG, citations, groundedness checks, and human review are important safeguards.

---

[← Previous: Decoding](08-Decoding) | [Home](README) | [Next: Applications →](10-Applications)
