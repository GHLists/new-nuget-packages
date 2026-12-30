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

## Latest list — 2026-12-30 21:23 UTC

New packages created between 2026-12-30 20:20 UTC and 2026-12-30 21:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T21-23-13-641672Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 20:21:56 | [ScraperCheck.AspNet](https://www.nuget.org/packages/ScraperCheck.AspNet) | 0.1.0 | JDODER260 | An "Are you human?" page for the visitors of your classic ASP.NET site (MVC 5,… |
| 2026-12-30 20:21:57 | [ScraperCheck.AspNetCore](https://www.nuget.org/packages/ScraperCheck.AspNetCore) | 0.1.0 | JDODER260 | An "Are you human?" page for the visitors of your ASP.NET Core or Blazor site w… |
| 2026-12-30 20:25:39 | [CecPlayback](https://www.nuget.org/packages/CecPlayback) | 0.1.2 | Richard Wooding | A small HDMI-CEC playback device for Linux in pure managed C#: no libcec. It dr… |
| 2026-12-30 20:28:40 | [sevencat.rapidoc](https://www.nuget.org/packages/sevencat.rapidoc) | 0.1.0 | sevencat | RapiDoc for ASP.NET Core (.NET 8+): serves an interactive OpenAPI reference (<r… |
| 2026-12-30 20:29:08 | [StorageProviders.Umbraco.CloudflareR2.Magick](https://www.nuget.org/packages/StorageProviders.Umbraco.CloudflareR2.Magick) | 1.0.1 | Alaeddin Alhamoud | Community-maintained Magick.NET image processing and on-demand image transforma… |
| 2026-12-30 21:07:18 | [Xena.XPath](https://www.nuget.org/packages/Xena.XPath) | 1.0.0 | Jakub Vrbata | A native C# implementation of the W3C XPath 3.1 specification. Supports maps, a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
