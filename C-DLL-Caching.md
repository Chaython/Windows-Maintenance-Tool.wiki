# C# DLL caching

WMT-GUI.ps1 embeds C# source strings for performance-critical paths (registry scans, tree walks, process snapshots, JSON readers, native P/Invoke helpers). Each embedded source is compiled once into a DLL cached under `data\c` and loaded from there on later runs.

## How the cache works

All embedded C# goes through `Add-WmtCachedType` (WMT-GUI.ps1, ~L252-L448):

1. **Cache key** — a SHA256 over: cache format version (`wmt-type-cache-v1`), language, compiler options, .NET runtime version, pointer bits, PowerShell version/edition, runtime directory, core assembly identity (full name, length, mtime), every referenced assembly (name, length, mtime), and the source length plus the full C# source text.
2. **Filename** — `{CacheTag}-{hash32}.dll` in `data\c` (gitignored).
3. **Hit** — if the DLL exists, is non-empty, and loads, its bytes are loaded via `Assembly.Load`; no compile.
4. **Miss** — `Add-Type` compiles to a temp DLL, which is moved into place and loaded; a load failure deletes the file so the next run recompiles.
5. **Pruning** — after a hit or compile, other DLLs with the same tag are deleted: one DLL per tag.
6. **Fallback** — if the cache directory is unavailable or compilation fails, the same source compiles in memory (`Add-Type`, uncached). Every accelerated path keeps its original PowerShell implementation as a fail-closed fallback.

Because the key covers the full source text, editing embedded C# — or changing the runtime, PowerShell, or references — changes the hash, produces a new filename, and recompiles automatically. A stale DLL can never be served.

## Cache tags

| Tag | Accelerates | Entry / warm function |
| --- | --- | --- |
| `startup-native` | elevation token, ShowWindow, DPI | startup |
| `taskbar-appid` | taskbar grouping | startup |
| `taskbar-window-appid` | per-window taskbar AppID | startup |
| `memory-native` | memory trim | `Invoke-WmtGcTrim`, `Invoke-WmtMemoryTrim` |
| `json-readers` | Steam/PyPI JSON parsing | `Get-WmtSteamLibrary`, `Get-WmtSteamAppList` |
| `ignored-names` | cleaner ignore lists | `Test-WmtIgnoredNamesAccelerator` |
| `process-capture` | process output capture | `Invoke-WmtProcess` |
| `driver-install` | driver install | `Invoke-WmtInstallDriverOnDevice` |
| `folder-picker` | modern folder dialog | `Select-WmtExplorerFolder` |
| `dwm-theme` | window theming | `Set-WmtNativeWindowTheme` |
| `icon-probe` | shell icon probing | `Initialize-WmtShellIconSupport` |
| `toast-shortcut` | desktop toast shortcuts | `Initialize-WmtNativeToastSupport` |
| `cleanup-preview-row` | cleanup preview rows | `Show-WmtCleanupPreviewWpf` |
| `cleaner-scanner` | cleaner scan (139 KB source) | `Initialize-WmtCleanerAccelerator` |
| `registry-pending-rename` | pending-rename handling | `Start-WmtRegistryCleanupBackground` |
| `registry-scanner` | DeepClean scan (391 KB source) | `Invoke-RegistryTask` |
| `mouse-params` | mouse speed/acceleration | `Set-WmtMouseSpeed` |
| `quickfind-accel` | search ranking | `Start-WmtQuickFindAccel` |
| `update-inventory-accel` | installed-app inventory | `Get-WmtUpdateInstalledApplicationEntries` |
| `process-snapshot-accel` | process snapshot | `Start-WmtProcessSnapshotAccel` |
| `provider-detector` | provider probing | `Initialize-WmtProviderDetector` |
| `store-cli-window` | store window focus | `Show-WmtStoreCliWindow` |
| `disk-usage-scanner` | disk usage scan | `Show-WmtDiskUsageAnalyzer` |

Tags without a DLL in `data\c` yet compile on first use, then cache.

## Runspaces and workers

New runspaces and detached processes do not inherit script functions, so `Add-WmtCachedType` is not available inside them. The cleaner accelerator injects serialized copies of the helper functions into its background script (`Start-WmtCleanerAcceleratorCompile`). Worker templates (compact recompress, send-keys) compile their source directly behind a `[type]` guard — at most one compile per process — and because types are AppDomain-wide, other runspaces see them once compiled.

## Benchmarks (2026-12-24)

Measured on the development machine; tree benches on a synthetic 1500-file nested tree (30 dirs x 2 subdirs x 25 files), best-of-5, Windows PowerShell 5.1.

| Area | Before | After |
| --- | --- | --- |
| Compact tree walk (1500 files) | PS worker-style walk 57 ms | C# scanner 45-46 ms — **1.24x** |
| Update process snapshot | `Get-CimInstance Win32_Process` 1-3 s | C# Toolhelp32 ~10 ms |
| Quick-find ranking (500-entry corpus) | PowerShell tokenizer/ranker | C# tokenizer/ranker ~**17x** |
| Installed-app inventory | PS 447-488 ms | C# 11-42 ms (~11-43x) |
| CIM batch query (control) | 149.18 ms/call | 148.49 ms/call — **1x** |

Notes from the runs:

- At the 1500-file tree size, raw .NET `Directory.GetFiles(AllDirectories)` (8 ms) and `Get-ChildItem -Recurse -File` (35 ms) were faster than the C# scanner (45-46 ms); best-of-5 still favored PS at that size. The C# scanner's win is the single managed pass feeding compact.exe batching plus `ScanTree` change detection inside the worker, and larger trees where per-file PowerShell overhead dominates. Enumeration and change-scan parity over a nested tree: all checks pass.
- Installed-app parity: 528 unique ProductCodes compared with 0 field mismatches. The first C# run reported 12 extra "Steam App" entries (registry-view difference); after alignment, 0 extra.
- The CIM control bench shows C# does not accelerate WMI itself; the snapshot accelerator wins by bypassing CIM entirely.

Sources: working-session log of 2026-12-24 and commit messages 2927484, b63ca1b, 0d1d079, d601acf.
