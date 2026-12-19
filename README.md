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

## Latest list — 2026-12-19 00:19 UTC

New packages created between 2026-12-18 23:20 UTC and 2026-12-19 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T00-19-55-194344Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 23:24:05 | [Waher.Mcp.Contract](https://www.nuget.org/packages/Waher.Mcp.Contract) | 1.0.0 | Peter Waher | Provides an MCP Server that allows agents build and upload new smart contracts… |
| 2026-12-18 23:24:09 | [Waher.Mcp.Feedback](https://www.nuget.org/packages/Waher.Mcp.Feedback) | 1.0.0 | Peter Waher | Provides an MCP Server for providing feedback to the operator of the gateway. F… |
| 2026-12-18 23:24:16 | [Waher.Mcp.Models](https://www.nuget.org/packages/Waher.Mcp.Models) | 1.0.0 | Peter Waher | Generates MCP Servers based on XML model files containing tools, prompt and res… |
| 2026-12-18 23:24:21 | [Waher.Mcp.Publish](https://www.nuget.org/packages/Waher.Mcp.Publish) | 1.0.0 | Peter Waher | Provides an MCP Server that allows agents to publish web content and web servic… |
| 2026-12-18 23:24:23 | [Waher.Mcp.Script](https://www.nuget.org/packages/Waher.Mcp.Script) | 1.0.0 | Peter Waher | Provides an MCP Server that allows agents to parse, validate, test and execute… |
| 2026-12-18 23:27:24 | [Waher.Persistence.Remote](https://www.nuget.org/packages/Waher.Persistence.Remote) | 1.0.0 | Peter Waher | Library that tunnels database requests to a remote server using the same librar… |
| 2026-12-18 23:27:27 | [Waher.Persistence.RemoteLW](https://www.nuget.org/packages/Waher.Persistence.RemoteLW) | 1.0.0 | Peter Waher | Library that tunnels database requests to a remote server using the same librar… |
| 2026-12-18 23:27:27 | [Quickuse.GrpcSimplifier](https://www.nuget.org/packages/Quickuse.GrpcSimplifier) | 3.0.2.10 | Simon Cai | 快速应用.gRpc简化器（Quickuse.GrpcSimplifier 是一个提供gRpc简化使用的组件） 在线文档：https://gitee.com/q… |
| 2026-12-18 23:30:33 | [Waher.Things.Metering.UWP](https://www.nuget.org/packages/Waher.Things.Metering.UWP) | 2.3.2 | Peter Waher | Contains a basic metering architecture. |
| 2026-12-18 23:41:34 | [BlazorCrypto](https://www.nuget.org/packages/BlazorCrypto) | 0.1.0 | Joseph Thomas | A close-to-1:1 wrapper of the browser Web Crypto API (crypto.getRandomValues, c… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
