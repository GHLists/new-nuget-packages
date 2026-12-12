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

## Latest list — 2026-12-12 17:22 UTC

New packages created between 2026-12-12 16:21 UTC and 2026-12-12 17:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T17-22-22-754561Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 16:22:39 | [AutoTicket.Extensions.Logging](https://www.nuget.org/packages/AutoTicket.Extensions.Logging) | 1.2.2 | Solutions Group Unlimited LLC | ILogger provider that sends error events to the AutoTicket service, which turns… |
| 2026-12-12 16:23:05 | [AutoTicket.Logging.Core](https://www.nuget.org/packages/AutoTicket.Logging.Core) | 1.2.2 | Solutions Group Unlimited LLC | The shared engine of the AutoTicket logging plug-ins for NLog and Microsoft.Ext… |
| 2026-12-12 16:23:28 | [AutoTicket.NLog](https://www.nuget.org/packages/AutoTicket.NLog) | 1.2.2 | Solutions Group Unlimited LLC | NLog target that sends error events to the AutoTicket service, which turns them… |
| 2026-12-12 16:23:34 | [SpinYaff.RazorPages](https://www.nuget.org/packages/SpinYaff.RazorPages) | 5.0.1 | Ingo Herbote | SpinYaff UI using ASP.NET Core MVC Razor Pages. SpinYaff is based on YAF.NET (Y… |
| 2026-12-12 16:23:36 | [SpinYaff.UI.Chat](https://www.nuget.org/packages/SpinYaff.UI.Chat) | 5.0.1 | Ingo Herbote | Chat UI for SpinYaff (a forum extension). SpinYaff is based on YAF.NET (YetAnot… |
| 2026-12-12 16:31:57 | [Regel.Sdk](https://www.nuget.org/packages/Regel.Sdk) | 0.2.1 | Regel Technology | Official Regel .NET 10 SDK for SMS, campaigns, departmental wallets and encrypt… |
| 2026-12-12 16:32:30 | [DotCraft.Agents.Google](https://www.nuget.org/packages/DotCraft.Agents.Google) | 0.19.0 | DotHarness | Google Gemini Interactions model provider for DotCraft. |
| 2026-12-12 16:46:37 | [X12NetCore](https://www.nuget.org/packages/X12NetCore) | 1.0.0 | Anton Peiris | WinForms controls and X12 payload serialization/deserialization for .NET Core. |
| 2026-12-12 16:49:17 | [OpenKnowledgeFormat](https://www.nuget.org/packages/OpenKnowledgeFormat) | 0.3.0 | Dmitry Karataev,AI-Guiders | Vendor-neutral .NET library for Open Knowledge Format (OKF) v0.3 built on unifi… |
| 2026-12-12 16:52:14 | [Azrng.DevLogDashboard](https://www.nuget.org/packages/Azrng.DevLogDashboard) | 1.0.0 | Azrng | 轻量级开发调试日志面板，无需数据库依赖，开箱即用 |
| 2026-12-12 16:55:03 | [RazorEngineCoreX.SourceGenerator](https://www.nuget.org/packages/RazorEngineCoreX.SourceGenerator) | 1.0.1 | RazorEngineCoreX contributors | Compile-time Razor template generator for RazorEngineCoreX. Generates strongly-… |
| 2026-12-12 16:55:07 | [RazorEngineCoreX.AspNetCore](https://www.nuget.org/packages/RazorEngineCoreX.AspNetCore) | 1.0.1 | RazorEngineCoreX contributors | ASP.NET Core / Microsoft.Extensions integration for RazorEngineCoreX: DI, IOpti… |
| 2026-12-12 16:55:14 | [RazorEngineCoreX.Testing](https://www.nuget.org/packages/RazorEngineCoreX.Testing) | 1.0.1 | RazorEngineCoreX contributors | Assertion helpers for testing RazorEngineCoreX templates: exact/contains/regex… |
| 2026-12-12 16:55:21 | [RazorEngineCoreX.Testing.Xunit](https://www.nuget.org/packages/RazorEngineCoreX.Testing.Xunit) | 1.0.1 | RazorEngineCoreX contributors | xUnit adapters for RazorEngineCoreX.Testing assertions. |
| 2026-12-12 16:55:28 | [RazorEngineCoreX.Testing.NUnit](https://www.nuget.org/packages/RazorEngineCoreX.Testing.NUnit) | 1.0.1 | RazorEngineCoreX contributors | NUnit adapters for RazorEngineCoreX.Testing assertions. |
| 2026-12-12 16:59:14 | [AIGuiders.AgentNotes.Modeling](https://www.nuget.org/packages/AIGuiders.AgentNotes.Modeling) | 3.1.0 | Dmitry Karataev,AIGuiders | Pure functional F# domain model for the Atlas OKF profile, contour/layer/transf… |
| 2026-12-12 17:16:13 | [DPMDEV.RFSLibNet](https://www.nuget.org/packages/DPMDEV.RFSLibNet) | 2.0.2 | Derek Papworth | Richmond Furniture Scheme shared network and Graph services |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
