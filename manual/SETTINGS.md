# AccessWatch 1.5.2 - Settings and Operations Manual

**Version:** 1.5.2  
**Last updated:** 3 December 2026  
**Support:** support.accesswatch@gmail.com  
**Website:** https://virtualtech.id/

This manual covers the main settings and operational tasks. For the in-app
manual, press **F1** or open **Help & Support**.

## 1. Sign in and roles

- Sign in with an operator account.
- Administrators can open **Administration** and change settings.
- Use **Lock console** when leaving the workstation.
- Change the demo password immediately in production.

## 2. Database: SQLite or SQL Server

The installer asks for the database and sample-data choice before the first
start. The same choices remain available in **Deployment & Workstations** and
the portable first-run window.

### SQLite

- Recommended for one workstation.
- Data is stored in the AccessWatch data directory
  (`C:\ProgramData\AccessWatch\accesswatch.db` for installed builds).
- File backups, integrity checks, and optimization are available from the
  Backup page.

### SQL Server

- Recommended for shared/multi-workstation deployments.
- Choose SQL Server during installation, first-run setup, or in
  **Deployment & Workstations**.
- Test the connection before saving.
- The login needs read/write and schema-change permissions. The included
  `grant-sqlserver-access.ps1` helper can grant `db_datareader`,
  `db_datawriter`, and `db_ddladmin` to a Windows account.
- SQL Server uses native backup/restore, not the app's SQLite file backup.

### Sample data

- **Sample data: yes** seeds a demo site, controllers, doors, readers, cards,
  access levels, schedules and event history.
- **Sample data: no** seeds one site, the `admin` account and preference
  defaults only. Add real hardware and people afterwards.
- The choice is stored in `database.json` and applies when the schema is first
  created. Changing it later does not delete or recreate existing data.

### Headless database configuration

Deployment tools can save the provider and sample-data choice without opening
the console:

```powershell
AccessWatch.App.exe --configure-database sqlserver `
  --connection "Server=sql01;Database=AccessWatch;Integrated Security=True;" `
  --seed-sample-data no --data-dir "C:\ProgramData\AccessWatch"

# Create the schema immediately instead of waiting for the next start
AccessWatch.App.exe --configure-database sqlite --seed-sample-data no --initialize
```

Use `--connection-file <path>` instead of `--connection` when a password may
contain quotes or semicolons. The file is deleted after it is read.

### SQLite to SQL Server data migration

The application supports a one-way copy into an empty SQL Server database:

```powershell
AccessWatch.App.exe --migrate-sqlite-to-sqlserver "<connection-string>" `
  --sqlite-source "C:\ProgramData\AccessWatch\accesswatch.db"
```

Add `--dry-run` to validate and count without writing.

The target must be empty. The source is opened read-only. Environment history,
photo files, and local logs are not part of the main database and are not
migrated.

## 3. Deployment and workstations

![Deployment and workstations](images/help-deployment.png)

- **Administration > Deployment & Workstations** shows the active provider and
  workstations.
- **Test** opens a real database connection; it is not only a TCP check.
- Saving a new provider applies at the next restart.
- Workstation heartbeat runs every minute.
- Service identity must have a SQL Server login and permissions.

## 4. Backup and restore

![Backup and restore](images/help-backup.png)

### SQLite

- **Create backup** writes a sealed backup file.
- **Check integrity** verifies the database.
- **Optimize** runs SQLite maintenance.
- **Restore** only works for SQLite.

### SQL Server

- Use native SQL Server:

```sql
BACKUP DATABASE [AccessWatch] TO DISK = 'C:\Backup\AccessWatch.bak' WITH CHECKSUM;
RESTORE VERIFYONLY FROM DISK = 'C:\Backup\AccessWatch.bak';
```

- Test restore regularly.
- Do not rely on the app's SQLite file backup for SQL Server.

### Before upgrade

Create a backup, record the AccessWatch version and schema version, and test the
upgrade on a non-production database first.

## 5. CCTV

![CCTV](images/help-cctv.png)

1. Open **Monitoring > CCTV**.
2. Add a camera with name, site, IP/host, username, password, and stream URL.
3. Test the stream.
4. Use **Live view** or **Camera wall**.

CCTV requires VLC/LibVLC installed on the workstation. If VLC is missing,
AccessWatch shows a handled error; it does not fail startup.

Camera credentials are protected with DPAPI. Camera photos and stream files are
not part of the main database backup.

## 6. Environment monitoring

![Environment](images/help-environment.png)

1. Open **Monitoring > Environment**.
2. Add an NTI, SNMP, or CITEC device.
3. Set host, port, protocol, credentials, and poll interval.
4. Test the connection.
5. Configure warning/critical thresholds per sensor.

Environment history is stored in a local SQLite file per machine. It is not
replicated by SQL Server and is not included in the main database migration.

## 7. Access control

### Cardholders and credentials

- Add cardholder name, employee number, department, and status.
- Add a credential with card number, facility code, format, and expiry.
- The credential must be Active to work.

### Access levels, schedules, holidays

- Access levels combine doors and schedules.
- Schedules define time intervals per day.
- Holidays exclude specific dates.
- Download access data to panels after changes.

### Visitors

Visitors are reception/roll-call records. They do not automatically receive
panel access; create a credential if access is required.

## 8. Hardware and panels

![Hardware and panels](images/help-hardware.png)

- Add panels with IP address, MSP1 port, site, and connection mode.
- Configure modules, doors, readers, inputs, and outputs.
- Use **Download System** after configuration changes.
- Use **Download Cards** to send cardholders and access levels.
- Do not power off the panel during a transfer.
- The poll service owns panel polling; desktop fallback can run if the service
  is unavailable.

## 9. Integrations

### Email/SMTP

Configure host, port, TLS, username, password, and sender. Test email after
saving.

### SMS

Choose HTTP or email mode, endpoint, API key, and recipients. Test before
enabling.

### SIEM

Configure syslog host, port, transport, facility, and minimum severity.

### VMS

Configure URL and API key. Test before enabling.

### Webhook/API

Configure endpoint and API key. Do not expose the API beyond trusted networks.

## 10. Operators, directory, and partitions

- **Operators:** add users, roles, site, and status.
- **Directory (AD/LDAP):** configure host, base DN, bind DN, attributes, and
  group mapping. Test connection and test login.
- **Partitions:** restrict operator access to selected sites/doors.

## 11. Reports, audit, and badges

- **Reports:** activity reports, filters, export.
- **Audit Trail:** login and configuration changes.
- **Report Designer/Schedules:** design and schedule email delivery.
- **Badges:** templates, photo, print queue, reprint.

## 12. Pro-Watch import

![Import from Pro-Watch](images/help-center.png)

- Source Pro-Watch PWNT is read-only.
- Preview first and check compatibility warnings.
- Back up the target before import. For SQL Server, use native backup.
- Import replaces sites, hardware, schedules, access levels, cardholders, and
  cards; existing AccessWatch operators and preferences are kept.
- Restart AccessWatch after import.

## 13. Error reporting and support bundle

![Error report](images/help-error.png)

When an error occurs:

1. Note the **Error ID**.
2. Click **Create support bundle**.
3. Review the ZIP; passwords and connection strings are redacted.
4. Email the ZIP to support.accesswatch@gmail.com with the Error ID and steps.

The bundle contains system info, recent logs, redacted preferences, and an error
context file when created from the error dialog.

## 14. Help Center

![Help Center](images/help-center.png)

Press **F1** or use the header **?** button. The Help Center contains offline
topics for all major modules, screenshots, support links, and the support bundle
button.

## 15. Security checklist

- Change default passwords.
- Use least-privilege operator roles.
- Restrict SQL Server access.
- Enable disk/database encryption where required.
- Back up and test restore.
- Keep VLC and Windows updated.
- Review audit logs.
- Do not expose the local API to the Internet.

## 16. Current limitations

- Environment history is local per machine.
- SQLite-to-SQL Server migration is one-way; no automatic reverse migration.
- Server schema upgrades are automatic for SQL Server, but old schemas may need
  a DBA review.
- No HA/failover testing on this machine.
- Windows 11/Server is supported by design but not certified on this machine.
- Legacy per-user SQLite installs are not migrated automatically to
  `%ProgramData%`.
- Legal documents are a draft and require counsel review.

## 17. Support

- Email: support.accesswatch@gmail.com
- Website: https://virtualtech.id/
- Help Center: **F1**
- Logs: `C:\ProgramData\AccessWatch\logs` or the configured data directory.
