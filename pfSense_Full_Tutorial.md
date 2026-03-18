# pfSense — Complete Introduction & Tutorial

---

## Table of Contents

1. [What is pfSense?](#what-is-pfsense)
2. [pfSense vs. pfSense Plus vs. OPNsense](#editions)
3. [Hardware Requirements](#hardware-requirements)
4. [Installation](#installation)
5. [Initial Setup Wizard](#initial-setup-wizard)
6. [Understanding the Web UI](#understanding-the-web-ui)
7. [Network Interfaces (WAN & LAN)](#network-interfaces)
8. [Firewall Rules](#firewall-rules)
9. [NAT & Port Forwarding](#nat--port-forwarding)
10. [DHCP Server](#dhcp-server)
11. [DNS Resolver (Unbound)](#dns-resolver-unbound)
12. [VPN — OpenVPN](#vpn--openvpn)
13. [VPN — IPsec](#vpn--ipsec)
14. [VPN — WireGuard](#vpn--wireguard)
15. [VLANs](#vlans)
16. [Traffic Shaping / QoS](#traffic-shaping--qos)
17. [Packages & Add-ons](#packages--add-ons)
18. [pfBlockerNG (Ad & Threat Blocking)](#pfblockerng)
19. [High Availability (CARP)](#high-availability-carp)
20. [Monitoring & Logging](#monitoring--logging)
21. [Backup & Restore](#backup--restore)
22. [Common Troubleshooting](#common-troubleshooting)
23. [Security Best Practices](#security-best-practices)

---

## 1. What is pfSense?

**pfSense** is a free, open-source firewall and router distribution based on FreeBSD. Originally released in 2004 as a fork of m0n0wall, it has grown into one of the most popular enterprise-grade network security solutions available — running on everything from cheap mini PCs to dedicated rack-mount appliances.

### Key Features

- **Stateful packet filtering** firewall
- **NAT** (Network Address Translation)
- **VPN** support: OpenVPN, IPsec, WireGuard, L2TP
- **DHCP** and **DNS** server
- **Traffic shaping / QoS**
- **VLAN** support (802.1Q)
- **High Availability** with CARP and pfsync
- **Captive portal** for hotspots
- **Package manager** for extending functionality
- **Web-based GUI** (no CLI required for most tasks)
- **Multi-WAN** load balancing and failover

### Who Uses pfSense?

- Home lab enthusiasts
- Small to medium-sized businesses
- ISPs and data centers
- Schools and universities
- Remote offices needing site-to-site VPNs

---

## 2. Editions

| Feature | pfSense CE (Community Edition) | pfSense Plus | OPNsense |
|---|---|---|---|
| Cost | Free | Paid (or free on Netgate HW) | Free |
| Base | FreeBSD | FreeBSD | FreeBSD (HardenedBSD) |
| Support | Community forums | Official Netgate support | Community |
| Updates | Community releases | Priority releases | Monthly releases |
| GUI | Standard | Enhanced | Modern, cleaner |
| Recommended for | Home labs, learning | Business/production | Privacy-focused users |

> **Note:** As of 2022, Netgate (the company behind pfSense) moved most new features to pfSense Plus and began restricting CE. Many in the community migrated to **OPNsense**, which is a direct fork with similar features and a more active open-source development cycle.

---

## 3. Hardware Requirements

### Minimum Requirements

| Component | Minimum | Recommended |
|---|---|---|
| CPU | 500 MHz single-core | 1+ GHz multi-core |
| RAM | 512 MB | 2–4 GB |
| Storage | 1 GB HDD/SSD | 8–16 GB SSD |
| NICs | 2 (WAN + LAN) | 2–6 |
| Network Speed | 100 Mbps | 1 Gbps+ |

### Recommended Hardware

**Budget / Home Lab:**
- **Protectli Vault** (FW4B, FW6) — fanless, Intel NICs, AES-NI support
- **Qotom Mini PC** — affordable, multi-port NIC options
- **Raspberry Pi 4** — low power (limited to ~940 Mbps with USB adapters)
- **Old PC / Laptop** — add a second NIC via USB or PCIe

**Prosumer / Small Business:**
- **Netgate 1100 / 2100 / 4100** — official pfSense hardware
- **SuperMicro mini servers** — rack-mount options
- **HP EliteDesk / ProDesk** — compact, upgradeable

### Important: AES-NI Support

AES-NI (hardware-accelerated encryption) is **required** for pfSense Plus and strongly recommended for CE. All modern Intel/AMD CPUs from 2011+ support it. Check with: `grep -c aesni /var/log/dmesg.boot`

---

## 4. Installation

### Step 1: Download pfSense

Go to [pfsense.org/download](https://www.pfsense.org/download/) and choose:
- **AMD64** (for most modern x86 hardware)
- **Image type:** DVD/USB Memstick Installer
- **Console:** VGA (standard) or Serial (headless servers)

### Step 2: Create Bootable USB

**On Windows:** Use [Rufus](https://rufus.ie/) — select the ISO, write in DD mode.

**On Linux/macOS:**
```bash
# Find your USB device
lsblk   # Linux
diskutil list   # macOS

# Write image (replace sdX / diskX with your device)
sudo dd if=pfSense-CE-*.iso of=/dev/sdX bs=4M status=progress   # Linux
sudo dd if=pfSense-CE-*.iso of=/dev/rdiskX bs=4m   # macOS
```

### Step 3: Boot and Install

1. Insert USB into your pfSense machine and boot
2. At the pfSense boot menu, press **Enter** to accept defaults
3. Select **Install** at the welcome screen
4. Choose keyboard layout (usually **US**)
5. Choose partition scheme:
   - **ZFS** (recommended for systems with 2+ GB RAM, supports snapshots)
   - **UFS** (simpler, works on low RAM systems)
6. Select your disk and confirm the write
7. Allow installation to complete (~2–5 minutes)
8. **Remove the USB** when prompted and reboot

---

## 5. Initial Setup Wizard

After booting, pfSense will detect your network interfaces. First-time setup happens via the **console** (keyboard/monitor attached to the firewall box).

### Console Interface Assignment

```
WAN interface: em0   (connected to your modem/ISP)
LAN interface: em1   (connected to your switch/PC)
```

You'll be asked:
- **Set up VLANs?** → Usually No for initial setup
- **WAN interface name?** → e.g., `em0`
- **LAN interface name?** → e.g., `em1`
- **OPT interface(s)?** → Optional additional interfaces

The console will show:
```
WAN -> em0 -> DHCP (from ISP)
LAN -> em1 -> 192.168.1.1/24

pfSense is accessible at: https://192.168.1.1
```

### Web GUI First Login

1. Connect a PC to the LAN port
2. Open a browser and go to: `https://192.168.1.1`
3. Accept the self-signed certificate warning
4. Login: **admin** / **pfsense** (change immediately!)

### Setup Wizard Steps

The wizard walks you through:

1. **General Information** — hostname, domain, DNS servers
2. **Time Server** — NTP settings and timezone
3. **WAN Configuration** — DHCP (most common), Static, PPPoE (DSL/fiber)
4. **LAN IP** — default is 192.168.1.1/24, change if needed
5. **Admin Password** — **CHANGE THIS NOW**
6. **Finish** — pfSense reloads and you're in

---

## 6. Understanding the Web UI

### Main Menu Structure

```
System          → General setup, Advanced settings, Package Manager, Updates
Interfaces      → WAN, LAN, OPT1, VLANs, Interface Groups
Firewall        → Rules, NAT, Aliases, Schedules, Traffic Shaper
Services        → DHCP, DNS, NTP, OpenVPN, SNMP, Captive Portal
VPN             → OpenVPN, IPsec, WireGuard, L2TP
Status          → Dashboard, Interfaces, Gateways, Queues, System Logs
Diagnostics     → Ping, Traceroute, Packet Capture, States, NDP, Routes
Help            → Documentation, Support Forum
```

### Dashboard

The dashboard shows:
- **System information** (CPU, RAM, uptime, version)
- **Interface status** (UP/DOWN, IP addresses)
- **Traffic graphs**
- **Firewall logs**
- **Gateway status**

You can customize dashboard widgets via the **+** button.

---

## 7. Network Interfaces

### WAN Interface

Navigate to **Interfaces → WAN**.

**Common WAN Types:**

| Type | Use Case | Settings Needed |
|---|---|---|
| DHCP | Cable/Fiber (most common) | None — auto |
| Static | Business ISP / Static IP | IP, Subnet, Gateway, DNS |
| PPPoE | DSL / Some fiber | Username, Password |
| PPtP | Rare, legacy | Username, Password, Server IP |

**Important WAN Settings:**
- **Block private networks:** ✅ Enable (blocks RFC1918 on WAN)
- **Block bogon networks:** ✅ Enable (blocks invalid/unroutable IPs)
- **MTU:** Usually 1500; for PPPoE use 1492

### LAN Interface

Navigate to **Interfaces → LAN**.

- **IPv4 Configuration:** Static
- **IPv4 Address:** 192.168.1.1 / 24 (or your preferred subnet)
- Common subnets: 10.0.0.0/24, 172.16.0.0/24, 192.168.1.0/24

### Adding Optional Interfaces (OPT)

1. Go to **Interfaces → Assignments**
2. Click **Add** to assign a new interface
3. Navigate to **Interfaces → OPT1**
4. Check **Enable interface**
5. Give it a descriptive name (e.g., GUEST, IoT, DMZ)
6. Assign an IP (e.g., 192.168.2.1/24)
7. Save and Apply

---

## 8. Firewall Rules

This is the **core** of pfSense. Rules are evaluated **top to bottom** and the **first match wins**.

### Key Concepts

- **Interfaces:** Rules are applied per-interface, on **inbound** traffic
- **States:** pfSense is stateful — return traffic is automatically allowed
- **Default behavior:**
  - LAN → WAN: Allowed (default LAN rule permits all outbound)
  - WAN → LAN: **Denied** (no rules = deny all from WAN)

### Anatomy of a Firewall Rule

| Field | Description |
|---|---|
| Action | Pass / Block / Reject |
| Interface | Which interface this rule applies to |
| Address Family | IPv4 / IPv6 / Both |
| Protocol | TCP, UDP, ICMP, Any |
| Source | Where traffic comes from |
| Destination | Where traffic is going |
| Destination Port | Single port or port range |
| Description | Always add a description! |
| Logging | Log matched packets |

### Creating a Firewall Rule

1. Go to **Firewall → Rules → LAN** (or whichever interface)
2. Click **Add** (↑ adds at top, ↓ adds at bottom)
3. Fill in the fields
4. Click **Save**, then **Apply Changes**

### Example Rules

**Allow HTTP/HTTPS from LAN to WAN:**
```
Action:      Pass
Interface:   LAN
Protocol:    TCP
Source:      LAN net
Destination: any
Dest Port:   80, 443
Description: Allow web browsing
```

**Block IoT devices from accessing LAN:**
```
Action:      Block
Interface:   IoT
Protocol:    Any
Source:      IoT net
Destination: LAN net
Description: Block IoT to LAN
```

**Allow a specific PC to use any port:**
```
Action:      Pass
Interface:   LAN
Protocol:    Any
Source:      Single host → 192.168.1.100
Destination: any
Description: Allow gaming PC unrestricted
```

### Aliases

Aliases let you group IPs or ports and reference them by name in rules.

**Firewall → Aliases → Add:**
- **Name:** `AdminPCs`
- **Type:** Host(s)
- **Network(s):** 192.168.1.10, 192.168.1.11

Then use `AdminPCs` as the source in rules instead of typing IPs individually.

---

## 9. NAT & Port Forwarding

### Port Forward (Inbound NAT)

Allows external traffic to reach an internal server.

**Example: Forward port 443 to an internal web server:**

1. Go to **Firewall → NAT → Port Forward**
2. Click **Add**

```
Interface:        WAN
Protocol:         TCP
Destination:      WAN address
Destination Port: 443
Redirect Target:  192.168.1.50
Redirect Port:    443
Description:      HTTPS to web server
```

3. ✅ Check **Add associated filter rule** to automatically create a firewall rule
4. Save and Apply

### 1:1 NAT

Maps an entire external IP to an internal IP (useful when you have multiple static IPs).

**Firewall → NAT → 1:1 → Add:**
```
Interface:    WAN
External IP:  203.0.113.10 (your extra static IP)
Internal IP:  192.168.1.100
```

### Outbound NAT

Controls how LAN traffic appears when leaving the WAN.

**Firewall → NAT → Outbound:**
- **Automatic** (default): pfSense handles everything
- **Hybrid**: Automatic + manual rules
- **Manual**: Full control

---

## 10. DHCP Server

### Basic Configuration

**Services → DHCP Server → LAN:**

```
Enable:           ✅
Range:            192.168.1.100 — 192.168.1.200
DNS Servers:      192.168.1.1 (pfSense itself)
Gateway:          192.168.1.1
Lease Time:       86400 (24 hours)
```

### Static DHCP Mappings (DHCP Reservations)

Assign a fixed IP to a device by MAC address:

1. Scroll down to **DHCP Static Mappings**
2. Click **Add**
3. Enter:
   - **MAC Address:** AA:BB:CC:DD:EE:FF
   - **IP Address:** 192.168.1.50
   - **Hostname:** webserver
4. Save

> **Tip:** Go to **Status → DHCP Leases** to see current leases and click the "+" icon to convert an active lease into a static mapping.

---

## 11. DNS Resolver (Unbound)

pfSense uses **Unbound** as its DNS resolver by default. It performs recursive DNS resolution directly (no upstream forwarder needed).

### Basic Setup

**Services → DNS Resolver:**
```
Enable:                     ✅
Listen Port:                53
Network Interfaces:         LAN (and any OPT interfaces)
Outgoing Network Interface: WAN
DNSSEC:                     ✅ Enable
DNS Query Forwarding:       ❌ (leave off for full recursion)
Register DHCP Leases:       ✅ (allows DNS lookup by hostname)
Register DHCP Static Mappings: ✅
```

### DNS over TLS (DoT)

Enable DNS Query Forwarding, then add a custom forwarding server:

**Custom Options (Advanced):**
```
server:
  forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
```

### Host Overrides

Create local DNS entries for internal hosts:

**Services → DNS Resolver → Host Overrides → Add:**
```
Host:     nas
Domain:   home.local
IP:       192.168.1.60
```

Now `nas.home.local` resolves to 192.168.1.60 on your network.

---

## 12. VPN — OpenVPN

OpenVPN is the most popular and flexible VPN option in pfSense.

### Remote Access VPN (Road Warrior)

Lets devices connect to your home/office network from anywhere.

**Step 1: Create a Certificate Authority**

1. **System → Cert. Manager → CAs → Add**
2. **Create internal CA**
3. Name: `pfSense-CA`, Key Length: 4096, Digest: SHA256

**Step 2: Create a Server Certificate**

1. **System → Cert. Manager → Certificates → Add**
2. **Create internal certificate**
3. Certificate Type: Server Certificate
4. Common Name: `vpn.yourdomain.com`

**Step 3: Run OpenVPN Wizard**

1. **VPN → OpenVPN → Wizards**
2. Choose **Local User Access**
3. Select your CA and Server Certificate
4. Configure:

```
Tunnel Network:     10.8.0.0/24
Local Network:      192.168.1.0/24
Compression:        Disabled (security improvement)
DNS Default Domain: home.local
DNS Server:         192.168.1.1
```

**Step 4: Create VPN User**

1. **System → User Manager → Add**
2. Username: `vpnuser`, Password: strong password
3. **Certificate:** Create new certificate for this user
4. Save

**Step 5: Export Client Config**

Install **openvpn-client-export** package (Package Manager), then:
1. **VPN → OpenVPN → Client Export**
2. Download the `.ovpn` config file
3. Import into OpenVPN client on phone/laptop

---

## 13. VPN — IPsec

Best for site-to-site VPNs (connecting two office networks) and connecting to hardware VPN endpoints.

### Site-to-Site IPsec

**Site A (HQ):** 192.168.1.0/24, WAN: 1.2.3.4  
**Site B (Branch):** 192.168.2.0/24, WAN: 5.6.7.8

**On Site A — VPN → IPsec → Tunnels → Add P1:**

```
Key Exchange Version: IKEv2
Remote Gateway:       5.6.7.8
Authentication:       Mutual PSK
Pre-Shared Key:       [strong random string]
Encryption Algorithm: AES 256
Hash Algorithm:       SHA256
DH Group:             14 (2048 bit)
```

**Add Phase 2:**
```
Mode:               Tunnel IPv4
Local Network:      192.168.1.0/24
Remote Network:     192.168.2.0/24
Protocol:           ESP
Encryption:         AES 256
Hash Algorithms:    SHA256
PFS Key Group:      14
```

**Add Firewall Rule (IPsec interface):**
- Allow traffic from 192.168.2.0/24 to 192.168.1.0/24

Repeat mirror configuration on Site B.

---

## 14. VPN — WireGuard

WireGuard is newer, faster, and simpler than OpenVPN/IPsec. Available in pfSense 2.5+.

### Install WireGuard Package

**System → Package Manager → Available Packages → Search "WireGuard" → Install**

### Server Setup

**VPN → WireGuard → Tunnels → Add Tunnel:**

```
Description:     WireGuard VPN
Listen Port:     51820
Interface Keys:  Generate (click Generate)
```

Note the **Public Key** — you'll need it for client configs.

### Add a Peer (Client)

**Add Peer:**
```
Description:         My Phone
Public Key:          [client's public key]
Allowed IPs:         10.6.0.2/32
```

### Client Configuration

```ini
[Interface]
PrivateKey = [client private key]
Address = 10.6.0.2/32
DNS = 192.168.1.1

[Peer]
PublicKey = [server public key]
Endpoint = yourdomain.com:51820
AllowedIPs = 192.168.1.0/24
PersistentKeepalive = 25
```

### Firewall Rules for WireGuard

1. **WAN rule:** Allow UDP port 51820 from any to WAN address
2. **WireGuard interface rule:** Allow traffic from WireGuard tunnel to LAN

---

## 15. VLANs

VLANs allow you to segment your network logically over a single physical NIC — e.g., separate IoT devices from your main network.

### Prerequisites

- A **managed switch** that supports 802.1Q VLANs
- A NIC that supports VLAN tagging (most do)

### Creating a VLAN

1. **Interfaces → Assignments → VLANs → Add:**
```
Parent Interface: em1 (your LAN NIC)
VLAN Tag:         20
VLAN Priority:    0
Description:      IoT
```

2. **Interfaces → Assignments → Add:** Select the new VLAN interface

3. **Interfaces → OPT1 (IoT):**
```
Enable:     ✅
IPv4:       Static → 192.168.20.1/24
```

4. **Services → DHCP Server → IoT:**
```
Enable:     ✅
Range:      192.168.20.100 — 192.168.20.200
```

5. **Configure your managed switch** to tag VLAN 20 on the ports used by IoT devices

### VLAN Firewall Rules

**Block IoT from reaching LAN (security):**
```
Interface:    IoT
Action:       Block
Source:       IoT net
Destination:  LAN net
```

**Allow IoT to reach Internet only:**
```
Interface:    IoT
Action:       Pass
Source:       IoT net
Destination:  !RFC1918  (using alias for private IPs)
```

---

## 16. Traffic Shaping / QoS

Prioritize or limit bandwidth for specific traffic types.

### HFSC Shaper (Recommended)

**Firewall → Traffic Shaper → By Interface:**

1. Select **WAN**, set download/upload speeds
2. Add queues:
   - **qVoIP** — High priority, 30% bandwidth guarantee
   - **qBulk** — Low priority (torrents, backups)
   - **qDefault** — Everything else

### Limiters (Simple Per-IP Rate Limiting)

Useful for guest networks or limiting specific IPs.

**Firewall → Traffic Shaper → Limiters → New Limiter:**
```
Name:           GuestLimit
Bandwidth:      25 Mbps
```

Apply via **firewall rules → Advanced → In/Out pipe**.

---

## 17. Packages & Add-ons

**System → Package Manager → Available Packages**

### Most Popular Packages

| Package | Purpose |
|---|---|
| **pfBlockerNG** | DNS/IP blocking (ads, malware, geo-blocking) |
| **Suricata** | IDS/IPS (intrusion detection/prevention) |
| **Snort** | Alternative IDS/IPS |
| **HAProxy** | Load balancer and reverse proxy |
| **Squid** | Web proxy and caching |
| **Zeek (Bro)** | Network analysis and logging |
| **ntopng** | Network traffic monitoring |
| **ACME** | Let's Encrypt SSL certificate automation |
| **openvpn-client-export** | Easy OpenVPN client config export |
| **darkstat** | Bandwidth usage statistics |
| **iperf** | Network speed testing |
| **WireGuard** | WireGuard VPN |

---

## 18. pfBlockerNG

The most popular pfSense package — blocks ads, trackers, malware, and unwanted content at the DNS level across your entire network.

### Installation

**System → Package Manager → Available Packages → pfBlockerNG-devel → Install**

### Initial Setup Wizard

**Firewall → pfBlockerNG → Wizard:**
- Enable pfBlockerNG: ✅
- Enable DNSBL: ✅ (DNS blacklisting)
- Outbound Firewall Interface: WAN
- Inbound Firewall Interface: LAN

### DNS Block Lists (DNSBL)

**Firewall → pfBlockerNG → DNSBL → DNSBL Feeds → Add:**

Recommended free feeds:
- **Steven Black's Unified Hosts** (ads + malware)
- **EasyList** (ads)
- **Malware Domains**
- **SANS Internet Stormcenter**

Popular all-in-one: add the **"Firebog Ticked"** lists from `v.firebog.net/hosts/lists.php`

### IP Blocking (GeoIP)

**Firewall → pfBlockerNG → IP → IPv4:**

- Block countries by region (useful to block China, Russia, etc. from hitting your WAN)
- Built-in MaxMind GeoIP database integration

### Checking Effectiveness

- **Reports → pfBlockerNG:** See blocked queries
- **Status → DNS Resolver:** See query counts
- Test: Visit `ads-blocker.com` — ads should not load

---

## 19. High Availability (CARP)

Run two pfSense boxes in active/passive failover — if the primary dies, the secondary takes over in seconds.

### Requirements

- **2 identical pfSense firewalls**
- **3 NICs each** (WAN, LAN, Sync)
- **Extra IP addresses** from your ISP (or your switch supports it)
- A **dedicated sync cable** between the two boxes

### CARP Architecture

```
Internet
   |
[WAN VIP: 203.0.113.1] ← shared virtual IP
   |           |
[Primary]   [Secondary]
   |           |
[Sync network: 192.168.100.0/30]
   |           |
[LAN VIP: 192.168.1.1] ← all clients use this
   |
[LAN Switch]
```

### Setup Steps (Primary Firewall)

**System → High Availability:**
```
Synchronize Config to IP:   192.168.100.2 (secondary sync IP)
Remote System Username:     admin
Remote System Password:     [secondary password]
Sync items: ✅ Rules, NAT, DHCP, VPN, Aliases (check all)
```

**Firewall → Virtual IPs → Add:**
```
Type:       CARP
Interface:  WAN
Address:    203.0.113.1/24 (your shared WAN VIP)
VHID Group: 1
Password:   [shared CARP password]
```

Repeat for LAN VIP, configure pfsync, and mirror on secondary.

---

## 20. Monitoring & Logging

### Dashboard Widgets

Add to dashboard:
- **Traffic Graphs** — real-time bandwidth
- **Interface Statistics**
- **System Information**
- **Firewall Logs**
- **Gateway Status**

### Status Pages

| Page | Shows |
|---|---|
| Status → Dashboard | Overview of everything |
| Status → Interfaces | IP, speed, errors per interface |
| Status → Gateways | WAN gateway status and RTT |
| Status → DHCP Leases | All DHCP clients |
| Status → Firewall States | Active connections |
| Status → System Logs | All logs |

### System Logs

**Status → System Logs:**
- **Firewall** — blocked/passed packets
- **DHCP** — lease events
- **VPN** — OpenVPN/IPsec connections
- **System** — general system events
- **DNS Resolver** — Unbound queries

### External Logging (Syslog)

Send logs to a SIEM or log aggregator (Graylog, Splunk, ELK):

**Status → System Logs → Settings:**
```
Enable Remote Logging:  ✅
Remote log servers:     192.168.1.200:514
Remote Syslog Contents: Everything (or select specific categories)
```

### Packet Capture

**Diagnostics → Packet Capture:**
- Interface: Select the one to capture on
- Protocol: Any, TCP, UDP, ICMP
- Host Address: Filter by IP
- Packet Count: 100
- Download as `.pcap` and open in Wireshark

---

## 21. Backup & Restore

### Manual Backup

**Diagnostics → Backup & Restore:**
- Click **Download configuration as XML**
- Store this file securely — it contains all your settings including VPN keys!

**Automation tip:** Schedule automatic backups via **Services → Auto Config Backup** (requires a free Netgate portal account) or use a cron job.

### Restore Configuration

**Diagnostics → Backup & Restore → Restore:**
- Upload your saved XML config
- pfSense will apply it and reboot

### Before Any Major Change

1. Take a backup
2. Note your current WAN/LAN IPs
3. Have console access ready in case web GUI breaks

---

## 22. Common Troubleshooting

### Can't Access Web GUI

```
Console menu option 2: Set interface IPs
Console menu option 7: Ping host (test connectivity)
Console menu option 11: Restart web GUI (webConfigurator)
Console menu option 16: Restart PHP-FPM
```

### No Internet on LAN

1. **Status → Gateways** — Is WAN gateway showing as UP?
2. **Diagnostics → Ping** — Ping 8.8.8.8 from WAN; can pfSense itself reach the internet?
3. **Firewall → Rules → LAN** — Is the default "allow LAN to any" rule present?
4. **Services → DHCP** — Is the client getting an IP in the right range?
5. **Status → DNS Resolver** — Is DNS running?

### Port Forward Not Working

1. Check the firewall rule was created (associated filter rule)
2. Test from **outside** your network (use a VPN or phone's mobile data)
3. **Diagnostics → Packet Capture** on WAN — is traffic arriving?
4. Is the internal server's gateway set to pfSense's LAN IP?
5. Is the target service actually running on the server?

### VPN Not Connecting

**OpenVPN:** Check **Status → OpenVPN** — look at client/server status and logs

**IPsec:** Check **Status → IPsec** — Phase 1 and Phase 2 status. Common issues:
- Mismatched PSK or certificates
- Mismatched encryption settings
- NAT-T required if behind NAT

**WireGuard:** Check that:
- UDP port 51820 is open on WAN firewall rule
- Peer public keys match exactly
- Allowed IPs are configured correctly on both ends

### High CPU or Memory

- **Diagnostics → Command Prompt:** `top -S` to see processes
- Check if Suricata/Snort is consuming resources
- Check if pfBlockerNG DNSBL list is too large for available RAM

### Finding Blocked Traffic

**Status → System Logs → Firewall:**
- Look for red "block" entries
- Note the source IP, destination IP, and port
- Create a pass rule if it's legitimate traffic

---

## 23. Security Best Practices

### Immediately After Install

- [ ] Change default admin password (**System → User Manager**)
- [ ] Enable HTTPS only for web GUI (**System → Advanced → Admin Access**)
- [ ] Change web GUI port from 443 to something non-standard
- [ ] Disable SSH or limit it to LAN only
- [ ] Enable WAN block private/bogon networks

### Ongoing Security

- [ ] **Keep pfSense updated** — **System → Update**
- [ ] **Use DNSBL/pfBlockerNG** to block malicious domains
- [ ] **Enable DNSSEC** in DNS Resolver
- [ ] **Restrict GUI access** — only from specific LAN IPs via firewall rules
- [ ] **Log everything** important — especially firewall blocks and VPN access
- [ ] **Use strong keys** for IPsec and OpenVPN (RSA 4096 or ECC)
- [ ] **Segment your network** — IoT, Guest, LAN should be on separate VLANs
- [ ] **Disable unused services** — if you don't use PPTP or L2TP, disable them
- [ ] **Regular backups** — after every significant configuration change
- [ ] **Monitor gateway RTT** and set up email alerts for gateway down events

### Lockout Prevention

Before applying restrictive firewall rules:
1. Have console (keyboard/monitor) access ready
2. Set an **anti-lockout rule** temporarily
3. Test from a second device/browser before closing the original session
4. **Diagnostics → States → Reset States** if stuck connections are causing issues

---

## Quick Reference — Key URLs and IPs

| Item | Default |
|---|---|
| Web GUI | https://192.168.1.1 |
| Username | admin |
| Default Password | pfsense |
| DHCP Range | 192.168.1.100 – 192.168.1.200 |
| DNS | 192.168.1.1 |
| OpenVPN Port | UDP 1194 |
| WireGuard Port | UDP 51820 |
| Config Backup Location | Diagnostics → Backup & Restore |
| Log Location | Status → System Logs |

---

*pfSense documentation: https://docs.netgate.com/pfsense/en/latest/*  
*Community forum: https://forum.netgate.com/*  
*This guide covers pfSense CE 2.7.x and pfSense Plus 23.x+*
