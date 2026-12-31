# VB-020 — Unrestricted File Upload in Profile Picture Functionality

| Field | Value |
|---|---|
| Finding ID | VB-020 |
| Severity (working report) | Medium |
| Weakness | CWE-434 |
| Affected endpoint/component | `POST /upload_profile_picture` |
| Primary test area | File handling / Upload validation |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The profile-picture upload feature accepted a PHP file even though the feature is intended for image uploads. The report records a successful upload response. Server-side execution of the uploaded PHP file was not demonstrated.

## Security impact

The application may store or serve unsupported files, enabling misuse as a file-hosting location or distribution of potentially malicious content. Server-side code execution is only a potential impact and was not established.

## Steps to reproduce

1. Authenticate with a controlled test account. 2. Submit a harmless PHP test file through the profile-picture upload feature in the local lab. 3. Record whether the server accepts and stores it. 4. Do not attempt destructive actions.

## Proof of concept / evidence

The report records successful acceptance of a PHP file. State clearly that execution was not demonstrated. Do not upload executable test files to public hosting.

**Suggested evidence location:** `Evidence/VB-020/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Allowlist required image formats; inspect file signatures and decode images; generate server-side filenames; enforce size limits; store uploads outside executable web roots; serve with safe content types and download headers; prevent script execution.

## References

- MITRE CWE: CWE-434
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Do not claim remote code execution. The confirmed observation is acceptance of an unsupported file type.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
