# Developer Handover
## Microfinance Platform Security Assessment & Hardening

**Client:** Ezitech  
**Prepared by:** Amaan Jahangir  
**Project:** Microfinance Platform Security Assessment & Hardening  
**Environment:** Isolated VirtualBox laboratory  
**Date:** November–December 2026

---

## 1. Purpose

This document provides developers with the security findings, implemented remediation, retesting results, and recommended next steps from the microfinance platform security assessment.

The assessment covered authentication, session management, authorization, SQL injection, cookie security attributes, and Linux server hardening.

The application fixes described below were implemented and tested in the local Flask demonstration application. They should not automatically be considered production-ready.

## 2. Application Findings and Remediation

### F-01: Session Management and Logout Replay

**Issue:**

A previously authenticated session request could potentially be reused after logout if the server did not properly invalidate the session.

**Remediation implemented:**

- Generate a session token after successful login.
- Store the active token on the server.
- Validate the token on protected routes.
- Revoke the active token during logout.
- Clear the browser session after logout.

**Retest result:**

A captured authenticated request was replayed before logout and worked. After logout, replaying the old request returned the login page rather than granting access.

**Status:** <badge color="success">Passed locally</badge>

**Evidence:**

`evidence/Task5/session-fix-old-cookie-rejected.png`

**Developer recommendations:**

- Replace the in-memory session-token dictionary with persistent server-side session storage.
- Implement appropriate session expiration.
- Support safe handling of multiple sessions where required.
- Ensure session identifiers are regenerated after authentication.
- Revoke sessions when users log out or when security events require it.

**Important limitation:**

The current token store uses an in-memory Python dictionary. Application restarts clear the stored tokens, so this implementation is suitable only for the demonstration environment.

### F-02: Cookie Security Attributes

**Issue:**

Session cookies require appropriate security attributes to reduce exposure and misuse.

**Remediation implemented:**

The Flask application was configured with:

```python
app.config.update(
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    SESSION_COOKIE_SECURE=False,
)
```

**Retest result:**

- HttpOnly: Configured and verified.
- SameSite=Lax: Configured and verified.
- Secure: Not verified over HTTPS; disabled during local HTTP testing.

**Status:** <badge color="warning">Partially verified</badge>

**Evidence:**

`evidence/Task5/cookie-samesite-lax.png`

**Developer recommendations:**

For production deployment:

1. Configure HTTPS.
2. Enable the Secure cookie attribute.
3. Verify that cookies are sent only over HTTPS.
4. Retest HttpOnly and SameSite behavior.
5. Review cookie expiration and session lifecycle settings.

The Secure setting should be enabled for production:

```python
SESSION_COOKIE_SECURE = True
```

### F-03: Insecure Direct Object Reference (IDOR)

**Issue:**

A user could potentially attempt to access another borrower's record by changing the borrower identifier in the URL.

**Remediation implemented:**

An ownership check was added to the borrower detail route.

The demonstration ownership mapping is:

```python
owners = {
    "admin": "BR-1001",
    "testuser": "BR-1002"
}
```

The application checks the logged-in username against the requested borrower record and denies access when the record does not belong to that user.

**Retest result:**

- `testuser` requesting `/borrower/BR-1001` received a Forbidden (403) response.
- `testuser` requesting `/borrower/BR-1002` could access their own record.

**Status:** <badge color="success">Passed locally</badge>

**Evidence:**

- `evidence/Task5/idor-fix-forbidden.png`
- `evidence/Task5/idor-fix-own-record.png`

**Developer recommendations:**

- Perform ownership checks on every protected endpoint.
- Retrieve ownership information from trusted database records.
- Do not rely on hardcoded username-to-record mappings in production.
- Apply role-based access control where appropriate.
- Return suitable authorization errors when access is denied.

### F-04: SQL Injection

**Issue:**

Unsafe SQL query construction can allow user input to alter the intended database query.

**Remediation implemented:**

The vulnerable query was replaced with a parameterized query:

```python
query = "SELECT * FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (username, password))
```

**Retest result:**

- The crafted password payload `' OR '1'='1` was rejected.
- The application displayed an invalid username or password message.
- Valid demonstration credentials (`admin` / `demo123`) continued to work.

**Status:** <badge color="success">Passed locally</badge>

**Evidence:**

- `evidence/Task5/sqli-fix-blocked.png`
- `evidence/Task5/sqli-fix-valid-login.png`

**Developer recommendations:**

- Use parameterized queries throughout the application.
- Avoid SQL query construction through string concatenation.
- Review all database operations for unsafe input handling.
- Store passwords using a suitable password-hashing algorithm.
- Apply least-privilege permissions to database accounts.

## 3. Remediation and Retesting Summary

| Finding | Fix implemented | Retest status | Evidence |
|---|---|---|---|
| F-01: Session logout replay | Server-side token validation and revocation | Passed locally | `evidence/Task5/session-fix-old-cookie-rejected.png` |
| F-02: Cookie attributes | HttpOnly and SameSite=Lax verified; Secure over HTTPS pending | Partially verified | `evidence/Task5/cookie-samesite-lax.png` |
| F-03: IDOR | Borrower ownership check | Passed locally | `evidence/Task5/idor-fix-forbidden.png`, `evidence/Task5/idor-fix-own-record.png` |
| F-04: SQL injection | Parameterized SQL query | Passed locally | `evidence/Task5/sqli-fix-blocked.png`, `evidence/Task5/sqli-fix-valid-login.png` |

These results represent local retesting of the demonstration application. They do not establish that all production security requirements have been met.

## 4. Linux Server Hardening

Linux server hardening was also reviewed and documented during the assessment.

### SSH configuration

The intended secure SSH configuration is:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

During the earlier configuration review, `PasswordAuthentication yes` was observed. Therefore, password-based SSH authentication must be disabled and verified before the server can be described as using key-only SSH authentication.

### Additional recommendations

- Disable direct root SSH login.
- Use SSH key-based authentication.
- Disable password authentication after confirming key-based access works.
- Keep the operating system and installed packages updated.
- Configure firewall rules to allow only necessary traffic.
- Remove unnecessary services.
- Apply appropriate file permissions.
- Monitor authentication logs.
- Maintain secure backups.
- Review server configuration regularly.

**Supporting documentation:**

- `docs/linux-hardening-report.md`
- `docs/secure-server-hardening-checklist.md`

## 5. Developer Action Items

The following tasks should be completed before production deployment.

| Priority | Action | Reason |
|---|---|---|
| High | Replace in-memory session storage | Improve session persistence and management |
| High | Enable HTTPS and Secure cookies | Protect session cookies in transit |
| High | Verify SSH password authentication is disabled | Reduce remote authentication exposure |
| High | Use secure password hashing | Protect stored user credentials |
| High | Enforce database-backed ownership checks | Prevent unauthorized record access |
| Medium | Review all database queries | Prevent SQL injection in other endpoints |
| Medium | Implement session expiration | Reduce the risk of session misuse |
| Medium | Perform regression testing | Confirm fixes do not break normal functionality |
| Medium | Review logs and monitoring | Improve detection of suspicious activity |

## 6. Retesting Recommendations

After completing the remaining development work, perform the following checks:

1. Test valid and invalid login attempts.
2. Verify that session identifiers change after authentication.
3. Confirm that logout invalidates the session.
4. Attempt to reuse an old session after logout.
5. Verify cookie attributes over HTTPS.
6. Attempt to access another user's borrower record.
7. Confirm that users can still access their own records.
8. Test SQL injection payloads against all relevant input fields.
9. Confirm valid application functionality still works.
10. Verify SSH key-based access and disabled password authentication.

Record the results and save supporting screenshots or logs.

## 7. Evidence and Project Documentation

The project repository contains the assessment reports, hardening documentation, and supporting evidence.

Important files include:

- `docs/final-security-assessment-report.md`
- `docs/authentication-session-report.md`
- `docs/authorization-input-handling-report.md`
- `docs/linux-hardening-report.md`
- `docs/scope-and-authorization.md`
- `docs/secure-server-hardening-checklist.md`
- `README.md`

Task 5 remediation screenshots are stored in:

`evidence/Task5/`

## 8. Final Handover Status

The application-level fixes for SQL injection, IDOR, and session logout replay have been implemented and passed their documented local retests.

Cookie security attributes have been partially verified. HttpOnly and SameSite=Lax were confirmed, while Secure over HTTPS remains pending.

The in-memory session-token implementation must be replaced before production use. SSH password authentication also requires final verification.

The project is therefore handed over with documented remediation work, local retesting evidence, and clearly identified remaining actions.

---

**Prepared by:** Amaan Jahangir  
**Organization:** Ezitech  
**Project:** Microfinance Platform Security Assessment & Hardening