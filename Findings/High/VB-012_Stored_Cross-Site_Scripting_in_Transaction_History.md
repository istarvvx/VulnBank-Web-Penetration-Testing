# VB-012 — Stored Cross-Site Scripting in Transaction History

| Field | Value |
|---|---|
| Finding ID | VB-012 |
| Severity (working report) | High |
| Weakness | CWE-79 |
| Affected endpoint/component | `Money transfer description field; transaction-history views` |
| Primary test area | Injection / Client-side security |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The transfer description field accepted a JavaScript payload, stored it with the transaction, and executed it when the transaction appeared in transaction history. The report records execution in both sender and receiver histories.

## Security impact

JavaScript may execute in the origin of users viewing affected transaction records. Depending on browser and application controls, this may permit UI manipulation or authenticated actions. Session-cookie theft or CSRF impact should not be claimed unless separately demonstrated.

## Steps to reproduce

1. Use two controlled lab accounts. 2. Create a test transfer with a harmless proof-of-execution payload in the description. 3. Open the sender's transaction history. 4. Open the receiver's transaction history. 5. Record whether script execution occurs.

## Proof of concept / evidence

The report records execution in both sender and receiver histories. Use a harmless payload and avoid capturing real tokens or cookies.

**Suggested evidence location:** `Evidence/VB-012/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Render transaction descriptions as text with context-appropriate output encoding; sanitize only if rich text is required; avoid unsafe DOM sinks; deploy a restrictive CSP as defense in depth; add stored-XSS regression tests.

## References

- MITRE CWE: CWE-79
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The report explicitly treats session hijacking and CSRF-style consequences as potential, not demonstrated.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
