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

## Latest list — 2026-12-14 17:21 UTC

New packages created between 2026-12-14 16:21 UTC and 2026-12-14 17:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T17-21-13-023425Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 16:42:15 | [Tubatools.GamepadTester](https://www.nuget.org/packages/Tubatools.GamepadTester) | 1.0.0 | 图吧工具箱 | 手柄测试：按键、摇杆漂移与圆度、扳机行程、震动、回报率与 HID 原始数据 |
| 2026-12-14 16:43:08 | [DigitalWorker.EncapsulateCLI](https://www.nuget.org/packages/DigitalWorker.EncapsulateCLI) | 1.0.0 | Agile Design llc | Zero-configuration .NET 10 Roslyn CLI that detects Feature Envy and Primitive O… |
| 2026-12-14 16:46:39 | [BwrApi.Client](https://www.nuget.org/packages/BwrApi.Client) | 1.0.1 | BWRAPI contributors | .NET binding of the BWRAPI C ABI 1.0 (BWAPI for StarCraft: Remastered): reads a… |
| 2026-12-14 16:46:48 | [Nullean.Plumb.Templates](https://www.nuget.org/packages/Nullean.Plumb.Templates) | 0.3.0 | Nullean and contributors | dotnet new template for a Nullean.Plumb app: a domain, services and a web host… |
| 2026-12-14 16:55:35 | [Ybd.AbpLite.Jwt.Redis](https://www.nuget.org/packages/Ybd.AbpLite.Jwt.Redis) | 1.0.0 | ybd | Ybd.AbpLite.Jwt 的 Redis 刷新令牌存储：直接使用 StackExchange.Redis，配合 AbpCachingStackExcha… |
| 2026-12-14 17:04:20 | [Beep.Log.NLog](https://www.nuget.org/packages/Beep.Log.NLog) | 1.0.3 | Beep.Log.NLog | Package Description |
| 2026-12-14 17:13:15 | [AlibabaCloud.SDK.Workorder20210510](https://www.nuget.org/packages/AlibabaCloud.SDK.Workorder20210510) | 1.0.0 | Alibaba Cloud | Alibaba Cloud Workorder (20210510) SDK Library for .NET |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
