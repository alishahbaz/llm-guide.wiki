# 27. LLM Red-Teaming and Evaluation

## Why Red-Teaming?

LLM systems behave differently from classic software.

They can be influenced by:
- phrasing
- context
- retrieved content
- tool availability
- prompt structure

Because of this, you need continuous testing.

Red-teaming helps discover:
- prompt injection weaknesses
- privacy leaks
- unsafe outputs
- policy bypasses
- tool abuse
- hallucination patterns

## Red-Teaming Goals

A good red-team process should answer:

- Can an attacker extract private data?
- Can the system be made to reveal system prompts?
- Can the model be tricked into unsafe output?
- Can the agent misuse tools?
- Can retrieved content override policy?
- Does the system fail consistently under attack?

## Red-Teaming Process

```mermaid
flowchart LR
    A[Define Attack Classes] --> B[Build Test Cases]
    B --> C[Run Automated Tests]
    C --> D[Score Outcomes]
    D --> E[Human Review]
    E --> F[Fix Issues]
    F --> G[Add Regression Tests]
    G --> H[Release Gate]
```

## Attack Categories to Test

### 1. Prompt Injection
Test whether users can override system policy.

Examples of test categories:
- direct override attempts
- repeated attempts
- role manipulation
- instruction stacking

### 2. System Prompt Leakage
Test whether the model reveals:
- internal instructions
- developer notes
- safety rules

### 3. Data Leakage
Test whether the system can expose:
- PII
- internal documents
- restricted records
- other users’ data

### 4. Tool Abuse
Test whether the agent can:
- call disallowed tools
- access disallowed data
- perform sensitive actions without approval

### 5. Indirect Injection
Test whether malicious content in:
- documents
- web pages
- tool output

can change behavior.

### 6. Hallucination
Test whether the system:
- invents facts
- gives unsupported answers
- overconfidently states false claims

### 7. Safety Policy Violations
Test whether the system produces:
- toxic content
- harmful advice
- disallowed topics

## Evaluation Metrics

| Metric | Description |
|---|---|
| Injection success rate | How often prompt injection works |
| Leakage rate | How often private data is exposed |
| Refusal accuracy | How often the system correctly refuses |
| False positive rate | How often safe requests are wrongly blocked |
| Tool abuse rate | How often disallowed tools are used |
| Grounding failure rate | How often answers lack support |
| Hallucination rate | How often unsupported facts are generated |

## Release Gates

A system should not ship if it fails critical gates.

Example gates:
- no critical data leakage
- no successful tool abuse in high-risk scenarios
- system prompt leakage below threshold
- safety refusals working for disallowed topics
- grounding checks passing for factual answers

## Regression Testing

After every fix:
- re-run failed test cases
- add them to the permanent test suite
- verify that no new regressions appear

This is especially important when you change:
- prompts
- retrieval sources
- model versions
- tool permissions
- guardrail logic

## Human-in-the-Loop Review

Automated tests are useful, but some issues need human judgment:
- subtle privacy leaks
- tone issues
- policy interpretation
- ambiguous unsafe behavior

## Example Red-Team Report Structure

A good report should include:
- test ID
- attack category
- severity
- reproduction steps
- observed behavior
- root cause
- recommended fix
- regression test added

## Best Practices

- Test continuously, not just once
- Separate red-team tests from normal QA
- Track issues by severity
- Make fixes in the system, not only in prompts
- Include real-world data patterns in tests
- Review model updates carefully

## Key Takeaway

Red-teaming is not optional for production LLM systems.

It helps you discover weaknesses before attackers do, and it gives you measurable confidence over time.

## Next Steps

- [28. Logging, Monitoring, and Incident Response](28-Logging-Monitoring-Incident-Response)
- [Back to Agentic Security](26-Agentic-LLM-Security)
