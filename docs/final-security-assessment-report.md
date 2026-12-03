# Security Assessment Report
## Microfinance Platform Security Assessment & Hardening

**Client:** Ezitech  
**Assessor:** Amaan Jahangir  
**Assessment type:** Security assessment of a fictional microfinance application and Linux server hardening  
**Assessment environment:** Isolated VirtualBox lab  
**Assessment date:** November–December 2026  
**Report status:** Final assessment findings; remediation verification not yet evidenced

---

## 1. Executive Summary

A security assessment was performed against a fictional microfinance web application hosted in an isolated Ubuntu virtual machine. The assessment covered application authentication and session handling, borrower-record authorization, login input handling, and Linux server hardening.

Four application security findings were documented:

1. A previously issued session cookie remained usable after logout.
2. The session cookie did not include the `Secure` or `SameSite` attributes in the captured login response.
3. An authenticated test account could retrieve another account’s borrower record by changing the borrower ID in the URL.
4. A crafted password input bypassed the login check through SQL injection.

The Linux server hardening work included SSH configuration, UFW firewall rules, blocked-port testing, service review, and listening-port inspection.

The application findings could expose borrower information or allow unauthorized account access if the same behavior existed in a production system. The assessment was conducted against a local simulated application and does not establish the security of any production environment.

This report records the observed behavior and recommends remediation. It does not claim that the application vulnerabilities have been fixed or that remediation retesting has passed.

## 2. Scope and Authorization

### 2.1 Objective

The objective was to assess the security of a simulated microfinance application, harden its Ubuntu server, document reproducible findings, and provide remediation guidance for developers.

### 2.2 In-scope environment

- VirtualBox virtual machine running Ubuntu Linux
- Nginx web server
- Python Flask simulated application
- Local test accounts and simulated borrower records
- Burp Suite Community Edition for HTTP testing
- SSH, UFW, service configuration, and network-port review

The application was accessed at the lab address `192.168.56.10`.

### 2.3 Authorization and limitations

Testing was limited to the fictional application and virtual machine created and controlled by the assessor. No real customer accounts, production systems, or real borrower information were tested.

The assessment was not a production penetration test. Results reflect the behavior observed in the local test environment.

## 3. Assessment Summary

| Area | Result |
|---|---|
| Scope and lab setup | Documented in the scope and authorization file |
| Linux hardening | SSH and UFW controls configured and tested |
| Authentication and sessions | Two findings documented |
| Authorization and input handling | Two findings documented |
| Remediation verification | Not evidenced in the supplied reports |

## 4. Findings

### F-01 — Session Remains Usable After Logout

**Severity:** High  
**Category:** Session management  
**Affected endpoint:** `GET /profile`

#### Summary

The application accepted a previously issued session cookie after the user had logged out. Replaying the old cookie in Burp Repeater returned the borrower profile with HTTP `200 OK`.

#### Reproduction steps

1. Log in to the local test application.
2. Capture the authenticated request to `/profile` in Burp Suite.
3. Copy the session cookie from the request.
4. Log out of the application.
5. Send the previously captured `/profile` request again in Burp Repeater, retaining the old cookie.
6. Observe the response.

#### Request

```http
GET /profile HTTP/1.1
Host: 192.168.56.10
Cookie: session=<REDACTED_SESSION_COOKIE>
```

#### Observed response

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
```

The response contained the Borrower Profile page. Sensitive profile values are redacted in the report.

#### Impact

A person who obtains a valid session cookie may be able to continue using that session after the legitimate user logs out. This weakens logout protection and may expose borrower information, particularly if a cookie is exposed or left available on a shared device.

#### Evidence

- `evidence/Task3/07-replayed-profile-request.png`
- `evidence/Task3/08-replay-after-logout-profile-response.png`

#### Remediation

1. Invalidate the session on the server when the user logs out.
2. If the application uses signed client-side session cookies, implement a server-side revocation mechanism or another design that prevents previously issued sessions from remaining valid.
3. Clear the browser’s session cookie during logout as an additional measure; clearing the browser cookie alone does not invalidate a copied cookie.
4. Apply the same session invalidation behavior to other session termination events, such as account logout from all devices or password changes, where required by the application’s security design.

#### Retest

Log in, capture the session cookie, log out, and replay the old cookie against `/profile`. The expected result is denial of access or redirection to login. The old cookie must not return an authenticated profile.

---

### F-02 — Session Cookie Missing Secure and SameSite Attributes

**Severity:** Medium  
**Category:** Cookie security  
**Affected response:** Login response from `POST /`

#### Summary

The captured login response set a session cookie with `HttpOnly` and `Path=/`, but did not include `Secure` or `SameSite`.

#### Reproduction steps

1. Submit a valid login request to the local application.
2. Inspect the login response in Burp Suite.
3. Review the `Set-Cookie` header.

#### Observed response header

```http
HTTP/1.1 302 FOUND
Location: /profile
Set-Cookie: session=<REDACTED_SESSION_COOKIE>; HttpOnly; Path=/
```

#### Impact

Without `Secure`, a browser may send the cookie over an unencrypted HTTP connection. Without an appropriate `SameSite` policy, the application may have less protection against some cross-site request forgery scenarios. The practical risk depends on deployment conditions and other protections.

#### Evidence

- `evidence/Task3/03-login-response-session-cookie.png`

#### Remediation

1. Serve the application over HTTPS in deployment.
2. Configure the session cookie with `Secure`, `HttpOnly`, and an appropriate `SameSite` value.
3. Review the framework’s session-cookie configuration and ensure it is applied consistently.
4. Confirm that any cross-site workflows required by the application continue to work with the selected `SameSite` policy.

#### Retest

Inspect the login response and verify that the cookie includes the required attributes. Confirm that the cookie is not sent over HTTP and that application workflows behave as intended with the configured `SameSite` policy.

---

### F-03 — Borrower Record Access Does Not Enforce Ownership

**Severity:** High  
**Category:** Broken access control / IDOR  
**Affected endpoint:** `GET /borrower/<borrower_id>`

#### Summary

The `testuser` account, associated with borrower record `BR-1002`, was able to request `/borrower/BR-1001` and receive the record associated with the admin account. The endpoint checked whether a session existed but did not verify that the logged-in account was authorized to access the requested borrower ID.

#### Reproduction steps

1. Log in as `testuser`.
2. Confirm that the account’s own borrower record is `BR-1002`.
3. Capture an authenticated request in Burp Suite.
4. Change the requested path to `/borrower/BR-1001`.
5. Send the request using the `testuser` session cookie.
6. Observe whether the server returns the requested record.

#### Request

```http
GET /borrower/BR-1001 HTTP/1.1
Host: 192.168.56.10
Cookie: session=<REDACTED_SESSION_COOKIE>
```

#### Observed response

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
```

The response contained the borrower record for `BR-1001`, including borrower name, ID, loan amount, loan status, and phone number. The report’s evidence uses simulated data.

#### Impact

An authenticated user can change the borrower ID in the URL to retrieve another borrower’s record. In a real deployment, this could expose personal and financial information belonging to other borrowers.

#### Evidence

- `evidence/Task4/idor-01-login-request.png`
- `evidence/Task4/idor-02-testuser-profile-request.png`
- `evidence/Task4/idor-03-testuser-accesses-BR1001.png`

#### Remediation

1. Identify the authenticated user from the server-side session.
2. Retrieve the requested borrower record using the supplied borrower ID.
3. Verify that the authenticated user is authorized to access that record before returning any borrower data.
4. Return `403 Forbidden` or an appropriate non-disclosing response when the user is not authorized.
5. Apply object-level authorization checks to every endpoint that accepts an object ID from the client.
6. Add automated tests for both authorized and unauthorized borrower-record access.

#### Retest

Log in as `testuser` and request `/borrower/BR-1001`. The application must not return the admin borrower record. Confirm that `testuser` can still access their own authorized record.

---

### F-04 — SQL Injection Allows Login Authentication Bypass

**Severity:** Critical  
**Category:** SQL injection / authentication bypass  
**Affected endpoint:** `POST /`

#### Summary

The login route concatenated submitted username and password values directly into a SQL query. A crafted password value caused the server to redirect to `/profile`, matching the successful-login response, despite an invalid password.

#### Reproduction steps

1. Submit a baseline login request using username `admin` and an incorrect password.
2. Confirm that the login is rejected and does not redirect to `/profile`.
3. Submit the crafted password shown below using the same test account.
4. Observe the response and compare it with the baseline result.

#### Baseline request

```http
POST / HTTP/1.1
Host: 192.168.56.10
Content-Type: application/x-www-form-urlencoded

username=admin&password=wrong123
```

**Observed result:** Login rejected; no redirect to `/profile`.

#### Payload request

```http
POST / HTTP/1.1
Host: 192.168.56.10
Content-Type: application/x-www-form-urlencoded

username=admin&password=' OR '1'='1
```

#### Observed response

```http
HTTP/1.1 302 FOUND
Location: /profile
```

The response matched the application’s successful-login redirect.

The injected input made the query equivalent to:

```sql
SELECT * FROM users
WHERE username = 'admin' AND password = '' OR '1'='1'
```

The expression `'1'='1'` is always true. The application treated the query result as successful authentication.

#### Impact

An attacker who knows or guesses a valid username may be able to log in without knowing the account’s password. In a real deployment, this could allow account takeover, including access to administrative accounts, depending on the application’s account model and query behavior.

#### Evidence

- `evidence/Task4/sqli-01-baseline-failed-login-normal.png`
- `evidence/Task4/sqli-02-confirmed-login-bypass.png`

#### Remediation

1. Replace SQL string concatenation with parameterized queries.
2. Use the parameter-binding syntax supported by the database driver.
3. Store password hashes rather than plaintext passwords.
4. Verify passwords using a password-hashing library’s verification function.
5. Return a generic login failure message for invalid credentials.
6. Add automated tests covering normal invalid credentials and SQL injection payloads.

Example parameterized query for a SQLite-style database:

```python
cursor.execute(
    "SELECT * FROM users WHERE username = ?",
    (username,)
)
```

Retrieve the matching user using the parameterized username query, then verify the submitted password against the stored password hash. Do not compare a submitted password directly with a plaintext database value.

#### Retest

Submit the same SQL injection payload as the password. The application must reject the login, just as it rejects a normal incorrect password. Confirm that the database query treats the submitted value as data rather than executable SQL.

---

## 5. Linux Server Hardening

The Ubuntu server hardening report documents the following controls:

- Root SSH login disabled.
- SSH public-key authentication enabled.
- SSH password authentication disabled.
- Key-based SSH login tested successfully.
- UFW enabled with incoming connections denied by default.
- TCP ports 22 (SSH) and 80 (HTTP) allowed.
- A connection attempt to TCP port 2222 was blocked and recorded in UFW logs.
- Running services and listening ports reviewed.
- FTP and Telnet service units checked; no matching units were found.

The supplied report records the SSH configuration as `PermitRootLogin no`, `PubkeyAuthentication yes`, and `PasswordAuthentication no`.

**Evidence location:** `evidence/Task2-Linux-Server-Hardening/`

The hardening report and checklist document these results. They should not be interpreted as proof that the application findings above have been remediated.

## 6. Remediation Plan

| Priority | Finding | Required action | Verification |
|---|---|---|---|
| 1 | F-04 SQL injection | Use parameterized queries and password hashing | Injection payload fails to authenticate |
| 2 | F-03 IDOR | Enforce borrower-record ownership on every relevant endpoint | Unauthorized borrower ID returns no record |
| 3 | F-01 Session replay | Revoke or invalidate sessions on logout | Replayed old cookie is denied |
| 4 | F-02 Cookie attributes | Configure HTTPS and appropriate cookie attributes | Login response includes required attributes |

## 7. Retest and Closure Criteria

A finding should be marked fixed only after the relevant remediation has been implemented and retested.

For each finding:

1. Record the code or configuration change.
2. Repeat the original reproduction steps.
3. Capture the new request and response.
4. Confirm that the expected secure behavior occurs.
5. Store the retest evidence and update the finding status.

The supplied assessment reports document the original findings and recommended fixes. They do not provide evidence that all four application findings have passed remediation retesting.

## 8. Evidence Index

| Assessment area | Evidence location |
|---|---|
| Scope and authorization | `docs/scope-and-authorization.md` |
| Linux hardening | `evidence/Task2-Linux-Server-Hardening/` |
| Authentication and sessions | `evidence/Task3/` |
| Authorization and SQL injection | `evidence/Task4/` |

## Remediation and Retesting Status

The following remediation changes were implemented and retested in the local demonstration application.

| Finding | Remediation and retest result |
|---|---|
| SQL injection | Replaced string-concatenated SQL with a parameterized query. The tested login-bypass payload was rejected, and valid demo credentials still worked. |
| IDOR | Added a borrower ownership check. `testuser` received `403 Forbidden` when requesting `BR-1001` and could access their own `BR-1002` record. |
| Session logout | Added server-side session-token validation and revocation. Replaying the old profile request after logout displayed the login page instead of the protected profile. |
| Cookie attributes | Verified `HttpOnly` and `SameSite=Lax` in the `Set-Cookie` response. |

### Remaining Work and Limitations

- The `Secure` cookie attribute was not verified over HTTPS. It remains disabled for local HTTP testing and must be enabled and tested when the application is served over HTTPS.
- The session-token revocation store is in memory. Restarting the application clears it; production deployment should use persistent server-side session storage.
- Retesting was limited to the documented test cases. These results do not establish that all possible attacks have been eliminated.
- 
## 9. Conclusion

The assessment identified weaknesses in session invalidation, cookie configuration, borrower-record authorization, and login query handling in the fictional microfinance application. The most significant observed application risks were unauthorized borrower-record access and authentication bypass through SQL injection.

The Ubuntu server was also hardened through SSH and firewall configuration, with supporting checks documented in the Linux hardening report.

The findings provide a basis for developer remediation. The application should not be considered remediated until the recommended changes have been implemented and the retest criteria in this report have been satisfied.

---

**Report prepared by:** Amaan Jahangir  
**Project:** Microfinance Platform Security Assessment & Hardening  
**Client:** Ezitech