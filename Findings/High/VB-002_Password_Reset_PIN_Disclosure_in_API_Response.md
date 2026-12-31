# VB-002 — Password Reset PIN Disclosure in API Response

| Field | Value |
|---|---|
| Finding ID | VB-002 |
| Severity (working report) | High |
| Weakness | CWE-200 |
| Affected endpoint/component | `POST /api/v1/forgot-password` |
| Primary test area | Authentication / Password recovery |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The v1 password recovery endpoint returned the generated reset PIN in the JSON response under `debug_info.pin` when tested with a controlled account. The report records that the v2 and v3 responses did not expose the PIN during the same comparative testing.

## Security impact

Anyone able to obtain the response may be able to use the PIN to continue the password-reset workflow. Account takeover depends on the reset endpoint accepting the exposed PIN and on other controls.

## Steps to reproduce

1. Use a controlled test account. 2. Submit a password-recovery request to `/api/v1/forgot-password`. 3. Inspect the JSON response for `debug_info.pin`. 4. Compare with other API versions if available.

## Proof of concept / evidence

The reset PIN appeared in the v1 response. Do not publish a real PIN; use a redacted screenshot.

**Suggested evidence location:** `Evidence/VB-002/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Remove reset secrets and debug data from client-facing responses; deliver reset codes only through a verified out-of-band channel; use short-lived, single-use codes; rate-limit requests and verification attempts; review all API versions.

## References

- MITRE CWE: CWE-200
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The report does not establish PIN expiry or reuse behavior; do not claim either without separate testing.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
