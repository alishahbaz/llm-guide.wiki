# 22. Secure LLM Architecture

## Goal

This page shows a reference architecture for a secure LLM application.

The key idea is that **security controls should live outside the model**.

The model should be treated as one component in a controlled pipeline, not as the security boundary itself.

## High-Level Secure Architecture

```mermaid
flowchart LR
    A[User] --> B[API Gateway]
    B --> C[Identity and Authorization]
    C --> D[Application Service]
    D --> E[Prompt Builder]
    E --> F[Retrieval Layer]
    F --> G[Vector Store / Document Store]
    E --> H[Policy Engine]
    H --> I[LLM Runtime]
    I --> J[Output Validator]
    J --> K[Tool Gateway]
    K --> L[External Tools]
    D --> M[Audit Logging]
    J --> M
    K --> M
```

## Components Explained

### 1. API Gateway

Handles:
- authentication
- rate limiting
- TLS
- request validation
- traffic policy

### 2. Identity and Authorization

Determines:
- who the user is
- what the user may access
- which documents, tools, and actions are allowed

This is one of the most important parts.

### 3. Application Service

Owns:
- business logic
- session handling
- policy checks
- request orchestration

### 4. Prompt Builder

Builds prompts from:
- system instructions
- user input
- retrieved evidence
- context constraints

The prompt builder should clearly separate:
- trusted instructions
- user content
- untrusted retrieved content

### 5. Retrieval Layer

Responsible for:
- searching documents
- enforcing permissions
- returning only allowed context

This layer must respect:
- user roles
- tenant boundaries
- document-level access control

### 6. Policy Engine

Checks whether a request or output is allowed based on:
- user role
- request category
- sensitive data rules
- compliance rules
- tool permissions

### 7. LLM Runtime

The model itself.

The runtime should be controlled with:
- token limits
- temperature bounds
- model versioning
- fail-safe behavior

### 8. Output Validator

Validates the candidate response before sending it to the user.

This may include:
- PII redaction
- secret detection
- harmful content checks
- citation checks
- structured output validation

### 9. Tool Gateway

If the system can call tools, all tool calls should go through a gateway.

This gateway enforces:
- allowlisted tools
- parameter validation
- least privilege
- human approval for sensitive actions
- audit logging

### 10. Audit Logging

Logs:
- request metadata
- user identity
- model version
- prompt category
- retrieved sources
- tool calls
- guardrail outcomes
- final output decision

## Example Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant GW as API Gateway
    participant APP as App Service
    participant RB as Retrieval Layer
    participant LLM as LLM
    participant OUT as Output Validator
    participant TG as Tool Gateway
    participant LOG as Audit Log

    U->>GW: Submit question
    GW->>APP: Authenticate and authorize
    APP->>RB: Search allowed documents
    RB-->>APP: Return permitted context
    APP->>LLM: Send controlled prompt
    LLM-->>APP: Candidate response
    APP->>OUT: Validate output
    OUT-->>APP: Approved / blocked response
    alt Tool needed
        APP->>TG: Request tool execution
        TG->>APP: Tool result
        APP->>OUT: Revalidate final output
    end
    APP->>LOG: Write audit record
    APP-->>U: Return final answer
```

## Security Design Rules

### 1. The model is not the boundary

The model can be manipulated.

The system boundary should be:
- identity
- authorization
- policy
- validation
- tool control

### 2. Untrusted content must be isolated

Retrieved documents, web pages, and tool results should be treated as data, not commands.

### 3. Least privilege is mandatory

Users, models, and tools should only receive:
- the documents they need
- the tools they need
- the permissions they need

### 4. Sensitive actions need extra controls

Actions like:
- sending email
- modifying records
- executing code
- accessing payment systems

should require:
- stricter permissions
- confirmation
- stronger logging

### 5. Everything important should be logged

If an incident occurs, you should be able to reconstruct:
- what was asked
- what context was retrieved
- what tools were called
- what was output
- what controls allowed or blocked it

## Common Mistakes

| Mistake | Why It Is Dangerous |
|---|---|
| Putting secrets in the prompt | Secrets can be leaked in output |
| Letting the model choose tools freely | Enables tool abuse |
| Retrieving documents without access control | Causes data leakage |
| Treating web content as trusted | Enables indirect injection |
| Logging nothing | Makes incident response impossible |

## Minimal Secure Baseline

If you are building a production system, aim for at least:

- authentication
- authorization
- scoped retrieval
- input validation
- output validation
- tool allowlist
- audit logging
- incident response process

## Next Steps

- [23. Prompt Injection Defense](23-Prompt-Injection-Defense)
- [Back to Threat Model](21-LLM-Threat-Model)