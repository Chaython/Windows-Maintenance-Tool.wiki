# Windows Maintenance Tool

Windows Maintenance Tool (WMT) is a Windows 10 and Windows 11 desktop utility that brings system maintenance, software management, diagnostics, and administrative shortcuts into a searchable interface. It is built with PowerShell and WPF and is distributed as a portable executable; it is not a traditional MSI application.

> **Use system-maintenance tools carefully.** Some WMT actions change Windows settings, remove files, alter drivers, or affect network access. Read the description and confirmation prompt, make a backup when appropriate, and run only actions you understand.

## Get started

- [Install and launch WMT](Installation.md) using WinGet, a portable release, or the source script.
- [Learn the interface and features](Using-WMT.md), including software updates, cleanup, drivers, system repair, tweaks, and automation.
- [Troubleshoot common problems](Troubleshooting.md) and prepare useful details for a bug report.
- [Understand stable and rolling releases](Updates-and-Releases.md) and how to verify downloads.
- [Read about privacy and local data](Privacy.md).
- [Review security and artifact verification](Security.md).

## Quick start

Install the WinGet package from PowerShell or Windows Terminal:

```powershell
winget install --id Chaython.WindowsMaintenanceTool --exact
```

After installation, open a new terminal and run:

```powershell
wmt
```

You can also launch WMT from the Start menu. The WinGet package manages a portable application; it does not install WMT as a conventional MSI program. Use WinGet to update or uninstall a WinGet-managed copy.

## What it can do

WMT includes tools for Windows and third-party software updates, repair and recovery, cleanup, driver inventory, network and DNS settings, firewall rules, system tweaks, disk analysis, NTFS compression, startup management, restore points, and system reports. Optional provider integrations can also search or manage software and game libraries.

The exact tools and available actions can vary by WMT version, Windows configuration, provider installation, authentication, and permissions. See [Using WMT](Using-WMT.md) for a feature-by-feature guide.

## Requirements and permissions

- Windows 10 or Windows 11.
- PowerShell 5.1 or later for running the PowerShell script directly.
- Internet access for online scans, provider metadata, downloads, and community cleaner definitions. Many local tools can still be used without internet access.
- Administrator access for many system-maintenance actions. Some features request elevation for an individual action; the source batch launcher may request elevation when starting the app.

## Project links

- [Source code and project README](https://github.com/Chaython/Windows-Maintenance-Tool)
- [Stable releases](https://github.com/Chaython/Windows-Maintenance-Tool/releases/latest)
- [Issues and feature requests](https://github.com/Chaython/Windows-Maintenance-Tool/issues)
- [Published privacy policy](https://github.com/Chaython/Windows-Maintenance-Tool/blob/Main/PRIVACY.md)

When reporting a problem, include the WMT version, Windows version, installation method, exact reproduction steps, and the complete error or relevant activity-log output. Do not post passwords, access tokens, or other credentials.
