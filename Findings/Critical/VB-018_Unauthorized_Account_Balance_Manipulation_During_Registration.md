# VB-018 — Unauthorized Account Balance Manipulation During Registration

| Field | Value |
|---|---|
| Finding ID | VB-018 |
| Severity (working report) | Critical |
| Weakness | CWE-915 / CWE-1284 |
| Affected endpoint/component | `POST /register` |
| Primary test area | Business logic / Property-level authorization |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The registration endpoint accepted a client-supplied `balance` value. The report records that a new account was created with a balance of 10,000,000 supplied by the request, and that the resulting balance was available for transactions.

## Security impact

An attacker may create an account with an artificially inflated balance and use it in transactions, compromising financial integrity in the application.

## Steps to reproduce

1. Submit a normal registration request in the lab. 2. Add a `balance` property with a controlled test value. 3. Register the account. 4. Inspect the resulting balance. 5. Verify, using a controlled test transaction, whether the balance is spendable.

## Proof of concept / evidence

The report records the supplied balance being assigned and used for transactions. Never expose real account identifiers or values from outside the lab.

**Suggested evidence location:** `Evidence/VB-018/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Set initial balances exclusively through trusted server-side logic; allowlist registration properties; reject client-supplied financial attributes; enforce ledger-based balance changes; audit balance modifications; add regression tests.

## References

- MITRE CWE: CWE-915 / CWE-1284
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Related privilege assignment via `is_admin` is documented in VB-008. Do not merge the distinct impacts.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
