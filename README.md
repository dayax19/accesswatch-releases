# AccessWatch Releases

**AccessWatch 1.5.0** - access control, CCTV, environment, alarm, mustering, and reporting console.

AccessWatch is **proprietary freeware, closed source**. It is free to use for
internal purposes under the EULA. It is **not open source**; source code is not
distributed in this repository.

## Downloads

See the **Releases** page:

- `AccessWatch-1.5.0-setup.exe` - Windows installer (recommended).
- `AccessWatch-1.5.0-portable-win-x64.zip` - portable build with legal folder.

## Manuals

- [Installer Manual](manual/INSTALLER.md) - download, install, portable, silent install, uninstall, SmartScreen.
- [Settings and Operations Manual](manual/SETTINGS.md) - database, SQL Server, backup, CCTV, environment, access control, integrations, troubleshooting.
- [Manual index](manual/README.md)

## Requirements

- 64-bit Windows 10 or newer (Windows 10 build 19045 tested).
- SQLite (local) or SQL Server 2019+ (server deployment).
- The installer bundles libVLC 3.0.24; an external VLC installation is optional.
- Administrator rights for the installer.

## Install

1. Download `AccessWatch-1.5.0-setup.exe`.
2. Run it and accept the EULA.
3. Choose the installation type, database and sample-data option in the installer.
4. Sign in with the operator account.

Portable: extract the ZIP, read `README-FIRST.txt`, and run
`AccessWatch.App.exe`.

## Unsigned release (important)

These binaries are not code-signed yet. Windows SmartScreen may show
"Unknown publisher" or "Windows protected your PC".

Verify the SHA-256 before running:

```powershell
Get-FileHash .\AccessWatch-1.5.0-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected hashes for this release:

- `AccessWatch-1.5.0-setup.exe`: `7aa81632c212605f61bcbcc63aae7a22e15d01089abc41d9fd4fed5d823a89d2`
- `AccessWatch-1.5.0-portable-win-x64.zip`: `983858e01e4b40d30bd889013527feda346f7d5e18cb55b110213129fcacddc6`

If the hash matches and you downloaded from this official release page, you may
choose "More info" > "Run anyway". Do not disable SmartScreen globally.
A matching hash proves file integrity, not that the app is risk-free.

Code signing is optional for this free release. It will be added when a
certificate is available; it is not a license fee.

## Legal

- EULA summary: [EULA.txt](EULA.txt)
- Third-party notices: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- Full legal pack: included in `legal/` inside the installer and portable ZIP.
- Copyright (c) 2024-2026 CV Virtual / Virtualtech.id. All rights reserved.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/

## Status and limitations

- This is a **public release** (unsigned). Code signing and legal review are still pending; treat it as an evaluation build until they are finalized.
- Binaries are currently **unsigned**; Windows SmartScreen may warn.
- Windows 11 and Windows Server 2019/2022+ are supported by design but not
  certified on this machine.
- Full installation modes (Full/Client/Database Only/Custom/Upgrade), installer
  database selection, sample-data selection, and service installation are not
  yet implemented.
- Legal documents require counsel review and completion of entity details before
  public publication.


