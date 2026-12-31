# References


## 1. OWASP testing standards and guidance

1. OWASP Web Security Testing Guide (WSTG)  
   https://owasp.org/www-project-web-security-testing-guide/

2. OWASP Web Security Testing Guide — GitHub repository  
   https://github.com/OWASP/wstg

3. OWASP Top 10  
   https://owasp.org/www-project-top-ten/

4. OWASP API Security Top 10  
   https://owasp.org/www-project-api-security/

5. OWASP Application Security Verification Standard (ASVS)  
   https://owasp.org/www-project-application-security-verification-standard/

6. OWASP Cheat Sheet Series  
   https://cheatsheetseries.owasp.org/

## 2. Authentication, passwords, and session management

7. OWASP Authentication Cheat Sheet  
   https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

8. OWASP Password Storage Cheat Sheet  
   https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

9. OWASP Forgot Password Cheat Sheet  
   https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html

10. OWASP Session Management Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

11. OWASP Multifactor Authentication Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html

## 3. Authorization and API security

12. OWASP Authorization Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

13. OWASP API1:2023 — Broken Object Level Authorization  
    https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/

14. OWASP API3:2023 — Broken Object Property Level Authorization  
    https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/

15. OWASP REST Security Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html

16. OWASP Mass Assignment Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html

## 4. Injection and input handling

17. OWASP SQL Injection Prevention Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

18. OWASP Cross Site Scripting Prevention Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

19. OWASP Input Validation Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html

## 5. JWT and cryptographic guidance

20. RFC 7519 — JSON Web Token (JWT)  
    https://www.rfc-editor.org/rfc/rfc7519

21. RFC 8725 — JSON Web Token Best Current Practices  
    https://www.rfc-editor.org/rfc/rfc8725

22. OWASP JSON Web Token for Java Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html

## 6. File upload and transport security

23. OWASP File Upload Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html

24. OWASP Transport Layer Security Cheat Sheet  
    https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html

## 7. Weakness classifications and risk scoring

25. MITRE CWE — Common Weakness Enumeration  
    https://cwe.mitre.org/

26. CWE-521 — Weak Password Requirements  
    https://cwe.mitre.org/data/definitions/521.html

27. CWE-79 — Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')  
    https://cwe.mitre.org/data/definitions/79.html

28. CWE-89 — Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection')  
    https://cwe.mitre.org/data/definitions/89.html

29. CWE-434 — Unrestricted Upload of File with Dangerous Type  
    https://cwe.mitre.org/data/definitions/434.html

30. FIRST — Common Vulnerability Scoring System (CVSS)  
    https://www.first.org/cvss/

31. FIRST — CVSS v4.0 Specification  
    https://www.first.org/cvss/v4.0/specification-document

## 8. Tool documentation

32. PortSwigger Burp Suite Documentation  
    https://portswigger.net/burp/documentation

33. Nmap Reference Guide  
    https://nmap.org/book/man.html

34. WhatWeb — GitHub repository  
    https://github.com/urbanadventurer/WhatWeb

35. Docker Documentation  
    https://docs.docker.com/

---

## Finding-to-reference mapping


| Finding(s) | Relevant guidance |
|---|---|
| VB-001 | CWE-521; OWASP Authentication and Password Storage Cheat Sheets |
| VB-002 | OWASP Forgot Password Cheat Sheet |
| VB-003 | OWASP WSTG — Identity Management and Authentication Testing |
| VB-004 | CWE-319; OWASP TLS Cheat Sheet |
| VB-005 | CWE-307; OWASP Authentication Cheat Sheet |
| VB-006, VB-007 | OWASP Authorization Cheat Sheet; OWASP API1:2023 |
| VB-008, VB-018, VB-019 | CWE-915; OWASP Mass Assignment Cheat Sheet; OWASP API3:2023 |
| VB-009, VB-010 | RFC 7519; RFC 8725; OWASP JWT guidance |
| VB-011 | CWE-89; OWASP SQL Injection Prevention Cheat Sheet |
| VB-012 | CWE-79; OWASP Cross Site Scripting Prevention Cheat Sheet |
| VB-013 | OWASP Session Management Cheat Sheet |
| VB-014 | OWASP API3:2023; OWASP REST Security Cheat Sheet |
| VB-015 | OWASP API1:2023; OWASP Authorization Cheat Sheet |
| VB-016 | OWASP Input Validation Cheat Sheet; CWE-20 (verify precise mapping) |
| VB-017 | CWE-362; review database uniqueness and transaction/concurrency controls |
| VB-020 | CWE-434; OWASP File Upload Cheat Sheet |
