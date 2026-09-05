# 10. Applications

Large language models are used in many applications. This page covers major areas.

## Application Map

```mermaid
flowchart TD
    A["LLM Applications"] --> B["RAG"]
    A --> C["Code Models"]
    A --> D["Multimodal Models"]
    A --> E["Language Agents"]
    A --> F["Tool Use"]
    A --> G["Reasoning"]
```

## 1. Retrieval-Augmented Generation

**Retrieval-Augmented Generation**, or **RAG**, combines retrieval with generation.

The basic idea:

1. The user asks a question.
2. The system retrieves relevant documents.
3. The documents are added to the prompt.
4. The LLM answers using the question and retrieved context.

### RAG Flow

```mermaid
flowchart TD
    A["User question"] --> B["Create search query"]
    B --> C["Search document corpus"]
    C --> D["Retrieve relevant documents"]
    D --> E["Build prompt"]
    A --> E
    E --> F["LLM"]
    F --> G["Answer"]
```

### Why RAG Is Useful

RAG is useful because it:

- Reduces hallucination
- Allows use of private or up-to-date documents
- Supports question answering over a corpus
- Provides a non-parametric way to improve the system
- Does not require retraining the base model just to add new documents

### Example: Customer Support

Suppose you have software documentation.

1. Store the documentation in a vector database.
2. When a customer asks a question, retrieve relevant sections.
3. Send the question and retrieved sections to the LLM.
4. The LLM generates an answer based on the documentation.

### Limitations

RAG systems have moving parts:

- Chunking documents
- Embedding documents
- Choosing a vector database
- Retrieving relevant passages
- Ranking results
- Building good prompts
- Handling conflicts between documents
- Citing sources

Getting RAG to work well in practice is not trivial.

## 2. Code Models

Code models are LLMs trained on code, comments, and documentation.

They are used for:

- Code completion
- Function generation
- Documentation generation
- Refactoring suggestions
- Explaining code
- Testing assistance

Examples include:

- GitHub Copilot
- Codex
- Code Llama

### Why Code Models Work Well

Code can be easier than arbitrary text because it is:

- More structured
- More repetitive
- Less ambiguous
- Often constrained by syntax

### Benefits

Code models can help developers:

- Write boilerplate faster
- Generate common functions
- Learn unfamiliar programming languages
- Generate tests
- Produce documentation

### Limitations

Code models are not perfect.

They can:

- Generate insecure code
- Produce subtle bugs
- Misunderstand intent
- Fail on complex tasks
- Generate outdated or inefficient solutions

Even advanced models may not automatically fix real-world bugs in most cases.

## 3. Multimodal Models

Multimodal models work with multiple data types, such as:

- Text
- Images
- Audio
- Video

They can:

- Generate images from text
- Describe images
- Transcribe audio
- Understand charts
- Generate video from prompts
- Perform cross-modal reasoning

## 4. Diffusion Models

Diffusion models are often used for image generation.

Unlike LLMs, which generate text one token at a time, diffusion models typically generate images by iteratively refining all pixels at once.

### LLM Generation

```mermaid
flowchart LR
    A["Token 1"] --> B["Token 2"]
    B --> C["Token 3"]
    C --> D["Token 4"]
```

### Diffusion Image Generation

```mermaid
flowchart LR
    A["Random noise"] --> B["Refine pixels"]
    B --> C["Refine pixels"]
    C --> D["Coherent image"]
```

Joint decoding for text is much harder than image generation because:

- Text length is variable.
- Words are discrete.
- We often do not know in advance how many tokens should be generated.

## 5. Language Agents

A **language agent** is an LLM-based system that takes actions in an environment to achieve a goal.

Examples:

- Browsing the web
- Operating software
- Playing games
- Using APIs
- Compleving multi-step tasks

### Agent Loop

```mermaid
flowchart TD
    A["Goal"] --> B["Agent thinks"]
    B --> C["Choose action"]
    C --> D["Environment responds"]
    D --> E["Agent observes result"]
    E --> F{Goal achieved?}
    F -- No --> B
    F -- Yes --> G["Stop"]
```

### Example: Buying a Product

Goal:

```text
Find and buy an ambiguously described product.
```

Agent actions:

1. Search for the product.
2. View search results.
3. Open promising pages.
4. Compare options.
5. Add to cart.
6. Complete purchase if allowed.

## 6. Tool Use

LLMs can be taught to use tools.

A **tool** can be:

- A calculator
- A search engine
- A database API
- A weather API
- A code interpreter
- A calendar
- A browser

### Tool-Use Flow

```mermaid
sequenceDiagram
    participant User
    participant LLM
    participant Tool
    participant User as User

    User->>LLM: Ask a question requiring calculation
    LLM->>Tool: Call calculator API
    Tool-->>LLM: Return result
    LLM-->>User: Answer using result
```

Example:

```text
What is 254,321 * 9,876?
```

Instead of guessing the arithmetic by decoding, the model can:

1. Recognize that a calculator is needed.
2. Generate an API call.
3. Receive the result.
4. Return the answer.

## 7. Reasoning and Planning

Researchers are developing methods to make LLMs better at:

- Multi-step reasoning
- Planning
- Logical deduction
- Mathematical problem solving
- Long-horizon task completion

These capabilities are especially important for agent systems that must complete complex tasks over many steps.

## Key Takeaways

- RAG connects LLMs to external knowledge.
- Code models assist with software development.
- Multimodal models handle text, images, audio, and video.
- Diffusion models generate images differently from LLM text generation.
- Language agents use LLMs to take actions in environments.
- Tool use extends LLMs beyond pure text generation.
- Reasoning research aims to improve complex task performance.

---

[← Previous: Hallucination](09-Hallucination) | [Home](README) | [Next: Glossary →](11-Glossary)
