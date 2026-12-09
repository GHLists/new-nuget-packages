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

## Latest list — 2026-12-09 22:20 UTC

New packages created between 2026-12-09 21:19 UTC and 2026-12-09 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T22-20-34-211875Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 21:23:32 | [Occcy.Games.Math](https://www.nuget.org/packages/Occcy.Games.Math) | 1.0.0 | Björn Albowitz | Math Functions |
| 2026-12-09 21:26:08 | [IronHive.Host.Turns](https://www.nuget.org/packages/IronHive.Host.Turns) | 0.89.0 | iyulab | IronHive Host Turns - runs an agent loop's turns as IronHive.Host.Protocol even… |
| 2026-12-09 21:29:39 | [Leviasan.SecurityHeaders.Reporting](https://www.nuget.org/packages/Leviasan.SecurityHeaders.Reporting) | 1.0.0 | Oleksandr Rogozin | Reporting API (https://www.w3.org/TR/reporting-1/) support for ASP.NET Core: em… |
| 2026-12-09 21:30:51 | [PaymentProviders.Api.Paddle](https://www.nuget.org/packages/PaymentProviders.Api.Paddle) | 1.0.0 | Roman Lytvyn | .NET client for the Paddle Billing API |
| 2026-12-09 21:36:49 | [Umbraco.Community.Merchello.Testing](https://www.nuget.org/packages/Umbraco.Community.Merchello.Testing) | 3.5.0 | Lee Messenger | Fluent test builders (StoreBuilder, CustomerBuilder, ProductBuilder, BasketBuil… |
| 2026-12-09 21:36:53 | [Umbraco.Community.Merchello.Automate](https://www.nuget.org/packages/Umbraco.Community.Merchello.Automate) | 3.5.0 | Lee Messenger | Native Umbraco Automate integration for Merchello ecommerce on Umbraco v17+. Pr… |
| 2026-12-09 21:36:55 | [Umbraco.Community.Merchello.uSync](https://www.nuget.org/packages/Umbraco.Community.Merchello.uSync) | 3.5.0 | Lee Messenger | uSync companion package for Merchello ecommerce on Umbraco v17+. Synchronizes d… |
| 2026-12-09 21:36:56 | [Umbraco.Community.Merchello.Deploy](https://www.nuget.org/packages/Umbraco.Community.Merchello.Deploy) | 3.5.0 | Lee Messenger | Programmatic UDI artifact connector for Merchello ecommerce on Umbraco v17+. Re… |
| 2026-12-09 21:45:10 | [SharpRTP](https://www.nuget.org/packages/SharpRTP) | 0.9.0 | Lukas Volf | RTP payload formats, of no transport: the packets of an encoded frame, and the… |
| 2026-12-09 21:47:47 | [MetaMask.Blazor.Core](https://www.nuget.org/packages/MetaMask.Blazor.Core) | 1.13.0 | Michiel Post | Lightweight MetaMask Blazor Extension without Nethereum or Newtonsoft.Json depe… |
| 2026-12-09 21:48:36 | [Fisher.Aspire.Hosting](https://www.nuget.org/packages/Fisher.Aspire.Hosting) | 2.0.0 | Jeremy D. Miller | .NET Aspire AppHost hosting helper for Fisher SQLite stores |
| 2026-12-09 21:59:02 | [GMap.NET.Utils](https://www.nuget.org/packages/GMap.NET.Utils) | 2.2.4 | Jurgen De Leon Rodriguez | GMap.NET is an open-source .NET mapping library for Windows Forms, WPF, Avaloni… |
| 2026-12-09 22:01:32 | [Supertext.OrchardCore.Translation](https://www.nuget.org/packages/Supertext.OrchardCore.Translation) | 1.2.0 | Supertext AG | Translate Orchard Core content items into other cultures with Supertext AI tran… |
| 2026-12-09 22:01:40 | [Supertext.Umbraco.Translation](https://www.nuget.org/packages/Supertext.Umbraco.Translation) | 1.2.0 | Supertext AG | Translate Umbraco documents into other languages with Supertext AI, from a "Tra… |
| 2026-12-09 22:04:42 | [Pulumi.Anthropic](https://www.nuget.org/packages/Pulumi.Anthropic) | 0.1.0 | Pulumi | A Pulumi package for managing the Anthropic platform: Claude Managed Agents, sk… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
