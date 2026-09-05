# 3. Architectures

Large language models are often built using the **Transformer** architecture, introduced in the 2017 paper *Attention Is All You Need*.

This page focuses on three common architecture families:

1. Encoders
2. Decoders
3. Encoder-decoders

## High-Level View

```mermaid
flowchart TD
    A["Transformer-based language models"] --> B["Encoders"]
    A --> C["Decoders"]
    A --> D["Encoder-Decoder"]

    B --> B1["Text to embeddings"]
    C --> C1["Next-token text generation"]
    D --> D1["Sequence-to-sequence tasks"]
```

## Encoders

### What They Do

Encoder models convert text into numerical representations called **embeddings**.

An embedding is a vector that tries to capture the meaning of the text.

```mermaid
flowchart LR
    A["Input text"] --> B["Encoder model"]
    B --> C["Token embeddings"]
    B --> D["Sentence embedding"]
    D --> E["Semantic search"]
    D --> F["Classification"]
    D --> G["Regression"]
```

### Common Uses

Encoders are often used for:

- Semantic search
- Document retrieval
- Text classification
- Embedding similarity
- Vector database search

### Example Use Case: Semantic Search

Suppose you have a corpus of documents.

1. Encode each document into a vector.
2. Store the vectors in an index or vector database.
3. When a user asks a question, encode the question.
4. Find the most similar document vectors.
5. Return the most relevant documents.

```mermaid
flowchart TD
    A["Documents"] --> B["Encoder"]
    B --> C["Document embeddings"]
    C --> D["Vector index"]

    E["User query"] --> F["Encoder"]
    F --> G["Query embedding"]
    G --> H["Similarity search"]
    D --> H
    H --> I["Most relevant documents"]
```

## Decoders

### What They Do

Decoder models generate text one token at a time.

They take a sequence of tokens as input and predict the probability of the next token.

```mermaid
flowchart TD
    A["Input tokens"] --> B["Decoder"]
    B --> C["Next token"]
    C --> D["Append token to input"]
    D --> B
    B --> E["Stop when EOS token is chosen"]
```

### Important Property

A decoder produces **one token at a time**.

To generate a sentence, the model is invoked repeatedly:

1. Predict the next token.
2. Append that token to the input.
3. Predict the next token again.
4. Continue until a stop token is reached.

### Common Uses

Decoders are often used for:

- Text generation
- Question answering
- Dialogue
- Instruction following
- Summarization
- Creative writing

### Examples of Decoder-Only Models

Well-known examples include:

- GPT-4
- Llama
- Cohere Command

## Encoder-Decoder Models

Encoder-decoder models combine an encoder and a decoder.

They are often used for **sequence-to-sequence** tasks, where the input sequence and output sequence can be different.

Example: translation.

```mermaid
flowchart LR
    A["Source text"] --> B["Encoder"]
    B --> C["Embeddings"]
    C --> D["Decoder"]
    D --> E["Target text token"]
    E --> D
```

### Example: Translation

Input:

```text
I wrote to the zoo to send me a pet.
```

The encoder processes the whole input and creates embeddings.

The decoder then generates the output one token at a time.

## Model Size

Model size usually refers to the number of trainable parameters.

A rough taxonomy:

| Architecture | Typical Role | Size Tendency |
|---|---|---|
| Encoder | Embeddings and representation learning | Often smaller |
| Decoder | Text generation | Often larger |
| Encoder-decoder | Translation and sequence-to-sequence tasks | Can vary |

Important notes:

- Decoder models are often large because large models tend to be better text generators.
- Encoders do not always need to be extremely large for embedding tasks.
- Recent research suggests that smaller models can sometimes become more capable with clever techniques.

## Architecture and Task Fit

Different architectures are better suited to different tasks.

| Task | Encoder | Decoder | Encoder-Decoder |
|---|---|---|---|
| Semantic search | Strong fit | Less common | Less common |
| Classification | Strong fit | Possible | Less common |
| Text generation | Weak fit | Strong fit | Possible |
| Translation | Not ideal | Possible | Strong fit |
| Question answering | Possible | Strong fit | Possible |
| Dialogue | Weak fit | Strong fit | Possible |
| Summarization | Not ideal | Strong fit | Strong fit |

Important: A model style is not absolutely required for a task. The table shows what is common in practice.

## Key Takeaways

- Encoders are useful for converting text into embeddings.
- Decoders are useful for generating text one token at a time.
- Encoder-decoder models are useful for sequence-to-sequence tasks.
- The architecture choice affects what the model is best suited to do.

---

[← Previous: What Are LLMs?](02-What-Are-LLMs) | [Home](README) | [Next: Prompting →](04-Prompting)
