# VulnBank Web Application Penetration Test — Report Summary

## Assessment overview

A hands-on web application security assessment was conducted against **VulnBank**, a banking-themed application deployed locally in a Docker-based laboratory environment. The assessment period recorded in the working report was **24–30 December 2026**.

| Item | Detail |
|---|---|
| Target | VulnBank |
| Target URL | `http://localhost:5000` |
| Environment | Local Docker laboratory |
| Assessment type | Web application security assessment / VAPT |
| Testing approach | Black-box / grey-box |
| Methodology reference | OWASP Web Security Testing Guide (WSTG) |
| Findings documented | 20 potential findings |
| CVSS | Not assessed in the source report |

## Executive summary

The assessment examined authentication, authorization, session management, API security, input handling, file upload functionality, and financial business logic. Testing activities included application reconnaissance, endpoint discovery, HTTP request and response inspection, manual testing, and controlled validation using designated laboratory accounts.

Twenty findings were documented in the working report. The recorded provisional severity distribution is:

| Severity | Count |
|---|---:|
| Critical | 5 |
| High | 9 |
| Medium | 5 |
| Low | 1 |
| Informational | 0 |
| **Total** | **20** |

The most significant demonstrated weaknesses concern privilege escalation through mass assignment, JWT forgery and account impersonation, SQL injection in the login workflow, and manipulation of account or virtual-card balances. Other findings concern unauthenticated or cross-account access to financial information, stored cross-site scripting, weak password and recovery controls, session invalidation, and file upload validation.

These results apply only to the tested local laboratory instance. They are not evidence that an externally deployed production banking system was compromised.

## Assessment coverage

The assessment covered the following areas:

- **Authentication:** registration, login, password policy, password recovery, and rate-limiting behavior.
- **Authorization:** account ownership checks, access to account information, privilege assignment, and virtual-card access.
- **Session management:** JWT handling and whether previously issued credentials remained usable after logout.
- **Injection:** SQL injection in login functionality and stored XSS in transaction descriptions.
- **API security:** response data exposure, object-level authorization, and property-level authorization.
- **Business logic:** negative transfer amounts, transaction reference generation, and client-controlled financial attributes.
- **File handling:** validation of files submitted through the profile-picture upload functionality.

## Highest-risk observations

1. **Mass assignment during registration (VB-008):** a client-supplied `is_admin` property reportedly resulted in creation of an administrator account.
2. **JWT forgery and account impersonation (VB-010):** a modified token signed with the weak HMAC secret reportedly enabled access to another account and use of money-transfer functionality.
3. **SQL injection in login (VB-011):** crafted username input reportedly bypassed authentication, including a test that reached the administrator account.
4. **Account balance manipulation during registration (VB-018):** a client-supplied `balance` property reportedly set the new account balance, and the value was usable in transactions.
5. **Virtual-card balance manipulation (VB-019):** a client-supplied `current_balance` property reportedly changed the virtual-card balance, which was then available for spending.

## Important limitations and validation notes

The following limitations were recorded in the working report:

- Testing was performed against a locally deployed Docker instance using designated laboratory accounts and test data.
- External infrastructure and third-party services were not assessed.
- Denial-of-service and high-volume load testing were excluded.
- Server-side execution of uploaded PHP files was **not demonstrated** (VB-020).
- The financial impact of duplicate transaction reference IDs (VB-017) was not established.
- CVSS scores and final severity classifications were not assessed and remain subject to review.

## Recommended remediation order

The source report assigns P1 priority to the critical and high findings, P2 to medium findings, and P3 to the low finding. A practical remediation sequence is:

1. Fix authentication bypass, token-signing, privilege-assignment, and financial balance manipulation weaknesses.
2. Enforce authentication and object-level authorization on every account and virtual-card operation.
3. Correct transaction validation and stored XSS handling.
4. Improve session revocation, password recovery, rate limiting, and transport security.
5. Review API response minimization, file upload validation, and lower-risk information disclosure.
6. Retest all fixes and perform regression testing across related endpoints.

## Tools and technologies recorded

| Tool / technology | Use |
|---|---|
| Kali Linux | Testing environment |
| Docker | Local lab deployment |
| Burp Suite | HTTP interception and manual request testing |
| Browser Developer Tools | Browser and client-side inspection |
| Nmap | Service discovery |
| OWASP ZAP | Supporting web assessment |
| cURL | HTTP request testing |
| Postman | API request testing |
| WhatWeb / jq | Reconnaissance and JSON analysis (used during project work) |

## Conclusion

The local VulnBank instance exhibited weaknesses across multiple security domains, including several issues with demonstrated effects on account access and financial data integrity. The assessment provided practical experience in reconnaissance, manual web and API testing, vulnerability validation, evidence collection, and security reporting.

All findings should be treated as laboratory observations. Severity labels are provisional until reviewed against exploitability, impact, environmental context, and (if used) a documented CVSS version and vector.

---

**Responsible-use notice:** This repository documents testing performed in an authorized, isolated local laboratory. Do not reproduce these tests against systems without explicit authorization.
