# Large Language Models (LLMs)

A clear, beginner-friendly, technically grounded Wiki for **Module 1: A Tour of Large Language Models**.

This Wiki explains:

- What large language models are and how they work
- Encoder, decoder, and encoder-decoder architectures
- Prompting and prompt engineering
- Training, fine-tuning, and parameter-efficient adaptation
- Decoding and text generation
- Risks such as prompt injection and hallucination
- Applications such as RAG, code models, and language agents

No prior machine learning background is required.

## Core Example

A language model takes a sequence of words and predicts a probability distribution over possible next words.

Example input:

```text
I wrote to the zoo to send me a pet. They sent me a --
```

The model assigns probabilities to words in its vocabulary, such as:

| Candidate word | Example probability |
|---|---:|
| dog | 0.35 |
| cat | 0.30 |
| lion | 0.20 |
| panther | 0.15 |

The model is not “picking” a word from a small list. It is computing probabilities over its entire vocabulary, then using a decoding strategy to generate text one token at a time.

## Course Map

```mermaid
flowchart TD
    A["Start: What is an LLM?"] --> B["Language models compute probabilities over words"]

    B --> C["Architecture"]
    C --> C1["Encoders"]
    C --> C2["Decoders"]
    C --> C3["Encoder-Decoder"]

    B --> D["Affecting the distribution"]
    D --> D1["Prompting"]
    D --> D2["Training"]

    B --> E["Decoding"]
    E --> E1["Greedy decoding"]
    E --> E2["Sampling"]
    E --> E3["Beam search"]

    D1 --> F["Risks"]
    F --> F1["Prompt injection"]
    F --> F2["Leaked prompts"]
    F --> F3["Private data exposure"]

    E --> G["Hallucination"]
    G --> H["Mitigations"]
    H --> H1["RAG"]
    H --> H2["Groundedness checks"]
    H --> H3["Citations"]

    D2 --> I["Applications"]
    I --> I1["RAG systems"]
    I --> I2["Code models"]
    I --> I3["Language agents"]
```

## Main Questions

This module is organized around three core technical questions:

1. **How are LLMs built?**
   - Transformer-based architectures
   - Encoders, decoders, encoder-decoders

2. **How do we affect the model’s probability distribution?**
   - Prompting: changing the input
   - Training: changing the model parameters

3. **How do we generate text from the distribution?**
   - Greedy decoding
   - Sampling
   - Temperature
   - Beam search
   - Nucleus sampling

## Pages


| Page | Description |
|---|---|
| [1. Introduction](https://github.com/alishahbaz/LLM-GUIDE/wiki/01-Introduction) | Module goals, structure, and key questions |
| [2. What Are LLMs?](https://github.com/alishahbaz/LLM-GUIDE/wiki/02-What-Are-LLMs) | Language models, vocabulary, probability distributions |
| [3. Architectures](https://github.com/alishahbaz/LLM-GUIDE/wiki/03-Architectures) | Encoders, decoders, encoder-decoders |
| [4. Prompting](https://github.com/alishahbaz/LLM-GUIDE/wiki/04-Prompting) | How prompts affect model behavior |
| [5. Prompt Engineering](https://github.com/alishahbaz/LLM-GUIDE/wiki/05-Prompt-Engineering) | Zero-shot, few-shot, chain-of-thought, and related strategies |
| [6. Safety and Prompt Injection](https://github.com/alishahbaz/LLM-GUIDE/wiki/06-Safety-and-Prompt-Injection) | Risks of malicious or unintended prompts |
| [7. Training](https://github.com/alishahbaz/LLM-GUIDE/wiki/07-Training) | Fine-tuning, LoRA, soft prompts, continual pretraining |
| [8. Decoding](https://github.com/alishahbaz/LLM-GUIDE/wiki/08-Decoding) | Greedy decoding, sampling, temperature, beam search |
| [9. Hallucination](https://github.com/alishahbaz/LLM-GUIDE/wiki/09-Hallucination) | Unsupported or incorrect generated text |
| [10. Applications](https://github.com/alishahbaz/LLM-GUIDE/wiki/10-Applications) | RAG, code models, agents, tools, reasoning |
| [11. Glossary](https://github.com/alishahbaz/LLM-GUIDE/wiki/11-Glossary) | Key terms |
| [12. Study Questions](https://github.com/alishahbaz/LLM-GUIDE/wiki/12-Study-Questions) | Self-check questions |
