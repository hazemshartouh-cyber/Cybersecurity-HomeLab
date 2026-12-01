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
