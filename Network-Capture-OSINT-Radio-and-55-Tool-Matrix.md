# Network Capture, OSINT, Radio & 55-Tool Matrix

`net2rust` implements **55 network utilities** across 5 domain crates plus **13 policy-gated mutating ActionCommands** (`68` MCP endpoints total).

---

## 1. Sockets, Routing & ETW (`net2rust sockets` — 13 Tools)

| Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `sockets ports` | `sockets.ports` | Active TCP/UDP sockets & owning processes *(optional `--close` -> `sockets.ports.close` `[MUT]`)* |
| `sockets tcplog` | `sockets.tcplog` | TCP socket open/close/listen transition log |
| `sockets live` | `sockets.live` | Live ETW Kernel-Network TCP/UDP activity |
| `sockets app-net` | `sockets.app-net` | Per-application TCP/UDP byte counters |
| `sockets proc-tcp` | `sockets.proc-tcp` | Per-process TCP state counts & throughput |
| `sockets tcp-errors` | `sockets.tcp-errors` | TCP timeouts, refusals, and retransmissions |
| `sockets dns-log` | `sockets.dns-log` | DNS client lookup telemetry |
| `sockets counters` | `sockets.counters` | IPv4/IPv6/TCP/UDP/ICMP stack counters |
| `sockets adapter-watch` | `sockets.adapter-watch` | Adapter link speed, throughput, errors, discards |
| `sockets interfaces` | `sockets.interfaces` | Full interface, IP, gateway, DNS, DHCP view |
| `sockets routes` | `sockets.routes` | IPv4/IPv6 routing table *(optional `--add` / `--delete` `[MUT]`)* |
| `sockets neighbors` | `sockets.neighbors` | ARP and IPv6 NDP neighbor cache |
| `sockets paths` | `sockets.paths` | OS IP path table, next-hop RTT, MTU |

---

## 2. Packet Capture & Dissectors (`net2rust capture` — 11 Tools, R4 Credential-Free)

Supports live interfaces or offline `--pcap <PATH>` / `--etl <PATH>`:

| Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `capture sniff` | `capture.sniff` | IPv4/IPv6 TCP/UDP/ICMP stream summary |
| `capture traffic` | `capture.traffic` | Aggregated traffic flows |
| `capture http` | `capture.http` | HTTP request/response metadata (R4 credential-free) |
| `capture dns` | `capture.dns` | DNS queries, answers, TTLs, latency |
| `capture dhcp` | `capture.dhcp` | BOOTP/DHCPv4 lease transactions |
| `capture mdns` | `capture.mdns` | Multicast DNS / DNS-SD listener |
| `capture whois-lan` | `capture.whois-lan` | Passive LAN host discovery |
| `capture cookies` | `capture.cookies` | Cookie/`Set-Cookie` metadata with R4 token redaction |
| `capture website` | `capture.website` | Static asset URL & content-type reconstruction |
| `capture latency` | `capture.latency` | Passive TCP SYN to SYN-ACK latency |
| `capture wifi-mon` | `capture.wifi-mon` | 802.11 RadioTap/beacon/probe channel analyzer |

---

## 3. LAN Scanning, SMB, WoL & Speedtest (`net2rust lan` — 11 Tools)

| Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `lan ping` | `lan.ping` | Concurrent ICMP/TCP ping monitor |
| `lan trace` | `lan.trace` | ICMP traceroute with offline GeoIP enrichment |
| `lan scan` | `lan.scan` | Concurrent ARP/ICMP/NetBIOS/port scanner |
| `lan wnetwatcher` | `lan.wnetwatcher` | Active subnet ARP sweep |
| `lan connect-log` | `lan.connect-log` | LAN host arrival/departure diff logger |
| `lan wol` | `lan.wol` | LAN host inventory *(optional `--send` magic packet `[MUT]`)* |
| `lan netbios` | `lan.netbios` | UDP 137 NetBIOS node status scanner |
| `lan shares` | `lan.shares` | SMB/WNet shared folder enumerator |
| `lan openfiles` | `lan.openfiles` | SMB open-file inspector *(optional `--close-id` `[MUT]`)* |
| `lan resolve` | `lan.resolve` | Parallel DNS and MAC OUI resolver |
| `lan speedtest` | `lan.speedtest` | Multi-target HTTP/HTTPS download throughput benchmark |

---

## 4. OSINT, WHOIS, Offline GeoIP/OUI & DNS (`net2rust osint` — 10 Tools)

| Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `osint ipnet` | `osint.ipnet` | RIR WHOIS/RDAP IP block lookup |
| `osint whosip` | `osint.whosip` | IP WHOIS/RDAP referral & ASN resolver |
| `osint ipoffline` | `osint.ipoffline` | Embedded offline IPv4/IPv6 CIDR to country & ASN |
| `osint whois-domain` | `osint.whois-domain` | IANA & registrar domain WHOIS/RDAP |
| `osint whoiscl` | `osint.whoiscl` | Batch WHOIS query runner |
| `osint dns` | `osint.dns` | Direct DNS record resolver |
| `osint hosting` | `osint.hosting` | Aggregated WHOIS/DNS/ASN/hosting profiler |
| `osint oui` | `osint.oui` | Embedded offline IEEE MAC OUI vendor lookup |
| `osint set-dns` | `osint.set-dns` | Interface DNS inspector *(optional `--apply` `[MUT]`)* |
| `osint net-profiles` | `osint.net-profiles` | NetworkList profile inspector *(optional `--connect`/`--disconnect` `[MUT]`)* |

---

## 5. Wi-Fi & Bluetooth/BLE Radio (`net2rust radio` — 10 Tools, Zero Key Extraction)

| Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `radio wifi-info` | `radio.wifi-info` | 802.11 BSS/IE scanner (zero key extraction) |
| `radio wifi-scan` | `radio.wifi-scan` | Wi-Fi availability & signal monitor |
| `radio wifi-console` | `radio.wifi-console` | Streaming Wi-Fi scan table |
| `radio wifi-conn` | `radio.wifi-conn` | Active Wi-Fi PHY/channel/RSSI |
| `radio wifi-profiles` | `radio.wifi-profiles` | Saved WLAN profile metadata *(`--set-order`/`--delete`/`--toggle-auto` `[MUT]`; `<keyMaterial>` strictly omitted)* |
| `radio wifi-hosted` | `radio.wifi-hosted` | SoftAP status *(optional `--start`/`--stop` `[MUT]`)* |
| `radio bt-view` | `radio.bt-view` | Bluetooth Classic discovery |
| `radio bt-log` | `radio.bt-log` | Bluetooth arrival/departure log |
| `radio bt-cl` | `radio.bt-cl` | Deterministic Bluetooth Classic enumeration |
| `radio ble` | `radio.ble` | BLE advertisement & GATT UUID scanner |
