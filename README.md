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

## Latest list — 2026-12-22 18:21 UTC

New packages created between 2026-12-22 17:22 UTC and 2026-12-22 18:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T18-21-40-202105Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 17:24:20 | [TerraScale.Apps.UIKit](https://www.nuget.org/packages/TerraScale.Apps.UIKit) | 0.2.0 | TerraScale | Portable reactive UI primitives for TerraScale apps on NetWasm.UI: keyed reacti… |
| 2026-12-22 17:24:25 | [TerraScale.Cli](https://www.nuget.org/packages/TerraScale.Cli) | 0.2.0 | TerraScale | Use ts on .NET 11 to build and deploy C# WebAssembly apps, manage schemas, gene… |
| 2026-12-22 17:35:57 | [Ab3d.DXEngine.IfcLite](https://www.nuget.org/packages/Ab3d.DXEngine.IfcLite) | 8.1.9851 | AB4D | Ab3d.DXEngine.IfcLite library can import BIM 3D objects from ifc files and use… |
| 2026-12-22 17:45:43 | [PaymentProviders.Api.BitPay](https://www.nuget.org/packages/PaymentProviders.Api.BitPay) | 1.0.0 | Roman Lytvyn | .NET client for the BitPay API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
