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

## Latest list — 2026-12-17 20:21 UTC

New packages created between 2026-12-17 19:19 UTC and 2026-12-17 20:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T20-21-56-851322Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 19:53:28 | [GetCookies.Kentico](https://www.nuget.org/packages/GetCookies.Kentico) | 1.0.0 | Getia AS | GDPR/CCPA-compliant cookie consent management and live cookie declaration for X… |
| 2026-12-17 20:04:48 | [hu.laheller.Urho3D](https://www.nuget.org/packages/hu.laheller.Urho3D) | 1.0.1 | laheller | Urho3D engine native libraries & managed wrapper |
| 2026-12-17 20:12:23 | [Udibo.HttpError](https://www.nuget.org/packages/Udibo.HttpError) | 0.1.0 | Udibo | HTTP exceptions and RFC 9457 Problem Details for .NET. |
| 2026-12-17 20:12:24 | [Udibo.HttpError.AspNetCore](https://www.nuget.org/packages/Udibo.HttpError.AspNetCore) | 0.1.0 | Udibo | Write Udibo HTTP errors to ASP.NET Core responses. |
| 2026-12-17 20:16:19 | [nuget-plugin-pass](https://www.nuget.org/packages/nuget-plugin-pass) | 0.1.0 | Martin Unzner | NuGet credential provider backed by pass (GPG) and other stores via Devlooped.C… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
