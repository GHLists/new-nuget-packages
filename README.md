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

## Latest list — 2026-12-03 15:23 UTC

New packages created between 2026-12-03 14:22 UTC and 2026-12-03 15:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T15-23-18-524997Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 14:26:07 | [BlissfulResults](https://www.nuget.org/packages/BlissfulResults) | 0.1.27 | SINC GmbH | Railway-oriented results for .NET with a strongly typed, opinionated failure. |
| 2026-12-03 14:26:46 | [OlegKlimentiev.Calculyator.Bad](https://www.nuget.org/packages/OlegKlimentiev.Calculyator.Bad) | 1.0.0 | OlegKlimentiev | Package Description |
| 2026-12-03 14:37:58 | [Hlibz.OpenApi.Results](https://www.nuget.org/packages/Hlibz.OpenApi.Results) | 2.0.0 | Hlib Zinchenko | Publishes Hlibz.Results' typed errors in OpenAPI documents built with Microsoft… |
| 2026-12-03 14:38:10 | [OpenSilver.SilverlightContrib](https://www.nuget.org/packages/OpenSilver.SilverlightContrib) | 3.4.0 | Userware | SilverlightContrib for Silverlight compiled with OpenSilver |
| 2026-12-03 14:45:05 | [OpenSilver.FloatableWindow](https://www.nuget.org/packages/OpenSilver.FloatableWindow) | 3.4.0 | Userware | This is an adaptation of the ChildWindow control for Silverlight ported to Open… |
| 2026-12-03 14:49:17 | [OpenSilver.ImageTools](https://www.nuget.org/packages/OpenSilver.ImageTools) | 3.4.0 | Userware | ImageTools for OpenSilver is a library, which provides additional functionality… |
| 2026-12-03 15:00:38 | [Arcanic.Endpoints.OpenTelemetry](https://www.nuget.org/packages/Arcanic.Endpoints.OpenTelemetry) | 0.2.0 | Intello Solutions | OpenTelemetry integration for Arcanic.Endpoints: call AddTelemetry() on the end… |
| 2026-12-03 15:01:41 | [ND.FW.SecretManagement.Core](https://www.nuget.org/packages/ND.FW.SecretManagement.Core) | 2.0.2 | Novacis Digital | Azure Key Vault and Azure App Configuration-backed configuration sources for No… |
| 2026-12-03 15:02:25 | [MWTech.DataProtection](https://www.nuget.org/packages/MWTech.DataProtection) | 0.1.0 | MWTech | Bounded persistent data protection with isolated certificate-protected native k… |
| 2026-12-03 15:02:41 | [MWTech.DataProtection.EntityFrameworkCore](https://www.nuget.org/packages/MWTech.DataProtection.EntityFrameworkCore) | 0.1.0 | MWTech | Explicit property protection and safe model binding for Entity Framework Core. |
| 2026-12-03 15:02:48 | [Mavrix.Common.Dataverse.Testing](https://www.nuget.org/packages/Mavrix.Common.Dataverse.Testing) | 2.0.0 | Mavrix.Common.Dataverse.Testi… | In-memory context builders and recording change sets for testing Dataverse cons… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
