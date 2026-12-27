# Packet Tracer Lab — Wireless Router Configuration (WRT300N)

Cisco Packet Tracer lab covering a Linksys WRT300N wireless router with three wired servers, a wireless smartphone client, DHCP, WPA2-PSK security, and basic server services (HTTP/HTTPS and SMTP/POP3). Includes configuration tables, validation tests, and troubleshooting notes.

---

## Contents

- [Lab Files](#lab-files)
- [Topology](#topology)
- [Addressing Plan](#addressing-plan)
- [Step-by-Step Configuration](#step-by-step-configuration)
- [Validation and Testing](#validation-and-testing)
- [Troubleshooting](#troubleshooting)
- [Alternate Addressing: 10.0.0.0/24](#alternate-addressing-1000000-24)
- [Next-Step Extensions](#next-step-extensions)
- [Key Takeaways](#key-takeaways)

---

## Lab Files

| File | Description |
|---|---|
| [`Wireless-Network.pkt`](Wireless-Network.pkt) | Completed Packet Tracer lab file |
| [`images/`](images/) | Configuration and validation screenshots referenced in this document |

---

## Topology

### Devices and Roles

| Device | Model | Role |
|---|---|---|
| Wireless Router0 | Linksys WRT300N | LAN gateway `192.168.1.1`, DHCP server, NAT, 802.11n wireless AP, 4-port switch |
| Server0 | Server-PT | Static `192.168.1.10` — services host (HTTP/HTTPS, EMAIL SMTP/POP3) |
| Server1 | Server-PT | Static `192.168.1.11` — peer / client |
| Server2 | Server-PT | Static `192.168.1.12` — peer / client |
| Iphone | Smartphone-PT | DHCP client on `EaglesNest` (leases `.100–.149`) |

### Logical Layout

```text
Server1 (192.168.1.11) ── WRT Ethernet 1
Server0 (192.168.1.10) ── WRT Ethernet 2      WRT300N LAN 192.168.1.1/24
Server2 (192.168.1.12) ── WRT Ethernet 3      SSID: EaglesNest (WPA2-PSK/AES)
   Ethernet 4: free                            ~ ~ ~ Smartphone (Wi-Fi)
   Internet:  down (no WAN host)
```

**Cabling.** Copper Straight-Through from each server's `FastEthernet0` to WRT300N LAN ports 1–3 (green triangles indicate L1/L2 is up). The wireless link is shown dashed until the client associates and the WPA2 passphrase matches.

### Topology Figures

![Packet Tracer device palette](images/device-palette.png)
*Figure 1 — Packet Tracer device palette used for the lab (WRT300N, AP-PT, LAP-PT, WLC, Home Router).*

![Working topology](images/topology-working.png)
*Figure 2 — Working topology: WRT300N with three Server-PT devices on LAN ports 1–3.*

![Smartphone added as wireless client](images/topology-smartphone-added.png)
*Figure 3 — Smartphone added as a wireless client (dashed line until association).*

### Initial State and Addressing Evidence

![Initial unconnected state](images/initial-state-unconnected.png)
*Figure 4 — Initial state: WRT300N and Server0/1/2 before cabling.*

![Cabled, ICMP to router fails](images/cabled-icmp-fail.png)
*Figure 5 — Cabled (green triangles = L2 up), but the ICMP PDU to the router failed due to a Layer 3 mismatch.*

![Server0 IP configuration](images/server0-ip-config.png)
*Figure 6 — Server0: `192.168.1.10/24`, gateway `192.168.1.1`.*

![Server1 IP configuration](images/server1-ip-config.png)
*Figure 7 — Server1: `192.168.1.11/24`, gateway `192.168.1.1`.*

![Server2 IP configuration](images/server2-ip-config.png)
*Figure 8 — Server2: `192.168.1.12/24`, gateway `192.168.1.1`.*

![WRT panel showing LAN up](images/wrt-panel-lan-up.png)
*Figure 9 — WRT300N panel: LAN `192.168.1.0/24`, Ethernet 1–3 Up. This shows the subnet, not the router host IP.*

![WRT setup router IP mismatch](images/wrt-setup-router-ip-mismatch.png)
*Figure 10 — Root cause: Setup GUI still showed Router IP `192.168.0.1` (change not saved) while servers used `192.168.1.x`; ARP for `192.168.1.1` received no reply. Fixed by setting `192.168.1.1` and clicking **Save Settings**.*

---

## Addressing Plan

Subnet: `192.168.1.0/24` — mask `255.255.255.0`. Usable `.1–.254`, broadcast `.255` (verified with `netcalc.py`).

| Device | IP Address | Gateway | DNS |
|---|---|---|---|
| WRT LAN | 192.168.1.1 | — | — |
| Server0 | 192.168.1.10 | 192.168.1.1 | 192.168.1.10 (or .1) |
| Server1 | 192.168.1.11 | 192.168.1.1 | 192.168.1.10 |
| Server2 | 192.168.1.12 | 192.168.1.1 | 192.168.1.10 |
| DHCP pool | 192.168.1.100–149 | 192.168.1.1 | (WRT) |
| Smartphone | DHCP lease | 192.168.1.1 | (WRT) |

Servers are statically assigned and deliberately placed **outside** the DHCP pool (`.100–.149`).

---

## Step-by-Step Configuration

### 1. WRT300N Router

Two interfaces edit the same settings: **Config** (low-level interface view) and **GUI** (Linksys web page). Use **GUI** and always click **Save Settings**, then reopen the device and verify under **Status**.

#### Setup → Basic Setup

| Field | Value |
|---|---|
| Internet Connection Type | Automatic Configuration – DHCP (harmless with Internet Down) |
| Router IP → Local IP Address | 192.168.1.1 |
| Router IP → Subnet Mask | 255.255.255.0 |
| DHCP Server | Enabled |
| Start IP Address | 100 (→ 192.168.1.100) |
| Maximum Number of Users | 50 (pool `.100–.149`) |
| Static DNS 1 | 192.168.1.10 (optional) |

#### Wireless → Basic Wireless Settings

| Field | Value |
|---|---|
| Network Mode | Mixed (B/G/N) |
| SSID | EaglesNest |
| Radio Band | Standard – 20 MHz |
| Standard Channel | 1 (2.412 GHz) — 1/6/11 are the non-overlapping set |
| SSID Broadcast | Enabled |

#### Wireless → Wireless Security

| Field | Value |
|---|---|
| Security Mode | WPA2 Personal |
| Encryption | AES |
| Passphrase | Eagles7713 (lab only; ≥ 8 characters) |

> **Note:** Config → INTERFACE → Wireless exposes the same fields: SSID `EaglesNest`, 2.4 GHz channel `1 - 2.412GHz`, coverage range 250 m, WPA2-PSK, AES.

#### Verification Checklist

- **Status → Router:** Local IP = `192.168.1.1/24`
- **Status → Wireless:** SSID `EaglesNest`, mode, channel
- **Status → Wireless Clients / Local Network:** associated clients and leases
- Device hover panel: LAN `192.168.1.0/24` (network, **not** the router host IP), Ethernet 1–3 Up, Ethernet 4 Down, Wireless Up, Internet Down

---

### 2. Smartphone Client

![Smartphone Desktop tab](images/smartphone-desktop-tools.png)
*Figure 11 — Smartphone Desktop tab: IP Configuration, Terminal, Command Prompt, Web Browser, Email, and other tools.*

![Smartphone global settings](images/smartphone-global-settings.png)
*Figure 12 — Phone Config → Global Settings: IPv4 DHCP/Static, gateway, DNS, device clock.*

Configure **Config → INTERFACE → `Wireless0`** (not the 3G/4G interface):

| Field | Value |
|---|---|
| Port Status | On |
| SSID | EaglesNest (exact case) |
| Authentication | WPA2-PSK |
| PSK / Passphrase | Eagles7713 |
| Encryption Type | AES |
| IP Configuration | DHCP |
| Band / rate | 2.4 GHz, 300 Mbps |

Then open **Desktop → IP Configuration** and select **DHCP**. Expected lease: `192.168.1.100–149`, gateway `192.168.1.1`.

Verify from **Desktop → Command Prompt**:

```text
ipconfig
ping 192.168.1.1
ping 192.168.1.10
```

> **Note:** This is an IoT-style phone — there is **no "PC Wireless" app**. The Wi-Fi join is configured on the `Wireless0` interface in the Config tab. (Laptop-PT is the device where you swap the Ethernet module for a `WPC300N` card and use PC Wireless.)

#### Wireless Configuration Evidence

![WRT wireless config, earlier state](images/wrt-wireless-config-earlier.png)
*Figure 13 — WRT Config → INTERFACE → Wireless (earlier state: SSID `Default`, WPA2-PSK, AES, passphrase set).*

![Smartphone Wireless0 settings](images/smartphone-wireless0-settings.png)
*Figure 14 — Smartphone `Wireless0`: SSID `EaglesNest`, WPA2-PSK, AES, DHCP.*

![WRT300N matching wireless settings](images/wrt-wireless-settings.png)
*Figure 15 — WRT300N matching settings: SSID `EaglesNest`, WPA2-PSK, AES, channel 1 (2.412 GHz).*

---

### 3. Server Services

Services are IP-independent toggles under **Server0 → Services**:

| Service | Port | Location |
|---|---|---|
| HTTP | 80/TCP | Services → HTTP → On |
| HTTPS | 443/TCP | Services → HTTP → HTTPS On (self-signed certificate) |
| SMTP | 25/TCP | Services → EMAIL → SMTP Service On |
| POP3 | 110/TCP | Services → EMAIL → POP3 Service On |

EMAIL also requires **User Setup** accounts (e.g. `alice` / `alicepass`, domain `eagles.lab`) before mail to that user is accepted. Packet Tracer has no SMTPS (465/587) and no IMAP.

---

## Validation and Testing

### Complex PDU Tests

**Add Complex PDU** (envelope-with-plus icon, shortcut **C**) → select source → complete dialog → select destination. A complex PDU hand-crafts a single packet with a chosen source, destination, application, and port, so no browser or email client needs to be configured. However, the **server service must be ON** and the source must already have an IP (plus Wi-Fi association if wireless).

![Complex PDU SMTP dialog](images/complex-pdu-smtp-dialog.png)
*Figure 16 — Complex PDU dialog for SMTP from Server1 (destination IP still to fill; starting source port required).*

![Incorrect Time popup](images/complex-pdu-incorrect-time.png)
*Figure 17 — "Incorrect Time" popup: the One Shot Time field must contain a number (e.g. `1`), never be blank.*

![Complex PDU from Iphone over wireless](images/complex-pdu-iphone-wireless.png)
*Figure 18 — Complex PDU from the Iphone via `Wireless0`: SMTP, destination `192.168.1.10`, ephemeral source port.*

#### SMTP Complex PDU Parameters

| Field | Value |
|---|---|
| Source Device | Target host (or `Iphone` via `Wireless0`, Auto Select Port) |
| Select Application | **SMTP** (auto-sets port 25) |
| Destination IP Address | `192.168.1.10` (or the other server's IP) |
| TTL / TOS | 32 / 0 |
| Starting Source Port | 1025 (any ephemeral > 1023; **not** 25) |
| Destination Port | 25 |
| Size | 0 (or 100) |
| Simulation → One Shot → Time | **1** (must be numeric, never blank) |

**Port reference:** HTTPS 443, HTTP 80, SMTP 25, POP3 110.

### Results Achieved

| Source | Destination | Type | Path Proven |
|---|---|---|---|
| Iphone | Wireless Router0 (192.168.1.1) | ICMP | Wireless → gateway |
| Iphone | 192.168.1.10 / .12 | TCP SMTP | Wireless → LAN server |
| Server1 | 192.168.1.12 | TCP | Server → server |
| Server0 | 192.168.1.11 | TCP | Server → server |
| Server2 | 192.168.1.10 | TCP | Server → server |

All PDUs completed as `Successful` in the PDU list.

![PDU results, loopback mistake](images/pdu-results-loopback-mistake.png)
*Figure 19 — First "SMTP success" screenshot: two server TCP PDUs were self-addressed (Server0→192.168.1.10, Server1→192.168.1.11), so these were loopback tests, not server-to-server.*

![Final PDU results](images/pdu-results-final-success.png)
*Figure 20 — Final cross-addressed success: Server1→.12, Server0→.11, Server2→.10, Iphone→.12. WRT panel shows LAN `192.168.1.1/24`, Eth 1–3 Up, Eth 4 Down, Wireless Up.*

---

## Troubleshooting

| Symptom | Cause | Resolution |
|---|---|---|
| Servers can ping each other, but gateway `192.168.1.1` fails | Router LAN was still factory `192.168.0.1` — **change not saved** (form vs. config) | Re-enter on GUI Setup → **Save Settings** → reopen → verify **Status → Router** |
| Hover panel shows `192.168.1.0/24`, but ping fails | Panel shows the subnet, not the router host IP | Check **Status → Router → Local IP** |
| Phone never receives an IP | Wrong SSID case or passphrase, or WRT wireless settings not saved | Match `EaglesNest` + `Eagles7713`, save, check **Status → Wireless** |
| Complex PDU error: "Incorrect Time … min 0 max 1000000" | One Shot Time field left blank | Enter `1` |
| PDU marked successful but test is bogus | Destination IP equals source IP (self-addressed/loopback) | Use the *other* host's IP; verify the Destination column |
| First ping times out | ARP miss on the first packet | Ping again |
| Server cannot ping gateway although cabled | Cable connected to WRT **Internet** port (only LAN 1–4 are switched) | Move to LAN 1–4 |

---

## Alternate Addressing: 10.0.0.0/24

`10.0.0.0/8` is private space (RFC 1918); `10.0.0.0/24` with mask `255.255.255.0` works identically. Usable: `10.0.0.1–10.0.0.254`, broadcast `10.0.0.255`, network address `.0`.

**Re-address the entire subnet together** — changing only the router reproduces the original gateway failure.

| Device | New Address |
|---|---|
| WRT LAN | 10.0.0.1/24 |
| Server0 / Server1 / Server2 | 10.0.0.10 / .11 / .12 |
| Gateway (all) | 10.0.0.1 |
| DHCP pool | 10.0.0.100–149 (start 100, max 50) |
| Phone | DHCP lease 10.0.0.100+ (SSID unchanged) |

**Migration order:**

1. WRT Setup (LAN IP, DHCP start) → Save → verify **Status → Router**
2. Servers' static IP and gateway
3. Phone DHCP renew (toggle DHCP → Static → DHCP or reconnect)
4. Retest pings
5. Rebuild complex PDUs with the new destination IPs
6. Update DNS A records, if used

Services and HTTPS/SMTP toggles survive renumbering.

---

## Next-Step Extensions

- **Second wireless client:** Laptop-PT with `WPC300N` (power off → swap module) → join `EaglesNest` → ping phone and Server0
- **HTTPS test:** complex PDU or browser to `https://192.168.1.10` after enabling HTTPS
- **DNS on Server0:** add A records → browse by name instead of IP
- **Negative tests:** wrong passphrase (L2 association, no DHCP); WRT **Wireless → Wireless MAC Filter** (permit only the phone's MAC); **Access Restrictions** by MAC/schedule/URL
- **NAT/port-forward demo:** external Server-PT on WRT **Internet** port (`203.0.113.0/24`), Internet Connection Type = Static `203.0.113.2`, port 80 forward → `192.168.1.10`
- **Port capacity:** Port 4 is the only spare LAN port — an AP-PT (same SSID, channel 6/11, same WPA2) or wired PC consumes it; wireless clients consume no ports
- **Enterprise transition:** 2960 switch + 3504 WLC + 3702i/LAP-PT for VLANs, trunking, CAPWAP, and multiple SSIDs (WRT300N supports none of these)

---

## Key Takeaways

- GUI edits are a draft until **Save Settings** and a page reload; verify via **Status** after every change.
- Complex PDU is a client-application shortcut, not a configuration shortcut: server service on, IP assigned, and Wi-Fi association are still required.
- Snapshot the lab with `Save As` to a template `.pkt` after services are configured; a configured Server-PT can be duplicated with Ctrl+C/Ctrl+V to preserve services.
