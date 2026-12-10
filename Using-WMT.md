# Using Windows Maintenance Tool

WMT gathers many Windows and third-party maintenance tasks in one searchable desktop interface. The available controls vary with the installed version, Windows configuration, installed provider tools, network access, and permissions.

Treat each operation as a separate task: read its description, check the selected target, and review any confirmation prompt before applying changes.

## A safe first run

1. Launch WMT from the Start menu, the `wmt` command, or the portable EXE.
2. Confirm the application version and let initial background loading finish.
3. Open **Support & Credits** and review startup, tray, background-job, and update-scan settings.
4. Open **Updates > Providers** and enable only the package sources you use.
5. Prefer inventory, scan, analyze, preview, or export actions before delete, repair, install, or toggle actions.
6. Back up files, settings, drivers, or registry data when the feature offers that option.
7. Apply one group of changes at a time. Note any requested restart or sign-out, then verify the result.

Create a Windows restore point before broad system changes when System Protection is available. A restore point is not a substitute for a backup of personal files.

## The basic safety pattern

Most WMT workflows follow four stages:

| Stage | Examples | What to check |
| --- | --- | --- |
| **Inventory** | Driver list, firewall rules, startup items, restore points | Is the list complete? Is the provider or service loaded? |
| **Analyze or preview** | Disk Usage scan, cleanup analysis, DISM CheckHealth | What exactly was found, and where? |
| **Apply** | Clean selected, update checked, remove old drivers, set DNS | Is the selection correct? Do you have a backup or rollback path? |
| **Verify** | Re-scan, reopen the page, check the activity log, reboot | Did the operation finish? Did it change what you intended? |

If a feature does not offer a preview, read its confirmation prompt especially carefully.

## Common tasks

### Check for software updates

Open **Updates**, choose **Refresh All** (or press **F5**), review the rows, then update checked packages or all packages. Providers are optional and can finish independently.

See [Updates and Software](Updates-and-Software).

### Install a popular application

Open **Updates > Software Catalog**, filter by category, select applications, and choose **Install Selected**. The catalog uses WinGet.

See [Software Catalog](Software-Catalog).

### Find and manage games

Open **Software Catalog > Your Library** to combine Steam, Epic/Legendary, and GOG/GOGDL titles. Refresh the library after changing provider sign-in or library paths.

See [Game Library](Game-Library).

### Repair Windows files

Open **System Health** and run **SFC Scan**, **DISM Check**, **DISM Restore**, **CHKDSK**, or the combined **Quick Fix**. Repairs can take a long time.

See [System Health](System-Health).

### Find what is using disk space

Open **Utilities > Disk Usage** or **My Device > Storage Drives > Disk Usage**, choose a folder or drive, and scan. Use the treemap and Details view to inspect large items before deleting anything.

See [Disk Usage Analyzer](Disk-Usage-Analyzer).

### Benchmark a drive

Open **My Device > Storage Drives > Benchmark**, choose the target and test size, select the **WMT** or **CrystalDiskMark-compatible** profile, and click **Run Benchmark**. Use **1024 MB** for comparisons. The run writes a temporary file to the drive and deletes it when it finishes.

See [Drive Benchmark](Drive-Benchmark).

### Clean temporary files and caches

Open **Cleanup > Delete Temp Files**. The advanced cleaner lets you filter rules, analyze targets, and clean only what you select. Review protected or in-use items instead of forcing them.

See [Cleanup](Cleanup).

### Clean the registry

Open **Cleanup > Clean Registry**, choose scan areas, run the deep scan, and review risk, confidence, and default action before applying fixes. WMT creates a backup first.

See [Registry Cleaner](Registry-Cleaner).

### Compress a folder or drive

Open **Utilities > Compact Compression**, choose a folder or local NTFS drive, select a method, and compress. Add the target to the tracked list if you want scheduled recompression.

See [Compact Compression](Compact-Compression).

### Review or remove drivers

Open **Drivers** to inventory third-party Driver Store packages. Back up drivers before removing old or unattached packages, and treat status labels as guidance rather than a guarantee of safety.

See [Drivers](Drivers).

### Change DNS or network settings

Open **Network & DNS** for diagnostics, DNS presets, custom DNS, DoH templates, routes, and hosts management. Record your current configuration first.

See [Network and DNS](Network-and-DNS).

### Manage firewall rules

Open **Firewall** to search, add, edit, enable, disable, delete, import, or export rules. Verify direction, action, protocol, and port before saving.

See [Firewall](Firewall).

### Change Windows settings

Open **Tweaks** and read each button's current state and action. Export a JSON snapshot before applying a large set of changes.

See [Tweaks](Tweaks).

### Manage startup items and restore points

Open **Utilities > Startup Manager** or **Utilities > Restore Manager**. Disable startup entries only when you recognize the publisher; create restore points before major changes.

See [Startup and Restore](Startup-and-Restore).

### Run reports and other utilities

Open **Utilities** for system reports, WinRE status, SSD trim, .NET roll-forward, Group Policy installation, and activation. Release download counts are on the separate **Download Stats** page.

See [Utilities](Utilities).

## Understanding permissions and prompts

- Many actions need administrator access. WMT may request elevation per action or require an elevated launch.
- Read the UAC prompt and match it to the action you intended.
- Some operations open a separate elevated console. Do not close it until the command finishes.
- Declining elevation cancels that operation; it does not damage WMT.
- Custom PowerShell update commands and optional provider tools run with the permissions available to WMT. Only use commands and providers you trust.

## Understanding destructive actions

Some actions are difficult or impossible to undo:

- Deleting files, drivers, restore points, or registry keys.
- Purging firewall rules or restoring firewall defaults.
- Resetting the network stack, which can clear static IP, DNS, gateway, and route settings.
- Disabling services, startup items, or Windows Update.
- Enabling Test Mode or restarting directly to UEFI.
- Compressing a whole drive, which changes how files are stored.

For these actions:

1. Read the complete confirmation.
2. Confirm the target path, rule, package, drive, or setting.
3. Create the offered backup or export.
4. Prefer a narrow selection over "all" when possible.
5. Verify after the operation and keep a rollback plan.

## Activity log and reports

The activity log records what WMT attempted and where a failure occurred. Use it together with any report or exported file.

When asking for help, include:

- WMT version and whether you used WinGet, a portable release, or source.
- Windows edition and version.
- The page, provider, or operation involved.
- Exact steps to reproduce the issue and the expected versus actual result.
- Complete error text and relevant log output, after checking it for personal data.
- Whether a restart or retry changes the result.

Never include passwords, API keys, session tokens, or unredacted credential files.

## Feature guides

- [Updates and Software](Updates-and-Software)
- [Software Catalog](Software-Catalog)
- [Game Library](Game-Library)
- [System Health](System-Health)
- [My Device](My-Device)
- [Drive Benchmark](Drive-Benchmark)
- [Disk Usage Analyzer](Disk-Usage-Analyzer)
- [Cleanup](Cleanup)
- [Registry Cleaner](Registry-Cleaner)
- [Compact Compression](Compact-Compression)
- [Drivers](Drivers)
- [Network and DNS](Network-and-DNS)
- [Firewall](Firewall)
- [Tweaks](Tweaks)
- [Startup and Restore](Startup-and-Restore)
- [Utilities](Utilities)

## Related reference

- [Interface and Navigation](Interface-and-Navigation)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Background Jobs and Tray](Background-Jobs-and-Tray)
- [Troubleshooting](Troubleshooting)
- [Security](Security)
