# Dual-GUI Guide (`net2rust-win32` & `net2rust-iced`)

`net2rust` offers both native Win32 and cross-platform Iced frontends wired directly to **`guap-gui-win32`** and **`guap-gui-iced`**:

| Surface | `net2rust-win32` | `net2rust-iced` |
| :--- | :--- | :--- |
| **Stack** | Native Win32 virtual `SysListView32` (`LVS_OWNERDATA` via `winsafe`) | Pure-Rust `iced 0.14` (`wgpu` + `tiny-skia` software fallback) |
| **OS Coverage** | Windows (`x86_64`) | Windows, Linux, macOS |
| **Views & Categories** | All 55 tools grouped by `sockets`, `capture`, `lan`, `osint`, `radio` | Category tabs, live vs. `--offline` / PCAP / ETL mode |
| **Inspector & Exports** | `GuapQuery` filter bar, sortable columns, JSON + hex pane, 7-format `guap-export` | Paginated `IcedDataGrid`, filter/sort, custody export |

```powershell
net2rust gui          # Native Win32 on Windows; Iced on Linux/macOS
net2rust gui --iced   # Force Iced 0.14 UI on Windows
```
