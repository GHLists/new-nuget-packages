# New NuGet packages

Hourly lists of packages newly created on
[nuget.org](https://www.nuget.org/), built from the [v3 catalog](
https://api.nuget.org/v3/catalog0/index.json) of every package operation
nuget.org publishes. Each package touched in the window is checked against
its registration index, whose earliest `published` timestamp decides whether
the package was created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-nuget-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-20 22:21 UTC

New packages created between 2026-12-20 21:19 UTC and 2026-12-20 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T22-21-16-506253Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 21:20:18 | [nullb.CatLib](https://www.nuget.org/packages/nullb.CatLib) | 1.0.0 | nullb | A tiny library with a cat: meow, feed and purr. |
| 2026-12-20 21:20:21 | [ScuroGuardiano.ChrootFileProvider.AspNetCore](https://www.nuget.org/packages/ScuroGuardiano.ChrootFileProvider.AspNetCore) | 0.1.2 | ScuroGuardiano | Linux-only file provider using openat2 syscall to imitate chroot-like path reso… |
| 2026-12-20 21:20:22 | [ScuroGuardiano.ChrootFileProvider](https://www.nuget.org/packages/ScuroGuardiano.ChrootFileProvider) | 0.1.2 | ScuroGuardiano | Linux-only file provider using openat2 syscall to imitate chroot-like path reso… |
| 2026-12-20 21:21:40 | [MasonLab.Vault.Database.Npgsql](https://www.nuget.org/packages/MasonLab.Vault.Database.Npgsql) | 0.1.0 | MasonLab | Npgsql provider for MasonLab.Vault.Database: rotating PostgreSQL credentials fr… |
| 2026-12-20 21:21:41 | [MasonLab.Vault.Database](https://www.nuget.org/packages/MasonLab.Vault.Database) | 0.1.0 | MasonLab | Rotating database credentials from the HashiCorp Vault or OpenBao database secr… |
| 2026-12-20 21:21:41 | [MasonLab.Vault.Database.SqlClient](https://www.nuget.org/packages/MasonLab.Vault.Database.SqlClient) | 0.1.0 | MasonLab | Microsoft.Data.SqlClient provider for MasonLab.Vault.Database: rotating SQL Ser… |
| 2026-12-20 21:21:41 | [MasonLab.Vault.Database.Oracle](https://www.nuget.org/packages/MasonLab.Vault.Database.Oracle) | 0.1.0 | MasonLab | Oracle.ManagedDataAccess.Core provider for MasonLab.Vault.Database: rotating Or… |
| 2026-12-20 21:21:42 | [MasonLab.Vault.Database.EntityFrameworkCore](https://www.nuget.org/packages/MasonLab.Vault.Database.EntityFrameworkCore) | 0.1.0 | MasonLab | EF Core integration for MasonLab.Vault.Database: a connection interceptor that… |
| 2026-12-20 21:21:42 | [MasonLab.Vault.Database.MySqlConnector](https://www.nuget.org/packages/MasonLab.Vault.Database.MySqlConnector) | 0.1.0 | MasonLab | MySqlConnector provider for MasonLab.Vault.Database: rotating MySQL and MariaDB… |
| 2026-12-20 21:25:01 | [Vulthil.Varig.Messaging](https://www.nuget.org/packages/Vulthil.Varig.Messaging) | 1.0.0 | Vulthil | Varig durable workflows on the Vulthil.Messaging bus. The messages a workflow s… |
| 2026-12-20 21:25:02 | [Vulthil.Varig](https://www.nuget.org/packages/Vulthil.Varig) | 1.0.0 | Vulthil | Varig durable workflows for Vulthil.SharedKernel applications. A command handle… |
| 2026-12-20 21:42:13 | [NkkinSoft.Sqlite.Native.Tuned](https://www.nuget.org/packages/NkkinSoft.Sqlite.Native.Tuned) | 3.55.0 | NkkinSoft | Faster native SQLite (e_sqlite3) for NkkinSqlite: built from the official amalg… |
| 2026-12-20 22:08:33 | [DylansTechStack.Pro.Storage.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Storage.DataLoaders) | 0.44.0 | Dylan Snel | GreenDonut DataLoaders over Storage's service: stored files by id, the file in… |
| 2026-12-20 22:11:49 | [FazApps.Versioning](https://www.nuget.org/packages/FazApps.Versioning) | 1.0.0 | Joachim Chrapek | A small SemanticVersion value type with parsing and comparison operators. |
| 2026-12-20 22:11:49 | [FazApps.Logging](https://www.nuget.org/packages/FazApps.Logging) | 1.0.0 | Joachim Chrapek | Serilog bootstrap and generic-host wiring, plus CallerMemberName-based ILogger… |
| 2026-12-20 22:11:50 | [FazApps.Utilities](https://www.nuget.org/packages/FazApps.Utilities) | 1.0.0 | Joachim Chrapek | Small general-purpose helpers; currently a URL path combiner. |
| 2026-12-20 22:11:51 | [FazApps.Json](https://www.nuget.org/packages/FazApps.Json) | 1.0.0 | Joachim Chrapek | Deep merge and diff helpers for System.Text.Json JsonNode trees, plus a small c… |
| 2026-12-20 22:11:57 | [FazApps.Result](https://www.nuget.org/packages/FazApps.Result) | 1.0.0 | Joachim Chrapek | Yet another Result pattern implementation, with a non-generic Result and a gene… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
