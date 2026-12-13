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

## Latest list — 2026-12-13 18:21 UTC

New packages created between 2026-12-13 17:18 UTC and 2026-12-13 18:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T18-21-23-572806Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 17:22:21 | [Polyglot.Abstractions](https://www.nuget.org/packages/Polyglot.Abstractions) | 1.1.0 | PieEatingNinjas | Localization abstractions and resource access for .NET applications and view mo… |
| 2026-12-13 17:25:06 | [Lite.StateMachine.DotGraph](https://www.nuget.org/packages/Lite.StateMachine.DotGraph) | 2.5.2 | Damian Suess | Offline DOT to SVG and PNG rendering with bundled Graphviz. No Graphviz install… |
| 2026-12-13 17:32:45 | [TypeScriptRuntime.Cli](https://www.nuget.org/packages/TypeScriptRuntime.Cli) | 0.0.2-test | barely-sentient | TypeScript Engine (tsexe): compiles TypeScript directly to standalone Windows x… |
| 2026-12-13 17:43:30 | [ArsenalUI](https://www.nuget.org/packages/ArsenalUI) | 1.0.0 | Sanaka | A themeable ImGui design system for Dalamud plugins: design tokens, preset them… |
| 2026-12-13 17:43:31 | [ArsenalUI.GameUi](https://www.nuget.org/packages/ArsenalUI.GameUi) | 1.0.0 | Sanaka | Optional companion to ArsenalUI: attaches the launcher icon to the game's minim… |
| 2026-12-13 17:47:06 | [Redakas.Results](https://www.nuget.org/packages/Redakas.Results) | 1.0.0 | André Gabriel Melo | Result types as C# 15 unions: Result<T> (a value or an Error) and Result (Succe… |
| 2026-12-13 17:47:08 | [Redakas.Enumerations](https://www.nuget.org/packages/Redakas.Enumerations) | 1.0.0 | André Gabriel Melo | Smart enums for money and measurements: Currency (ISO 4217 code, minor units, r… |
| 2026-12-13 17:48:08 | [OpenSend](https://www.nuget.org/packages/OpenSend) | 1.0.0 | OpenSend | The .NET SDK of OpenSend: send and receive email, and manage broadcasts, contac… |
| 2026-12-13 17:48:45 | [Nkkinsoft.Unity.ads.IOS](https://www.nuget.org/packages/Nkkinsoft.Unity.ads.IOS) | 4.22.0 | Nkkinsoft | Show Unity Ads interstitial, rewarded and banner ads from .NET for iOS and .NET… |
| 2026-12-13 17:49:13 | [PrivateClinic.Finance.Lab5](https://www.nuget.org/packages/PrivateClinic.Finance.Lab5) | 1.0.0 | Lab 5 | Расчёт стоимости медицинских услуг, скидки и остатка оплаты частной клиники. |
| 2026-12-13 17:51:06 | [Cratis.Identity.AccessControl.Authoring](https://www.nuget.org/packages/Cratis.Identity.AccessControl.Authoring) | 1.9.1 | Cratis | Cratis Identity access control, operator side: the commands, queries and outbox… |
| 2026-12-13 17:51:06 | [Cratis.Identity.AccessControl.BoxOffice](https://www.nuget.org/packages/Cratis.Identity.AccessControl.BoxOffice) | 1.9.1 | Cratis | Cratis Identity access control, optional Box Office tenant source: knows the te… |
| 2026-12-13 17:51:07 | [Cratis.Identity.AccessControl.Declaration](https://www.nuget.org/packages/Cratis.Identity.AccessControl.Declaration) | 1.9.1 | Cratis | Cratis Identity access control, product side: reports the roles an Arc applicat… |
| 2026-12-13 17:51:07 | [Cratis.Identity.AccessControl.Contracts](https://www.nuget.org/packages/Cratis.Identity.AccessControl.Contracts) | 1.9.1 | Cratis | The public contracts of Cratis Identity access control: the events an operator… |
| 2026-12-13 17:51:08 | [Cratis.Identity.AccessControl](https://www.nuget.org/packages/Cratis.Identity.AccessControl) | 1.9.1 | Cratis | Cratis Identity access control, receiving side: records the operator's decision… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
