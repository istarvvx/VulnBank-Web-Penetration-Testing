# VB-017 — Race Condition Causing Duplicate Transaction Reference IDs

| Field | Value |
|---|---|
| Finding ID | VB-017 |
| Severity (working report) | Medium |
| Weakness | CWE-362 |
| Affected endpoint/component | `POST /transfer` |
| Primary test area | Business logic / Concurrency |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

Multiple transfer requests were accumulated and submitted concurrently. The report records that some processed transactions received identical transaction reference IDs. The financial impact of the duplicate identifiers was not established.

## Security impact

Duplicate identifiers may make transactions harder to identify, audit, reconcile, or investigate. Do not claim duplicate transfers, balance corruption, or financial loss unless separately demonstrated.

## Steps to reproduce

1. Use controlled test accounts and small test transactions. 2. Prepare multiple valid transfer requests. 3. Submit them concurrently in the authorized lab. 4. Compare returned and stored reference identifiers.

## Proof of concept / evidence

The report records duplicate reference IDs for some concurrent transactions. Include the relevant response/record evidence with test values.

**Suggested evidence location:** `Evidence/VB-017/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Generate unique identifiers using a collision-resistant method; enforce a database UNIQUE constraint; use atomic database transactions; review shared counters and concurrent writes; add concurrency and reconciliation tests.

## References

- MITRE CWE: CWE-362
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Further validation is required to determine whether the collision affects lookup, reconciliation, or financial integrity. Duplicate IDs alone do not prove a race condition with financial impact.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
