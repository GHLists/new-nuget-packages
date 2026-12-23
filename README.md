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

## Latest list — 2026-12-23 21:20 UTC

New packages created between 2026-12-23 20:22 UTC and 2026-12-23 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T21-20-16-670118Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 20:28:38 | [SignedBots](https://www.nuget.org/packages/SignedBots) | 0.1.0 | Srinivas Bhogavalli | Checks Web Bot Auth signatures on incoming HTTP requests. |
| 2026-12-23 20:28:39 | [SignedBots.AspNetCore](https://www.nuget.org/packages/SignedBots.AspNetCore) | 0.1.0 | Srinivas Bhogavalli | ASP.NET Core middleware for SignedBots. |
| 2026-12-23 20:28:48 | [AioMcp.Plugins.VcsIntelligence](https://www.nuget.org/packages/AioMcp.Plugins.VcsIntelligence) | 1.0.0 | aio-plugins | Version control intelligence for AIO MCP: deterministic Git repository operatio… |
| 2026-12-23 20:28:50 | [AioMcp.Plugins.VcsIntelligence.GitHub](https://www.nuget.org/packages/AioMcp.Plugins.VcsIntelligence.GitHub) | 1.0.0 | aio-plugins | GitHub extension for AIO VCS Intelligence: repository administration, branch pr… |
| 2026-12-23 20:28:52 | [AioMcp.Plugins.VcsIntelligence.GitLab](https://www.nuget.org/packages/AioMcp.Plugins.VcsIntelligence.GitLab) | 1.0.0 | aio-plugins | GitLab extension for AIO VCS Intelligence: project management, protected branch… |
| 2026-12-23 20:31:20 | [Selvage](https://www.nuget.org/packages/Selvage) | 1.0.1 | Simon AI Labs | Command-line tool and project template of Selvage: checks the setup, records th… |
| 2026-12-23 20:37:41 | [HostLoom.Conformance](https://www.nuget.org/packages/HostLoom.Conformance) | 0.23.0 | Aleksandr Pavlov | xUnit v3 conformance suites for HostLoom inbox, outbox, caching, locking, rate… |
| 2026-12-23 20:43:20 | [SpawnDev.SpawnJS.TransformersJS](https://www.nuget.org/packages/SpawnDev.SpawnJS.TransformersJS) | 1.0.0 | LostBeard | Run Hugging Face models in the browser from .NET. Strongly typed C# wrapper for… |
| 2026-12-23 20:48:14 | [Basalt.Sdk](https://www.nuget.org/packages/Basalt.Sdk) | 0.1.1 | Basalt OS | Ring-3 application, service, and driver SDK for Basalt OS (bundles Basalt.Sdk,… |
| 2026-12-23 20:48:16 | [Basalt.Sdk.Cli](https://www.nuget.org/packages/Basalt.Sdk.Cli) | 0.1.1 | Basalt OS | Self-contained compiler, packer, and hybrid Ed448+ML-DSA-87 signer CLI (basalt-… |
| 2026-12-23 20:57:02 | [CodeCrush.tak.cot.client](https://www.nuget.org/packages/CodeCrush.tak.cot.client) | 0.4.1 | codecrush | TAK Server client library: TLS transports (XML + protobuf streaming), file/LDAP… |
| 2026-12-23 20:57:03 | [CodeCrush.tak.cot](https://www.nuget.org/packages/CodeCrush.tak.cot) | 0.4.1 | codecrush | Cursor-on-Target (CoT) XML bindings generated from the TAK XSD schemas, plus se… |
| 2026-12-23 20:57:03 | [CodeCrush.tak.cot.protobuf](https://www.nuget.org/packages/CodeCrush.tak.cot.protobuf) | 0.4.1 | codecrush | TAK protocol protobuf messages (generated from the tak-server submodule) for Cu… |
| 2026-12-23 21:03:10 | [Phydelta.Ph4Blazor.Themes.Phoenix](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Themes.Phoenix) | 2.0.0 | Phydelta LTD | Phoenix theme for Ph4Blazor: Bootstrap 5.3 with its own design tokens, compiled… |
| 2026-12-23 21:03:16 | [Phydelta.Ph4Blazor.Integrations.Gantt](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Integrations.Gantt) | 2.0.0 | Phydelta LTD | Optional Ph4Blazor integration with DHTMLX Gantt Community Edition (MIT): Gantt… |
| 2026-12-23 21:03:18 | [Phydelta.Ph4Blazor.Integrations.QuickGrid](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Integrations.QuickGrid) | 2.0.0 | Phydelta LTD | Optional Ph4Blazor integration with QuickGrid (Microsoft.AspNetCore.Components.… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
