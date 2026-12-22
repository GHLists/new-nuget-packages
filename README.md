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

## Latest list — 2026-12-22 11:21 UTC

New packages created between 2026-12-22 10:22 UTC and 2026-12-22 11:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T11-21-31-388305Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 10:23:32 | [Ic.NugetFlow](https://www.nuget.org/packages/Ic.NugetFlow) | 0.0.1-beta01 | icalvo | CLI and library helpers for SemVer NuGet publishing with Keep a Changelog. |
| 2026-12-22 10:25:38 | [SignSecure](https://www.nuget.org/packages/SignSecure) | 1.0.0 | SignSecure | Official .NET client library for the SignSecure e-signature REST API. Create en… |
| 2026-12-22 10:31:32 | [XtermSharp.Net.Fonts.Universal](https://www.nuget.org/packages/XtermSharp.Net.Fonts.Universal) | 0.2.16 | Michał Sokołowski,Miguel de I… | Default embedded universal terminal font packs (bytes/manifests, no IO) for Xte… |
| 2026-12-22 10:31:33 | [XtermSharp.Net.Skia](https://www.nuget.org/packages/XtermSharp.Net.Skia) | 0.2.16 | Michał Sokołowski,Miguel de I… | Framework-neutral SkiaSharp renderer, font fallback, and cell-metric engine for… |
| 2026-12-22 10:38:47 | [Cadmus.Tes.Services](https://www.nuget.org/packages/Cadmus.Tes.Services) | 1.4.2 | Daniele Fusi | Services specific to the Cadmus TES Project. |
| 2026-12-22 10:55:04 | [Hvoynitsa.Lab5.TextTools](https://www.nuget.org/packages/Hvoynitsa.Lab5.TextTools) | 1.0.0 | Hvoynitsa | Text-processing utilities created for laboratory work 5. |
| 2026-12-22 10:58:02 | [Eternet.Invoices.Out.Contracts](https://www.nuget.org/packages/Eternet.Invoices.Out.Contracts) | 1.0.0 | Eternet | Read-only previews for delivery of issued invoices. |
| 2026-12-22 11:01:42 | [Mailgunner.AspNetCore](https://www.nuget.org/packages/Mailgunner.AspNetCore) | 0.3.0 | Gany Berikov | ASP.NET Core endpoint for Mailgun event webhooks: reads the body, verifies the… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
