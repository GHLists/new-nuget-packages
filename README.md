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

## Latest list — 2026-12-15 07:21 UTC

New packages created between 2026-12-15 06:19 UTC and 2026-12-15 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T07-21-40-771421Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 06:30:34 | [TrKit](https://www.nuget.org/packages/TrKit) | 0.5.0 | akiciemir | Turkish text hygiene: correct I/ı casing, cleaning, ASCII folding, slugs, mojib… |
| 2026-12-15 06:32:13 | [SharpCN](https://www.nuget.org/packages/SharpCN) | 1.0.0 | thecapt1917 | SharpCN-UI: Modern shadcn/ui inspired UI component library for C# WPF (.NET 10+… |
| 2026-12-15 06:32:15 | [SharpCN.Icons](https://www.nuget.org/packages/SharpCN.Icons) | 1.0.0 | thecapt1917 | Optional expanded Lucide vector icon pack for SharpCN-UI WPF with zero third-pa… |
| 2026-12-15 06:38:43 | [Sipk.Notifikasi.Client](https://www.nuget.org/packages/Sipk.Notifikasi.Client) | 1.8.0 | PSI | Klien HTTP untuk mengirim email lewat service notifikasi SIPK (POST /api/emails… |
| 2026-12-15 06:41:39 | [Kurii.LoupeMediaBox](https://www.nuget.org/packages/Kurii.LoupeMediaBox) | 1.0.0 | Kurii | The LoupeMediaBox core for .NET: a picture box for images, video and audio (zoo… |
| 2026-12-15 06:41:41 | [Kurii.LoupeMediaBox.Wpf](https://www.nuget.org/packages/Kurii.LoupeMediaBox.Wpf) | 1.0.0 | Kurii | LoupeMediaBox as a WPF control: images, video and audio with zoom, pan, layers… |
| 2026-12-15 06:41:43 | [Kurii.LoupeMediaBox.WinForms](https://www.nuget.org/packages/Kurii.LoupeMediaBox.WinForms) | 1.0.0 | Kurii | LoupeMediaBox as a Windows Forms control: images, video and audio with zoom, pa… |
| 2026-12-15 06:41:44 | [Kurii.LoupeMediaBox.Avalonia](https://www.nuget.org/packages/Kurii.LoupeMediaBox.Avalonia) | 1.0.0 | Kurii | LoupeMediaBox as an Avalonia control (Windows, Linux): images, video and audio… |
| 2026-12-15 06:42:32 | [Naqel.Abstractions](https://www.nuget.org/packages/Naqel.Abstractions) | 1.0.0-preview | Proless | The contracts of Naqel: sources, targets, resolvers and storage for transfers,… |
| 2026-12-15 06:47:55 | [Naqel.Plugin.Http](https://www.nuget.org/packages/Naqel.Plugin.Http) | 0.1.3-preview | Proless | Downloads and uploads over HTTP and HTTPS, with parallel parts and resuming. |
| 2026-12-15 06:48:25 | [Naqel.Plugin.BitTorrent](https://www.nuget.org/packages/Naqel.Plugin.BitTorrent) | 0.1.3-preview | Proless | Downloads magnet links and torrent files over BitTorrent, and seeds them, with… |
| 2026-12-15 06:58:46 | [Gasco_Khazeen_C4C](https://www.nuget.org/packages/Gasco_Khazeen_C4C) | 1.0.0 | Gasco | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
