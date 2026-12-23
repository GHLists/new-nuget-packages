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

## Latest list — 2026-12-23 18:22 UTC

New packages created between 2026-12-23 17:19 UTC and 2026-12-23 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T18-22-51-470536Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 17:24:42 | [AioMcp.Plugins.CodeIntelligence.Rust](https://www.nuget.org/packages/AioMcp.Plugins.CodeIntelligence.Rust) | 1.0.0 | aio-mcp | Rust language module and engineering skills for AIO Code Intelligence: syntax r… |
| 2026-12-23 17:25:48 | [fsharp](https://www.nuget.org/packages/fsharp) | 0.2.0 | fsharp | The FSharp door: a typed F# client over the FSharp MCP endpoint, with fsi-mcp a… |
| 2026-12-23 17:40:42 | [Bitwarden.Server.Sdk.Infrastructure.Testing](https://www.nuget.org/packages/Bitwarden.Server.Sdk.Infrastructure.Testing) | 0.1.0 | Bitwarden Inc. | Test helper that runs a service's startup and collects the infrastructure it de… |
| 2026-12-23 17:54:03 | [DesktopForgeX](https://www.nuget.org/packages/DesktopForgeX) | 0.1.1 | Przemysław Kłys | Native Avalonia components for desktop apps: a light and dark theme with brand… |
| 2026-12-23 17:54:05 | [DesktopForgeX.Markdown](https://www.nuget.org/packages/DesktopForgeX.Markdown) | 0.1.1 | Przemysław Kłys | A native Avalonia Markdown view for DesktopForgeX apps: headings, lists, tables… |
| 2026-12-23 17:56:59 | [Passenger.WindowsForms](https://www.nuget.org/packages/Passenger.WindowsForms) | 0.0.1-placeholder | Zaneris | A placeholder: this version holds nothing yet, and a project gains nothing by r… |
| 2026-12-23 18:03:45 | [NapkinLaf.Components](https://www.nuget.org/packages/NapkinLaf.Components) | 0.1.0 | Alex Hedley | Hand-drawn Blazor components and a scoped paper-and-ink theme. |
| 2026-12-23 18:05:32 | [AioMcp.Plugins.CodeIntelligence.Framework.Sdk](https://www.nuget.org/packages/AioMcp.Plugins.CodeIntelligence.Framework.Sdk) | 1.3.0 | aio-mcp | Public SDK for framework plugins that contribute framework knowledge, engineeri… |
| 2026-12-23 18:05:53 | [libaaruformat](https://www.nuget.org/packages/libaaruformat) | 1.0.0 | claunia | Library for management of AaruFormat images. |
| 2026-12-23 18:07:02 | [Parsift](https://www.nuget.org/packages/Parsift) | 0.1.0 | Parsift | Official .NET SDK for the Parsift document extraction API: typed responses, sch… |
| 2026-12-23 18:15:43 | [XenoAtom.Mdns](https://www.nuget.org/packages/XenoAtom.Mdns) | 1.0.0 | Alexandre Mutel | Announces and finds services in the local network, without a server and without… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
