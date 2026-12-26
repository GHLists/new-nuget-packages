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

## Latest list — 2026-12-26 09:19 UTC

New packages created between 2026-12-26 08:22 UTC and 2026-12-26 09:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T09-19-31-624259Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 08:23:42 | [FSharp.Gui.Review](https://www.nuget.org/packages/FSharp.Gui.Review) | 0.2.3-preview | The fsharp-wasm contributors | Comments on a text in the widget toolkit: a comment tree under the headings, a… |
| 2026-12-26 08:23:43 | [FSharp.Gui.Document](https://www.nuget.org/packages/FSharp.Gui.Document) | 0.2.3-preview | The fsharp-wasm contributors | A document view for the widget toolkit: any document of FSharp.Wasm.Info set on… |
| 2026-12-26 08:23:43 | [FSharp.Gui.Accounts](https://www.nuget.org/packages/FSharp.Gui.Accounts) | 0.2.3-preview | The fsharp-wasm contributors | Sign-in and account forms, the card of a space and its code, the list of people… |
| 2026-12-26 08:23:44 | [FSharp.Gui.Qr](https://www.nuget.org/packages/FSharp.Gui.Qr) | 0.2.3-preview | The fsharp-wasm contributors | A QR code as a widget of the toolkit. Runs under .NET and as WebAssembly GC. |
| 2026-12-26 08:28:19 | [Ukku.Runtime](https://www.nuget.org/packages/Ukku.Runtime) | 0.2.0 | ukku | ukku Runtime SDK for server applications |
| 2026-12-26 08:28:20 | [Ukku.Control](https://www.nuget.org/packages/Ukku.Control) | 0.2.0 | ukku | ukku Control SDK for server applications |
| 2026-12-26 08:36:50 | [Gufel.QrRender.Models](https://www.nuget.org/packages/Gufel.QrRender.Models) | 2.0.2 | mahdiit | Shared QR rendering options, models and storage interfaces for Gufel.QrRender. |
| 2026-12-26 08:42:34 | [RowDelta](https://www.nuget.org/packages/RowDelta) | 0.2.2 | Henry Ho | SIMD-accelerated lossless and bounded-error RGB24 compression. |
| 2026-12-26 08:45:30 | [ChargeMaster.NET](https://www.nuget.org/packages/ChargeMaster.NET) | 0.1.0 | EECSB | C# USB HID driver for Turnigy Accucel-6, SkyRC B6 Mini, B6AC V2 and Voltcraft U… |
| 2026-12-26 08:48:30 | [PacDessert1436.GSharpWinFormsTemplate](https://www.nuget.org/packages/PacDessert1436.GSharpWinFormsTemplate) | 1.0.0 | Pac-Dessert1436 | A lightweight G# WinForms template for quickly spinning up new Windows Forms pr… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
