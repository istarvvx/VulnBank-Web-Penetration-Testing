# VB-001 — Weak Password Policy

| Field | Value |
|---|---|
| Finding ID | VB-001 |
| Severity (working report) | Medium |
| Weakness | CWE-521 |
| Affected endpoint/component | `POST /register` |
| Primary test area | Authentication |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The registration workflow accepted a one-character password and returned a successful registration response. This indicates that the tested registration path did not enforce an adequate password-strength policy.

## Security impact

An attacker may more easily guess or brute-force accounts created with weak passwords. The practical risk depends on additional controls such as rate limiting, password screening, and MFA.

## Steps to reproduce

1. Open the local VulnBank lab. 2. Submit a registration request for a new test user using a one-character password. 3. Inspect the response and verify whether the account is created.

## Proof of concept / evidence

A successful registration response was observed for a one-character password. Attach a redacted request/response screenshot.

**Suggested evidence location:** `Evidence/VB-001/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Enforce a documented password policy; block commonly used and compromised passwords; apply consistent checks to registration and password changes; store passwords using a suitable password-hashing scheme.

## References

- MITRE CWE: CWE-521
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Review whether the application enforces password policy consistently across all account-creation and password-reset paths.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
