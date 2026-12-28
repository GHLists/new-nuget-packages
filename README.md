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

## Latest list — 2026-12-28 20:19 UTC

New packages created between 2026-12-28 19:20 UTC and 2026-12-28 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T20-19-23-487211Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 19:21:18 | [logira-sdk-csharp](https://www.nuget.org/packages/logira-sdk-csharp) | 0.1.0 | Logira | Official .NET client library for Logira |
| 2026-12-28 19:24:30 | [Com.Mauimazing.SignInWithGoogle](https://www.nuget.org/packages/Com.Mauimazing.SignInWithGoogle) | 0.1.0 | mauimazing | Sign in with Google for .NET MAUI without Firebase: the Google sign-in sheet on… |
| 2026-12-28 19:24:52 | [Com.Mauimazing.SignInWithApple](https://www.nuget.org/packages/Com.Mauimazing.SignInWithApple) | 0.1.0 | mauimazing | Sign in with Apple for .NET MAUI: the sign-in sheet of the system on iOS and Ma… |
| 2026-12-28 19:33:18 | [ArchGuard.Net.Cli](https://www.nuget.org/packages/ArchGuard.Net.Cli) | 1.1.0 | PKSoftLibs | Scan compiled .NET assemblies without writing tests. Detect architecture violat… |
| 2026-12-28 19:44:54 | [AWSSDK.KiroAdmin](https://www.nuget.org/packages/AWSSDK.KiroAdmin) | 4.1.100 | Amazon Web Services | The Amazon Web Services SDK for .NET - Kiro Admin |
| 2026-12-28 19:53:13 | [DoughnutsPublishing.H2DB.Data](https://www.nuget.org/packages/DoughnutsPublishing.H2DB.Data) | 2026.12.28.5 | S. Doug Hunt | ADO.NET provider for H2 databases, on top of the pure .NET DoughnutsPublishing.… |
| 2026-12-28 19:53:15 | [DoughnutsPublishing.H2DB.EntityFrameworkCore](https://www.nuget.org/packages/DoughnutsPublishing.H2DB.EntityFrameworkCore) | 2026.12.28.5 | S. Doug Hunt | Entity Framework Core 10 provider for H2 databases: options.UseH2(connectionStr… |
| 2026-12-28 19:55:43 | [CushtyApps](https://www.nuget.org/packages/CushtyApps) | 0.2.1 | Kasper Eklander | Runs a CushtyUI app from a single C# file, on the desktop or in the iOS simulat… |
| 2026-12-28 19:55:44 | [CushtyMaui](https://www.nuget.org/packages/CushtyMaui) | 0.2.1 | Kasper Eklander | Renders .NET MAUI apps with CushtyUI, on Windows, Linux and macOS. |
| 2026-12-28 20:07:35 | [CushtyMaui.Templates](https://www.nuget.org/packages/CushtyMaui.Templates) | 0.2.1 | Kasper Eklander | dotnet new templates for apps drawn by CushtyUI on the desktop and iOS: a .NET… |
| 2026-12-28 20:09:37 | [Com.Mauimazing.Payments](https://www.nuget.org/packages/Com.Mauimazing.Payments) | 0.1.0 | mauimazing | Apple Pay and Google Pay for .NET MAUI: the payment sheet of Google Pay on Andr… |
| 2026-12-28 20:09:50 | [Dashkora.Maps](https://www.nuget.org/packages/Dashkora.Maps) | 0.0.5-beta | Dashkora | Dashkora ready-made maps: world countries, provinces and districts. Bundled in… |
| 2026-12-28 20:10:17 | [Dashkora.MySql](https://www.nuget.org/packages/Dashkora.MySql) | 0.0.5-beta | Dashkora | Dashkora MySQL and MariaDB provider: SQL dialect, read-only query executor (MyS… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
