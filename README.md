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

## Latest list — 2026-11-28 17:19 UTC

New packages created between 2026-11-28 16:19 UTC and 2026-11-28 17:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T17-19-46-201021Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 16:37:53 | [JMI.Net11.Aspire.IoTSimulator.DPS.SingleDevice.Template](https://www.nuget.org/packages/JMI.Net11.Aspire.IoTSimulator.DPS.SingleDevice.Template) | 11.0.2836 | Jon Mikel Inza | Accelerate and simplify the creation of IoT device simulators with Azure DPS, A… |
| 2026-11-28 17:04:53 | [Axlis.Customizations.Handlers.Sitecore102](https://www.nuget.org/packages/Axlis.Customizations.Handlers.Sitecore102) | 1.0.0 | Mario Arce | Axlis Sitecore request handler customizations, compiled against Sitecore 10.2.x… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
