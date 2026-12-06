# Cybersecurity HomeLab

A personal penetration testing and vulnerability assessment home lab built with **VirtualBox**, featuring an isolated virtual network with **Kali Linux** and vulnerable Linux/Windows targets (**Metasploitable 2 & 3**).

## Lab Architecture & Setup

All target machines are isolated on a VirtualBox **Internal Network** (`172.30.1.0/24`) with no direct internet access. Kali Linux uses two adapters: `eth0` (Bridged) for internet/updates and `eth1` (Internal Network) to interact with the targets.

| Machine | OS | Role | IP Address | Network Mode |
| :--- | :--- | :--- | :--- | :--- |
| **Kali Linux** | Linux | Attacker | `172.30.1.20` | Bridged + Internal Network |
| **Metasploitable 2** | Ubuntu Linux | Target 1 | `172.30.1.21` | Internal Network |
| **Metasploitable 3** | Windows Server 2008 R2 | Target 2 | `172.30.1.22` | Internal Network |

<details>
<summary><strong>Click to view VirtualBox Network Adapter Configurations</strong></summary>

### Kali Linux (Adapter 1 - Bridged & Adapter 2 - Internal)
![KaliAdapter1](screenshots/NetworkSetup/KaliAdapter1.png)
![KaliAdapter2](screenshots/NetworkSetup/KaliAdapter2.png)

### Metasploitable 2 (Internal Network)
![Metasploitable2](screenshots/NetworkSetup/Metasploitable2.png)

### Metasploitable 3 - Windows Server 2008 (Internal Network)
![Metasploitable3-win2k8](screenshots/NetworkSetup/Metasploitable3-win2k8.png)

</details>

---

## Labs & Walkthroughs

| # | Topic | Target(s) | Status |
| :--- | :--- | :--- | :--- |
| 01 | [Network Enumeration (Nmap)](labs/01-nmap-enumeration.md) | Metasploitable 2 & 3 | Completed |
| 02 | [SMB Enumeration, MS17-010 & Brute-Force](labs/02-smb-enumeration-bruteforce.md) | Metasploitable 3 (Linux & Windows) | Completed |

---

## Goals
- Build and maintain an isolated virtual network for safe offensive security practice.
- Practice reconnaissance, host discovery, and service enumeration using tools like Nmap and Metasploit.
- Identify, analyze, and exploit common vulnerabilities on both Linux and Windows environments.
- Document commands, troubleshooting steps, and findings clearly for reference.

---

## Disclaimer
All techniques, commands, and testing documented in this repository were performed strictly in a private, isolated home lab for educational purposes only.
