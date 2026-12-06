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

## Latest list — 2026-12-06 18:20 UTC

New packages created between 2026-12-06 17:21 UTC and 2026-12-06 18:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T18-20-57-429099Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 17:38:23 | [Copaster.Folders.UserApps](https://www.nuget.org/packages/Copaster.Folders.UserApps) | 2026.112.106.3-fold… | Copaster.Folders.UserApps | Package Description |
| 2026-12-06 17:43:15 | [AndreiShenets.CodeAnalysis.CSharp](https://www.nuget.org/packages/AndreiShenets.CodeAnalysis.CSharp) | 11.0.0 | AndreiShenets | Opinionated C# analyzers and code-fix formatters following structural honesty p… |
| 2026-12-06 17:53:00 | [C-Sharp-V.AdptCommand-Debug](https://www.nuget.org/packages/C-Sharp-V.AdptCommand-Debug) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:02 | [C-Sharp-V.AdptCommand-Debug.linux-musl-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand-Debug.linux-musl-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:03 | [C-Sharp-V.AdptCommand-Debug.linux-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand-Debug.linux-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:05 | [C-Sharp-V.AdptCommand-Debug.osx-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand-Debug.osx-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:06 | [C-Sharp-V.AdptCommand-Debug.win-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand-Debug.win-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:08 | [C-Sharp-V.AdptCommand](https://www.nuget.org/packages/C-Sharp-V.AdptCommand) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:09 | [C-Sharp-V.AdptCommand.linux-musl-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand.linux-musl-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:11 | [C-Sharp-V.AdptCommand.linux-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand.linux-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:12 | [C-Sharp-V.AdptCommand.osx-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand.osx-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:53:13 | [C-Sharp-V.AdptCommand.win-x64](https://www.nuget.org/packages/C-Sharp-V.AdptCommand.win-x64) | 7.0.1 | David Le Bansais | The C#V Assembly Documentation Parser Tool. |
| 2026-12-06 17:58:42 | [Stampeded.NET](https://www.nuget.org/packages/Stampeded.NET) | 0.2.0 | Mourad Azouga | C# bindings to Stampeded, a PostgreSQL-backed job processor with state machines… |
| 2026-12-06 17:58:42 | [Stampeded.NET.Hosting](https://www.nuget.org/packages/Stampeded.NET.Hosting) | 0.2.0 | Mourad Azouga | Dependency injection and hosted workers for Stampeded.NET. |
| 2026-12-06 18:03:32 | [FlowRate.Client.Hybrid](https://www.nuget.org/packages/FlowRate.Client.Hybrid) | 0.2.0-preview | puffer-bit | Hybrid sessions of FlowRate, "Voice and video" in the client, for a host such a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
