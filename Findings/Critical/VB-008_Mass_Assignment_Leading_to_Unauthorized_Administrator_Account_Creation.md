# VB-008 — Mass Assignment Leading to Unauthorized Administrator Account Creation

| Field | Value |
|---|---|
| Finding ID | VB-008 |
| Severity (working report) | Critical |
| Weakness | CWE-915 / CWE-269 |
| Affected endpoint/component | `POST /register` |
| Primary test area | Authorization / Privilege management |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The registration request accepted a client-supplied `is_admin: true` property. The report records that the resulting account was created with administrator privileges, demonstrating that a client-controlled property influenced a privileged account attribute.

## Security impact

An unauthenticated registrant may be able to create an administrator account and access privileged application functionality. The actual reach of administrative operations should be described only to the extent tested.

## Steps to reproduce

1. Capture a normal registration request in the local lab. 2. Add `is_admin: true` to the request body. 3. Submit the request. 4. Log in with the newly created controlled account. 5. Verify the role and accessible administrative functions.

## Proof of concept / evidence

The report records creation of an administrator account through the additional property. Redact credentials and tokens in evidence.

**Suggested evidence location:** `Evidence/VB-008/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Use explicit server-side allowlists for registration fields; never accept role, privilege, balance, or permission properties from public registration requests; enforce authorization on every privileged operation; add regression tests.

## References

- MITRE CWE: CWE-915 / CWE-269
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

Related client-controlled financial properties are documented separately in VB-018 and VB-019.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
