# Security and release verification

WMT can make changes to Windows and can invoke optional package managers, provider tools, and system utilities. Use a release from the official project, verify the artifact when verification files are available, and review each operation before approving it.

## Download safely

- Download releases only from the official [GitHub Releases page](https://github.com/Chaython/Windows-Maintenance-Tool/releases).
- Do not use unofficial mirrors or replacement executables supplied in issue comments or third-party downloads.
- Verify the EXE against the checksum and attestation from the **same release**.
- Treat a rolling release as mutable: its URL can point to different bytes after a later build.
- Do not disable antivirus or bypass a Windows security warning solely because WMT is open source.

## Verify the SHA-256 checksum

Download `WindowsMaintenanceTool.exe` and `WindowsMaintenanceTool.exe.sha256` from one release into the same folder. In PowerShell, compare the local hash with the published one:

```powershell
$actual = (Get-FileHash .\WindowsMaintenanceTool.exe -Algorithm SHA256).Hash.ToLowerInvariant()
$expected = ((Get-Content .\WindowsMaintenanceTool.exe.sha256 -Raw).Trim() -split '\s+')[0].ToLowerInvariant()

if ($actual -ne $expected) {
    throw "SHA-256 mismatch. Do not run this file."
}

"SHA-256 matches."
```

A matching checksum shows that the file matches the checksum text you downloaded. It does not by itself prove who published either file; use the attestation check below for build provenance.

## Verify GitHub/Sigstore provenance

Newer releases built by the project's release workflow include a `.sigstore.json` bundle. Older releases may not. Install the [GitHub CLI](https://cli.github.com/) and download the EXE and bundle from the same release. From that download directory, run:

```powershell
gh attestation verify .\WindowsMaintenanceTool.exe `
  --repo Chaython/Windows-Maintenance-Tool `
  --bundle .\WindowsMaintenanceTool.exe.sigstore.json `
  --signer-workflow Chaython/Windows-Maintenance-Tool/.github/workflows/release-ps2exe.yml
```

The command should complete successfully and report a verified attestation. If it reports a mismatch, cannot verify the signer workflow, or the bundle is missing, do not treat the file as verified. Confirm that you used the correct files and consult the release page before proceeding.

The workflow also verifies provenance before publication. For a rolling release, release notes include the source commit and checksum; use the source-digest option when you need to verify against a specific expected commit.

## What an attestation does and does not mean

An attestation provides provenance and integrity evidence for the artifact produced by a particular workflow. It is **not** an Authenticode signature and does not identify a Windows publisher certificate. It will not make SmartScreen treat the executable as signed by a trusted publisher, and it cannot guarantee that an antivirus product will not flag the file.

If a security product reports WMT, verify the release and checksum/attestation first. If you still believe the detection is incorrect, submit the file to that vendor for review. Do not restore or allow a quarantined file until you have verified its origin and considered the vendor's guidance.

## Permissions and third-party tools

Many WMT operations require administrator access because they modify protected Windows resources. Read prompts carefully and approve elevation only for an action you intended to run. Custom PowerShell update commands and optional provider tools operate with the permissions available to them; use only commands and providers you trust.

WMT's privacy behavior and the external services it may contact are described in [Privacy and local data](Privacy.md).
