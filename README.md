# ApexPlanet Cybersecurity & Ethical Hacking Internship

Tasks, labs and project work from my **Cybersecurity & Ethical Hacking** internship at **ApexPlanet Software Pvt. Ltd.** (21 October 2026 - 19 December 2026).

This work also supports my final-semester project (IDP) for the **M.Sc. Cyber Security & Cyber Law** programme at **Marwadi University, Rajkot**.

**Intern:** Talluri Anil Babu
**Offer Letter ID:** APSPL2649190

---

## Progress

| Task | Title | Timeline | Status | Folder |
|---|---|---|---|---|
| 1 | Foundations of Cybersecurity (Foundation & Environment Setup) | Days 1-12 | Completed | [`task-01-foundation-lab/`](task-01-foundation-lab/) |
| 2 | Network Security & Scanning | Days 13-24 | Completed | [`task-02-network-security-scanning/`](task-02-network-security-scanning/) |
| 3 | Web Application Security | Days 25-36 | Completed | [`task-03-web-application-security/`](task-03-web-application-security/) |
| 4 | Exploitation & System Security | Days 37-48 | Completed | [`task-04-exploitation-system-security/`](task-04-exploitation-system-security/) |
| 5 | Capstone Project & Incident Response | Days 49-60 | Pending | `task-05-capstone-incident-response/` |

Each task folder is added as the task is worked on.

## Task 1 Highlights

- Isolated lab in VirtualBox: Kali Linux (attacker) and Metasploitable2 / DVWA (targets) on a private Host-Only network (`192.168.56.0/24`)
- Notes on cybersecurity basics, networking (OSI, TCP/IP, DNS, subnetting, NAT) and cryptography
- Linux command cheat-sheet
- OpenSSL hands-on: AES-256, SHA-256 / MD5, RSA, digital signature, self-signed certificate
- Tool familiarization: Wireshark, Nmap, Burp Suite, Netcat
- Lab Setup Report with screenshots

## Task 2 Highlights

- Passive and active reconnaissance: Whois, Nslookup, Google Dorking, Shodan, ping sweep, banner grabbing
- Nmap TCP/UDP scanning, service version detection, OS detection, HTML scan report
- OpenVAS/GVM vulnerability scan of Metasploitable2 (13 Critical / 9 High / 40 Medium / 6 Low findings)
- Wireshark capture and analysis of HTTP/FTP/DNS traffic and a simulated SYN flood (hping3)
- iptables firewall rule demonstrating a blocked port scan

## Task 3 Highlights

- OWASP Top 10 testing against DVWA at Low, High and Impossible security levels
- SQL Injection: full data dump at Low, still exploitable at High (session-based input), blocked by prepared statements at Impossible
- Stored & Reflected XSS: exploited at Low, Reflected XSS blocked by filtering at High
- CSRF: silent password change at Low via a crafted auto-submitting HTML page, blocked by token validation at High
- Local & Remote File Inclusion: `/etc/passwd` read via LFI; RFI blocked by `allow_url_include=Off`
- Burp Suite: intercepted and modified a live login request; fuzzed the login form with Intruder
- Hardened DVWA's own Nginx config with missing security headers (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy), verified before/after with curl

## Task 4 Highlights

- Full penetration testing workflow: Reconnaissance → Scanning → Exploitation → Post-Exploitation → Reporting
- Metasploit exploitation of the vsftpd 2.3.4 backdoor on Metasploitable2 — unauthenticated root shell obtained both via an automated Meterpreter session and a manual netcat connection
- Password attacks: SSH brute-forced with Hydra (msfadmin/msfadmin found); `/etc/shadow` dumped and 4/6 hashes cracked with John the Ripper
- Social engineering: simulated phishing login page built and demonstrated safely, with awareness training notes (training only, no real credential capture)
- Malware basics: static (file/hashes/strings) and dynamic (strace) analysis of a benign, self-written sample
- System hardening: patches applied (648 packages), iptables SSH rate-limiting + backdoor-port DROP rule, unused service disabled

## Tools

Kali Linux, VirtualBox, Nmap, Wireshark, TCPdump, Burp Suite, Netcat, OpenSSL, Metasploit, Hydra, John the Ripper, strace, iptables, OpenVAS/GVM, DVWA, Nginx, Wazuh SIEM, Python.

## Repository Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── task-01-foundation-lab/
│   ├── README.md
│   ├── notes/
│   ├── linux-cheatsheet.md
│   ├── lab-setup/
│   │   ├── lab-setup-guide.md
│   │   └── screenshots/
│   ├── crypto-demo/
│   ├── video-script.md
│   └── Task1_Lab_Setup_Report.docx
├── task-02-network-security-scanning/
│   ├── README.md
│   ├── notes/
│   ├── lab-guide.md
│   ├── scripts/
│   ├── captures/
│   ├── reports/
│   ├── screenshots/
│   ├── video-script.md
│   └── Task2_Network_Scanning_Report.docx
├── task-03-web-application-security/
│   ├── README.md
│   ├── notes/
│   ├── scripts/
│   ├── screenshots/
│   ├── video-script.md
│   └── Task3_Security_Testing_Report.docx
├── task-04-exploitation-system-security/
│   ├── README.md
│   ├── notes/
│   ├── scripts/
│   ├── screenshots/
│   ├── video-script.md
│   └── Task4_Penetration_Testing_Report.docx
└── task-05-capstone-incident-response/       (coming)
```

## Methodology

Each task follows the same approach: set up or extend the isolated lab, carry out the required technique against my own VMs/applications only, capture evidence as screenshots and tool output, document findings and mitigations in a written report, and record a short demo video summarizing the work. All offensive techniques (scanning, exploitation, password attacks, traffic manipulation) are performed exclusively against systems I own and control (Metasploitable2, DVWA, my own Kali VM) — never against third-party or production systems.

## Disclaimer

This repository is for educational purposes as part of a supervised cybersecurity internship. All testing was performed in an isolated virtual lab against intentionally vulnerable applications I set up myself. No real-world systems were scanned, attacked, or otherwise affected.
