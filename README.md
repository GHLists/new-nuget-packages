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

## Latest list — 2027-01-01 03:21 UTC

New packages created between 2027-01-01 02:19 UTC and 2027-01-01 03:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T03-21-24-351232Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 02:26:32 | [ZeroCSharp.Extensions.Options](https://www.nuget.org/packages/ZeroCSharp.Extensions.Options) | 0.30.0 | Zero C# contributors | Microsoft.Extensions.Options for native zero03 programs: IOptions<T>, IOptionsS… |
| 2027-01-01 02:27:38 | [Beskar.Time.AspNetCore](https://www.nuget.org/packages/Beskar.Time.AspNetCore) | 11.0.0 | Marvin Drude | ASP.NET Core integration for Beskar.Time: request timezone resolution middlewar… |
| 2027-01-01 02:27:39 | [Beskar.Time.Audit](https://www.nuget.org/packages/Beskar.Time.Audit) | 11.0.0 | Marvin Drude | Tamper-evident Beskar.Audit SHA-256 hash-chained observer for Beskar.Time DST a… |
| 2027-01-01 02:27:40 | [Beskar.Time](https://www.nuget.org/packages/Beskar.Time) | 11.0.0 | Marvin Drude | Span-first, NativeAOT date, time, timezone, DST transition, coarse/fake clock,… |
| 2027-01-01 02:27:40 | [Beskar.Time.Contracts](https://www.nuget.org/packages/Beskar.Time.Contracts) | 11.0.0 | Marvin Drude | Lightweight, zero-reflection contracts for Beskar.Time: nanosecond blittable In… |
| 2027-01-01 02:27:41 | [Beskar.Time.Validation](https://www.nuget.org/packages/Beskar.Time.Validation) | 11.0.0 | Marvin Drude | Zero-allocation Beskar.Validation extensions for Beskar.Time instants, dates, d… |
| 2027-01-01 02:27:42 | [Beskar.Time.EntityFrameworkCore](https://www.nuget.org/packages/Beskar.Time.EntityFrameworkCore) | 11.0.0 | Marvin Drude | NativeAOT-friendly EF Core value converters and one-line ModelConfigurationBuil… |
| 2027-01-01 02:31:09 | [Qodalis.Server.Plugin.Ai](https://www.nuget.org/packages/Qodalis.Server.Plugin.Ai) | 3.6.0 | Nicolae Lupei | AI assistant core plugin for Qodalis Server: the contract of a model provider,… |
| 2027-01-01 02:31:16 | [Qodalis.Server.Plugin.Ai.Ollama](https://www.nuget.org/packages/Qodalis.Server.Plugin.Ai.Ollama) | 3.6.0 | Nicolae Lupei | Ollama model provider for the AI assistant of Qodalis Server: the local or host… |
| 2027-01-01 02:31:28 | [Qodalis.Server.Plugin.Ai.OpenAi](https://www.nuget.org/packages/Qodalis.Server.Plugin.Ai.OpenAi) | 3.6.0 | Nicolae Lupei | OpenAI-compatible model provider for the AI assistant of Qodalis Server: the Ch… |
| 2027-01-01 02:31:35 | [Qodalis.Server.Plugin.Ai.Anthropic](https://www.nuget.org/packages/Qodalis.Server.Plugin.Ai.Anthropic) | 3.6.0 | Nicolae Lupei | Anthropic model provider for the AI assistant of Qodalis Server: the Messages A… |
| 2027-01-01 02:37:51 | [RoguelikeToolkit.Actions](https://www.nuget.org/packages/RoguelikeToolkit.Actions) | 0.1.0 | RoguelikeToolkit Contributors | Building blocks for the rules of turn-based games: actions, damage and stat mod… |
| 2027-01-01 02:37:54 | [RoguelikeToolkit.Turns](https://www.nuget.org/packages/RoguelikeToolkit.Turns) | 0.1.0 | RoguelikeToolkit Contributors | Turn scheduler for turn-based games: decides who acts next when actions take di… |
| 2027-01-01 02:48:28 | [Elarion.Agents](https://www.nuget.org/packages/Elarion.Agents) | 0.6.0 | Simon Wimmesberger | Agents for Elarion (ADR-0207): an agent talks to a model endpoint the applicati… |
| 2027-01-01 02:48:29 | [Elarion.Agents.Copilot](https://www.nuget.org/packages/Elarion.Agents.Copilot) | 0.6.0 | Simon Wimmesberger | The agent runtime of Elarion's agents (ADR-0207) over Microsoft.Copilot.SDK: a… |
| 2027-01-01 02:48:41 | [Elarion.AspNetCore.WebUi](https://www.nuget.org/packages/Elarion.AspNetCore.WebUi) | 0.6.0 | Simon Wimmesberger | Serves an application's built web UI from inside its own assembly or Native AOT… |
| 2027-01-01 02:48:42 | [Elarion.Auditing](https://www.nuget.org/packages/Elarion.Auditing) | 0.6.0 | Simon Wimmesberger | Durable audit trail for Elarion on the SQL session (ADR-0045, ADR-0145): the ap… |
| 2027-01-01 02:48:50 | [Elarion.ClientCommands](https://www.nuget.org/packages/Elarion.ClientCommands) | 0.6.0 | Simon Wimmesberger | Client commands for Elarion (spec 0144, ADR-0293): an application tells the cli… |
| 2027-01-01 02:48:58 | [Elarion.DataProtection](https://www.nuget.org/packages/Elarion.DataProtection) | 0.6.0 | Simon Wimmesberger | ASP.NET Core Data Protection for an Elarion application. Protected columns: ICo… |
| 2027-01-01 02:49:00 | [Elarion.Devices.AspNetCore](https://www.nuget.org/packages/Elarion.Devices.AspNetCore) | 0.6.0 | Simon Wimmesberger | Elarion devices on ASP.NET Core. MapElarionDeviceProtocol serves the published… |
| 2027-01-01 02:49:02 | [Elarion.Devices.Client](https://www.nuget.org/packages/Elarion.Devices.Client) | 0.6.0 | Simon Wimmesberger | A device in .NET that speaks the Elarion device protocol (ADR-0280): it pairs,… |
| 2027-01-01 02:49:03 | [Elarion.Devices.Updates](https://www.nuget.org/packages/Elarion.Devices.Updates) | 0.6.0 | Simon Wimmesberger | Updates of device software for Elarion (ADR-0281): IDeviceReleases keeps releas… |
| 2027-01-01 02:49:04 | [Elarion.DurableObjects](https://www.nuget.org/packages/Elarion.DurableObjects) | 0.6.0 | Simon Wimmesberger | Durable objects for Elarion (spec 0074, ADR-0231): a class marked [DurableObjec… |
| 2027-01-01 02:49:14 | [Elarion.Identity](https://www.nuget.org/packages/Elarion.Identity) | 0.6.0 | Simon Wimmesberger | ASP.NET Core Identity on the SQL session, without EF Core (ADR-0288): the user… |
| 2027-01-01 02:49:15 | [Elarion.Jobs](https://www.nuget.org/packages/Elarion.Jobs) | 0.6.0 | Simon Wimmesberger | Durable jobs for Elarion (ADR-0221): a command handler marked [Job] is enqueued… |
| 2027-01-01 02:49:16 | [Elarion.Journals](https://www.nuget.org/packages/Elarion.Journals) | 0.6.0 | Simon Wimmesberger | A journal on the application's own database (ADR-0275): entries appended in the… |
| 2027-01-01 02:49:19 | [Elarion.Mail](https://www.nuget.org/packages/Elarion.Mail) | 0.6.0 | Simon Wimmesberger | Mail for Elarion (spec 0158, ADR-0311): a module enqueues a mail with IMailer i… |
| 2027-01-01 02:49:20 | [Elarion.Messaging.Journals](https://www.nuget.org/packages/Elarion.Messaging.Journals) | 0.6.0 | Simon Wimmesberger | Durable integration events for Elarion (ADR-0275): a publish appends one entry… |
| 2027-01-01 02:49:21 | [Elarion.Queues](https://www.nuget.org/packages/Elarion.Queues) | 0.6.0 | Simon Wimmesberger | A queue on the application's own database (ADR-0275): messages sent in the call… |
| 2027-01-01 02:49:22 | [Elarion.RateLimiting](https://www.nuget.org/packages/Elarion.RateLimiting) | 0.6.0 | Simon Wimmesberger | Counts the calls of operations with [RateLimit] for Elarion, with the rate limi… |
| 2027-01-01 02:49:25 | [Elarion.Schema](https://www.nuget.org/packages/Elarion.Schema) | 0.6.0 | Simon Wimmesberger | Exports Elarion's schema (rpc-schema.json): the operations of the operation wir… |
| 2027-01-01 02:49:34 | [Elarion.Templates](https://www.nuget.org/packages/Elarion.Templates) | 0.6.0 | Simon Wimmesberger | dotnet new templates for Elarion: elarion-module creates a packaged module that… |
| 2027-01-01 02:49:35 | [Elarion.Tenancy](https://www.nuget.org/packages/Elarion.Tenancy) | 0.6.0 | Simon Wimmesberger | Several tenants in one instance of an Elarion application (ADR-0327): each has… |
| 2027-01-01 02:49:36 | [Elarion.Tenancy.AspNetCore](https://www.nuget.org/packages/Elarion.Tenancy.AspNetCore) | 0.6.0 | Simon Wimmesberger | The tenant of an HTTP request for Elarion.Tenancy (ADR-0327): AddElarionTenantO… |
| 2027-01-01 02:49:37 | [Elarion.Testing](https://www.nuget.org/packages/Elarion.Testing) | 0.6.0 | Simon Wimmesberger | Test support for Elarion applications, referenced by an application's test proj… |
| 2027-01-01 02:49:38 | [Elarion.Testing.AspNetCore](https://www.nuget.org/packages/Elarion.Testing.AspNetCore) | 0.6.0 | Simon Wimmesberger | Test support for an Elarion web host a test composes (spec 0055): ElarionWebTes… |
| 2027-01-01 02:49:40 | [Elarion.Testing.PostgreSql](https://www.nuget.org/packages/Elarion.Testing.PostgreSql) | 0.6.0 | Simon Wimmesberger | A PostgreSQL server for Elarion's test support (ADR-0154): one container per te… |
| 2027-01-01 02:49:49 | [Elarion.WebhookReceivers.AspNetCore](https://www.nuget.org/packages/Elarion.WebhookReceivers.AspNetCore) | 0.6.0 | Simon Wimmesberger | Incoming webhooks for Elarion on ASP.NET Core (spec 0160, ADR-0313): a module d… |
| 2027-01-01 02:49:50 | [Elarion.Webhooks](https://www.nuget.org/packages/Elarion.Webhooks) | 0.6.0 | Simon Wimmesberger | Outgoing webhooks for Elarion (spec 0159, ADR-0312): a module declares events f… |
| 2027-01-01 02:49:51 | [Elarion.Workflows](https://www.nuget.org/packages/Elarion.Workflows) | 0.6.0 | Simon Wimmesberger | Durable workflows for Elarion (spec 0083): a class marked [Workflow] sends hand… |
| 2027-01-01 02:50:56 | [kajarlabs.Framework](https://www.nuget.org/packages/kajarlabs.Framework) | 0.1.0 | KAJAR LABORATORIES | A lean, extensible game framework for .NET. |
| 2027-01-01 02:50:57 | [kajarlabs.Framework.DevTools](https://www.nuget.org/packages/kajarlabs.Framework.DevTools) | 0.1.0 | KAJAR LABORATORIES | UI-agnostic runtime introspection, telemetry snapshots, log ring buffer, and Na… |
| 2027-01-01 02:50:57 | [kajarlabs.Framework.DevTools.Mcp](https://www.nuget.org/packages/kajarlabs.Framework.DevTools.Mcp) | 0.1.0 | KAJAR LABORATORIES | NativeAOT-compatible Model Context Protocol (MCP) Streamable HTTP server for li… |
| 2027-01-01 02:50:58 | [kajarlabs.Framework.Scene.Transforms](https://www.nuget.org/packages/kajarlabs.Framework.Scene.Transforms) | 0.1.0 | KAJAR LABORATORIES | Fluent transform timelines, easing curves, and animation sequences for kajarlab… |
| 2027-01-01 02:50:59 | [kajarlabs.Framework.Testing](https://www.nuget.org/packages/kajarlabs.Framework.Testing) | 0.1.0 | KAJAR LABORATORIES | Runner-agnostic TestScene, TestSceneClock, step engine, and deterministic headl… |
| 2027-01-01 02:50:59 | [kajarlabs.Framework.Testing.Browser](https://www.nuget.org/packages/kajarlabs.Framework.Testing.Browser) | 0.1.0 | KAJAR LABORATORIES | Interactive visual TestBrowser runner built on kajarlabs.Framework.UI for brows… |
| 2027-01-01 02:51:00 | [kajarlabs.Framework.Testing.Xunit](https://www.nuget.org/packages/kajarlabs.Framework.Testing.Xunit) | 0.1.0 | KAJAR LABORATORIES | xUnit v3 adapter for running runner-agnostic kajarlabs.Framework.Testing TestSc… |
| 2027-01-01 02:51:00 | [kajarlabs.Framework.UI](https://www.nuget.org/packages/kajarlabs.Framework.UI) | 0.1.0 | KAJAR LABORATORIES | Screen navigation, layout containers, and interactive UI controls for kajarlabs… |
| 2027-01-01 02:53:35 | [GerardSmit.NativeAOT.LLVM.WasiSdk.33.linux-arm64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.33.linux-arm64) | 33.0.0 | Gerard Smit | The part of WASI SDK 33.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:39 | [GerardSmit.NativeAOT.LLVM.WasiSdk.33.linux-x64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.33.linux-x64) | 33.0.0 | Gerard Smit | The part of WASI SDK 33.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:42 | [GerardSmit.NativeAOT.LLVM.WasiSdk.33.osx-arm64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.33.osx-arm64) | 33.0.0 | Gerard Smit | The part of WASI SDK 33.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:45 | [GerardSmit.NativeAOT.LLVM.WasiSdk.33.win-x64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.33.win-x64) | 33.0.0 | Gerard Smit | The part of WASI SDK 33.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:48 | [GerardSmit.NativeAOT.LLVM.WasiSdk.35.linux-arm64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.35.linux-arm64) | 35.0.0 | Gerard Smit | The part of WASI SDK 35.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:51 | [GerardSmit.NativeAOT.LLVM.WasiSdk.35.linux-x64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.35.linux-x64) | 35.0.0 | Gerard Smit | The part of WASI SDK 35.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:54 | [GerardSmit.NativeAOT.LLVM.WasiSdk.35.osx-arm64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.35.osx-arm64) | 35.0.0 | Gerard Smit | The part of WASI SDK 35.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:53:58 | [GerardSmit.NativeAOT.LLVM.WasiSdk.35.win-x64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.WasiSdk.35.win-x64) | 35.0.0 | Gerard Smit | The part of WASI SDK 35.0 that the MSBuild SDK GerardSmit.NativeAOT.LLVM uses o… |
| 2027-01-01 02:54:02 | [GerardSmit.NativeAOT.LLVM.Clang.22.linux-arm64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.Clang.22.linux-arm64) | 22.1.8.1 | Gerard Smit | The clang of LLVM 22.1.8 that the MSBuild SDK GerardSmit.NativeAOT.LLVM compile… |
| 2027-01-01 02:54:06 | [GerardSmit.NativeAOT.LLVM.Clang.22.linux-x64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.Clang.22.linux-x64) | 22.1.8.1 | Gerard Smit | The clang of LLVM 22.1.8 that the MSBuild SDK GerardSmit.NativeAOT.LLVM compile… |
| 2027-01-01 02:54:10 | [GerardSmit.NativeAOT.LLVM.Clang.22.osx-arm64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.Clang.22.osx-arm64) | 22.1.8.1 | Gerard Smit | The clang of LLVM 22.1.8 that the MSBuild SDK GerardSmit.NativeAOT.LLVM compile… |
| 2027-01-01 02:54:13 | [GerardSmit.NativeAOT.LLVM.Clang.22.win-x64](https://www.nuget.org/packages/GerardSmit.NativeAOT.LLVM.Clang.22.win-x64) | 22.1.8.1 | Gerard Smit | The clang of LLVM 22.1.8 that the MSBuild SDK GerardSmit.NativeAOT.LLVM compile… |
| 2027-01-01 03:13:18 | [DataJuggler.DataTier.Next.ProjectTemplates](https://www.nuget.org/packages/DataJuggler.DataTier.Next.ProjectTemplates) | 1.0.0 | Data Juggler | The project templates used by DataTier.Next. One template targets .NET 10 or .N… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
