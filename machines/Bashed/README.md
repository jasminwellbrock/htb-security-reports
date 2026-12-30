# Hack The Box – Bashed

<img src="https://cdn.services-k8s.prod.aws.htb.systems/content/machines/avatar/9e4d90d6-f64a-49bf-9082-06f7269225c7.png" width="200">

**Difficulty:** Easy  
**Operating System:** Linux (Ubuntu)  
**Category:** Linux · Web · Privilege Escalation  
**Status:** Rooted

## Overview

Bashed is a Linux penetration testing lab focused on web enumeration, command execution, Linux privilege boundaries, and privilege escalation.

A particularly interesting aspect of this assessment was the absence of an exposed SSH service. The entire investigation was conducted through HTTP requests using `curl` and the exposed PHPBash web shell.

## Attack Path

1. **Reconnaissance:** Nmap service discovery and Nikto web vulnerability scanning.
2. **Initial Access:** Unauthenticated command execution through PHPBash as `www-data`.
3. **User Enumeration:** Linux user, filesystem, and permission enumeration.
4. **User Transition:** Exploitation of an overly permissive sudo configuration to access `scriptmanager`.
5. **Privilege Escalation:** Modification of a writable Python script automatically executed with root privileges.
6. **Root Access:** Verification of root-level code execution using Python's `os.geteuid()` and successful root flag retrieval.

## Key Findings

| Finding | CVSS 3.1 |
|---|---:|
| Unauthenticated PHPBash Remote Command Execution | 9.8 Critical* |
| Overly Permissive Sudo Configuration | 7.8 High |
| Writable Python Script Executed with Root Privileges | 7.8 High |

*Analyst-assigned, provisional score.

## Skills Demonstrated

- Network and Web Enumeration
- PHPBash Analysis
- HTTP-Based Command Execution
- Linux User and Permission Enumeration
- Sudo Misconfiguration Analysis
- Python Script Analysis
- Writable Script Abuse
- Privilege Escalation
- CVSS-Based Vulnerability Assessment
- Technical Security Reporting

## Assessment Report

[**Download the full penetration testing report (PDF)**](./HTB_Bashed_Pentest_Report.pdf)

---

**Platform:** Hack The Box  
**Machine:** Bashed  
**Difficulty:** Easy

This report is based on retired Hack The Box content and is published for educational and professional portfolio purposes.
