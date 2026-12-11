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

## Latest list — 2026-12-11 16:21 UTC

New packages created between 2026-12-11 15:18 UTC and 2026-12-11 16:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T16-21-54-967925Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 15:21:12 | [DotnetPackaging.Arch](https://www.nuget.org/packages/DotnetPackaging.Arch) | 10.1.51 | SuperJMN | Sweatless application distributing experience |
| 2026-12-11 15:24:51 | [Stackfork.Hosting](https://www.nuget.org/packages/Stackfork.Hosting) | 0.1.0 | Dmitry Kravchuk | Aspire AppHost support for stackfork: run the same stack as main or as an isola… |
| 2026-12-11 15:37:30 | [FluentEndpoints](https://www.nuget.org/packages/FluentEndpoints) | 0.1.0 | Dmitry Zhukovsky | Source-generated, AOT-friendly endpoints for ASP.NET Core: one class per endpoi… |
| 2026-12-11 15:37:31 | [FluentEndpoints.Validation](https://www.nuget.org/packages/FluentEndpoints.Validation) | 0.1.0 | Dmitry Zhukovsky | Allocation-light, AOT-safe validators with a fluent rule API, independent of AS… |
| 2026-12-11 15:48:26 | [ArielEspinoza.Notifications](https://www.nuget.org/packages/ArielEspinoza.Notifications) | 1.0.0 | Ariel Espinoza | Core notification dispatcher and dependency injection extensions for ArielEspin… |
| 2026-12-11 15:48:27 | [ArielEspinoza.Notifications.Slack](https://www.nuget.org/packages/ArielEspinoza.Notifications.Slack) | 1.0.0 | Ariel Espinoza | Slack channel for ArielEspinoza.Notifications, posting messages through the Sla… |
| 2026-12-11 15:48:27 | [ArielEspinoza.Notifications.Abstractions](https://www.nuget.org/packages/ArielEspinoza.Notifications.Abstractions) | 1.0.0 | Ariel Espinoza | Core abstractions, interfaces, and contracts for the ArielEspinoza.Notification… |
| 2026-12-11 15:48:28 | [ArielEspinoza.Notifications.MailKit](https://www.nuget.org/packages/ArielEspinoza.Notifications.MailKit) | 1.0.0 | Ariel Espinoza | MailKit SMTP email channel implementation for ArielEspinoza.Notifications. |
| 2026-12-11 15:48:28 | [ArielEspinoza.Notifications.SignalR](https://www.nuget.org/packages/ArielEspinoza.Notifications.SignalR) | 1.0.0 | Ariel Espinoza | Real-time broadcast notification channel using ASP.NET Core SignalR for ArielEs… |
| 2026-12-11 15:48:29 | [ArielEspinoza.Notifications.EntityFrameworkCore](https://www.nuget.org/packages/ArielEspinoza.Notifications.EntityFrameworkCore) | 1.0.0 | Ariel Espinoza | Entity Framework Core database persistence channel for ArielEspinoza.Notificati… |
| 2026-12-11 16:02:12 | [Sphere10.Framework.Web.Notion](https://www.nuget.org/packages/Sphere10.Framework.Web.Notion) | 3.2.4 | Herman Schoenfeld | Notion API clients for .NET: the official version 1 API (pages, blocks, databas… |
| 2026-12-11 16:03:18 | [Prawnwire](https://www.nuget.org/packages/Prawnwire) | 0.1.0 | Prawnwire | The official .NET client for the Prawnwire email API: sending, activity, suppre… |
| 2026-12-11 16:08:13 | [ArielEspinoza.Bones](https://www.nuget.org/packages/ArielEspinoza.Bones) | 0.2.0 | Ariel Espinoza | CLI for creating the skeleton of .NET repositories (single- or multi-package) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
