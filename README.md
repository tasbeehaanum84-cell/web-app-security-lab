# Web Application Security Lab

A hands-on security assessment of [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately vulnerable web application, run locally in a Docker sandbox.

## Contents
- [`owasp-top10-analysis.md`](owasp-top10-analysis.md) — overview of the OWASP Top 10 categories covered
- [`vulnerability-report.md`](vulnerability-report.md) — four vulnerabilities found, with evidence and impact
- [`remediation.md`](remediation.md) — recommended fixes with illustrative code
- [`learning-notes.md`](learning-notes.md) — notes on HTTP, authentication, and JWTs
- [`screenshots/`](screenshots) — evidence for each finding

## Lab setup
- Target: OWASP Juice Shop (official Docker image)
- Environment: Kali Linux, local Docker container, `127.0.0.1:3000` only (not exposed to the network)
- Method: Identify → Test → Fix → Document

## Demo
(add your screen-recording link here once uploaded)

## Disclaimer
All testing was performed against a local, intentionally vulnerable sandbox application for educational purposes only.
