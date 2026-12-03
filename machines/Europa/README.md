# Europa

Security assessment report for the retired Hack The Box machine **Europa**.

## Overview

This report documents an authorized, black-box assessment of the retired Hack The Box machine Europa. The assessment covered network and web application enumeration, SQL Injection in the administrative login, authenticated testing of the OpenVPN Configuration Generator, remote command execution, and Linux privilege escalation through a misconfigured cron-job dependency.

## Findings

| Severity | Finding | CVSS v3.1 |
|---|---|---:|
| Critical | Unsafe PHP regular-expression replacement evaluation leading to RCE | 9.9 |
| High | SQL Injection in the administrative login | 7.5 |
| High | Writable cron-job dependency enabling root privilege escalation | 7.8 |

CVSS Base Scores are analyst estimates for the demonstrated lab conditions, not vendor-assigned CVE scores. The exact PHP runtime version and application source code were not obtained; the legacy /e behavior is documented based on observed exploitation rather than source-code confirmation.

## Attack Path

```text
Service Enumeration
        ↓
SQL Injection in Login
        ↓
Database Enumeration and Credential Recovery
        ↓
Administrative Portal Access
        ↓
PHP Regex Evaluation / Remote Code Execution
        ↓
Reverse Shell as www-data
        ↓
Root Cron Job Enumeration
        ↓
Group-Writable Cron Dependency Directory
        ↓
Root Command Execution
```

## Skills Demonstrated

- Network and Service Enumeration
- Web Application Reconnaissance
- SQL Injection Testing
- Database Enumeration
- Burp Suite and sqlmap
- PHP Regular Expression Analysis
- Remote Code Execution
- Reverse Shell Handling
- Linux Post-Exploitation Enumeration
- Cron Job and File Permission Analysis
- Linux Privilege Escalation
- CVSS v3.1 Risk Assessment
- Technical Security Reporting

## Report

**[View the Full Security Assessment Report](./HTB_Europa_Security_Assessment_Report.pdf)**

The PDF includes the executive summary, scope and methodology, detailed findings, CVSS vectors, evidence screenshots, impact analysis, and remediation recommendations. The root flag value is redacted.

---

**Platform:** Hack The Box  
**Type:** Machine  
**Status:** Retired  
**Focus:** Web Application Security · SQL Injection · PHP RCE · Linux Privilege Escalation
