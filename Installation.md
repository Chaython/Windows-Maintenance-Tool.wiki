# Install and launch WMT

Windows Maintenance Tool (WMT) is distributed as a portable executable. WinGet can install and manage that portable package, but WMT is not a traditional MSI application.

## Choose an installation method

| Method | Best for | Notes |
| --- | --- | --- |
| WinGet | Most users | Package-managed portable app, Start menu entry, and `wmt` command alias |
| Portable release | Users who want to manage the executable themselves | Download and run the EXE; keep it in a stable folder |
| PowerShell script | Contributors and users running from source | Requires PowerShell 5.1+ and the project files |

## Install with WinGet

Open PowerShell or Windows Terminal and run:

```powershell
winget install --id Chaython.WindowsMaintenanceTool --exact
```

If WinGet asks you to accept source or package agreements, review them and follow the prompt. After installation, open a **new** terminal and launch WMT with:

```powershell
wmt
```

You can also find Windows Maintenance Tool in the Start menu. If the `wmt` command is not recognized, see [Troubleshooting](Troubleshooting.md#the-wmt-command-is-not-recognized).

### Upgrade or remove a WinGet installation

Use WinGet to manage the package:

```powershell
winget upgrade --id Chaython.WindowsMaintenanceTool --exact
winget uninstall --id Chaython.WindowsMaintenanceTool --exact
```

Do not move or manually delete files from the WinGet-managed installation directory. Uninstalling the application and deleting its separate settings or generated data are different operations; review [Privacy and local data](Privacy.md) before removing user data.

## Download the portable release

1. Open the official [latest stable release](https://github.com/Chaython/Windows-Maintenance-Tool/releases/latest).
2. Download `WindowsMaintenanceTool.exe`. For a newer release, download its checksum and attestation bundle as well and verify them as described in [Security](Security.md).
3. Save the EXE in a folder you control, such as a dedicated folder under your user profile.
4. Run the EXE. If Windows displays a security warning, verify the release before deciding whether to continue.

The portable release does not have an MSI setup wizard. Keep it in a stable location if you enable Start with Windows, scheduled compression, or other behavior that stores a path to the executable. If you move it later, revisit those settings and confirm that scheduled tasks still point to the correct location.

## Run from the source repository

Only run source code that you obtained from a repository you trust. To clone the official project:

```powershell
git clone https://github.com/Chaython/Windows-Maintenance-Tool.git
Set-Location .\Windows-Maintenance-Tool
```

Launch the script directly:

```powershell
powershell.exe -NoProfile -File .\WMT-GUI.ps1
```

If your PowerShell execution policy blocks the script, first review the source and your organization's policy. If appropriate for your environment, you can bypass the policy for this PowerShell process only:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\WMT-GUI.ps1
```

The repository also contains `Start_WMT_GUI.bat`. Unlike direct script launch, the batch launcher requests administrator elevation when starting WMT and performs online update checks. Inspect the current launcher contents and its download sources before using it, especially when working from a source checkout.

## Administrator permissions

WMT includes both read-only views and actions that modify protected Windows resources. Many maintenance features need administrator access. Depending on the action and launch method, Windows may show a User Account Control (UAC) prompt or the action may require WMT to be started elevated.

Approve elevation only when you intended to run that action. Declining a prompt can prevent the requested operation from completing; it does not mean you need to elevate every application you run.

## Application data and moving WMT

WMT writes reports, backups, settings, caches, and other feature data locally. Some output is kept in a `data` folder next to the script/application; provider caches and optional authentication data may also be kept in the Windows user profile. Exact files depend on the features and providers you use. See [Privacy and local data](Privacy.md) for examples and removal guidance.

- For a manually managed portable copy, keep the EXE in a stable folder and back up any data you want to retain before moving or replacing files.
- For a WinGet installation, let WinGet manage the application directory. Do not rely on its internal path as a permanent location.
- Before removing an old copy, moving the application, or cleaning its data, disable or update any startup entries and scheduled jobs that refer to its old path.
