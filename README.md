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

## Latest list — 2026-12-08 07:19 UTC

New packages created between 2026-12-08 06:22 UTC and 2026-12-08 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T07-19-24-541399Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 06:25:34 | [Bluepoint.Razorpay.Android](https://www.nuget.org/packages/Bluepoint.Razorpay.Android) | 1.0.0 | Bluepoint | .NET for Android (formerly Xamarin.Android) Binding Library - Razorpay SDK |
| 2026-12-08 06:38:30 | [NetJs.Microsoft.IdentityModel.Logging](https://www.nuget.org/packages/NetJs.Microsoft.IdentityModel.Logging) | 1.0.13 | Microsoft | Includes Event Source based logging support. |
| 2026-12-08 06:40:37 | [NetJs.Microsoft.IdentityModel.Tokens](https://www.nuget.org/packages/NetJs.Microsoft.IdentityModel.Tokens) | 1.0.13 | Microsoft | Includes types that provide support for SecurityTokens, Cryptographic operation… |
| 2026-12-08 06:40:52 | [NetJs.Microsoft.IdentityModel.JsonWebTokens](https://www.nuget.org/packages/NetJs.Microsoft.IdentityModel.JsonWebTokens) | 1.0.13 | Microsoft | Includes types that provide support for creating, serializing and validating JS… |
| 2026-12-08 06:41:11 | [NetJs.System.IdentityModel.Tokens.Jwt](https://www.nuget.org/packages/NetJs.System.IdentityModel.Tokens.Jwt) | 1.0.13 | Microsoft | Includes types that provide support for creating, serializing and validating JS… |
| 2026-12-08 06:41:13 | [NetJs.Microsoft.AspNetCore.Components.Forms](https://www.nuget.org/packages/NetJs.Microsoft.AspNetCore.Components.Forms) | 1.0.13 | Samson A. | Forms and validation support for Blazor applications. |
| 2026-12-08 06:41:25 | [NetJs.Microsoft.AspNetCore.Components.Web](https://www.nuget.org/packages/NetJs.Microsoft.AspNetCore.Components.Web) | 1.0.13 | Samson A. | Support for rendering ASP.NET Core components for browsers. |
| 2026-12-08 06:41:44 | [AppWeaver.Security.Store.EfCore](https://www.nuget.org/packages/AppWeaver.Security.Store.EfCore) | 1.0.0 | Team AppWeaver | EF Core implementation of the AppWeaver Security store (permission catalog and… |
| 2026-12-08 06:43:52 | [GdNet.RavenDB.DependencyInjection](https://www.nuget.org/packages/GdNet.RavenDB.DependencyInjection) | 7.0.0 | Judah Gabriel Himango | RavenDB.DependencyInjection makes it easy to put your Raven doc store and docum… |
| 2026-12-08 07:02:52 | [DotBlaze.Database.Oracle](https://www.nuget.org/packages/DotBlaze.Database.Oracle) | 1.4.6 | Moh Ali | Oracle Database driver for DotBlaze. |
| 2026-12-08 07:10:44 | [ServiceCatalog](https://www.nuget.org/packages/ServiceCatalog) | 1.1.0 | Service Catalog maintainers | Service Catalog: interactive C4 viewer and editor driven by per-facet config fi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
