# SMB Enumeration, Vulnerability Scanning & Brute-Force

## Overview
Performed SMB enumeration, vulnerability scanning (MS17-010), custom wordlist generation, and credential brute-forcing against Metasploitable3 targets in the home lab environment.

## Target Summary

| Target IP | Port | OS / Service | Key Findings |
| :--- | :--- | :--- | :--- |
| `172.30.1.21` | 445 | Unix (SMBv1) | SMB signing not required; not vulnerable to MS17-010 |
| `172.30.1.22` | 445 | Windows Server 2008 R2 SP1 x64 | **Vulnerable to MS17-010 (EternalBlue)**; valid Admin creds (`vagrant:vagrant`) |

---

## 1. SMB Version Detection
Used Metasploit's `smb_version` module to identify SMB dialects and OS details.

```bash
sudo msfconsole -q
use auxiliary/scanner/smb/smb_version
set RHOSTS 172.30.1.21,22
run
```
![SMB Version Scan](../screenshots/SMBScans/01-smb-version.png)
![MS17-010 Scan](../screenshots/SMBScans/02-ms17-010-scan.png)
![CeWL Wordlist](../screenshots/SMBScans/03-cewl-wordlist.png)
![SMB Login Success](../screenshots/SMBScans/04-smb-login-bruteforce.png)
