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

## Latest list — 2026-12-05 22:19 UTC

New packages created between 2026-12-05 21:20 UTC and 2026-12-05 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T22-19-54-316655Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 21:22:18 | [YuuSaku.Text.Utf8String](https://www.nuget.org/packages/YuuSaku.Text.Utf8String) | 1.0.0 | Utf8String | Utf8String is a high-performance .NET library (targeting .NET 10.0) that provid… |
| 2026-12-05 21:22:25 | [OpenDelcom.Cli](https://www.nuget.org/packages/OpenDelcom.Cli) | 0.1.0 | Kjell Arne Brudvik | Command-line tool for Delcom USB HID visual signal indicators, built on OpenDel… |
| 2026-12-05 21:22:27 | [OpenDelcom](https://www.nuget.org/packages/OpenDelcom) | 0.1.0 | Kjell Arne Brudvik | Dependency-free .NET library for Delcom USB HID visual signal indicators (USB s… |
| 2026-12-05 21:25:58 | [Wrak.Nacha](https://www.nuget.org/packages/Wrak.Nacha) | 1.0.0 | William Rakocy | A zero-dependency class library that parses NACHA (ACH) flat files into an immu… |
| 2026-12-05 21:27:35 | [PDFSharper-GDI](https://www.nuget.org/packages/PDFSharper-GDI) | 6.1.2 | Tateeda | PDFSharper is the Open Source library for creating and modifying PDF documents… |
| 2026-12-05 21:27:37 | [PDFSharper-MigraDoc-GDI](https://www.nuget.org/packages/PDFSharper-MigraDoc-GDI) | 6.1.2 | Tateeda | MigraDoc is a .NET library that allows developers to create documents such as P… |
| 2026-12-05 21:27:39 | [PDFSharper-MigraDoc-WPF](https://www.nuget.org/packages/PDFSharper-MigraDoc-WPF) | 6.1.2 | Tateeda | MigraDoc is a .NET library that allows developers to create documents such as P… |
| 2026-12-05 21:27:40 | [PDFSharper-MigraDoc](https://www.nuget.org/packages/PDFSharper-MigraDoc) | 6.1.2 | Tateeda | MigraDoc is a .NET library that allows developers to create documents such as P… |
| 2026-12-05 21:27:55 | [TelegramBotForge.Generators](https://www.nuget.org/packages/TelegramBotForge.Generators) | 0.6.0 | VAXA99 | Incremental generator for typed TelegramBotForge callback Routes classes. |
| 2026-12-05 21:28:10 | [PDFSharper-WPF](https://www.nuget.org/packages/PDFSharper-WPF) | 6.1.2 | Tateeda | PDFSharper is the Open Source library for creating and modifying PDF documents… |
| 2026-12-05 21:28:11 | [PDFSharper](https://www.nuget.org/packages/PDFSharper) | 6.1.2 | Tateeda | PDFSharper is the Open Source library for creating and modifying PDF documents… |
| 2026-12-05 21:53:02 | [Berthy.Aspire.Hosting](https://www.nuget.org/packages/Berthy.Aspire.Hosting) | 0.1.0 | Fredi Machado | Publishes an Aspire app model as a Berthy manifest, and deploys it with the ber… |
| 2026-12-05 21:54:50 | [OpenPlexApi](https://www.nuget.org/packages/OpenPlexApi) | 0.2.0-preview | OpenPlexApi.CSharp | Client for the Plex Media Server and Plex.tv pilot endpoints. |
| 2026-12-05 21:54:51 | [YamlLib](https://www.nuget.org/packages/YamlLib) | 1.0.0 | kthe | A high-performance .NET YAML library for parsing, document editing, and runtime… |
| 2026-12-05 22:11:29 | [Animal.Casino.HousePoker](https://www.nuget.org/packages/Animal.Casino.HousePoker) | 1.0.0 | Gary E. Kellstrom, III | House-banked poker games for MonoGame casino games, on top of Animal.Cards.Poke… |
| 2026-12-05 22:11:36 | [Animal.Casino.VideoPoker](https://www.nuget.org/packages/Animal.Casino.VideoPoker) | 1.0.0 | Gary E. Kellstrom, III | Video poker for MonoGame casino games, on top of Animal.Cards.Poker: deal, hold… |
| 2026-12-05 22:11:44 | [Animal.Cards](https://www.nuget.org/packages/Animal.Cards) | 1.1.0 | Gary E. Kellstrom, III | Playing cards for MonoGame games, on top of Animal: cards, decks, a shuffled mu… |
| 2026-12-05 22:13:31 | [Clueway.ModelContextProtocol](https://www.nuget.org/packages/Clueway.ModelContextProtocol) | 0.2.1 | The Clueway Authors | Clueway for MCP servers built with the MCP C# SDK: one call (.WithClueway) adds… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
