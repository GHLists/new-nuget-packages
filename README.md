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

## Latest list — 2026-12-01 01:19 UTC

New packages created between 2026-12-01 00:21 UTC and 2026-12-01 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T01-19-23-767043Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 00:38:34 | [Catchy.Appium](https://www.nuget.org/packages/Catchy.Appium) | 0.0.10 | Oles Menzer (Oleksandr Menzer… | Catchy integration package for Appium: mobile assertions (context, orientation,… |
| 2026-12-01 00:38:49 | [Catchy.Puppeteer](https://www.nuget.org/packages/Catchy.Puppeteer) | 0.0.10 | Oles Menzer (Oleksandr Menzer… | Catchy integration package for PuppeteerSharp page and element assertions. |
| 2026-12-01 00:38:52 | [Catchy.Selenium](https://www.nuget.org/packages/Catchy.Selenium) | 0.0.10 | Oles Menzer (Oleksandr Menzer… | Catchy integration package for Selenium WebDriver driver and element assertions. |
| 2026-12-01 00:39:03 | [Catchy.XUnit2](https://www.nuget.org/packages/Catchy.XUnit2) | 0.0.10 | Oles Menzer (Oleksandr Menzer… | Catchy integration package for xUnit v2: per-test ambient asserter with soft fa… |
| 2026-12-01 00:39:13 | [Anarchy.Toolkit.Infrastructure.Caching](https://www.nuget.org/packages/Anarchy.Toolkit.Infrastructure.Caching) | 1.0.0 | Leandro Melão Medeiros | Typed snapshot cache over HybridCache with read-only gets, per-type local time-… |
| 2026-12-01 00:39:15 | [Anarchy.Toolkit.Infrastructure.Caching.DynamoDb](https://www.nuget.org/packages/Anarchy.Toolkit.Infrastructure.Caching.DynamoDb) | 1.0.0 | Leandro Melão Medeiros | DynamoDB as the shared layer of Anarchy Toolkit snapshot caches, through AWS's… |
| 2026-12-01 00:39:20 | [Anarchy.Toolkit.Infrastructure.Caching.Redis](https://www.nuget.org/packages/Anarchy.Toolkit.Infrastructure.Caching.Redis) | 1.0.0 | Leandro Melão Medeiros | Redis as the shared layer of Anarchy Toolkit snapshot caches, through Microsoft… |
| 2026-12-01 00:50:05 | [Joystick.Tv.Net](https://www.nuget.org/packages/Joystick.Tv.Net) | 2.0.0 | JakeMelon | A library for the Joystick.tv websocket API |
| 2026-12-01 00:55:23 | [CredVault.PostAnalytics](https://www.nuget.org/packages/CredVault.PostAnalytics) | 0.1.0 | CredVault.PostAnalytics | First-party Post Analytics SDK for .NET |
| 2026-12-01 00:58:30 | [PlaceContext.Sdk](https://www.nuget.org/packages/PlaceContext.Sdk) | 0.2.0 | PlaceContext | Define jobs and workflows in .NET and execute them with connected workers in Pl… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
