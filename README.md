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

## Latest list — 2026-11-29 15:21 UTC

New packages created between 2026-11-29 14:21 UTC and 2026-11-29 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T15-21-09-798288Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 14:34:34 | [Bevel](https://www.nuget.org/packages/Bevel) | 0.2.0 | Khalid Abuhakmeh | Static site generation for ASP.NET Core with Razor components and build-time ty… |
| 2026-11-29 14:37:04 | [Celly.Json.Query](https://www.nuget.org/packages/Celly.Json.Query) | 1.1.0 | Brad Westness | Zero-dependency CEL-to-database query translator: translates Celly ASTs into pa… |
| 2026-11-29 14:40:45 | [Typesense.Aspire.Client](https://www.nuget.org/packages/Typesense.Aspire.Client) | 0.1.0 | PENGUIN | Aspire-style Typesense client integration for any .NET application: resilient,… |
| 2026-11-29 14:40:46 | [Typesense.Aspire.Simulation](https://www.nuget.org/packages/Typesense.Aspire.Simulation) | 0.1.0 | PENGUIN | Zero-infrastructure in-memory simulation of Typesense with Typesense-compatible… |
| 2026-11-29 14:48:17 | [Gs1Barcodes.Net](https://www.nuget.org/packages/Gs1Barcodes.Net) | 1.0.1 | Israel Iyonsi | Correct, zero-dependency parser and builder for GS1 Application Identifier (AI)… |
| 2026-11-29 14:58:29 | [Bevel.Templates](https://www.nuget.org/packages/Bevel.Templates) | 0.2.0 | Khalid Abuhakmeh | Starter templates for Bevel: dotnet new bevel (minimal site) and dotnet new bev… |
| 2026-11-29 15:05:02 | [Sunmeat.Prism](https://www.nuget.org/packages/Sunmeat.Prism) | 1.0.0 | Олександр Загоруйко | One object. Any format. Serialization for Prism Binary, JSON, XML, YAML, TOML,… |
| 2026-11-29 15:13:13 | [Proxar.Abstractions](https://www.nuget.org/packages/Proxar.Abstractions) | 0.0.1 | Proxar | Package Description |
| 2026-11-29 15:15:56 | [DeverLabs.MongoMigrator](https://www.nuget.org/packages/DeverLabs.MongoMigrator) | 1.1.0 | Dever Labs | A simple, production-ready MongoDB migration library for .NET. Manage database… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
