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

## Latest list — 2026-12-19 15:21 UTC

New packages created between 2026-12-19 14:21 UTC and 2026-12-19 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T15-21-42-926356Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 14:29:40 | [NeoUIII.Blazor.Shared](https://www.nuget.org/packages/NeoUIII.Blazor.Shared) | 1.0.76 | NeoAdmin | NeoUIII.Blazor 前后端共享契约、DTO、枚举与纯辅助工具。 |
| 2026-12-19 14:34:33 | [NeoUIII.Blazor.Client](https://www.nuget.org/packages/NeoUIII.Blazor.Client) | 1.0.76 | NeoAdmin | NeoUIII.Blazor 客户端 WebAssembly UI 组件库、页面与核心客户端服务。 |
| 2026-12-19 14:35:31 | [NeoUIII.Blazor](https://www.nuget.org/packages/NeoUIII.Blazor) | 1.0.76 | NeoAdmin | NeoUIII.Blazor 的服务端框架核心（Web API、FreeSql 实体与服务）。 |
| 2026-12-19 14:36:25 | [NeoUIII.Templates](https://www.nuget.org/packages/NeoUIII.Templates) | 1.0.76 | NeoAdmin | NeoUIII 的 dotnet new 项目模板，用于快速创建基于 Blazor WebAssembly + Web API、NeoUI 与 FreeSql… |
| 2026-12-19 15:00:37 | [Newsman.Sdk](https://www.nuget.org/packages/Newsman.Sdk) | 1.0.0 | Newsman | SDK for the NewsMAN API V2: email marketing, SMS, transactional email, subscrib… |
| 2026-12-19 15:00:38 | [Newsman.Cli](https://www.nuget.org/packages/Newsman.Cli) | 1.0.0 | Newsman | The NewsMAN command line tool: explore and call the NewsMAN API V2, import subs… |
| 2026-12-19 15:09:35 | [ShrinkItReader](https://www.nuget.org/packages/ShrinkItReader) | 1.0.0 | Hugh Bellamy | A lightweight .NET library for reading ShrinkIt (NuFX) archive files (.shk, .sd… |
| 2026-12-19 15:10:28 | [Newsman.Bridge.AspNetCore](https://www.nuget.org/packages/Newsman.Bridge.AspNetCore) | 1.0.0 | Newsman | NewsMAN for ASP.NET Core: the API client from your configuration, the services… |
| 2026-12-19 15:10:29 | [Newsman.Bridge.MailKit](https://www.nuget.org/packages/Newsman.Bridge.MailKit) | 1.0.0 | Newsman | NewsMAN transport for MailKit: code that sends a MimeMessage through IMailTrans… |
| 2026-12-19 15:10:30 | [Newsman.Bridge.FluentEmail](https://www.nuget.org/packages/Newsman.Bridge.FluentEmail) | 1.0.0 | Newsman | NewsMAN sender for FluentEmail: the emails an application writes with FluentEma… |
| 2026-12-19 15:10:30 | [Newsman.Bridge.Hangfire](https://www.nuget.org/packages/Newsman.Bridge.Hangfire) | 1.0.0 | Newsman | NewsMAN for Hangfire: background jobs that subscribe, unsubscribe, import subsc… |
| 2026-12-19 15:13:23 | [BFC.Bonsai.Sprig.Design](https://www.nuget.org/packages/BFC.Bonsai.Sprig.Design) | 0.2.0 | Bruno Cruz | An ImGui monitor for sprig protocol traffic in Bonsai: a filterable table of th… |
| 2026-12-19 15:13:25 | [BFC.Sprig.Http](https://www.nuget.org/packages/BFC.Sprig.Http) | 0.2.0 | Bruno Cruz | HTTP transport for sprig servers (HttpListener) and clients (HttpClient): reque… |
| 2026-12-19 15:13:34 | [Tellurian.Trains.Dispatch.Diagrams](https://www.nuget.org/packages/Tellurian.Trains.Dispatch.Diagrams) | 5.4.0 | Stefan Fjällemark, Tellurian… | The EBICOS 900 style for the topology diagram of a model railway layout: statio… |
| 2026-12-19 15:15:42 | [AlibabaCloud.SDK.QwenB2BChat20261219](https://www.nuget.org/packages/AlibabaCloud.SDK.QwenB2BChat20261219) | 1.0.0 | Alibaba Cloud | Alibaba Cloud QwenB2BChat (20261219) SDK Library for .NET |
| 2026-12-19 15:15:48 | [SlopIfc](https://www.nuget.org/packages/SlopIfc) | 0.2.2 | SlopIfc | Native IFC parsing and prepared geometry for .NET. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
