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

## Latest list — 2026-12-07 08:20 UTC

New packages created between 2026-12-07 07:22 UTC and 2026-12-07 08:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T08-20-15-781332Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 07:36:42 | [SuperCli.PluginSdk](https://www.nuget.org/packages/SuperCli.PluginSdk) | 0.2.0 | SuperCli | Build and publish Native AOT command plugins for SuperCli hosts. |
| 2026-12-07 07:36:49 | [SimpleCAD](https://www.nuget.org/packages/SimpleCAD) | 1.0.0 | SimpleCAD | Package Description |
| 2026-12-07 07:53:25 | [ProgrammerCpp.Windows.Cpp20](https://www.nuget.org/packages/ProgrammerCpp.Windows.Cpp20) | 1.0.0 | ProgrammerCpp | A modern C++20 header-only library for Windows API development by ProgrammerCpp… |
| 2026-12-07 08:08:31 | [AgentHub.Shared.TenantGuard.EntityFrameworkCore](https://www.nuget.org/packages/AgentHub.Shared.TenantGuard.EntityFrameworkCore) | 1.0.0 | AgentHub.Shared.TenantGuard.E… | Package Description |
| 2026-12-07 08:09:07 | [Chetah.Sqlite](https://www.nuget.org/packages/Chetah.Sqlite) | 0.1.0 | th3akii | SQLite provider for Chetah, a schema-first .NET ORM: typed query builders, gene… |
| 2026-12-07 08:09:08 | [Chetah.Cli](https://www.nuget.org/packages/Chetah.Cli) | 0.1.0 | th3akii | The chetah .NET tool: schema migrations (diff, apply, repair), typed C# model g… |
| 2026-12-07 08:09:09 | [Chetah.Postgres](https://www.nuget.org/packages/Chetah.Postgres) | 0.1.0 | th3akii | PostgreSQL provider for Chetah, a schema-first .NET ORM: typed query builders,… |
| 2026-12-07 08:09:10 | [Chetah.Core](https://www.nuget.org/packages/Chetah.Core) | 0.1.0 | th3akii | Chetah core: the provider-independent query builders, SQL compiler, schema mode… |
| 2026-12-07 08:10:30 | [Elastic.Transport.Extensions.Http](https://www.nuget.org/packages/Elastic.Transport.Extensions.Http) | 2.0.0 | Elastic and contributors | Sends Elastic.Transport requests through IHttpClientFactory: the named client's… |
| 2026-12-07 08:10:31 | [Elastic.Transport.Extensions.DependencyInjection](https://www.nuget.org/packages/Elastic.Transport.Extensions.DependencyInjection) | 2.0.0 | Elastic and contributors | Registers Elastic.Transport with Microsoft.Extensions.DependencyInjection: a si… |
| 2026-12-07 08:11:31 | [AgentHub.Shared.TenantGuard.Ots](https://www.nuget.org/packages/AgentHub.Shared.TenantGuard.Ots) | 0.0.1 | AgentHub.Shared.TenantGuard.O… | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
