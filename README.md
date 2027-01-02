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

## Latest list — 2027-01-02 14:22 UTC

New packages created between 2027-01-02 13:22 UTC and 2027-01-02 14:22 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T14-22-57-731143Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 13:47:24 | [foundry-media.win-x64](https://www.nuget.org/packages/foundry-media.win-x64) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 13:47:26 | [foundry-media.win-arm64](https://www.nuget.org/packages/foundry-media.win-arm64) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 13:47:28 | [foundry-media.osx-x64](https://www.nuget.org/packages/foundry-media.osx-x64) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 13:47:30 | [foundry-media.osx-arm64](https://www.nuget.org/packages/foundry-media.osx-arm64) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 13:47:32 | [foundry-media.linux-x64](https://www.nuget.org/packages/foundry-media.linux-x64) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 13:47:34 | [foundry-media.linux-arm64](https://www.nuget.org/packages/foundry-media.linux-arm64) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 13:47:35 | [foundry-media](https://www.nuget.org/packages/foundry-media) | 1.0.0 | Justin Yoo | MCP server that generates images and videos with Microsoft Foundry and converts… |
| 2027-01-02 14:00:21 | [EFArtisan](https://www.nuget.org/packages/EFArtisan) | 0.1.1 | alihmaidi1 | Extension methods for Entity Framework Core, inspired by Laravel Eloquent. |
| 2027-01-02 14:03:30 | [FSharp.Wasm.Nav](https://www.nuget.org/packages/FSharp.Wasm.Nav) | 0.2.13-preview | The fsharp-wasm contributors | Where the focus is, as data: a place is a path of steps, with enter, leave, jum… |
| 2027-01-02 14:06:28 | [GraphEssentialsX.Exchange](https://www.nuget.org/packages/GraphEssentialsX.Exchange) | 1.1.0 | Przemyslaw Klys | Typed Exchange Online administration, authentication and governed writes for Gr… |
| 2027-01-02 14:12:36 | [Dsh.NtfsOffline](https://www.nuget.org/packages/Dsh.NtfsOffline) | 0.5.2 | forestbat | DeepSeek Harness Sharp Dsh.NtfsOffline module. |
| 2027-01-02 14:14:06 | [Nativane.Drawing](https://www.nuget.org/packages/Nativane.Drawing) | 0.0.1-alpha | Nativane | The canvas of Nativane for C#: charts, ratings and diagrams, drawn by the appli… |
| 2027-01-02 14:15:23 | [A5Soft.Http.Logging.Dal](https://www.nuget.org/packages/A5Soft.Http.Logging.Dal) | 1.0.0 | A5Soft.Http.Logging.Dal | Stores A5Soft.Http request logs in a database through A5Soft.DAL, one database… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
