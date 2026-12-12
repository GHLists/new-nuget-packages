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

## Latest list — 2026-12-12 00:20 UTC

New packages created between 2026-12-11 23:18 UTC and 2026-12-12 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T00-20-59-428097Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 23:29:07 | [Latiprimere.Documents](https://www.nuget.org/packages/Latiprimere.Documents) | 11.0.14-preview | Latiprimere contributors | Documents laid out once and printed anywhere: text in the standard PDF fonts, l… |
| 2026-12-11 23:29:08 | [Latiprimere.AppSocket](https://www.nuget.org/packages/Latiprimere.AppSocket) | 11.0.14-preview | Latiprimere contributors | AppSocket support for Latiprimere: prints raw data, such as ZPL or ESC/POS, str… |
| 2026-12-11 23:29:08 | [Latiprimere.Preview](https://www.nuget.org/packages/Latiprimere.Preview) | 11.0.14-preview | Latiprimere contributors | Print preview for Latiprimere, without a UI framework: each page of a PDF, imag… |
| 2026-12-11 23:29:10 | [Latiprimere.Documents.Commands](https://www.nuget.org/packages/Latiprimere.Documents.Commands) | 11.0.14-preview | Latiprimere contributors | Builders for label and receipt printers' own languages: ZPL for Zebra-compatibl… |
| 2026-12-11 23:29:12 | [Latiprimere.HealthChecks](https://www.nuget.org/packages/Latiprimere.HealthChecks) | 11.0.14-preview | Latiprimere contributors | Health checks for Latiprimere: report whether a printer answers and takes jobs,… |
| 2026-12-11 23:31:35 | [DotnetAngularBoilerplate](https://www.nuget.org/packages/DotnetAngularBoilerplate) | 1.0.1 | Kemal Kayahan | Creates ASP.NET Core and Angular projects from the boilerplate and adds entitie… |
| 2026-12-11 23:35:41 | [Microsoft.Playwright.MSTest.v4](https://www.nuget.org/packages/Microsoft.Playwright.MSTest.v4) | 1.66.0 | Microsoft | Playwright enables reliable end-to-end testing for modern web apps. This packag… |
| 2026-12-11 23:49:10 | [NwUi.Contrib.Styles.Targets](https://www.nuget.org/packages/NwUi.Contrib.Styles.Targets) | 0.1.0 | NetWasm.UI.Contrib.Styles con… | Browser targets for NwUi.Contrib.Styles: the bundled component stylesheet is ru… |
| 2026-12-11 23:49:11 | [NwUi.Contrib.Styles.Sass](https://www.nuget.org/packages/NwUi.Contrib.Styles.Sass) | 0.1.0 | NetWasm.UI.Contrib.Styles con… | Full Sass for NwUi.Contrib.Styles: Card.nwui.scss side stylesheets compiled by… |
| 2026-12-11 23:49:11 | [NwUi.Contrib.Styles](https://www.nuget.org/packages/NwUi.Contrib.Styles) | 0.1.0 | NetWasm.UI.Contrib.Styles con… | Scoped component styles for NetWasm.UI: Card.nwui.css and Card.nwui.scss next t… |
| 2026-12-12 00:14:01 | [Duxel.Dsl](https://www.nuget.org/packages/Duxel.Dsl) | 0.4.772 | dimohy | Compile .duxel YAML views with Fluent 2 or Material 3 on Windows and Linux. Ref… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
