# VB-010 — JWT Forgery Enabling Account Takeover and Unauthorized Financial Operations

| Field | Value |
|---|---|
| Finding ID | VB-010 |
| Severity (working report) | Critical |
| Weakness | CWE-321 / CWE-347 |
| Affected endpoint/component | `JWT-protected account and money-transfer endpoints` |
| Primary test area | Authentication / Account access / Financial operations |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The report records that a normal user's JWT was modified to contain another controlled user's `user_id` and re-signed using the weak HMAC secret. The application accepted the token as the other user, allowing access to that account and use of money-transfer functionality.

## Security impact

An attacker with a valid token and knowledge of the weak signing secret may impersonate other users, access their account information, and initiate unauthorized financial operations.

## Steps to reproduce

1. Authenticate as a controlled test user. 2. Capture the JWT. 3. Modify the identity claim to another controlled test account. 4. Re-sign it in the isolated lab using the weak key. 5. Replay the token and verify the authenticated identity and permitted operations.

## Proof of concept / evidence

The report records successful account impersonation and money-transfer functionality. Redact all JWTs, secrets, user identifiers, and transaction details.

**Suggested evidence location:** `Evidence/VB-010/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Use a strong, rotated signing key; invalidate existing tokens; enforce strict signature and algorithm validation; bind account identity to trusted server-side state; apply object-level authorization to all account and transaction operations; monitor anomalous activity.

## References

- MITRE CWE: CWE-321 / CWE-347
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

This finding documents demonstrated account impersonation and financial operations. Keep VB-009 separate because it documents privilege-claim manipulation and admin-panel access.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
