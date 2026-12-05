# AccessWatch Releases

**AccessWatch 1.5.5** - access control, CCTV, environment, alarm, mustering, and reporting console.

AccessWatch is **proprietary freeware, closed source**. It is free to use for
internal purposes under the EULA. It is **not open source**; source code is not
distributed in this repository.

## Downloads

See the **Releases** page:

- `AccessWatch-1.5.5-setup.exe` - Windows installer (recommended).
- `AccessWatch-1.5.5-portable-win-x64.zip` - portable build with legal folder.

## Manuals

- [Installer Manual](manual/INSTALLER.md) - download, install, portable, silent install, uninstall, SmartScreen.
- [Settings and Operations Manual](manual/SETTINGS.md) - database, SQL Server, backup, CCTV, environment, access control, integrations, troubleshooting.
- [Manual index](manual/README.md)

## Requirements

- 64-bit Windows 10 or newer (Windows 10 build 19045 tested).
- SQLite (local) or SQL Server 2019+ (server deployment).
- The installer bundles libVLC 3.0.24; an external VLC installation is optional.
- Administrator rights for the installer.

## What's new in 1.5.5

- **Environment polling host selector.** Administrators can poll from the
  console or hand polling to the AccessWatch poll service so it continues after
  the console closes.
- **Camera wall remembers its layout** (1x1, 2x2, 3x3 or 4x4) across sessions.
- **CCTV snapshot retention.** Manual snapshots older than 30 days are pruned
  automatically; the window is configurable with
  `cctv.snapshotRetentionDays`.
- **CCTV credential redaction.** The live-view header and camera list no longer
  display `user:password@`, even when credentials were pasted into the URL.
- **Environment alarm recovery.** Sensor alarms now clear when a sensor returns
  to normal after a device-offline period.
- **Zero-warning build** and 208 passing automated tests (131 core, 77 Windows).

## Install

1. Download `AccessWatch-1.5.5-setup.exe`.
2. Run it and accept the EULA.
3. Choose the installation type first, then the folder, database and sample-data options. Full/Client/Database show the SQLite/SQL Server and sample-data pages; Upgrade reuses the detected folder and existing settings.
4. Sign in with the operator account.

Upgrade and Repair create a pre-install backup of the SQLite database, WAL/SHM
files and `database.json` under the data folder's `backups\pre-install-*`
directory. The database itself is kept.

Portable: extract the ZIP, read `README-FIRST.txt`, and run
`AccessWatch.App.exe`.

## Unsigned release (important)

These binaries are not code-signed yet. Windows SmartScreen may show
"Unknown publisher" or "Windows protected your PC".

Verify the SHA-256 before running:

```powershell
Get-FileHash .\AccessWatch-1.5.5-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected hashes for this release:

- `AccessWatch-1.5.5-setup.exe`: `fb0a6e2354453e28557e21b87f6366a10ca8dd8971a125c43158b170451ac0de`
- `AccessWatch-1.5.5-portable-win-x64.zip`: `b0e16a3315c9157aaaa76acce4066d8557883496a7c2f10c4f8929d96cf14cbb`

If the hash matches and you downloaded from this official release page, you may
choose "More info" > "Run anyway". Do not disable SmartScreen globally.
A matching hash proves file integrity, not that the app is risk-free.

Code signing will be added when a Public Trust OV certificate is available; it
is not a license fee.

## Legal

- EULA summary: [EULA.txt](EULA.txt)
- Third-party notices: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- Full legal pack: included in `legal/` inside the installer and portable ZIP.
- Copyright (c) 2024-2026 CV Virtual / Virtualtech.id. All rights reserved.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/

## Status and limitations

- This is a **public release** (unsigned). Code signing and legal review are
  still pending; treat it as an evaluation build until they are finalized.
- Windows 11 and Windows Server 2019/2022+ are supported by design but not
  certified on this machine.
- Legacy per-user SQLite data is not migrated automatically to
  `%ProgramData%`.
- HA/failover and long multi-day soak testing are not completed.
- The legal pack is a draft and requires counsel review.
