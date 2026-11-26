# Building, Testing & CI/CD (`net2rust`)

Requires **Rust `1.88+`** (`edition = "2024"`) and sibling `../guap-kit` checkout:

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --offline -- -D warnings
cargo check --workspace --offline
cargo test --workspace --offline

# Verify 55-tool + 13-action catalog & 68 MCP endpoints
cargo run --offline -p net2rust-cli -- list-tools
cargo run --offline -p net2rust-cli -- mcp --tools
```

Cross-workspace E2E & R4 gate via `guap-e2e`:

```powershell
cargo run --offline --bin guap-e2e -- --all --r4-check --target net2rust --json
```
