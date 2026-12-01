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

## Latest list — 2026-12-01 08:22 UTC

New packages created between 2026-12-01 07:19 UTC and 2026-12-01 08:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T08-22-09-113258Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 07:43:16 | [SharpMUSH.Plugins.Scene.Abstractions](https://www.nuget.org/packages/SharpMUSH.Plugins.Scene.Abstractions) | 1.0.0 | SharpMUSH.Plugins.Scene.Abstr… | Interfaces and models of the SharpMUSH Scene System, for plugins that build on… |
| 2026-12-01 07:43:17 | [SharpMUSH.Plugins.World.Abstractions](https://www.nuget.org/packages/SharpMUSH.Plugins.World.Abstractions) | 1.0.0 | SharpMUSH.Plugins.World.Abstr… | Read access to the SharpMUSH World plugin's stored maps, for plugins that build… |
| 2026-12-01 07:43:18 | [SharpMUSH.Plugins.Discord.Abstractions](https://www.nuget.org/packages/SharpMUSH.Plugins.Discord.Abstractions) | 1.0.0 | SharpMUSH.Plugins.Discord.Abs… | Interfaces of the SharpMUSH Discord plugin: its bot's gateway client, members'… |
| 2026-12-01 08:01:29 | [SharpPersistence.Migrator.Oracle](https://www.nuget.org/packages/SharpPersistence.Migrator.Oracle) | 1.0.0 | Md. Redwan Hossain | Oracle dialect, DDL generator, and compatibility options for SharpPersistence.M… |
| 2026-12-01 08:01:31 | [SharpPersistence.Migrator.PostgreSql](https://www.nuget.org/packages/SharpPersistence.Migrator.PostgreSql) | 1.0.0 | Md. Redwan Hossain | PostgreSQL dialect, DDL generator, and fluent schema extensions for SharpPersis… |
| 2026-12-01 08:01:32 | [SharpPersistence.Migrator](https://www.nuget.org/packages/SharpPersistence.Migrator) | 1.0.0 | Md. Redwan Hossain | Core reflection-based, DI-first schema diffing and C#-first database migration… |
| 2026-12-01 08:01:33 | [SharpPersistence.Migrator.EfCore.Oracle](https://www.nuget.org/packages/SharpPersistence.Migrator.EfCore.Oracle) | 10.0.0 | Md. Redwan Hossain | Oracle EF Core runtime model bridge for SharpPersistence.Migrator. |
| 2026-12-01 08:01:34 | [SharpPersistence.Migrator.EfCore.PostgreSql](https://www.nuget.org/packages/SharpPersistence.Migrator.EfCore.PostgreSql) | 11.0.0 | Md. Redwan Hossain | PostgreSQL EF Core runtime model bridge for SharpPersistence.Migrator. |
| 2026-12-01 08:01:35 | [SharpPersistence.Migrator.EfCore](https://www.nuget.org/packages/SharpPersistence.Migrator.EfCore) | 11.0.0 | Md. Redwan Hossain | EF Core runtime model bridge and ValueConverter extensions for SharpPersistence… |
| 2026-12-01 08:01:37 | [SharpPersistence.Migrator.Cli](https://www.nuget.org/packages/SharpPersistence.Migrator.Cli) | 1.0.0 | Md. Redwan Hossain | CLI tool (db-migrator) for SharpPersistence.Migrator schema diffing, idempotent… |
| 2026-12-01 08:11:35 | [Boiledgas.Pdf-Cloud](https://www.nuget.org/packages/Boiledgas.Pdf-Cloud) | 26.10.0 | Boiledgas | New version of Aspose.PDF Cloud is a REST API for creating and editing PDF file… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
