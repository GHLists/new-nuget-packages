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

## Latest list — 2026-12-23 00:21 UTC

New packages created between 2026-12-22 23:22 UTC and 2026-12-23 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T00-21-00-912112Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 23:26:35 | [DocBites](https://www.nuget.org/packages/DocBites) | 1.0.0 | Tag Bites sp. z o.o. | Command line tool that generates markdown API documentation for .NET assemblies. |
| 2026-12-22 23:43:26 | [Chrononuensis.NodaTime](https://www.nuget.org/packages/Chrononuensis.NodaTime) | 0.37.0 | Cédric L. Charlier | Calendar period shifting with NodaTime for Chrononuensis. |
| 2026-12-23 00:09:19 | [ServiceBroker.Net.Testing](https://www.nuget.org/packages/ServiceBroker.Net.Testing) | 5.0.1 | ServiceBroker.NET Contributors | Zero-Docker in-memory test harness (ITestHarness) for testing ServiceBroker.Net… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
