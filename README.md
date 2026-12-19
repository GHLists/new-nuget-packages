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

## Latest list — 2026-12-19 17:20 UTC

New packages created between 2026-12-19 16:19 UTC and 2026-12-19 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T17-20-27-036598Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 16:19:59 | [TSharpVision.DialogDesigner](https://www.nuget.org/packages/TSharpVision.DialogDesigner) | 1.5.0 | Lubomir Klimes | TSharpVision DialogDesigner (svdlgdsn): a text-mode visual designer for .trc re… |
| 2026-12-19 16:31:48 | [Mihosoft.Vmf.Generation](https://www.nuget.org/packages/Mihosoft.Vmf.Generation) | 0.6.0 | Michael Hoffer | MSBuild integration for C# model libraries generated from VMF Java declarations. |
| 2026-12-19 16:32:26 | [Paymenta.Common.ContactGuard](https://www.nuget.org/packages/Paymenta.Common.ContactGuard) | 1.0.0 | Paymenta | Service-to-service client for Paymenta ContactGuard email and phone validation. |
| 2026-12-19 16:39:09 | [Mihosoft.Vmf.Sync](https://www.nuget.org/packages/Mihosoft.Vmf.Sync) | 0.6.0 | Michael Hoffer | Preview API for local model synchronization and journal sessions in VMF. Pin th… |
| 2026-12-19 16:39:12 | [NMyVision.Signals.Controls](https://www.nuget.org/packages/NMyVision.Signals.Controls) | 0.8.1-pre | NMyVision | Reactive LINQPad UI controls (Row/Stack/Grid/El/Button/inputs/svg) and the top-… |
| 2026-12-19 16:39:12 | [NMyVision.Controls](https://www.nuget.org/packages/NMyVision.Controls) | 0.8.1-pre | NMyVision | LINQPad control factories (HTML, SVG, table, layout), attributes and mixed cont… |
| 2026-12-19 16:39:13 | [NMyVision.Signals](https://www.nuget.org/packages/NMyVision.Signals) | 0.8.1-pre | NMyVision | Reactive signal primitives and collections for LINQPad and general .NET usage. |
| 2026-12-19 16:39:39 | [LadybugDB.Native.win-arm64](https://www.nuget.org/packages/LadybugDB.Native.win-arm64) | 0.23.1 | LadybugDB | Native Ladybug engine library for win-arm64. Companion runtime payload for the… |
| 2026-12-19 16:56:13 | [C-Sharp-V.AdptPattern-Debug](https://www.nuget.org/packages/C-Sharp-V.AdptPattern-Debug) | 1.0.0 | David Le Bansais | Pattern Library of the C#V Assembly Documentation Parser Tool. |
| 2026-12-19 16:56:15 | [C-Sharp-V.AdptPattern](https://www.nuget.org/packages/C-Sharp-V.AdptPattern) | 1.0.0 | David Le Bansais | Pattern Library of the C#V Assembly Documentation Parser Tool. |
| 2026-12-19 16:57:47 | [Oakrey.Microchip.Mcp2210.Device](https://www.nuget.org/packages/Oakrey.Microchip.Mcp2210.Device) | 4.0.0 | Oakrey | Object-oriented access to SPI peripherals through a Microchip MCP2210 USB bridg… |
| 2026-12-19 16:57:56 | [Oakrey.Microchip.Mcp2221.Device](https://www.nuget.org/packages/Oakrey.Microchip.Mcp2221.Device) | 4.0.0 | Oakrey | Object-oriented access to I2C peripherals through a Microchip MCP2221 USB bridg… |
| 2026-12-19 17:02:15 | [Scrubkit.Exporters.ShreePdf](https://www.nuget.org/packages/Scrubkit.Exporters.ShreePdf) | 2.8.0 | jjopensoftworks-blip | Exports Scrubkit FileRecord tables, single documents, and RAG Chunks directly i… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
