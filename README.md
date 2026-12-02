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

## Latest list — 2026-12-02 11:20 UTC

New packages created between 2026-12-02 10:19 UTC and 2026-12-02 11:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T11-20-21-50477Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 10:19:43 | [InSpace.Nova.Optimizely](https://www.nuget.org/packages/InSpace.Nova.Optimizely) | 0.1.0 | LUNA B.V. | NOVA publishing for Optimizely CMS 12 and 13: map NOVA content to your page and… |
| 2026-12-02 10:24:08 | [GN2.ObjectLinker](https://www.nuget.org/packages/GN2.ObjectLinker) | 1.0.0 | gn2studio | .NET 객체의 속성을 이름과 타입에 따라 자동으로 복사하고, 속성별 매핑과 제외 규칙을 지정할 수 있는 라이브러리입니다. |
| 2026-12-02 10:40:08 | [Elua.Sdk](https://www.nuget.org/packages/Elua.Sdk) | 0.1.0 | 691alpha | Sign in with elua, licences, feedback, achievements and cloud saves, for apps a… |
| 2026-12-02 10:42:20 | [GN2.Authentication.Server](https://www.nuget.org/packages/GN2.Authentication.Server) | 0.1.0 | GN2Studio | OpenIddict server integration and endpoints for browser authorization, device a… |
| 2026-12-02 10:42:34 | [GN2.Authentication.Storage](https://www.nuget.org/packages/GN2.Authentication.Storage) | 0.1.0 | GN2Studio | GN2Identity configuration and operational data contracts for Entity Framework C… |
| 2026-12-02 10:42:39 | [GN2.Authentication.AspNetIdentity](https://www.nuget.org/packages/GN2.Authentication.AspNetIdentity) | 0.1.0 | GN2Studio | ASP.NET Core Identity user claims, roles, and sign-in policy integration for th… |
| 2026-12-02 10:42:45 | [GN2.Authentication](https://www.nuget.org/packages/GN2.Authentication) | 0.1.0 | GN2Studio | Integrates the GN2 OpenIddict server with ASP.NET Core Identity, protocol stora… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
