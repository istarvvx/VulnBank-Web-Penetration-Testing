# VB-007 — Unauthorized Cross-Account Access to Financial Data (IDOR/BOLA)

| Field | Value |
|---|---|
| Finding ID | VB-007 |
| Severity (working report) | High |
| Weakness | CWE-862 / CWE-639 |
| Affected endpoint/component | ``/transaction/<account_number>`; `/check_balance/<account_number>`` |
| Primary test area | Authorization / Object-level access control |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

Using a valid test-user session, the tester changed the account number in the request path and retrieved transaction history and balance information belonging to other test accounts, including the administrator test account. The application did not enforce ownership-based authorization.

## Security impact

An authenticated user may access financial information belonging to other users, exposing account balances and transaction history and violating confidentiality and privacy.

## Steps to reproduce

1. Authenticate as Test User 1. 2. Capture a request for the user's own account. 3. Replace the account number with another controlled test account's identifier. 4. Replay and compare returned data.

## Proof of concept / evidence

The report records access to another test account's transaction history and balance using a different user's token. Redact all account identifiers and data.

**Suggested evidence location:** `Evidence/VB-007/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Enforce object-level authorization on every request; derive ownership from the authenticated server-side identity; reject cross-account requests; use automated tests covering users, roles, and resource identifiers.

## References

- MITRE CWE: CWE-862 / CWE-639
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

VB-006 documents the unauthenticated aspect of these routes; VB-007 documents cross-account authorization failure.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
