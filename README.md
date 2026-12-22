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

## Latest list — 2026-12-22 01:19 UTC

New packages created between 2026-12-22 00:19 UTC and 2026-12-22 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T01-19-40-924281Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 00:34:09 | [EgonsoftHU.Extensions.DependencyInjection.Autofac.MEL](https://www.nuget.org/packages/EgonsoftHU.Extensions.DependencyInjection.Autofac.MEL) | 11.9.0 | Gabor Csizmadia | A dependency module (derived from Autofac.Module) that enables injecting the sa… |
| 2026-12-22 00:42:28 | [JasperFx.Events.ComplianceTests.DotNet](https://www.nuget.org/packages/JasperFx.Events.ComplianceTests.DotNet) | 3.35.0 | Jeremy D. Miller,Jaedyn Tonee | Shared compliance suites for the .NET integrations of Critter Stack stores: ASP… |
| 2026-12-22 01:07:02 | [NServiceBus.Community.Attachments.AzureBlob](https://www.nuget.org/packages/NServiceBus.Community.Attachments.AzureBlob) | 19.8.0 | https://github.com/NServiceBu… | Package Description |
| 2026-12-22 01:07:03 | [NServiceBus.Community.Attachments.AzureBlob.Raw](https://www.nuget.org/packages/NServiceBus.Community.Attachments.AzureBlob.Raw) | 19.8.0 | https://github.com/NServiceBu… | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
