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

## Latest list — 2026-12-18 17:22 UTC

New packages created between 2026-12-18 16:21 UTC and 2026-12-18 17:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T17-22-51-519929Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 16:26:12 | [Helix.UI](https://www.nuget.org/packages/Helix.UI) | 0.4.2 | Michael Ganss | Reflection-free Razor views and a desktop host: WebView2 on Windows, GTK and We… |
| 2026-12-18 16:26:13 | [Helix.Probe](https://www.nuget.org/packages/Helix.Probe) | 0.4.2 | Michael Ganss | Drives a running Helix app over the DevTools Protocol: eval, wait, click, type,… |
| 2026-12-18 16:26:14 | [Helix.UI.Templates](https://www.nuget.org/packages/Helix.UI.Templates) | 0.4.2 | Michael Ganss | dotnet new templates for Helix.UI desktop apps: Razor views in the system web v… |
| 2026-12-18 16:32:59 | [EasyPeasy.Client](https://www.nuget.org/packages/EasyPeasy.Client) | 3.0.1 | Matt Channer | Declare a REST API as a C# interface and get a typed HttpClient-based client, g… |
| 2026-12-18 16:36:34 | [ytup](https://www.nuget.org/packages/ytup) | 0.3.0 | Justin Yoo | Upload and publish YouTube videos from the terminal: interactive prompts, CLI o… |
| 2026-12-18 16:44:45 | [GogNet](https://www.nuget.org/packages/GogNet) | 2.0.0.1 | FiliArrochada | A .NET client library for the public GOG.com APIs (v2 games, v1 products). |
| 2026-12-18 16:50:55 | [SipeSistemas.Fiscal](https://www.nuget.org/packages/SipeSistemas.Fiscal) | 1.15.0 | Sipe Sistemas | Documentos fiscais eletrônicos: emissão de NFS-e direto na Sefin Nacional (DPS… |
| 2026-12-18 16:55:21 | [HyperWidgets.Generators](https://www.nuget.org/packages/HyperWidgets.Generators) | 0.1.0-preview2 | Hyperwidgets contributors | Source generators and the route prebuild tool for HyperWidgets: compiled templa… |
| 2026-12-18 16:55:23 | [HyperWidgets](https://www.nuget.org/packages/HyperWidgets) | 0.1.0-preview2 | Hyperwidgets contributors | Flutter-style declarative widget trees in C#, rendered on the server to HTML, w… |
| 2026-12-18 16:55:25 | [HyperWidgets.UI](https://www.nuget.org/packages/HyperWidgets.UI) | 0.1.0-preview2 | Hyperwidgets contributors | The styled kit for HyperWidgets: the Drafting theme, buttons, fields, overlays,… |
| 2026-12-18 16:56:05 | [Meziantou.Prebuilt.Tool](https://www.nuget.org/packages/Meziantou.Prebuilt.Tool) | 3.19.0 | meziantou | Runs the prebuilt tools (ffmpeg, ffprobe, oxipng, cwebp, cjxl, qpdf, 7zz, ...)… |
| 2026-12-18 17:12:00 | [NwUi.ServerFunctions](https://www.nuget.org/packages/NwUi.ServerFunctions) | 0.22.0 | NetWasm.UI contributors | Typed Server Functions for NetWasm.UI: declare a [ServerContract] interface onc… |
| 2026-12-18 17:12:00 | [NwUi.Data](https://www.nuget.org/packages/NwUi.Data) | 0.22.0 | NetWasm.UI contributors | Shared reactive queries for NetWasm.UI: components that read the same data shar… |
| 2026-12-18 17:12:01 | [NwUi.ServerFunctions.AspNetCore](https://www.nuget.org/packages/NwUi.ServerFunctions.AspNetCore) | 0.22.0 | NetWasm.UI contributors | ASP.NET Core side of NetWasm.UI Server Functions: AddServerService registers a… |
| 2026-12-18 17:13:57 | [Egodystonic.TinyFFR.Noesis](https://www.nuget.org/packages/Egodystonic.TinyFFR.Noesis) | 1.2.0 | Ben Bowen | A Tiny Fixed Function Rendering library for C#. NoesisGUI integration package. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
