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

## Latest list — 2026-12-18 22:22 UTC

New packages created between 2026-12-18 21:21 UTC and 2026-12-18 22:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T22-22-11-597924Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 21:29:41 | [ROBdk97.ScLocalTelemetry](https://www.nuget.org/packages/ROBdk97.ScLocalTelemetry) | 1.0.0 | ROBdk97 | Experimental, unofficial .NET client for Star Citizen's local gRPC telemetry se… |
| 2026-12-18 21:30:23 | [Rampsend](https://www.nuget.org/packages/Rampsend) | 0.1.0 | Rampsend | Official .NET client for the Rampsend email API: send email, manage profiles, l… |
| 2026-12-18 21:40:54 | [C_NuGetLibrary](https://www.nuget.org/packages/C_NuGetLibrary) | 1.0.0 | Student | Библиотека для демонстрации public и internal |
| 2026-12-18 21:44:05 | [KPI.Core](https://www.nuget.org/packages/KPI.Core) | 0.1.0 | Igor Sikorsky Kyiv Polytechni… | Core notions shared by the KPI services: the study group, transliteration, stud… |
| 2026-12-18 21:48:51 | [BibleIO.References.Cli](https://www.nuget.org/packages/BibleIO.References.Cli) | 2.0.0 | BibleIO | Command-line parser for multilingual Bible references and passages: text, JSON,… |
| 2026-12-18 21:48:51 | [BibleIO.References](https://www.nuget.org/packages/BibleIO.References) | 2.0.0 | BibleIO | Parse, format, serialize, and extract multilingual Bible references and rich pa… |
| 2026-12-18 21:51:02 | [AppUp](https://www.nuget.org/packages/AppUp) | 2.0.0 | LyuVV | A .NET library for checking, downloading and installing application updates. |
| 2026-12-18 22:01:06 | [LgSoundbarClient](https://www.nuget.org/packages/LgSoundbarClient) | 1.0.2 | Neil Colvin | Independent local network control library for compatible LG soundbars. |
| 2026-12-18 22:01:20 | [LgWebOsClient](https://www.nuget.org/packages/LgWebOsClient) | 1.0.2 | Neil Colvin | Independent local network control library for LG webOS televisions. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
