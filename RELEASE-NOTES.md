# AccessWatch 1.4.0 â€” Release Notes

**Status:** Public pre-release for evaluation. The legal pack and code signing
are still being finalized. Do not treat this as a final production certification.

## What is included

- `AccessWatch-1.4.0-setup.exe` â€” branded Windows installer with EULA first.
- `AccessWatch-1.4.0-portable-win-x64.zip` â€” portable build with `legal/` and
  `README-FIRST.txt`.
- `EULA.txt` â€” concise EULA shown by the installer.
- `THIRD-PARTY-NOTICES.md` â€” runtime license inventory and obligations.
- `SHA256SUMS.txt` â€” SHA-256 checksums for release assets.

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

Copyright Â© 2024â€“2026 CV Virtual / Virtualtech.id. All rights reserved.
AccessWatch is proprietary freeware, closed source.

