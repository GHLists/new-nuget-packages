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

## Latest list — 2026-11-28 20:19 UTC

New packages created between 2026-11-28 19:19 UTC and 2026-11-28 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T20-19-30-850693Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 19:35:15 | [LsMsgPack.Explorer](https://www.nuget.org/packages/LsMsgPack.Explorer) | 2026.11.28.1 | Louis Somers | MsgPack Explorer for Linux, macOS and Windows: explore and validate MsgPack dat… |
| 2026-11-28 19:36:47 | [Ohirok.Variants.ReqnrollPlugin](https://www.nuget.org/packages/Ohirok.Variants.ReqnrollPlugin) | 0.0.1 | Oles Menzer (Oleksandr Menzer… | Reqnroll plugin that runs a scenario once per variant: @Browser:Chrome @Browser… |
| 2026-11-28 19:37:21 | [GovUk.Frontend.AspNetCore.Testing](https://www.nuget.org/packages/GovUk.Frontend.AspNetCore.Testing) | 0.1.0 | James Gunn | Helpers for testing ASP.NET Core apps built with GovUk.Frontend.AspNetCore. |
| 2026-11-28 19:37:23 | [GovUk.Frontend.AspNetCore.Testing.Xunit.v3](https://www.nuget.org/packages/GovUk.Frontend.AspNetCore.Testing.Xunit.v3) | 0.1.0 | James Gunn | xUnit v3 assertions for testing ASP.NET Core apps built with GovUk.Frontend.Asp… |
| 2026-11-28 19:37:25 | [GovUk.Frontend.AspNetCore.Testing.NUnit](https://www.nuget.org/packages/GovUk.Frontend.AspNetCore.Testing.NUnit) | 0.1.0 | James Gunn | NUnit constraints for testing ASP.NET Core apps built with GovUk.Frontend.AspNe… |
| 2026-11-28 19:37:26 | [GovUk.Frontend.AspNetCore.Testing.Playwright](https://www.nuget.org/packages/GovUk.Frontend.AspNetCore.Testing.Playwright) | 0.1.0 | James Gunn | Playwright locators, actions and assertions for testing apps that use the GOV.U… |
| 2026-11-28 19:49:09 | [Pervaxis.Genesis.Integrations.Frappe](https://www.nuget.org/packages/Pervaxis.Genesis.Integrations.Frappe) | 3.5.0 | Clarivex Technologies | Package Description |
| 2026-11-28 19:53:10 | [RocketMonsters.Heimdall.WebCheckin.Client](https://www.nuget.org/packages/RocketMonsters.Heimdall.WebCheckin.Client) | 0.1.0 | Rocket Monsters | First-party .NET client for the Heimdall web check-in public API: create, updat… |
| 2026-11-28 20:06:32 | [ARmunro.VellumUI](https://www.nuget.org/packages/ARmunro.VellumUI) | 1.2.0 | ARmunro | High-density dark slate WPF UI framework and controls library. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
