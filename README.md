# Cybersecurity HomeLab

A personal homelab built with VirtualBox to practice penetration testing and vulnerability assessment using Kali Linux and Metasploitable.

## Lab Setup

| Machine | Role | IP Address |
| :--- | :--- | :--- |
| **Kali Linux** | Attacker | `172.30.1.20` |
| **Metasploitable 2** | Target 1 | `172.30.1.21` |
| **Metasploitable 3** | Target 2 | `172.30.1.22` |

## Goals
- Build and configure an isolated virtual network for safe security testing.
- Practice network enumeration and host discovery using tools like Nmap.
- Identify and exploit common vulnerabilities on Linux and Windows targets.
- Document commands, scan results, and explanations clearly for future reference.



## Disclaimer
All techniques, commands, and testing documented in this repository were performed strictly in a private, isolated home lab for educational purposes only.


### Kali Setup
![KaliAdapter1](screenshots/NetworkSetup/KaliAdapter1.png)

![KaliAdapter2](screenshots/NetworkSetup/KaliAdapter2.png)

### Metasploitable2 Setup
![Metasploitable2](screenshots/NetworkSetup/Metasploitable2.png)

### Metasploitable3-win2k8 Setup
![Metasploitable3-win2k8](screenshots/NetworkSetup/Metasploitable3-win2k8.png)

## Labs & Walkthroughs
- [01 - Network Enumeration (Nmap)](labs/01-nmap-enumeration.md)
