# Authentication and Session Handling Assessment

**Project:** Microfinance Platform Security Assessment  
**Assessment type:** Authentication and session handling  
**Target:** Fictional microfinance application running in the local test environment  
**Testing tool:** Burp Suite Community Edition  
**Evidence folder:** `evidence/Task3/`

## 1. Scope and approach

Testing was limited to the fictional application in the local test environment. The assessment checked login behavior, session-cookie handling, logout behavior, and whether a previously issued session could still access the profile after logout.

No real customer accounts or production systems were tested.

## 2. Summary

The assessment confirmed that a previously issued session cookie could be replayed to access the profile after logout. The old cookie was still accepted after logout.

The captured Set-Cookie header includes `HttpOnly` and `Path=/`, but does not include `Secure` or `SameSite`.

## 3. Findings

### Finding 1 — Session remains usable after logout

**Observation:** After logging out, the browser was redirected to the login page. A previously captured request to `/profile` was then replayed in Burp Repeater with the old session cookie. The server returned the profile page instead of requiring login.

**Impact:** Someone who obtains a valid session cookie may be able to continue using that session after the user logs out. This weakens logout protection, especially if a session cookie is exposed or left on a shared device.

**Evidence:**  
- Screenshot: `evidence/Task3/07-replayed-profile-request.png`  
- Screenshot: `evidence/Task3/08-replay-after-logout-profile-response.png`

**Sanitized request from Burp Repeater**
```http
GET /profile HTTP/1.1
Host: 192.168.56.10
Cache-Control: max-age=0
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/jxl,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Referer: http://192.168.56.10/
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cookie: session=<REDACTED_SESSION_COOKIE>
Connection: keep-alive
```

**Sanitized response excerpt from Burp Repeater (sensitive values removed)**

```http
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Wed, 02 Dec 2026 12:16:53 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Vary: Cookie
Content-Length: 1283

<!DOCTYPE html>
<html>
<head>
	<title>Borrower Profile</title>
	<style>
		body {
			font-family: Arial, saans-serif;
			background: #f0f2f5;
			margin: 40px;
		}
		
		.card {
			background: white;
			max-width: 600px;
			margin: auto;
			padding: 30px;
			border-radius: 10px;
			box-shadow: 0 0 10px #ccc;
		}
		
		h1 {
			color: #245c45;
		}

		table {
			width: 100%;
			border-collapse: collapse;
		}

		td {
			padding: 12px;
			border-bottom: 1px solid #ddd;
		}

		.label {
			font-weight: bold;
		}

		a {
			display: inline-block;
			margin-top: 20px;
			background: #245c45;
			color: white;
			padding: 10px 20px;
			text-decoration: none;
			border-radius: 5px;
		}
	</style>
</head>


<body>
	<div class="card">
		<h1>Borrower Profile</h1>
		<p> Mircofinance Management Portal</p>

		<table>
			<tr>
				<td class="label">Borrower Name</td>
				<td>hidden</td>
			</tr>
			<tr>
				<td class="label">Borrower ID</td>
				<td>hidden</td>
			</tr>
			<tr>
				<td class="label">Loan Amount</td>
				<td>PKR hidden</td>
			</tr>
			<tr>
				<td class="label">Loan Status</td>
				<td>Active</td>
			</tr>
			<tr>
				<td class="label">Phone</td>
				<td>hidden</td>
			</tr>
		</table>

		<a href="/logout">Logout</a>
	</div>
</body>
</html>
```

**Recommendation:** Clear the session cookie on logout. If immediate revocation of previously issued cookies is required, use server-side session storage or another session-revocation mechanism. Retest by replaying the old cookie after logout and confirm it no longer grants access.

### Finding 2 — Session cookie missing Secure and SameSite attributes

**Observation:** The captured Set-Cookie header includes HttpOnly and Path=/, but does not include Secure or SameSite.

**Impact:** Without `Secure`, a cookie may be sent over an unencrypted HTTP connection. Without an appropriate `SameSite` setting, the application may have less protection against some cross-site request forgery (CSRF) scenarios. The practical risk depends on the application’s deployment and other protections.

**Evidence:**  
- Screenshot: `evidence/Task3/03-login-response-session-cookie.png`

**Exact login response header from Burp:**

```http
HTTP/1.1 302 FOUND
Server: nginx/1.24.0 (Ubuntu)
Date: Wed, 02 Dec 2026 11:57:09 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 203
Connection: keep-alive
Location: /profile
Vary: Cookie
Set-Cookie: session=<REDACTED_SESSION_COOKIE>; HttpOnly; Path=/

<!doctype html>
<html lang=en>
<title>Redirecting...</title>
<h1>Redirecting...</h1>
<p>You should be redirected automatically to the target URL: <a href="/profile">/profile</a>. If not, click the link.
```

**Recommendation:** Serve the application over HTTPS and set the session cookie’s `Secure`, `HttpOnly`, and an appropriate `SameSite` attribute. Confirm the framework’s session-cookie configuration and retest the response.

## 4. Remediation and retesting

1. Clear the session cookie on logout. If the application must revoke previously issued cookies immediately, implement server-side session storage or another revocation mechanism.
2. Configure the session cookie with `Secure`, `HttpOnly`, and an appropriate `SameSite` value.
3. Retest logout by logging in, capturing the session cookie, logging out, and replaying the old cookie against `/profile`. The expected result is that access is denied or the user is redirected to login.
4. Retest the login response and confirm the required cookie attributes are present.
5. Capture fresh Burp evidence after any code changes.

## 5. Limitations

This assessment was performed against a local test application. The findings reflect the behavior observed during testing and do not establish the security of any production deployment.

## 6. Evidence index

| Evidence file | Description |
|---|---|
| `01-initial-login-page-no-cookie.png` | Initial page request/response |
| `02-login-request.png` | Login request |
| `03-login-response-session-cookie.png` | Login response and session cookie |
| `04-profile-request-with-session-cookie.png` | Profile request with session cookie |
| `05-logout-response-clears-cookie.png` | Logout response clears the browser cookie |
| `06-send-profile-request-to-repeater.png` | Profile request prepared for replay |
| `07-replayed-profile-request.png` | Replayed profile request |
| `08-replay-after-logout-profile-response.png` | Profile response after logout |

**Before publishing:** Redact passwords, session-cookie values, and any other secrets from screenshots and copied HTTP traffic.