# AccessWatch Releases

**AccessWatch 1.4.0** â€” access control, CCTV, environment, alarm, mustering, and reporting console.

AccessWatch is **proprietary freeware, closed source**. It is free to use for
internal purposes under the EULA. It is **not open source**; source code is not
distributed in this repository.

## Downloads

See the **Releases** page:

- `AccessWatch-1.4.0-setup.exe` â€” Windows installer (recommended).
- `AccessWatch-1.4.0-portable-win-x64.zip` â€” portable build with legal folder.

## Requirements

- 64-bit Windows 10 or newer (Windows 10 build 19045 tested).
- SQLite (local) or SQL Server 2019+ (server deployment).
- VLC/LibVLC is optional; CCTV features require it.
- Administrator rights for the installer.

## Install

1. Download `AccessWatch-1.4.0-setup.exe`.
2. Run it and accept the EULA.
3. Choose SQLite or SQL Server on first launch.
4. Sign in with the operator account.

Portable: extract the ZIP, read `README-FIRST.txt`, and run
`AccessWatch.App.exe`.

## Legal

- EULA summary: [EULA.txt](EULA.txt)
- Third-party notices: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- Full legal pack: included in `legal/` inside the installer and portable ZIP.
- Copyright Â© 2024â€“2026 CV Virtual / Virtualtech.id. All rights reserved.

## Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/

## Status and limitations

- This is a **public pre-release** for evaluation.
- Binaries are currently **unsigned**; Windows SmartScreen may warn.
- Windows 11 and Windows Server 2019/2022+ are supported by design but not
  certified on this machine.
- Full installation modes (Full/Client/Database Only/Custom/Upgrade), installer
  database selection, sample-data selection, and service installation are not
  yet implemented.
- Legal documents require counsel review and completion of entity details before
  public publication.

