# Privacy and local data

WMT is designed to keep application state on your Windows device. The project's [published privacy policy](https://github.com/Chaython/Windows-Maintenance-Tool/blob/Main/PRIVACY.md) is the authoritative source for current data-handling details; this page summarizes the main points for WMT users.

## Telemetry and project services

The published policy states that WMT maintainers do not operate telemetry servers, collect usage analytics, or automatically transmit personal data to maintainer-controlled servers. Visiting GitHub, downloading releases, and checking for updates can still generate standard traffic metrics for GitHub under GitHub's privacy policy.

WMT can contact external services when you use features that need them, such as software or game providers, Windows Update, package managers, metadata sources, or community cleaner definitions. Those services process requests under their own privacy policies and terms. Internet communication is feature-dependent; offline or locally available features may continue to work without it.

## Information stored on the device

Depending on the features you use, WMT may create or use:

- Settings and saved feature preferences.
- Reports, driver exports, registry or hosts-file backups, and other generated files.
- Provider and game-library metadata caches.
- Optional authentication state for third-party tools, such as Legendary or GOGDL, if you choose to use them.
- Cleaner definitions and parsed caches, update results, diagnostic files, and scheduled-task state.

The project README describes generated output in a `data` folder next to the script/application. The published policy also describes provider caches and optional authentication data in Windows user-profile locations such as `%APPDATA%` and `%LOCALAPPDATA%`. The exact files and paths depend on the app version, launch method, and providers in use.

WMT's policy states that locally stored tokens are not uploaded to developer-controlled servers. When you use an authenticated third-party provider, that provider may receive account or service requests directly under its own terms. Protect your Windows account and do not share authentication files, tokens, or unredacted diagnostic logs.

## Review or remove local data

Before removing WMT data:

1. Close WMT and any WMT-related background process or scheduled job.
2. Export or back up settings, reports, and backups you want to keep.
3. Identify the WMT-specific `data` folder and any WMT-specific provider/cache folders in the Windows profile.
4. Remove only folders you have positively identified as belonging to WMT or its optional provider. Do not delete the whole `%APPDATA%` or `%LOCALAPPDATA%` directory.
5. Remember that removing provider data can sign you out, clear caches, or remove settings; it does not uninstall the provider itself.

WinGet's package uninstall and removal of WMT's local data are separate tasks. Uninstalling WMT should not be assumed to delete every generated file or provider credential. Review the installed version's policy and data paths before cleanup.

## Third-party privacy policies

Examples of optional services and clients include Windows Update, WinGet/Microsoft Store, Chocolatey, Steam, Legendary, GOGDL, Scoop, language package registries, and GitHub-hosted rule or metadata sources. Only use integrations you need, and review each provider's current privacy policy before authenticating or installing through it. The upstream [privacy policy](https://github.com/Chaython/Windows-Maintenance-Tool/blob/Main/PRIVACY.md) lists additional providers and policy links.

## Questions or reports

For questions about WMT's privacy practices, use the official [project repository](https://github.com/Chaython/Windows-Maintenance-Tool) or [issue tracker](https://github.com/Chaython/Windows-Maintenance-Tool/issues). Never include passwords, API keys, session tokens, or credential files in an issue.
