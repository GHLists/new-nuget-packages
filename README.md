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

## Latest list — 2026-12-23 23:23 UTC

New packages created between 2026-12-23 22:19 UTC and 2026-12-23 23:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T23-23-03-474841Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 22:23:43 | [Kimlik.Client](https://www.nuget.org/packages/Kimlik.Client) | 0.8.1 | Kimlik contributors | Typed client for the Kimlik Management API, with client credentials token handl… |
| 2026-12-23 22:23:44 | [Kimlik.AspNetCore](https://www.nuget.org/packages/Kimlik.AspNetCore) | 0.8.1 | Kimlik contributors | Protects ASP.NET Core APIs with Kimlik: access token and API key validation, pe… |
| 2026-12-23 22:23:44 | [Kimlik.Contracts](https://www.nuget.org/packages/Kimlik.Contracts) | 0.8.1 | Kimlik contributors | Public contract of Kimlik: Management and Account API models, webhook events, a… |
| 2026-12-23 22:29:52 | [GoNet.Modules.Cast](https://www.nuget.org/packages/GoNet.Modules.Cast) | 1.9.2 | Roman Lytvyn | Safe and predictable conversions between loosely typed values, a C# rewrite of… |
| 2026-12-23 22:31:40 | [GoNet.Modules.Copystructure](https://www.nuget.org/packages/GoNet.Modules.Copystructure) | 1.2.0 | Roman Lytvyn | Deep copies of arbitrary .NET object graphs, a C# rewrite of github.com/mitchel… |
| 2026-12-23 22:32:43 | [GoNet.Modules.GoUtils](https://www.nuget.org/packages/GoNet.Modules.GoUtils) | 1.1.1 | Roman Lytvyn | String, word and random-string helpers, a C# rewrite of github.com/Masterminds/… |
| 2026-12-23 22:33:04 | [GoNet.Modules.Mergo](https://www.nuget.org/packages/GoNet.Modules.Mergo) | 1.0.2 | Roman Lytvyn | Deep merging of structs, maps and slices, a C# rewrite of dario.cat/mergo. |
| 2026-12-23 22:33:23 | [GoNet.Modules.Crypto.Scrypt](https://www.nuget.org/packages/GoNet.Modules.Crypto.Scrypt) | 0.40.0 | Roman Lytvyn | scrypt key derivation, a C# rewrite of golang.org/x/crypto/scrypt. |
| 2026-12-23 22:33:24 | [GoNet.Modules.Crypto.Bcrypt](https://www.nuget.org/packages/GoNet.Modules.Crypto.Bcrypt) | 0.40.0 | Roman Lytvyn | bcrypt password hashing, a C# rewrite of golang.org/x/crypto/bcrypt. |
| 2026-12-23 22:33:25 | [GoNet.Modules.Crypto.Blowfish](https://www.nuget.org/packages/GoNet.Modules.Crypto.Blowfish) | 0.40.0 | Roman Lytvyn | Blowfish block cipher, a C# rewrite of golang.org/x/crypto/blowfish. |
| 2026-12-23 22:33:25 | [GoNet.Modules.Crypto.Pbkdf2](https://www.nuget.org/packages/GoNet.Modules.Crypto.Pbkdf2) | 0.40.0 | Roman Lytvyn | PBKDF2 key derivation (RFC 2898), a C# rewrite of golang.org/x/crypto/pbkdf2. |
| 2026-12-23 22:33:29 | [GoNet.Modules.Reflectwalk](https://www.nuget.org/packages/GoNet.Modules.Reflectwalk) | 1.0.2 | Roman Lytvyn | Walks arbitrary .NET object graphs and calls back into a walker for every value… |
| 2026-12-23 22:33:52 | [GoNet.Modules.Semver](https://www.nuget.org/packages/GoNet.Modules.Semver) | 3.4.0 | Roman Lytvyn | Semantic versions and version constraints, a C# rewrite of github.com/Mastermin… |
| 2026-12-23 22:34:05 | [GoNet.Modules.Xstrings](https://www.nuget.org/packages/GoNet.Modules.Xstrings) | 1.5.0 | Roman Lytvyn | Rune-aware string helpers (case conversion, justification, translation, word sp… |
| 2026-12-23 22:37:02 | [NwUi.ServerFunctions.Realtime.AspNetCore](https://www.nuget.org/packages/NwUi.ServerFunctions.Realtime.AspNetCore) | 0.23.0 | NetWasm.UI contributors | ASP.NET Core side of NetWasm.UI server-pushed query invalidation: AddServerInva… |
| 2026-12-23 22:37:02 | [NwUi.Realtime.AspNetCore](https://www.nuget.org/packages/NwUi.Realtime.AspNetCore) | 0.23.0 | NetWasm.UI contributors | ASP.NET Core side of NetWasm.UI realtime events: AddRealtime and MapRealtime se… |
| 2026-12-23 22:37:05 | [NwUi.Realtime](https://www.nuget.org/packages/NwUi.Realtime) | 0.23.0 | NetWasm.UI contributors | Realtime events for NetWasm.UI: the server publishes plain DTOs (IRealtimeEvent… |
| 2026-12-23 22:37:06 | [NwUi.ServerFunctions.Server](https://www.nuget.org/packages/NwUi.ServerFunctions.Server) | 0.23.0 | NetWasm.UI contributors | Server side of NetWasm.UI Server Functions for any host: guards that authorize… |
| 2026-12-23 22:37:07 | [NwUi.ServerFunctions.Realtime](https://www.nuget.org/packages/NwUi.ServerFunctions.Realtime) | 0.23.0 | NetWasm.UI contributors | Server-pushed query invalidation for NetWasm.UI Server Functions: when a comman… |
| 2026-12-23 22:44:29 | [XamlR.Server.Storage](https://www.nuget.org/packages/XamlR.Server.Storage) | 0.1.0 | XamlR contributors | XamlR server storage abstraction: IXamlStore (screens and the resource pack as… |
| 2026-12-23 22:44:30 | [XamlR.Server.Redis](https://www.nuget.org/packages/XamlR.Server.Redis) | 0.1.0 | XamlR contributors | Redis implementation of the XamlR server session store. |
| 2026-12-23 22:44:30 | [XamlR.Designer](https://www.nuget.org/packages/XamlR.Designer) | 0.1.0 | XamlR contributors | Razor components for building XamlR screens: screen list, authoring-XAML editor… |
| 2026-12-23 22:44:31 | [XamlR.Protocol](https://www.nuget.org/packages/XamlR.Protocol) | 0.1.0 | XamlR contributors | XamlR wire protocol: polymorphic DTOs, System.Text.Json source-generated serial… |
| 2026-12-23 22:44:32 | [XamlR.Server.Storage.MSSQL](https://www.nuget.org/packages/XamlR.Server.Storage.MSSQL) | 0.1.0 | XamlR contributors | Microsoft SQL Server / Azure SQL storage for XamlR screens (authoring XAML) via… |
| 2026-12-23 22:44:32 | [XamlR.Server](https://www.nuget.org/packages/XamlR.Server) | 0.1.0 | XamlR contributors | XamlR server: write MAUI UI logic in ASP.NET Core. AddXamlR / UseXamlR / MapXam… |
| 2026-12-23 22:44:33 | [XamlR.Server.Storage.PostgreSQL](https://www.nuget.org/packages/XamlR.Server.Storage.PostgreSQL) | 0.1.0 | XamlR contributors | PostgreSQL storage for XamlR screens (authoring XAML) via Npgsql: .AddPostgreSq… |
| 2026-12-23 22:44:33 | [XamlR.Client](https://www.nuget.org/packages/XamlR.Client) | 0.1.0 | XamlR contributors | XamlR client for .NET MAUI: renders server-driven XAML, routes actions, HTTP an… |
| 2026-12-23 22:44:34 | [XamlR.Server.Storage.S3](https://www.nuget.org/packages/XamlR.Server.Storage.S3) | 0.1.0 | XamlR contributors | Amazon S3 (and S3-compatible: MinIO, Yandex Object Storage, ...) storage for Xa… |
| 2026-12-23 22:44:35 | [XamlR.Server.Storage.MySQL](https://www.nuget.org/packages/XamlR.Server.Storage.MySQL) | 0.1.0 | XamlR contributors | MySQL / MariaDB storage for XamlR screens (authoring XAML) via MySqlConnector:… |
| 2026-12-23 22:44:35 | [XamlR.Server.Storage.MongoDB](https://www.nuget.org/packages/XamlR.Server.Storage.MongoDB) | 0.1.0 | XamlR contributors | MongoDB storage for XamlR screens (authoring XAML) via MongoDB.Driver: .AddMong… |
| 2026-12-23 22:44:36 | [XamlR.Management.Client](https://www.nuget.org/packages/XamlR.Management.Client) | 0.1.0 | XamlR contributors | Typed HttpClient for the XamlR management API: read the designer manifest, vali… |
| 2026-12-23 22:44:37 | [XamlR.Testing](https://www.nuget.org/packages/XamlR.Testing) | 0.1.0 | XamlR contributors | Network-free test host for XamlR screens: ScreenTestHost and FakeResponder. |
| 2026-12-23 22:55:03 | [ArchitecturalAnalysis](https://www.nuget.org/packages/ArchitecturalAnalysis) | 0.5.0 | Peter Ritchie | Validated project source code against architectural design configuration. |
| 2026-12-23 22:55:58 | [AioMcp.Plugins.ExperienceIntelligence](https://www.nuget.org/packages/AioMcp.Plugins.ExperienceIntelligence) | 1.0.0 | aio-plugins | Experience Intelligence: design knowledge and practical guidance for LLM-driven… |
| 2026-12-23 23:00:57 | [Xtate.IoProcessors.AspNetCore](https://www.nuget.org/packages/Xtate.IoProcessors.AspNetCore) | 0.5.4 | Sergii Artemenko | State Machine Framework |
| 2026-12-23 23:03:15 | [Bareproof.Aws](https://www.nuget.org/packages/Bareproof.Aws) | 0.1.1 | Bareproof contributors | Bareproof signing keys that never leave AWS KMS. |
| 2026-12-23 23:03:16 | [Bareproof.Core](https://www.nuget.org/packages/Bareproof.Core) | 0.1.1 | Bareproof contributors | Shared credential formats and cryptography for the Bareproof issuer and verifie… |
| 2026-12-23 23:03:18 | [Bareproof.Issuer](https://www.nuget.org/packages/Bareproof.Issuer) | 0.1.1 | Bareproof contributors | Issues one-time ISO mdoc credentials that each prove one fact, such as being ov… |
| 2026-12-23 23:03:18 | [GoNet.Modules.Decimal](https://www.nuget.org/packages/GoNet.Modules.Decimal) | 1.4.0 | Roman Lytvyn | Arbitrary-precision fixed-point decimal arithmetic, a C# rewrite of github.com/… |
| 2026-12-23 23:03:20 | [Bareproof.Issuer.AspNetCore](https://www.nuget.org/packages/Bareproof.Issuer.AspNetCore) | 0.1.1 | Bareproof contributors | Adds a Bareproof issuer to an ASP.NET Core app, to give users one-time credenti… |
| 2026-12-23 23:03:21 | [Bareproof.Redis](https://www.nuget.org/packages/Bareproof.Redis) | 0.1.1 | Bareproof contributors | Shared Bareproof storage in Redis or Valkey, for more than one server. |
| 2026-12-23 23:03:23 | [Bareproof.Testing](https://www.nuget.org/packages/Bareproof.Testing) | 0.1.1 | Bareproof contributors | A pretend wallet for testing Bareproof issuers and verifiers. Not for real wall… |
| 2026-12-23 23:03:25 | [Bareproof.Verifier](https://www.nuget.org/packages/Bareproof.Verifier) | 0.1.1 | Bareproof contributors | Asks a wallet to prove one fact, such as being over 18, over OpenID4VP, and che… |
| 2026-12-23 23:03:26 | [Bareproof.Verifier.AspNetCore](https://www.nuget.org/packages/Bareproof.Verifier.AspNetCore) | 0.1.1 | Bareproof contributors | Adds a Bareproof verifier to an ASP.NET Core app, to check one fact about a vis… |
| 2026-12-23 23:13:35 | [JsonExpressions.NET.JavaScript](https://www.nuget.org/packages/JsonExpressions.NET.JavaScript) | 0.1.0 | Jaliya Udagedara | Evaluates JsonExpressions.NET expressions as JavaScript with Jint. |
| 2026-12-23 23:13:35 | [JsonExpressions.NET.Core](https://www.nuget.org/packages/JsonExpressions.NET.Core) | 0.1.0 | Jaliya Udagedara | Finds and evaluates ${{ }} expressions embedded in JSON. Needs a language packa… |
| 2026-12-23 23:16:48 | [Shiny.Extensions.Push.AspNetCore](https://www.nuget.org/packages/Shiny.Extensions.Push.AspNetCore) | 3.0.0-beta-0009 | Allan Ritchie | ASP.NET Core endpoints for Shiny.Extensions.Push - the signed location query re… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
