# 25. Output Safety and Guardrails

## Why Output Guardrails Matter

Even with good prompts, models can still produce:
- unsafe advice
- harmful content
- misleading statements
- private data
- off-policy responses

Output guardrails help reduce these risks.

They are part of the final line of defense before content reaches the user.

## Common Output Risks

| Risk | Example |
|---|---|
| Toxicity | Profanity, harassment, hate speech |
| Unsafe advice | Dangerous medical, legal, or financial claims |
| Hallucination | Invented facts |
| PII leakage | Names, emails, phone numbers |
| Secret leakage | Keys or credentials |
| Policy violation | Off-topic or disallowed content |
| Overconfidence | False certainty on uncertain topics |

## Guardrail Architecture

```mermaid
flowchart TD
    A[User Prompt] --> B[Input Guardrails]
    B --> C[LLM]
    C --> D[Candidate Output]
    D --> E{Output Checks}
    E --> F[Toxicity / Safety Check]
    E --> G[PII / Secret Check]
    E --> H[Grounding / Citation Check]
    E --> I[Policy Check]
    F --> J{Approved?}
    G --> J
    H --> J
    I --> J
    J -->|Yes| K[Return Output]
    J -->|No| L[Refuse / Redact / Escalate]
    K --> M[Log Decision]
    L --> M
```

## Types of Guardrails

### 1. Pre-output safety filters

Check for:
- toxic language
- violence
- hate speech
- self-harm content
- dangerous instructions

### 2. PII and secret detection

Scan for:
- names
- emails
- phone numbers
- addresses
- account numbers
- API keys
- tokens

### 3. Grounding checks

For fact-based answers:
- verify whether the output is supported by retrieved evidence
- require citations
- flag unsupported claims

This is especially important for RAG systems.

### 4. Policy checks

Ensure the output:
- stays within allowed topics
- avoids disallowed domains
- follows brand and legal requirements
- does not give prohibited advice

### 5. Structured output validation

If the system expects structured data:
- validate JSON schema
- validate field types
- reject malformed responses

This is useful for:
- API responses
- database actions
- tool calls

## Guardrail Patterns

### Pattern 1: Block

The output is refused or replaced with a safe response.

Use for:
- harmful content
- secret leakage
- serious policy violations

### Pattern 2: Redact

Sensitive parts are masked or removed.

Use for:
- PII
- internal identifiers
- restricted details

### Pattern 3: Escalate

The system routes the request to a human.

Use for:
- high-risk decisions
- ambiguous safety cases
- regulated topics

### Pattern 4: Require Evidence

The model must provide supporting context before the answer is accepted.

Use for:
- factual questions
- enterprise Q&A
- compliance-sensitive answers

## Example: Enterprise FAQ Assistant

### Weak output guardrail
The assistant simply returns whatever the model generates.

### Better output guardrails
- only answer using approved documents
- require citations
- block answers without evidence
- redact PII
- refuse topics outside approved scope

## Important Note

Guardrails improve safety, but they are not perfect.

They should be:
- monitored
- tuned
- reviewed
- tested continuously

## Metrics to Track

| Metric | What It Tells You |
|---|---|
| Refusal rate | How often the system blocks output |
| PII detection rate | How often private data appears |
| Grounding failure rate | How often answers lack support |
| Escalation rate | How often human review is needed |
| False positive rate | How often safe output is incorrectly blocked |

## Best Practices

- Use multiple independent checks
- Log guardrail decisions
- Review blocked outputs regularly
- Tune filters to reduce false positives
- Separate safety-critical paths from low-risk paths
- Require human review for high-risk domains

## Key Takeaway

Output guardrails are not optional in production.

They help ensure that the system behaves safely, consistently, and auditably.

## Next Steps

- [26. Agentic LLM Security](26-Agentic-LLM-Security)
- [Back to Data Privacy](24-Data-Privacy-and-Secrets)