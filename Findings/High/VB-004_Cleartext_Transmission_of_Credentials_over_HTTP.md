# VB-004 — Cleartext Transmission of Credentials over HTTP

| Field | Value |
|---|---|
| Finding ID | VB-004 |
| Severity (working report) | High |
| Weakness | CWE-319 |
| Affected endpoint/component | `POST /login` |
| Primary test area | Authentication / Transport security |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The login workflow was accessed over HTTP. The captured request contained the test username and password in the HTTP request body without TLS protection.

## Security impact

A party able to observe the communication path may capture credentials and use them to access the affected account. This observation applies to the tested HTTP lab endpoint.

## Steps to reproduce

1. Open the local lab over HTTP. 2. Configure Burp Suite. 3. Log in with a designated test account. 4. Inspect the captured request and confirm HTTP is used and credentials are present in the body.

## Proof of concept / evidence

The credentials were visible in the intercepted HTTP request. Replace or redact all values in public evidence.

**Suggested evidence location:** `Evidence/VB-004/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Configure HTTPS with valid TLS; redirect HTTP to HTTPS; enable HSTS after HTTPS is correctly deployed; mark cookies Secure; ensure credentials, tokens, and sensitive data are never sent over plaintext HTTP.

## References

- MITRE CWE: CWE-319
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The lab URL is HTTP. Do not imply that a production TLS deployment was tested.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
