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

## Latest list — 2026-12-11 06:20 UTC

New packages created between 2026-12-11 05:22 UTC and 2026-12-11 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T06-20-45-02724Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 05:27:12 | [FirstByteFast.Sdk](https://www.nuget.org/packages/FirstByteFast.Sdk) | 1.0.3 | FirstByte | .NET SDK for FirstByte: telephony origination, media streaming, and zero-trust… |
| 2026-12-11 05:46:07 | [Shuttle.Middleware](https://www.nuget.org/packages/Shuttle.Middleware) | 1.0.0 | Eben Roux | Typed, composable middleware with named insertion points. |
| 2026-12-11 05:46:13 | [Shuttle.Middleware.OpenTelemetry](https://www.nuget.org/packages/Shuttle.Middleware.OpenTelemetry) | 1.0.0 | Eben Roux | OpenTelemetry instrumentation for Shuttle.Middleware. |
| 2026-12-11 06:12:56 | [Shuttle.Mediator.OpenTelemetry](https://www.nuget.org/packages/Shuttle.Mediator.OpenTelemetry) | 22.0.0 | Eben Roux | OpenTelemetry instrumentation for Shuttle.Mediator. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
