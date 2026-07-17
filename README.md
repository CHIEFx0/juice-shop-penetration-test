# OWASP Juice Shop — Black-Box Penetration Test

![Findings](https://img.shields.io/badge/Findings-9-lightgrey)
![Critical](https://img.shields.io/badge/Critical-1-critical)
![High](https://img.shields.io/badge/High-1-orange)
![Medium](https://img.shields.io/badge/Medium-4-yellow)
![Informational](https://img.shields.io/badge/Informational-2-blue)

A full black-box penetration test of [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), an intentionally vulnerable web application, completed as the capstone project (Task 15) for the **Dev ShieldX Penetration Testing Internship Program**.

The engagement covers the complete workflow — reconnaissance, content discovery, vulnerability identification, and hands-on exploitation — resulting in a **Critical SQL Injection authentication bypass**, an exposed internal file directory, a broken access control (IDOR) flaw, and a DOM-based XSS.

📄 **[Read the full report (PDF)](./report/Task_15_Penetration_Testing_Report_OWASP_Juice_Shop.pdf)**

---

## Summary of Findings

| # | Finding | Severity | CVSS v3.1 |
|---|---------|:--------:|:---------:|
| 1 | SQL Injection — Authentication Bypass | 🔴 Critical | 9.1 |
| 2 | Sensitive Info Disclosure — `/ftp` Directory Listing | 🟠 High | 7.5 |
| 3 | Broken Access Control (IDOR) — Basket API | 🟡 Medium | 6.4 |
| 4 | DOM-Based XSS — Product Search | 🟡 Medium | 6.1 |
| 5 | Backup / Configuration File Exposure | 🟡 Medium | — |
| 6 | Permissive CORS Configuration | 🟡 Medium | — |
| 7 | Missing X-Content-Type-Options Header | 🟡 Medium | — |
| 8 | X-Recruiting Header Disclosure | 🔵 Informational | — |
| 9 | robots.txt Discloses Sensitive Path | 🔵 Informational | — |

Full write-ups, evidence, CVSS vectors, and remediation guidance for every finding are in the [full report](./report/Task_15_Penetration_Testing_Report_OWASP_Juice_Shop.pdf).

## Tools Used

`WhatWeb` · `Nmap` · `FFUF` · `Nikto` · `Burp Suite` · `curl`

## Methodology

1. **Reconnaissance** — technology fingerprinting (WhatWeb) and full TCP port scanning (Nmap)
2. **Content Discovery** — directory and endpoint enumeration with FFUF, cross-checked with Nikto
3. **Vulnerability Identification** — manual analysis of discovered endpoints via Burp Suite
4. **Exploitation** — proof-of-concept validation of each candidate vulnerability
5. **Reporting** — CVSS v3.1 risk scoring and actionable remediation guidance

## Highlights

### SQL Injection → Full Admin Takeover
Submitting `' OR 1=1--` in the login form's email field bypasses authentication entirely, returning a valid session token for `admin@juice-sh.op` with no valid password required.

![SQL injection proof of concept](./screenshots/14-sqli-admin-profile-bypass.png)

### Broken Access Control (IDOR)
Swapping a single basket ID in an authenticated request — while reusing the same Bearer token — exposes another user's order data.

![Broken access control proof of concept](./screenshots/12-idor-ui-confirmation.png)

*(See the [full report](./report/Task_15_Penetration_Testing_Report_OWASP_Juice_Shop.pdf) for all 16 pieces of evidence, command-by-command breakdowns, and complete remediation guidance.)*

## Repository Structure

```
.
├── README.md
├── report/
│   └── Task_15_Penetration_Testing_Report_OWASP_Juice_Shop.pdf
└── screenshots/
    └── 16 numbered evidence screenshots, referenced in the report
```

## Disclaimer

All testing was performed against a **self-hosted, intentionally vulnerable** instance of OWASP Juice Shop for educational purposes as part of a structured cybersecurity training program. No production systems, third-party assets, or real user data were involved at any point.

## About

Prepared by **Muhammad Fahad** — Dev ShieldX Cybersecurity Program, Capstone Project (Task 15).
