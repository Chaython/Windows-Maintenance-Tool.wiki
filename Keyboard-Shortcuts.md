# Keyboard shortcuts

WMT uses a small set of context-sensitive shortcuts. They reuse the visible page's normal buttons and respect disabled controls, so a shortcut never bypasses a scan guard or confirmation prompt.

## Main window

| Shortcut | Behavior |
| --- | --- |
| **F5** | Refreshes the visible Updates, Drivers, Firewall, or Your Library view when its refresh action is enabled |
| **Ctrl+F** | Focuses the active page's search field; when the activity log or its search box has focus, focuses the log search; otherwise focuses Quick Find |
| **Ctrl+Shift+F** | Focuses global Quick Find |

### F5 details

| Visible view | F5 action |
| --- | --- |
| Updates | Starts an explicit package scan (unless update scans are disabled) |
| Software Catalog > Your Library | Refreshes the library |
| Firewall | Reloads firewall rules |
| Drivers | Reloads the driver inventory |
| Other pages | No action |

Opening the Updates page does not scan by itself. F5 is an explicit user scan and can take as long as the on-screen **Refresh All** button.

### Ctrl+F details

- On Updates, focuses the package search box.
- On Your Library, focuses the library search box.
- On Firewall, focuses the rule search box.
- On Drivers, focuses the driver search box.
- When the activity log or its search box has focus, focuses the log search.
- On other pages, focuses Quick Find.

## Quick Find

| Key | Behavior |
| --- | --- |
| Type | Searches tools by name, description, and aliases |
| **Ctrl+Shift+F** | Focuses Quick Find from anywhere in the main window |
| **Esc** | Clears focus or closes the active dialog; it does not automatically clear a Quick Find query in every context |
| **Enter** | Activates the focused result card or button |

Quick Find results are capped at 16 cards for broad queries. Refine the search if the tool you want is not shown.

## List and grid keys

| Context | Key | Behavior |
| --- | --- | --- |
| Drivers list | **Ctrl+A** | Selects all visible rows |
| Drivers list | **Ctrl+C** | Copies selected rows as tab-separated text |
| Your Library | **Ctrl+A** | Selects all visible rows |
| Your Library | **Ctrl+C** | Copies selected rows, including the Unreal/Fab tag |
| Registry results | **Enter** | Checks or unchecks highlighted rows |
| Updates list | **Space** | Toggles the selected row's checkbox where the list supports it |
| Most lists | **Arrow keys** | Moves the selection |
| Most lists | **Shift+Click** or **Ctrl+Click** | Extends or toggles selection where multi-select is enabled |

Copying rows is useful for support requests, but review the text for usernames, paths, IDs, or other personal data before sharing.

## Dialog keys

| Key | Behavior |
| --- | --- |
| **Esc** | Cancels or closes most dialogs without applying changes |
| **Enter** | Accepts the default button where one is defined |
| **Ctrl+C** | Copies the full text of message dialogs that support copy |
| **Ctrl+S** | Saves the hosts file editor |
| **Tab** / **Shift+Tab** | Moves between fields and buttons |

## Mouse conventions

- **Double-click** a firewall rule to edit it.
- **Double-click** a Startup Manager row to open details.
- **Double-click** a Details tree folder in Disk Usage Analyzer to open it.
- **Right-click** rows for context menus where available.
- **Click** a status chip in Drivers to filter by that status.
- **Ctrl+Click** multiple applications in the Appx Bloatware list.

## Shortcuts WMT does not provide

- There is no user-configurable hotkey editor.
- There is no global system-wide hotkey outside the WMT window.
- Function keys other than F5 are not assigned by WMT.
- Shortcuts do not run background operations while WMT is closed.

## Related pages

- [Interface and Navigation](Interface-and-Navigation)
- [Using WMT](Using-WMT)
- [Updates and Software](Updates-and-Software)
- [Drivers](Drivers)
- [Game Library](Game-Library)
