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

## Latest list — 2026-12-31 01:22 UTC

New packages created between 2026-12-31 00:21 UTC and 2026-12-31 01:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T01-22-09-328372Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 00:24:11 | [Admclamb.PostgresMigrator](https://www.nuget.org/packages/Admclamb.PostgresMigrator) | 1.0.0 | admclamb | Command line for migrating and seeding a Postgres database from embedded SQL sc… |
| 2026-12-31 00:40:21 | [CronScheduler.Dashboard](https://www.nuget.org/packages/CronScheduler.Dashboard) | 5.1.0 | kdcllc | A jobs dashboard for CronScheduler: an embedded web UI and JSON API for ASP.NET… |
| 2026-12-31 00:40:22 | [CronScheduler.Mcp](https://www.nuget.org/packages/CronScheduler.Mcp) | 5.1.0 | kdcllc | A Model Context Protocol (MCP) server for CronScheduler: tools that let AI agen… |
| 2026-12-31 00:40:50 | [WebSpark.Barcode](https://www.nuget.org/packages/WebSpark.Barcode) | 5.8.0 | Mark Hazleton,Make Bold Solut… | Generate barcodes and QR codes as SVG and PNG with validated inputs, automatic… |
| 2026-12-31 00:42:41 | [EmailValidation.Sdk.FSharp](https://www.nuget.org/packages/EmailValidation.Sdk.FSharp) | 1.0.0 | email-validation.org | Official F# client for the email-validation.org email validation API: validate… |
| 2026-12-31 00:43:48 | [Sevencat.AwauiAio](https://www.nuget.org/packages/Sevencat.AwauiAio) | 0.1.0 | Sevencat | AwAUI.Desktop.App 0.4.0 的 Windows x64 单 DLL 运行时：合并全部 AwAUI.* 托管依赖，无其他 NuGet 运行时… |
| 2026-12-31 00:44:53 | [Credfeto.DotNet.Repo.Formatter.any](https://www.nuget.org/packages/Credfeto.DotNet.Repo.Formatter.any) | 1.5.54.4963-missing… | Mark Ridgwell | Dotnet C# source and project formatter tool |
| 2026-12-31 00:45:00 | [Credfeto.DotNet.Repo.Tools.Cmd.any](https://www.nuget.org/packages/Credfeto.DotNet.Repo.Tools.Cmd.any) | 1.5.54.4963-missing… | Mark Ridgwell | Dotnet Repository Update tools |
| 2026-12-31 01:03:42 | [Looah](https://www.nuget.org/packages/Looah) | 0.1.0 | Sean McCarthy | Lua 5.1 with LuaJIT's extensions for .NET: a fast interpreter, a sandboxed stan… |
| 2026-12-31 01:03:42 | [Looah.IlTier](https://www.nuget.org/packages/Looah.IlTier) | 0.1.0 | Sean McCarthy | The optional runtime compiler of Looah: turns Lua functions that run often into… |
| 2026-12-31 01:11:21 | [AmbesaSql.Client](https://www.nuget.org/packages/AmbesaSql.Client) | 1.0.0 | Sergi Ortiz Gómez | The .NET client of AmbesaSQL® Server, the SQL database that returns complete ob… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
