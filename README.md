# Rekall Corporation Penetration Test Report

Penetration test of **Rekall Corporation**, a fictional company, covering its web application, Linux hosts, and Windows hosts. This was my capstone project for the **UC Berkeley Extension Cybersecurity Boot Camp** (2022). The testing was a team capture-the-flag exercise; I wrote this report individually, using the boot camp's report template.

📄 [Read the full report (PDF)](Rekall%20Corporation%20-%20Penetration%20Test%20Report.pdf)

## Scope
- **Web application:** Rekall's public site (192.168.14.35)
- **Linux hosts:** 192.168.13.0/24
- **Windows hosts:** 172.22.117.0/24
- **OSINT:** public records for totalrekall.xyz (WHOIS, certificates) and Rekall's public GitHub

## Findings

| # | Finding | Severity |
|---|---|---|
| 1 | Reflected XSS (Welcome.php) | Medium |
| 2 | Stored XSS (Comments.php) | Medium |
| 3 | Hardcoded credentials in page source (Login.php) | Critical |
| 4 | Command injection in DNS lookup tool (Networking.php) | High |
| 5 | Public OSINT exposure (WHOIS, certificates) | Informational |
| 6 | Open ports and services found by network scan | Informational |
| 7 | Apache Struts RCE vulnerability (Nessus plugin 97610) | Critical |
| 8 | Remote code execution via Tomcat JSP upload bypass | Critical |
| 9 | Shellshock (CGI script) | Critical |
| 10 | Password hash exposed in public GitHub repo, cracked | High |
| 11 | Anonymous FTP login | Critical |
| 12 | SLMail remote buffer overflow | Critical |

**Totals:** 6 Critical · 2 High · 2 Medium · 2 Informational

## Tools used
Nmap/Zenmap, Nessus, Metasploit, John the Ripper, FTP, and OSINT sources (WHOIS lookup, crt.sh)

## What's in the report
Methodology, scope, an executive summary, a severity rating for each finding, screenshot evidence, and specific remediation steps for every finding.

*Revised in November and December 2026 to correct remediation guidance and factual errors, add a scope table, and fix technical wording.*