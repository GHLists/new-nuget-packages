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

## Latest list — 2026-12-22 15:21 UTC

New packages created between 2026-12-22 14:20 UTC and 2026-12-22 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T15-21-48-172508Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 14:26:49 | [Pondhawk.Phone](https://www.nuget.org/packages/Pondhawk.Phone) | 0.4.0 | Pond Hawk Technologies Inc. | A two-line business phone for Blazor apps: calls over WebRTC to a PBX, the call… |
| 2026-12-22 14:26:49 | [Pondhawk.Phone.Provisioning](https://www.nuget.org/packages/Pondhawk.Phone.Provisioning) | 0.4.0 | Pond Hawk Technologies Inc. | The web phone's server side, for the app's ASP.NET Core server: gives each agen… |
| 2026-12-22 14:26:50 | [Pondhawk.Phone.Blazor](https://www.nuget.org/packages/Pondhawk.Phone.Blazor) | 0.4.0 | Pond Hawk Technologies Inc. | The web phone's user interface for Blazor: dial pad, calls, transfers, devices,… |
| 2026-12-22 14:33:19 | [Kentico.Xperience.Labs.NewsFeed.Admin](https://www.nuget.org/packages/Kentico.Xperience.Labs.NewsFeed.Admin) | 3.0.0-prerelease-1 | Kentico Software | Adds the News Feed page to the Xperience by Kentico administration. It shows on… |
| 2026-12-22 14:33:21 | [Kentico.Xperience.Labs.NewsFeed](https://www.nuget.org/packages/Kentico.Xperience.Labs.NewsFeed) | 3.0.0-prerelease-1 | Kentico Software | Core services and registration for Xperience by Kentico Labs: News Feed, which… |
| 2026-12-22 14:45:23 | [Neo.Cryptography.PostQuantum](https://www.nuget.org/packages/Neo.Cryptography.PostQuantum) | 3.11.6 | The Neo Project | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
