# VB-005 — Insufficient Rate Limiting on Authentication and Password Reset Endpoints

| Field | Value |
|---|---|
| Finding ID | VB-005 |
| Severity (working report) | Medium |
| Weakness | CWE-307 |
| Affected endpoint/component | `POST /login; POST /api/v3/reset-password` |
| Primary test area | Authentication / Password recovery |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

A controlled burst of 10 unsuccessful requests was submitted to the login and password-reset PIN verification endpoints. During the test window, requests continued without an observed 429 response, CAPTCHA, delay, or temporary lockout.

## Security impact

Insufficient throttling may make password guessing or PIN guessing easier. Ten attempts do not prove that no rate limiting exists under all conditions or thresholds.

## Steps to reproduce

1. Use controlled test accounts. 2. Submit a limited burst of failed login attempts. 3. Repeat with invalid reset PIN attempts. 4. Record response codes, timing, and any challenge or restriction.

## Proof of concept / evidence

The report records 10 attempts per tested endpoint without an observed rate-limit response or temporary restriction. Include a redacted sequence of responses.

**Suggested evidence location:** `Evidence/VB-005/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Implement server-side, account- and source-aware rate limits; progressive delays; bounded PIN attempts; monitoring and alerting; and carefully designed lockout or step-up controls that avoid easy denial-of-service abuse.

## References

- MITRE CWE: CWE-307
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Testing was limited to a small controlled burst. Do not state that rate limiting is completely absent without broader, authorized validation.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
