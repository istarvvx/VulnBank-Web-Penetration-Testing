# VB-019 — Unauthorized Virtual Card Balance Manipulation

| Field | Value |
|---|---|
| Finding ID | VB-019 |
| Severity (working report) | Critical |
| Weakness | CWE-915 / CWE-1284 |
| Affected endpoint/component | ``/api/virtual-cards/<card_id>/update-limit`` |
| Primary test area | Business logic / API property-level authorization |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The virtual-card update endpoint accepted a client-supplied `current_balance` property. The report records that the virtual-card balance changed to the supplied value and was subsequently available for spending through the lab functionality.

## Security impact

An attacker may create unauthorized spending capacity by changing a financial property that should be controlled by trusted server-side transaction logic.

## Steps to reproduce

1. Authenticate using a controlled test account. 2. Identify a virtual card belonging to that account. 3. Capture the update-limit request. 4. Add a `current_balance` property with a test value. 5. Submit and verify the updated balance. 6. Confirm spendability only with a controlled test operation.

## Proof of concept / evidence

The report records the balance update and subsequent spendability. Redact card identifiers and account details.

**Suggested evidence location:** `Evidence/VB-019/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Separate spending-limit updates from balance management; allowlist permitted fields; never accept client-controlled balance values; perform balance changes through authorized ledger workflows; enforce object- and property-level authorization; log all financial changes.

## References

- MITRE CWE: CWE-915 / CWE-1284
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

VB-015 concerns cross-account card limit authorization and data disclosure. VB-019 concerns client-controlled balance modification.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
