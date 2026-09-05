# 20. Security Overview

## Goal

This page introduces how to think about security for large language model (LLM) systems.

Security for LLMs is not just about blocking bad words. It is about protecting:

- user data
- private documents
- system prompts
- internal tools
- database access
- model behavior
- brand reputation
- legal and regulatory compliance

## Why LLM Security Is Different

Traditional software usually follows strict input-output rules.

LLM systems are different because:

- they accept free-form text
- they can generate free-form output
- they may use external tools
- they may retrieve external documents
- they may act autonomously in agentic systems
- they can be influenced by untrusted content

This makes LLM systems a new attack surface.

## Core Security Objectives

| Objective | Meaning |
|---|---|
| Confidentiality | Prevent unauthorized data disclosure |
| Integrity | Prevent unauthorized modification of data or behavior |
| Availability | Keep the system available and responsive |
| Safety | Prevent harmful, unsafe, or misleading outputs |
| Accountability | Log and trace important decisions |
| Governance | Define policies, roles, and review processes |

## Threat Categories

At a high level, LLM security threats fall into these groups:

1. **Prompt-based attacks**
   - prompt injection
   - jailbreak attempts
   - system prompt leakage

2. **Data risks**
   - PII leakage
   - private data exposure
   - secret disclosure
   - training data memorization

3. **Output risks**
   - hallucination
   - harmful advice
   - toxic or unsafe content
   - misleading claims

4. **System risks**
   - unauthorized tool use
   - excessive permissions
   - data exfiltration
   - database or API abuse

5. **Supply-chain risks**
   - malicious plugins
   - unsafe third-party tools
   - compromised retrieval sources
   - unsafe model updates

## Defense in Depth

A secure LLM system should not rely on one single control.

Instead, it should use multiple layers:

```mermaid
flowchart LR
    A[User] --> B[Identity and Access Control]
    B --> C[Input Validation]
    C --> D[Prompt Construction]
    D --> E[Retrieval / Context Layer]
    E --> F[LLM Runtime]
    F --> G[Output Validation]
    G --> H[Tool Access Control]
    H --> I[Logging and Monitoring]
    I --> J[Incident Response]
```

## Security Layers Explained

### 1. Identity and Access Control

Every user, service, and agent should have:
- authentication
- authorization
- scoped permissions

Example:
- a support user may only access support documents
- an admin may access audit logs
- a public user may not access internal tools

### 2. Input Validation

Inputs should be checked for:
- size limits
- encoding issues
- suspicious instruction patterns
- embedded commands
- attempts to override system policy

### 3. Prompt Construction

Prompts should be built carefully using:
- system role
- user role
- retrieved context
- explicit boundaries

Prompt construction should make it clear what is:
- trusted
- untrusted
- allowed
- forbidden

### 4. Retrieval Security

If the system uses RAG, retrieval must be secure:
- respect user permissions
- respect document permissions
- prevent cross-tenant data leakage
- validate retrieved content

### 5. Model Runtime Controls

Model runtime controls include:
- temperature and sampling limits
- token limits
- model selection controls
- fail-safe behavior

### 6. Output Validation

Outputs should be validated before release:
- PII detection
- secret detection
- harmful content detection
- grounding checks
- citation checks
- structured output validation

### 7. Tool Access Control

If the LLM can use tools:
- tools should be allowlisted
- permissions should be minimal
- sensitive actions should require approval
- tool results should be treated as untrusted

### 8. Logging and Monitoring

Every request should be logged with enough detail to investigate incidents:
- request ID
- user identity
- model used
- prompt category
- tool calls
- guardrail decisions
- output category

## Key Principle

> Treat all externally sourced content as untrusted, including user input, retrieved documents, web pages, tool output, and model output.

This single principle should guide most LLM security design.

## Next Steps

- [21. LLM Threat Model](21-LLM-Threat-Model)
- [Back to Home](Home)