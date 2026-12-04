# Task 3: Web Application Security

**Program:** ApexPlanet Cybersecurity & Ethical Hacking Internship
**Intern:** Talluri Anil Babu
**Timeline:** Days 25-36

This repository contains my Task 3 work: identifying and exploiting OWASP Top 10 vulnerabilities against DVWA (Damn Vulnerable Web Application), installed in my own isolated Kali Linux lab, across Low, High and Impossible security levels, plus Burp Suite usage and HTTP security header hardening.

> All testing is done only inside my own isolated lab (DVWA installed locally on Kali Linux). No real systems were targeted.

## Lab Setup

| Component | Detail |
|---|---|
| Target | DVWA 2.5 (Kali package `dvwa`), served by a dedicated Nginx instance (`dvwa.service`) on port 42001 |
| Attacker | Kali Linux, same host |
| Default login | `admin` / `password` |
| Proxy tool | Burp Suite Community Edition |

Start/stop the lab:
```bash
sudo systemctl start dvwa
curl -I http://127.0.0.1:42001/
```

## Repository Structure

```
.
├── README.md
├── notes/
│   ├── 01-sql-injection.md
│   ├── 02-xss.md
│   ├── 03-csrf.md
│   ├── 04-file-inclusion.md
│   ├── 05-burp-suite.md
│   └── 06-security-headers.md
├── scripts/
│   └── csrf-poc.html
├── screenshots/
│   └── (S02-S20, all attack and mitigation evidence)
├── video-script.md
└── Task3_Security_Testing_Report.docx
```

## Vulnerabilities Covered

| Area | Low security | High security | Impossible |
|---|---|---|---|
| SQL Injection | Full data dump via `OR 1=1` / `UNION SELECT` | Still exploitable (session-based ID input, no prepared statements) | Blocked — PDO prepared statements |
| XSS (Stored & Reflected) | Script executes (`alert()`) | Reflected payload stripped by regex filter | N/A tested (filter sufficient at High) |
| CSRF | Password changed via crafted GET URL, no token | Blocked — missing `user_token` | N/A |
| File Inclusion | LFI reads `/etc/passwd`; RFI blocked by `allow_url_include=Off` | — | — |
| Security Headers | Missing CSP, X-Frame-Options, etc. (F grade) | Fixed by adding `add_header` directives in Nginx config | — |

## Tools

DVWA, Kali Linux, Burp Suite Community Edition, Nginx, curl, Python (local HTTP server for RFI test), securityheaders.com.

## Deliverables Checklist

- [x] Security Testing Report (SQLi, XSS, CSRF, LFI/RFI, Burp, Headers — with screenshots)
- [x] GitHub Repo with attack scenarios + mitigation notes
- [x] 8-minute Demo Video (LinkedIn "Featured"): https://www.linkedin.com/feed/update/urn:li:activity:7534301954827739136/

## Disclaimer

This work is for education and is performed only on systems I own, inside an isolated lab. No real systems were scanned or attacked.
