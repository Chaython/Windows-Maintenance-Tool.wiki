# Using Windows Maintenance Tool

WMT gathers many Windows and third-party maintenance tasks in one searchable desktop interface. The available controls vary with the installed version, Windows configuration, installed provider tools, network access, and permissions. Treat each operation as a separate task: read its description, check the selected target, and review any confirmation prompt before applying changes.

## A safe first run

1. Launch WMT from the Start menu, the `wmt` command, or the portable EXE.
2. Confirm the application version and review the current system state before making changes.
3. Use **Quick Find** or the navigation buttons to open the relevant section.
4. Prefer inventory, scan, analyze, preview, or export actions before delete, repair, install, or toggle actions.
5. Back up files, settings, drivers, or registry data when the feature offers that option.
6. Apply one group of changes at a time. Note any requested restart or sign-out, then verify the result.

Create a Windows restore point before broad system changes when System Protection is available. A restore point is not a substitute for a backup of personal files.

## Navigation and search

### Quick Find

Quick Find searches for tools by name or related description. Press **Ctrl+Shift+F** to focus it. Results may include matching actions as well as links to a section.

Some results expose the same action button used by the original page. Selecting one can run that action immediately, rather than merely opening its page. Review the result label and any confirmation prompt before clicking. Context-dependent or unavailable actions may instead direct you to their section.

### Page search and keyboard shortcuts

| Shortcut | Behavior |
| --- | --- |
| **F5** | Refreshes the visible Updates, Drivers, Firewall, or Your Library view when that view has an enabled refresh action. |
| **Ctrl+F** | Focuses the active page's search field where supported; otherwise focuses Quick Find. When the activity log has focus, it searches the log. |
| **Ctrl+Shift+F** | Focuses global Quick Find. |

F5 on the Updates page starts an explicit scan; simply opening that page does not necessarily scan providers. The shortcuts reuse the page's normal actions and respect disabled controls. They do not refresh every page.

## Updates and software search

The Updates page can query Windows and software providers such as WinGet, Microsoft Store, Chocolatey, Scoop, language-package tools, PowerShell tools, and supported game providers. Providers are optional and have independent requirements: a provider may need to be installed, configured, authenticated, online, or available in `PATH`.

### Checking and applying updates

1. Open **Updates** and start a scan.
2. Wait for providers to report results. Providers can finish at different times; an unavailable provider does not necessarily invalidate results from the others.
3. Review the package name, source, current version, and proposed version. Investigate unknown or unexpected entries before changing them.
4. Update individual packages where possible. Use batch or update-all controls only after reviewing the full selection.
5. Read any provider prompt and follow the provider's instructions. Some updates may open or delegate work to their own application.

WMT can search software catalogs and show package metadata where the provider supports it. Search results may include install, update, uninstall, or repair actions depending on the package's detected state and provider capabilities.

### Provider controls and custom commands

Supported providers may have separate controls for update scans, package search, game/library search, or metadata. Disabling a provider in one workflow does not necessarily disable every other workflow.

WMT also supports custom PowerShell update commands for selected packages. These commands run with the permissions available to WMT and can make arbitrary changes. Only create or run commands you understand. Supported placeholders include `{id}`, `{name}`, `{source}`, `{version}`, and `{available}`; check the current UI or project README for the syntax supported by your installed version.

## Your Library: games and applications

Your Library can combine installed software and supported Steam, Epic/Legendary, and GOG/GOGDL titles. Availability depends on installed provider tools, account sign-in, provider caches, and the library locations registered with those providers.

- Use the library search and sorting controls to find a title or filter by provider.
- Refresh the library after changing provider sign-in or library locations. A refresh can rebuild provider metadata and may take time.
- Install owned Epic or GOG titles through their provider-backed install dialogs. Review the target folder and optional download settings before starting.
- Launch, uninstall, repair, or open a supported install location from a library entry when the provider exposes that action.
- Use **Locate / Import** to register an existing supported game installation. Importing registers the folder with the provider; it does not download or move the game files.
- For Steam, WMT relies on Steam library registration and game manifests. If a folder is not recognized, add or verify the library in Steam rather than creating or editing manifest files yourself.

Authentication for optional providers is handled by those providers. Do not share account tokens or credential files in a support request.

## System Health and repair

System Health provides access to Windows repair and diagnostic operations such as SFC, DISM, CHKDSK, common repair routines, Windows Recovery Environment status, and Windows Update repair.

- Repair scans can take a long time and may use significant disk or network resources.
- DISM RestoreHealth may need Windows Update or a repair source.
- CHKDSK behavior depends on the selected volume and options; some checks may require a restart or lock the volume.
- Do not interrupt a repair operation unless it is clearly stuck and you understand the consequences.
- Record the complete output and any exit status if an operation fails.

These are Windows servicing tools surfaced through WMT; they do not guarantee that every hardware or operating-system problem can be repaired.

## My Device and storage

My Device can summarize Windows, CPU, memory, GPU, motherboard, storage, network, battery, and power information. Depending on the hardware and permissions, it can also expose drive-health details, benchmarks, memory actions, and shortcuts to Windows management tools. Export a report if you need to include system details in a bug report, then check it for personal information before sharing.

### Disk Usage Analyzer

Open Disk Usage Analyzer from **Utilities** or **My Device > Storage Drives**.

1. Select a folder or drive and start a scan.
2. Use the treemap to identify large items and the Details tree to browse the scanned hierarchy.
3. Select a folder to explore it; **Back** and **Up** use the current in-memory scan results.
4. Use the context menu to open locations, copy paths, view file properties, or perform supported file actions.
5. Export a report if needed.

Starting a new scan reads the selected location again. Scans may take time and may omit files that Windows denies access to. The analyzer helps locate disk usage; it does not determine whether a file is safe to remove. Inspect targets before deleting them.

## Cleanup and registry tools

Cleanup can include temporary files, Recycle Bin contents, caches, logs, broken shortcuts, and optional community cleaner definitions. The exact targets depend on the selected cleaner rules and installed WMT version.

- Use analyze or preview before deletion and inspect the target list.
- Some files may be in use, protected by Windows, or needed by an application. Do not force removal just because a cleaner reports an item.
- Community definitions can change independently of WMT. Review which definition sources and selections are enabled.
- Automatic cleanup uses saved selections and settings. Review those selections and the schedule before enabling it.
- Registry-cleaner entries include risk or confidence information. Some are intentionally review-only and are not changed automatically.
- Create or review backups before registry or hosts-file changes where the feature supports them.

Cleanup is not a general-purpose way to improve performance. Removing data can sign you out, clear application state, or make recovery harder.

## Drivers

The Drivers page inventories third-party packages in the Windows Driver Store and can classify packages as in use, old, unattached, or inactive. These labels help with review; they are not a guarantee that a package is safe to delete.

- Use search and filters to identify a specific provider, device class, status, or package.
- Export a driver inventory or back up packages before cleanup.
- Review the device-usage context and confirmation prompt before removing anything.
- Prefer a full refresh when you need current inventory; cached rows may be reused between visits.
- Use Windows Update or the hardware manufacturer's official support channel for driver updates.

Removing the wrong driver can make a device stop working or complicate recovery. Keep an appropriate backup and a way to restore network or storage drivers before cleanup.

## Network, DNS, and firewall

Network tools can flush DNS, reset network settings, set IPv4/IPv6 DNS servers, manage DNS-over-HTTPS templates, inspect routing tables, edit the hosts file, or apply supported hosts lists. These changes can affect every application on the computer.

- Record your existing DNS or network configuration before changing it.
- Prefer DHCP or the intended organization-provided settings on managed devices.
- A network reset can disconnect the current session or require a restart.
- Back up the hosts file and review the source and contents of any hosts list before applying it.

Firewall Manager can search, add, edit, enable, disable, delete, import, or export firewall rules. A permissive or incorrect rule can expose services to networks. Verify the rule's direction, profile, protocol, ports, addresses, and program before saving it. Use restore-defaults or purge actions only when you understand which rules will be affected.

## Tweaks and Windows settings

The Tweaks page exposes settings for Windows services, power, hibernation, pagefile, taskbar, Explorer, privacy, search, notifications, gaming, visual effects, and other features. Names and availability vary across Windows releases.

- Check the current setting before changing it; use the corresponding toggle or revert action to undo where available.
- Export the current tweak configuration to JSON before applying a large set of changes. Importing a file can apply multiple settings; inspect its contents and use a trusted export.
- Some changes need a sign-out or restart.
- Disabling the pagefile is not recommended: it can reduce available committed memory and prevent crash dumps. If you change pagefile settings, understand the saved restore behavior and restart requirement.
- Windows policy, edition, or organization management may override a setting or prevent it from being changed.

## Startup, restore, and utilities

Startup Manager provides views into startup applications, scheduled tasks, context-menu entries, and services. Disable entries only when you recognize the publisher and understand what depends on them. A scheduled task or service may support security, hardware, backup, or accessibility software.

Restore Manager exposes System Protection and restore-point operations supported by Windows. Confirm that protection is enabled for the relevant drive and that a restore point completed successfully; restore points do not replace file backups.

Other Utilities may include Compact Compression, a context-menu builder, system reports, release download statistics, .NET configuration, and shortcuts to Windows administrative tools. Some actions use Windows components or optional third-party utilities.

### Compact Compression

Compression can apply NTFS or supported Compact modes to selected files, folders, or drives. Compression changes storage and performance characteristics; it is not encryption or a backup. Review the target, available free space, and selected mode before starting.

Tracked targets can be recompressed automatically through Windows Task Scheduler, including while WMT is closed. Review the tracked paths, skip list, schedule, and last-run result. Keep the application and its generated data in a stable location so scheduled work can find the expected files.

## Background jobs, tray mode, and automation

WMT can run selected background jobs and update scans while minimized or in the system tray. **BG Jobs** and **Update Scans** are separate controls in Support & Credits; disabling one does not necessarily disable the other.

Before enabling background behavior:

1. Review the specific scan, cleaner, or compression schedule.
2. Confirm the selected providers and cleanup targets.
3. Check what happens when WMT is hidden or closed; some scheduled tasks are independent of the window.
4. Confirm the application's path will remain stable.

Turn off schedules you no longer want and verify that the related Windows task or startup setting is removed or updated when you move or uninstall WMT.

## Logs, reports, and support

Use the activity log and available reports to understand what WMT attempted and where a failure occurred. Log details can include file paths, package names, device details, or other system information.

When opening an issue, include:

- WMT version and whether you used WinGet, a portable release, or source.
- Windows edition and version.
- The page, provider, or operation involved.
- Exact steps to reproduce the issue and the expected versus actual result.
- Complete error text and relevant log output, after checking it for personal data.
- Whether a restart or retry changes the result.

Never include passwords, API keys, session tokens, or unredacted credential files. See [Troubleshooting](Troubleshooting.md) for issue-specific checks and the official [GitHub Issues](https://github.com/Chaython/Windows-Maintenance-Tool/issues) page.
