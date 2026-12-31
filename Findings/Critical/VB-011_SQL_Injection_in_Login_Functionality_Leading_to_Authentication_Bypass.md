# VB-011 — SQL Injection in Login Functionality Leading to Authentication Bypass

| Field | Value |
|---|---|
| Finding ID | VB-011 |
| Severity (working report) | Critical |
| Weakness | CWE-89 |
| Affected endpoint/component | `POST /login` |
| Primary test area | Injection / Authentication |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The login endpoint reportedly incorporated user-controlled username input into SQL query behavior without safe parameterization. Crafted input bypassed password validation; a second test reportedly authenticated as the administrator account.

## Security impact

An attacker may bypass authentication and access user or administrator accounts without valid credentials. Depending on database permissions and query behavior, further data access or modification may be possible, but only demonstrated effects should be claimed.

## Steps to reproduce

1. Use the local lab and a controlled test account. 2. Capture the login request. 3. Test the documented input variations in the username field. 4. Verify the resulting authenticated identity in the application, not merely a success message.

## Proof of concept / evidence

The report records authentication bypass and administrator-account access. Include only lab-safe, redacted proof and verify the resulting identity before claiming administrator access.

**Suggested evidence location:** `Evidence/VB-011/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Use parameterized queries/prepared statements; avoid SQL string concatenation; use least-privilege database credentials; handle errors safely; add regression tests for authentication bypass and injection.

## References

- MITRE CWE: CWE-89
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The report records a second test reaching the administrator account. Confirm the resulting account identity/dashboard in the final evidence.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
