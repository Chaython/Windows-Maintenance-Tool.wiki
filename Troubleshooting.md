# Troubleshooting

Start with the exact error message and the operation that produced it. WMT uses Windows components and optional external providers, so a problem with one provider or feature does not necessarily mean the entire application is unavailable.

## WMT does not start

1. Confirm that you downloaded WMT from the official [GitHub releases](https://github.com/Chaython/Windows-Maintenance-Tool/releases) or installed it from the expected WinGet package.
2. If you downloaded the portable EXE, check that the download completed and that Windows Security or another security product did not quarantine it. Verify the release before deciding whether to allow it.
3. If you installed with WinGet, launch WMT using `wmt` or the Start menu entry. Do not move the package-managed executable.
4. For a source checkout, confirm that you are in the official repository and that `WMT-GUI.ps1` is present. Try the direct PowerShell launch described in [Installation](Installation.md#run-from-the-source-repository).
5. Check Windows Security protection history and any available application error details. Do not restore or allow a file until you have verified its origin.

If a UAC prompt appears, only approve it if you intended to start WMT using the selected launcher or run an administrator-only action. The repository batch launcher requests elevation at startup; direct script launch behaves differently.

## The `wmt` command is not recognized

1. Confirm that WinGet is available and the package installation completed:

   ```powershell
   winget list --id Chaython.WindowsMaintenanceTool --exact
   ```

2. If the package is missing, install it:

   ```powershell
   winget install --id Chaython.WindowsMaintenanceTool --exact
   ```

3. Close and reopen PowerShell or Windows Terminal so the command environment refreshes.
4. Try launching WMT from the Start menu.

If Start menu launch works but the command does not, the issue is likely the package command alias or terminal environment rather than WMT itself.

## WinGet install, upgrade, or uninstall fails

First read the complete WinGet error. Source, network, agreement, package, and package-manager errors have different causes. You can refresh WinGet's configured sources and retry:

```powershell
winget source update
winget upgrade --id Chaython.WindowsMaintenanceTool --exact
```

For a first-time install, use `winget install` instead of `winget upgrade`. Check that the package ID is exact, that WinGet's sources are enabled, and that your network permits access to those sources. For removal, use `winget uninstall --id Chaython.WindowsMaintenanceTool --exact`.

Do not delete the WinGet-managed installation directory to work around a package-manager error. If WinGet still fails, include the command and full error output in a report.

## A feature says administrator access is required

Operations involving protected files, services, drivers, firewall rules, registry keys, or Windows settings may require elevation. Use the feature's supported elevation prompt or start WMT elevated only when appropriate for your environment. Declining a prompt may cancel the operation. Do not approve a prompt whose origin or requested action is unclear.

## Updates or package searches fail

- Check the provider's availability and sign-in state. Some providers need a separate CLI or package manager installed and available in `PATH`.
- Confirm that the provider is enabled for the specific operation: update scanning, package search, game/library search, and metadata may have separate controls.
- Check internet access, proxy configuration, and any provider-specific agreement or authentication requirement.
- Retry one provider at a time. A failure from one source does not prove that other sources failed.
- If an update is reported for an unknown package or version, inspect its provider, identifier, and metadata before applying it.
- If a scan appears stuck, allow time for a slow provider and review the activity log for a timeout or provider-specific error.

For Steam, Epic/Legendary, or GOG/GOGDL, verify the provider's own installation, authentication, and registered library paths. Refresh the library after changing these.

## A repair or system-health operation fails

- Capture the full output, exit code if shown, and the name of the operation (for example SFC, DISM, or CHKDSK).
- Check that the selected drive or Windows installation is correct and that WMT has the required access.
- DISM RestoreHealth may require internet access or a valid repair source.
- Some disk checks require a restart or exclusive access to a volume.
- Avoid repeatedly interrupting a long-running repair. If it consistently fails, search the exact Windows error code and include it in a report.

## A tweak has an unexpected effect

Use the corresponding revert or toggle action if available. If you exported a known-good Tweaks JSON file, inspect it and import it to restore the prior configuration. Some changes take effect only after signing out or restarting Windows.

If an imported configuration changes more settings than expected, stop applying additional changes and compare the file with the export you trust. Do not import JSON from an untrusted source.

## Cleanup, registry, or driver results are unclear

- Use preview or analyze mode before deleting files and read each selected target.
- Registry entries marked review-only are informational and intentionally are not modified automatically.
- Create or verify a backup before registry or hosts-file changes where supported.
- Driver status labels help with inventory, but do not by themselves establish that a driver is safe to remove. Back up packages and verify device usage first.
- If files are in use or protected, do not force deletion without understanding why they are protected.

## Network, DNS, or firewall changes caused a problem

Restore the network configuration you recorded before the change, or use the relevant Windows network settings. A DNS change can affect name resolution; a reset may disconnect you or require a restart. For firewall changes, identify and reverse the specific rule instead of purging the full policy.

On a managed work or school device, consult the administrator before changing DNS, firewall, hosts-file, or policy settings.

## Disk Usage Analyzer is slow or omits files

Recursive scans can take a long time on large drives, network locations, or folders with many files. Access-denied files may not be included. Confirm the selected path, allow the scan to finish, and check whether the current account has permission to read the location. A new scan reads the location again; Back and Up navigation reuse the existing scan results.

## Background cleanup or scheduled compression did not run

For automatic cleanup, confirm that the interval is enabled, the intended cleaner selections were saved, and **BG Jobs** is enabled if required by that job. For Compact Compression, review tracked targets, the schedule, last-run status, and the generated Windows scheduled task. Confirm that WMT and its data have not moved since the task was configured.

For periodic update scans, check **Update Scans** separately from **BG Jobs**, and confirm that WMT is still running in the tray if the scan depends on the active app. A background schedule can run with the main window closed only where that feature is designed to use a separate scheduled task.

## Application data or settings are missing

WMT writes some generated files to a `data` folder next to the script/application and may store provider caches or optional authentication data in Windows user-profile folders. Check both the current application location and the relevant `%APPDATA%` / `%LOCALAPPDATA%` locations. Do not delete broad AppData folders while trying to reset WMT.

Before reinstalling or removing data, back up settings, exports, reports, and any other files you want to keep. See [Privacy and local data](Privacy.md) for what may be stored locally.

## Prepare a useful bug report

Open an issue at [GitHub Issues](https://github.com/Chaython/Windows-Maintenance-Tool/issues) and include:

- WMT version and installation method (WinGet, portable release, or source).
- Windows edition and version.
- The affected page, provider, or operation.
- Steps to reproduce, the expected result, and the actual result.
- Complete error text, relevant activity-log output, and any exit code.
- Whether a restart or a second attempt changes the result.

Review screenshots, reports, and logs for personal information before attaching them. Never attach passwords, API keys, session tokens, or credential files.
