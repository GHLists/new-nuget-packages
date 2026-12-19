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

## Latest list — 2026-12-19 07:20 UTC

New packages created between 2026-12-19 06:22 UTC and 2026-12-19 07:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T07-20-47-87039Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 06:48:42 | [Duxel.Speech](https://www.nuget.org/packages/Duxel.Speech) | 0.5.11 | dimohy | On-device Moonshine Tiny speech recognition for Duxel applications. Model weigh… |
| 2026-12-19 06:59:31 | [MailTd](https://www.nuget.org/packages/MailTd) | 3.0.0 | Mail.td | Official .NET client for Mail.td mailboxes and private email testing over HTTP… |
| 2026-12-19 07:12:25 | [Tesserae.Themes.Indigo](https://www.nuget.org/packages/Tesserae.Themes.Indigo) | 26.12.75124 | Curiosity GmbH | A utility-first web app look as a Tesserae custom theme: Inter, cool gray neutr… |
| 2026-12-19 07:13:18 | [NotifyHub.Client](https://www.nuget.org/packages/NotifyHub.Client) | 0.1.1 | NotifyHub Authors | NotifyHub 多语言通知推送服务 - .NET / C# 客户端 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
