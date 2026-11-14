# Game Library

**Your Library** combines games you own or have installed across Steam, Epic Games (through Legendary), and GOG (through GOGDL) in one list. It is a sub-view of the Updates page and uses the same install, launch, repair, and uninstall routing as the rest of WMT.

![Your Library with Steam, Epic, and GOG games](images/13-your-library.png)

*Your Library after a scan. The columns show the provider, title, provider ID, installed version or state, and the latest known version.*

## Open Your Library

1. Go to **Updates**.
2. Click **Software Catalog**.
3. Click **Your Library**.
4. Wait for the library scan to finish, or click **Refresh Library**.

The view is shared with the catalog, so the bottom action bar and the category row change meaning while the library is visible.

## Layout and controls

| Control | Purpose |
| --- | --- |
| **Search library** | Filters by game name or provider ID as you type |
| **Source** | `Steam`, `Epic`, or `GOG` |
| **Name** | Game title |
| **ID** | Steam app ID, Epic catalog/app name, or GOG product ID |
| **Installed** | Installed build/version, or a state such as `Not installed`, `Owned`, `Installing`, or `Downloading` |
| **Latest** | Latest version reported by the provider, or `-` when none is known |
| **Back to Updates** | Returns to the package update list |
| **Refresh Library** | Re-reads Steam manifests and refreshes the Legendary/GOGDL caches |
| **Your Library / Software Catalog** | Switches between the two sub-views |
| **Fab Assets: Hidden** | Shows or hides Unreal Engine/Fab marketplace assets in the library |
| **Install Selected** | Installs the selected owned games |
| **Locate / Import** | Registers an existing game folder |
| **Select All / Clear Selection** | Changes the selection |

The Fab Assets toggle affects display only. Hidden Unreal Engine/Fab assets are still scanned for updates.

## Where the data comes from

| Source | Inventory | Installed state |
| --- | --- | --- |
| **Steam** | Local Steam library folders and `appmanifest_*.acf` files | Manifest build ID, or `Not installed` for owned entries |
| **Epic** | Legendary's owned-library cache and installed-game database | Legendary version data, or `Not installed` |
| **GOG** | GOGDL's owned-library cache plus WMT's tracked install map | `Installed`, `Downloading`, or `Owned` |

The combined list is cached under `data`:

- `steam_library.json` and `steam_applist.json`
- `legendary_library.json`
- `gog_library.json` and `gogdl_installs.json`

A library refresh is not the same as an update scan. Refresh re-reads the local manifests and provider caches; update scanning asks the providers whether newer versions exist.

## Install a game

Select an owned but uninstalled game and choose **Install**, either from the action bar or the right-click menu.

### Steam

**Install** opens `steam://install/<appid>`, which hands the install to the Steam client. Steam chooses the library folder and handles the download. WMT does not bypass Steam or copy game files itself.

If Steam is not installed or the protocol handler is unavailable, the action fails without changing anything.

### Epic Games (Legendary)

WMT first verifies that Legendary is present and that a usable Epic credential exists.

1. If credentials are missing or corrupt, WMT offers to open `legendary auth`.
2. WMT retrieves game metadata from Epic, with a cached-metadata fallback when offline.
3. The install options dialog opens with:
   - **Game library folder**
   - **Game subfolder (optional)** - leave blank to let Legendary choose the normal folder name
   - **Final destination** - read-only preview of the resulting path
   - **Platform** - platforms reported by Legendary, preferring Windows
   - **Version / size**
   - **Download workers** - lower values use less memory
4. Confirm to start the install. Legendary reports progress in its own console; WMT tracks the install and updates the library state.

Only one Legendary install for the same game can run at a time. A game already tracked as installed cannot be installed again from this view.

### GOG (GOGDL)

The GOG install dialog offers:

- **Install folder**
- **Language** - selectable or type a language code
- **Build / version** - the stable/default build or a specific build
- **Download workers** - 1 is lowest-memory; more workers create more GOGDL processes
- **Owned DLCs** - Ctrl/Shift-select specific DLCs; leave empty for the base game only

A low-memory note appears when the current selection is likely to be expensive. GOGDL requires a valid GOG authentication file, which WMT can reuse from Heroic Games Launcher when present.

## Launch, repair, and uninstall

Right-click a row for the full context menu.

| Action | Steam | Epic/Legendary | GOG/GOGDL |
| --- | --- | --- | --- |
| **Launch / Play** | `steam://run/<appid>` | `legendary launch <id>` | Finds a likely game executable in the install folder and runs it; otherwise opens the folder |
| **Repair** | `steam://validate/<appid>` | `legendary verify <id>` | `gogdl repair <id> --path <install dir>` |
| **Uninstall / Delete** | Steam uninstall flow | Legendary uninstall | GOGDL uninstall or tracked-folder removal |
| **Go to install directory** | Opens the manifest install path | Opens the Legendary install path | Opens the tracked install path |
| **Open store page** | Steam store page | Epic store page | GOG store page |

Repair is available only for installed items. The same context menu also provides **Copy ID** and **Copy Row Data**, which copies tab-separated rows including the Unreal Engine/Fab tag.

For non-game rows in the shared list, **Repair** routes to the matching package manager: `winget repair`, pip force-reinstall, npm install, pnpm rebuild, choco install, scoop reset, gem pristine, cargo install, dotnet tool install, PowerShell module install, or Composer reinstall.

## Locate or import an existing game

Use **Locate / Import** when the game files already exist but the provider does not know about them.

- **Steam:** WMT looks for a matching `appmanifest_<id>.acf`. If the manifest is in a registered Steam library, WMT refreshes the cache. If the folder is outside the normal `steamapps\common` layout or the manifest is missing, WMT explains the problem and offers to open Steam's install flow. It does not invent a manifest or mark the game installed.
- **Epic/Legendary:** WMT runs Legendary's import command against the selected folder and verifies the resulting installed-game database.
- **GOG/GOGDL:** WMT requires a matching `goggame-*.info` file in the selected game root, checks the detected product ID, and then records the install in `gogdl_installs.json`.

Import is intentionally strict. Selecting the wrong folder, an empty folder, or a folder belonging to a different product produces a warning instead of a broken library entry.

## Uninstall behavior

Uninstalling a game can delete local saves, configuration, and downloaded content. Read the confirmation text and choose the provider's own uninstall path when you want to keep the game owned but remove its files.

Steam and Epic uninstalls are handed to their clients/tools. GOG uninstalls use GOGDL or remove WMT's tracked install path. Removing a row from the library is not the same as uninstalling the game.

## Provider requirements

- **Steam:** Steam client installed and at least one library folder registered.
- **Epic:** Legendary available, either as WMT's managed copy or on `PATH`, plus a valid Epic login.
- **GOG:** GOGDL available and GOG authentication present.

If a provider tool is missing, enable or install it from **Updates > Providers**. Library caches are built at startup when Background Jobs are enabled, so the first visit may show cached data before a fresh scan completes.

## Related pages

- [Updates and Software](Updates-and-Software.md)
- [Software Catalog](Software-Catalog.md)
- [Background Jobs and Tray](Background-Jobs-and-Tray.md)
- [Settings and Data](Settings-and-Data.md)
- [Troubleshooting](Troubleshooting.md)
