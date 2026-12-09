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

## Latest list — 2026-12-09 13:21 UTC

New packages created between 2026-12-09 12:21 UTC and 2026-12-09 13:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T13-21-18-81856Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 12:27:07 | [Starnet.MontenegroTaxationAuthority.Common](https://www.nuget.org/packages/Starnet.MontenegroTaxationAuthority.Common) | 1.0.0 | Starnet.MontenegroTaxationAut… | Package Description |
| 2026-12-09 12:27:27 | [Starnet.MontenegroTaxationAuthority.WebApi.ServiceModel](https://www.nuget.org/packages/Starnet.MontenegroTaxationAuthority.WebApi.ServiceModel) | 1.0.0 | Starnet.MontenegroTaxationAut… | Package Description |
| 2026-12-09 12:37:57 | [ArcSharp.Sdk](https://www.nuget.org/packages/ArcSharp.Sdk) | 0.1.0-dev | bolorundurowb | MSBuild SDK that builds ArcSharp programs into native executables with dotnet b… |
| 2026-12-09 12:40:56 | [TFW.TFWInterfaces](https://www.nuget.org/packages/TFW.TFWInterfaces) | 10.0.0 | PhilJPearson_TFW | Interface definitions for TFW Applications |
| 2026-12-09 12:41:40 | [Antmicro.Xwt.WPF](https://www.nuget.org/packages/Antmicro.Xwt.WPF) | 1.0.0 | Lluis Sanchez, Antmicro | Xwt is a cross-platform UI toolkit for creating desktop applications with .NET… |
| 2026-12-09 12:53:13 | [DotNetAgentSurface.Cap](https://www.nuget.org/packages/DotNetAgentSurface.Cap) | 0.1.133-preview | dotnet-agent-surface contribu… | Exposes DotNetCore.CAP publishing and direct consumer execution through a DotNe… |
| 2026-12-09 12:57:37 | [Sevencat.SharpBoot](https://www.nuget.org/packages/Sevencat.SharpBoot) | 0.1.0 | sevencat | Spring Boot 风格的 .NET IoC 注解框架：注解集合、容器无关 SPI、SpEL 表达式引擎、装配编排与 Microsoft.Extensio… |
| 2026-12-09 12:57:40 | [Sevencat.SharpBoot.Autofac](https://www.nuget.org/packages/Sevencat.SharpBoot.Autofac) | 0.1.0 | sevencat | SharpBoot 的 Autofac 后端：Autofac 以 ILRepack 内部化内嵌，对外不暴露任何 Autofac 类型。配置适配层位于门面包 S… |
| 2026-12-09 12:57:44 | [Sevencat.SharpBoot.DryIoc](https://www.nuget.org/packages/Sevencat.SharpBoot.DryIoc) | 0.1.0 | sevencat | SharpBoot 的 DryIoc 后端实现。DryIoc 以源码形式内嵌（public 类型已为 internal），对外不暴露任何 DryIoc 类型。… |
| 2026-12-09 12:57:47 | [Sevencat.SharpBoot.Autofac.Host](https://www.nuget.org/packages/Sevencat.SharpBoot.Autofac.Host) | 0.1.0 | sevencat | SharpBoot 的 Autofac + 宿主合成包：一个 dll 内含 Autofac 后端（内部化）与 Generic Host / ASP.NET C… |
| 2026-12-09 12:57:51 | [Sevencat.SharpBoot.DryIoc.Host](https://www.nuget.org/packages/Sevencat.SharpBoot.DryIoc.Host) | 0.1.0 | sevencat | SharpBoot 的 DryIoc + 宿主合成包：一个 dll 内含 DryIoc 后端（源码内嵌）与 Generic Host / ASP.NET Co… |
| 2026-12-09 13:00:05 | [Tegl.Optional](https://www.nuget.org/packages/Tegl.Optional) | 5.0.0 | Bao Do,Nils Lück | A robust option/maybe type for C#: Option<T> and Option<T, TException> with syn… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
