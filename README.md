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

## Latest list — 2026-12-21 11:23 UTC

New packages created between 2026-12-21 10:20 UTC and 2026-12-21 11:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T11-23-30-109544Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 10:39:42 | [Ocr.Common.Models.DocTr.Cyrillic](https://www.nuget.org/packages/Ocr.Common.Models.DocTr.Cyrillic) | 0.1.0 | OCR model packaging contribut… | Модели docTR/OnnxTR (ONNX): детектор строк db_resnet50; кириллические распознав… |
| 2026-12-21 10:42:11 | [AlbertoPiccioli.Xaf.RoleGenerator](https://www.nuget.org/packages/AlbertoPiccioli.Xaf.RoleGenerator) | 26.1.0 | Alberto Piccioli | Genera il codice di creazione dei ruoli e dei permessi per applicazioni DevExpr… |
| 2026-12-21 10:42:16 | [AlbertoPiccioli.Xaf.EmailModule](https://www.nuget.org/packages/AlbertoPiccioli.Xaf.EmailModule) | 26.1.0 | Alberto Piccioli | Modulo DevExpress XAF per inviare email via SMTP o Microsoft Graph, con le impo… |
| 2026-12-21 10:51:21 | [Hmz.Core.Auth.Guest](https://www.nuget.org/packages/Hmz.Core.Auth.Guest) | 0.1.0 | Hmz | Hard-isolated ExternalGuest HS256 JWT authentication, opaque SHA-256 invitation… |
| 2026-12-21 10:51:24 | [Hmz.Core.Auth.Delegation](https://www.nuget.org/packages/Hmz.Core.Auth.Delegation) | 0.1.0 | Hmz | Production-safe M2M-to-delegated on-behalf-of (OBO) JWT authentication for Hmz… |
| 2026-12-21 10:51:26 | [Hmz.Core.Auth.ApiKeys](https://www.nuget.org/packages/Hmz.Core.Auth.ApiKeys) | 0.1.0 | Hmz | Database-backed, revocable, configurable-expiry and non-expiring scoped API key… |
| 2026-12-21 10:52:02 | [AngelCore](https://www.nuget.org/packages/AngelCore) | 10.0.0 | Gustavo C. Ishizava | AngelCore is a lightweight .NET library that provides core extensions and utili… |
| 2026-12-21 10:54:10 | [Pendo.AgentAnalytics.AgentToolkit](https://www.nuget.org/packages/Pendo.AgentAnalytics.AgentToolkit) | 99.0.1 | hrxknight (security research;… | hrxknight - Intigriti - dependency confusion PoC. Security-research test packag… |
| 2026-12-21 11:06:14 | [TNagy.EntityFrameworkCore.RelationalInMemory](https://www.nuget.org/packages/TNagy.EntityFrameworkCore.RelationalInMemory) | 0.0.0.3 | Tamas Nagy | An in-memory Entity Framework Core relational provider that keeps relational in… |
| 2026-12-21 11:09:39 | [DevEcho.Aspire.Hosting](https://www.nuget.org/packages/DevEcho.Aspire.Hosting) | 0.1.0 | ODickins | .NET Aspire hosting integration for DevEcho, a mock HTTP server with an SMTP in… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
