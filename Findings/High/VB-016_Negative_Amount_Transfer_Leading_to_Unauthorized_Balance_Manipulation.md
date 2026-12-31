# VB-016 — Negative Amount Transfer Leading to Unauthorized Balance Manipulation

| Field | Value |
|---|---|
| Finding ID | VB-016 |
| Severity (working report) | High |
| Weakness | CWE-20 / CWE-1284 |
| Affected endpoint/component | `POST /transfer` |
| Primary test area | Business logic / Transaction validation |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The transfer workflow accepted a negative amount. The report records that the sender's balance increased while the recipient's balance decreased, while the recipient's history represented the transaction as an incoming credit.

## Security impact

A user may manipulate account balances and create inconsistencies between account balances and transaction records. The test was conducted only with controlled laboratory accounts.

## Steps to reproduce

1. Record balances for two controlled test accounts. 2. Submit a transfer request with a negative amount. 3. Re-check both balances. 4. Compare both transaction histories and record the actual behavior.

## Proof of concept / evidence

The report records a negative transfer causing the sender's balance to increase and the recipient's balance to decrease, with inconsistent history presentation. Use synthetic test data.

**Suggested evidence location:** `Evidence/VB-016/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Reject negative, zero, malformed, and out-of-range amounts server-side; use decimal-safe financial arithmetic; process balance changes and ledger records atomically; validate transaction direction; add negative-value regression tests.

## References

- MITRE CWE: CWE-20 / CWE-1284
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The detailed report metadata mistakenly labels this finding VB-015. The correct identifier is VB-016; correct that typo wherever it appears.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
