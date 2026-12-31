# VB-006 — Unauthenticated Access to Account Balance and Transaction History

| Field | Value |
|---|---|
| Finding ID | VB-006 |
| Severity (working report) | High |
| Weakness | CWE-306 / CWE-862 |
| Affected endpoint/component | ``/transaction/<account_number>`; `/check_balance/<account_number>`` |
| Primary test area | Access control / Account information |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The report records that transaction-history and balance endpoints returned account information after Authorization headers and session cookies were removed from the requests. This indicates missing authentication enforcement on the tested routes.

## Security impact

Unauthenticated users who can obtain or discover valid account numbers may retrieve account balances and transaction histories. The report separately documents cross-account access in VB-007.

## Steps to reproduce

1. Authenticate with a controlled account and identify its test account number. 2. Capture requests to both endpoints. 3. Remove authentication headers and cookies. 4. Replay the requests and inspect the response.

## Proof of concept / evidence

The report records successful retrieval of account information without authentication. Use only synthetic test account identifiers in screenshots.

**Suggested evidence location:** `Evidence/VB-006/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Require authentication on all sensitive account endpoints; enforce server-side object-level authorization; do not treat account numbers as authorization; return appropriate 401/403 responses; add negative authorization tests.

## References

- MITRE CWE: CWE-306 / CWE-862
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The route spellings should be checked against the live application before publication.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
