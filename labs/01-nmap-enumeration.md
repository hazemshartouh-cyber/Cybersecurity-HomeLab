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
