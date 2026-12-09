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

## Latest list — 2026-12-09 21:19 UTC

New packages created between 2026-12-09 20:21 UTC and 2026-12-09 21:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T21-19-27-067512Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 20:27:57 | [HttpClient.API.Extensions](https://www.nuget.org/packages/HttpClient.API.Extensions) | 2.0.1 | Pablo Martinez | Configures an HttpClient from IConfiguration: base URL, timeout and a Polly v8… |
| 2026-12-09 20:31:34 | [NetAgents.Mcp](https://www.nuget.org/packages/NetAgents.Mcp) | 0.4.0 | Alexander Nachtmann | Runtime for NetAgents.Mcp source generator: MCP transport, DI extensions, hosti… |
| 2026-12-09 20:31:35 | [NetAgents.Mcp.Abstractions](https://www.nuget.org/packages/NetAgents.Mcp.Abstractions) | 0.4.0 | Alexander Nachtmann | Marker attributes for NetAgents.Mcp source generator: [McpServer] and [Tool]. |
| 2026-12-09 20:31:37 | [NetAgents.Mcp.Generator](https://www.nuget.org/packages/NetAgents.Mcp.Generator) | 0.4.0 | Alexander Nachtmann | Source generator that transforms [Tool]-annotated methods into MCP-callable too… |
| 2026-12-09 20:44:05 | [PigmentApp.Api](https://www.nuget.org/packages/PigmentApp.Api) | 1.0.0 | Adam Fisher | A strongly-typed .NET client for the Pigment External API (imports, exports, da… |
| 2026-12-09 20:45:02 | [Smaoin.Shared.BusinessVerification](https://www.nuget.org/packages/Smaoin.Shared.BusinessVerification) | 1.3.1 | Smaoin Ltd | UK business identity verification (Companies House company lookup + HMRC VAT nu… |
| 2026-12-09 20:45:05 | [Smaoin.Shared.Email](https://www.nuget.org/packages/Smaoin.Shared.Email) | 1.3.1 | Smaoin Ltd | SMTP email sending with MailKit and Handlebars template rendering for Smaoin si… |
| 2026-12-09 20:45:06 | [Smaoin.Shared.Encryption](https://www.nuget.org/packages/Smaoin.Shared.Encryption) | 1.3.1 | Smaoin Ltd | AES-256 encryption service for Smaoin sites. |
| 2026-12-09 20:45:09 | [Smaoin.Shared.Passkeys](https://www.nuget.org/packages/Smaoin.Shared.Passkeys) | 1.3.1 | Smaoin Ltd | Passkey (WebAuthn) sign-in for Smaoin sites over ASP.NET Core Identity: user ve… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
