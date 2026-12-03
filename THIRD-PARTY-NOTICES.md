# ACCESSWATCH THIRD-PARTY SOFTWARE AND LICENSE NOTICES

**Version:** 1.0  
**Audit date:** 3 December 2026  
**Product:** AccessWatch 1.5.1  
**AccessWatch rights holder:** CV Virtual / Virtualtech.id  
**Website:** https://virtualtech.id/  
**Email:** support.accesswatch@gmail.com

> **Important:** AccessWatch is **proprietary freeware, closed source**. This document is not a statement that AccessWatch is open source. It identifies third-party components and their license obligations only.

---

## 1. AUDIT METHOD

The audit was performed by:

1. Reading package references in `AccessWatch.App`, `AccessWatch.Service`, `AccessWatch.Data`, and `AccessWatch.Core`.
2. Running `dotnet list package --include-transitive`.
3. Inspecting `artifacts/publish/AccessWatch.App.deps.json` for runtime components actually published.
4. Reading license metadata from NuGet `.nuspec` files.
5. Checking whether VLC/libVLC is bundled or used from an external installation.

This is not a final legal audit. Counsel and the release team must re-verify before publication.

---

## 2. RUNTIME LICENSE SUMMARY

| Group | Examples | License | Obligation |
|---|---|---|---|
| Microsoft .NET / WPF / ASP.NET Core | .NET 10 runtime, WPF, shared framework | MIT | Include license notice |
| Entity Framework Core | EF Core, SqlServer, Sqlite, Relational, Abstractions, Design | MIT | Include notice |
| Microsoft.Data.SqlClient | SqlClient, SNI, Extensions, Internal.Logging | MIT / Microsoft license file | Include notice and license file |
| Microsoft.Data.Sqlite | Sqlite.Core | MIT | Include notice |
| Microsoft.Extensions.* | Hosting, Logging, Configuration, DI, Options | MIT | Include notice |
| Microsoft.IdentityModel / JWT | IdentityModel, JsonWebTokens, Tokens, Jwt | MIT | Include notice |
| System.* | Asn1, Cryptography.Pkcs/Xml, DirectoryServices.Protocols, etc. | MIT | Include notice |
| CommunityToolkit.Mvvm | MVVM Toolkit | MIT | Include notice |
| QRCoder | QR code generation | MIT | Include notice |
| Npgsql | Npgsql, EF Core PostgreSQL | PostgreSQL License | Include notice |
| SQLite | SQLite native | Public Domain | No attribution required; include notice for transparency |
| SQLitePCLRaw | bundle/config/core/provider | Apache-2.0 | Include LICENSE and NOTICE if present |
| LibVLCSharp | LibVLCSharp, LibVLCSharp.WPF | LGPL-2.1-or-later | Include notice, source access, replacement rights |
| VLC/libVLC | VLC engine | GPL-2.0-or-later / LGPL-2.1-or-later as distributed by VideoLAN | Release build bundles VLC 3.0.24 with license/notice/source offer; detection-only builds use external VLC |

**Main finding:** The default AccessWatch build does not bundle VLC/libVLC and uses an external VLC installation. An optional `-BundleVlc` build includes an unmodified libVLC runtime under `vlc/`; that build must include the VLC license/source notice and comply with GPL/LGPL obligations.

---

## 3. RUNTIME COMPONENT LIST

The following list comes from the dependency graph and publish folder. Versions may change in later releases and must be re-audited.

### 3.1 Microsoft and .NET

- Microsoft .NET 10 runtime / WPF / ASP.NET Core shared framework — MIT.
- Microsoft.EntityFrameworkCore 10.0.0 — MIT.
- Microsoft.EntityFrameworkCore.Abstractions 10.0.0 — MIT.
- Microsoft.EntityFrameworkCore.Relational 10.0.0 — MIT.
- Microsoft.EntityFrameworkCore.Sqlite 10.0.0 — MIT.
- Microsoft.EntityFrameworkCore.Sqlite.Core 10.0.0 — MIT.
- Microsoft.EntityFrameworkCore.SqlServer 10.0.0 — MIT.
- Microsoft.EntityFrameworkCore.Design 10.0.0 — MIT (development-time; not required at runtime).
- Microsoft.Data.SqlClient 7.1.2 — MIT.
- Microsoft.Data.SqlClient.Extensions.Abstractions 7.1.2 — MIT.
- Microsoft.Data.SqlClient.Internal.Logging 7.1.2 — MIT.
- Microsoft.Data.SqlClient.SNI.runtime 7.1.2 — Microsoft license file; include LICENSE.txt.
- Microsoft.Data.Sqlite.Core 10.0.0 — MIT.
- Microsoft.Extensions.* 10.0.0/11.0.0 — MIT.
- Microsoft.IdentityModel.* 8.16.0 — MIT.
- Microsoft.SqlServer.Server 1.0.0 — MIT.
- System.* packages (Formats.Asn1, IdentityModel.Tokens.Jwt, Security.Cryptography.Pkcs, Security.Cryptography.Xml, DirectoryServices.Protocols, etc.) — MIT.

### 3.2 Non-Microsoft third parties

- CommunityToolkit.Mvvm 8.4.2 — MIT.
- QRCoder 1.9.0 — MIT.
- Npgsql 10.0.0 — PostgreSQL License.
- Npgsql.EntityFrameworkCore.PostgreSQL 10.0.0 — PostgreSQL License.
- SQLite 3.53.4 — Public Domain.
- SQLitePCLRaw.bundle_e_sqlite3 3.0.5 — Apache-2.0.
- SQLitePCLRaw.config.e_sqlite3 3.0.5 — Apache-2.0.
- SQLitePCLRaw.core 3.0.5 — Apache-2.0.
- SQLitePCLRaw.provider.e_sqlite3 3.0.5 — Apache-2.0.
- LibVLCSharp 3.10.2 — LGPL-2.1-or-later.
- LibVLCSharp.WPF 3.10.2 — LGPL-2.1-or-later.

### 3.3 Optional external components

- **VLC / libVLC** - the default release build bundles an unmodified libVLC 3.0.24 (64-bit) runtime under `vlc/`. VLC is distributed by VideoLAN under GPL-2.0-or-later and/or LGPL-2.1-or-later for certain components. The bundled build includes `vlc/COPYING.txt` and `vlc/VLC-NOTICE.txt` with the corresponding-source URL and a written offer. Anyone redistributing the build is responsible for complying with VLC's license.
- **SQL Server / SQL Server client** — Microsoft components; SQL Server license applies separately.
- **LDAP/AD, VMS, SMS gateway, SIEM, webhook** — third-party services configured by the user; their own licenses/policies apply.

### 3.4 Development/test-only

The following are development/test dependencies and must not be treated as distributed runtime components:

- xUnit, xunit.runner.visualstudio, Microsoft.NET.Test.Sdk, coverlet.collector.
- Microsoft.CodeAnalysis.*, Microsoft.Build.*, Mono.TextTemplating, Newtonsoft.Json (tooling).
- Microsoft.EntityFrameworkCore.Design.
- Other tooling packages not present in the published runtime.

---

## 4. LICENSE OBLIGATIONS

### 4.1 MIT

MIT requires:

- include copyright notice and license text;
- do not use the owner’s name for endorsement without permission.

**Action:** include `THIRD-PARTY-NOTICES.txt` in the installer/About and a link to the license.

### 4.2 Apache-2.0

Apache-2.0 requires:

- include the license text;
- include NOTICE if present;
- state changes if files are modified;
- do not use trademarks without permission.

**Action:** include SQLitePCLRaw LICENSE/NOTICE; do not modify without documentation.

### 4.3 PostgreSQL License

Similar to BSD/MIT; include copyright and license text.

**Action:** include Npgsql notice.

### 4.4 LGPL-2.1-or-later (LibVLCSharp)

Key obligations:

- include license notice;
- provide access to library source code;
- allow users to replace the library;
- if modified, provide modified source;
- do not integrate the library in a way that prevents replacement.

**Recommended actions:**

- distribute LibVLCSharp as separate DLLs (dynamic linking);
- do not modify the DLLs;
- include LGPL text and source link;
- provide a written offer/source archive;
- document how to replace the DLLs.

### 4.5 GPL/AGPL

The default build does not bundle GPL/AGPL components. The optional `-BundleVlc` build includes unmodified VLC/libVLC, which is GPL/LGPL; include VLC's `COPYING.txt`, `VLC-NOTICE.txt`, and source offer, and comply with all applicable obligations.

### 4.6 Public Domain (SQLite)

SQLite requires no attribution, but a notice is included for transparency.

---

## 5. COMPLIANCE ACTIONS REQUIRED BEFORE RELEASE

1. Include this document in the installer, application folder, and **About > Third-Party Notices**.
2. Include full license texts for MIT, Apache-2.0, PostgreSQL, LGPL-2.1, and the SQLite notice.
3. For LibVLCSharp, provide source access and DLL replacement mechanism.
4. For the optional bundled VLC build, include `vlc/COPYING.txt`, `vlc/VLC-NOTICE.txt`, and the VLC source offer; the default build does not bundle VLC.
5. Re-audit the dependency graph each release.
6. Ensure `artifacts/publish` does not contain unnecessary development/test packages.
7. Keep audit evidence (date, version, deps.json, hashes).
8. Review again if a new copyleft component is added.

---

## 6. OPEN SOURCE NOTE

AccessWatch is **not** open source. Using open-source components does not change AccessWatch’s status. AccessWatch source code remains closed and is not provided to users, except as required by third-party licenses or law.

---

## 7. CONTACT

CV Virtual / Virtualtech.id  
Email: support.accesswatch@gmail.com  
Website: https://virtualtech.id/

---

## ANNEX — LICENSE AUDIT CHECKLIST

- [ ] Inventory all runtime packages from `deps.json`.
- [ ] Match versions with `.nuspec`.
- [ ] Identify licenses and obligations.
- [ ] Check Apache NOTICE.
- [ ] Check LGPL source/replacement.
- [x] VLC/libVLC 3.0.24 is bundled in the release build with license, notice and source offer.
- [ ] Check for GPL/AGPL.
- [ ] Include license texts in the installer.
- [ ] Link notices in About.
- [ ] Retain audit evidence.
