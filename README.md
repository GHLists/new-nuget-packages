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

## Latest list — 2026-12-12 05:20 UTC

New packages created between 2026-12-12 04:20 UTC and 2026-12-12 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T05-20-43-50513Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 05:03:45 | [Meadowlark.Foundation.Processes.Windows](https://www.nuget.org/packages/Meadowlark.Foundation.Processes.Windows) | 0.14.0 | Meadowlark Software | Reads another Windows process's memory, finds its window, and sends it input: i… |
| 2026-12-12 05:03:48 | [Meadowlark.Foundation.Processes](https://www.nuget.org/packages/Meadowlark.Foundation.Processes) | 0.14.0 | Meadowlark Software | Interfaces for reading another process's memory and sending it keyboard and mou… |
| 2026-12-12 05:03:49 | [Meadowlark.Foundation.Commands](https://www.nuget.org/packages/Meadowlark.Foundation.Commands) | 0.14.0 | Meadowlark Software | Command-line tools built from command definitions: each names its arguments and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
