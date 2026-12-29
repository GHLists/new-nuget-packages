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

## Latest list — 2026-12-29 04:21 UTC

New packages created between 2026-12-29 03:20 UTC and 2026-12-29 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T04-21-54-278589Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 03:24:35 | [NetPowerON.Network](https://www.nuget.org/packages/NetPowerON.Network) | 0.0.0.9 | Darren King | Package Description |
| 2026-12-29 03:40:56 | [PasteApeart.Domain.Audit](https://www.nuget.org/packages/PasteApeart.Domain.Audit) | 26.12.24 | PasteApeart.Domain.Audit | Package Description |
| 2026-12-29 03:41:41 | [PasteApeart.Application.Contracts.Audit](https://www.nuget.org/packages/PasteApeart.Application.Contracts.Audit) | 26.12.24 | PasteApeart.Application.Contr… | Package Description |
| 2026-12-29 03:41:56 | [PasteApeart.Application.Contracts.MCP](https://www.nuget.org/packages/PasteApeart.Application.Contracts.MCP) | 26.12.24 | PasteApeart.Application.Contr… | Package Description |
| 2026-12-29 03:42:21 | [PasteApeart.Domain.MCP](https://www.nuget.org/packages/PasteApeart.Domain.MCP) | 26.12.24 | PasteApeart.Domain.MCP | Package Description |
| 2026-12-29 03:42:33 | [PasteApeart.EntityFrameworkCore.Audit](https://www.nuget.org/packages/PasteApeart.EntityFrameworkCore.Audit) | 26.12.24 | PasteApeart.EntityFrameworkCo… | Package Description |
| 2026-12-29 03:42:46 | [PasteApeart.EntityFrameworkCore.MCP](https://www.nuget.org/packages/PasteApeart.EntityFrameworkCore.MCP) | 26.12.24 | PasteApeart.EntityFrameworkCo… | Package Description |
| 2026-12-29 03:42:58 | [PasteApeart.Handler.Audit](https://www.nuget.org/packages/PasteApeart.Handler.Audit) | 26.12.24 | PasteApeart.Handler.Audit | Package Description |
| 2026-12-29 03:43:11 | [PasteApeart.Handler.MCP](https://www.nuget.org/packages/PasteApeart.Handler.MCP) | 26.12.24 | PasteApeart.Handler.MCP | Package Description |
| 2026-12-29 03:47:31 | [Heroes.StormData](https://www.nuget.org/packages/Heroes.StormData) | 2.0.0 | Kevin Oliva | Loads and reads the Heroes of the Storm game data (XML, gamestrings, styles, an… |
| 2026-12-29 03:53:45 | [Ereoz.Forge](https://www.nuget.org/packages/Ereoz.Forge) | 0.1.0 | Denis Plotnikov | WPF MVVM Framework |
| 2026-12-29 04:07:03 | [Gua.Stride](https://www.nuget.org/packages/Gua.Stride) | 1.5.5 | Gua contributors | Expose standard full-screen Stride UI controls to Gua Inspector and external te… |
| 2026-12-29 04:07:10 | [Gua.Testing.Stride](https://www.nuget.org/packages/Gua.Testing.Stride) | 1.5.5 | Gua contributors | Launch or attach to a prebuilt Windows Stride game from external .NET tests usi… |
| 2026-12-29 04:08:19 | [Shz.OpenTelemetry](https://www.nuget.org/packages/Shz.OpenTelemetry) | 0.5.1 | Shizaki | Traces, metrics and logs over OTLP in one line, including PostgreSQL, RabbitMQ… |
| 2026-12-29 04:10:54 | [Kyo.Libs.YouTubeMusic](https://www.nuget.org/packages/Kyo.Libs.YouTubeMusic) | 0.1.0 | Chris Sauermann | Reads artists, their releases, songs, release dates and covers from YouTube Mus… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
