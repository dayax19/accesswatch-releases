# AccessWatch 1.5.0 - Release Notes

**Status:** Public release (unsigned). Code signing and legal review are still
pending; treat this as an evaluation build until they are finalized.

## What is new in 1.5.0

### Installer choices

- **Installation type** page: Full, Client workstation, Database / poll service
  host, Upgrade, or Custom.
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

### Empty production databases

- Choosing "No" for sample data creates one site, the `admin` / `admin123`
  account and preference defaults only. No demo controllers, doors, cards or
  events are created.
- Change the administrator password immediately after the first sign-in.

### VLC / CCTV

- VLC is discovered from an app-local `vlc` folder, `ACCESSWATCH_VLC_DIR`,
  Program Files, Program Files (x86), LocalAppData and the VideoLAN registry
  key.
- This build bundles an unmodified libVLC runtime in the `vlc` folder so CCTV
  works offline. VLC license and source notices are included.
- The installer skips the VLC warning when the bundled runtime is present.

### Headless configuration

- `AccessWatch.App.exe --configure-database ...` and the same switch on
  `AccessWatch.Service.exe` let deployment tools save the provider,
  connection string and sample-data choice without opening the console.
- Connection strings can be passed through a temporary file with
  `--connection-file` so passwords containing quotes or semicolons survive.

## What is included

- `AccessWatch-1.5.0-setup.exe` - branded Windows installer with EULA first.
- `AccessWatch-1.5.0-portable-win-x64.zip` - portable build with `legal/` and
  `README-FIRST.txt`.
- `EULA.txt` - concise EULA shown by the installer.
- `THIRD-PARTY-NOTICES.md` - runtime license inventory and obligations,
  including the optional bundled libVLC runtime.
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

## Known limitations

- Binaries are **unsigned**; SmartScreen may warn.
- Windows 11 and Windows Server 2019/2022+ supported by design, not certified on
  this machine.
- Legacy per-user SQLite installations are not migrated automatically to
  `%ProgramData%`; the LocalSystem poll service is not registered for them.
- Legal pack is a draft and requires counsel review.
- Full multi-hour soak/HA failover testing is not completed.

## Install

1. Run `AccessWatch-1.5.0-setup.exe`.
2. Accept the EULA.
3. Choose the installation type, database and sample-data option.
4. Sign in. A clean database uses `admin` / `admin123`; change it immediately.

Portable: extract the ZIP and read `README-FIRST.txt`.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
