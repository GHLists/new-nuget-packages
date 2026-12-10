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

## Latest list — 2026-12-10 15:19 UTC

New packages created between 2026-12-10 14:19 UTC and 2026-12-10 15:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T15-19-24-942107Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 14:25:03 | [Ekom.AI.U18](https://www.nuget.org/packages/Ekom.AI.U18) | 1.1.0 | Vettvangur | Read-only Ekom order tools for Umbraco AI on Umbraco 18. |
| 2026-12-10 14:25:25 | [Ekom.AI.U19](https://www.nuget.org/packages/Ekom.AI.U19) | 1.1.0 | Vettvangur | Read-only Ekom order tools for Umbraco AI on Umbraco 19. |
| 2026-12-10 14:44:33 | [MessageX.Core](https://www.nuget.org/packages/MessageX.Core) | 0.1.0 | Przemyslaw Klys | Provider-neutral messaging contracts, delivery results, capabilities, and error… |
| 2026-12-10 14:44:35 | [MessageX.Discord](https://www.nuget.org/packages/MessageX.Discord) | 0.1.0 | Przemyslaw Klys | Discord webhook, bot REST, embed, attachment, and interaction-signature support… |
| 2026-12-10 14:44:37 | [MessageX.Hosting](https://www.nuget.org/packages/MessageX.Hosting) | 0.1.0 | Przemyslaw Klys | Host-neutral inbound event routing and handler contracts for MessageX. |
| 2026-12-10 14:44:38 | [MessageX.Discord.Hosting](https://www.nuget.org/packages/MessageX.Discord.Hosting) | 0.1.0 | Przemyslaw Klys | Verified Discord interaction and durable hosting adapters for MessageX. |
| 2026-12-10 14:44:40 | [MessageX.Hosting.AspNetCore](https://www.nuget.org/packages/MessageX.Hosting.AspNetCore) | 0.1.0 | Przemyslaw Klys | Provider-neutral bounded ingress and dispatch hosting for MessageX ASP.NET Core… |
| 2026-12-10 14:44:41 | [MessageX.Discord.Hosting.AspNetCore](https://www.nuget.org/packages/MessageX.Discord.Hosting.AspNetCore) | 0.1.0 | Przemyslaw Klys | Thin verified Discord interaction endpoint adapter for MessageX ASP.NET Core ho… |
| 2026-12-10 14:44:43 | [MessageX.Persistence.DbaClientX](https://www.nuget.org/packages/MessageX.Persistence.DbaClientX) | 0.1.0 | Przemyslaw Klys | DbaClientX-backed durable inbox and transactional outbox for MessageX. |
| 2026-12-10 14:44:45 | [MessageX.Slack](https://www.nuget.org/packages/MessageX.Slack) | 0.1.0 | Przemyslaw Klys | Slack incoming-webhook, Web API, and Block Kit messaging for MessageX. |
| 2026-12-10 14:44:46 | [MessageX.Slack.Hosting](https://www.nuget.org/packages/MessageX.Slack.Hosting) | 0.1.0 | Przemyslaw Klys | Verified Slack Events API, interaction, and durable hosting adapters for Messag… |
| 2026-12-10 14:44:48 | [MessageX.Slack.Hosting.AspNetCore](https://www.nuget.org/packages/MessageX.Slack.Hosting.AspNetCore) | 0.1.0 | Przemyslaw Klys | Thin verified Slack HTTP endpoint adapter for MessageX ASP.NET Core hosts. |
| 2026-12-10 14:44:49 | [MessageX.Teams](https://www.nuget.org/packages/MessageX.Teams) | 0.1.0 | Przemyslaw Klys | Microsoft Teams message composition and delivery for MessageX. |
| 2026-12-10 14:44:51 | [MessageX.Teams.Hosting.AspNetCore](https://www.nuget.org/packages/MessageX.Teams.Hosting.AspNetCore) | 0.1.0 | Przemyslaw Klys | Thin Microsoft Teams SDK hosting adapter for MessageX. |
| 2026-12-10 14:48:13 | [ContentIntelligence.Optimizely](https://www.nuget.org/packages/ContentIntelligence.Optimizely) | 0.3.0 | Putte Arvfors | Matomo analytics inside Optimizely CMS 13: a site dashboard and an Insights gad… |
| 2026-12-10 14:58:26 | [Growcreate.Guides](https://www.nuget.org/packages/Growcreate.Guides) | 0.0.0-alpha | James Dimmer | Guides for Umbraco to assist content editors |
| 2026-12-10 14:59:37 | [CleanupMonsterX](https://www.nuget.org/packages/CleanupMonsterX) | 0.1.3 | CleanupMonsterX | CleanupMonsterX policy and planning engine. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
