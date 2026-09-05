# 1. Introduction

## Goal

This module gives an introductory but technical understanding of large language models.

The goal is to make LLMs accessible to people with no special background, while still going deeper than mainstream explanations.

## What This Module Covers

This module covers:

1. What language models are
2. How LLMs are structured
3. How we can influence what an LLM generates
4. How text generation works
5. Important risks and limitations
6. Modern applications and research directions

## Main Technical Topics

| Topic | Core Idea |
|---|---|
| Language models | Models that assign probabilities to sequences of words |
| Architecture | How models are built, especially encoder, decoder, and encoder-decoder designs |
| Prompting | Changing the input to guide model behavior |
| Training | Changing model parameters to improve behavior on a task |
| Decoding | Converting the model’s probability distribution into generated text |
| Risks | Prompt injection, hallucination, unsafe or unsupported output |
| Applications | RAG, code generation, agents, tool use, reasoning |

## Three Guiding Questions

The module is organized around three questions:

```mermaid
flowchart LR
    A["LLM Basics"] --> B["How are models built?"]
    A --> C["How do we influence the output distribution?"]
    A --> D["How do we turn probabilities into text?"]
```

1. **How are these models built?**
   - What do transformers look like?
   - What can encoders and decoders do?

2. **How do we affect the model’s distribution over words?**
   - By prompting
   - By training

3. **How do we generate text?**
   - By decoding the model’s probability distribution into tokens

## How to Study This Wiki

- Read each page in order.
- Focus on the diagrams and tables.
- Use the study questions at the end to check your understanding.
- If a term is unclear, check the [Glossary](11-Glossary).

## Key Takeaway

Large language models are probabilistic text models. They do not simply “store answers.” They learn patterns from text and use those patterns to predict what might come next.

---

[Home](README) | [Next: What Are LLMs? →](02-What-Are-LLMs)
