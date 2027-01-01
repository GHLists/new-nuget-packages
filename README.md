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

## Latest list — 2027-01-01 02:19 UTC

New packages created between 2027-01-01 01:20 UTC and 2027-01-01 02:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T02-19-29-20637Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 01:24:22 | [Pomme.QuartzCore](https://www.nuget.org/packages/Pomme.QuartzCore) | 0.3.0 | Alexandre Mutel | Quartz Core, Core Video and IOSurface bindings for .NET on macOS, without AppKi… |
| 2027-01-01 01:36:37 | [LvdouTts](https://www.nuget.org/packages/LvdouTts) | 1.0.0 | oniemiddle | Pure C# (net11.0) port of the lvdou-tts (绿豆 TTS) engine and its Mandarin graphe… |
| 2027-01-01 01:36:38 | [LvdouTts.Playback.Eqx](https://www.nuget.org/packages/LvdouTts.Playback.Eqx) | 1.0.0 | oniemiddle | Playback extension for LvdouTts backed by EQXMedia's cross-platform System.Medi… |
| 2027-01-01 01:42:05 | [OSK.Petra.Audio](https://www.nuget.org/packages/OSK.Petra.Audio) | 0.1.0 | BlankDev117 | Provides an engine-agnostic system for playing audio in a game or application,… |
| 2027-01-01 01:42:05 | [OSK.Petra.Godot.Audio](https://www.nuget.org/packages/OSK.Petra.Godot.Audio) | 0.1.0 | BlankDev117 | Provides the Godot integration for OSK.Petra.Audio, with a node that plays the… |
| 2027-01-01 01:43:28 | [Icod.Expressions](https://www.nuget.org/packages/Icod.Expressions) | 1.0.0 | Timothy J. Bruce | Dependency-free, managed GNU and POSIX (BRE/ERE) regular expression engine for… |
| 2027-01-01 01:54:26 | [ShipLean.Backups](https://www.nuget.org/packages/ShipLean.Backups) | 0.1.1 | ShipLean | Scheduled, encrypted backups for self-hosted .NET apps: a database and its file… |
| 2027-01-01 01:54:26 | [ShipLean.Backups.Testing](https://www.nuget.org/packages/ShipLean.Backups.Testing) | 0.1.1 | ShipLean | NUnit contract tests and in-memory doubles for apps that use ShipLean.Backups:… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
