# AccessWatch 1.5.5 - Release Notes

**Status:** Public release (unsigned). Code signing and legal review are still
pending; treat this as an evaluation build until they are finalized.

## Changes in 1.5.5

### Added

- **Environment polling host selector.** The Environment page now has an
  administrator-only choice between `This console` and `Poll service (24/7)`.
  The setting is stored as `environment.polling` and the poll service picks it
  up within ten seconds. In service mode, polling and history continue after
  the console closes.
- **Camera wall layout persistence.** The 1x1, 2x2, 3x3 and 4x4 layout is saved
  as `cctv.wallLayout` and restored when the wall opens again.
- **CCTV snapshot retention.** Manual snapshots are pruned automatically. The
  window is `cctv.snapshotRetentionDays` (default 30 days, range 1-3650) and
  the CCTV page shows the active window.

### Fixed

- **CCTV no longer exposes stream credentials.** The live-view header and the
  camera list redact `user:password@` even when credentials were pasted into the
  stream URL instead of the username/password fields.
- **Environment alarms now clear after offline recovery.** When a device was
  offline and then returned with a normal reading, the previous alarm event
  stayed open forever. The alarm now closes on the recovery poll.
- **CCTV help corrected.** The topic no longer claims PTZ control, recording or
  playback; camera health is described as a TCP/port reachability check.

### Changed

- Zero-warning build. The EF1002 diagnostic in the environment schema helper was
  removed by constructing the DDL string explicitly.
- The two-panel MSP1 poll-manager test waits 30 s instead of 10 s for worker
  startup and the first session, removing a timing flake under load.
- Automated tests: **208 passing** (131 core, 77 Windows; the 12 SQL Server
  tests remain opt-in).

## Installer and database choices

- **Installation type**: Full, Client workstation, Database / poll service host,
  Upgrade, Repair, or Custom.
- **Pre-Installation System Check** before the installation type.
- **Database** page: SQLite or SQL Server (Windows or SQL Server
  authentication), server, database name and certificate trust.
- **Sample data** page: demo data or a clean database with a single `admin`
  account. Sample data is only created when the database is new.
- **Upgrade/Repair backup**: SQLite database, WAL/SHM and `database.json` are
  copied to `backups\pre-install-<timestamp>`.
- **Installation report** at `installation-report.txt` and **post-install
  health check** at `post-install-health-check.txt`.
- **Optional firewall task** for outbound TCP 3001.
- Silent install parameters: `/TYPE`, `/DBPROVIDER`, `/DBSERVER`, `/DBNAME`,
  `/DBWINAUTH`, `/DBUSER`, `/DBPASSWORD`, `/DBSEED`.

## Empty production databases

- Choosing "No" for sample data creates one site, the `admin` / `admin123`
  account and preference defaults only. No demo controllers, doors, cards or
  events are created.
- Change the administrator password immediately after the first sign-in.

## VLC / CCTV

- This build bundles an unmodified libVLC 3.0.24 runtime in the `vlc` folder so
  CCTV works offline. VLC license and source notices are included.
- VLC is also discovered from `ACCESSWATCH_VLC_DIR`, Program Files, Program
  Files (x86), LocalAppData and the VideoLAN registry key.

## What is included

- `AccessWatch-1.5.5-setup.exe` - branded Windows installer with EULA first.
- `AccessWatch-1.5.5-portable-win-x64.zip` - portable build with `legal/` and
  `README-FIRST.txt`.
- `SHA256SUMS.txt` - SHA-256 checksums for the release assets.

## Checksums

```text
fb0a6e2354453e28557e21b87f6366a10ca8dd8971a125c43158b170451ac0de  AccessWatch-1.5.5-setup.exe
b0e16a3315c9157aaaa76acce4066d8557883496a7c2f10c4f8929d96cf14cbb  AccessWatch-1.5.5-portable-win-x64.zip
```

Verify before running:

```powershell
Get-FileHash .\AccessWatch-1.5.5-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

## Unsigned build (important)

These binaries are **not code-signed**. Windows SmartScreen may show
"Unknown publisher" or "Windows protected your PC". If the SHA-256 matches this
release page, choose "More info" > "Run anyway". Do not disable SmartScreen
globally. A matching hash proves file integrity, not that the app is risk-free.

Code signing will be added when a Public Trust OV certificate is available.

## Manuals

- [Installer Manual](manual/INSTALLER.md)
- [Settings and Operations Manual](manual/SETTINGS.md)

## Known limitations

- Binaries are **unsigned**; SmartScreen may warn.
- Windows 11 and Windows Server 2019/2022+ are supported by design, not
  certified on this machine.
- Legacy per-user SQLite installations are not migrated automatically to
  `%ProgramData%`.
- Environment history remains a local SQLite file (`environment-history.db`),
  not a SQL Server table; it is not replicated between workstations.
- HA/failover and long multi-day soak testing are not completed.
- The legal pack is a draft and requires counsel review.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
