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

## Latest list — 2026-12-02 00:20 UTC

New packages created between 2026-12-01 23:21 UTC and 2026-12-02 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T00-20-01-665641Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 23:21:34 | [TMS.Maps.Wpf.Trial](https://www.nuget.org/packages/TMS.Maps.Wpf.Trial) | 1.0.0 | TMS Software | TMS.NET Maps for WPF (trial edition). One package containing the TMS.NET Maps W… |
| 2026-12-01 23:21:37 | [TMS.Maps.WinForms.Trial](https://www.nuget.org/packages/TMS.Maps.WinForms.Trial) | 1.0.0 | TMS Software | TMS.NET Maps for Windows Forms (trial edition). One package containing the TMS.… |
| 2026-12-01 23:21:45 | [TMS.Maps.Blazor.Trial](https://www.nuget.org/packages/TMS.Maps.Blazor.Trial) | 1.0.0 | TMS Software | TMS.NET Maps for Blazor (trial edition). One package containing the TMS.NET Map… |
| 2026-12-01 23:21:49 | [TMS.Maps.Maui.Trial](https://www.nuget.org/packages/TMS.Maps.Maui.Trial) | 1.0.0 | TMS Software | TMS.NET Maps for .NET MAUI (trial edition; Android, iOS, Mac Catalyst and Windo… |
| 2026-12-01 23:30:59 | [SqlGuardLlm.SemanticKernel](https://www.nuget.org/packages/SqlGuardLlm.SemanticKernel) | 1.0.0 | jmmana | Semantic Kernel function invocation filter that checks the SQL a model sends to… |
| 2026-12-01 23:31:04 | [SqlGuardLlm](https://www.nuget.org/packages/SqlGuardLlm) | 1.0.0 | jmmana | Official .NET client for sqlguardllm, a SQL firewall for LLM apps. Runs the emb… |
| 2026-12-01 23:31:04 | [SqlGuardLlm.EntityFrameworkCore](https://www.nuget.org/packages/SqlGuardLlm.EntityFrameworkCore) | 1.0.0 | jmmana | EF Core DbCommandInterceptor that sends raw SQL (FromSql, SqlQuery, ExecuteSql)… |
| 2026-12-01 23:31:05 | [SqlGuardLlm.Extensions](https://www.nuget.org/packages/SqlGuardLlm.Extensions) | 1.0.0 | jmmana | sqlguardllm for the .NET stack: AddSqlGuard for dependency injection, ADO.NET a… |
| 2026-12-01 23:56:27 | [TervForge.HtmlRenderer.Avalonia](https://www.nuget.org/packages/TervForge.HtmlRenderer.Avalonia) | 0.11.2 | TervForge | Avalonia controls for rendering HTML and CSS with the Avalonia Skia compositor. |
| 2026-12-02 00:01:02 | [KatziFramework](https://www.nuget.org/packages/KatziFramework) | 3.0.1 | AaronoLW | A fork of the SmashFramework with better integration into the *Katzi ecosystem* |
| 2026-12-02 00:01:34 | [AspNetDebugDashboard.Aspire](https://www.nuget.org/packages/AspNetDebugDashboard.Aspire) | 1.0.0 | Elad Sertshuk | Adds a Debug dashboard link to a resource in the .NET Aspire dashboard. One cal… |
| 2026-12-02 00:01:44 | [PangoLease.CrowCast](https://www.nuget.org/packages/PangoLease.CrowCast) | 1.0.3 | Elysium Coding | Advisory CrowCast lifecycle broadcasts for PangoLease providers. |
| 2026-12-02 00:02:09 | [PangoLease.Postgres](https://www.nuget.org/packages/PangoLease.Postgres) | 1.0.3 | Elysium Coding | PostgreSQL-backed distributed leases for PangoLease. |
| 2026-12-02 00:04:46 | [Maat.Core](https://www.nuget.org/packages/Maat.Core) | 0.1.0 | TOTVS | Núcleo da Maat: Result (Either), erros estruturados, API fluente Contract.For,… |
| 2026-12-02 00:07:30 | [Castaway](https://www.nuget.org/packages/Castaway) | 0.1.0 | FreeReins Software | Writes object-mapping code at compile time. Put [MapsTo(typeof(Target))] on a c… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
