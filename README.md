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

## Latest list — 2026-12-03 06:21 UTC

New packages created between 2026-12-03 05:22 UTC and 2026-12-03 06:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T06-21-29-138254Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 05:28:10 | [ICG.NetCore.Utilities.Email.AspNetCore](https://www.nuget.org/packages/ICG.NetCore.Utilities.Email.AspNetCore) | 10.1.1 | MitchelSellers,IowaComputerGu… | ASP.NET Core add-ons for ICG.NetCore.Utilities.Email, including a development-o… |
| 2026-12-03 05:28:11 | [ICG.NetCore.Utilities.Email.OutboxMcp](https://www.nuget.org/packages/ICG.NetCore.Utilities.Email.OutboxMcp) | 10.1.1 | MitchelSellers,IowaComputerGu… | A Model Context Protocol (MCP) server, installed as the dotnet tool icg-email-o… |
| 2026-12-03 05:28:11 | [ICG.NetCore.Utilities.Email.Testing](https://www.nuget.org/packages/ICG.NetCore.Utilities.Email.Testing) | 10.1.1 | MitchelSellers,IowaComputerGu… | Test helpers for ICG.NetCore.Utilities.Email: force Capture mode with an in-mem… |
| 2026-12-03 05:53:45 | [cs2vb](https://www.nuget.org/packages/cs2vb) | 6.0.0 | Cory Smith | Converts C# to Visual Basic in the terminal: folders, zips, projects and soluti… |
| 2026-12-03 06:11:33 | [UtilityVerse.Enum](https://www.nuget.org/packages/UtilityVerse.Enum) | 0.1.0 | Pritom Purkayasta | Enum to string conversion using source generation. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
