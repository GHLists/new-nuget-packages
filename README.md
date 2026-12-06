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

## Latest list — 2026-12-06 00:20 UTC

New packages created between 2026-12-05 23:19 UTC and 2026-12-06 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T00-20-54-05913Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 23:24:02 | [YamlLib.Configuration](https://www.nuget.org/packages/YamlLib.Configuration) | 1.0.1 | kthe | YAML file configuration provider for Microsoft.Extensions.Configuration. |
| 2026-12-05 23:32:17 | [Mafesoft.Logging.Ostrakon](https://www.nuget.org/packages/Mafesoft.Logging.Ostrakon) | 1.0.0 | Federico Mazzanti | Simple, near-zero-config logging for .NET. A Microsoft.Extensions.Logging provi… |
| 2026-12-05 23:32:20 | [Mafesoft.Logging.Ostrakon.OpenTelemetry](https://www.nuget.org/packages/Mafesoft.Logging.Ostrakon.OpenTelemetry) | 1.0.0 | Federico Mazzanti | OpenTelemetry target for Ostrakon: exports the logs over OTLP (gRPC or HTTP/pro… |
| 2026-12-05 23:46:22 | [BlueShell.Core](https://www.nuget.org/packages/BlueShell.Core) | 1.0.7 | Notoregie | Core components and analyzers for BlueShell. |
| 2026-12-06 00:10:42 | [Zlink.NetworkSync.Server](https://www.nuget.org/packages/Zlink.NetworkSync.Server) | 0.35.0 | zlink | Authoritative network sync for ZLink Framework Spot servers. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
