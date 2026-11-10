# Updates and release channels

WMT publishes a versioned **stable** release and a moving **rolling preview**. Choose a channel based on whether you value predictable versions or want to test the newest successful build.

| Channel | How it changes | Intended use | Package-manager distribution |
| --- | --- | --- | --- |
| Stable | Versioned GitHub release, published separately | Regular use | Eligible for optional WinGet and Chocolatey submission |
| Rolling preview | Replaced after successful builds from `Main` | Testing current development | Not submitted to WinGet or Chocolatey |

## Stable releases

Download from [GitHub Releases - latest stable](https://github.com/Chaython/Windows-Maintenance-Tool/releases/latest). Stable releases use versioned tags and are the channel intended for everyday use.

The project can optionally submit stable releases to WinGet and Chocolatey. Availability and timing depend on the publication workflow and package repositories; a GitHub release does not guarantee that a package-manager update is immediately available.

If installed through WinGet, use WinGet to upgrade or uninstall:

```powershell
winget upgrade --id Chaython.WindowsMaintenanceTool --exact
winget uninstall --id Chaython.WindowsMaintenanceTool --exact
```

For a manually downloaded EXE, download the new version from the official release page and replace your old copy only after closing WMT and any related background process. Preserve the old copy or a backup until the new version launches successfully.

## Rolling preview

The [rolling prerelease](https://github.com/Chaython/Windows-Maintenance-Tool/releases/tag/rolling) is built automatically from the `Main` branch after a successful workflow run. The release tag and URL stay the same while its contents are replaced by the newest successful build. Therefore, the contents at that URL are not a fixed version; record the source commit and checksum if you need to identify an exact build.

Use the rolling preview to test current changes, not when you need the stability of a versioned release. It is not submitted to WinGet or Chocolatey. Download it only from the official rolling release page and verify its assets.

## Release assets and verification

Newer releases produced by the current build workflow include:

- `WindowsMaintenanceTool.exe` - the portable application.
- `WindowsMaintenanceTool.exe.sha256` - the SHA-256 checksum.
- `WindowsMaintenanceTool.exe.sigstore.json` - the GitHub/Sigstore attestation bundle.

Download the EXE and its verification files from the **same release**. Older releases created before attestations were introduced may not have a bundle. Verification steps and the limitations of attestations are documented in [Security](Security.md).

## Check the installed version

WMT's version is shown in the application and is defined by the project release. When asking for help, include that version and state whether you installed from WinGet, downloaded a stable/rolling EXE, or ran from source. For the latest feature list and source changes, see the official [project repository](https://github.com/Chaython/Windows-Maintenance-Tool).
