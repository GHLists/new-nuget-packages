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

## Latest list — 2026-12-04 10:21 UTC

New packages created between 2026-12-04 09:21 UTC and 2026-12-04 10:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T10-21-50-633887Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 09:29:08 | [RudderStack.AI.OpenAI](https://www.nuget.org/packages/RudderStack.AI.OpenAI) | 0.17.0 | RudderStack | RudderStack AI events for the OpenAI .NET client: a pipeline policy that tracks… |
| 2026-12-04 09:29:09 | [RudderStack.AI](https://www.nuget.org/packages/RudderStack.AI) | 0.17.0 | RudderStack | RudderStack AI events for .NET: interactions, tasks, tracking helpers and priva… |
| 2026-12-04 09:29:09 | [RudderStack.AI.Extensions.AI](https://www.nuget.org/packages/RudderStack.AI.Extensions.AI) | 0.17.0 | RudderStack | RudderStack AI events for Microsoft.Extensions.AI: IChatClient middleware that… |
| 2026-12-04 09:32:18 | [Hcoona.Extensions.Logging.Xunit.V3](https://www.nuget.org/packages/Hcoona.Extensions.Logging.Xunit.V3) | 1.0.0 | Shuai Zhang | xUnit v3 integration for Microsoft.Extensions.Logging. Provides a logger provid… |
| 2026-12-04 09:34:47 | [AppInstaller](https://www.nuget.org/packages/AppInstaller) | 0.1.7.3 | FIRST Tech Challenge | Provides a means of quickly and reliably putting various Android apps on Androi… |
| 2026-12-04 09:45:27 | [Mohramzi.Bootstrap.WinForms](https://www.nuget.org/packages/Mohramzi.Bootstrap.WinForms) | 1.0.0 | mohramzi | Modern Bootstrap-styled UI control library for .NET Windows Forms applications,… |
| 2026-12-04 10:05:30 | [Radzen.Factory.Analyzers](https://www.nuget.org/packages/Radzen.Factory.Analyzers) | 0.3.11 | Radzen | The FACTORY rules of the apps Radzen Factory builds, as Roslyn analyzers that d… |
| 2026-12-04 10:08:02 | [Hydris.Dev](https://www.nuget.org/packages/Hydris.Dev) | 1.0.1 | neuralfog | Development-only hot reload for Hydris: view hot-swap and browser live reload.… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
