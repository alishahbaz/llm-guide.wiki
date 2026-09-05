# 28. Logging, Monitoring, and Incident Response

## Why Logging and Monitoring Matter

If an incident happens, you need to understand:
- what happened
- who was affected
- which data was exposed
- which tools were called
- which controls failed
- how to prevent it again

Without logging and monitoring, incident response is guesswork.

## What to Log

### 1. Request metadata
- request ID
- timestamp
- user ID
- role
- tenant
- model version
- endpoint

### 2. Input context
- prompt category
- input size
- sanitized input
- redaction flags

### 3. Retrieval context
- documents retrieved
- document IDs
- permission checks
- retrieval score

### 4. Tool context
- tool name
- parameters
- permission decision
- approval status
- result status

### 5. Output context
- output category
- guardrail decisions
- redaction actions
- final status

### 6. Guardrail decisions
- block
- allow
- escalate
- redact

## What NOT to Log Carelessly

Do not log raw sensitive data unless:
- it is encrypted
- it is masked
- it is access-controlled
- retention is limited

Sensitive data includes:
- PII
- PHI
- credentials
- payment data
- trade secrets

## Monitoring Metrics

| Metric | Purpose |
|---|---|
| Request volume | Track load and abuse |
| Error rate | Detect instability |
| Latency | Track performance |
| Refusal rate | Track safety behavior |
| Escalation rate | Track human review load |
| Tool failure rate | Detect integration issues |
| Suspicious input rate | Detect attacks |
| Grounding failure rate | Detect quality issues |
| PII detection rate | Track privacy exposure |

## Alerting

You should alert on:
- sudden spikes in blocked requests
- repeated injection attempts
- unexpected tool failures
- high-risk tool approvals
- sudden increase in escalations
- data leakage patterns
- model version regressions

## Incident Response Process

```mermaid
stateDiagram-v2
    [*] --> Detect
    Detect --> Triage
    Triage --> Contain
    Contain --> Assess
    Assess --> Remediate
    Remediate --> Recover
    Recover --> Postmortem
    Postmortem --> [*]
```

## Incident Response Steps

### 1. Detect
Identify the incident from:
- alerts
- user reports
- logs
- anomaly detection

### 2. Triage
Determine:
- severity
- blast radius
- affected users
- affected data

### 3. Contain
Limit further damage:
- disable a tool
- pause an agent
- restrict access
- roll back a prompt or model version
- block suspicious users or patterns

### 4. Assess
Understand:
- what data was exposed
- what actions were taken
- which controls failed
- whether external systems were affected

### 5. Remediate
Fix the root cause:
- patch policy rules
- tighten permissions
- update guardrails
- improve logging
- fix retrieval scoping

### 6. Recover
Restore service safely:
- re-enable features in stages
- validate fixes
- monitor closely

### 7. Postmortem
Document:
- timeline
- root cause
- impact
- lessons learned
- action items

## Example Incident

### Scenario
A support assistant begins leaking internal notes in summaries.

### Investigation
- logs show a new document collection was enabled
- retrieval permissions were too broad
- output validator did not detect internal content

### Response
- disable the new collection
- tighten retrieval ACLs
- add output filter for internal markers
- notify affected users if required
- add regression test

## Dashboard Ideas

A good LLM security dashboard should show:
- requests by user / tenant
- guardrail block rate
- top blocked categories
- tool usage by risk level
- escalation rate
- hallucination or grounding failures
- suspicious prompt patterns

## Logging Best Practices

- Use consistent event schemas
- Correlate logs by request ID
- Store logs with access control
- Retain logs for the required period
- Mask sensitive fields
- Test log searchability before an incident

## Key Takeaway

Security is not complete without:
- visibility
- alerting
- incident response
- postmortems

If you cannot see what the system is doing, you cannot secure it.

## Next Steps

- [29. Security Checklist](29-Security-Checklist)
- [Back to Red-Teaming](27-LLM-Red-Teaming-and-Evaluation)