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

## Latest list — 2026-12-22 13:22 UTC

New packages created between 2026-12-22 12:20 UTC and 2026-12-22 13:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T13-22-38-044907Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 12:28:40 | [YS.Knife.Owner.Core](https://www.nuget.org/packages/YS.Knife.Owner.Core) | 0.0.151 | Pengbo Yang | Package Description |
| 2026-12-22 12:28:42 | [YS.Knife.Owner.Impl.LogicRoles](https://www.nuget.org/packages/YS.Knife.Owner.Impl.LogicRoles) | 0.0.151 | Pengbo Yang | Package Description |
| 2026-12-22 12:34:13 | [xyz.repoficialx.deneOS.dosu](https://www.nuget.org/packages/xyz.repoficialx.deneOS.dosu) | 0.5.1 | repoficialx | deneOS System Utilities library for deneOS app development |
| 2026-12-22 12:42:12 | [Net.Dispatcher](https://www.nuget.org/packages/Net.Dispatcher) | 0.1.0 | Net.Dispatcher contributors | A dispatcher for Blazor Server. Every Request gets its own DI scope, is authori… |
| 2026-12-22 12:54:51 | [ResulTus.Mapper.SourceGenerators](https://www.nuget.org/packages/ResulTus.Mapper.SourceGenerators) | 0.1.0 | ResulTus Contributors | ResulTus - High-performance Result Pattern library for .NET |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
