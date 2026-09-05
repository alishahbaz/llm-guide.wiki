# 24. Data Privacy and Secrets

## Why This Matters

LLM systems often process:
- personal data
- internal business data
- code
- credentials
- customer records

If not controlled, the system can leak:
- PII
- PHI
- financial data
- trade secrets
- API keys
- tokens

## Main Data Risks

| Risk | Description |
|---|---|
| PII leakage | Names, emails, phone numbers, addresses in output |
| Secret disclosure | API keys, passwords, tokens exposed |
| Cross-user leakage | One user sees another user’s data |
| Cross-tenant leakage | One organization sees another organization’s data |
| Over-broad retrieval | Model retrieves documents the user should not see |
| Training data exposure | Model repeats memorized private content |

## Security Controls

## 1. Data Classification

Classify data before it enters the LLM pipeline.

Examples:
- public
- internal
- confidential
- restricted

Different classes should have different:
- access controls
- retention rules
- logging rules
- model routing rules

## 2. PII Redaction Before the Model

Before sending data to the model:
- detect PII
- mask or replace it with tokens
- store the mapping securely

Example:
- “John Smith” becomes “PERSON_1”
- the model sees `PERSON_1`
- the system restores or redacts output as needed

This reduces the chance that PII appears in output.

## 3. Secret Detection

Never put secrets directly into prompts.

Secrets include:
- API keys
- database credentials
- signing keys
- private tokens

Instead:
- use short-lived credentials
- use scoped tokens
- use a secrets manager
- inject credentials at execution time, not prompt time

## 4. Access-Controlled Retrieval

In RAG systems, retrieval must respect permissions.

The system should answer only from:
- documents the user is allowed to see
- collections the tenant is allowed to access
- data stores the user is authorized to query

This prevents:
- cross-user leakage
- cross-tenant leakage

## 5. Row-Level Security

If the system queries databases:
- enforce row-level permissions
- do not let the model define raw queries without validation
- use parameterized queries
- restrict SQL or query capabilities

## 6. Output Privacy Filters

Before returning output:
- check for PII
- check for secrets
- check for restricted content
- redact or block as needed

## 7. Encryption and Retention

Protect data:
- in transit
- at rest

Also define:
- how long prompts are stored
- how long outputs are stored
- when logs are purged
- who can access stored conversations

## Secure Data Flow

```mermaid
flowchart LR
    A[User Data] --> B[PII Detection]
    B --> C[Redaction / Tokenization]
    C --> D[Secret Removal]
    D --> E[Access Control Check]
    E --> F[Permission-Aware Retrieval]
    F --> G[LLM]
    G --> H[Output Privacy Filter]
    H --> I[User]
```

## Common Mistakes

| Mistake | Risk |
|---|---|
| Copy-pasting raw data into prompts | PII and secret leakage |
| Retrieving documents without permissions | Cross-user or cross-tenant exposure |
| Storing full conversations indefinitely | Privacy and compliance risk |
| Letting the model generate raw SQL | Injection and data abuse |
| Logging raw prompts without masking | Unnecessary data exposure |

## Example: Support Assistant

### Unsafe design
The assistant retrieves all support tickets and lets the model answer freely.

### Risks
- customer A may see customer B’s data
- PII may appear in summary
- internal notes may leak

### Better design
- user identity is verified
- retrieval is scoped to that user’s tickets
- PII is redacted before model processing
- output is checked for restricted content
- logs are masked

## Checklist

- [ ] Data is classified
- [ ] PII is detected and redacted
- [ ] Secrets are never placed in prompts
- [ ] Retrieval respects user permissions
- [ ] Databases use least-privilege access
- [ ] Output is scanned for private data
- [ ] Retention and deletion policies are defined
- [ ] Logs are masked where required

## Key Takeaway

The goal is not only to “ask the model nicely” to protect data.

The goal is to design the system so that the model **cannot** access or output data it should not.

## Next Steps

- [25. Output Safety and Guardrails](25-Output-Safety-and-Guardrails)
- [Back to Prompt Injection Defense](23-Prompt-Injection-Defense)