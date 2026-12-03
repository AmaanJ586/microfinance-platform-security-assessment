# Developer Handover and Remediation Guide
## Microfinance Platform Security Assessment & Hardening

**Client:** Ezitech  
**Project:** Microfinance Platform Security Assessment & Hardening  
**Prepared by:** Amaan Jahangir  
**Target:** Fictional microfinance application in an isolated test environment

---

## 1. Purpose

This document provides developers with steps to remediate the security findings recorded in the security assessment report.

The assessment identified four application findings:

- Session remains usable after logout.
- Session cookie is missing `Secure` and `SameSite` attributes.
- Borrower lookup does not enforce record ownership.
- SQL injection allows login authentication bypass.

The guide also includes retest instructions. A finding should only be marked fixed after the change has been implemented and the retest has passed.

## 2. Remediation order

Address the findings in this order:

1. SQL injection and authentication bypass
2. Borrower-record authorization
3. Session invalidation on logout
4. Session-cookie configuration

The first two findings can allow unauthorized access to accounts or borrower information and should be prioritized.

## 3. F-04 — SQL Injection in Login

**Affected endpoint:** `POST /`  
**Assessment evidence:** `evidence/Task4/sqli-01-baseline-failed-login-normal.png`, `evidence/Task4/sqli-02-confirmed-login-bypass.png`

### Problem

The login route concatenates user input into a SQL statement. A crafted password value caused the application to redirect to `/profile` without a valid password.

### Fix instructions

1. Locate the Flask login route that handles `POST /`.
2. Find the SQL query that uses the submitted username and password.
3. Remove string concatenation or formatting that inserts user input directly into SQL.
4. Use parameterized queries supported by the database driver.
5. Retrieve the user by username using a parameterized query.
6. Store password hashes rather than plaintext passwords.
7. Verify the submitted password using the password-hashing library’s verification function.
8. Ensure that a failed password check does not create an authenticated session or redirect to `/profile`.
9. Return a generic login failure message for invalid credentials.

### Example query

For a SQLite-style database driver, a parameterized username lookup can look like this:

```python
cursor.execute(
    "SELECT * FROM users WHERE username = ?",
    (username,)
)
```

Use the parameter placeholder syntax required by the database driver in the application. Do not copy the SQLite placeholder into a different database driver without checking its requirements.

### Retest

1. Submit a normal login request with an incorrect password.
2. Confirm that the login is rejected.
3. Submit the same SQL injection payload used in the assessment:

```text
' OR '1'='1
```

4. Confirm that the application rejects the login and does not redirect to `/profile`.
5. Confirm that no authenticated session is created.
6. Save the new request and response as remediation evidence.

**Expected result:** Both the normal incorrect password and the injection payload fail authentication.

---

## 4. F-03 — Borrower Record Authorization / IDOR

**Affected endpoint:** `GET /borrower/<borrower_id>`  
**Assessment evidence:** `evidence/Task4/idor-01-login-request.png`, `evidence/Task4/idor-02-testuser-profile-request.png`, `evidence/Task4/idor-03-testuser-accesses-BR1001.png`

### Problem

The application checked whether a session existed but did not verify that the authenticated user was authorized to access the requested borrower record.

### Fix instructions

1. Locate the route that handles `/borrower/<borrower_id>`.
2. Identify the authenticated user using the server-side session.
3. Retrieve the requested borrower record using the supplied borrower ID.
4. Before returning any borrower data, check whether the authenticated user is authorized to access that record.
5. Deny access if the ownership or authorization check fails.
6. Return `403 Forbidden` or an appropriate non-disclosing response for unauthorized requests.
7. Apply the same object-level authorization check to every endpoint that accepts a borrower or other object ID from the client.
8. Add automated tests for authorized and unauthorized access.

Do not rely on the borrower ID being difficult to guess. Authorization must be checked on the server for every request.

### Retest

1. Log in as `testuser`.
2. Request the account’s own borrower record.
3. Confirm that the authorized record is returned.
4. Request `/borrower/BR-1001` using the same `testuser` session.
5. Confirm that the response does not contain the admin borrower’s record.
6. Repeat with any other borrower-related endpoint that accepts an object ID.
7. Save the new request and response as remediation evidence.

**Expected result:** A user can access only borrower records they are authorized to view.

---

## 5. F-01 — Session Remains Usable After Logout

**Affected endpoint:** `GET /profile`  
**Assessment evidence:** `evidence/Task3/07-replayed-profile-request.png`, `evidence/Task3/08-replay-after-logout-profile-response.png`

### Problem

A previously issued session cookie remained valid after logout. Replaying the old cookie returned the borrower profile with HTTP `200 OK`.

### Fix instructions

1. Locate the application’s logout route.
2. Identify how the application creates and validates sessions.
3. Invalidate the authenticated session when the user logs out.
4. If the application uses signed client-side session cookies, determine how the application will revoke previously issued cookies. Clearing the browser cookie alone does not invalidate a copied cookie.
5. If immediate revocation is required, implement server-side session storage or another session-revocation mechanism.
6. Ensure protected routes reject expired or revoked sessions.
7. Apply the same session invalidation behavior to other session termination events where required by the application’s security design.

### Retest

1. Log in and capture the authenticated request to `/profile`.
2. Save the session cookie for the test.
3. Log out.
4. Replay the old `/profile` request with the captured cookie.
5. Confirm that the application denies access or redirects to login.
6. Confirm that the old cookie cannot retrieve the profile.
7. Save the new request and response as remediation evidence.

**Expected result:** A session that has been logged out or revoked cannot access protected pages.

---

## 6. F-02 — Session Cookie Missing Secure and SameSite

**Affected response:** Login response from `POST /`  
**Assessment evidence:** `evidence/Task3/03-login-response-session-cookie.png`

### Problem

The captured login response set a cookie with `HttpOnly` and `Path=/`, but did not include `Secure` or `SameSite`.

### Fix instructions

1. Locate the application’s session-cookie configuration.
2. Configure the application to use HTTPS in deployment.
3. Set the session cookie’s `Secure` attribute so the browser sends it only over HTTPS.
4. Keep `HttpOnly` enabled.
5. Set an appropriate `SameSite` policy based on the application’s required cross-site behavior.
6. Confirm the configuration applies to all relevant session cookies.
7. Review any cross-site workflows before selecting the final `SameSite` value.

### Retest

1. Log in to the application over HTTPS.
2. Inspect the login response’s `Set-Cookie` header.
3. Confirm that the cookie includes `Secure`, `HttpOnly`, and the selected `SameSite` value.
4. Confirm that the browser does not send the cookie over HTTP.
5. Test required application workflows to ensure the cookie policy does not break them.
6. Save the new response header and test results as remediation evidence.

**Expected result:** The session cookie has the required attributes and is sent only under the intended transport and browser conditions.

---

## 7. Retest Record

Complete this table after implementing and testing each fix.

| Finding | Fix implemented | Retest passed | Evidence |
|---|---|---|---|
| F-04 SQL injection | Pending | Pending | Add retest evidence path |
| F-03 IDOR | Pending | Pending | Add retest evidence path |
| F-01 Session replay | Pending | Pending | Add retest evidence path |
| F-02 Cookie attributes | Pending | Pending | Add retest evidence path |

Do not mark a finding as fixed until the expected result has been observed and evidence has been saved.

## 8. Handover Completion

The developer receiving this document should:

1. Review the original finding and evidence in the assessment report.
2. Implement the remediation steps for the finding.
3. Run the retest steps.
4. Save the updated evidence.
5. Update the retest record.
6. Report any remaining issue or deviation from the expected result.

## 9. Related Documents

- `docs/final-security-assessment-report.md`
- `docs/authentication-session-report.md`
- `docs/authorization-input-handling-report.md`
- `docs/linux-hardening-report.md`
- `docs/secure-server-hardening-checklist.md`
- `docs/scope-and-authorization.md`

---

## Remediation Status and Retesting

The following fixes were implemented and retested in the local demonstration application:

- **SQL injection:** Replaced the vulnerable string-concatenated query with a parameterized query. The tested bypass payload was rejected, and valid demo login still worked.
- **IDOR:** Added a borrower ownership check. `testuser` was denied access to `BR-1001` with `403 Forbidden` and could access their own `BR-1002` record.
- **Session logout:** Added server-side session-token validation and revocation. Replaying the old profile request after logout returned the login page instead of the protected profile.
- **Cookie attributes:** Verified `HttpOnly` and `SameSite=Lax` in the `Set-Cookie` response.

### Remaining Work

- Enable and verify the `Secure` cookie attribute when the application is served over HTTPS. It remains disabled for local HTTP testing.
- Replace the in-memory session-token store with persistent server-side session storage before production deployment.
- Retest the application in its intended deployment environment and run broader regression tests.

**Prepared by:** Amaan Jahangir  
**Project:** Microfinance Platform Security Assessment & Hardening  
**Client:** Ezitech