# Assessment Scope

## Target

| Item | Detail |
|---|---|
| Application | VulnBank |
| Target URL | `http://localhost:5000` |
| Deployment | Local Docker-based laboratory |
| Platform | Kali Linux |
| Assessment type | Web application penetration testing |
| Assessment window | 24–30 December 2026 (as recorded in the working report) |

## In-scope areas

- Application reconnaissance and technology fingerprinting.
- Authentication, registration, and password-recovery workflows.
- Authorization and access-control enforcement.
- Session and JWT handling.
- API endpoint behavior and response data exposure.
- Injection testing, including SQL injection and stored XSS.
- Business-logic and transaction validation.
- Profile-picture file-upload validation.

## Out of scope and limitations

- Any external or production banking system.
- Third-party infrastructure or services not part of the local lab.
- Denial-of-service, destructive testing, and high-volume load testing.
- Testing beyond the local VulnBank instance unless separately authorized.

## Rules of engagement

All tests were intended to be performed against the locally deployed, intentionally vulnerable application using controlled test accounts and synthetic data. Avoid destructive actions and do not test systems without explicit authorization.

