# VB-015 — Unauthorized Cross-Account Card Limit Modification and Sensitive Data Disclosure

| Field | Value |
|---|---|
| Finding ID | VB-015 |
| Severity (working report) | High |
| Weakness | CWE-862 / CWE-639 |
| Affected endpoint/component | `POST /api/virtual-card/<card_id>/update-limit` |
| Primary test area | API security / Object-level authorization |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The report records that a user authenticated with their own token could submit another controlled user's card ID to the card limit update endpoint. The application accepted the request and the response disclosed the targeted card's balance and card type.

## Security impact

An authenticated user may alter another user's card limit and view card-related information. The demonstrated impact concerns cross-account card settings and data disclosure; do not conflate it with direct balance manipulation in VB-019.

## Steps to reproduce

1. Authenticate as Test User 1. 2. Obtain a card ID belonging to another controlled test account. 3. Submit the update-limit request using Test User 1's token and the other card ID. 4. Inspect whether the operation is accepted and what card information is returned.

## Proof of concept / evidence

The report records cross-account card-limit modification and disclosure of balance/card type. Redact card IDs and account details.

**Suggested evidence location:** `Evidence/VB-015/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Verify card ownership server-side before every read or update; enforce object-level authorization; return only necessary fields; reject cross-account operations; add automated tests for unrelated user tokens and resource IDs.

## References

- MITRE CWE: CWE-862 / CWE-639
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Confirm the exact singular/plural route path in the running application. Keep this distinct from VB-019's property-level balance modification.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
