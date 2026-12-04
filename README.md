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

## Latest list — 2026-12-04 14:20 UTC

New packages created between 2026-12-04 13:19 UTC and 2026-12-04 14:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T14-20-43-395936Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 13:20:00 | [StoreBilling.Entitlements](https://www.nuget.org/packages/StoreBilling.Entitlements) | 0.2.0 | StoreBilling contributors | Optional entitlements layer: a catalog of products, entitlements and features,… |
| 2026-12-04 13:20:02 | [StoreBilling.Entitlements.EntityFrameworkCore](https://www.nuget.org/packages/StoreBilling.Entitlements.EntityFrameworkCore) | 0.2.0 | StoreBilling contributors | PostgreSQL storage for StoreBilling.Entitlements through Entity Framework Core:… |
| 2026-12-04 13:20:03 | [StoreBilling.Stripe](https://www.nuget.org/packages/StoreBilling.Stripe) | 0.2.0 | StoreBilling contributors | Stripe support: subscriptions and one-time payments (web), webhook signature ve… |
| 2026-12-04 13:34:21 | [Nextended.Aspire.Hosting.Midway](https://www.nuget.org/packages/Nextended.Aspire.Hosting.Midway) | 10.1.73 | fgilde | Run Midway — a developer debugging proxy that records every request between you… |
| 2026-12-04 13:35:01 | [Payzum](https://www.nuget.org/packages/Payzum) | 0.1.0 | Payzum | Official .NET SDK for the Payzum payment API. Non-custodial crypto and stableco… |
| 2026-12-04 13:40:19 | [Polyglot.Maui](https://www.nuget.org/packages/Polyglot.Maui) | 0.1.0 | PieEatingNinjas | Runtime localization for .NET MAUI apps, with automatically updating XAML bindi… |
| 2026-12-04 13:41:33 | [Animal.Casino.Blackjack](https://www.nuget.org/packages/Animal.Casino.Blackjack) | 1.0.0 | Gary E. Kellstrom, III | Blackjack for MonoGame games, on top of Animal.Casino and Animal.Cards: hand to… |
| 2026-12-04 13:52:27 | [Gas2D.ImGui](https://www.nuget.org/packages/Gas2D.ImGui) | 0.1.0 | Alexander Paterson | Dear ImGui (Hexa.NET.ImGui) for Gas2D: a Yak2D custom Veldrid stage that render… |
| 2026-12-04 14:01:03 | [AlliedBits.LockFob](https://www.nuget.org/packages/AlliedBits.LockFob) | 1.0.0 | Allied Bits Ltd. | Asynchronous locks for .NET: AsyncLock, AsyncKeyedLock, AsyncReaderWriterLock a… |
| 2026-12-04 14:02:17 | [PaddleBilling.NET](https://www.nuget.org/packages/PaddleBilling.NET) | 0.1.0 | Mubbashir Ahmed | Unofficial .NET SDK for the Paddle Billing API. |
| 2026-12-04 14:02:23 | [PaddleBilling.NET.Resilience](https://www.nuget.org/packages/PaddleBilling.NET.Resilience) | 0.1.0 | Mubbashir Ahmed | Polly retry, circuit breaker, and timeout pipeline for the PaddleBilling.NET SD… |
| 2026-12-04 14:04:51 | [TimmieTech.CoreForge.Modular](https://www.nuget.org/packages/TimmieTech.CoreForge.Modular) | 1.0.0 | Timmie Tech | Modular monolith templates for ASP.NET Core: a full solution (Api + Worker host… |
| 2026-12-04 14:05:46 | [Webority.Ui.GeneratedScreens](https://www.nuget.org/packages/Webority.Ui.GeneratedScreens) | 0.200.0 | Webority Technologies | Webority A2UI generated screens: the protocol types, the stored screen catalog… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
