# AccessWatch 1.4.0 - Release Notes

**Status:** Public release (unsigned). Code signing and legal review are still
pending; treat this as an evaluation build until they are finalized.

## What is included

- `AccessWatch-1.4.0-setup.exe` - branded Windows installer with EULA first.
- `AccessWatch-1.4.0-portable-win-x64.zip` - portable build with `legal/` and
  `README-FIRST.txt`.
- `EULA.txt` - concise EULA shown by the installer.
- `THIRD-PARTY-NOTICES.md` - runtime license inventory and obligations.
- `SHA256SUMS.txt` - SHA-256 checksums for release assets.

## Manuals

- [Installer Manual](manual/INSTALLER.md)
- [Settings and Operations Manual](manual/SETTINGS.md)

## Highlights

- Access control, door control, panels/readers, cardholders, access levels,
  schedules, visitors, mustering, guard tour.
- CCTV camera management and live view (VLC required).
- Environment monitoring (NTI, SNMP, CITEC).
- Alarms, events, notifications, reports, audit, badges.
- SQLite and SQL Server support, schema migrations, SQLite-to-SQL Server data
  migration, Pro-Watch import.
- Help Center with offline manual, screenshots, and support bundle.
- Error dialog with Error ID and redacted support bundle.

## Unsigned release (important)

These binaries are not code-signed yet. Windows SmartScreen may show
"Unknown publisher" or "Windows protected your PC".

Verify the SHA-256 before running:

```powershell
Get-FileHash .\AccessWatch-1.4.0-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected hashes for this release:

- `AccessWatch-1.4.0-setup.exe`: `4098743e2e5dcc1089ebfc344bf07a2ad97f4afeca12bdb92673ad9ef0cb7a3d`
- `AccessWatch-1.4.0-portable-win-x64.zip`: `6640c35f52cd2b995c6173dd601a9300cdf50ef4cb9e416ed5129255673e8db4`

If the hash matches and you downloaded from this official release page, you may
choose "More info" > "Run anyway". Do not disable SmartScreen globally.
A matching hash proves file integrity, not that the app is risk-free.

Code signing is optional for this free release. It will be added when a
certificate is available; it is not a license fee.

## Known limitations

- Binaries are **unsigned**; SmartScreen may warn.
- Windows 11 and Windows Server 2019/2022+ supported by design, not certified on
  this machine.
- Installer installation modes and database/sample-data selection are not yet
  implemented; database choice happens on first launch.
- Service installation is separate from this installer.
- Legal pack is a draft and requires counsel review.
- Full multi-hour soak/HA failover testing is not completed.

## Install

1. Run `AccessWatch-1.4.0-setup.exe`.
2. Accept the EULA.
3. Launch AccessWatch and choose SQLite or SQL Server.
4. Sign in.

Portable: extract the ZIP and read `README-FIRST.txt`.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/

Copyright (c) 2024-2026 CV Virtual / Virtualtech.id. All rights reserved.
AccessWatch is proprietary freeware, closed source.


