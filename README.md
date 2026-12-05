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

## Latest list — 2026-12-05 17:20 UTC

New packages created between 2026-12-05 16:22 UTC and 2026-12-05 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T17-20-43-537163Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 16:35:50 | [Zardakus.Amber](https://www.nuget.org/packages/Zardakus.Amber) | 0.1.0 | Zardakus | Generates characterization tests (xUnit) for legacy C# code with an LLM. Only t… |
| 2026-12-05 16:57:16 | [OpenERPBuilderKit.Templates](https://www.nuget.org/packages/OpenERPBuilderKit.Templates) | 1.0.0 | OpenERPBuilderKit Contributors | A production-oriented .NET 10 Modular Monolith ERP and CRM starter kit template… |
| 2026-12-05 17:03:05 | [StellarWorks](https://www.nuget.org/packages/StellarWorks) | 1.0.0 | StriderDev | The StellarWorks API and runtime for StellarDrive gameplay, content, multiplaye… |
| 2026-12-05 17:03:28 | [XamlHostingKit.Static](https://www.nuget.org/packages/XamlHostingKit.Static) | 0.2.0 | COMplicated,Ahmed605,Dongle,G… | System XAML hosting library for Desktop apps with smooth resizing, backwards co… |
| 2026-12-05 17:05:59 | [XamlHostingKit.Static.DynCRT](https://www.nuget.org/packages/XamlHostingKit.Static.DynCRT) | 0.2.0 | COMplicated,Ahmed605,Dongle,G… | System XAML hosting library for Desktop apps with smooth resizing, backwards co… |
| 2026-12-05 17:10:59 | [G4.CORE.Database](https://www.nuget.org/packages/G4.CORE.Database) | 26.1.0 | glauber.maximiano@gmail.com | Repositório PostgreSQL para banco único e multi-tenant. Outros SGBDs entram com… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
