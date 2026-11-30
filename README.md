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

## Latest list — 2026-11-30 11:19 UTC

New packages created between 2026-11-30 10:22 UTC and 2026-11-30 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T11-19-23-039598Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 10:41:01 | [Curiosity.Atlas.Library](https://www.nuget.org/packages/Curiosity.Atlas.Library) | 26.11.8734 | Curiosity GmbH | Pushes source code, SCIP indexes and connected records into Curiosity Atlas fro… |
| 2026-11-30 11:01:33 | [BootstrapBlazor.MediaMtx.Cli](https://www.nuget.org/packages/BootstrapBlazor.MediaMtx.Cli) | 11.0.0 | Argo(argo@live.ca),BootstrapB… | Downloads and verifies MediaMTX from GitHub and copies tools to application bui… |
| 2026-11-30 11:02:26 | [BootstrapBlazor.MediaMtx](https://www.nuget.org/packages/BootstrapBlazor.MediaMtx) | 11.0.0 | Argo(argo@live.ca),BootstrapB… | Hosts a MediaMTX RTSP to WebRTC gateway in ASP.NET Core and manages cameras at… |
| 2026-11-30 11:02:29 | [AbpNotify.Contracts](https://www.nuget.org/packages/AbpNotify.Contracts) | 0.10.0 | AbpGuard contributors | AbpNotify.Contracts: the channel contract for whoever adds a way to reach peopl… |
| 2026-11-30 11:02:30 | [AbpNotify](https://www.nuget.org/packages/AbpNotify) | 0.10.0 | AbpGuard contributors | AbpNotify: notices for an ABP app on .NET 10 and EF Core, as each person chose… |
| 2026-11-30 11:02:30 | [AbpNotify.HttpApi](https://www.nuget.org/packages/AbpNotify.HttpApi) | 0.10.0 | AbpGuard contributors | AbpNotify.HttpApi: notices over HTTP under api/notify. Each person's inbox and… |
| 2026-11-30 11:05:21 | [Toolfile](https://www.nuget.org/packages/Toolfile) | 0.4.0 | Mihai Bojin | Reads the .toolfile settings for a directory, merged so that the nearest file w… |
| 2026-11-30 11:08:47 | [Vercuski.OnionArch.Templates](https://www.nuget.org/packages/Vercuski.OnionArch.Templates) | 2.0.3 | Scott Vercuski | A .NET 10 Onion Architecture solution template with a CQRS dispatcher, EF Core… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
