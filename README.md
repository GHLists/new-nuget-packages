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

## Latest list — 2026-12-27 17:20 UTC

New packages created between 2026-12-27 16:22 UTC and 2026-12-27 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T17-20-04-138326Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 16:26:25 | [Tedeapolis.CodeWalker.LinuxParser.linux-x64](https://www.nuget.org/packages/Tedeapolis.CodeWalker.LinuxParser.linux-x64) | 1.0.1 | Niek Schoemaker | Checks and fixes the streamed assets (ydr, ydd, yft, ytd, ybn, ytyp, ymap) of a… |
| 2026-12-27 16:26:26 | [Tedeapolis.CodeWalker.LinuxParser](https://www.nuget.org/packages/Tedeapolis.CodeWalker.LinuxParser) | 1.0.1 | Niek Schoemaker | Checks and fixes the streamed assets (ydr, ydd, yft, ytd, ybn, ytyp, ymap) of a… |
| 2026-12-27 16:26:26 | [Tedeapolis.CodeWalker.Core](https://www.nuget.org/packages/Tedeapolis.CodeWalker.Core) | 1.0.1 | Niek Schoemaker | Reads and writes GTA V game files (rpf, ydr, ydd, yft, ytd, ybn, ymap, ytyp and… |
| 2026-12-27 16:26:27 | [Tedeapolis.CodeWalker.LinuxParser.any](https://www.nuget.org/packages/Tedeapolis.CodeWalker.LinuxParser.any) | 1.0.1 | Niek Schoemaker | Checks and fixes the streamed assets (ydr, ydd, yft, ytd, ybn, ytyp, ymap) of a… |
| 2026-12-27 16:26:28 | [Tedeapolis.CodeWalker.LinuxParser.win-x64](https://www.nuget.org/packages/Tedeapolis.CodeWalker.LinuxParser.win-x64) | 1.0.1 | Niek Schoemaker | Checks and fixes the streamed assets (ydr, ydd, yft, ytd, ybn, ytyp, ymap) of a… |
| 2026-12-27 16:33:22 | [SmartPlatform.Edge.Contracts](https://www.nuget.org/packages/SmartPlatform.Edge.Contracts) | 0.1.0 | SmartPlatform | Wire contracts shared by the SmartPlatform Edge SDK and EdgeBase: schema/DTO mo… |
| 2026-12-27 16:33:23 | [SmartPlatform.Edge.Sdk](https://www.nuget.org/packages/SmartPlatform.Edge.Sdk) | 0.1.0 | SmartPlatform | C# SDK for building SmartPlatform edge applications: attribute-declared EdgeMod… |
| 2026-12-27 16:37:00 | [Gears.Testing](https://www.nuget.org/packages/Gears.Testing) | 0.3.2 | Jacob Dahlke | xUnit tests for Gears storage providers: derive from StorageProviderTestsBase t… |
| 2026-12-27 16:37:26 | [Sendium.Client](https://www.nuget.org/packages/Sendium.Client) | 1.0.0 | bugnuker | Typed .NET client for the Sendium email platform. |
| 2026-12-27 16:37:51 | [Meteor.Addons](https://www.nuget.org/packages/Meteor.Addons) | 0.1.0 | IslePilot | Write addons for IslePilot Meteor, a game server for The Isle Evrima: events, h… |
| 2026-12-27 16:38:05 | [Meteor.Addons.Templates](https://www.nuget.org/packages/Meteor.Addons.Templates) | 0.1.0 | IslePilot | dotnet new meteor-addon: a ready project for an addon of IslePilot Meteor. |
| 2026-12-27 16:53:54 | [Defement.Shortcuts](https://www.nuget.org/packages/Defement.Shortcuts) | 1.0.0 | Sleddie | Useful if you are going to set up shortcuts for your app. |
| 2026-12-27 16:56:29 | [TteLcl.CsvTools](https://www.nuget.org/packages/TteLcl.CsvTools) | 1.0.0 | TteLcl | Package Description |
| 2026-12-27 16:56:54 | [ang-Crosscutting.Cache](https://www.nuget.org/packages/ang-Crosscutting.Cache) | 2.0.0 | Crosscutting.Cache | Hybrid cache crosscutting concern |
| 2026-12-27 16:59:48 | [OCP.Plugin.SDK](https://www.nuget.org/packages/OCP.Plugin.SDK) | 0.9.11 | OCP contributors | Build plugins for Open Calculation Platform (OCP): the plugin API, helpers and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
