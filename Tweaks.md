# Tweaks

**Tweaks** is WMT's collection of Windows behavior, privacy, appearance, and performance settings. It is organized into 26 setting cards, followed by a **Tweaks Configuration** card for export and import. Most buttons are state-aware toggles: the label and color show the current state, and clicking applies the opposite state immediately.

![Tweaks page with grouped setting cards](images/02-tweaks.png)

*Tweaks. Each card groups related settings; blue/accent buttons indicate a non-default state, while gray buttons indicate the default state.*

## How tweaks behave

- Most buttons apply immediately. There is no global **Apply** button.
- The button label describes the action or the current state. For example, **Copilot Off** means Copilot is currently disabled; clicking it turns Copilot back on.
- Blue/accent means the tweak is applied. Gray means the Windows default.
- Some changes need **Explorer** to restart, a sign-out, or a reboot. WMT logs the requirement after applying the change.
- A few buttons are actions rather than toggles, such as **Load Apps**, **View Services**, **Rebuild Index**, or **Restart Explorer**.
- Tweaks read and write registry values, services, scheduled tasks, optional features, and AppX packages. They are not cosmetic previews.

> **Tweaks can reduce security or break features.** Disabling UAC, SmartScreen, Windows Update, Windows Script Host, or security services lowers protection. Removing AppX packages or disabling services can break applications. Apply one change at a time and note what you changed.

## Loading states

The page loads tweak states in the background. While loading, a dark overlay covers the page with **Loading tweak states...**. If loading fails, the overlay shows the error and a **Retry** button. Do not click tweak buttons until the states have loaded; otherwise the button labels may not reflect the real state.

## Tweak groups

### AI & Copilot

Controls Windows AI features:

- **Copilot Off** - toggles the Copilot button and service
- **Recall Off** - toggles Recall snapshot saving
- **Click To Do Off** - toggles the 25H2 Click To Do feature
- **AI Analysis Policy** - controls the `DisableAIDataAnalysis` policy; disabling analysis can stop Recall snapshots and delete saved snapshots
- **Edge Sidebar** - toggles the Edge AI sidebar
- **Paint AI Off**, **Notepad AI Off** - toggles AI features in Paint and Notepad

Disabling Recall or AI analysis can delete existing snapshots. The user may still need to enable or disable Recall in Windows Settings.

### Power & Performance

- **Disable Hibernation** - turns hibernation off and removes `hiberfil.sys`
- **Disable Superfetch** - toggles SysMain/Superfetch
- **Disable Mem Compression** - toggles Windows memory compression
- **Pagefile status unknown** - reports or changes pagefile configuration
- **Ultimate Performance** - enables the Ultimate Performance power plan
- **Enable HAGS** - toggles Hardware-Accelerated GPU Scheduling
- **Saver Off / Saver 20% / Saver 50%** - sets the battery-saver threshold
- **USB Suspend On** - toggles USB selective suspend
- **PCIe Savings** - sets PCI Express link-state power management

Hibernation, pagefile, HAGS, and power-plan changes can require a restart. Disabling the pagefile can cause applications to fail when memory is exhausted.

### Appx Bloatware

- **Load Apps** - scans for removable UWP/Modern apps
- **Remove Selected** - removes the selected apps
- **Remove All** - removes every listed app

Removed Store apps can usually be reinstalled from the Microsoft Store, but removing system components can break Start, Search, or Settings. Review the list before removing anything.

### Optional Features

Toggles Windows optional features:

**Hyper-V**, **WSL**, **Sandbox**, **.NET 3.5**, **NFS Client**, **Telnet**, **IIS**, **Legacy Media**, **VM Platform**, **Hypervisor Platform**, **SSH Client**, **SSH Server**, **App Guard**, **Wireless Display**, **Quick Assist**, **XPS Viewer**, and **TIFF IFilter**.

Enabling some features requires a reboot. Disabling a feature that other software depends on can break that software.

### Services Management

- **Services to Manual** - sets a curated list of services to Manual startup
- **Revert Services** - restores the previous startup configuration
- **View Services** - opens the Services console

Changing service startup types can break printing, networking, audio, or security software. Revert if a device or application stops working.

### Scheduled Tasks

- **Disable Telemetry Tasks** - disables selected telemetry-related scheduled tasks
- **Restore Tasks** - restores the previous task states
- **View Tasks** - opens Task Scheduler

### Windows Update

- **Default** - restores normal Windows Update behavior
- **Security Only** - limits updates to security-related categories
- **Disable All** - disables Windows Update

**Disable All** leaves the system without security updates. Re-enable updates before connecting to untrusted networks or installing new software.

### Network Tweaks

- **Delivery Opt Off** - toggles Delivery Optimization
- **Update ASAP Off** - toggles "Get the latest updates as soon as they're available"
- **Disable IPv6** - disables IPv6 on adapters
- **Disable Net Throttling** - toggles network throttling
- **Net Location Wizard Off** - disables the network location wizard
- **Wi-Fi Sense Off** - disables Wi-Fi Sense
- **Suggested WiFi Off** - disables auto-connecting to suggested open hotspots

Disabling IPv6 can break some VPNs, Xbox networking, and IPv6-only services.

### Taskbar & Clock

- **Align Taskbar Left**, **24-Hour Clock**, **Show Clock Seconds**
- **Hide Search**, **Hide Widgets**, **Hide Task View**, **Hide Chat**
- **Never Combine** - taskbar button combining
- **End Task on Taskbar** - enables the taskbar End Task command
- **Last Active Click** - taskbar click behavior

### Start Menu

- **Hide Recommended**, **Hide All Apps**, **Hide Phone Link**

### Explorer & Files

- **Show Extensions**, **Show Hidden Files**, **Full Path On**
- **Open to This PC**, **Hide Recents**, **Hide Gallery**, **Hide Home**
- **Hide OneDrive**, **Hide 3D Objects**, **Hide Dup Drive**
- **Disable NTFS Last Access**, **Disable NTFS 8.3**, **Disable Thumbnail Cache**
- **Drive Letters First**

### Mouse & Clicking

- **Cursor Slow / Default / Fast**
- **Acceleration On** - mouse acceleration
- **Single-Click Folders**
- **Mouse Settings** - opens Windows mouse settings

### Keyboard

- **Sticky Keys Off**, **Filter Keys On**, **Toggle Keys On**
- **NumLock at Startup**, **CapsLock at Startup**
- **Keyboard Settings**

### Accessibility

- **High Contrast On**, **Color Filter On**
- **Narrator**, **Magnifier**
- **A11y Settings**

### Context Menu

- **Classic Right-Click** - restores the classic context menu
- **Add Take Ownership**, **Add PowerShell Here**, **Add CMD Here**, **Add Notepad**
- **Remove Print**, **Remove Cast to Device**

### Privacy

- **Ad ID Off**, **Suggestions Off**, **Tailored Off**
- **Activity History Off**, **Launch Tracking Off**, **Find My Device Off**
- **Location Off**, **Modern Standby Net Off**, **Device Auto-Apps Off**
- **Diag Data Required** - toggles required diagnostic data
- **Inking Personal Off**, **Speech Online Off**, **App Diagnostics Off**
- **Background Apps Off**, **Feedback Notify Off**, **Compat Telemetry Off**, **CEIP Off**

Some privacy settings are policy-backed and may be overridden by an organization's management.

### Search & Indexing

- **Web Search Off**, **Search History Off**
- **Reduce Indexing** - limits indexing scope
- **Rebuild Index**, **Index Options**

### Gaming

- **Game Mode On**, **Game Bar On**, **Capture Off**
- **Disable FS Optimizations** - disables fullscreen optimizations
- **Game Bar Int. Off**, **DVR Off**

### Multi-tasking

- **Snap Assist Off**, **Snap Layouts Off**, **Window Snapping Off**

### Sound

- **Startup Sound Off**, **Notification Sound Off**, **Device Connect Sound Off**
- **Spatial Audio On**
- **Sound Settings**

### Visual Effects

- **Best Appearance**, **Best Performance**, **Snappy Desktop** - preset visual-effect configurations
- **Dark Mode**, **Transparency Off**, **Animations Off**
- **Night Light On**, **HDR Toggle**

### Display

- **Scale 100% / 125% / 150%**
- **Calibrate Color**, **Display Settings**

### Notifications & Lock

- **Focus Settings**
- **Tips Off**, **Setup Prompts Off**
- **Lock Facts Off**, **Spotlight Off**, **Plain Lock Screen**, **Lockscreen Tips Off**
- **Search Highlights Off**

### Startup Behavior

- **Fast Startup Off**
- **Restore Folders On** - restores open folders after sign-in

### Security Shortcuts

- **UAC Settings**, **UAC Status**
- **SmartScreen Settings**, **SmartScreen Status**
- **Bitlocker Auto Off** - disables automatic BitLocker device encryption
- **Controlled Folders** - opens Controlled Folder Access settings

These are shortcuts to security settings. Lowering UAC or SmartScreen protection makes the system more vulnerable. Disabling automatic BitLocker can leave a drive unencrypted.

### Developer

The Developer card covers development mode, script-host settings, God Mode, hidden devices, Explorer/UEFI restart actions, and driver test mode.

- **Long Paths On**, **Developer Mode On**, **Developer Settings**
- **Enable PS Execution** - toggles the PowerShell execution policy between Restricted and RemoteSigned
- **Enable Sudo** - enables Windows sudo
- **Disable WSH** - disables Windows Script Host
- **God Mode Folder** - creates a God Mode shortcut
- **Show Hidden Devices** - opens Device Manager with hidden devices
- **Restart Explorer**
- **Restart to UEFI**
- **Test Mode On** - enables test signing for drivers

Disabling Windows Script Host can break login scripts and installers. Setting the execution policy to RemoteSigned allows local scripts while requiring signatures for downloaded scripts, but it still lowers a safeguard compared with Restricted. Test Mode lowers driver-signing enforcement and displays a desktop watermark; turn it off when you are done testing.

## Export and import tweak states

The **Tweaks Configuration** card can save and restore the on/off state of every tweak.

### Export JSON

1. Wait for the tweak states to finish loading.
2. Click **Export JSON**.
3. Choose a location. The default name is `WMT-Tweaks-YYYY-MM-DD.json`.

The export contains a `type: "wmt-tweaks-2"` marker, a version number, and a `tweaks` object with each tweak's state. Import also accepts older `wmt-tweaks` exports. It does not contain passwords or personal files.

### Import JSON

1. Click **Import JSON** and choose a WMT tweaks export.
2. WMT validates the file type and compares it with the current state.
3. Review the confirmation. It lists how many changes will be applied and notes that Explorer will restart afterward.
4. Confirm to apply only the tweaks that differ.

Import does not blindly reapply everything. Tweaks already in the desired state are left untouched. Some tweaks still require a sign-out or reboot after import.

Importing a file from an untrusted source can disable security features or change system behavior. Review the JSON before applying it.

## Recovery

- Use **Revert Services** and **Restore Tasks** to undo the bulk service/task changes.
- Re-enable security features through the same buttons or Windows Settings.
- If Explorer behaves strangely after a shell tweak, use **Restart Explorer**.
- If a tweak breaks boot or sign-in, use a restore point or Windows Recovery Environment.
- Keep a tweaks export before making many changes so you can compare states later.

## Related pages

- [Startup and Restore](Startup-and-Restore)
- [Security](Security)
- [Privacy](Privacy)
- [Network and DNS](Network-and-DNS)
- [System Health](System-Health)
- [Settings and Data](Settings-and-Data)
