# Validation Rules & Status Codes (`net2rust`)

- **Offline PCAP / ETL & Corrupt Input Handling**: Truncated `.pcap`, `.pcapng`, `.etl`, or fixture inputs return structured error messages cleanly without panicking.
- **Query Validation**: Invalid `--filter` (`GuapQuery`) syntax or sort columns return explicit validation failures.
- **R4 Credential & Secret Redaction**: Cookie tokens (`capture cookies`) and HTTP payloads (`capture http`) omit sensitive credential secrets; saved Wi-Fi profiles (`radio wifi-profiles`) never invoke plaintext key flags and redact `<keyMaterial>` fields.
- **Mutation & MCP Error Codes**: Mutating CLI actions require `-y` / `--allow-mutating` (with `--dry-run` preview); MCP rejects unauthorized mutations with **`-32003`** (`SAFETY REFUSAL`), parse errors with `-32700`, unknown methods/tools with `-32601`, and invalid parameters with `-32602`.
