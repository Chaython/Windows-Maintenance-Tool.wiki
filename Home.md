# Windows Maintenance Tool

Windows Maintenance Tool (WMT) is a portable Windows 10 and Windows 11 maintenance application. It brings software updates, system repair, cleanup, driver inventory, network and DNS controls, firewall rules, tweaks, disk analysis, NTFS compression, startup management, restore points, and system reports into one searchable desktop interface.

WMT is built with PowerShell and WPF. It is distributed as a portable executable or a PowerShell script, not as a traditional MSI application.

![Package Updates page in WMT v6.9](images/01-updates.png)

*The Package Updates page after a scan. Screenshots in this wiki were captured from WMT v6.9 on a test system; personal identifiers and network details have been redacted.*

> **Use maintenance tools carefully.** Some WMT actions change Windows settings, delete files, remove drivers, alter firewall rules, or reset network configuration. Read the description and confirmation prompt, make a backup when appropriate, and run only actions you understand.

## Start here

| If you want to… | Read |
| --- | --- |
| Install, update, or remove WMT | [Installation](Installation.md) |
| Learn the window layout, search, and shortcuts | [Interface and Navigation](Interface-and-Navigation.md) |
| Follow safe task-based workflows | [Using WMT](Using-WMT.md) |
| Check for and apply software updates | [Updates and Software](Updates-and-Software.md) |
| Browse or install popular applications | [Software Catalog](Software-Catalog.md) |
| Manage Steam, Epic, and GOG games | [Game Library](Game-Library.md) |
| Repair Windows files and disk errors | [System Health](System-Health.md) |
| Review hardware, battery, and storage details | [My Device](My-Device.md) |
| Find what is using disk space | [Disk Usage Analyzer](Disk-Usage-Analyzer.md) |
| Clean temporary files, caches, and traces | [Cleanup](Cleanup.md) |
| Scan and back up the registry | [Registry Cleaner](Registry-Cleaner.md) |
| Compress folders or drives | [Compact Compression](Compact-Compression.md) |
| Inventory and clean driver packages | [Drivers](Drivers.md) |
| Change DNS, hosts, or network settings | [Network and DNS](Network-and-DNS.md) |
| Manage Windows Firewall rules | [Firewall](Firewall.md) |
| Change Windows settings safely | [Tweaks](Tweaks.md) |
| Manage startup items and restore points | [Startup and Restore](Startup-and-Restore.md) |
| Use reports, WinRE, .NET, and other tools | [Utilities](Utilities.md) |
| Understand tray mode and background work | [Background Jobs and Tray](Background-Jobs-and-Tray.md) |
| Find settings and generated files | [Settings and Data](Settings-and-Data.md) |
| Learn keyboard shortcuts | [Keyboard Shortcuts](Keyboard-Shortcuts.md) |
| Fix a problem | [Troubleshooting](Troubleshooting.md) |
| Verify a download or review security | [Security](Security.md) |
| Understand local data handling | [Privacy](Privacy.md) |
| Choose stable or rolling builds | [Updates and Releases](Updates-and-Releases.md) |
| Build or contribute to WMT | [Developer Guide](Developer-Guide.md) |

## What WMT can do

- **Updates and software:** scan WinGet, Microsoft Store, Windows Update, language package managers, PowerShell modules, Chocolatey, Scoop, Steam, Epic/Legendary, and GOG/GOGDL where available.
- **Software and game libraries:** browse a curated application catalog and a combined library of installed or owned games.
- **Repair and diagnostics:** run SFC, DISM CheckHealth/RestoreHealth, CHKDSK, Quick Fix, WinRE checks, and Windows Update repair.
- **Cleanup:** preview and remove temporary files, caches, logs, Recycle Bin contents, browser traces, broken shortcuts, and advanced community cleaner rules.
- **Drivers:** inventory third-party Driver Store packages, classify their usage, back them up, and remove ghost or old packages with safeguards.
- **Network:** flush DNS, reset networking, choose DNS providers, configure DNS-over-HTTPS, edit hosts, and manage firewall rules.
- **Tuning:** state-aware toggles for Windows services, power, Explorer, taskbar, privacy, gaming, updates, and more, with JSON export/import.
- **Storage:** WinDirStat-style disk usage analysis and tracked NTFS/Compact compression with an optional scheduled task.
- **Management:** startup apps, scheduled tasks, context-menu entries, services, and System Restore points.

The exact tools and available actions vary by WMT version, Windows edition and build, installed providers, sign-in state, network access, and permissions.

## Requirements and permissions

- Windows 10 or Windows 11.
- PowerShell 5.1 or later when running `WMT-GUI.ps1` directly.
- Internet access for online scans, provider metadata, downloads, and community cleaner definitions. Many local tools work offline.
- Administrator access for many maintenance actions. Some actions request elevation individually; the source batch launcher requests elevation when starting WMT.

WMT does not replace a backup. Create a restore point before broad system changes when System Protection is available, and keep independent backups of personal files.

## Project links

- [Source code and project README](https://github.com/Chaython/Windows-Maintenance-Tool)
- [Stable releases](https://github.com/Chaython/Windows-Maintenance-Tool/releases/latest)
- [Rolling preview](https://github.com/Chaython/Windows-Maintenance-Tool/releases/tag/rolling)
- [Issues and feature requests](https://github.com/Chaython/Windows-Maintenance-Tool/issues)
- [Published privacy policy](https://github.com/Chaython/Windows-Maintenance-Tool/blob/Main/PRIVACY.md)

When reporting a problem, include the WMT version, Windows version, installation method, exact reproduction steps, and the complete error or relevant activity-log output. Remove passwords, tokens, account names, and other personal data before posting logs or screenshots.
