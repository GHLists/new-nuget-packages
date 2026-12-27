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

## Latest list — 2026-12-27 08:22 UTC

New packages created between 2026-12-27 07:22 UTC and 2026-12-27 08:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T08-22-47-61924Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 07:23:36 | [ZenValidation.Abstractions](https://www.nuget.org/packages/ZenValidation.Abstractions) | 0.1.0 | tkym | Dependency-free C# contracts for ZenValidation. Share validator interfaces, typ… |
| 2026-12-27 07:23:38 | [ZenValidation](https://www.nuget.org/packages/ZenValidation) | 0.1.0 | tkym | Source-generated C# validation for .NET 10 and .NET 11. Define fluent rules for… |
| 2026-12-27 07:23:40 | [ZenValidation.AspNetCore](https://www.nuget.org/packages/ZenValidation.AspNetCore) | 0.1.0 | tkym | ASP.NET Core Minimal API request validation with endpoint filters, HTTP 400 val… |
| 2026-12-27 07:23:42 | [ZenValidation.Blazor](https://www.nuget.org/packages/ZenValidation.Blazor) | 0.1.0 | tkym | Blazor form validation for EditForm and EditContext. Recheck dependent fields a… |
| 2026-12-27 07:23:45 | [ZenValidation.Zendiator](https://www.nuget.org/packages/ZenValidation.Zendiator) | 0.1.0 | tkym | Request validation and route diagnostics for Zendiator CQRS handlers. Return ty… |
| 2026-12-27 07:29:52 | [JasperFx.Events.AspNetCore](https://www.nuget.org/packages/JasperFx.Events.AspNetCore) | 3.39.0 | Jeremy D. Miller,Jaedyn Tonee | Store-neutral HTTP logic for the ASP.NET Core integrations of Critter Stack sto… |
| 2026-12-27 07:44:47 | [Laranet.Mail](https://www.nuget.org/packages/Laranet.Mail) | 0.4.13 | TheJavaZ | Optional Mailable and SMTP email integration for Laranet applications, built on… |
| 2026-12-27 07:52:38 | [VpnHood.AppLogic.Accounts.Web.Android](https://www.nuget.org/packages/VpnHood.AppLogic.Accounts.Web.Android) | 9.1.910 | VpnHood.AppLogic.Accounts.Web… | Sign-in on the portal's own page for VpnHood apps on Android, in the device's o… |
| 2026-12-27 07:52:39 | [VpnHood.AppLogic.Accounts.Web.Ios](https://www.nuget.org/packages/VpnHood.AppLogic.Accounts.Web.Ios) | 9.1.910 | VpnHood.AppLogic.Accounts.Web… | Sign-in on the portal's own page for VpnHood apps on iOS and tvOS, in the syste… |
| 2026-12-27 07:58:54 | [SignalR.ProtocolBridge](https://www.nuget.org/packages/SignalR.ProtocolBridge) | 1.0.0 | Jørn Wildt | ASP.NET Core SignalR JSON client for .NET Framework with WebSockets, Server-Sen… |
| 2026-12-27 08:09:21 | [KintoneNetLibrary.Backup](https://www.nuget.org/packages/KintoneNetLibrary.Backup) | 1.0.0 | k14a | kintone アプリのレコードと添付ファイルを、JSON とファイルでバックアップ・リストアするライブラリ。 |
| 2026-12-27 08:09:21 | [KintoneNetLibrary](https://www.nuget.org/packages/KintoneNetLibrary) | 1.0.0 | k14a | kintone の REST API を扱う .NET クライアント。モデルの定義による型付きの CRUD、LINQ 風のクエリ、101 件以上の自動取得（カ… |
| 2026-12-27 08:09:22 | [KintoneNetLibrary.CodeGen](https://www.nuget.org/packages/KintoneNetLibrary.CodeGen) | 1.0.0 | k14a | kintone アプリのフィールド定義から、KintoneNetLibrary のモデル（C#）や Python のコードを生成するライブラリ。 |
| 2026-12-27 08:10:13 | [Reqq.Cli](https://www.nuget.org/packages/Reqq.Cli) | 0.1.0 | Quinten Martens | The reqq command: runs scripts in Reqq, a scripting language for .NET inspired… |
| 2026-12-27 08:10:14 | [Reqq.Packages](https://www.nuget.org/packages/Reqq.Packages) | 0.1.0 | Quinten Martens | Lets the Reqq scripts that your program runs with Reqq.Hosting use NuGet packag… |
| 2026-12-27 08:10:15 | [Reqq.Hosting](https://www.nuget.org/packages/Reqq.Hosting) | 0.1.0 | Quinten Martens | Runs Reqq scripts in a .NET program: the engine, with a sandbox that you open a… |
| 2026-12-27 08:10:16 | [Reqq.Sdk](https://www.nuget.org/packages/Reqq.Sdk) | 0.1.0 | Quinten Martens | Builds projects of Reqq scripts (.rqproj) with dotnet build, and has the templa… |
| 2026-12-27 08:11:41 | [NWS.GameDevTools](https://www.nuget.org/packages/NWS.GameDevTools) | 0.4.0 | Cuc Denis Octavian | Reusable game tools for events, game state and audio. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
