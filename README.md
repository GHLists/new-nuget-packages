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

## Latest list — 2026-12-23 06:19 UTC

New packages created between 2026-12-23 05:23 UTC and 2026-12-23 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T06-19-54-65901Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 05:30:45 | [Standard.Agents.Improvements](https://www.nuget.org/packages/Standard.Agents.Improvements) | 8.1.0 | Hassan Habib | An agent that improves itself (SPEC.md §4.16): give a Standard.Agents agent pra… |
| 2026-12-23 05:44:24 | [CodeBrix.VideoPlayback.GraphicsCore.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.VideoPlayback.GraphicsCore.MitLicenseForever) | 1.0.357.342 | Jeremy Ellis | Draws decoded video frames with CodeBrix.GraphicsCore - Skia with the Graphite… |
| 2026-12-23 05:47:20 | [HttpRequestMessage.ToCurl](https://www.nuget.org/packages/HttpRequestMessage.ToCurl) | 1.0.0 | A-Rahmati | Generate Bash curl commands from HttpRequestMessage. |
| 2026-12-23 06:11:01 | [Kthoms.Operaton.RestClient](https://www.nuget.org/packages/Kthoms.Operaton.RestClient) | 0.1.0 | Karsten Thoms | Client for the whole Operaton REST API (generated from its OpenAPI document, RE… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
