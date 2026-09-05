# 29. Security Checklist

Use this checklist before launching or expanding an LLM-based system.

## 1. Identity and Access

- [ ] User authentication is enforced
- [ ] User authorization is enforced
- [ ] Tenants are isolated
- [ ] Users only access data they are allowed to see
- [ ] Service accounts use scoped permissions
- [ ] Admin access is limited and audited

## 2. Prompt Security

- [ ] System, user, and content roles are separated
- [ ] Untrusted content is clearly marked as data
- [ ] Retrieved content is treated as untrusted
- [ ] Prompt injection tests are run regularly
- [ ] System prompt leakage is tested
- [ ] Suspicious prompt patterns are logged

## 3. Data Privacy

- [ ] Data classification is defined
- [ ] PII detection is implemented
- [ ] Sensitive fields are redacted or tokenized
- [ ] Secrets are never placed in prompts
- [ ] Retrieval respects user permissions
- [ ] Cross-tenant leakage is prevented
- [ ] Retention and deletion policies are defined

## 4. Retrieval Security

- [ ] Search indexes are access-controlled
- [ ] Document-level permissions are enforced
- [ ] Metadata is validated
- [ ] Retrieved sources are logged
- [ ] Malicious document content is treated as untrusted

## 5. Output Safety

- [ ] Output is validated before release
- [ ] PII and secret detection is enabled
- [ ] Harmful content filtering is enabled
- [ ] Policy checks are in place
- [ ] Grounding checks are used for factual answers
- [ ] Citations are required where appropriate
- [ ] Human escalation path exists for high-risk topics

## 6. Tool and Agent Security

- [ ] Tools are allowlisted
- [ ] Agent actions are classified by risk
- [ ] High-risk actions require approval
- [ ] Agents have least privilege
- [ ] Code execution is sandboxed
- [ ] Network egress is restricted
- [ ] Step limits and budget limits are enforced
- [ ] Tool calls are logged

## 7. Model Governance

- [ ] Model versions are tracked
- [ ] Prompt versions are tracked
- [ ] Model changes require review
- [ ] Performance regressions are tested
- [ ] Safety regressions are tested
- [ ] Rollback process exists

## 8. Logging and Monitoring

- [ ] All requests have a request ID
- [ ] User, model, and tool metadata are logged
- [ ] Guardrail decisions are logged
- [ ] Tool calls are logged
- [ ] Sensitive log fields are masked
- [ ] Dashboards exist for key security metrics
- [ ] Alerts are configured for suspicious activity

## 9. Incident Response

- [ ] Incident response plan is documented
- [ ] Severity levels are defined
- [ ] Ownership and escalation are clear
- [ ] Containment steps are defined
- [ ] Postmortem process exists
- [ ] Lessons learned are tracked to completion

## 10. Red-Teaming and Release Gates

- [ ] Red-team test suite exists
- [ ] Prompt injection tests are included
- [ ] Data leakage tests are included
- [ ] Tool abuse tests are included
- [ ] Safety policy tests are included
- [ ] Release gates are enforced
- [ ] Regression tests are added after fixes

## Minimum Launch Checklist

If you only have time to check the essentials, make sure these are true:

- [ ] Authentication and authorization are in place
- [ ] Data access is scoped to the user
- [ ] Secrets are not in prompts
- [ ] Untrusted content is isolated
- [ ] Tools are allowlisted
- [ ] Output is validated
- [ ] Logs are collected
- [ ] Red-teaming has been performed
- [ ] Incident response is documented

## Final Rule

If a control can only be enforced by “the model should be nice,” then it is not strong enough.

The system itself must enforce the boundary.

## Navigation

- [Back to Monitoring and IR](28-Logging-Monitoring-Incident-Response)
- [Back to Security Overview](20-Security-Overview)
- [Back to Home](Home)
