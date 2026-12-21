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

## Latest list — 2026-12-21 20:19 UTC

New packages created between 2026-12-21 19:20 UTC and 2026-12-21 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T20-19-14-840849Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 19:24:04 | [Fedor.Vasiliev.MathKit](https://www.nuget.org/packages/Fedor.Vasiliev.MathKit) | 1.0.0 | Федор Васильев | Библиотека для лабораторной работы №5. Публичный класс Calculator выполняет чет… |
| 2026-12-21 19:24:17 | [OpenId.AppAuth.Android](https://www.nuget.org/packages/OpenId.AppAuth.Android) | 0.11.1 | Howard Good | Android .NET bindings for OpenId.AppAuth Library. |
| 2026-12-21 19:31:25 | [MsalAngularTester.AspNetCore](https://www.nuget.org/packages/MsalAngularTester.AspNetCore) | 1.0.0 | ranouf | Test JWT support for Playwright scenarios using msal-angular-tester and a real… |
| 2026-12-21 19:31:57 | [TalosStep.Gherkin](https://www.nuget.org/packages/TalosStep.Gherkin) | 0.1.0 | TalosStep | TalosStep Windows application testing. Gherkin |
| 2026-12-21 19:31:58 | [TalosStep](https://www.nuget.org/packages/TalosStep) | 0.1.0 | TalosStep | TalosStep application testing. Fluent scenarios, settings and evidence. Runs on… |
| 2026-12-21 19:31:59 | [TalosStep.Lifecycle](https://www.nuget.org/packages/TalosStep.Lifecycle) | 0.1.0 | TalosStep | TalosStep cross-platform application lifecycle management |
| 2026-12-21 19:32:00 | [TalosStep.Core](https://www.nuget.org/packages/TalosStep.Core) | 0.1.0 | TalosStep | TalosStep Windows application testing. Core |
| 2026-12-21 19:32:01 | [TalosStep.Windows](https://www.nuget.org/packages/TalosStep.Windows) | 0.1.0 | TalosStep | TalosStep desktop backend for Windows. UI Automation, window capture and video… |
| 2026-12-21 19:39:10 | [Company.GeneralNotifications.Orchestrator](https://www.nuget.org/packages/Company.GeneralNotifications.Orchestrator) | 1.0.0 | Edrees Dbwon | Notification orchestrator library for processing and routing SMS/OTP messages. |
| 2026-12-21 19:48:07 | [Klab.Toolkit.Messaging.PostgreSql](https://www.nuget.org/packages/Klab.Toolkit.Messaging.PostgreSql) | 4.3.0 | Burak Kizilkaya | Package Description |
| 2026-12-21 19:52:52 | [TCProgramIntegration.WebResourcesAsCode](https://www.nuget.org/packages/TCProgramIntegration.WebResourcesAsCode) | 1.0.0 | Mohammed Elhasnaoui, MscrmToo… | Work on Dataverse web resources in your editor. Watch linked files, compare loc… |
| 2026-12-21 19:55:30 | [DustyPig.VFDO](https://www.nuget.org/packages/DustyPig.VFDO) | 1.0.0.4 | DustyPig.tv | DustyPig VirtualFileDataObject |
| 2026-12-21 19:55:38 | [b4n1-enc](https://www.nuget.org/packages/b4n1-enc) | 0.2.0 | Bani Montoya | Seal a file with a passphrase and open it anywhere: thin .NET wrapper around th… |
| 2026-12-21 20:04:01 | [Fetchly](https://www.nuget.org/packages/Fetchly) | 0.2.0 | o0lp | HTTP request and response helpers for API testing. |
| 2026-12-21 20:10:28 | [Waitr.Playwright](https://www.nuget.org/packages/Waitr.Playwright) | 0.1.0 | o0lp | Reusable Playwright locator and page readiness waits. |
| 2026-12-21 20:10:29 | [Waitr](https://www.nuget.org/packages/Waitr) | 0.1.0 | o0lp | Framework-neutral asynchronous condition and value polling. |
| 2026-12-21 20:10:29 | [Waitr.Selenium](https://www.nuget.org/packages/Waitr.Selenium) | 0.1.0 | o0lp | Selenium-specific explicit waits and implicit-wait scopes. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
