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

## Latest list — 2026-12-16 17:22 UTC

New packages created between 2026-12-16 16:19 UTC and 2026-12-16 17:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T17-22-53-092514Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 16:29:18 | [BorrowedTorch.MonoGame.Framework.Compute.WindowsDX.FSR](https://www.nuget.org/packages/BorrowedTorch.MonoGame.Framework.Compute.WindowsDX.FSR) | 2.4.0 | Elzianor | AMD FidelityFX SDK 2.4.0's DLLs for BorrowedTorch.MonoGame.Framework.Compute.Wi… |
| 2026-12-16 16:32:22 | [Cross.EventBus.Contract](https://www.nuget.org/packages/Cross.EventBus.Contract) | 2.0.0 | Denis Peshkov | Contract-слой Cross.EventBus: IntegrationEvent, IEventBusTransport, подписки, e… |
| 2026-12-16 16:45:20 | [Corra.Mcp](https://www.nuget.org/packages/Corra.Mcp) | 1.0.0 | Timefiber | Connect AI agents to Corra's MCP servers with the official MCP C# SDK: Corra Wa… |
| 2026-12-16 16:45:20 | [Corra.DBaaS](https://www.nuget.org/packages/Corra.DBaaS) | 1.0.0 | Timefiber | Corra DBaaS: create, scale, back up and connect to managed databases. Part of t… |
| 2026-12-16 16:45:21 | [Corra.DataWarehouse](https://www.nuget.org/packages/Corra.DataWarehouse) | 1.0.0 | Timefiber | Corra Data Warehouse: upload CSV files to a secure file drop (multipart, parall… |
| 2026-12-16 16:45:22 | [Corra.Intelligence](https://www.nuget.org/packages/Corra.Intelligence) | 1.0.0 | Timefiber | Corra Intelligence: ask the Insights Agent, start analyses and read findings, d… |
| 2026-12-16 16:45:22 | [Corra.Extensions.NETCore.Setup](https://www.nuget.org/packages/Corra.Extensions.NETCore.Setup) | 1.0.0 | Timefiber | Corra SDK for .NET clients from IConfiguration (appsettings "Corra" section) an… |
| 2026-12-16 16:45:23 | [Corra.Core](https://www.nuget.org/packages/Corra.Core) | 1.0.0 | Timefiber | The Corra SDK for .NET runtime: credentials (Corra account access keys), the OA… |
| 2026-12-16 16:52:05 | [Xenhey.BPM.Core.Net10](https://www.nuget.org/packages/Xenhey.BPM.Core.Net10) | 1.0.0 | Xenhey | Xenhey Business Process Model |
| 2026-12-16 16:52:46 | [SharpSight.Agent.Core](https://www.nuget.org/packages/SharpSight.Agent.Core) | 0.2.0 | Just-Silver | SharpSight 运行时 Agent 的共享协议、实例发现与命名管道通信层（WPF/Avalonia Agent 共用）。 |
| 2026-12-16 16:52:47 | [SharpSight.Agent.Wpf](https://www.nuget.org/packages/SharpSight.Agent.Wpf) | 0.2.0 | Just-Silver | WPF 应用进程内运行时 Agent：视觉树、属性/绑定、命令、路由输入与原生截图，供 DotNetDebuggerMcp 使用。 |
| 2026-12-16 16:52:48 | [SharpSight.Agent.Avalonia](https://www.nuget.org/packages/SharpSight.Agent.Avalonia) | 0.2.0 | Just-Silver | Avalonia 应用进程内运行时 Agent：视觉树、属性/绑定、命令、路由输入与原生截图，供 DotNetDebuggerMcp 使用。 |
| 2026-12-16 16:55:30 | [AvaloniaVerticalGrid](https://www.nuget.org/packages/AvaloniaVerticalGrid) | 1.0.0 | AvaloniaVerticalGrid | Package Description |
| 2026-12-16 17:13:34 | [MassTransit.Quartz4](https://www.nuget.org/packages/MassTransit.Quartz4) | 9.3.1 | Chris Patterson | MassTransit Quartz.NET 4 scheduler support; MassTransit provides a developer-fo… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
