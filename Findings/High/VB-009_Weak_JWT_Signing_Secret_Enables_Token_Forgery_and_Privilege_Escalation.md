# VB-009 — Weak JWT Signing Secret Enables Token Forgery and Privilege Escalation

| Field | Value |
|---|---|
| Finding ID | VB-009 |
| Severity (working report) | High |
| Weakness | CWE-321 / CWE-347 |
| Affected endpoint/component | `JWT-protected administrative functionality` |
| Primary test area | Authentication / JWT integrity / Authorization |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The application used a weak HMAC signing secret. The tester modified the `is_admin` claim in a normal user's JWT, re-signed the token with the identified secret, and obtained access to the administrative panel. Certain privileged operations, including user deletion, remained restricted.

## Security impact

An attacker who obtains a valid token and discovers the weak signing secret may forge tokens with altered claims and access functionality intended for administrators. Full administrative control was not demonstrated.

## Steps to reproduce

1. Authenticate as a normal test user. 2. Inspect the JWT. 3. In the isolated lab, demonstrate that the weak signing key permits a modified `is_admin` claim to be signed. 4. Replay the modified token. 5. Verify panel access and test the limits of the demonstrated privileges.

## Proof of concept / evidence

The report records administrative-panel access using the modified token. **Never publish the signing secret or a usable token.** Redact the secret and token completely.

**Suggested evidence location:** `Evidence/VB-009/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Replace the key with a strong random secret; store it securely; rotate the key and invalidate old tokens; pin allowed algorithms; validate signature, issuer, audience, and expiry; enforce server-side authorization for every administrative action.

## References

- MITRE CWE: CWE-321 / CWE-347
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The report records that some administrative operations remained blocked. Do not describe this as unrestricted administrator control.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
