# 11. Glossary

## A

### Architecture

The structural design of a model, such as encoder, decoder, or encoder-decoder.

### Attention

A mechanism in Transformers that allows the model to focus on relevant parts of the input when processing each token.

## B

### Beam Search

A decoding method that keeps multiple candidate sequences and prunes less likely ones.

## C

### Chain-of-Thought Prompting

A prompting strategy that asks the model to show intermediate reasoning steps before giving the final answer.

## D

### Decoder

A model architecture that generates text one token at a time.

### Decoding

The process of converting a model’s probability distribution into generated text.

### Distribution

The set of probabilities assigned to possible next tokens.

## E

### Encoder

A model architecture that converts text into embeddings.

### Encoder-Decoder

A model architecture that combines an encoder and a decoder, often used for translation or other sequence-to-sequence tasks.

### Embedding

A numerical vector representation of text that tries to capture meaning.

### EOS

End Of Sequence. A special token indicating that generation should stop.

## F

### Few-Shot Prompting

Providing several examples in the prompt to guide model behavior.

### Fine-Tuning

Training a pretrained model further on a specific task or domain.

## G

### Greedy Decoding

A decoding strategy that always selects the highest-probability next token.

## H

### Hallucination

Generated text that is unsupported by the model’s input, training data, or external evidence.

## I

### In-Context Learning

Using examples provided in the prompt to guide model behavior without changing model parameters.

## k

### k-Shot Prompting

Providing `k` examples in the prompt.

## L

### Language Model

A model that assigns probabilities to sequences of words.

### Language Agent

An LLM-based system that takes actions in an environment to achieve a goal.

### Large Language Model

A general term for a large, often text-generating language model. The term “large” is relative.

### LoRA

Low-Rank Adaptation, a parameter-efficient fine-tuning method.

## M

### Multimodal Model

A model trained on multiple data types, such as text, images, and audio.

## N

### Natural Language Inference

A task where a model predicts whether a premise entails, contradicts, or is neutral toward a hypothesis.

### Nucleus Sampling

A decoding method that samples from the smallest set of tokens that covers a target probability mass.

## P

### Parameter

A learned value inside a neural network model.

### Prompt

The input text sent to a language model.

### Prompt Engineering

The practice of designing inputs to produce desired model behavior.

### Prompt Injection

A security attack where malicious input causes a model to follow unintended instructions.

### Pretraining

The initial large-scale training process where a model learns to predict the next token from a large corpus of text.

## R

### RAG

Retrieval-Augmented Generation. A system that retrieves relevant documents and provides them to an LLM to improve answers.

## S

### Sampling

Choosing a next token randomly, often weighted by probability.

### Sequence-to-Sequence

A task where the model transforms one sequence into another, such as translation.

### Soft Prompting

Adding learned numeric vectors to the prompt to guide model behavior.

## T

### Temperature

A decoding parameter that controls how sharp or flat the probability distribution is.

### Token

A unit of text, which may be a word, part of a word, punctuation, or a special symbol.

### Transformer

A neural network architecture based on attention mechanisms, commonly used in modern language models.

## V

### Vocabulary

The set of tokens a model knows and can generate.

## Z

### Zero-Shot Prompting

Asking the model to perform a task without providing examples.

---

[← Previous: Applications](10-Applications) | [Home](README) | [Next: Study Questions →](12-Study-Questions)
