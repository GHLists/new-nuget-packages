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

## Latest list — 2026-12-14 06:20 UTC

New packages created between 2026-12-14 05:19 UTC and 2026-12-14 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T06-20-59-300771Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 05:22:01 | [HKW.SourceGeneratorUtils.Testing](https://www.nuget.org/packages/HKW.SourceGeneratorUtils.Testing) | 0.3.0 | HKW | Source-only testing helpers for HKW.SourceGeneratorUtils (compilation and Gener… |
| 2026-12-14 05:29:07 | [Fuaran.UI.MVU](https://www.nuget.org/packages/Fuaran.UI.MVU) | 0.117.0 | Andrew J. Willshire | Fuaran UI on the Fuaran.MVU runtime: a component whose view returns a Fuaran UI… |
| 2026-12-14 05:35:43 | [PivotForge.AspNetCore](https://www.nuget.org/packages/PivotForge.AspNetCore) | 1.0.0 | Alican | An interactive ASP.NET Core pivot table UI powered by PivotForge. Includes stat… |
| 2026-12-14 05:35:44 | [PivotForge.Core](https://www.nuget.org/packages/PivotForge.Core) | 1.0.0 | Alican | A fast, dependency-light pivot table engine for .NET. Build pivot results from… |
| 2026-12-14 05:51:00 | [Sekiban.Dcb.WasmRuntime](https://www.nuget.org/packages/Sekiban.Dcb.WasmRuntime) | 1.0.0 | J-Tech Japan, Inc. | Sekiban DCB WASM runtime core abstractions and common types |
| 2026-12-14 05:51:00 | [Sekiban.Dcb.WasmRuntime.Aspire](https://www.nuget.org/packages/Sekiban.Dcb.WasmRuntime.Aspire) | 1.0.0 | J-Tech Japan, Inc. | Aspire AppHost hosting extension for the public Sekiban WASM Runtime container:… |
| 2026-12-14 05:51:00 | [Sekiban.Dcb.WasmRuntime.Remote](https://www.nuget.org/packages/Sekiban.Dcb.WasmRuntime.Remote) | 1.0.0 | J-Tech Japan, Inc. | Sekiban DCB WASM runtime remote HTTP runner client |
| 2026-12-14 05:51:00 | [Sekiban.Dcb.WasmRuntime.Wasmtime](https://www.nuget.org/packages/Sekiban.Dcb.WasmRuntime.Wasmtime) | 1.0.0 | J-Tech Japan, Inc. | Sekiban DCB WASM runtime Wasmtime in-process host |
| 2026-12-14 05:52:54 | [OimMedia.Native](https://www.nuget.org/packages/OimMedia.Native) | 0.2.3 | Xue Studios LLC | Pure-native CPU renderer for signed, multilingual .oim.png interactive images (… |
| 2026-12-14 05:56:07 | [AwAUI.Router](https://www.nuget.org/packages/AwAUI.Router) | 0.2.13 | AwAUI | Full-featured navigation and routing framework for AwAUI supporting both declar… |
| 2026-12-14 06:10:37 | [RecursiveAI.OneApp.Core](https://www.nuget.org/packages/RecursiveAI.OneApp.Core) | 1.8.0 | Recursive AI, LLC | The building blocks an app needs beside its screens: a router with a back stack… |
| 2026-12-14 06:10:38 | [RecursiveAI.OneApp.Pdf](https://www.nuget.org/packages/RecursiveAI.OneApp.Pdf) | 1.8.0 | Recursive AI, LLC | Shows PDF documents in OneApp's iframe, object and embed elements, drawn by One… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
