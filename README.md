# Microfinance Platform Security Assessment & Hardening

**Internship Organization:** Ezitech  
**Intern:** Amaan Jahangir  
**Project Type:** Application Security Assessment and Linux Server Hardening  
**Environment:** Isolated VirtualBox Laboratory  
**Assessment Period:** November–December 2026

## Project Overview

This project involved assessing the security of a fictional microfinance platform in an isolated laboratory environment.

The assessment focused on authentication, session management, authorization, SQL injection, cookie security, and Linux server hardening.

The project also involved implementing selected security fixes, retesting the affected functionality, and documenting the results for developer handover.

## Objectives

- Assess authentication and session management.
- Identify authorization weaknesses.
- Test for SQL injection vulnerabilities.
- Evaluate session logout and cookie security.
- Review Linux SSH configuration and server hardening.
- Implement selected application-level security improvements.
- Document findings, remediation, and retesting evidence.

## Tasks Completed

### Task 1 – Assessment Scope and Authorization

Documented the project scope, testing boundaries, authorization, and laboratory environment.

**Documentation:**
- `docs/scope-and-authorization.md`

### Task 2 – Linux Server Hardening

Reviewed Linux server security configuration and documented recommended hardening measures, including SSH security and access restrictions.

**Documentation:**
- `docs/linux-hardening-report.md`
- `docs/secure-server-hardening-checklist.md`

**Note:** Final verification that SSH password authentication is disabled remains pending.

### Task 3 – Authentication and Session Security

Reviewed authentication and session management behavior, identified security weaknesses, and documented the findings and recommendations.

**Documentation:**
- `docs/authentication-session-report.md`

### Task 4 – Authorization and Input Handling

Assessed access control and input handling, including IDOR and SQL injection testing.

**Documentation:**
- `docs/authorization-input-handling-report.md`

### Task 5 – Remediation and Retesting

Implemented and locally retested selected application-level security fixes.

**SQL Injection**
- Replaced unsafe query construction with parameterized SQL.
- Confirmed that a crafted SQL injection payload was rejected.
- Confirmed that valid demonstration credentials continued to work.

**IDOR**
- Added borrower ownership checks.
- Confirmed that unauthorized access returned HTTP 403.
- Confirmed that users could access their own borrower records.

**Session Logout Replay**
- Added server-side session-token validation and revocation.
- Confirmed that a previously captured session request was rejected after logout.

**Cookie Security**
- Configured and verified HttpOnly.
- Configured and verified SameSite=Lax.
- Secure over HTTPS remains pending.

**Evidence directory:**

`evidence/Task5/`

## Repository Structure

```text
microfinance-platform-security-assessment/
│
├── docs/
│   ├── scope-and-authorization.md
│   ├── authentication-session-report.md
│   ├── authorization-input-handling-report.md
│   ├── linux-hardening-report.md
│   ├── secure-server-hardening-checklist.md
│   ├── final-security-assessment-report.md
│   └── developer-handover.md
│
├── evidence/
│   └── Task5/
│       ├── sqli-fix-blocked.png
│       ├── sqli-fix-valid-login.png
│       ├── idor-fix-forbidden.png
│       ├── idor-fix-own-record.png
│       ├── session-fix-old-cookie-rejected.png
│       └── cookie-samesite-lax.png
│
└── README.md
```

The application source code and other project files are maintained in the repository alongside the documentation.

## Tools and Technologies

- Python
- Flask
- SQLite
- Ubuntu Linux
- VirtualBox
- Burp Suite
- Git and GitHub
- SSH

## Important Limitations

The project was conducted in an isolated educational laboratory and does not represent a production penetration test.

The following work remains before production deployment:

1. Enable HTTPS and verify the Secure cookie attribute.
2. Replace the in-memory session-token dictionary with persistent server-side session storage.
3. Verify that SSH password authentication is disabled.
4. Review password storage and ensure secure password hashing.
5. Perform broader regression and security testing.

## Final Deliverables

- Assessment scope and authorization documentation.
- Authentication and session security report.
- Authorization and input-handling report.
- Linux server hardening report.
- Secure server hardening checklist.
- Final security assessment report.
- Developer handover document.
- Task 5 remediation and retesting screenshots.

## Conclusion

This internship project provided practical experience in application security testing, authentication and authorization assessment, SQL injection testing, session management, Linux hardening, and security remediation.

The project also demonstrated the importance of documenting vulnerabilities, implementing appropriate fixes, retesting changes, and communicating remaining security requirements to developers.

---

**Prepared by:** Amaan Jahangir  
**Organization:** Ezitech