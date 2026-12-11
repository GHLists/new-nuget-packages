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

## Latest list — 2026-12-11 17:18 UTC

New packages created between 2026-12-11 16:21 UTC and 2026-12-11 17:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T17-18-53-8022Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 16:22:57 | [Stremio.Translations.Tizen](https://www.nuget.org/packages/Stremio.Translations.Tizen) | 1.64.0 | Stremio | Translation strings for Stremio Tizen client. Translations are installed into t… |
| 2026-12-11 16:55:25 | [dlebansais.IDisposableAnalyzers-Debug](https://www.nuget.org/packages/dlebansais.IDisposableAnalyzers-Debug) | 5.0.0 | Johan Larsson, milleniumbug | Analyzers and fixes for IDisposable and IAsyncDisposable (fork of DotNetAnalyze… |
| 2026-12-11 16:58:48 | [Farabeh.Tax.Service](https://www.nuget.org/packages/Farabeh.Tax.Service) | 4.0.5 | Farabeh / Tax Service | Tax Service Data Library with Hardware Token and Cryptography Support for .NET… |
| 2026-12-11 17:02:57 | [NwUi.Contrib.RawHtml](https://www.nuget.org/packages/NwUi.Contrib.RawHtml) | 0.1.0 | NetWasm.UI.Contrib.RawHtml co… | Raw HTML for NetWasm.UI, sanitized by default: Html.InnerHtml(html) as the cont… |
| 2026-12-11 17:07:35 | [AudioIOSharp.UILayout](https://www.nuget.org/packages/AudioIOSharp.UILayout) | 0.2.0 | Mike Oliphant | An audio settings panel for AudioIOSharp in UILayout (MonoGame) applications: d… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
