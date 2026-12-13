# OWASP Top 10 Analysis

This module's lab targeted four categories from the OWASP Top 10 (2021/2025 draft), tested directly against OWASP Juice Shop.

| # | Category | Tested? | Finding |
|---|----------|---------|---------|
| A01 | Broken Access Control | ✅ | Finding 4 — basket ID (`bid`) could be changed to view another user's basket |
| A02 | Cryptographic Failures | ✅ | Finding 1 — password hash embedded in the JWT, using unsalted MD5 |
| A03 | Injection | ✅ | Finding 2 — SQL injection in the login form |
| A05 | Security Misconfiguration | — | Not directly tested this module |
| A07 | Authentication Failures | ✅ | Finding 2 (SQLi bypassed authentication entirely) |
| A03 (XSS) | Injection — Cross-Site Scripting | ✅ | Finding 3 — DOM-based XSS in the search field |

## How web applications work (recap)
- A browser sends an HTTP **request** (method, headers, body) to a server.
- The server responds with a **status code** (e.g. 200 OK, 404 Not Found) and a body.
- **Cookies/tokens** carry session or identity information between requests, since HTTP itself is stateless.
- **Authentication** = proving who you are (login). **Authorization** = checking what you're allowed to do once logged in. Finding 4 shows what happens when authorization checks are missing even though authentication succeeded.

## Key takeaway
Three of the four most severe issues found (SQL injection, XSS, broken access control) stem from the same root cause: **trusting client-supplied input without server-side validation.** The fourth (password hash in JWT, weak hashing) stems from storing more data than necessary in a client-readable token, combined with a weak hashing algorithm.
