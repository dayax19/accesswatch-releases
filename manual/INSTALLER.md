# AccessWatch 1.5.2 - Installer Manual

**Version:** 1.5.2  
**Last updated:** 3 December 2026  
**Support:** support.accesswatch@gmail.com  
**Website:** https://virtualtech.id/

![AccessWatch dashboard](images/help-dashboard.png)

## 1. Before you install

### Requirements

- 64-bit Windows 10 or newer. Windows 10 build 19045 is tested; Windows 11 and
  Windows Server 2019/2022+ are supported by design but not certified on this
  machine.
- Administrator rights for the installer.
- SQLite for a single workstation, or SQL Server 2019+ for a shared database.
- VLC is optional. The bundled build includes an unmodified libVLC runtime; the
  detection-only build uses an existing VLC installation.
- 1366 x 768 or higher screen resolution is recommended.

### Download

Use the official GitHub Releases page:

https://github.com/dayax19/accesswatch-releases/releases/latest

- `AccessWatch-1.5.2-setup.exe` - recommended for normal installation.
- `AccessWatch-1.5.2-portable-win-x64.zip` - extract and run; no installer.

### Unsigned binary warning

The current binaries are **not code-signed**. Windows SmartScreen may show
"Unknown publisher" or "Windows protected your PC".

Verify SHA-256 before running:

```powershell
Get-FileHash .\AccessWatch-1.5.2-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Only run the file if the hash matches and it was downloaded from the official
release page. Do not disable SmartScreen globally.

## 2. Install with setup.exe

1. Run `AccessWatch-1.5.2-setup.exe`.
2. The first page is the **AccessWatch EULA**. Read the summary and select
   "Saya menyetujui EULA / I accept the EULA".
3. Choose an **installation type** (see below). This comes before the folder
   page so Upgrade can reuse the existing installation path.
4. For Full, Client or Database, choose the destination folder (default
   `C:\Program Files\AccessWatch`). Upgrade skips this page and reuses the
   detected path.
5. For Custom, choose the desktop console and/or poll service on the component
   page.
6. Choose the **database** (SQLite or SQL Server) and whether to include
   **sample data**. Upgrade skips both pages and keeps the existing database
   configuration. Full, Client and Database always show them, even when
   existing AccessWatch data is detected; the existing database file is kept
   and only `database.json` is replaced.
7. Continue through the wizard and finish.

The installer:

- installs to `C:\Program Files\AccessWatch`;
- creates Start menu shortcuts for the console;
- optionally creates a desktop shortcut and sign-in startup entry;
- registers an uninstaller in **Apps & Features**;
- installs the legal pack under `legal`;
- records interactive EULA acceptance in
  `C:\ProgramData\AccessWatch\legal-acceptance.txt`.

### Installation types

| Type | Installs | Use when |
|---|---|---|
| Full installation | Desktop console + poll service | A standalone production workstation or the same PC that also polls panels. |
| Client workstation | Desktop console only | The database is on a shared SQL Server; another host runs the poll service. |
| Database / poll service host | Poll service only; no desktop console | A server keeps polling panels and owns the database connection. |
| Upgrade an existing installation | Same components as the detected installation | You are replacing an older AccessWatch build and want to keep data, settings and service configuration. |
| Custom installation | Choose console and/or service | Unusual deployments. |

The poll service task is available when the service component is selected. It is
checked by default. Upgrade preselects the components and service task recorded
by the previous installation. Setup saves the database configuration first,
then installs and starts the service.

The installer detects an existing installation through its uninstall registry
entry and preselects **Upgrade**. Upgrade reuses the installed folder and skips
the folder, component, database and sample-data pages. If you choose Full or
Client over an existing installation, the installer explains the difference
instead of showing a generic "folder exists" warning.

## 3. Database choice

The installer asks where AccessWatch stores its data. The choice is written to
`C:\ProgramData\AccessWatch\database.json`; the schema is created on the first
desktop or service start.

### SQLite

- Recommended for one workstation.
- Database file: `C:\ProgramData\AccessWatch\accesswatch.db`.
- No SQL Server installation is required.

### SQL Server

- Use for shared/multi-workstation deployments.
- Choose **Windows authentication** or **SQL Server authentication**.
- Enter server (`host\instance`), database name, and credentials.
- The database is created on first start if it does not exist.
- The current account and the poll service account need permission to create
  the database, create tables and run schema changes.

For Windows authentication and a LocalSystem poll service, grant access once:

```powershell
& "C:\Program Files\AccessWatch\scripts\grant-sqlserver-access.ps1" `
  -Server "sql01\ACCESSWATCH" -Database AccessWatch `
  -Account "NT AUTHORITY\SYSTEM" -CreateDatabase
```

For SQL Server authentication, put a dedicated SQL login in the installer and
skip the grant script.

### Sample data

- **Yes** creates a demo site, controllers, doors, readers, cards, access
  levels, schedules and event history. Use it for evaluation and training.
- **No** creates one site, one administrator (`admin` / `admin123`) and the
  preference defaults. Add real sites, doors, operators and cards afterwards.
  Change the administrator password immediately.

## 4. Sign in

Use the operator account provided by your administrator. On a demo database the
initial account may be `admin` with the demo password; change it immediately in
production.

## 5. Portable build

1. Extract `AccessWatch-1.5.2-portable-win-x64.zip`.
2. Read `README-FIRST.txt`.
3. Run `AccessWatch.App.exe`.

The portable build does not install an uninstaller or shortcuts. By default it
stores data in `%LOCALAPPDATA%\AccessWatch`. To use a separate data directory:

```powershell
set ACCESSWATCH_DATA_DIR=C:\AccessWatchData
AccessWatch.App.exe
```

The portable build asks for the database and sample-data choice on first launch.
Deleting the application folder does not delete the data folder.

## 6. Silent install

Silent installation does not record interactive EULA acceptance. The deployment
operator is responsible for ensuring the EULA is accepted.

```powershell
# Full install, SQLite, empty database
Start-Process .\AccessWatch-1.5.2-setup.exe -Wait -ArgumentList `
  '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TYPE=full ' +
  '/DBPROVIDER=sqlite /DBSEED=0'

# Client workstation on SQL Server with Windows authentication
Start-Process .\AccessWatch-1.5.2-setup.exe -Wait -ArgumentList `
  '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TYPE=client ' +
  '/DBPROVIDER=sqlserver /DBSERVER=sql01\ACCESSWATCH /DBNAME=AccessWatch ' +
  '/DBWINAUTH=1 /DBSEED=0'

# Database / poll service host with a SQL login
Start-Process .\AccessWatch-1.5.2-setup.exe -Wait -ArgumentList `
  '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TYPE=database ' +
  '/DBPROVIDER=sqlserver /DBSERVER=sql01 /DBNAME=AccessWatch ' +
  '/DBWINAUTH=0 /DBUSER=accesswatch_app /DBPASSWORD=... /DBSEED=0'

# Upgrade an existing installation and keep database.json
Start-Process .\AccessWatch-1.5.2-setup.exe -Wait -ArgumentList `
  '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TYPE=upgrade'
```

| Parameter | Values | Default |
|---|---|---|
| `/TYPE` | `full`, `client`, `database`, `upgrade`, `custom` | `full` |
| `/DBPROVIDER` | `sqlite`, `sqlserver` | `sqlite` |
| `/DBSERVER` | SQL Server host or `host\instance` | `localhost` |
| `/DBNAME` | Database name | `AccessWatch` |
| `/DBWINAUTH` | `1` Windows authentication, `0` SQL login | `1` |
| `/DBUSER` | SQL login when `/DBWINAUTH=0` | empty |
| `/DBPASSWORD` | SQL password when `/DBWINAUTH=0` | empty |
| `/DBSEED` | `1` include sample data, `0` empty database | `1` |

Use `/TASKS="pollservice"` or `/TASKS=""` to control service registration for a
custom silent deployment. An upgrade never overwrites an existing
`database.json`.

## 7. Uninstall

Open **Settings > Apps > Installed apps > AccessWatch > Uninstall**.

The uninstaller removes application files and the poll service registration but
does not delete the database, backups, photos, maps, or logs. Back up and remove
the data folder manually only when you intend to erase the workstation history.

## 8. Troubleshooting

| Problem | Action |
|---|---|
| SmartScreen warning | Verify SHA-256; choose More info > Run anyway only for the official file |
| Installer blocked by antivirus | Check the hash; submit a false-positive report; do not disable protection globally |
| SQL Server connection fails | Check server, database, authentication, firewall, and permissions |
| Poll service does not start | Grant the SQL Server account access, then `Start-Service AccessWatchPoll` |
| CCTV does not start | Use the bundled build, install VLC 64-bit, or set `ACCESSWATCH_VLC_DIR` |
| Forgot password | Use another administrator account; recovery depends on deployment policy |
| Application error | Note the Error ID, create a support bundle, open Help > Troubleshooting |

Logs: `C:\ProgramData\AccessWatch\logs` or the configured data directory.

## 9. Current limitations

- Binary is unsigned.
- Windows 11/Server is supported by design but not certified on this machine.
- Legacy per-user SQLite installs are not automatically migrated to
  `%ProgramData%`; the LocalSystem poll service is not registered for them.
- Legal documents are a draft and require counsel review.

## 10. Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
- Help Center: press **F1** inside AccessWatch.
