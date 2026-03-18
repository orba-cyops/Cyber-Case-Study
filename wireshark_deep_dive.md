# Wireshark Deep Dive: A Complete SOC Analyst's Guide

---

## Table of Contents

1. [What is Wireshark?](#1-what-is-wireshark)
2. [Foundation Concepts](#2-foundation-concepts)
3. [Complete Wireshark Architecture](#3-complete-wireshark-architecture)
4. [Comprehensive Interface and Navigation](#4-comprehensive-interface-and-navigation)
5. [Statistics, Analysis Features, and Advanced Tools](#5-statistics-analysis-features-and-advanced-tools)
6. [Filtering Techniques](#6-filtering-techniques)
7. [Network Protocol Analysis](#7-network-protocol-analysis)
8. [Practical SOC Applications](#8-practical-soc-applications)
9. [Hands-On Labs](#9-hands-on-labs)
10. [Knowledge Check & Review](#10-knowledge-check--review)

---

## 1. What is Wireshark?

Wireshark is the world's most widely used **open-source network protocol analyzer**. Originally created in 1998 under the name *Ethereal*, it was renamed Wireshark in 2006 and has since become the industry-standard tool for network traffic analysis, troubleshooting, and security investigation.

### Core Definition

At its heart, Wireshark is a **packet sniffer** — a tool that captures data packets traveling across a network interface and presents them in a human-readable format. Rather than seeing raw bits and bytes, analysts can examine each packet layer by layer, revealing source/destination IPs, ports, protocol details, payloads, and timing information.

### Key Characteristics

| Feature | Detail |
|---|---|
| **Type** | Open-source network protocol analyzer |
| **License** | GNU GPL v2 |
| **Capture Mode** | Real-time (live) and offline (file-based) |
| **Protocol Support** | 2,000+ protocols natively supported |
| **Platform Support** | Windows, macOS, Linux, FreeBSD, Solaris |
| **File Formats** | .pcap, .pcapng, .cap, and many others |
| **Primary Use Cases** | Troubleshooting, security analysis, protocol education, development |

### What Wireshark Does

- **Captures** raw packets from a live network interface (Ethernet, Wi-Fi, loopback, VPN tunnels, etc.)
- **Decodes** each packet according to the protocols used, presenting structured field-by-field details
- **Filters** traffic to focus only on relevant packets using powerful filter expressions
- **Reconstructs** higher-level flows such as TCP streams, HTTP sessions, and DNS conversations
- **Exports** data in various formats for further analysis or reporting
- **Colorizes** packets by protocol or condition for rapid visual identification

### What Wireshark Does NOT Do

- It does **not** block or alter traffic — it is a **passive** analysis tool
- It cannot decrypt traffic it doesn't have keys for (unless keys are provided)
- It is not an Intrusion Detection/Prevention System (IDS/IPS)
- It does not alert in real-time the way a SIEM does

---

## 2. Foundation Concepts

### 2.1 Packet Capture Fundamentals

When a packet arrives at a network interface, Wireshark's capture engine places the interface into **promiscuous mode** (or monitor mode for Wi-Fi). In this mode, the adapter captures **all** packets it sees on the wire, not just those addressed to the local machine.

#### Capture File Formats

- **PCAP (.pcap)** — The traditional libpcap format, universally supported
- **PCAPNG (.pcapng)** — Next-generation format supporting multiple interfaces, comments, and enhanced metadata
- **ERF, RIFF, CAP** — Vendor-specific formats that Wireshark can import

### 2.2 The OSI Model in Wireshark

Wireshark dissects every packet according to the OSI model layers. Understanding this is critical for SOC analysts:

| OSI Layer | Layer Name | Example Protocols | Wireshark Detail |
|---|---|---|---|
| Layer 7 | Application | HTTP, DNS, SMTP, FTP, SMB | Payload data, application commands |
| Layer 6 | Presentation | TLS/SSL, MIME | Encryption, encoding |
| Layer 5 | Session | NetBIOS, RPC | Session establishment |
| Layer 4 | Transport | TCP, UDP, SCTP | Ports, sequence numbers, flags |
| Layer 3 | Network | IP, ICMP, ARP | Source/destination IPs, TTL |
| Layer 2 | Data Link | Ethernet, 802.11 | MAC addresses, frame type |
| Layer 1 | Physical | (raw bits) | Not displayed |

### 2.3 Core Purpose

Wireshark serves four primary purposes in professional environments:

1. **Troubleshooting** — Diagnose connectivity issues, latency problems, retransmissions, and application errors
2. **Security Analysis** — Detect intrusions, exfiltration, malware C2 communication, reconnaissance, and policy violations
3. **Protocol Education** — Understand exactly how network protocols behave in real environments
4. **Development & QA** — Verify that applications are communicating correctly with backends or APIs

### 2.4 SOC-Specific Value

In a Security Operations Center, Wireshark is used to:

- **Validate SIEM/IDS alerts** — Confirm whether an alert corresponds to genuine malicious traffic
- **Investigate incidents** — Examine packet-level evidence during a breach investigation
- **Analyze malware behavior** — Understand what a malicious process is transmitting
- **Hunt threats** — Proactively search captured traffic for indicators of compromise (IOCs)
- **Build detection content** — Understand protocol behavior to write better detection rules

---

## 3. Complete Wireshark Architecture

### 3.1 Core Engine Components

Wireshark is composed of several integrated subsystems that work together to capture, decode, and present network data.

#### 3.1.1 Packet Dissection Engine

The dissection engine is Wireshark's core. When a packet is captured, the engine:

1. Identifies the **link-layer type** (Ethernet, Wi-Fi, etc.)
2. Passes the frame to the appropriate **Level 2 dissector**
3. Each dissector reads its portion of the packet and hands off to the **next-layer dissector**
4. This chain continues until no further dissection is possible
5. The result is a complete, hierarchical breakdown of the packet

This process is called **dissector chaining** and is how Wireshark achieves layer-by-layer protocol decoding.

#### 3.1.2 Protocol Decoders (Dissectors)

Wireshark includes **2,000+ built-in protocol dissectors**. Each dissector:

- Knows the structure of its protocol (header fields, field sizes, value meanings)
- Can heuristically identify protocols not on standard ports (e.g., HTTP on port 8080)
- Can be enabled or disabled individually via **Analyze → Enabled Protocols**
- Can be overridden to force decode a packet as a specific protocol (**Decode As** feature)

Common protocol dissectors used in SOC work:

| Protocol | Layer | Key Fields Decoded |
|---|---|---|
| **Ethernet II** | L2 | Source/Dest MAC, EtherType |
| **ARP** | L2/L3 | Sender/Target IP & MAC, Operation |
| **IP** | L3 | Src/Dst IP, TTL, Protocol, Fragmentation |
| **ICMP** | L3 | Type, Code, Checksum |
| **TCP** | L4 | Ports, Seq/Ack, Flags (SYN/ACK/RST/FIN), Window size |
| **UDP** | L4 | Ports, Length, Checksum |
| **DNS** | L7 | Query name, Type (A/AAAA/MX/TXT), Answers |
| **HTTP** | L7 | Method, URI, Host, Status codes, Headers |
| **TLS** | L6/L7 | Handshake type, Cipher suites, Certificates |
| **SMB/SMB2** | L7 | Command, File path, User, Tree |
| **DHCP** | L7 | Message type, Client ID, Offered IP, Options |

#### 3.1.3 Capture Interfaces

Wireshark interacts with the network through two capture libraries:

- **libpcap** (Linux/macOS) — The standard packet capture library
- **WinPcap / Npcap** (Windows) — The Windows equivalent; Npcap is the modern replacement supporting loopback capture and Wi-Fi monitor mode

The **Capture Interfaces** dialog shows all available interfaces with live sparkline traffic graphs, helping analysts quickly identify which interface carries the traffic of interest.

#### 3.1.4 Expert Information System

Wireshark's built-in **Expert Information** system automatically flags noteworthy conditions:

| Severity | Color | Examples |
|---|---|---|
| **Error** | Red | Malformed packets, checksum failures, reassembly errors |
| **Warning** | Yellow | TCP retransmissions, duplicate ACKs, window size issues |
| **Note** | Cyan | TCP segment out of order, connection resets |
| **Chat** | Blue | Normal connection events (SYN, FIN, HTTP requests) |

Access via **Analyze → Expert Information** or the status bar indicator at the bottom left of the window.

### 3.2 Supporting Tools

Wireshark ships with several command-line companions:

| Tool | Purpose |
|---|---|
| **tshark** | Terminal-based Wireshark; ideal for scripting and large-file processing |
| **dumpcap** | Lightweight capture-only tool; used for long-running captures |
| **capinfos** | Displays metadata about a capture file |
| **editcap** | Splits, merges, and modifies capture files |
| **mergecap** | Merges multiple capture files into one |
| **text2pcap** | Converts hex dumps to PCAP format |

---

## 4. Comprehensive Interface and Navigation

### 4.1 The Three-Pane Design

Wireshark's main window is organized into three vertically stacked panes, each serving a distinct purpose.

```
+--------------------------------------------------+
|  MENU BAR & TOOLBAR                              |
+--------------------------------------------------+
|  DISPLAY FILTER BAR                              |
+--------------------------------------------------+
|                                                  |
|  PANE 1: PACKET LIST (Summary)                   |
|  One row per packet | Columns: No., Time, Src,   |
|  Dst, Protocol, Length, Info                     |
|                                                  |
+--------------------------------------------------+
|                                                  |
|  PANE 2: PACKET DETAILS (Tree)                   |
|  Expandable protocol layers showing each field   |
|                                                  |
+--------------------------------------------------+
|                                                  |
|  PANE 3: PACKET BYTES (Hex + ASCII)              |
|  Raw bytes of selected packet                    |
|                                                  |
+--------------------------------------------------+
|  STATUS BAR                                      |
+--------------------------------------------------+
```

#### Pane 1 — Packet List

The top pane displays all captured packets in chronological order. Default columns include:

- **No.** — Packet sequence number in the capture
- **Time** — Timestamp (configurable: absolute time, relative time, delta from previous)
- **Source** — Source IP or MAC address
- **Destination** — Destination IP or MAC address
- **Protocol** — Highest-layer protocol identified
- **Length** — Total packet length in bytes
- **Info** — Protocol-specific summary (e.g., "GET /index.html HTTP/1.1")

Packets are **color-coded** by default (configurable via **View → Coloring Rules**):
- Green: TCP traffic
- Light blue: UDP traffic
- Dark blue: DNS
- Black: Packets with errors (bad checksums, malformed)
- Yellow: ARP and routing protocols

#### Pane 2 — Packet Details

The middle pane displays the selected packet's protocol tree. Each row is an expandable node:

```
▼ Frame 42: 74 bytes on wire
  ▼ Ethernet II, Src: 00:0c:29:xx:xx:xx, Dst: 00:50:56:xx:xx:xx
      Destination: 00:50:56:xx:xx:xx
      Source: 00:0c:29:xx:xx:xx
      Type: IPv4 (0x0800)
  ▼ Internet Protocol Version 4, Src: 192.168.1.10, Dst: 93.184.216.34
      Version: 4
      Header Length: 20 bytes
      Total Length: 60
      TTL: 64
      Protocol: TCP (6)
  ▼ Transmission Control Protocol, Src Port: 54321, Dst Port: 443
      Sequence Number: 1
      Acknowledgment Number: 0
      Flags: 0x002 (SYN)
```

**Key interaction:** clicking any field in Pane 2 **highlights the corresponding bytes** in Pane 3, enabling precise byte-level inspection.

#### Pane 3 — Packet Bytes

The bottom pane shows the raw packet in two columns:

- **Left column:** Hexadecimal representation
- **Right column:** ASCII representation (printable characters shown; others replaced with `.`)

This pane is essential for:
- Spotting plaintext credentials in unencrypted protocols
- Identifying shellcode or encoded payloads
- Verifying field values that dissectors might misinterpret

### 4.2 The Toolbar

The main toolbar provides quick access to the most common operations:

| Button Group | Buttons | Function |
|---|---|---|
| **Capture** | Start, Stop, Restart | Control live packet capture |
| **Navigation** | First, Prev, Next, Last, Go to packet | Navigate through packets |
| **Zoom** | Zoom In/Out, Normal Size | Adjust font size |
| **Color** | Colorize conversation | Highlight a conversation with color |
| **Find** | Find packet | Search for packets by content or filter |
| **Marks** | Mark/Unmark packet | Flag packets for reference |

### 4.3 The Menu System

#### File Menu
- Open, Save, Export (as PCAP, CSV, JSON, XML, plain text)
- Print packets
- Recent captures

#### Edit Menu
- Find/Mark packets
- Set time reference
- Preferences (global configuration)

#### View Menu
- Coloring Rules — Define color schemes based on filter expressions
- Time display format — Switch between relative, absolute, UTC
- Zoom and font settings
- Pane layout configuration

#### Capture Menu
- **Options** — Configure interfaces, file rotation, capture filters, ring buffers
- **Start/Stop/Restart** — Control the capture engine
- **Capture Filters** — Manage BPF capture filter library

#### Analyze Menu
- **Display Filters** — Manage display filter library
- **Apply/Prepare as Filter** — Right-click shortcut to filter by field value
- **Enabled Protocols** — Enable or disable specific dissectors
- **Decode As** — Force a dissector onto a port/payload
- **Expert Information** — Show the expert analysis panel
- **Follow Stream** — Reconstruct TCP/UDP/HTTP/TLS streams

#### Statistics Menu *(covered in detail in Section 5)*

#### Telephony Menu
- VoIP calls analysis, RTP streams, SIP flows

#### Wireless Menu
- 802.11 WLAN statistics

#### Tools Menu
- Firewall ACL Rules
- Lua console (scripting)
- External tool integrations

#### Help Menu
- Manual, online documentation
- About (version information)

### 4.4 The Status Bar

The status bar at the bottom of the window provides real-time information:

- **Left:** Expert information indicator (click to open expert panel)
- **Center:** Current packet position and total packet count; active filter status
- **Right:** Capture profile in use; interface name during live capture

---

## 5. Statistics, Analysis Features, and Advanced Tools

### 5.1 Statistics Menu

#### 5.1.1 Protocol Hierarchy

**Statistics → Protocol Hierarchy**

This dialog presents a tree view of all protocols seen in the capture, showing:

- **Packet count** per protocol
- **Percentage** of total packets
- **Byte count** and percentage

Use cases:
- Quickly understand what traffic types dominate a capture
- Identify unusual protocols that shouldn't be present (e.g., IRC, Tor, unusual UDP ports)
- Assess the volume of encrypted vs. unencrypted traffic

#### 5.1.2 Conversations

**Statistics → Conversations**

Displays all unique communication pairs (bidirectional flows), organized by protocol layer:

- **Ethernet** — MAC-to-MAC conversations
- **IPv4 / IPv6** — IP-to-IP conversations
- **TCP** — Full 5-tuple conversations (Src IP:Port ↔ Dst IP:Port)
- **UDP** — Same as TCP

Columns include: packet count, byte count, duration, bits/sec, and relative start time.

**SOC Use Case:** Quickly identify which IP pairs are generating the most traffic. Anomalously high volumes to a single external IP can indicate data exfiltration.

> **Answer to "Where can I view all the chatter between IPs?"** → **Statistics → Conversations → IPv4 tab**

#### 5.1.3 Endpoints

**Statistics → Endpoints**

Similar to Conversations, but lists individual hosts rather than pairs. For each endpoint, shows:

- Total packets sent and received
- Total bytes sent and received
- GeoIP information (country, city, ASN — if GeoIP databases are installed)

**SOC Use Case:** Identify the most active hosts. Spot internal hosts communicating with suspicious external IPs or on unusual ports.

#### 5.1.4 I/O Graphs

**Statistics → I/O Graphs**

Displays a time-series graph of packet or byte rates across the capture duration. Features:

- Multiple configurable graph lines (each with its own filter expression)
- Adjustable time intervals (1ms to 1 min)
- Supports bit/s, packet/s, or bytes/s on the Y-axis
- Saveable graph configurations

**SOC Use Case:** Visualize traffic bursts, identify periodic beaconing (malware C2 often communicates at regular intervals), spot DDoS floods or port scan patterns.

#### 5.1.5 Flow Graph

**Statistics → Flow Graph**

Generates a sequence diagram showing the temporal flow of packets between hosts. Supports TCP flows, UDP flows, or all packets. Ideal for understanding handshake sequences, protocol exchanges, and timing of events.

#### 5.1.6 Service Response Time

**Statistics → Service Response Time**

Measures request-response timing for specific application protocols (DNS, HTTP, LDAP, SMB, etc.). Generates a table of response time statistics (min, max, mean, median).

**Use Case:** Identify slow server responses that could indicate resource exhaustion or deliberate throttling.

### 5.2 Analysis Tools

#### 5.2.1 Expert Information

**Analyze → Expert Information**

A dedicated panel that automatically categorizes notable conditions found in the capture:

```
Errors   [Red]    — Malformed packets, illegal field values
Warnings [Yellow] — TCP retransmissions, window problems, sequence issues
Notes    [Cyan]   — Out-of-order segments, resets, fast retransmits
Chat     [Blue]   — Normal session events
```

Double-clicking any entry jumps to the relevant packet in the Packet List pane.

#### 5.2.2 Follow Stream

**Analyze → Follow → TCP Stream / UDP Stream / HTTP Stream / TLS Stream**

Reconstructs the full conversation between two endpoints for a given connection. The output shows:

- Data sent in one direction (typically red)
- Data sent in the other direction (typically blue)
- Display modes: ASCII, C Arrays, Hex Dump, Raw, YAML

**SOC Use Case:**
- Follow an HTTP stream to see full request and response, including any posted credentials or downloaded content
- Follow a TLS stream to see the handshake (cannot see payload without the keys)
- Spot plaintext credentials, suspicious user-agents, or encoded payloads

#### 5.2.3 Decode As

**Analyze → Decode As**

Forces Wireshark to apply a specific dissector to traffic that it might not recognize (e.g., custom malware C2 using a non-standard port, or legitimate application using non-standard ports).

Example: Force traffic on port 4444 to be decoded as HTTP.

### 5.3 Advanced Features

#### 5.3.1 Firewall ACL Rules

**Tools → Firewall ACL Rules**

Given a selected packet, Wireshark generates firewall rule syntax to block or allow that traffic. Supports:

- Cisco IOS (`access-list` syntax)
- iptables (Linux)
- Windows Firewall (netsh)
- pf (BSD/macOS)
- IP Filter

**SOC Use Case:** When an analyst confirms malicious traffic, they can instantly generate a firewall rule to block it.

#### 5.3.2 Protocol Dissection Preferences

Each protocol dissector has configurable preferences accessible via **Edit → Preferences → Protocols**. Examples:

- **HTTP:** Configure non-standard ports for HTTP dissection
- **TLS:** Load pre-master-secret log files for decryption
- **DNS:** Enable/disable DNS name resolution
- **TCP:** Enable/disable sequence number analysis and out-of-order detection

#### 5.3.3 GeoIP Integration

When MaxMind GeoIP databases are installed and configured, Wireshark adds geolocation information to IP address fields. This displays country, city, and ASN data directly in the packet details.

#### 5.3.4 TLS Decryption

If the pre-master secret or session keys are available (e.g., from a browser configured with `SSLKEYLOGFILE`), Wireshark can decrypt TLS traffic:

- Go to **Edit → Preferences → Protocols → TLS**
- Set the path to the key log file
- Decrypted payloads appear in a new layer called `Decrypted TLS`

#### 5.3.5 Performance Tools for Large Files

Large capture files (1GB+) can slow Wireshark significantly. Best practices:

- Use **editcap** to split large files into smaller time-based segments
- Apply a **capture filter** rather than a display filter to reduce file size
- Use **tshark** for command-line batch processing of large files
- Enable **ring buffer** captures with size/time limits

---

## 6. Filtering Techniques

Filtering is one of the most powerful and essential skills in Wireshark. There are two distinct filter types.

### 6.1 Capture Filters vs. Display Filters

| Aspect | Capture Filter | Display Filter |
|---|---|---|
| **When Applied** | At capture time (before packets are saved) | After capture (packets already in memory) |
| **Syntax** | BPF (Berkeley Packet Filter) syntax | Wireshark's own filter language |
| **Purpose** | Reduce file size; capture only relevant traffic | Focus the view without losing data |
| **Reversible?** | No — filtered packets are NOT saved | Yes — removing the filter shows all packets |
| **Performance** | More efficient (processed in kernel) | Slightly heavier (processed in user space) |

### 6.2 Display Filter Syntax

Display filters use the format: `protocol.field operator value`

#### 6.2.1 Basic Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equals | `ip.src == 192.168.1.10` |
| `!=` | Not equals | `tcp.port != 80` |
| `>` | Greater than | `frame.len > 1000` |
| `<` | Less than | `tcp.analysis.rtt < 0.01` |
| `>=` | Greater or equal | `ip.ttl >= 128` |
| `contains` | Contains string | `http.host contains "evil"` |
| `matches` | Regex match | `dns.qry.name matches ".*\.ru$"` |

#### 6.2.2 Logical Operators

| Operator | Symbol | Example |
|---|---|---|
| AND | `&&` or `and` | `ip.src == 192.168.1.1 && tcp.port == 443` |
| OR | `\|\|` or `or` | `tcp.port == 80 \|\| tcp.port == 443` |
| NOT | `!` or `not` | `!arp` |

#### 6.2.3 Essential SOC Display Filters

```
# Filter by IP address
ip.addr == 10.10.10.50
ip.src == 192.168.1.100
ip.dst == 8.8.8.8

# Filter by subnet
ip.addr == 10.0.0.0/8

# Filter by port
tcp.port == 443
udp.port == 53

# Filter by protocol
http
dns
tls
icmp
arp
smtp
ftp
smb

# TCP flags (SYN scan detection)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# TCP RST (connection resets — possible scanning or firewall blocks)
tcp.flags.reset == 1

# DNS queries only (no responses)
dns.flags.response == 0

# HTTP POST requests (credential submission, data upload)
http.request.method == "POST"

# HTTP 4xx/5xx errors
http.response.code >= 400

# Large packets (potential data exfiltration)
frame.len > 1400

# Packets with specific string in payload
frame contains "password"
frame contains "cmd.exe"

# Show only packets with errors
tcp.analysis.flags

# ARP who-has (ARP scanning)
arp.opcode == 1

# ICMP only
icmp

# Exclude common traffic to reduce noise
!(arp or dns or icmp)

# Combine to find specific connection
ip.src == 10.0.0.5 && tcp.dstport == 4444
```

### 6.3 Capture Filter Syntax (BPF)

BPF syntax is simpler but less expressive than display filters:

```
# By host
host 192.168.1.10

# By source or destination
src host 10.0.0.5
dst host 8.8.8.8

# By port
port 80
port 443
src port 53

# By protocol
tcp
udp
icmp
arp

# Combinations
host 192.168.1.10 and port 443
tcp and not port 22
src net 192.168.0.0/24
```

### 6.4 Colorization Rules

**View → Coloring Rules** allows defining custom color rules based on display filter expressions. Rules are evaluated from top to bottom; the first matching rule wins.

Recommended SOC colorization additions:

| Color | Filter | Meaning |
|---|---|---|
| Red background | `tcp.flags.reset == 1` | TCP Resets |
| Orange | `tcp.analysis.retransmission` | Retransmissions |
| Purple | `dns.flags.response == 0 && dns.qry.name matches ".*\.(ru\|cn\|tk)$"` | Suspicious TLDs |
| Dark Red | `icmp.type == 8` | ICMP Echo (ping) |

### 6.5 Find and Mark

**Edit → Find Packet (Ctrl+F)** — Search for packets by:
- Display filter expression
- Hex value
- String (case-sensitive or insensitive)
- Regular expression

**Mark/Unmark Packet (Ctrl+M)** — Flag specific packets for reference. Marked packets are highlighted and can be exported separately.

---

## 7. Network Protocol Analysis

### 7.1 TCP Analysis

TCP is the backbone of most application traffic. Key fields and their SOC significance:

#### TCP Flags

| Flag | Hex | Meaning | SOC Significance |
|---|---|---|---|
| SYN | 0x002 | Initiate connection | SYN flood, port scanning |
| SYN-ACK | 0x012 | Server accepting | Normal handshake |
| ACK | 0x010 | Acknowledgment | Normal operation |
| RST | 0x004 | Abort connection | Firewall block, port closed, anomaly |
| FIN | 0x001 | Graceful close | Normal termination |
| PSH | 0x008 | Push data immediately | Data transfer |
| URG | 0x020 | Urgent data | Rare; used in some attacks |

#### TCP Sequence Number Analysis

Wireshark's TCP sequence analysis automatically detects:

- **Retransmissions** — Packet re-sent after timeout (network issue or loss)
- **Duplicate ACKs** — Out-of-order delivery detected
- **Fast Retransmit** — Three duplicate ACKs trigger immediate retransmission
- **Zero Window** — Receiver buffer full; sender must pause
- **Window Update** — Receiver notifying of new available buffer space

### 7.2 DNS Analysis

DNS is a frequent target in attacks (tunneling, DGA, exfiltration). Key things to look for:

- **Query Type:** A (IPv4), AAAA (IPv6), MX (mail), TXT (often abused), CNAME, NS
- **Unusually long domain names** (may indicate DNS tunneling or DGA)
- **High query rate to single domain** (beaconing via DNS)
- **TXT record queries** (common for DNS tunneling tools like iodine, dnscat2)
- **Queries to rare TLDs** (.ru, .cn, .tk, .pw, .xyz)
- **NXDOMAIN storms** (DGA malware probing generated domains)

**Key display filter:** `dns.qry.name contains "suspicious"`

### 7.3 HTTP Analysis

Even with HTTPS prevalence, HTTP remains common internally and in malware.

Key fields:
- `http.request.method` — GET, POST, PUT, DELETE, HEAD
- `http.host` — Target hostname
- `http.request.uri` — URL path
- `http.user_agent` — Client identification (PowerShell user-agents are suspicious)
- `http.response.code` — 200 OK, 301/302 redirects, 404 Not Found, 500 errors
- `http.cookie` — Session cookies (potentially sensitive)
- `http.authorization` — Base64-encoded Basic Auth credentials

### 7.4 TLS/HTTPS Analysis

Even without decryption, TLS metadata reveals useful information:

- **Server Name Indication (SNI)** — The target domain, even over HTTPS (visible in ClientHello)
- **Certificate Subject/Issuer** — Self-signed certs from C2 servers are suspicious
- **Certificate validity period** — Very short or very long validity is unusual
- **Cipher suites** — Weak or non-standard suites indicate older clients or malware
- **JA3/JA3S fingerprinting** — Hash of TLS parameters used to fingerprint clients and servers

### 7.5 ICMP Analysis

- **Type 8 / Code 0** — Echo Request (ping)
- **Type 0 / Code 0** — Echo Reply (ping response)
- **Type 3** — Destination Unreachable (various codes)
- **Type 11** — Time Exceeded (TTL expired; used in traceroute)

**ICMP Tunneling:** Attackers sometimes hide data in ICMP payload fields. Look for ICMP packets with unusually large payloads (normal ping payload is 32–56 bytes).

### 7.6 ARP Analysis

ARP operates at Layer 2 and maps IP addresses to MAC addresses.

**ARP Spoofing (Man-in-the-Middle):**
- Look for multiple ARP replies from different MACs claiming the same IP
- Look for gratuitous ARP packets (unsolicited ARP replies updating the network's ARP cache)
- Filter: `arp.opcode == 2` to show only ARP replies

---

## 8. Practical SOC Applications

### 8.1 Network Monitoring

**Scenario:** Establish a traffic baseline and detect deviations.

**Workflow:**
1. Capture traffic during normal business hours
2. Use **Protocol Hierarchy** to document normal protocol mix
3. Use **Conversations** and **Endpoints** to document normal top-talkers
4. In future captures, compare against the baseline
5. Flag deviations: new protocols, new external IPs, unusual port combinations

### 8.2 Incident Response

**Scenario:** A SIEM alert fires for a potentially compromised host at `10.10.5.42`.

**Step-by-step Wireshark Investigation:**

1. **Filter to the host:**
   ```
   ip.addr == 10.10.5.42
   ```

2. **Check Conversations:** Go to Statistics → Conversations → TCP. Sort by bytes to find the heaviest connections.

3. **Follow suspicious streams:** Right-click a suspicious packet → Follow → TCP Stream. Read the raw conversation.

4. **Check DNS activity:**
   ```
   ip.src == 10.10.5.42 && dns
   ```
   Look for DGA-style names, DNS TXT queries, or lookups of known bad domains.

5. **Look for exfiltration signs:**
   ```
   ip.src == 10.10.5.42 && frame.len > 1200
   ```
   High volumes of large outbound packets can indicate data exfiltration.

6. **Examine HTTP traffic:**
   ```
   ip.src == 10.10.5.42 && http
   ```
   Check user-agents, URIs, POST bodies for suspicious content.

7. **Verify with Expert Information:** Check for TCP anomalies associated with the host.

8. **Document findings:** Export relevant packets (File → Export Specified Packets).

### 8.3 Threat Detection Use Cases

#### 8.3.1 Port Scanning Detection

SYN scan signature: many SYN packets to sequential ports, each followed by RST or no response.

```
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Look for one source IP sending SYN packets to many different destination ports in a short time window. Use **Statistics → Endpoints** to identify hosts generating high connection counts.

#### 8.3.2 C2 Beaconing Detection

Malware C2 channels often communicate at regular intervals (beaconing).

- Use **Statistics → I/O Graphs** with a filter for suspicious external IPs
- Look for periodic spikes at regular intervals (every 30s, 60s, 5min)
- DNS beaconing: use **Statistics → DNS** and look for periodic queries to the same domain

#### 8.3.3 Credential Harvesting

Unencrypted protocols (FTP, HTTP Basic Auth, Telnet, SMTP with AUTH PLAIN) transmit credentials in cleartext.

```
ftp contains "PASS"
http.authorization
smtp contains "AUTH"
```

Follow the stream to read the credential exchange.

#### 8.3.4 Lateral Movement Detection

Internal east-west traffic using administrative protocols (SMB, RDP, WinRM, PsExec) may indicate lateral movement.

```
tcp.port == 445 && ip.src == 10.0.0.0/8 && ip.dst == 10.0.0.0/8
tcp.port == 3389
tcp.port == 5985 or tcp.port == 5986
```

#### 8.3.5 Malware Download Detection

```
http.request.uri contains ".exe"
http.request.uri contains ".ps1"
http.request.uri contains ".bat"
```

Follow the HTTP stream to confirm the file transfer and assess the content.

---

## 9. Hands-On Labs

### Lab 1: Interface Exploration

**Objective:** Become familiar with every pane, menu, tab, and configuration option in the Wireshark interface.

**Tasks:**
- Launch Wireshark and identify all three panes
- Navigate all menu items and note their functions
- Explore the Preferences dialog (Edit → Preferences)
- Customize the Packet List columns (add TCP Stream Index column)
- Experiment with different pane layout options (View → Layout)
- Load a sample PCAP file and navigate using the toolbar

**Expected Outcome:** Comfortable navigation of the full Wireshark interface without hesitation.

---

### Lab 2: Packet Capture Workshop

**Objective:** Master the complete packet capture workflow.

**Tasks:**
- Open Capture → Options and examine all settings
- Configure a capture on the loopback interface while pinging `127.0.0.1`
- Apply a BPF capture filter (`icmp`) before starting capture
- Configure ring buffer: 3 files × 10MB each
- Start capture, generate traffic, then stop
- Save the capture as a PCAPNG file
- Use **capinfos** (command line) to view metadata about your capture file

**Expected Outcome:** Ability to configure and run targeted, efficient packet captures.

---

### Lab 3: Filtering Laboratory

**Objective:** Master display and capture filter creation.

**Tasks:**
- Open a provided PCAP file with mixed traffic
- Build filters for each of these conditions:
  - Only TCP traffic on port 80 or 443
  - All traffic to or from a specific IP
  - Only DNS queries (not responses)
  - HTTP responses with status 404
  - TCP packets with SYN flag set
- Save three filters to the filter library (click the bookmark icon)
- Create a custom colorization rule for ICMP traffic (red background)
- Use Ctrl+F to find a packet containing the string "Mozilla"

**Expected Outcome:** Proficiency in writing, saving, and applying both display and capture filters.

---

### Lab 4: Analysis Features Workshop

**Objective:** Use Wireshark's full suite of statistical and analysis tools.

**Tasks:**
- Open Protocol Hierarchy and identify the top 3 protocols
- Open Conversations (IPv4) and sort by bytes — who are the top 2 talkers?
- Open Endpoints and identify any IPs with asymmetric byte counts (many bytes sent, few received — potential exfiltration)
- Open I/O Graphs and create two lines: all traffic vs. TCP-only traffic
- Open Expert Information and investigate any Warnings or Errors
- Select a TCP conversation and use Follow → TCP Stream
- Use Analyze → Decode As to force port 8080 to decode as HTTP

**Expected Outcome:** Ability to use Wireshark's full analysis toolkit for comprehensive traffic examination.

---

### Lab 5: SOC Incident Scenario

**Objective:** Apply all learned skills to investigate a simulated security incident.

**Scenario:** You receive a PCAP file from an endpoint suspected of compromise. Your task is to determine what happened.

**Investigation Steps:**
1. Open the PCAP and perform initial triage: Protocol Hierarchy, Conversations, Endpoints
2. Identify the internal host of interest and filter traffic to/from it
3. Check DNS activity for DGA indicators or known bad domains
4. Examine HTTP/HTTPS traffic for suspicious user-agents or URIs
5. Follow any suspicious TCP streams
6. Look for signs of lateral movement, credential theft, or data exfiltration
7. Check Expert Information for anomalies
8. Document your findings: suspect IPs, domains, file names, timestamps, and recommended actions

**Expected Outcome:** A structured incident report with packet-level evidence supporting each conclusion.

---

## 10. Knowledge Check & Review

### Review Questions

**Q1: What is Wireshark?**

Wireshark is an open-source, cross-platform network protocol analyzer that captures network packets in real time and displays them in a structured, human-readable format. It decodes over 2,000 protocols layer by layer using a dissector chain engine, supports both live capture and offline analysis of PCAP/PCAPNG files, and provides powerful filtering, statistical analysis, and stream reconstruction capabilities. It is the industry-standard tool for network troubleshooting, protocol education, and security investigation.

---

**Q2: Where can I view all the chatter between IPs?**

Go to **Statistics → Conversations**, then select the **IPv4** tab. This window displays all unique IP-to-IP communication pairs found in the capture, along with packet counts, byte totals, duration, and bitrate for each conversation. For finer granularity (including ports), use the **TCP** or **UDP** tabs to see full 5-tuple flows.

---

**Q3: How can Wireshark help a SOC analyst?**

Wireshark provides SOC analysts with the ability to:

- **Validate SIEM/IDS alerts** by examining the actual packets that triggered them
- **Investigate compromised hosts** by filtering traffic to/from the suspect IP and following streams
- **Detect malware behavior** including C2 beaconing, DNS tunneling, and data exfiltration
- **Identify scanning and reconnaissance** through TCP flag analysis and connection patterns
- **Expose plaintext credentials** transmitted over unencrypted protocols
- **Analyze lateral movement** by examining SMB, RDP, and WinRM traffic between internal hosts
- **Generate firewall rules** for blocking confirmed malicious traffic (Tools → Firewall ACL Rules)
- **Reconstruct full sessions** to understand what was communicated between attacker and victim

---

### Core Topics Recap

| Topic | Key Takeaway |
|---|---|
| **What is Wireshark** | Open-source packet analyzer; passive; 2000+ protocols; cross-platform |
| **Interface Components** | Three panes (List, Details, Bytes) + Toolbar + Status Bar |
| **Architecture** | Dissector chaining engine; libpcap/Npcap capture; Expert Info system |
| **Filtering** | Capture filters (BPF) reduce data; Display filters refine the view |
| **Statistics Tools** | Protocol Hierarchy, Conversations, Endpoints, I/O Graphs |
| **Analysis Tools** | Expert Info, Follow Stream, Decode As, Firewall ACL Rules |
| **SOC Applications** | Incident response, C2 detection, exfiltration analysis, lateral movement |

---

*Document prepared as a comprehensive SOC training reference for Wireshark fundamentals and applied network analysis.*
