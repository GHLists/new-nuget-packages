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

## Latest list — 2026-12-16 01:21 UTC

New packages created between 2026-12-16 00:19 UTC and 2026-12-16 01:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T01-21-55-008712Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 00:27:44 | [Wolfe.Lab.Agent](https://www.nuget.org/packages/Wolfe.Lab.Agent) | 1.0.249 | Tom Wolfe | The lab's agent, on every node: its health, its status and its telemetry. |
| 2026-12-16 00:33:51 | [FluentCMS.Plugins.Webhooks.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.Webhooks.Admin) | 1.1.0 | FluentCMS | The admin half of the FluentCMS webhooks plugin: the webhooks of a site and the… |
| 2026-12-16 00:33:51 | [FluentCMS.Plugins.Mcp.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.Mcp.Admin) | 1.1.0 | FluentCMS | The admin half of the FluentCMS MCP plugin: the MCP clients, instructions and p… |
| 2026-12-16 00:33:52 | [FluentCMS.Admin](https://www.nuget.org/packages/FluentCMS.Admin) | 1.1.0 | FluentCMS | The FluentCMS admin: the shell, sign-in, the Management API client, and the gen… |
| 2026-12-16 00:33:53 | [FluentCMS.Admin.RichText](https://www.nuget.org/packages/FluentCMS.Admin.RichText) | 1.1.0 | FluentCMS | The rich text editor of the FluentCMS admin, loaded the first time a form has a… |
| 2026-12-16 00:33:54 | [FluentCMS.Admin.Editor](https://www.nuget.org/packages/FluentCMS.Admin.Editor) | 1.1.0 | FluentCMS | The entry form of the FluentCMS admin, with its version history, preview, sched… |
| 2026-12-16 00:33:56 | [FluentCMS.Admin.Administration](https://www.nuget.org/packages/FluentCMS.Admin.Administration) | 1.1.0 | FluentCMS | The administration pages of the FluentCMS admin: users, roles, keys, members, s… |
| 2026-12-16 00:33:57 | [FluentCMS.Plugins.Media.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.Media.Admin) | 1.1.0 | FluentCMS | The admin half of the FluentCMS media plugin: the media library of the admin. |
| 2026-12-16 00:33:57 | [FluentCMS.Plugins.Search.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.Search.Admin) | 1.1.0 | FluentCMS | The admin half of the FluentCMS search plugin: the rebuild of the search index… |
| 2026-12-16 00:34:03 | [FluentCMS.Plugins.AiAssist.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.AiAssist.Admin) | 1.1.0 | FluentCMS | The admin half of the FluentCMS AI assist plugin: the AI actions of the editor… |
| 2026-12-16 00:34:04 | [FluentCMS.Plugins.MultiSite.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.MultiSite.Admin) | 1.1.0 | FluentCMS | The admin half of the FluentCMS multi-site plugin: the sites of the instance an… |
| 2026-12-16 00:34:56 | [TheHumanDev.Compy.CLI](https://www.nuget.org/packages/TheHumanDev.Compy.CLI) | 0.1.0-alpha | TheHumanDev | CLI library for Compy. Contains infrastructure for supporting commands and inte… |
| 2026-12-16 00:34:58 | [TheHumanDev.Compy](https://www.nuget.org/packages/TheHumanDev.Compy) | 0.1.0-alpha | TheHumanDev | Compiler and Language Server Protocol SDK. |
| 2026-12-16 00:37:40 | [Nefarius.Utilities.WinPerfAudit](https://www.nuget.org/packages/Nefarius.Utilities.WinPerfAudit) | 1.0.0 | Nefarius | Deterministic, zero-LLM Windows performance and idle-overhead triage CLI (Drive… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
