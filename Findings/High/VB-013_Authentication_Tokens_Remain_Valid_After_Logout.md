# VB-013 — Authentication Tokens Remain Valid After Logout

| Field | Value |
|---|---|
| Finding ID | VB-013 |
| Severity (working report) | High |
| Weakness | CWE-613 |
| Affected endpoint/component | `Logout functionality and JWT-protected endpoints` |
| Primary test area | Session management |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The tester captured a session cookie and JWT, logged out, and replayed a previously authenticated request. The report records that the old credentials remained accepted after logout.

## Security impact

Anyone who has obtained a user's token or session cookie may retain access after the user believes they have logged out. The impact depends on token lifetime and the availability of revocation or server-side session controls.

## Steps to reproduce

1. Authenticate using a controlled test account. 2. Capture the session cookie and/or JWT. 3. Log out normally. 4. Replay a previously authorized request with the old credential. 5. Record whether it remains accepted.

## Proof of concept / evidence

The report records successful reuse of old credentials after logout. Redact tokens and cookies entirely from public evidence.

**Suggested evidence location:** `Evidence/VB-013/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Invalidate server-side sessions on logout; implement token revocation or session-version checks; use short-lived access tokens and secure refresh-token rotation; clear cookies with matching attributes; test logout across all authentication paths.

## References

- MITRE CWE: CWE-613
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Distinguish logout invalidation from ordinary token expiry. Do not expose live tokens in GitHub evidence.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
