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

## Latest list — 2026-12-18 02:19 UTC

New packages created between 2026-12-18 01:21 UTC and 2026-12-18 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T02-19-18-098088Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 01:42:24 | [Z.CommonLib.AppCrash](https://www.nuget.org/packages/Z.CommonLib.AppCrash) | 1.0.0 | zyr | 进程崩溃转储辅助库（AppCrash 处理） |
| 2026-12-18 01:42:40 | [Z.CommonLib](https://www.nuget.org/packages/Z.CommonLib) | 1.0.0 | zyr | 通用公共基础库：定时循环任务基类(Task)、ini 读写(IniFileHelper)、日志、扩展方法等。net45，无外部依赖。 |
| 2026-12-18 01:43:33 | [Z.CommonLib.Core-win](https://www.nuget.org/packages/Z.CommonLib.Core-win) | 1.0.0 | zyr | Package Description |
| 2026-12-18 01:43:38 | [Z.CommonLib.DataUtil.MySqlProviderLib](https://www.nuget.org/packages/Z.CommonLib.DataUtil.MySqlProviderLib) | 1.0.0 | zyr | CommonLib 数据层 MySQL 提供器（内含 MySql.Data） |
| 2026-12-18 01:43:44 | [Z.CommonLib.DataUtil.OracleProviderLib](https://www.nuget.org/packages/Z.CommonLib.DataUtil.OracleProviderLib) | 1.0.0 | zyr | CommonLib 数据层 Oracle 提供器（内含 Oracle.ManagedDataAccess 19.x） |
| 2026-12-18 01:43:49 | [Z.CommonLib.DataUtil.OracleProviderLibNet60](https://www.nuget.org/packages/Z.CommonLib.DataUtil.OracleProviderLibNet60) | 1.0.0 | zyr | Package Description |
| 2026-12-18 01:43:57 | [Z.CommonLib.DataUtil.SqliteProviderLib](https://www.nuget.org/packages/Z.CommonLib.DataUtil.SqliteProviderLib) | 1.0.1 | zyr | CommonLib 数据层 SQLite 提供器（x86 专用版，内含 System.Data.SQLite；1.0.1 恢复 BaseDataService… |
| 2026-12-18 01:44:04 | [Z.CommonLib.DataUtil.SqliteProviderLib64](https://www.nuget.org/packages/Z.CommonLib.DataUtil.SqliteProviderLib64) | 1.0.1 | zyr | CommonLib 数据层 SQLite 提供器（x64 专用版，内含 System.Data.SQLite；1.0.1 恢复 BaseDataService… |
| 2026-12-18 01:44:10 | [Z.CommonLib.DataUtil.SqliteProviderLibAnyCpu](https://www.nuget.org/packages/Z.CommonLib.DataUtil.SqliteProviderLibAnyCpu) | 1.0.1 | zyr | CommonLib 数据层 SQLite 提供器（AnyCpu 版，内含 System.Data.SQLite 与原生 SQLite.Interop；1.0.… |
| 2026-12-18 01:44:15 | [Z.CommonLib.Extensions.PinyinConverter](https://www.nuget.org/packages/Z.CommonLib.Extensions.PinyinConverter) | 1.0.0 | zyr | 汉字拼音转换扩展（内含 ChnCharInfo） |
| 2026-12-18 01:44:21 | [Z.CommonLib.Function.Fitting](https://www.nuget.org/packages/Z.CommonLib.Function.Fitting) | 1.0.0 | zyr | 曲线拟合功能库（内含 MathNet.Numerics 4.12） |
| 2026-12-18 01:44:25 | [Z.CommonLib.Function.OpenCVWrapper](https://www.nuget.org/packages/Z.CommonLib.Function.OpenCVWrapper) | 1.0.0 | zyr | Package Description |
| 2026-12-18 01:44:31 | [OpcLibraryAnyCpu](https://www.nuget.org/packages/OpcLibraryAnyCpu) | 1.0.3 | zyr | OPC DA 客户端库（OPCAutomation 封装，含 OpcTaskBase 定时任务基类）。自包含：内含 SqliteProvider 与 Syst… |
| 2026-12-18 01:44:36 | [OpcLibraryAnyCpu.Ua.Core](https://www.nuget.org/packages/OpcLibraryAnyCpu.Ua.Core) | 1.0.0 | zyr | Package Description |
| 2026-12-18 01:44:52 | [OpcLibrary.SiemensPlcNet452](https://www.nuget.org/packages/OpcLibrary.SiemensPlcNet452) | 1.0.0 | zyr | 西门子 S7 PLC 通信库（内含 S7.Net 0.20，net452） |
| 2026-12-18 01:44:57 | [ProtobufNetLibrary](https://www.nuget.org/packages/ProtobufNetLibrary) | 1.0.0 | zyr | protobuf-net 2.4 序列化封装库（内含 protobuf-net） |
| 2026-12-18 01:45:01 | [SocketHelper](https://www.nuget.org/packages/SocketHelper) | 1.0.1 | zyr | TCP/UDP Socket 通信封装库（客户端/服务端、断线重连）。依赖 CommonLib。 |
| 2026-12-18 01:45:07 | [OpcLibrary](https://www.nuget.org/packages/OpcLibrary) | 1.0.0 | zyr | OPC DA 基础库（netstandard2.0，自包含 CommonLib 与 SQLite 提供器） |
| 2026-12-18 01:45:14 | [OpcLibraryAnyCpu.Ua](https://www.nuget.org/packages/OpcLibraryAnyCpu.Ua) | 1.0.0 | zyr | OPC UA 通信库（net48，自包含 OPCFoundation UA 栈 1.5.374 与 OpcUaHelper，请勿与 OpcLibraryAny… |
| 2026-12-18 01:45:20 | [OpcLibrary.Controls](https://www.nuget.org/packages/OpcLibrary.Controls) | 1.0.0 | zyr | OPC DA 配置窗体控件库（net45，内含 OpcLibrary/netstandard 门面/SQLite 提供器；运行环境需 .NET Framewo… |
| 2026-12-18 01:46:01 | [Z.CommonLib.Core](https://www.nuget.org/packages/Z.CommonLib.Core) | 1.0.0 | zyr | Package Description |
| 2026-12-18 01:47:22 | [Levee.Admin](https://www.nuget.org/packages/Levee.Admin) | 0.18.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-18 01:47:23 | [Levee.Admin.Contracts](https://www.nuget.org/packages/Levee.Admin.Contracts) | 0.18.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-18 01:47:33 | [Levee.Organizations](https://www.nuget.org/packages/Levee.Organizations) | 0.18.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-18 01:59:59 | [Platform.Maui.Themes.Web](https://www.nuget.org/packages/Platform.Maui.Themes.Web) | 0.1.1-beta | aritchie,redth | Platform.Maui.Themes on the .NET MAUI web backend (Platform.Maui.Web): text and… |
| 2026-12-18 02:01:50 | [victor-wiki.DtwalignSharp](https://www.nuget.org/packages/victor-wiki.DtwalignSharp) | 1.0.0 | victor-wiki | C# implementation of dtwalign(https://github.com/statefb/dtwalign). |
| 2026-12-18 02:05:41 | [Vigilia](https://www.nuget.org/packages/Vigilia) | 1.0.0 | arvinjimwell | A shared, throttled timer for .NET background jobs: one scheduler for every mod… |
| 2026-12-18 02:07:45 | [Clikgate.Signing](https://www.nuget.org/packages/Clikgate.Signing) | 2.2.0 | Clikgate | Ed25519 for message signing in the Clikgate .NET SDK, from Bouncy Castle (Bounc… |
| 2026-12-18 02:07:52 | [Adnc.Infra.EventBus.Cap](https://www.nuget.org/packages/Adnc.Infra.EventBus.Cap) | 1.10.0 | Alpha.Yu | This library provides event publishing and subscriber registration using CAP. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
