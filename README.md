# VulnBank – Web Application Penetration Testing

A hands-on Web Application Penetration Testing project conducted against VulnBank, an intentionally vulnerable banking application deployed in a controlled local lab environment.

The project focuses on identifying, validating, documenting, and assessing web application security vulnerabilities through manual testing, API security testing, authentication and authorization testing, and business logic assessment.

## Project Overview

| Attribute | Details |
|---|---|
| Project Type | Web Application Penetration Testing |
| Target Application | VulnBank |
| Assessment Type | Black-box / Hands-on Security Assessment |
| Environment | Local Docker-based lab |
| Target URL | `http://127.0.0.1:5000` |
| Application Technology | Python / Werkzeug |
| Testing Platform | Kali Linux |
| Status | Completed |
| Findings Documented | 20 |

## Objectives

The primary objectives of this assessment were to:

- Identify security vulnerabilities in the target web application.
- Evaluate authentication and session management mechanisms.
- Test authorization controls and access restrictions.
- Assess API security and potential data exposure.
- Identify injection vulnerabilities.
- Evaluate business logic and transaction-handling mechanisms.
- Test file upload functionality.
- Document findings with supporting evidence.
- Provide remediation recommendations for identified vulnerabilities.

## Scope of Assessment

The assessment covered the following security testing areas:

| Test Category | Description |
|---|---|
| Authentication | Login security, password policies, password reset functionality |
| Authorization | Access control, privilege escalation, unauthorized resource access |
| Session Management | JWT security, session handling, logout behavior |
| Injection Testing | SQL Injection and Cross-Site Scripting |
| API Security | API authentication, authorization, and data exposure |
| Business Logic | Financial transactions, balance manipulation, and transaction handling |
| File Upload | File upload validation and security controls |

Testing was limited to the locally deployed VulnBank application.

## Tools & Technologies

The following tools and technologies were used during the assessment:

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Testing environment |
| Burp Suite | HTTP interception, request manipulation, and testing |
| Nmap | Network and service discovery |
| WhatWeb | Web technology fingerprinting |
| cURL | HTTP request testing |
| jq | JSON response analysis |
| Docker | Local application deployment |
| Browser Developer Tools | Client-side inspection and debugging |

Manual testing and request manipulation were used alongside supporting tools to validate vulnerabilities.

## Vulnerabilities Identified

A total of **20 findings** were documented during the assessment.

The identified vulnerability classes included:

- Weak Password Policy
- Password Reset Information Disclosure
- Username Enumeration
- Cleartext Transmission of Credentials
- Insufficient Rate Limiting
- Unauthenticated Access to Account Information
- Insecure Direct Object Reference (IDOR) / Broken Object Level Authorization (BOLA)
- Mass Assignment
- JWT Weak Signing Secret
- JWT Forgery
- SQL Injection
- Stored Cross-Site Scripting (XSS)
- Improper Session Invalidation
- Excessive Data Exposure
- Unauthorized Virtual Card Modification
- Business Logic Flaws
- Race Condition Testing
- Unauthorized Balance Manipulation
- Unrestricted File Upload


## Methodology

The assessment followed a structured penetration testing workflow inspired by OWASP testing guidance.

1. **Information Gathering**
   - Application and technology fingerprinting.
   - Endpoint and API discovery.
   - HTTP response and header inspection.

2. **Authentication Testing**
   - Login and registration testing.
   - Password policy assessment.
   - Password reset functionality testing.
   - Rate-limiting checks.

3. **Authorization Testing**
   - Access control verification.
   - Cross-account resource access testing.
   - Privilege escalation testing.
   - IDOR/BOLA assessment.

4. **Session Management Testing**
   - JWT inspection.
   - Token manipulation.
   - Logout and session invalidation testing.

5. **Injection Testing**
   - SQL Injection testing.
   - Stored XSS testing.

6. **API Security Testing**
   - API endpoint assessment.
   - Request and response manipulation.
   - Sensitive information exposure checks.

7. **Business Logic Testing**
   - Transaction manipulation.
   - Balance modification testing.
   - Input validation and concurrent request testing.

8. **File Upload Testing**
   - File upload validation.
   - Uploaded file accessibility and behavior assessment.

9. **Reporting**
   - Evidence collection.
   - Vulnerability classification.
   - Risk assessment.
   - Remediation recommendations.

## Project Deliverables

The repository is intended to contain:

- Professional penetration testing report.
- Vulnerability descriptions and technical analysis.
- Proof-of-concept evidence.
- Screenshots of relevant testing activities.
- Remediation recommendations.
- References to relevant security standards and documentation.

## Standards & References

The assessment references security guidance and vulnerability classifications from:

- OWASP Web Security Testing Guide (WSTG)
- OWASP Top 10
- OWASP API Security Top 10
- OWASP Application Security Verification Standard (ASVS)
- MITRE Common Weakness Enumeration (CWE)
- Common Vulnerability Scoring System (CVSS)

## Disclaimer

This project was conducted strictly for educational purposes in a controlled, locally deployed lab environment.

VulnBank was used as an intentionally vulnerable application for learning and security testing.

No real banking systems, financial institutions, or third-party production applications were targeted.

The techniques and findings documented in this repository must only be used in environments where explicit authorization has been granted.

## Connect With Me

I'm continuously learning and exploring different areas of cybersecurity, with a particular interest in Vulnerability Assessment and Penetration Testing (VAPT), Offensive Security, and Network Security.

- **GitHub:** [istarvvx](https://github.com/istarvvx)
- **LinkedIn:** [Aryan](https://linkedin.com/in/aryan-bhoir)

This project demonstrates practical exposure to web application penetration testing, API security assessment, vulnerability analysis, and professional security reporting.
