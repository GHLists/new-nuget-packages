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

## Latest list — 2026-12-30 04:22 UTC

New packages created between 2026-12-30 03:20 UTC and 2026-12-30 04:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T04-22-46-365831Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 03:23:14 | [CanadaBorderRoads.Mcp](https://www.nuget.org/packages/CanadaBorderRoads.Mcp) | 1.0.0 | Alexandre Konioukhov | MCP server that gives AI apps current Canada-US border waits, and road conditio… |
| 2026-12-30 03:41:47 | [Pcr.Tceab96ga](https://www.nuget.org/packages/Pcr.Tceab96ga) | 1.6.0 | XieWensheng | 这是博日热循环仪的驱动。 |
| 2026-12-30 04:00:07 | [Guards.Core](https://www.nuget.org/packages/Guards.Core) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:08 | [Guards.Sdk](https://www.nuget.org/packages/Guards.Sdk) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:08 | [Mcp.Guardrails](https://www.nuget.org/packages/Mcp.Guardrails) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:09 | [Guards.Md](https://www.nuget.org/packages/Guards.Md) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:09 | [Guardrails.Md](https://www.nuget.org/packages/Guardrails.Md) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:10 | [Guardrails.Sdk](https://www.nuget.org/packages/Guardrails.Sdk) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:10 | [GuardsMd](https://www.nuget.org/packages/GuardsMd) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:11 | [GuardrailsMd](https://www.nuget.org/packages/GuardrailsMd) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:11 | [Guardrails.Core](https://www.nuget.org/packages/Guardrails.Core) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:00:12 | [Mcp.Guards](https://www.nuget.org/packages/Mcp.Guards) | 1.3.1 | Framers Lab, Inc. | Zero-dependency .NET 8 policy parser, monotonic inheritance, deny_paths glob ma… |
| 2026-12-30 04:05:25 | [PqcLibrary](https://www.nuget.org/packages/PqcLibrary) | 1.0.0 | Guna | A 100% from-scratch, pure C# Post-Quantum Cryptography (PQC) library implementi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
