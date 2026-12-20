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

## Latest list — 2026-12-20 09:21 UTC

New packages created between 2026-12-20 08:22 UTC and 2026-12-20 09:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T09-21-28-942464Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 09:01:25 | [Deedwork.Ui](https://www.nuget.org/packages/Deedwork.Ui) | 0.102.0 | Deedwork | The UI-independent screen decisions of Deedwork: screens, user flows, task step… |
| 2026-12-20 09:01:27 | [Deedwork.Ui.Testing](https://www.nuget.org/packages/Deedwork.Ui.Testing) | 0.102.0 | Deedwork | The renderer test kit of Deedwork: renderer-independent checks, a driver interf… |
| 2026-12-20 09:03:21 | [TestPulse.Reqnroll.Reporting](https://www.nuget.org/packages/TestPulse.Reqnroll.Reporting) | 1.0.0 | TestPulse | Interactive HTML and JSON reporting for Reqnroll BDD test runs. |
| 2026-12-20 09:06:31 | [Gench.McpServer.Swagger](https://www.nuget.org/packages/Gench.McpServer.Swagger) | 1.0.0 | Gench.McpServer.Swagger | Optional Swashbuckle 10 integration for Gench.McpServer. |
| 2026-12-20 09:07:08 | [Gench.McpServer](https://www.nuget.org/packages/Gench.McpServer) | 1.0.0 | Gench.McpServer | Expose authenticated FAP personal APIs as ZeroMCP tools. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
