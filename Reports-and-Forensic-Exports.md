# Reports & Forensic Exports (`net2rust-report`)

`net2rust` defaults to `--format markdown` and exports cleanly across **all 7 `guap-export` formats** (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown`):

```powershell
# Export HTTP packet metadata from PCAP with Merkle CustodyManifest
net2rust capture http --pcap .\evidence\sample.pcap --format csv --out .\out\http.csv --custody-out .\out\custody.json

# Batch export an offline category or all 55 tools
net2rust --offline export --out .\out\net_bundle --custody-out .\out\net_custody.json
```

All CSV/TSV exports neutralize spreadsheet formula injection (`=`, `+`, `-`, `@`, `\t`, `\r`), HTML exports enforce strict offline CSP, and `CustodyManifest` records dual SHA-256 + SHA-512 hashes with a balanced binary Merkle root.
