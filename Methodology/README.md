# Testing Methodology

## Overview

The VulnBank assessment used a structured, manual-first web application testing approach informed by the OWASP Web Security Testing Guide (WSTG), OWASP Top 10, and OWASP API Security guidance. Supporting tools were used for discovery, traffic inspection, and request manipulation. Tool output alone was not treated as proof of a vulnerability; findings were documented where behavior could be reproduced or observed in the local lab.

## Assessment workflow

### 1. Information gathering and reconnaissance

- Confirm that the local application was available.
- Identify exposed services and the web technology stack.
- Review HTTP response headers, redirects, cookies, and application behavior.
- Identify accessible application routes and API endpoints.
- Inspect available API documentation and schemas where exposed.

### 2. Authentication testing

- Review registration and login behavior.
- Test password policy enforcement.
- Compare responses for valid and invalid authentication inputs.
- Review password-recovery workflows and response content.
- Conduct limited, controlled checks for rate limiting.

### 3. Authorization testing

- Test whether sensitive endpoints require authentication.
- Compare access using separate controlled test accounts.
- Modify object identifiers to test ownership enforcement.
- Check whether client-controlled role or privilege attributes are accepted.
- Verify authorization on both read and update operations.

### 4. Session management and JWT testing

- Inspect token structure and claims.
- Review token validation behavior in the controlled lab.
- Test whether modified claims are accepted.
- Check whether previously issued credentials remain usable after logout.
- Do not include signing secrets, live JWTs, or session cookies in public evidence.

### 5. Injection testing

- Test input handling in authentication and other relevant workflows.
- Assess whether SQL-special characters or crafted input alter query behavior.
- Test user-controlled content in transaction descriptions for stored script execution.
- Use harmless proof-of-concept payloads and controlled accounts.

### 6. API security testing

- Review API routes, methods, parameters, and response structures.
- Inspect whether responses expose unnecessary attributes.
- Test authentication, object-level authorization, and property-level authorization.
- Verify server-side enforcement rather than relying on client-side controls.

### 7. Business logic testing

- Review transaction amount validation.
- Test boundary and invalid values using synthetic accounts.
- Check whether client-supplied financial properties affect server-side balances.
- Conduct limited concurrency testing and record only observed behavior.
- Do not claim financial impact unless it was demonstrated.

### 8. File upload testing

- Review accepted file types and upload responses.
- Check whether unsupported file types are accepted.
- Inspect how uploaded files are stored and served.
- Distinguish file acceptance from server-side execution; do not claim code execution unless it is directly verified.

### 9. Analysis and reporting

For each finding, record:

- Unique finding ID and title.
- Affected endpoint or component.
- Severity label and weakness classification.
- Description and demonstrated impact.
- Reproduction steps and proof-of-concept evidence.
- Remediation recommendations.
- Validation limitations and relevant references.

## Severity and scoring

The working report uses qualitative severity labels. CVSS scores and vectors were not assessed in the source report.

## Evidence handling

- Capture only evidence necessary to support the finding.
- Use synthetic test accounts and data.
- Redact passwords, reset PINs, JWTs, signing secrets, cookies, account/card identifiers, and personal information.
- Store evidence in folders named by finding ID.
- Ensure screenshots support the stated result and do not imply untested impact.

## Methodology references

See [`../References/References.md`](../References/References.md) for the standards, testing guides, weakness classifications, and technical documentation used as references.
