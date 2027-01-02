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

## Latest list — 2027-01-02 15:23 UTC

New packages created between 2027-01-02 14:22 UTC and 2027-01-02 15:23 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T15-23-10-015872Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 14:26:28 | [Switchyard.Desktop.osx-arm64](https://www.nuget.org/packages/Switchyard.Desktop.osx-arm64) | 0.1.0 | Pekka Ylenius | Desktop app for Switchyard: the local gateways of all your projects in one wind… |
| 2027-01-02 14:26:32 | [Switchyard.Desktop.osx-x64](https://www.nuget.org/packages/Switchyard.Desktop.osx-x64) | 0.1.0 | Pekka Ylenius | Desktop app for Switchyard: the local gateways of all your projects in one wind… |
| 2027-01-02 14:26:36 | [Switchyard.Desktop.win-arm64](https://www.nuget.org/packages/Switchyard.Desktop.win-arm64) | 0.1.0 | Pekka Ylenius | Desktop app for Switchyard: the local gateways of all your projects in one wind… |
| 2027-01-02 14:26:40 | [Switchyard.Desktop.win-x64](https://www.nuget.org/packages/Switchyard.Desktop.win-x64) | 0.1.0 | Pekka Ylenius | Desktop app for Switchyard: the local gateways of all your projects in one wind… |
| 2027-01-02 14:26:41 | [Switchyard.Desktop](https://www.nuget.org/packages/Switchyard.Desktop) | 0.1.0 | Pekka Ylenius | Desktop app for Switchyard: the local gateways of all your projects in one wind… |
| 2027-01-02 14:30:46 | [TransportBy.Client](https://www.nuget.org/packages/TransportBy.Client) | 0.2.0 | perdub | .NET gRPC client library for the transport-by.app (by.iba.transport v5.8.1.3) v… |
| 2027-01-02 14:31:00 | [FSharpWasmRuntime.Secrets](https://www.nuget.org/packages/FSharpWasmRuntime.Secrets) | 0.2.13-preview | The fsharp-wasm contributors | The browser cipher of FSharp.Wasm.Secrets: Web Crypto under the key of a vault.… |
| 2027-01-02 14:36:07 | [SendR.Core](https://www.nuget.org/packages/SendR.Core) | 1.0.0 | CptPhenomeno | Request/handler dispatcher for .NET built on Microsoft.Extensions.DependencyInj… |
| 2027-01-02 14:42:00 | [NPlug.UI](https://www.nuget.org/packages/NPlug.UI) | 1.0.0.381 | Alexandre Mutel | Official XenoAtom.UI integration package for building rich GPU-accelerated VST3… |
| 2027-01-02 14:55:44 | [FastCoreApi.Template.Api](https://www.nuget.org/packages/FastCoreApi.Template.Api) | 1.0.1 | lds2013 | FastCore 动态 API 项目模板（原生 AOT 友好）。安装后执行 dotnet new fastcoreapi 创建新项目。 |
| 2027-01-02 14:58:56 | [Myrmex](https://www.nuget.org/packages/Myrmex) | 0.1.0 | Tore Aursand | HTML metadata and main-content extraction library. Accepts HTML and an optional… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
