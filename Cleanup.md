# Cleanup

**Cleanup** collects Windows Disk Cleanup, WMT's own rule-based temp-file cleaner, broken-shortcut repair, registry cleaning, Xbox credential cleanup, and a OneDrive space-saving shortcut on one page.

![Cleanup page with tool buttons and OneDrive card](images/07-cleanup.png)

*The Cleanup page. Disk Cleanup, Delete Temp Files, Fix Shortcuts, Clean Registry, and Clean Xbox Data sit in the main card; the OneDrive card appears below.*

## Page controls

| Control | What it does | Risk |
| --- | --- | --- |
| **Disk Cleanup** | Opens the built-in `cleanmgr.exe` | Low to moderate; you choose the categories |
| **Delete Temp Files** | Opens WMT's Advanced Cleanup Selection | Low; preview before deleting |
| **Fix Shortcuts** | Opens the Broken Shortcut Manager | Low; only changes shortcuts |
| **Clean Registry** | Opens the registry scan target picker | High; registry changes are hard to reverse |
| **Clean Xbox Data** | Signs out of Xbox and clears stored credentials | Moderate; you must sign in again |
| **Free Up Space** (OneDrive) | Marks OneDrive files as **Online Only** | Moderate; files must re-download to open |

Everything on this page changes the system immediately or after a confirmation. Read the prompt before continuing.

## Disk Cleanup

**Disk Cleanup** starts Windows' own `cleanmgr.exe` with no preselected categories. Use it when you want the standard Windows cleanup list, including Windows Update cleanup, Delivery Optimization files, previous Windows installations, and system error memory dumps.

WMT does not control which categories Windows offers or which ones are safe for your system. Review the list and the description for each category before clicking **OK**. Some categories, such as **Previous Windows installation(s)**, remove the ability to roll back a Windows upgrade.

## Delete Temp Files (Advanced Cleanup)

**Delete Temp Files** opens the **Advanced Cleanup Selection** dialog. This is WMT's rule-based cleaner. It can use built-in rules plus optional community rule sets, preview what would be removed, and then clean only the selected items.

![Advanced Cleanup Selection with rule list and action buttons](images/18-advanced-cleanup.png)

*Advanced Cleanup Selection. Rule toggles sit at the top, the rule list fills the middle, and Analyze / Clean Selected / Clear Event Logs sit at the bottom.*

### Rule sources

| Toggle | Source | Notes |
| --- | --- | --- |
| Built-in rules | WMT's own definitions | Always available |
| **Winapp2.ini** | Winapp2 community database | Large third-party rule set; enable only if you trust the definitions |
| **Winapp2.ini** companion **Winapp3.ini** | Experimental/beta Winapp3 rules | Unverified rules; may target software you still use |
| **CleanerML** | BleachBit CleanerML definitions | Cross-platform cleaner definitions adapted for WMT |
| **Pending (Beta)** | Unverified CleanerML rules from the pending folder | Highest risk of over-cleaning |

Rule sources are cached under `data` (`winapp2.ini`, `winapp3.ini`, `cleanerml_cache.json`). The Winapp2/Winapp3 toggles are also stored in `settings.json` as `LoadWinapp2` and `LoadWinapp3`; CleanerML and pending rules have their own settings keys.

### Toolbar and filters

| Control | Purpose |
| --- | --- |
| **Search rules** | Filters the visible rule list by name or path |
| **X** | Clears the rule search |
| **Skip Downloads** | Uses only cached rule files; does not download or update definitions |
| **Cache Only** | Skips cache validation and parsing and loads the existing cache immediately |
| **Show Enabled** | Shows only checked/enabled rules. This is a view filter and does not change selections |
| **Local refresh** | Minutes between validation/rebuilds of the parsed local cleaner cache (minimum 1) |
| **List updates** | Minutes between upstream rule-list checks; `0` disables automatic checks |
| **Auto clean** | Minutes between automatic background clean runs; `0` is Off |
| **Apply** | Saves the three interval values |
| **Refresh Lists** | Forces a rule-list refresh now |
| **Clear Event Logs** | Clears Windows event logs; asks for confirmation and shows progress |
| **Analyze** | Builds a preview without deleting anything |
| **Clean Selected** | Cleans the checked rules after preview/confirmation |
| **Cancel** | Closes the dialog without cleaning |

### Analyze and preview

**Analyze** evaluates the selected rules and opens a preview window. Analysis is read-only: nothing is deleted or modified, including rules that normally truncate files or vacuum SQLite databases. Scans run in pooled background workers, check for cancellation cooperatively when the progress window is closed, and return sorted, deduplicated results.

**Status** shows protection reasons when an item is protected. WMT combines reasons such as `System attribute`, `System-owned`, `Access denied`, and `In use`. System-owned roots include `%SystemRoot%\Temp`, `%SystemRoot%\Logs`, `%SystemRoot%\System32`, `SysWOW64`, `WinSxS`, `servicing`, `SystemResources`, `WindowsApps`, and Windows Defender locations.

Preview columns:

- **RuleName**
- **Type** - file, folder, registry, or command action
- **Status** - protection state and whether the item can be removed
- **Path / Command**
- **Size**

Preview controls:

| Control | Purpose |
| --- | --- |
| **Hide protected** | Hides entries WMT marks as protected (checked by default) |
| **Clean Selected** | Deletes the selected preview rows |
| **Clean All** | Deletes every deletable row shown; external command actions are not run from this preview |
| **Close** | Closes the preview without cleaning |

Protected entries are never deleted by **Clean All**. **Clean All** confirms with a count and a warning that deletion is permanent. The Recycle Bin is not used.

### Automatic cleaning

The **Auto clean** interval runs the cleaner in the background while WMT is open or in the tray and Background Jobs are enabled. It uses the saved enabled-rule selection, not the current dialog selection. Automatic runs are recorded in the activity log and in `data\cleaner-auto-last.json`. See [Background Jobs and Tray](Background-Jobs-and-Tray).

### Cleaner engine and performance

Cleaner scanning and analysis use an embedded C# scanner that WMT compiles in the background at startup with `Add-Type`. It handles built-in robust rules and CleanerML search modes (`file`, `glob`, `walk.files`, `walk.all`, `walk.top`, and `deep`), applies regex/type filters and Winapp2 `ExcludeKeys`, and returns sorted, deduplicated targets. The original PowerShell scan paths remain as an automatic fallback if the accelerator is unavailable or a pattern cannot be parsed.

Analyze rows and deletion targets use the same matching, protection, and exclusion rules. Worker analysis honors `ExcludeKeys`, registry (`winreg`) destinations are previewed with hive/shared-store guards, command/process actions are not run during analysis, and `truncate`/`sqlite.vacuum` rules skip directories and filter SQLite files consistently in both main and worker paths.

Real-world benchmark on a saved selection of 13 built-in cleaners (no community rule sets enabled; 23,366 rows / 3.42 GB; read-only Analyze):

| Version | Runs | Median | Result |
| --- | --- | --- | --- |
| Before (PowerShell scanner) | 45.03 s / 47.44 s / 49.86 s | 47.44 s | Baseline |
| After (embedded C# scanner) | 6.85 s / 6.89 s / 6.90 s | 6.89 s | **6.89x faster** (~85.5% less time, ~40.5 s saved) |

The benchmark matched row counts and protection results; the only difference was one live file in `%SystemRoot%\Temp` changing size during the scan. The C# accelerator compiled once in 229–270 ms at startup, outside the Analyze timing.

## Fix Shortcuts (Broken Shortcut Manager)

**Fix Shortcuts** scans common shortcut locations for targets that no longer exist and lets you delete or repoint them. Each row shows the shortcut, its location, the broken target, and an optional new target.

| Column | Meaning |
| --- | --- |
| **Shortcut** | Shortcut file name |
| **Location** | Folder that contains the shortcut |
| **Action** | Planned action, such as delete or fix |
| **Details** | Reason or target information |
| **BrokenTarget** | The missing target path |
| **NewTarget** | Replacement target, when one was chosen |
| **FullPath** | Hidden full path used internally |

| Button | Action |
| --- | --- |
| **Delete Now** | Deletes the selected broken shortcuts |
| **Browse** | Picks a replacement target for the selected row |
| **Rescan** | Re-scans the shortcut locations |
| **Apply Fixes** | Repoints shortcuts that have a new target |
| **Close** | Closes the manager |

WMT scans common Start menu, desktop, and startup shortcut folders. It only edits or deletes shortcut (`.lnk`) files; the target programs and files are not touched. A shortcut whose target is temporarily offline (for example, on a disconnected drive) can appear broken even though it is valid.

## Clean Registry

**Clean Registry** opens the registry cleaner. It is the most consequential tool on this page: registry deletions can break applications or Windows features, and not every "obsolete" key is safe to remove.

See [Registry Cleaner](Registry-Cleaner) for the full workflow, scan categories, review columns, protection rules, and backup behavior.

## Clean Xbox Data

**Clean Xbox Data** asks for confirmation, then removes stored Xbox credentials and signs the current user out of Xbox services. Use it when the Xbox app is stuck on the wrong account or keeps failing to sign in.

This does not uninstall games, delete saves, or remove the Xbox app. After cleanup you must sign in again, and any app that depends on the cached Xbox token may ask for credentials.

## OneDrive: Free Up Space

The OneDrive card appears when OneDrive is detected. **Free Up Space** runs:

```text
attrib +U -P /s /d "<OneDrive>\*.*"
```

This marks files as **Unpinned** (Online Only) and removes the **Always keep on this device** flag, freeing local disk space. Files remain in OneDrive and re-download when opened.

- The action applies recursively to the OneDrive folder.
- It requires an active network connection to reopen files that are not cached.
- Files that are already Online Only are unaffected.
- If OneDrive is not installed or is disabled, the card's button is disabled and labeled **Not Installed**.

## What Cleanup does not do

- It does not uninstall applications. Use [Updates and Software](Updates-and-Software) or Windows Settings.
- It does not remove drivers. Use [Drivers](Drivers).
- It does not empty the Recycle Bin unless a rule explicitly targets it.
- It does not securely erase data. Deleted files may be recoverable until overwritten.
- It does not clean other user profiles unless a rule targets their folders and WMT has access.

## Before cleaning

1. Close applications that may be using the files you plan to delete.
2. Create a restore point if you are using registry cleaning or aggressive rule sets.
3. Start with **Analyze**, review the paths, and uncheck anything you do not recognize.
4. Avoid **Clean All** on community rule sets until you have reviewed them.
5. Keep backups of application settings that live in temp or cache folders.

## Related pages

- [Registry Cleaner](Registry-Cleaner)
- [Disk Usage Analyzer](Disk-Usage-Analyzer)
- [Background Jobs and Tray](Background-Jobs-and-Tray)
- [Settings and Data](Settings-and-Data)
- [Security](Security)
