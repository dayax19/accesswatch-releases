# AccessWatch 1.5.2 - Release Notes

**Status:** Public release (unsigned). Code signing and legal review are still
pending; treat this as an evaluation build until they are finalized.

## Changes in 1.5.2

- **Installer database and sample-data pages are visible again.** Full, Client
  and Database installations now always show the SQLite/SQL Server choice and
  the sample-data Yes/No page. Only the Upgrade type skips them.
- When existing AccessWatch data is detected and Full/Client is selected, the
  installer explains that the database file is kept but `database.json` is
  replaced. Choose Upgrade to keep the existing configuration.
- Installer data-directory detection now respects an existing
  `ACCESSWATCH_DATA_DIR`, a ProgramData configuration, or a legacy per-user
  SQLite database, and does not overwrite a custom machine-wide setting.
- **Environment sensor history now reloads** when the 24-hour/7-day window or
  the Sensor/Room-average scope changes. The generated change handlers
  previously had mismatched nullable signatures and were not called.
- Deployment & Workstations no longer describes SQL Server/PostgreSQL as
  "planned" or "not implemented". SQL Server is supported and uses EF Core
  migrations.
- PostgreSQL is no longer offered in the provider selector. The current schema
  initializer supports SQLite and SQL Server only.
- Deployment status messages now describe SQLite schema helpers, SQL Server
  migrations, and the lack of HA/failover accurately.
- App and poll-service file metadata now use the publisher
  "CV Virtual / Virtualtech.id".
- Removed nullable/redundant comparison build warnings. The application builds
  with zero warnings.

## Installer and database choices

- **Installation type**: Full, Client workstation, Database / poll service
  host, Upgrade, or Custom.
- **Installation type is selected before the destination folder.** Upgrade
  detects the existing path and skips the folder, component, database and
  sample-data pages.
- **Database** page: SQLite or SQL Server (Windows or SQL Server
  authentication), server, database name and certificate trust.
- **Sample data** page: demo data or a clean database with a single `admin`
  account. Sample data is only created when the database is new; existing rows
  are never deleted.
- Silent install parameters: `/TYPE`, `/DBPROVIDER`, `/DBSERVER`, `/DBNAME`,
  `/DBWINAUTH`, `/DBUSER`, `/DBPASSWORD`, `/DBSEED`.

## Empty production databases

- Choosing "No" for sample data creates one site, the `admin` / `admin123`
  account and preference defaults only. No demo controllers, doors, cards or
  events are created.
- Change the administrator password immediately after the first sign-in.

## VLC / CCTV

- VLC is discovered from an app-local `vlc` folder, `ACCESSWATCH_VLC_DIR`,
  Program Files, Program Files (x86), LocalAppData and the VideoLAN registry
  key.
- This build bundles an unmodified libVLC 3.0.24 runtime in the `vlc` folder so
  CCTV works offline. VLC license and source notices are included.

## What is included

- `AccessWatch-1.5.2-setup.exe` - branded Windows installer with EULA first.
- `AccessWatch-1.5.2-portable-win-x64.zip` - portable build with `legal/` and
  `README-FIRST.txt`.
- `EULA.txt` - concise EULA shown by the installer.
- `THIRD-PARTY-NOTICES.md` - runtime license inventory and obligations,
  including the bundled libVLC 3.0.24 runtime.
- `SHA256SUMS.txt` - SHA-256 checksums for release assets.

## Manuals

- [Installer Manual](manual/INSTALLER.md)
- [Settings and Operations Manual](manual/SETTINGS.md)

## Highlights

- Access control, door control, panels/readers, cardholders, access levels,
  schedules, visitors, mustering, guard tour.
- CCTV camera management and live view (bundled libVLC runtime).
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
Get-FileHash .\AccessWatch-1.5.2-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected hashes for this release:

- `AccessWatch-1.5.2-setup.exe`: `ea04f427d05aaded14c4becbc78a524f0f70fcf7b1ffbe3063f0cd26c35b7da9`
- `AccessWatch-1.5.2-portable-win-x64.zip`: `3a19880c99171f973612adbc389730968d83ac9f0874c639fb94b5c6ab121a6b`

If the hash matches and you downloaded from this official release page, you may
choose "More info" > "Run anyway". Do not disable SmartScreen globally.
A matching hash proves file integrity, not that the app is risk-free.

Code signing is optional for this free release. It will be added when a
certificate is available; it is not a license fee.

## Known limitations

- Binaries are **unsigned**; SmartScreen may warn.
- Windows 11 and Windows Server 2019/2022+ supported by design, not certified on
  this machine.
- Legacy per-user SQLite installations are not migrated automatically to
  `%ProgramData%`; the LocalSystem poll service is not registered for them.
- PostgreSQL is not enabled in this release.
- Legal pack is a draft and requires counsel review.
- Full multi-hour soak/HA failover testing is not completed.

## Install

1. Run `AccessWatch-1.5.2-setup.exe`.
2. Accept the EULA.
3. Choose the installation type. Upgrade reuses the detected folder and skips
   the folder/database/sample-data pages.
4. For Full, Client or Database, choose the folder, database and sample-data
   option.
5. Sign in. A clean database uses `admin` / `admin123`; change it immediately.

Portable: extract the ZIP and read `README-FIRST.txt`.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
