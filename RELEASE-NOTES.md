# AccessWatch 1.5.1 - Release Notes

**Status:** Public release (unsigned). Code signing and legal review are still
pending; treat this as an evaluation build until they are finalized.

## Changes in 1.5.1

- Fixed version reporting: the desktop app, poll service, logs, diagnostics,
  Help Center and OpenAPI document now report the real build version instead
  of a hardcoded `1.4.0`.
- **Installation type now comes before the destination folder.** Upgrade reuses
  the detected installation path and skips the folder, component, database and
  sample-data pages.
- The generic Inno "folder exists" warning is replaced by a clear explanation
  when an existing AccessWatch installation is detected. Full/Client can still
  replace program files while keeping the data folder; Upgrade keeps settings.
- Upgrade preselects the components and service task recorded by the previous
  installation.
- Improved backup-retention test reliability.

## Installer and database choices

- **Installation type** page: Full, Client workstation, Database / poll service
  host, Upgrade, or Custom.
- **Installation type is selected before the destination folder.** Upgrade
  detects the existing path and skips the folder, component, database and
  sample-data pages.
- **Database** page: SQLite or SQL Server (Windows or SQL Server
  authentication), server, database name and certificate trust.
- **Sample data** page: demo data or a clean database with a single `admin`
  account.
- Silent install parameters for every choice:
  `/TYPE`, `/DBPROVIDER`, `/DBSERVER`, `/DBNAME`, `/DBWINAUTH`, `/DBUSER`,
  `/DBPASSWORD`, `/DBSEED`.
- The installer saves the protected database configuration before the desktop
  or service starts. It no longer overwrites an existing configuration on
  upgrade.
- The poll service is installed and started by setup when the service component
  and service task are selected. Client-only installs skip service files.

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
- The installer skips the VLC warning when the bundled runtime is present.

## Headless configuration

- `AccessWatch.App.exe --configure-database ...` and the same switch on
  `AccessWatch.Service.exe` let deployment tools save the provider,
  connection string and sample-data choice without opening the console.
- Connection strings can be passed through a temporary file with
  `--connection-file` so passwords containing quotes or semicolons survive.

## What is included

- `AccessWatch-1.5.1-setup.exe` - branded Windows installer with EULA first.
- `AccessWatch-1.5.1-portable-win-x64.zip` - portable build with `legal/` and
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
Get-FileHash .\AccessWatch-1.5.1-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected hashes for this release:

- `AccessWatch-1.5.1-setup.exe`: `8c9d895cbc12f59319238b842c3febc3b97a0bc9e993723ec9d9b67eb4360691`
- `AccessWatch-1.5.1-portable-win-x64.zip`: `17baef203536940266600299072a98c889a3965b56586d7a03c81c5029023754`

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
- MSI/enterprise deployment is not provided; use the Inno Setup silent
  parameters.
- Legal pack is a draft and requires counsel review.
- Full multi-hour soak/HA failover testing is not completed.

## Install

1. Run `AccessWatch-1.5.1-setup.exe`.
2. Accept the EULA.
3. Choose the installation type. Upgrade reuses the detected folder and skips
   the folder/database/sample-data pages.
4. For other types, choose the folder, database and sample-data option.
5. Sign in. A clean database uses `admin` / `admin123`; change it immediately.

Portable: extract the ZIP and read `README-FIRST.txt`.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
