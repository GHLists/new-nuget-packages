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

## Latest list — 2026-12-17 04:21 UTC

New packages created between 2026-12-17 03:19 UTC and 2026-12-17 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T04-21-16-593675Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 03:21:45 | [Xcalibur.Weather.Analysis](https://www.nuget.org/packages/Xcalibur.Weather.Analysis) | 1.0.0 | Joshua Arzt | A .NET weather analysis library that determines reliable current conditions fro… |
| 2026-12-17 03:22:27 | [Patterns.Common.Types](https://www.nuget.org/packages/Patterns.Common.Types) | 1.0.2542.5125 | Matthew Hancock | Small types shared by every Patterns package, with no dependencies: OptionValue… |
| 2026-12-17 03:22:38 | [Patterns.Common.Generators](https://www.nuget.org/packages/Patterns.Common.Generators) | 0.1.2542.5122 | Matthew Hancock | What any Patterns source generator needs and no generator owns: an indented cod… |
| 2026-12-17 03:25:25 | [RoFMLogger](https://www.nuget.org/packages/RoFMLogger) | 1.0.0 | alarmclock-kisser | High-performance, thread-safe rolling file memory logger for .NET applications… |
| 2026-12-17 03:51:51 | [Hoie.Database.Client](https://www.nuget.org/packages/Hoie.Database.Client) | 0.1.8 | hoiekim | The C# client for the database server |
| 2026-12-17 03:51:53 | [Hoie.Database](https://www.nuget.org/packages/Hoie.Database) | 0.1.8 | hoiekim | The database held in the application's own process, through the C# client |
| 2026-12-17 03:53:18 | [Patterns.Messaging.Sms](https://www.nuget.org/packages/Patterns.Messaging.Sms) | 0.1.2542.6989 | Matthew Hancock | The explicit, unopinionated SMS sender seam: ISmsSender (one message to one E.1… |
| 2026-12-17 03:54:22 | [Patterns.Messaging.Sms.Twilio](https://www.nuget.org/packages/Patterns.Messaging.Sms.Twilio) | 0.1.2542.7023 | Matthew Hancock | The Twilio adapter for Patterns.Messaging.Sms: ISmsProvider "Twilio" over the T… |
| 2026-12-17 03:54:27 | [Patterns.Messaging.Sms.Telnyx](https://www.nuget.org/packages/Patterns.Messaging.Sms.Telnyx) | 0.1.2542.7022 | Matthew Hancock | The Telnyx adapter for Patterns.Messaging.Sms: ISmsProvider "Telnyx" over the T… |
| 2026-12-17 03:56:33 | [TlsClient](https://www.nuget.org/packages/TlsClient) | 1.0.0 | TlsClient contributors | Pure C# HTTPS client with browser-like TLS and HTTP/2 fingerprints (Firefox / C… |
| 2026-12-17 04:01:42 | [JackdawEngine.FosterAudio](https://www.nuget.org/packages/JackdawEngine.FosterAudio) | 0.2.0 | Lyfeless | An extension for loading and playing sounds in Jackdaw games using the Foster.A… |
| 2026-12-17 04:16:03 | [Nox.Addit](https://www.nuget.org/packages/Nox.Addit) | 1.0.0 | Nox | NoxAddit: custom-drawn WinForms UI controls that follow the NoxGrid color schem… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
