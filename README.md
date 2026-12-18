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

## Latest list — 2026-12-18 14:19 UTC

New packages created between 2026-12-18 13:22 UTC and 2026-12-18 14:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T14-19-36-915544Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 13:32:27 | [JSdotNet.Generators.C4](https://www.nuget.org/packages/JSdotNet.Generators.C4) | 1.0.22 | Job Schepers | Generates the container, component and code levels of a devbook C4 model from a… |
| 2026-12-18 13:34:53 | [dumpminer](https://www.nuget.org/packages/dumpminer) | 2.0.0 | Dudi Keleti and DumpMiner con… | Explains what went wrong in a .NET memory or crash dump, with the evidence from… |
| 2026-12-18 13:36:49 | [Soenneker.Dictionaries.SingletonKeys.AbsoluteExpiration](https://www.nuget.org/packages/Soenneker.Dictionaries.SingletonKeys.AbsoluteExpiration) | 11.0.1 | Jake Soenneker | A thread-safe keyed singleton dictionary with absolute expiration and bounded c… |
| 2026-12-18 13:40:24 | [PiperLang.Runtime](https://www.nuget.org/packages/PiperLang.Runtime) | 0.1.0 | Mark Timmings | The runtime support for programs compiled from Piper: Option, Result and .NET i… |
| 2026-12-18 13:40:26 | [PiperLang.Build](https://www.nuget.org/packages/PiperLang.Build) | 0.1.0 | Mark Timmings | Compiles a project's .piper files with its C#, so a .NET project can be written… |
| 2026-12-18 13:40:26 | [PiperLang](https://www.nuget.org/packages/PiperLang) | 0.1.0 | Mark Timmings | The Piper compiler: a small, expression-oriented language that transpiles to C#… |
| 2026-12-18 13:42:43 | [Authorisation.Helper](https://www.nuget.org/packages/Authorisation.Helper) | 1.0.1 | AuthorisationHelper | Authorisation Helper methods and services |
| 2026-12-18 13:45:56 | [Nullean.Judy.Turbopuffer](https://www.nuget.org/packages/Nullean.Judy.Turbopuffer) | 0.18.0 | Nullean and contributors | Turbopuffer search targets for Nullean.Judy: rank_by request templates for BM25… |
| 2026-12-18 13:47:55 | [PalDDD.Aot](https://www.nuget.org/packages/PalDDD.Aot) | 6.0.0 | PalDDD | Pal.DDD AOT 核心元包 — 路线 A（NativeAOT 并行验证）：CQRS + 事件日志 + 幂等 + 投影 + 事务 + 序列化 + 压缩抽象… |
| 2026-12-18 13:51:21 | [Nucleo.Repository.EntityFrameworkCore](https://www.nuget.org/packages/Nucleo.Repository.EntityFrameworkCore) | 1.0.0 | RafaelCss | Implementação com Entity Framework Core de Nucleo.Repository (repositório genér… |
| 2026-12-18 13:53:33 | [JwtToken.Authentication](https://www.nuget.org/packages/JwtToken.Authentication) | 1.0.0 | JwtTokenAuthentication | JWT Token Generation and Validation |
| 2026-12-18 13:54:19 | [JwtToken.Configuration](https://www.nuget.org/packages/JwtToken.Configuration) | 1.0.0 | JwtTokenConfiguration | JWT Configuration framework that supports both environment variable and configu… |
| 2026-12-18 13:55:46 | [Cosmospro.Net.NFCom](https://www.nuget.org/packages/Cosmospro.Net.NFCom) | 2026.12.18.1353 | Cosmospro | Biblioteca para emissão da NFCom - Nota Fiscal Fatura de Serviço de Comunicação… |
| 2026-12-18 13:58:25 | [Planwright](https://www.nuget.org/packages/Planwright) | 0.1.0 | Meruto Labs | A planning and scheduling solver for .NET. Describe the rules of a rostering, t… |
| 2026-12-18 14:01:41 | [api-maker-ee-client](https://www.nuget.org/packages/api-maker-ee-client) | 4.8.0 | SAVA Info Systems | Keep your Supabase client of .NET, and run your project on the API Maker engine… |
| 2026-12-18 14:07:49 | [Webority.Email.Outreach.Abstractions](https://www.nuget.org/packages/Webority.Email.Outreach.Abstractions) | 0.120.0 | Webority Technologies | The email records a product's domain layer may link to, with no EF Core and no… |
| 2026-12-18 14:07:53 | [Webority.Email.SendGrid.AspNetCore](https://www.nuget.org/packages/Webority.Email.SendGrid.AspNetCore) | 0.120.0 | Webority Technologies | ASP.NET Core endpoint for the signature-verified SendGrid event webhook (MapWeb… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
