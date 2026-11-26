# Network Capture, OSINT, Radio & 55-Tool Matrix

`net2rust` implements **55 network utilities** across 5 domain crates plus **13 policy-gated mutating ActionCommands** (`68` MCP endpoints total).

---

## 1. Sockets, Routing & ETW (`net2rust sockets` — 13 Tools)

| Subcommand | Tool | Description |
| :--- | :--- | :--- |
| `sockets ports` | `CurrPorts` | Active TCP/UDP sockets & owning processes *(optional `--close` -> `sockets.ports.close` `[MUT]`)* |
| `sockets tcplog` | `TcpLogView` | TCP socket open/close/listen transition log |
| `sockets live` | `LiveTcpUdpWatch` | Live ETW Kernel-Network TCP/UDP activity |
| `sockets app-net` | `AppNetworkCounter` | Per-application TCP/UDP byte counters |
| `sockets proc-tcp` | `ProcessTCPSummary` | Per-process TCP state counts & throughput |
| `sockets tcp-errors` | `TCPConnectProblemView` | TCP timeouts, refusals, and retransmissions |
| `sockets dns-log` | `DNSLookupView` | DNS client lookup telemetry |
| `sockets counters` | `NetworkCountersWatch` | IPv4/IPv6/TCP/UDP/ICMP stack counters |
| `sockets adapter-watch` | `AdapterWatch` | Adapter link speed, throughput, errors, discards |
| `sockets interfaces` | `NetworkInterfacesView` | Full interface, IP, gateway, DNS, DHCP view |
| `sockets routes` | `NetRouteView` | IPv4/IPv6 routing table *(optional `--add` / `--delete` `[MUT]`)* |
| `sockets neighbors` | `IPNeighborsView` | ARP and IPv6 NDP neighbor cache |
| `sockets paths` | `IPPathTableView` | OS IP path table, next-hop RTT, MTU |

---

## 2. Packet Capture & Dissectors (`net2rust capture` — 11 Tools, R4 Credential-Free)

Supports live interfaces or offline `--pcap <PATH>` / `--etl <PATH>`:

| Subcommand | Tool | Description |
| :--- | :--- | :--- |
| `capture sniff` | `SmartSniff` | IPv4/IPv6 TCP/UDP/ICMP stream summary |
| `capture traffic` | `NetworkTrafficView` | Aggregated traffic flows |
| `capture http` | `HTTPNetworkSniffer` | HTTP request/response metadata (R4 credential-free) |
| `capture dns` | `DNSQuerySniffer` | DNS queries, answers, TTLs, latency |
| `capture dhcp` | `DHCPLogView` | BOOTP/DHCPv4 lease transactions |
| `capture mdns` | `mDNSView` | Multicast DNS / DNS-SD listener |
| `capture whois-lan` | `WhoIsConnectedSniffer` | Passive LAN host discovery |
| `capture cookies` | `WebCookiesSniffer` | Cookie/`Set-Cookie` metadata with R4 token redaction |
| `capture website` | `WebSiteSniffer` | Static asset URL & content-type reconstruction |
| `capture latency` | `NetworkLatencyView` | Passive TCP SYN to SYN-ACK latency |
| `capture wifi-mon` | `WifiChannelMonitor` | 802.11 RadioTap/beacon/probe channel analyzer |

---

## 3. LAN Scanning, SMB, WoL & Speedtest (`net2rust lan` — 11 Tools)

| Subcommand | Tool | Description |
| :--- | :--- | :--- |
| `lan ping` | `PingInfoView` | Concurrent ICMP/TCP ping monitor |
| `lan trace` | `CountryTraceRoute` | ICMP traceroute with offline GeoIP enrichment |
| `lan scan` | `LANIPScanner` | Concurrent ARP/ICMP/NetBIOS/port scanner |
| `lan wnetwatcher` | `Wireless Network Watcher` | Active subnet ARP sweep |
| `lan connect-log` | `NetworkConnectLog` | LAN host arrival/departure diff logger |
| `lan wol` | `WakeMeOnLan` | LAN host inventory *(optional `--send` magic packet `[MUT]`)* |
| `lan netbios` | `NetBScanner` | UDP 137 NetBIOS node status scanner |
| `lan shares` | `NetResView` | SMB/WNet shared folder enumerator |
| `lan openfiles` | `NetworkOpenedFiles` | SMB open-file inspector *(optional `--close-id` `[MUT]`)* |
| `lan resolve` | `FastResolver` | Parallel DNS and MAC OUI resolver |
| `lan speedtest` | `DownTester` | Multi-target HTTP/HTTPS download throughput benchmark |

---

## 4. OSINT, WHOIS, Offline GeoIP/OUI & DNS (`net2rust osint` — 10 Tools)

| Subcommand | Tool | Description |
| :--- | :--- | :--- |
| `osint ipnet` | `IPNetInfo` | RIR WHOIS/RDAP IP block lookup |
| `osint whosip` | `WhosIP` | IP WHOIS/RDAP referral & ASN resolver |
| `osint ipoffline` | `IPInfoOffline` | Embedded offline IPv4/IPv6 CIDR to country & ASN |
| `osint whois-domain` | `WhoisThisDomain` | IANA & registrar domain WHOIS/RDAP |
| `osint whoiscl` | `WhoisCL` | Batch WHOIS query runner |
| `osint dns` | `DNSDataView` | Direct DNS record resolver |
| `osint hosting` | `DomainHostingView` | Aggregated WHOIS/DNS/ASN/hosting profiler |
| `osint oui` | `MACAddressView` | Embedded offline IEEE MAC OUI vendor lookup |
| `osint set-dns` | `QuickSetDNS` | Interface DNS inspector *(optional `--apply` `[MUT]`)* |
| `osint net-profiles` | `NetConnectChoose` | NetworkList profile inspector *(optional `--connect`/`--disconnect` `[MUT]`)* |

---

## 5. Wi-Fi & Bluetooth/BLE Radio (`net2rust radio` — 10 Tools, Zero Key Extraction)

| Subcommand | Tool | Description |
| :--- | :--- | :--- |
| `radio wifi-info` | `WifiInfoView` | 802.11 BSS/IE scanner (zero key extraction) |
| `radio wifi-scan` | `WirelessNetView` | Wi-Fi availability & signal monitor |
| `radio wifi-console` | `WirelessNetConsole` | Streaming Wi-Fi scan table |
| `radio wifi-conn` | `WirelessConnectionInfo` | Active Wi-Fi PHY/channel/RSSI |
| `radio wifi-profiles` | `ManageWirelessNetworks` | Saved WLAN profile metadata *(`--set-order`/`--delete`/`--toggle-auto` `[MUT]`; `<keyMaterial>` strictly omitted)* |
| `radio wifi-hosted` | `HostedNetworkStarter` | SoftAP status *(optional `--start`/`--stop` `[MUT]`)* |
| `radio bt-view` | `BluetoothView` | Bluetooth Classic discovery |
| `radio bt-log` | `BluetoothLogView` | Bluetooth arrival/departure log |
| `radio bt-cl` | `BluetoothCL` | Deterministic Bluetooth Classic enumeration |
| `radio ble` | `BluetoothLEView` | BLE advertisement & GATT UUID scanner |
