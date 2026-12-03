# AccessWatch 1.4.0 - Installer Manual

**Version:** 1.4.0  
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
- VLC/LibVLC is optional. CCTV features require VLC installed separately.
- 1366 x 768 or higher screen resolution is recommended.

### Download

Use the official GitHub Releases page:

https://github.com/dayax19/accesswatch-releases/releases/latest

- `AccessWatch-1.4.0-setup.exe` - recommended for normal installation.
- `AccessWatch-1.4.0-portable-win-x64.zip` - extract and run; no installer.

### Unsigned binary warning

The current binaries are **not code-signed**. Windows SmartScreen may show
"Unknown publisher" or "Windows protected your PC".

Verify SHA-256 before running:

```powershell
Get-FileHash .\AccessWatch-1.4.0-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Only run the file if the hash matches and it was downloaded from the official
release page. Do not disable SmartScreen globally.

## 2. Install with setup.exe

1. Run `AccessWatch-1.4.0-setup.exe`.
2. The first page is the **AccessWatch EULA**. Read the summary and select
   "Saya menyetujui EULA / I accept the EULA".
3. Continue through the wizard.
4. Finish the installation.
5. Start AccessWatch from the Start menu or desktop shortcut.

The installer:

- installs to `C:\Program Files\AccessWatch`;
- creates Start menu shortcuts;
- optionally creates a desktop shortcut and sign-in startup entry;
- registers an uninstaller in **Apps & Features**;
- installs the legal pack under `legal`;
- records interactive EULA acceptance in
  `C:\ProgramData\AccessWatch\legal-acceptance.txt`.

## 3. First launch and database choice

On first launch, AccessWatch asks for the database:

### SQLite

- Recommended for one workstation.
- Database file is stored in the AccessWatch data folder.
- No SQL Server installation is required.

### SQL Server

- Use for shared/multi-workstation deployments.
- Enter server, database, and authentication.
- Test the connection before continuing.
- The login needs read/write and schema-change permissions. See
  [Settings Manual](SETTINGS.md).

The database choice is currently made by the application on first launch, not by
the installer. Full/Client/Database Only/Custom/Upgrade installer modes are not
implemented yet.

## 4. Sign in

Use the operator account provided by your administrator. On a demo database the
initial account may be `admin` with the demo password; change it immediately in
production.

## 5. Portable build

1. Extract `AccessWatch-1.4.0-portable-win-x64.zip`.
2. Read `README-FIRST.txt`.
3. Run `AccessWatch.App.exe`.

The portable build does not install an uninstaller or shortcuts. By default it
stores data in `%LOCALAPPDATA%\AccessWatch`. To use a separate data directory:

```powershell
set ACCESSWATCH_DATA_DIR=C:\AccessWatchData
AccessWatch.App.exe
```

Deleting the application folder does not delete the data folder.

## 6. Silent install

```powershell
Start-Process .\AccessWatch-1.4.0-setup.exe -Wait -ArgumentList "/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TASKS="
```

Silent installation does not record interactive EULA acceptance. The deployment
operator is responsible for ensuring the EULA is accepted.

## 7. Uninstall

Open **Settings > Apps > Installed apps > AccessWatch > Uninstall**.

The uninstaller removes application files but does not delete the database,
backups, photos, maps, or logs. Back up and remove the data folder manually only
when you intend to erase the workstation history.

## 8. Troubleshooting

| Problem | Action |
|---|---|
| SmartScreen warning | Verify SHA-256; choose More info > Run anyway only for the official file |
| Installer blocked by antivirus | Check the hash; submit a false-positive report; do not disable protection globally |
| SQL Server connection fails | Check server, database, authentication, firewall, and permissions |
| CCTV does not start | Install VLC/LibVLC and check the camera stream |
| Forgot password | Use another administrator account; recovery depends on deployment policy |
| Application error | Note the Error ID, create a support bundle, open Help > Troubleshooting |

Logs: `C:\ProgramData\AccessWatch\logs` or the configured data directory.

## 9. Current limitations

- Installer installation modes, database selection, sample-data selection, and
  service installation are not yet implemented.
- Binary is unsigned.
- Windows 11/Server is supported by design but not certified on this machine.
- Service installation is separate from the installer.
- Legal documents are a draft and require counsel review.

## 10. Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
- Help Center: press **F1** inside AccessWatch.
