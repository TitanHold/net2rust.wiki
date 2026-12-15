# `net2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`net2rust` (`v0.1.0`)** — a **55-tool pure-Rust network diagnostics (`sockets`), packet capture & protocol dissector (`capture`), LAN scanner & WoL/SMB/speedtest suite (`lan`), offline/live OSINT & GeoIP/OUI suite (`osint`), and Wi-Fi/Bluetooth/BLE analyzer (`radio`)**, exposing **68 policy-gated MCP endpoints (`55` read-only + `13` mutating)** alongside Dual Native GUIs (`net2rust-win32` & `net2rust-iced`).

- **Repository:** <https://github.com/TitanHold/net2rust>
- **Ecosystem Hub:** <https://guap.ca/net2rust/>
- **Current Version:** `0.1.0` (`Rust 2024 Edition`, 11 crates, integrated with `guap-kit`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-ebd9`)**: [Net2Rust v1 Alpha (2026.12.15-ebd9)](https://github.com/TitanHold/net2rust/releases/tag/2026.12.15-ebd9) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`net2rust-win32.exe`) | Cross-Platform Iced 0.14 (`net2rust-iced`) |
| :---: | :---: |
| ![net2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/net2rust/main/docs/screenshots/net2rust-win32.png) | ![net2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/net2rust/main/docs/screenshots/net2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Zero Credential & Plaintext Key Extraction (R4 Compliant):** Strictly redacts HTTP cookies/session tokens and **never** calls `WLAN_PROFILE_GET_PLAINTEXT_KEY` (`0x0000_0004`) or extracts `<keyMaterial>` secrets from saved Wi-Fi profiles.
2. **Offline PCAP / PCAPNG / ETL / Fixture Parity:** Analyze captures and telemetry without live packet capture drivers via `--offline`, `--pcap <PATH>`, `--etl <PATH>`, `--fixture-dir <PATH>`, or `--scenario <NAME>`.
3. **Policy-Gated Network Mutations (`13` ActionCommands, `9` Rollback-Capable):** Potentially disruptive actions (`sockets.ports.close`, `sockets.routes.add/delete`, `lan.wol.send`, `lan.openfiles.close`, `osint.set-dns.apply`, `osint.net-profiles.*`, `radio.wifi-*`) require `-y` / `--allow-mutating` on CLI (with `--dry-run` preview) and fail closed (`-32003` ahead of `-32602` JSON Schema validation) in MCP default read-only mode. Nine mutating actions implement compensating `guap/rollback` (`capabilities.experimental.guapRollback = true`) with optional `--rollback-dir <PATH>` persistence on `net2rust-mcp`, while 4 irreversible actions fail closed (`restorable: false`).
4. **Tamper-Evident Forensic Exports (`guap-export`):** 7 deterministic export formats (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown`) with `--custody-out` SHA-256/SHA-512 Merkle manifests.

---

## Wiki Directory

- **[Architecture](Architecture)** — 11-crate workspace layout (`core`, `sockets`, `capture`, `lan`, `osint`, `radio`, `report`, `mcp`, `cli`, `win32`, `iced`) and `guap-kit` integration.
- **[Network Capture, OSINT, Radio & 55-Tool Matrix](Network-Capture-OSINT-Radio-and-55-Tool-Matrix)** — Full 55-tool & 13-action matrix across all 5 domain crates.
- **[CLI Reference](CLI-Reference)** — Global offline/capture flags, `GuapQuery` filtering, action invocation, and subcommands.
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — `net2rust-win32` and `net2rust-iced` features and virtualized grid usage.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Tradeoffs between WinSafe Win32 and Iced `0.14`.
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`2024-11-05`) and all 68 MCP endpoints (`55` ro + `13` mut).
- **[Reports & Forensic Exports](Reports-and-Forensic-Exports)** — Batch exports (`net2rust export`), CSV formula safety, and Merkle `CustodyManifest` digests.
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — Offline PCAP/ETL error handling, R4 redaction, and `-32003` policy gates.
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust toolchain setup, offline workspace builds, and `guap-e2e` verification.
- **[Security & Stability](Security-and-Stability)** — Strict R4 credential/token redaction, pure-Rust packet parsing, and Win32/Admin stability.
