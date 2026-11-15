# Startup and restore

WMT provides two related tools for controlling what runs and how to recover:

- **Startup Manager** - reviews and changes startup apps, scheduled tasks, context-menu entries, and services.
- **System Restore Manager** - lists, creates, deletes, and restores System Restore points.

Both open from **Utilities** and from the **Startup** and **Restore** buttons on **My Device**.

## Startup Manager

![Startup Manager with tabbed lists](images/14-startup-manager.png)

*Startup Manager. Each tab has its own search box, item count, **Clear** button, and action bar.*

Startup Manager opens in its own window with four tabs. Each tab has its own search box, item count, **Clear** button, and action bar. Tabs load on first use.

### Common actions

| Button | Action |
| --- | --- |
| **Refresh** | Re-reads the current tab |
| **Details** | Opens an editor for the selected entry, including command, location, and an **Open Registry** action |
| **Enable** | Enables the selected entry |
| **Disable** | Disables the selected entry |
| **Delete** | Deletes the selected entry |

Deleting is not the same as disabling. Disabling keeps the entry and its settings; deleting removes the registry value, task, context-menu key, or service.

### Windows tab

Lists startup entries from the Run keys and startup folders.

| Column | Meaning |
| --- | --- |
| **Name** | Display name |
| **Enabled** | Whether the entry is active |
| **Scope** | Current user or all users |
| **Type** | Registry or startup folder |
| **Command** | Command line (hidden by default) |
| **Location** | Registry path or folder (hidden by default) |

Enable/disable moves or restores the entry's registry value or startup-folder shortcut. Deleting removes it permanently.

### Scheduled Tasks tab

| Column | Meaning |
| --- | --- |
| **TaskName** | Task name |
| **Path** | Task folder path |
| **State** | Ready, Running, Disabled, and similar |

Extra actions:

- **Task Scheduler** - opens the Windows Task Scheduler console.

Disabling a task keeps its definition and trigger; enabling restores it. Deleting removes the task. Do not disable tasks that Windows or security software depends on.

### Context Menu tab

Lists shell context-menu handlers.

| Column | Meaning |
| --- | --- |
| **Name** | Handler name |
| **Enabled** | Whether the handler is active |
| **Root** | Registry root, such as HKCR or HKCU |

Extra actions:

- **Details** opens the entry editor; use **Open Registry** there to jump to the handler key.

Disabling typically hides the handler without deleting it. Deleting removes the registration and can break the associated application's context-menu integration.

### Services tab

| Column | Meaning |
| --- | --- |
| **Name** | Service name |
| **DisplayName** | Friendly service name |
| **StartType** | Automatic, Manual, Disabled, and similar |
| **State** | Running or Stopped |

Extra actions:

- **Enable Auto** - sets the service to Automatic
- **Manual** - sets the service to Manual
- **Services** - opens the Services console

Changing a service startup type takes effect at the next start unless the service is restarted. Deleting a service is destructive and can break Windows or installed software. Prefer **Manual** or **Disabled** over **Delete**.

## System Restore Manager

![System Restore Manager with restore point list](images/15-restore-manager.png)

*System Restore Manager. The grid lists available restore points by description, type, and creation time.*

System Restore Manager works on the system drive (`C:\` by default).

| Column | Meaning |
| --- | --- |
| **Description** | Restore point description |
| **Type** | Application install, system restore, manual checkpoint, and similar |
| **Created** | Creation timestamp |

### Actions

| Button | Action |
| --- | --- |
| **Refresh** | Reloads the restore point list |
| **Enable Protection** | Enables System Restore on the system drive |
| **Disable Protection** | Disables System Restore and deletes all existing restore points |
| **Create Point** | Creates a new restore point with a description you enter |
| **Delete Selected** | Deletes the selected restore points |
| **Restore Selected** | Restores the selected point and restarts Windows |
| **Open Restore UI** | Opens the Windows System Restore wizard (`rstrui.exe`) |
| **Close** | Closes the manager |

### Create a restore point

1. Click **Create Point**.
2. Enter a description. The default is **WMT Manual Restore Point**.
3. WMT tries CIM, then WMI, then `Checkpoint-Computer`.
4. A progress window reports the result. The list refreshes automatically.

Restore point creation can take a minute. Windows may limit how often restore points can be created; WMT tries to override the frequency limit, but a recent point can still prevent a new one.

### Restore a point

1. Save all open work. The restore restarts the computer immediately.
2. Select exactly one restore point.
3. Click **Restore Selected** and confirm.

WMT calls `Restore-Computer` with the selected sequence number. The system restarts and performs the restore before Windows starts. Restoring does not affect personal files, but it removes installed programs, drivers, and updates made after the restore point.

### Delete restore points

Select one or more points and click **Delete Selected**. WMT removes each point with `SRRemoveRestorePoint` and reports how many succeeded or failed.

Deleting restore points cannot be undone. Keep at least one recent, known-good point.

### Disable protection

**Disable Protection** asks for confirmation and warns that it deletes all existing restore points. It then runs `Disable-ComputerRestore` on the system drive.

Disabling System Restore removes your ability to roll back driver, update, or application changes until protection is enabled again.

## Practical guidance

- Disable startup entries before deleting them. If nothing breaks, delete later.
- Use **Details** to identify an unfamiliar startup entry before changing it.
- Do not delete services or scheduled tasks unless you know exactly what they do.
- Create a restore point before driver updates, major tweaks, or registry cleaning.
- Keep System Restore enabled on the system drive and reserve enough disk space for points.
- Restore points are not backups. They do not protect personal files from deletion or disk failure.

## Related pages

- [Tweaks](Tweaks)
- [Utilities](Utilities)
- [Registry Cleaner](Registry-Cleaner)
- [Drivers](Drivers)
- [System Health](System-Health)
- [Troubleshooting](Troubleshooting)
