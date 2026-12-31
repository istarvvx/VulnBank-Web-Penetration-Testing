# VB-014 — Excessive Exposure of User Attributes in API Responses

| Field | Value |
|---|---|
| Finding ID | VB-014 |
| Severity (working report) | Medium |
| Weakness | CWE-201 / CWE-200 |
| Affected endpoint/component | `POST /login; GET /api/virtual-cards` |
| Primary test area | API security / Response data minimization |
| Status | Open in the working report |
| CVSS | Not assessed in the source report |

## Description

The report records that the login response included an `is_admin` property and the virtual-cards response included an internal user identifier. The report argues that these values may assist reconnaissance and exploitation of other weaknesses.

## Security impact

The demonstrated exposure is limited to these returned attributes. Their sensitivity and security impact depend on whether the client needs them and whether they reveal information not otherwise available. Do not overstate this as direct account compromise.

## Steps to reproduce

1. Authenticate with a controlled account. 2. Inspect the JSON response from `POST /login`. 3. Inspect the response from `GET /api/virtual-cards`. 4. Identify fields that are not required by the client workflow.

## Proof of concept / evidence

The report records `is_admin` and an internal user identifier in responses. Include a redacted response showing only the relevant field names and synthetic values.

**Suggested evidence location:** `Evidence/VB-014/`

Add only redacted screenshots or sanitized request/response samples from the authorized local lab. Never commit passwords, reset PINs, JWTs, signing secrets, session cookies, personal data, or reusable credentials.

## Remediation recommendations

Review response schemas; return only fields required by the client; avoid exposing internal authorization metadata unnecessarily; enforce authorization on the server regardless of client-visible fields.

## References

- MITRE CWE: CWE-201 / CWE-200
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (where API authorization or property-level access is relevant): https://owasp.org/www-project-api-security/

## Validation notes

**Reassess before publishing as a Medium finding.** If these attributes are expected and do not create a meaningful security impact, downgrade to informational or remove and retain as an observation.

---
**Scope note:** This finding relates only to the locally deployed VulnBank laboratory instance tested during this project. It is not a claim about any production banking system.
