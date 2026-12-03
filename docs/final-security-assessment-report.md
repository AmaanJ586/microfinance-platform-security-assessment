# Security Assessment Report
## Microfinance Platform Security Assessment & Hardening

**Client:** Ezitech  
**Assessor:** Amaan Jahangir  
**Assessment type:** Application security assessment and Linux server hardening  
**Assessment environment:** Isolated VirtualBox lab  
**Assessment date:** November–December 2026  
**Report status:** Final assessment findings with remediation implemented and locally retested; HTTPS cookie verification and production hardening remain pending.

---

## 1. Executive Summary

A security assessment was conducted against a fictional microfinance platform in an isolated VirtualBox laboratory environment. The assessment focused on identifying application-level security weaknesses, reviewing authentication and session management, testing authorization controls, evaluating input handling, and documenting Linux server hardening measures.

The assessment identified security weaknesses involving session management, cookie security attributes, insecure direct object references (IDOR), and SQL injection.

Remediation was subsequently implemented in the local Flask demonstration application. Retesting confirmed that:

- The SQL injection test payload was rejected, while valid demonstration credentials continued to work.
- An authenticated test user was prevented from accessing another borrower's record.
- A previously captured session request was rejected after logout.
- The HttpOnly and SameSite=Lax cookie attributes were verified.

Some limitations remain. The Secure cookie attribute has not been verified over HTTPS, and the demonstration application's active session-token store is held in memory. The session implementation therefore requires further work before production use.

This report documents the assessment findings, remediation work, retesting results, evidence, and remaining recommendations.

## 2. Assessment Objectives

The objectives of this assessment were to:

1. Review authentication and session management controls.
2. Identify weaknesses in authorization and access control.
3. Test application input handling for SQL injection.
4. Assess whether users could access records belonging to other users.
5. Review session behavior after logout.
6. Review cookie security attributes.
7. Assess and document Linux server hardening measures.
8. Provide practical remediation recommendations and supporting evidence.

## 3. Scope and Assessment Environment

### 3.1 In-scope components

The assessment covered:

- The fictional microfinance Flask web application.
- User authentication and login functionality.
- Session creation, validation, and logout behavior.
- Borrower record access and authorization.
- SQL query handling.
- Browser cookie security attributes.
- Linux server security configuration and hardening documentation.

### 3.2 Environment

Testing was performed in an isolated VirtualBox laboratory environment. The Flask application was used as a demonstration target, and Burp Suite was used to inspect and replay HTTP requests during testing.

The assessment was performed for educational and authorized internship purposes.

### 3.3 Scope limitations

The assessment was limited to the laboratory application and virtual machine environment. It was not a penetration test of a live financial institution or production microfinance system.

The results should not be interpreted as proof that every possible vulnerability has been identified.

## 4. Methodology

The assessment followed a structured security testing process:

1. Reviewed the application and assessment scope.
2. Inspected authentication and session-related behavior.
3. Examined HTTP requests and responses using Burp Suite.
4. Tested authorization by attempting to access borrower records using different user accounts.
5. Tested input handling using controlled SQL injection payloads.
6. Reviewed session behavior before and after logout.
7. Inspected cookie attributes in HTTP responses.
8. Reviewed Linux server hardening configuration.
9. Implemented selected application-level fixes.
10. Retested the affected functionality and documented the results.

All testing was performed within the authorized laboratory environment.

## 5. Assessment Findings

### 5.1 F-01: Session Management and Logout Replay

**Area:** Authentication and session management  
**Risk:** Unauthorized reuse of an authenticated session

**Observation:**

Session handling was assessed to determine whether a previously authenticated session could still be used after logout.

A captured authenticated request was replayed using Burp Suite. The test demonstrated that session invalidation needed to be enforced on the server side rather than relying only on clearing the browser session.

**Potential impact:**

If an authenticated session remains valid after logout, someone who obtains the session cookie may be able to reuse it and access protected application functionality.

**Remediation implemented:**

The Flask demonstration application was updated to:

- Generate a session token after successful login.
- Store the active token on the server.
- Validate the token when accessing protected routes.
- Revoke the active token during logout.
- Clear the browser session during logout.

**Retesting result:**

The previously captured authenticated request worked before logout. After logout, replaying the old request no longer provided access to the protected profile and returned the login page.

**Status:** Local retest passed.

**Remaining limitation:**

The current active session-token store uses an in-memory Python dictionary. This is suitable only for the local demonstration. Application restarts clear the stored tokens, and the implementation does not provide robust multi-session management.

A production system should use persistent server-side session storage with appropriate expiration, revocation, and session lifecycle controls.

### 5.2 F-02: Cookie Security Attributes

**Area:** Browser session security  
**Risk:** Session cookie exposure and misuse

**Observation:**

The session cookie configuration was reviewed to determine whether appropriate security attributes were being applied.

The relevant attributes are:

- **HttpOnly:** Prevents JavaScript from reading the session cookie.
- **SameSite:** Helps reduce cross-site request forgery risks by controlling when cookies are sent with cross-site requests.
- **Secure:** Restricts cookie transmission to HTTPS connections.

**Remediation implemented:**

The Flask application was configured to use:

```python
app.config.update(
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    SESSION_COOKIE_SECURE=False,
)
```

The Secure attribute was disabled during local HTTP testing because the demonstration application was not running over HTTPS.

**Retesting result:**

- HttpOnly: Configured and verified.
- SameSite=Lax: Configured and verified.
- Secure: Not verified over HTTPS; disabled for local HTTP testing.

**Status:** Partially verified.

**Recommendation:**

For production deployment, configure HTTPS and enable:

```python
SESSION_COOKIE_SECURE = True
```

The Secure attribute should then be verified through an HTTPS response.

### 5.3 F-03: Insecure Direct Object Reference (IDOR)

**Area:** Authorization and access control  
**Risk:** Unauthorized access to another user's borrower record

**Observation:**

The borrower detail functionality was assessed to determine whether a logged-in user could access another borrower's information by changing the borrower identifier in the URL.

An authorization weakness could allow one authenticated user to access records belonging to another user.

**Potential impact:**

Unauthorized access to borrower records could expose sensitive financial or personal information.

**Remediation implemented:**

An ownership check was added to the borrower detail route. The application compares the authenticated username with the borrower identifier that the user is permitted to access.

The demonstration ownership mapping is:

```python
owners = {
    "admin": "BR-1001",
    "testuser": "BR-1002"
}
```

The application checks the authenticated user and denies access when the requested borrower record does not belong to that user.

**Retesting result:**

- The `testuser` account attempting to access `/borrower/BR-1001` received a Forbidden (403) response.
- The same account accessing its own `/borrower/BR-1002` record was allowed.

**Status:** Local retest passed.

**Recommendation:**

In a production application, ownership should be checked against trusted database records and enforced on every request. Access-control checks should not rely on hardcoded demonstration mappings.

### 5.4 F-04: SQL Injection

**Area:** Input handling and database queries  
**Risk:** Unauthorized database access or manipulation

**Observation:**

The login functionality was reviewed for unsafe SQL query construction.

Building SQL statements by directly concatenating user input can allow an attacker to alter the intended query.

**Potential impact:**

Successful SQL injection could allow unauthorized authentication, access to sensitive records, or manipulation of database information, depending on database permissions and application design.

**Remediation implemented:**

The vulnerable query construction was replaced with a parameterized SQL query:

```python
query = "SELECT * FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (username, password))
```

This ensures that the supplied values are passed as parameters rather than being interpreted as SQL query instructions.

**Retesting result:**

- A crafted password payload (`' OR '1'='1`) was rejected with an invalid username or password message.
- The valid demonstration credentials (`admin` / `demo123`) continued to authenticate successfully.

**Status:** Local retest passed.

**Recommendation:**

Use parameterized queries consistently throughout the application. Production authentication should also store passwords using a suitable password-hashing algorithm rather than plaintext passwords.

## 6. Linux Server Hardening

Linux server hardening was included as part of the internship assessment.

The work covered reviewing SSH configuration and documenting security measures intended to reduce unnecessary access and improve server security.

### 6.1 SSH configuration

SSH security settings reviewed included:

- Root login restrictions.
- Public-key authentication.
- Password authentication.
- Access through SSH keys.

The intended secure configuration is:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

**Verification limitation:**

During the earlier SSH configuration review, `PasswordAuthentication yes` was observed. Therefore, password-based SSH authentication should not be reported as successfully disabled unless the final configuration is changed and verified.

The final server configuration should be checked and tested before claiming that SSH is restricted to key-based authentication.

### 6.2 Hardening recommendations

The following measures are recommended:

- Disable direct root SSH login.
- Use SSH key-based authentication.
- Disable password-based SSH authentication after confirming key-based access works.
- Keep the operating system and installed packages updated.
- Remove or disable unnecessary services.
- Apply firewall rules that allow only required traffic.
- Use appropriate file permissions.
- Monitor authentication logs.
- Maintain secure backups.
- Review SSH and firewall configurations regularly.

The Linux hardening report and checklist provide supporting documentation for this part of the assessment.

## 7. Remediation and Retesting Status

The following table summarizes the application-level remediation work completed during Task 5.

| Finding | Remediation | Local retest result |
|---|---|---|
| F-01: Session logout replay | Server-side session-token validation and revocation added | Passed |
| F-02: Cookie attributes | HttpOnly and SameSite=Lax verified; Secure over HTTPS pending | Partially verified |
| F-03: IDOR | Borrower ownership check added | Passed |
| F-04: SQL injection | Parameterized SQL query implemented | Passed |

### 7.1 Retesting limitations

The results represent local testing of the demonstration application. They do not establish that the application is production-ready.

The following work remains:

1. Enable and verify Secure cookies over HTTPS.
2. Replace the in-memory session-token dictionary with persistent server-side session management.
3. Verify SSH password authentication is disabled in the final server configuration.
4. Perform broader regression testing after remediation.
5. Review database password storage and other production authentication controls.

## 8. Evidence Index

Evidence is organized in the project repository.

### 8.1 Previous assessment evidence

The earlier assessment evidence and reports are organized under the relevant Task folders.

The documentation includes:

- Authentication and session assessment.
- Authorization and input-handling assessment.
- Linux hardening assessment.
- Scope and authorization documentation.
- Secure server hardening checklist.

### 8.2 Task 5 remediation evidence

The following screenshots are stored under `evidence/Task5/`:

| Evidence file | Description |
|---|---|
| `sqli-fix-blocked.png` | SQL injection payload rejected after remediation |
| `sqli-fix-valid-login.png` | Valid demonstration login still works |
| `idor-fix-forbidden.png` | Unauthorized borrower record access denied |
| `idor-fix-own-record.png` | User can access their own borrower record |
| `session-fix-old-cookie-rejected.png` | Old session request rejected after logout |
| `cookie-samesite-lax.png` | Cookie SameSite attribute verification |

These screenshots support the documented local retesting results.

## 9. Recommendations and Next Steps

The following actions are recommended before any production deployment:

1. **Complete HTTPS configuration:** Deploy behind HTTPS, enable the Secure cookie attribute, and verify it in browser responses.
2. **Improve session storage:** Replace the in-memory token dictionary with persistent server-side session management.
3. **Strengthen authentication:** Use secure password hashing and appropriate login protections.
4. **Maintain authorization checks:** Enforce record ownership and role-based access control on every protected endpoint.
5. **Use parameterized database queries:** Apply safe query handling throughout the application.
6. **Complete SSH hardening:** Verify that password authentication is disabled and key-based access works.
7. **Perform regression testing:** Retest normal application functionality after all security changes.
8. **Maintain evidence:** Keep screenshots, configuration records, and retesting notes organized in the repository.

## 10. Conclusion

The security assessment identified weaknesses in session management, cookie security attributes, authorization, and SQL query handling within the fictional microfinance application.

Remediation was implemented for the SQL injection, IDOR, and session logout replay issues. Local retesting confirmed that the tested SQL injection payload was rejected, unauthorized borrower access was denied, and a previously captured session request was rejected after logout.

HttpOnly and SameSite=Lax cookie attributes were also verified. However, Secure cookie verification over HTTPS remains pending. The in-memory session-token implementation and outstanding SSH configuration verification also require further work.

The assessment demonstrates the importance of secure authentication, server-side authorization, safe database query handling, session lifecycle management, and operating system hardening.

The project provides documented findings, remediation work, retesting evidence, and practical recommendations for developers to use when improving application security.

---

**Prepared by:** Amaan Jahangir  
**Organization:** Ezitech  
**Project:** Microfinance Platform Security Assessment & Hardening  
**Assessment environment:** Isolated VirtualBox laboratory