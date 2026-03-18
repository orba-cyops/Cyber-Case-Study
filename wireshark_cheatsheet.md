# 🦈 Wireshark Complete Cheatsheet
> **SOC Analyst's Reference** | Wireshark 4.x (compatible with 3.x)

---

## 1. Core Concepts

| Feature | Detail |
|---|---|
| Type | Open-source network protocol analyzer |
| License | GNU GPL v2 |
| Capture Modes | Real-time (live) and offline (file-based) |
| Protocol Support | 2,000+ protocols natively supported |
| Platforms | Windows, macOS, Linux, FreeBSD, Solaris |
| File Formats | `.pcap`, `.pcapng`, `.cap` |

### What Wireshark Does NOT Do
- ❌ Does **not** block or modify traffic (passive only)
- ❌ Cannot decrypt traffic without the appropriate keys
- ❌ Not an IDS/IPS — no real-time alerts
- ❌ Not a SIEM replacement — it's a deep-dive complement

---

## 2. Interface: Three-Pane Layout

| Pane | Name | Description |
|---|---|---|
| Top | **Packet List** | All packets in order — No., Time, Src, Dst, Protocol, Length, Info |
| Middle | **Packet Details** | Expandable protocol tree (OSI layers) for selected packet |
| Bottom | **Packet Bytes** | Raw hex (left) + ASCII (right). Essential for credential/payload hunting |

### Key Columns (Packet List)
| Column | SOC Use |
|---|---|
| Time | Event timing, beaconing intervals |
| Source / Destination | Identify attacking host, C2 servers |
| Length | Large = possible exfiltration |
| Info | Quick triage without opening details |

---

## 3. OSI Model Reference

| Layer | Name | Protocols | Key Wireshark Fields |
|---|---|---|---|
| 7 | Application | HTTP, DNS, SMTP, FTP, SMB | Payload, commands, headers |
| 6 | Presentation | TLS/SSL, MIME | Encryption params, encoding |
| 5 | Session | NetBIOS, RPC | Session IDs |
| 4 | Transport | TCP, UDP, SCTP | Ports, seq numbers, flags |
| 3 | Network | IP, ICMP, ARP | Src/Dst IPs, TTL, protocol |
| 2 | Data Link | Ethernet, 802.11 | MAC addresses, frame type |
| 1 | Physical | (raw bits) | Not shown in Wireshark |

---

## 4. Capture Filters vs. Display Filters

| Aspect | Capture Filter | Display Filter |
|---|---|---|
| When Applied | At capture time (pre-save) | After capture (post-save) |
| Syntax | **BPF** (Berkeley Packet Filter) | Wireshark filter language |
| Purpose | Reduce file size | Focus view without losing data |
| Reversible? | ❌ No — filtered packets NOT saved | ✅ Yes — remove filter to restore |
| Performance | Kernel-level (efficient) | User-space (slightly heavier) |

---

## 5. Display Filter Syntax

**Format:** `protocol.field operator value`

### Comparison Operators
| Operator | Meaning | Example |
|---|---|---|
| `==` | Equals | `ip.src == 192.168.1.10` |
| `!=` | Not equals | `tcp.port != 80` |
| `>` | Greater than | `frame.len > 1000` |
| `<` | Less than | `tcp.analysis.rtt < 0.01` |
| `contains` | Substring match | `http.host contains "evil"` |
| `matches` | Regex | `dns.qry.name matches ".*\.ru$"` |
| `&&` | AND | `ip.src == x.x.x.x && tcp` |
| `\|\|` | OR | `http \|\| dns` |
| `!` | NOT | `!(arp or dns or icmp)` |

### Essential SOC Display Filters
| Purpose | Filter |
|---|---|
| Filter by IP | `ip.addr == 10.10.10.50` |
| Source IP | `ip.src == 192.168.1.100` |
| Destination IP | `ip.dst == 8.8.8.8` |
| Subnet | `ip.addr == 10.0.0.0/8` |
| TCP port | `tcp.port == 443` |
| Protocol | `http \|\| dns \|\| tls \|\| icmp \|\| smb` |
| SYN only (port scan) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| TCP Resets | `tcp.flags.reset == 1` |
| DNS queries only | `dns.flags.response == 0` |
| HTTP POST | `http.request.method == "POST"` |
| HTTP errors | `http.response.code >= 400` |
| Large packets | `frame.len > 1400` |
| Payload string search | `frame contains "password"` |
| ARP requests | `arp.opcode == 1` |
| Exclude noise | `!(arp or dns or icmp)` |
| TCP anomalies | `tcp.analysis.flags` |

---

## 6. Capture Filters (BPF Syntax)

| Purpose | BPF Filter |
|---|---|
| Specific host | `host 192.168.1.10` |
| Source only | `src host 10.0.0.5` |
| Specific port | `port 443` |
| TCP protocol | `tcp` |
| Combination | `host 192.168.1.10 and port 443` |
| Exclude SSH | `tcp and not port 22` |
| Subnet | `src net 192.168.0.0/24` |

---

## 7. TCP Flag Analysis

| Flag | Hex | Meaning | SOC Significance |
|---|---|---|---|
| SYN | 0x002 | Initiate connection | Port scanning, SYN floods |
| SYN-ACK | 0x012 | Server accepting | Normal handshake |
| ACK | 0x010 | Acknowledgment | Normal data transfer |
| **RST** | 0x004 | Abort connection | **Firewall block, port closed, attacks** |
| FIN | 0x001 | Graceful close | Normal termination |
| PSH | 0x008 | Push data | Data delivery — monitor content |
| URG | 0x020 | Urgent data | Rare; used in legacy attacks |

---

## 8. Statistics Tools

| Tool | Path | SOC Value |
|---|---|---|
| Protocol Hierarchy | Statistics → Protocol Hierarchy | Traffic composition overview — find unexpected protocols |
| Conversations | Statistics → Conversations | All IP-to-IP or port-to-port flows; sort by Bytes |
| Endpoints | Statistics → Endpoints | Host activity ranking; high outbound = possible exfil |
| I/O Graphs | Statistics → I/O Graphs | Visualize beaconing (periodic spikes) |
| Follow Stream | Analyze → Follow | Full session reconstruction (TCP/HTTP/TLS/UDP) |
| Expert Info | Analyze → Expert Information | Automatic anomaly detection by severity |
| Firewall ACL | Tools → Firewall ACL Rules | Generate block rules (Cisco, iptables, pf, etc.) |
| Decode As | Analyze → Decode As | Force-decode traffic on non-standard ports |

---

## 9. Expert Information Severity

| Severity | Color | Examples |
|---|---|---|
| Error | 🔴 Red | Malformed packets, checksum failures, reassembly errors |
| Warning | 🟡 Yellow | TCP retransmissions, duplicate ACKs, window size issues |
| Note | 🔵 Cyan | Out-of-order segments, connection resets |
| Chat | 🔵 Blue | Normal events: SYN, FIN, HTTP requests |

---

## 10. Protocol-Specific Analysis

### DNS — Attack Indicators
- 🚨 Unusually **long domain names** → DNS tunneling (iodine, dnscat2)
- 🚨 **High query rate** to single domain → C2 beaconing via DNS
- 🚨 **TXT record queries** → common DNS tunneling vector
- 🚨 **Rare TLDs** (`.ru`, `.cn`, `.tk`, `.pw`, `.xyz`) → often malicious
- 🚨 **NXDOMAIN storms** → DGA malware probing generated domains

### HTTP — Key Filters
| Field | Filter | SOC Use |
|---|---|---|
| Method | `http.request.method == "POST"` | C2 comms, data submission |
| Host | `http.host contains "evil"` | Target server ID |
| URI | `http.request.uri contains ".exe"` | Malware downloads |
| User-Agent | `http.user_agent contains "PowerShell"` | Scripted malware requests |
| Response | `http.response.code >= 400` | Scanning, errors |
| Auth | `http.authorization` | Extract Basic Auth credentials |

### TLS — Without Decryption
- SNI field (ClientHello) → reveals target domain name
- Cipher suites → weak suites may indicate malware
- Self-signed certs from C2 servers → suspicious
- JA3/JA3S fingerprints → hash of TLS params to fingerprint clients

### ARP — Attack Patterns
- **ARP Spoofing:** multiple MACs claiming same IP → `arp.opcode == 2`
- **Gratuitous ARP:** unsolicited replies updating caches
- **ARP Scanning:** rapid requests to all IPs in subnet → `arp.opcode == 1`

---

## 11. SOC Incident Response Workflow

| Step | Action | Filter / Tool |
|---|---|---|
| 1 | Filter to suspect host | `ip.addr == 10.10.5.42` |
| 2 | Check top conversations | Statistics → Conversations → TCP (sort by Bytes) |
| 3 | Follow suspicious streams | Right-click → Follow → TCP Stream |
| 4 | Analyze DNS activity | `ip.src == 10.10.5.42 && dns` |
| 5 | Look for large outbound | `ip.src == 10.10.5.42 && frame.len > 1200` |
| 6 | Examine HTTP traffic | `ip.src == 10.10.5.42 && http` |
| 7 | Check Expert Information | Analyze → Expert Information |
| 8 | Export relevant packets | File → Export Specified Packets |

---

## 12. Threat Detection Quick Reference

| Attack Type | Key Indicators | Primary Filter |
|---|---|---|
| **Port Scanning** | Many SYN, no ACK back; sequential ports | `tcp.flags.syn==1 && tcp.flags.ack==0` |
| **C2 Beaconing** | Periodic traffic at regular intervals | Statistics → I/O Graphs |
| **Data Exfiltration** | Large outbound packets to single external IP | `frame.len > 1400` |
| **DNS Tunneling** | Long domains; TXT queries; high rate | `dns.qry.name` |
| **ARP Spoofing** | Multiple MACs claiming same IP | `arp.opcode == 2` |
| **Credential Theft** | AUTH/PASS in plaintext protocols | `ftp contains "PASS"` |
| **Lateral Movement** | Admin protocols between internal hosts | `tcp.port == 445` (internal) |

### Credential Detection Filters
```
ftp contains "PASS"
http.authorization
smtp contains "AUTH"
```

### Lateral Movement Filters
```
tcp.port == 445 && ip.src == 10.0.0.0/8 && ip.dst == 10.0.0.0/8   # SMB
tcp.port == 3389                                                      # RDP
tcp.port == 5985 or tcp.port == 5986                                 # WinRM
```

---

## 13. Command-Line Tools

| Tool | Purpose |
|---|---|
| `tshark` | Terminal-based Wireshark; ideal for scripting and large files |
| `dumpcap` | Lightweight capture-only tool for long-running captures |
| `capinfos` | Display metadata about a capture file (duration, count, etc.) |
| `editcap` | Split, merge, and modify capture files |
| `mergecap` | Merge multiple capture files into one |
| `text2pcap` | Convert hex dumps to PCAP format |

### Useful tshark Commands
```bash
# Live capture to file
tshark -i eth0 -w capture.pcap

# Read and apply display filter
tshark -r file.pcap -Y "http.request"

# Extract fields
tshark -r file.pcap -T fields -e ip.src -e ip.dst -e tcp.port

# Top talkers
tshark -r file.pcap -q -z conv,ip

# File metadata
capinfos file.pcap
```

---

## 14. File Formats

| Format | Extension | Notes |
|---|---|---|
| libpcap | `.pcap` | Classic; universally supported |
| PCAP Next Gen | `.pcapng` | Multiple interfaces, comments, metadata |
| Endace ERF | `.erf` | Endace hardware format |
| Vendor formats | `.cap`, `.enc` | Wireshark imports many vendor formats |

---

## 15. TLS Decryption Setup

1. Set `SSLKEYLOGFILE` environment variable in browser/app
2. Go to **Edit → Preferences → Protocols → TLS**
3. Set **(Pre)-Master-Secret log filename** to the key log path
4. Reload the capture — HTTP traffic is now visible inside HTTPS

---

## 16. Menu Quick Reference

| Menu | Key Functions |
|---|---|
| File | Open, Save, Export (CSV/JSON/XML/PCAP), Print |
| Edit | Find/Mark packets, Time reference, Preferences |
| View | Coloring Rules, Time format, Zoom, Pane layout |
| Capture | Options (interfaces, ring buffer, BPF filter), Start/Stop |
| Analyze | Display Filters, Follow Stream, Decode As, Expert Info |
| Statistics | Protocol Hierarchy, Conversations, Endpoints, I/O Graphs |
| Telephony | VoIP analysis, RTP streams, SIP flows |
| Tools | Firewall ACL Rules, Lua console |

---

*Wireshark 4.x — SOC Reference Cheatsheet*
