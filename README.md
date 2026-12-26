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

## Latest list — 2026-12-26 19:19 UTC

New packages created between 2026-12-26 18:21 UTC and 2026-12-26 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T19-19-12-00219Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 18:37:58 | [RodiumAi.Sdk](https://www.nuget.org/packages/RodiumAi.Sdk) | 0.1.0 | akaletekoffilevis | SDK .NET non officiel pour l'API RodiumAI (chat, modeles, erreurs typees). |
| 2026-12-26 18:46:17 | [isaaholic.POTranslate.Cli](https://www.nuget.org/packages/isaaholic.POTranslate.Cli) | 2.0.0 | isaaholic | Command line tool that translates gettext .po files with Google Translate. Fill… |
| 2026-12-26 18:46:57 | [csformat](https://www.nuget.org/packages/csformat) | 1.0.0 | imrcpan | A high performance, highly flexible CLI tool for formatting C# code. |
| 2026-12-26 19:01:09 | [TauSharp.Extensions.WebAccess](https://www.nuget.org/packages/TauSharp.Extensions.WebAccess) | 0.1.0 | Ivan Berezhnyk | Lets TauSharp search the web and read web pages and PDFs. Searching works witho… |
| 2026-12-26 19:10:19 | [Morion.Graphics.Codecs.Psd](https://www.nuget.org/packages/Morion.Graphics.Codecs.Psd) | 1.1.0 | Morion | Standalone zero-dependency pure-managed .NET 10 NativeAOT Adobe Photoshop (PSD… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
