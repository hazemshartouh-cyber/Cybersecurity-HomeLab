# 01 - Network Enumeration (Nmap)

## 1. Network Interface Verification & Host Discovery

### Commands
```bash
ifconfig
nmap -sn 172.30.1.20/24
```

### Result
![Host Discovery](../screenshots/NmapScans/host-discovery.png)

### Discovered Hosts
- **`172.30.1.1`** — VirtualBox Host / Gateway
- **`172.30.1.20`** — Kali Linux (Attacker)
- **`172.30.1.21`** — Metasploitable 2 (Target 1)
- **`172.30.1.22`** — Metasploitable 3 (Target 2)

### Explanation
- **`ifconfig`**: Checks the network interfaces on Kali Linux to confirm the assigned IP addresses (`eth0` for internet access, and `eth1` at `172.30.1.20` for the isolated lab subnet).
- **`nmap -sn 172.30.1.20/24`**: Performs a Ping Sweep across the `172.30.1.0/24` subnet to discover active hosts without scanning their open ports.


---

## 2. Service & Script Enumeration (Metasploitable 2)

### Command
```bash
nmap -sV -sC 172.30.1.21 -oN metasploitable2-nmap.txt
```

### Explanation
- **`-sV`**: Probes open ports to determine the running services and their exact version numbers.
- **`-sC`**: Runs Nmap's default set of safe discovery and vulnerability scripts against the detected services.
- **`-oN metasploitable2-nmap.txt`**: Saves the scan output in normal text format for documentation and later review.

### Result
- Full scan output: [Metasploitable 2 Nmap Scan](../scans/metasploitable2-nmap.txt)

---

## 3. Nmap Enumeration via Metasploit (`db_nmap`)

### Commands
```bash
msfconsole -q
db_nmap 172.30.1.21
```

### Troubleshooting: `Database not connected`
- **Issue:** Running `db_nmap` inside `msfconsole` returned `[-] Database not connected` because the PostgreSQL service was not running.
- **Fix:** Exited Metasploit, started the PostgreSQL service, and verified the Metasploit database initialization:
```bash
sudo systemctl start postgresql
sudo msfdb init
```
After restarting `msfconsole -q`, `db_nmap 172.30.1.21` ran successfully and discovered 23 open TCP ports on Metasploitable 2.

### Result
![Metasploit db_nmap Scan](../screenshots/NmapScans/dpnmap.png)

### Explanation
- **`msfconsole -q`**: Launches the Metasploit Framework console in quiet mode (hides the startup banner).
- **`db_nmap 172.30.1.21`**: Runs an Nmap scan directly from Metasploit and automatically saves the discovered hosts, open ports, and services into the Metasploit database for easy tracking during exploitation.


---

## 4. Stealth SYN, OS, and Version Scan (Both Targets)

### Command
```bash
db_nmap -sS -O -Pn -sV 172.30.1.21,22
```

### Result
![SYN Scan Part 1](../screenshots/NmapScans/syn-scan-1.png)

![SYN Scan Part 2](../screenshots/NmapScans/syn-scan-2.png)

### Key Findings
- **Metasploitable 2 (`172.30.1.21`):**
  - **OS:** Linux 2.6.X
  - **Notable Services:** `vsftpd 2.3.4` (FTP), `OpenSSH 4.7p1`, `Apache 2.2.8`, `Samba 3.X - 4.X`, `UnrealIRCd`, and an open `Metasploitable root shell` on port `1524`.
- **Metasploitable 3 (`172.30.1.22`):**
  - **OS:** Microsoft Windows Server 2008 R2 / Windows 7
  - **Notable Services:** `Microsoft ftpd`, `Microsoft IIS 7.5`, `SMB` (port `445`), `MySQL 5.5.20`, `Oracle GlassFish 4.0`, and `Elasticsearch REST API 1.1.1` (port `9200`).

### Explanation
- **`-sS` (TCP SYN Scan):** Performs a fast, half-open stealth scan without completing the full TCP handshake.
- **`-O` (OS Detection):** Identifies the operating system running on each target machine.
- **`-Pn` (No Ping):** Skips host discovery and treats targets as online (useful when firewalls block ICMP ping requests).
- **`-sV` (Version Detection):** Probes open ports to identify exact service names and version numbers.
- **`172.30.1.21,22`:** Targets both `172.30.1.21` and `172.30.1.22` in a single command and saves all results to the Metasploit database.

---

## 5. Full TCP Port Scan (`-p-`)

The default Nmap scan only checks the top 1,000 most common ports. Running a full 65,535-port scan revealed additional services running on non-standard high ports.

### Commands
```bash
nmap -p- -T4 172.30.1.21 -oN scans/m2-all-ports.txt
nmap -p- -T4 172.30.1.22 -oN scans/m3-all-ports.txt
```

### Results
- **Metasploitable 2 (`172.30.1.21`):** [Full TCP Scan Output](../scans/m2-all-ports.txt) — **30 open TCP ports** (7 additional ports discovered beyond the top 1,000).
  - **Notable Newly Discovered Ports:** `3632/tcp` (`distccd`), `6697/tcp` (`ircs-u`), `8787/tcp` (`msgsrvr` / Ruby DRb), and high RPC ports (`34852`, `39118`, `53010`, `57159`).
- **Metasploitable 3 (`172.30.1.22`):** [Full TCP Scan Output](../scans/m3-all-ports.txt) — **36 open TCP ports**.
  - **Notable Ports:** `3389/tcp` (RDP), `4848/tcp` (GlassFish Admin), `5985/tcp` & `47001/tcp` (WinRM), `8080/tcp` (HTTP Proxy), `8282`–`8686/tcp` (web/JMX services), `9200/tcp` (Elasticsearch), and Windows ephemeral RPC ports (`49152`–`49248`).

### Explanation
- **`-p-`**: Scans all 65,535 TCP ports instead of only the default 1,000.
- **`-T4`**: Uses an aggressive timing template to speed up the scan on a fast, local virtual network.


---

## 6. UDP Port Enumeration (Metasploitable 2)

UDP services are often overlooked during reconnaissance, so a targeted scan of the top 20 UDP ports was performed.

### Command
```bash
sudo nmap -sU --top-ports 20 172.30.1.21 -oN scans/ms2-udp.txt
```

### Result
- **Metasploitable 2 UDP Scan:** [UDP Top 20 Output](../scans/ms2-udp.txt)
- **Open / Open|Filtered Ports:**
  - `53/udp` (`domain` — Open)
  - `137/udp` (`netbios-ns` — Open)
  - `68/udp` (`dhcpc`), `69/udp` (`tftp`), `138/udp` (`netbios-dgm`) — `open|filtered`

### Explanation
- **`-sU`**: Performs a UDP scan (requires root privileges via `sudo`).
- **`--top-ports 20`**: Limits the scan to the 20 most common UDP ports since full UDP scans are very slow.

---

## 7. Attack Surface Analysis & Next Steps

Based on the enumeration results across both targets, the highest-priority entry points for vulnerability assessment and exploitation are:

| Target | Port / Service | Security Relevance |
| :--- | :--- | :--- |
| **Metasploitable 2** | `1524/tcp` (ingreslock) | Exposed root bindshell requiring no authentication (immediate manual exploitation). |
| **Metasploitable 2** | `21/tcp` (`vsftpd 2.3.4`) & `445/tcp` (`Samba 3.0.20`) | Known critical Remote Code Execution (RCE) vulnerabilities and anonymous FTP access. |
| **Metasploitable 2** | `3632/tcp` (`distccd`) & `8787/tcp` | Newly discovered high-port services commonly vulnerable to remote command execution. |
| **Metasploitable 3** | `9200/tcp` (Elasticsearch) & `4848/tcp` (GlassFish) | High-value Windows application services frequently vulnerable to RCE and authentication bypass. |
| **Metasploitable 3** | `445/tcp` (SMB) & `5985/tcp` (WinRM) | Key Windows lateral movement and remote administration services to enumerate further. |

**Next Step:** Proceed to **Lab 02 (Vulnerability Assessment & Web/SMB Enumeration)** using Nmap NSE `vuln` scripts, `searchsploit`, `nikto`, `gobuster`, and `enum4linux` to validate these attack paths.
