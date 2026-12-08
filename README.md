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

## Latest list — 2026-12-08 06:22 UTC

New packages created between 2026-12-08 05:19 UTC and 2026-12-08 06:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T06-22-19-759995Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 05:39:03 | [CodeBrix.Platform.Fonts.NotoCuneiform.OflLicenseForever](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.NotoCuneiform.OflLicenseForever) | 1.0.342.338 | Jeremy Ellis | A .NET 10 redistribution of the Noto Sans Cuneiform font, packaged for the Code… |
| 2026-12-08 05:40:05 | [Universal.Frameworks.CredentialExchange](https://www.nuget.org/packages/Universal.Frameworks.CredentialExchange) | 1.0.0 | Andrew Ong | Format-independent credential exchange, authorization, refresh rotation, and at… |
| 2026-12-08 05:40:16 | [Universal.Frameworks.CredentialExchange.AspNetCore](https://www.nuget.org/packages/Universal.Frameworks.CredentialExchange.AspNetCore) | 1.0.0 | Andrew Ong | Authenticated ASP.NET Core HTTP hosting for the Universal credential exchange p… |
| 2026-12-08 05:40:31 | [Universal.Frameworks.CredentialExchange.SqlServer](https://www.nuget.org/packages/Universal.Frameworks.CredentialExchange.SqlServer) | 1.0.0 | Andrew Ong | Atomic SQL Server and Azure SQL persistence for Universal.Frameworks.Credential… |
| 2026-12-08 05:52:33 | [JEE.PasswordVault](https://www.nuget.org/packages/JEE.PasswordVault) | 1.0.0 | JEE.PasswordVault | Package Description |
| 2026-12-08 05:57:24 | [Meadowlark.Foundation.Web.SignIn](https://www.nuget.org/packages/Meadowlark.Foundation.Web.SignIn) | 0.1.0 | Meadowlark Software | Sign-in through an OpenID Connect provider, such as Microsoft Entra ID, into th… |
| 2026-12-08 06:03:47 | [Alex.Framework.Grpc](https://www.nuget.org/packages/Alex.Framework.Grpc) | 2.2.143 | Alex Lee | Alex gRPC 基础抽象，提供调用上下文、上下文作用域、端点配置、元数据贡献器与异常模型。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
