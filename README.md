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

## Latest list — 2026-12-14 15:21 UTC

New packages created between 2026-12-14 14:23 UTC and 2026-12-14 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T15-21-12-100934Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 14:30:28 | [QuPath.NET](https://www.nuget.org/packages/QuPath.NET) | 1.0.0 | Erik Repo | QuPath converted to .NET using IKVM17. |
| 2026-12-14 14:45:12 | [AiReactDatePicker.Server](https://www.nuget.org/packages/AiReactDatePicker.Server) | 0.1.0 | Jaswinder Singh | ASP.NET Core handler that lets a chat agent change the configuration of a UI co… |
| 2026-12-14 14:56:02 | [Colorocket](https://www.nuget.org/packages/Colorocket) | 2.0.1 | prtmax | .NET P/Invoke SDK for colorocket v2.0 (ICC color, image processing, halftoning,… |
| 2026-12-14 14:59:00 | [Stilo.Office.Images](https://www.nuget.org/packages/Stilo.Office.Images) | 0.1.0 | Francesco Paolo Passaro | Raster image editing engine for Stilo Office: layers, blend modes, drawing tool… |
| 2026-12-14 14:59:26 | [Bitwarden.Server.Sdk.Data.Abstractions](https://www.nuget.org/packages/Bitwarden.Server.Sdk.Data.Abstractions) | 0.1.0 | Bitwarden Inc. | The owner a Bitwarden service narrows its restricted queries to. |
| 2026-12-14 14:59:47 | [Uniphar.ServiceBus.Extensions.OpenTelemetry](https://www.nuget.org/packages/Uniphar.ServiceBus.Extensions.OpenTelemetry) | 3.4.0 | Uniphar.ServiceBus.Extensions… | OpenTelemetry extensions for Uniphar.ServiceBus.Extensions: a span filter that… |
| 2026-12-14 15:00:58 | [XperienceCommunity.Relay.Hosting](https://www.nuget.org/packages/XperienceCommunity.Relay.Hosting) | 0.9.0 | AJ Hoffer | ASP.NET Core endpoints (command, batch, discovery) exposing XperienceCommunity.… |
| 2026-12-14 15:00:59 | [XperienceCommunity.Relay.Core](https://www.nuget.org/packages/XperienceCommunity.Relay.Core) | 0.9.0 | AJ Hoffer | Command dispatch and pipeline behaviors for XperienceCommunity.Relay. Has no de… |
| 2026-12-14 15:01:00 | [XperienceCommunity.Relay.Contracts](https://www.nuget.org/packages/XperienceCommunity.Relay.Contracts) | 0.9.0 | AJ Hoffer | Wire contracts (commands, results, discovery metadata) for XperienceCommunity.R… |
| 2026-12-14 15:01:00 | [XperienceCommunity.Relay.Client](https://www.nuget.org/packages/XperienceCommunity.Relay.Client) | 0.9.0 | AJ Hoffer | Lightweight HTTP client for calling a deployed XperienceCommunity.Relay endpoin… |
| 2026-12-14 15:01:01 | [XperienceCommunity.Relay.Kentico](https://www.nuget.org/packages/XperienceCommunity.Relay.Kentico) | 0.9.0 | AJ Hoffer | Kentico Xperience handlers for XperienceCommunity.Relay commands (move, get-pag… |
| 2026-12-14 15:04:25 | [Nullean.Plumb](https://www.nuget.org/packages/Nullean.Plumb) | 0.1.1 | Nullean and contributors | Vertical-slice modules for ASP.NET Core over a domain record and a plain servic… |
| 2026-12-14 15:04:26 | [Nullean.Plumb.Html](https://www.nuget.org/packages/Nullean.Plumb.Html) | 0.1.1 | Nullean and contributors | HTML for Nullean.Plumb modules with RazorSlices: default pages you can replace,… |
| 2026-12-14 15:04:26 | [Nullean.Plumb.Proxy](https://www.nuget.org/packages/Nullean.Plumb.Proxy) | 0.1.1 | Nullean and contributors | Forwards Nullean.Plumb routes to another HTTP service, streaming both ways, on… |
| 2026-12-14 15:06:01 | [XperienceCommunity.IconBrowser](https://www.nuget.org/packages/XperienceCommunity.IconBrowser) | 0.1.0 | AJ Hoffer | An administration application for Xperience by Kentico that shows every admin (… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
