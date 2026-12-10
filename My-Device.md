# My Device

**My Device** is a hardware and system summary with quick actions. It collects operating-system, network, CPU, battery/power, memory, graphics, motherboard, and storage information, then lets you open the matching Windows tool or run a maintenance action without navigating back to other pages.

![My Device page with hardware cards](images/09-my-device.png)

*My Device after the background inventory completes. Values depend on the hardware, Windows edition, drivers, and whether Background Jobs are enabled.*

## Loading behavior

The page is populated by background jobs. While data is loading, cards show placeholders such as **Gathering OS/security/account stats** or **Loading**. If **Bg Jobs** is disabled in [Support & Credits](Background-Jobs-and-Tray), My Device cannot refresh its statistics and reports that scanning is disabled.

Some values are hardware-dependent. A desktop without a battery, a virtual machine, or a system without a TPM simply shows fewer fields or a not-applicable message.

## Cards and actions

### Operating System

Shows the Windows edition, version, build, architecture, install/uptime information, and related security/account details where available.

| Button | Action |
| --- | --- |
| **Update** | Opens Windows Update settings |
| **Quick Fix** | Runs the guided SFC + DISM + temp-cleanup flow from [System Health](System-Health) |
| **WinRE** | Checks Windows Recovery Environment status with `reagentc /info` |
| **Report** | Generates a system report (systeminfo, ipconfig, driverquery) |
| **Restore** | Opens the System Restore manager |
| **Startup** | Opens the Startup Manager |
| **WU Fix** | Resets Windows Update components |
| **WU Svcs** | Restarts Windows Update-related services |

### Network Info

Shows the active adapters, IP addresses, gateway, DNS servers, link speed, and connection state. Buttons mirror the [Network & DNS](Network-and-DNS) page:

**IP Config**, **Flush DNS**, **Wi-Fi**, **Repair**, **DNS**, **Hosts**, **AdBlock**, and **Routes**.

### Processor (CPU)

Shows the processor model, core/thread count, base or current clock, and related platform details. This is an informational card; CPU power settings live under **Power & Performance** in [Tweaks](Tweaks).

### Battery / Power

Shows battery health, charge level, charging status, the active power plan and power mode, estimated time remaining, and power draw/electrical data where the firmware exposes it. Desktop systems may show only the power-plan fields.

| Button | Action |
| --- | --- |
| **Ultimate** | Enables the Ultimate Performance power plan |
| **Hibernate Toggle** | Turns hibernation on or off; disabling also removes `hiberfil.sys` |
| **Saver Off**, **Saver 20%**, **Saver 50%** | Sets the battery-saver threshold |
| **USB Suspend** | Toggles USB selective suspend for the active power plan |
| **PCIe Power Savings** | Sets PCI Express link-state power management |

### Memory (RAM)

Shows total, used, and available memory, speed, and module/slot details where available.

| Button | Action |
| --- | --- |
| **Clean RAM** | Empties process working sets and collects managed memory. This is a temporary measure, not a repair |
| **MC Toggle** | Toggles Windows memory compression |
| **Pagefile** | Reports or changes pagefile configuration; restart Windows after a change |

### Graphics (GPU)

Lists each graphics adapter. Clicking a GPU card opens that vendor's control panel when the vendor is recognized (NVIDIA, AMD, or Intel).

| Button | Action |
| --- | --- |
| **Drivers** | Opens GPU vendor driver download pages |
| **HAGS Toggle** | Toggles Hardware-Accelerated GPU Scheduling; restart to apply |
| **Reset GPU** | Restarts the display driver (same effect as **Win+Ctrl+Shift+B**). The screen flashes black briefly |

### Motherboard

Shows the motherboard, BIOS/UEFI version, and related platform/TPM/chipset details where available.

| Button | Action |
| --- | --- |
| **Drv Log** | Generates an installed-driver report |
| **Backup** | Exports installed drivers |
| **Ghosts** | Removes disconnected ghost devices |
| **Clean** | Removes old driver versions |
| **Restore** | Restores drivers from a backup |

These are shortcuts to the [Drivers](Drivers) workflows and use the same safeguards.

### Storage Drives

Shows each volume and disk with capacity, free space, file system, media type, and health/status details where available.

| Button | Action |
| --- | --- |
| **Disk Mgmt** | Opens Windows Disk Management |
| **Benchmark** | Opens the [Drive Benchmark](Drive-Benchmark) window for the selected drive |
| **Trim / Defrag** | Optimizes the selected drive |
| **CHKDSK** | Runs the all-drive CHKDSK flow |
| **Disk Cleanup** | Opens Windows Disk Cleanup |
| **Temp Files** | Runs WMT temporary-file cleanup |
| **Disk Usage** | Opens the [Disk Usage Analyzer](Disk-Usage-Analyzer) |

## Export a device summary

The **Export** button at the bottom writes a UTF-8 text file to `data`:

```text
data\MyDevice_YYYY-MM-DD_HHMMSS.txt
```

The export includes the computer name, operating system, network information, CPU, battery/power, RAM, GPU list, motherboard, and storage drives. WMT reports the exact path when the export completes.

Exports can contain the computer name, usernames, IP and MAC addresses, serial numbers, and device IDs. Review and redact them before sharing.

## Notes and limits

- **Clean RAM** and **Reset GPU** are recovery actions, not performance upgrades.
- HAGS, memory compression, hibernation, pagefile, and power-plan changes may require a restart.
- Laptop battery health values are estimates reported by firmware and can vary between boots.
- Driver and disk actions require administrator rights and can be destructive. Use the dedicated pages for confirmation details.
- The page reflects the last background inventory. Reopen the page or wait for the next refresh after changing hardware.

## Related pages

- [Drive Benchmark](Drive-Benchmark)
- [System Health](System-Health)
- [Disk Usage Analyzer](Disk-Usage-Analyzer)
- [Drivers](Drivers)
- [Network and DNS](Network-and-DNS)
- [Utilities](Utilities)
- [Settings and Data](Settings-and-Data)
