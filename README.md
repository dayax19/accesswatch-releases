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

## Code signing and verification

The 1.5.5 installer is signed by `CN=CV Virtual / Virtualtech.id`
(thumbprint `82F13AED8B4CB379A4F1A4117FB54B6483964EA0`, valid to 2029-12-03)
and timestamped by DigiCert. Verify:

```powershell
Get-AuthenticodeSignature .\AccessWatch-1.5.5-setup.exe |
  Format-List Status, SignerCertificate, TimeStamperCertificate
```

Status must be `Valid`. Then compare the hash with `SHA256SUMS.txt`:

- `AccessWatch-1.5.5-setup.exe`: `80e74dbc692c4e46d7a9c30b9f7f36fd0e10a4fe129f05db10754440a52dacbf`
- `AccessWatch-1.5.5-portable-win-x64.zip`: `b0e16a3315c9157aaaa76acce4066d8557883496a7c2f10c4f8929d96cf14cbb`

The portable ZIP cannot be signed as an archive; verify it with SHA-256.

## Microsoft Store and winget

- Microsoft Store `1.0.0.0` is in certification. The Store link will be added
  here when the listing is live.
- winget package `Virtualtech.AccessWatch` 1.5.5 has been submitted
  ([PR #498021](https://github.com/microsoft/winget-pkgs/pull/498021)).
  Until it is merged, use the GitHub installer.

## Community

- **Discussions:** https://github.com/dayax19/accesswatch-releases/discussions
  - Announcements, Q&A, Ideas, Show and tell
- Guides: https://accesswatch.virtualtech.id/panduan.html
- Support policy: https://accesswatch.virtualtech.id/support-policy.html
- Report a bug: https://accesswatch.virtualtech.id/report-bug
- Email: support.accesswatch@gmail.com

The Community Edition is free. Community support is self-service; professional
services and support contracts are optional.

## Legal

- EULA summary: [EULA.txt](EULA.txt)
- Third-party notices: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- Full legal pack: included in `legal/` inside the installer and portable ZIP.
- Copyright (c) 2024-2026 CV Virtual / Virtualtech.id. All rights reserved.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://accesswatch.virtualtech.id/
- Discussions: https://github.com/dayax19/accesswatch-releases/discussions

## Status and limitations

- This is a public release. The installer is signed; the Store listing and
  final legal review are still pending.
- Windows 11 and Windows Server 2019/2022+ are supported by design but not
  certified on this machine.
- Legacy per-user SQLite data is not migrated automatically to
  `%ProgramData%`.
- HA/failover and long multi-day soak testing are not completed.
- The legal pack is a draft and requires counsel review.
