# VB-003 — Username Enumeration Through Registration Endpoint

| Field | Value |
|---|---|
| Finding ID | VB-003 |
| Severity (working report) | Low |
| Weakness | CWE-204 |
| Affected endpoint/component | `POST /register` |
| Primary test area | Authentication / Registration |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The working report describes distinguishable registration responses when an already-registered username and a new username are submitted. This could disclose whether an account exists. The report itself notes that the exact messages, status codes, and response differences should be recorded as evidence.

## Security impact

If confirmed, username disclosure could support targeted password guessing, credential stuffing, or social engineering. The impact is limited if usernames are not sensitive or other controls mitigate account attacks.

## Steps to reproduce

1. Submit a registration request with a known existing test username. 2. Record status, response body, and headers. 3. Repeat with a new unused test username. 4. Compare the responses for a repeatable, meaningful difference.

## Proof of concept / evidence

**Validation required before publication.** Add paired redacted response screenshots and record exact differences. If both responses are effectively indistinguishable, remove or downgrade this finding.

**Suggested evidence location:** `Evidence/VB-003/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Use consistent response messages and status behavior where practical; avoid unnecessary account-existence disclosure; rate-limit registration attempts; review login and recovery flows for similar discrepancies.

## References

- MITRE CWE: CWE-204
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

The report's evidence description is incomplete. Treat this finding as provisional until the response difference is independently reproduced.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
