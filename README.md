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

## Latest list — 2026-12-06 06:20 UTC

New packages created between 2026-12-06 05:19 UTC and 2026-12-06 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T06-20-07-081756Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 05:36:37 | [Loyaltte](https://www.nuget.org/packages/Loyaltte) | 0.1.1 | Loyaltte | The Loyaltte server SDK for .NET: record bills and returns, look customers up,… |
| 2026-12-06 05:37:59 | [BlueRaiz.Integrati.Client.EntityFrameworkCore](https://www.nuget.org/packages/BlueRaiz.Integrati.Client.EntityFrameworkCore) | 0.5.2 | BlueRaiz | Transactional outbox for Integrati: messages saved with your EF Core changes ar… |
| 2026-12-06 05:38:01 | [BlueRaiz.Integrati.Client](https://www.nuget.org/packages/BlueRaiz.Integrati.Client) | 0.5.2 | BlueRaiz | Client for the Integrati hub: publish events, send and answer commands, read in… |
| 2026-12-06 05:38:04 | [BlueRaiz.Integrati.Client.AspNetCore](https://www.nuget.org/packages/BlueRaiz.Integrati.Client.AspNetCore) | 0.5.2 | BlueRaiz | Describe an ASP.NET Core app to Integrati from its code: the manifest is built… |
| 2026-12-06 05:39:22 | [Webority.Social.Notices](https://www.nuget.org/packages/Webority.Social.Notices) | 0.40.0 | Webority Technologies | Sends Webority.Social alerts and draft review requests as Webority.Notices staf… |
| 2026-12-06 05:54:02 | [Serilog.Sinks.Lookout](https://www.nuget.org/packages/Serilog.Sinks.Lookout) | 0.1.0 | fantakim | A Serilog sink that writes events to Lookout over HTTP/HTTPS. |
| 2026-12-06 05:59:11 | [Gtk4.WinUI](https://www.nuget.org/packages/Gtk4.WinUI) | 1.0.0.26340 | Microsoft, Piero Viano | Meta-package: add one PackageReference to run an existing WinUI 3 app on GTK 4… |
| 2026-12-06 05:59:41 | [Gtk4.WinUI.Foundation](https://www.nuget.org/packages/Gtk4.WinUI.Foundation) | 1.0.0.26340 | Microsoft, Piero Viano | Package Description |
| 2026-12-06 06:00:57 | [Gtk4.WinUI.Xaml](https://www.nuget.org/packages/Gtk4.WinUI.Xaml) | 1.0.0.26340 | Microsoft, Piero Viano | Package Description |
| 2026-12-06 06:06:05 | [Webority.Outbox.Admin](https://www.nuget.org/packages/Webority.Outbox.Admin) | 0.20.0 | Webority Technologies | Admin endpoints for stuck outbox messages: the stuck count by queue, the stuck… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
