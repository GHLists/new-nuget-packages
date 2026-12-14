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

## Latest list — 2026-12-14 21:22 UTC

New packages created between 2026-12-14 20:22 UTC and 2026-12-14 21:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T21-22-27-16067Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 20:23:33 | [EgonsoftHU.Extensions.DependencyInjection.Autofac.Serilog](https://www.nuget.org/packages/EgonsoftHU.Extensions.DependencyInjection.Autofac.Serilog) | 11.9.0 | Gabor Csizmadia | A dependency module (derived from Autofac.Module) that enables injecting a cont… |
| 2026-12-14 20:28:40 | [JasperFx.DynamicLinq](https://www.nuget.org/packages/JasperFx.DynamicLinq) | 3.25.0 | Jeremy D. Miller,Jaedyn Tonee | The Dynamic LINQ engine for the Critter Stack, built on System.Linq.Dynamic.Cor… |
| 2026-12-14 20:36:31 | [SpryCad.Templates](https://www.nuget.org/packages/SpryCad.Templates) | 0.1.0 | SpryCAD | Project templates for SpryCAD add-ins. dotnet new spryaddin makes an add-in tha… |
| 2026-12-14 20:39:30 | [Coflnet.Mailer.Client](https://www.nuget.org/packages/Coflnet.Mailer.Client) | 0.1.0 | Coflnet | Client for sending and tracking transactional email with Coflnet Mailer |
| 2026-12-14 20:50:40 | [DotCharm.Lipgloss](https://www.nuget.org/packages/DotCharm.Lipgloss) | 1.0.0 | Applied Inference Lab | A .NET 11 feature-for-feature port of Charmbracelet's Lipgloss v2: declarative… |
| 2026-12-14 21:05:48 | [Onisha](https://www.nuget.org/packages/Onisha) | 0.1.0 | Sebastien Ros | High-performance Oniguruma 6.9.10 regular expression engine for .NET (netstanda… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
