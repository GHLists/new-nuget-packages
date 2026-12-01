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

## Latest list — 2026-12-01 22:20 UTC

New packages created between 2026-12-01 21:21 UTC and 2026-12-01 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T22-20-52-092875Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 21:24:47 | [Atli.Reports.Blazor.Tailwind](https://www.nuget.org/packages/Atli.Reports.Blazor.Tailwind) | 0.26.1 | Atli | Compile a small Tailwind CSS v4 stylesheet for each Blazor report during build… |
| 2026-12-01 21:24:50 | [Atli.Reports.Blazor.Components](https://www.nuget.org/packages/Atli.Reports.Blazor.Components) | 0.26.1 | Atli | Blazor components for Atli.Reports.Blazor report templates. |
| 2026-12-01 21:26:30 | [Atli.Reports.Blazor.Tailwind.Discovery](https://www.nuget.org/packages/Atli.Reports.Blazor.Tailwind.Discovery) | 0.26.1 | Atli | Build-time component and Tailwind candidate manifests for Razor component libra… |
| 2026-12-01 21:26:31 | [Atli.Reports.Aspire.Hosting](https://www.nuget.org/packages/Atli.Reports.Aspire.Hosting) | 0.26.1 | Atli | An Aspire hosting integration for the Atli Reports server, the HTML to PDF cont… |
| 2026-12-01 21:26:36 | [Atli.Reports.Client](https://www.nuget.org/packages/Atli.Reports.Client) | 0.26.1 | Atli | A typed client for the Atli Reports server. Implements IHtmlToPdfConverter over… |
| 2026-12-01 21:26:40 | [Atli.Reports.Engine](https://www.nuget.org/packages/Atli.Reports.Engine) | 0.26.1 | Atli | HTML-to-PDF conversion for .NET. Renders HTML in headless Chrome or Edge over t… |
| 2026-12-01 21:26:44 | [Atli.Reports.Blazor](https://www.nuget.org/packages/Atli.Reports.Blazor) | 0.26.1 | Atli | Generate PDF reports from Blazor components. Map a component to an HTTP endpoin… |
| 2026-12-01 21:26:47 | [Atli.Reports.Aspire.Hosting.Azure](https://www.nuget.org/packages/Atli.Reports.Aspire.Hosting.Azure) | 0.26.1 | Atli | Aspire deployment of the hosted Reports gateway, provisioning service and isola… |
| 2026-12-01 21:42:46 | [StarInterpreter](https://www.nuget.org/packages/StarInterpreter) | 1.0.0 | Lisyaka46 | Библиотека интерпретатора, основаный на "Команда* Параметр". |
| 2026-12-01 21:45:54 | [BlazorFeatures.Tools.Client.Web](https://www.nuget.org/packages/BlazorFeatures.Tools.Client.Web) | 3.0.0 | Federico Mangini | Browser event channels and durable operation cursors for BlazorFeatures. |
| 2026-12-01 21:45:55 | [BlazorFeatures.Tools.Server.Web](https://www.nuget.org/packages/BlazorFeatures.Tools.Server.Web) | 3.0.0 | Federico Mangini | Interactive Server circuit integration for events and durable operations. |
| 2026-12-01 21:59:09 | [NetCoreWebKit](https://www.nuget.org/packages/NetCoreWebKit) | 1.0.0 | NetCore_Web_Structure | Asistente paso a paso para crear aplicaciones web ASP.NET Core Razor Pages con… |
| 2026-12-01 22:14:46 | [PlayerFrisk.OpenMod](https://www.nuget.org/packages/PlayerFrisk.OpenMod) | 1.0.0 | Nasiva | Unturned OpenMod plugin for live player inventory inspection and item managemen… |
| 2026-12-01 22:15:31 | [NPCCommands.OpenMod](https://www.nuget.org/packages/NPCCommands.OpenMod) | 1.0.0 | Nasiva | Unturned OpenMod plugin that automatically executes configured console or playe… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
