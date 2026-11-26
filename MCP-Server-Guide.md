# MCP Server Guide (`net2rust-mcp`)

`net2rust-mcp` exposes **68 MCP endpoints** (**55 read-only tools + 13 mutating ActionCommands**) over JSON-RPC 2.0 `stdio` (`2024-11-05`) backed by `guap-mcp`.

```powershell
net2rust mcp --tools
```

## 1. Read-Only Tools (`55` Total, `readOnlyHint: true`)

- **`capture.*` (`11`)**: `capture.cookies`, `capture.dhcp`, `capture.dns`, `capture.http`, `capture.latency`, `capture.mdns`, `capture.sniff`, `capture.traffic`, `capture.website`, `capture.whois-lan`, `capture.wifi-mon`
- **`lan.*` (`11`)**: `lan.connect-log`, `lan.netbios`, `lan.openfiles`, `lan.ping`, `lan.resolve`, `lan.scan`, `lan.shares`, `lan.speedtest`, `lan.trace`, `lan.wnetwatcher`, `lan.wol`
- **`osint.*` (`10`)**: `osint.dns`, `osint.hosting`, `osint.ipnet`, `osint.ipoffline`, `osint.net-profiles`, `osint.oui`, `osint.set-dns`, `osint.whois-domain`, `osint.whoiscl`, `osint.whosip`
- **`radio.*` (`10`)**: `radio.ble`, `radio.bt-cl`, `radio.bt-log`, `radio.bt-view`, `radio.wifi-conn`, `radio.wifi-console`, `radio.wifi-hosted`, `radio.wifi-info`, `radio.wifi-profiles`, `radio.wifi-scan`
- **`sockets.*` (`13`)**: `sockets.adapter-watch`, `sockets.app-net`, `sockets.counters`, `sockets.dns-log`, `sockets.interfaces`, `sockets.live`, `sockets.neighbors`, `sockets.paths`, `sockets.ports`, `sockets.proc-tcp`, `sockets.routes`, `sockets.tcp-errors`, `sockets.tcplog`

## 2. Policy-Gated Mutating Actions (`13` Total, `[MUT]`, `-32003` Guarded)

Refused under default `PolicyMode::ReadOnlyOnly` unless explicitly permitted and confirmed:
- `sockets.ports.close`, `sockets.routes.add`, `sockets.routes.delete`
- `lan.openfiles.close`, `lan.wol.send`
- `osint.net-profiles.connect`, `osint.net-profiles.disconnect`, `osint.set-dns.apply`
- `radio.wifi-hosted.start`, `radio.wifi-hosted.stop`, `radio.wifi-profiles.delete`, `radio.wifi-profiles.set-order`, `radio.wifi-profiles.toggle-auto`
