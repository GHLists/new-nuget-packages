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

## Latest list — 2026-12-18 21:21 UTC

New packages created between 2026-12-18 20:19 UTC and 2026-12-18 21:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T21-21-24-065106Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 20:20:04 | [Waiin.AIQ](https://www.nuget.org/packages/Waiin.AIQ) | 1.0.3 | Wai Technologies | Monitor LLM cost and usage from a .NET application with an AIQ access token. |
| 2026-12-18 20:21:04 | [CodaQue.Request](https://www.nuget.org/packages/CodaQue.Request) | 1.0.2 | Sleddie | Package Description |
| 2026-12-18 20:40:15 | [Epahichan](https://www.nuget.org/packages/Epahichan) | 0.1.0 | Epahichan | Ask a person to sign a PDF with their own certificate, from your server. |
| 2026-12-18 20:48:16 | [LibChatBackups](https://www.nuget.org/packages/LibChatBackups) | 0.2.0 | LibChatBackups contributors | .NET bindings for LibChatBackups, a cross-format parser, editor and converter f… |
| 2026-12-18 21:06:29 | [HamzaBarrak.XrmToolBox.EventPipelineInspector](https://www.nuget.org/packages/HamzaBarrak.XrmToolBox.EventPipelineInspector) | 1.2026.12.18 | Hamza BARRAK | Everything Dataverse runs when a record of a table receives a message: plugin s… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
