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

## Latest list — 2026-12-12 07:21 UTC

New packages created between 2026-12-12 06:20 UTC and 2026-12-12 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T07-21-33-952831Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 06:22:55 | [YuuSaku.Text.Utf8Json](https://www.nuget.org/packages/YuuSaku.Text.Utf8Json) | 1.0.0 | Utf8Json | 'Utf8Json' is a high-performance, memory-efficient JSON parsing library for .NE… |
| 2026-12-12 06:25:04 | [AIGuiders.Platform.Authoring.Sat.Adr](https://www.nuget.org/packages/AIGuiders.Platform.Authoring.Sat.Adr) | 0.32.2 | AI Guiders | ADR facts-block Sat observer (SAT-001 Epic B / FSHARP-0006 / FSHARP-0007). |
| 2026-12-12 06:30:22 | [AIGuiders.Platform.Authoring.Sat.Config](https://www.nuget.org/packages/AIGuiders.Platform.Authoring.Sat.Config) | 0.32.2 | AI Guiders | Config quarry Sat observer and pilot *.config.gdl parser (SAT-001 Epic C / ADR-… |
| 2026-12-12 06:35:10 | [AIGuiders.Platform.Authoring.Sat.IdeSession](https://www.nuget.org/packages/AIGuiders.Platform.Authoring.Sat.IdeSession) | 0.32.2 | AI Guiders | IDE session gate catalog SAT observer (SAT-001 Epic D). |
| 2026-12-12 06:44:02 | [ViewStateReader.Tool](https://www.nuget.org/packages/ViewStateReader.Tool) | 0.1.0 | cadamsmith | Command-line ViewState decoder: point it at a saved Web Forms page or a raw __V… |
| 2026-12-12 06:44:02 | [ViewStateReader](https://www.nuget.org/packages/ViewStateReader) | 0.1.0 | cadamsmith | Safe, read-only decoder for ASP.NET Web Forms ViewState. Reads the ObjectStateF… |
| 2026-12-12 06:45:00 | [AIGuiders.Platform.Execution.Cockpit.Abstractions](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.Abstractions) | 0.32.2 | AI Guiders | Cockpit layer contracts: CCU, DAL, channel, CDS, compositor (CIDE ADR 0036/0097… |
| 2026-12-12 06:45:02 | [AIGuiders.Platform.Execution.Cockpit.Cds](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.Cds) | 0.32.2 | AI Guiders | CDS execution shell — decision shapes in Platform.Modeling.Cockpit.Cds (F#). |
| 2026-12-12 06:45:03 | [AIGuiders.Platform.Execution.Cockpit.Channels](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.Channels) | 0.32.2 | AI Guiders | Channel CCU runtime: IDE Health, Environment Readiness (CIDE ADR 0036/0095). |
| 2026-12-12 06:45:05 | [AIGuiders.Platform.Execution.Cockpit.Composition](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.Composition) | 0.32.2 | AI Guiders | Surface compositor scene/payload DTOs for desk seats/tiles (ADR 0036). |
| 2026-12-12 06:45:06 | [AIGuiders.Platform.Execution.Cockpit.DataBus](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.DataBus) | 0.32.2 | AI Guiders | Thin in-process DataBus runtime — event schema in Platform.Modeling.Cockpit.Dat… |
| 2026-12-12 06:45:08 | [AIGuiders.Platform.Execution.Cockpit.Ids](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.Ids) | 0.32.2 | AI Guiders | IDS overlay contracts (CIDE ADR 0079) — orthogonal to CDS. |
| 2026-12-12 06:45:09 | [AIGuiders.Platform.Execution.Cockpit.Transport](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Cockpit.Transport) | 0.32.2 | AI Guiders | Bounded ingress transport kit (CIDE ADR 0094). |
| 2026-12-12 06:45:11 | [AIGuiders.Platform.Execution.CommandPlane](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane) | 0.32.2 | AI Guiders | Command plane hub: GoF command contracts and registry (GUIDERS-ADR-0009, ADR-00… |
| 2026-12-12 06:45:12 | [AIGuiders.Platform.Execution.CommandPlane.ArgSuggestions](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.ArgSuggestions) | 0.32.2 | AI Guiders | Federated arg suggestion broker and planet provider registry (GUIDERS-ADR-0040). |
| 2026-12-12 06:45:14 | [AIGuiders.Platform.Execution.CommandPlane.Binding](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Binding) | 0.32.2 | AI Guiders | Binding mechanic core: gesture catalog, layered merge (GUIDERS-ADR-0017). |
| 2026-12-12 06:45:15 | [AIGuiders.Platform.Execution.CommandPlane.Binding.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Binding.Sources) | 0.32.2 | AI Guiders | Binding catalog meta-bundle: Toml + Json + File + Database (GUIDERS-ADR-0017). |
| 2026-12-12 06:45:17 | [AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.Database](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.Database) | 0.32.2 | AI Guiders | Database transport for binding catalogs (GUIDERS-ADR-0017). |
| 2026-12-12 06:45:18 | [AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.File](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.File) | 0.32.2 | AI Guiders | File transport for binding catalogs (GUIDERS-ADR-0017). |
| 2026-12-12 06:45:20 | [AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.Json](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.Json) | 0.32.2 | AI Guiders | JSON binding catalog format (GUIDERS-ADR-0017). |
| 2026-12-12 06:45:22 | [AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.Toml](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Binding.Sources.Toml) | 0.32.2 | AI Guiders | TOML binding catalog format (hotkeys.toml quarry, GUIDERS-ADR-0017). |
| 2026-12-12 06:45:23 | [AIGuiders.Platform.Execution.CommandPlane.Catalog](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog) | 0.32.2 | AI Guiders | Command catalog guild: descriptors, index, merge, content sources contract (GUI… |
| 2026-12-12 06:45:25 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.CodeGen](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.CodeGen) | 0.32.2 | AI Guiders | Emit MCP and wire artifacts from .catalog (GUIDERS-ADR-0047). |
| 2026-12-12 06:45:26 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources) | 0.32.2 | AI Guiders | Command catalog sources meta-bundle: File + Database + JSON/TOML/XML facades (G… |
| 2026-12-12 06:45:28 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Database](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Database) | 0.32.2 | AI Guiders | Database-backed command catalog source (delegate loader) (GUIDERS-ADR-0013). |
| 2026-12-12 06:45:29 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.File](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.File) | 0.32.2 | AI Guiders | File-backed command catalog sources: path + extension dispatch, embedded resour… |
| 2026-12-12 06:45:31 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Json](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Json) | 0.32.2 | AI Guiders | JSON command catalog source reader (GUIDERS-ADR-0013). |
| 2026-12-12 06:45:32 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Toml](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Toml) | 0.32.2 | AI Guiders | TOML command catalog source reader (GUIDERS-ADR-0013). |
| 2026-12-12 06:45:34 | [AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Xml](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Catalog.Sources.Xml) | 0.32.2 | AI Guiders | XML command catalog source reader (GUIDERS-ADR-0013). |
| 2026-12-12 06:45:35 | [AIGuiders.Platform.Execution.CommandPlane.Constructors](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Constructors) | 0.32.2 | AI Guiders | Value constructors for command arg tails — surface-agnostic (GUIDERS-ADR-0035,… |
| 2026-12-12 06:45:37 | [AIGuiders.Platform.Execution.CommandPlane.Melody](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Melody) | 0.32.2 | AI Guiders | Melody invocation mechanic: descriptors, line profile, policy (GUIDERS-ADR-0015… |
| 2026-12-12 06:45:38 | [AIGuiders.Platform.Execution.CommandPlane.PrefixArmed](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.PrefixArmed) | 0.32.2 | AI Guiders | Prefix-Armed Completion (PAC) — profile-driven arg-tail mechanic (GUIDERS-ADR-0… |
| 2026-12-12 06:45:40 | [AIGuiders.Platform.Execution.CommandPlane.PrefixArmed.Locale](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.PrefixArmed.Locale) | 0.32.2 | AI Guiders | PAC locale date profile adapter (GUIDERS-ADR-0037). |
| 2026-12-12 06:45:41 | [AIGuiders.Platform.Execution.CommandPlane.Slash](https://www.nuget.org/packages/AIGuiders.Platform.Execution.CommandPlane.Slash) | 0.32.2 | AI Guiders | Slash invocation mechanic: catalog index, resolve, completion, guidance (GUIDER… |
| 2026-12-12 06:45:43 | [AIGuiders.Platform.Execution.Configurations.Project](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Configurations.Project) | 0.32.2 | AI Guiders | CDP project.toml document IR (format-agnostic). |
| 2026-12-12 06:45:44 | [AIGuiders.Platform.Execution.Configurations.Project.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Configurations.Project.Sources) | 0.32.2 | AI Guiders | Source-aware loaders for project.toml → ProjectDocument. |
| 2026-12-12 06:45:46 | [AIGuiders.Platform.Execution.Configurations.Workspace](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Configurations.Workspace) | 0.32.2 | AI Guiders | workspace.toml document IR (format-agnostic). |
| 2026-12-12 06:45:47 | [AIGuiders.Platform.Execution.Configurations.Workspace.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Configurations.Workspace.Sources) | 0.32.2 | AI Guiders | Source-aware loaders for workspace.toml → WorkspaceDocument. |
| 2026-12-12 06:45:49 | [AIGuiders.Platform.Execution.Documentation.Anchors](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Anchors) | 0.32.2 | AI Guiders | Obsolete shim — types forwarded to Documentation.Relations (federation ship-17). |
| 2026-12-12 06:45:50 | [AIGuiders.Platform.Execution.Documentation.Correspondence.Core](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Correspondence.Core) | 0.32.2 | AI Guiders | Correspondence IR: forward/reverse anchors, result bundle (GUIDERS-ADR-0028). |
| 2026-12-12 06:45:52 | [AIGuiders.Platform.Execution.Documentation.Correspondence.Resolve](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Correspondence.Resolve) | 0.32.2 | AI Guiders | Compose forward + reverse correspondence bundle (GUIDERS-ADR-0028). |
| 2026-12-12 06:45:53 | [AIGuiders.Platform.Execution.Documentation.Correspondence.Reverse](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Correspondence.Reverse) | 0.32.2 | AI Guiders | Reverse doc↔code scan in markdown (GUIDERS-ADR-0028). |
| 2026-12-12 06:45:55 | [AIGuiders.Platform.Execution.Documentation.Correspondence.Workspace](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Correspondence.Workspace) | 0.32.2 | AI Guiders | Forward ADR/feature map from workspace document (GUIDERS-ADR-0028). |
| 2026-12-12 06:45:56 | [AIGuiders.Platform.Execution.Documentation.LinkCheck](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.LinkCheck) | 0.32.2 | AI Guiders | Markdown Family:doc anchor dry-resolve (GUIDERS-ADR-0027). |
| 2026-12-12 06:45:58 | [AIGuiders.Platform.Execution.Documentation.LinkMutate](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.LinkMutate) | 0.32.2 | AI Guiders | Patch Family:doc bracket wires after symbol rename (GUIDERS-ADR-0027). |
| 2026-12-12 06:45:59 | [AIGuiders.Platform.Execution.Documentation.Relations](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Relations) | 0.32.2 | AI Guiders | Family:doc RelationSpec / bracket wire resolve against symbol catalogs. |
| 2026-12-12 06:46:01 | [AIGuiders.Platform.Execution.Documentation.Reports](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Documentation.Reports) | 0.32.2 | AI Guiders | Generated notation vocabulary reports (ReaderId, catalog aliases). |
| 2026-12-12 06:46:02 | [AIGuiders.Platform.Execution.Ide.Session](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Ide.Session) | 0.32.2 | AI Guiders | IDE solution session orchestrator host — loads Modeling graph via ports. |
| 2026-12-12 06:46:04 | [AIGuiders.Platform.Execution.Ide.Session.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Ide.Session.Sources) | 0.32.2 | AI Guiders | IDE session port IO — slnx/workspace scan (plan §7). |
| 2026-12-12 06:46:05 | [AIGuiders.Platform.Execution.Language](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language) | 0.32.2 | AI Guiders | Language Resolver Center — federation gateway for IDE language verbs. |
| 2026-12-12 06:46:06 | [AIGuiders.Platform.Execution.Language.Adapters.Fcs](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language.Adapters.Fcs) | 0.32.2 | AI Guiders | F# Compiler Service host lifecycle — materialize/invalidate @ WorkspaceView rev… |
| 2026-12-12 06:46:08 | [AIGuiders.Platform.Execution.Language.CSharp.Anchors](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language.CSharp.Anchors) | 0.32.2 | AI Guiders | Obsolete shim — types forwarded to Language.CSharp.Relations (federation ship-1… |
| 2026-12-12 06:46:09 | [AIGuiders.Platform.Execution.Language.CSharp.Relations](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language.CSharp.Relations) | 0.32.2 | AI Guiders | C# RelationSpec / bracket wire resolve via Roslyn syntax parse. |
| 2026-12-12 06:46:11 | [AIGuiders.Platform.Execution.Language.CSharp.Symbols](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language.CSharp.Symbols) | 0.32.2 | AI Guiders | C# syntax-tree symbol index for documentation anchors (no MSBuild). |
| 2026-12-12 06:46:12 | [AIGuiders.Platform.Execution.Language.Xml.Anchors](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language.Xml.Anchors) | 0.32.2 | AI Guiders | Obsolete shim — types forwarded to Language.Xml.Relations (federation ship-16). |
| 2026-12-12 06:46:14 | [AIGuiders.Platform.Execution.Language.Xml.Relations](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Language.Xml.Relations) | 0.32.2 | AI Guiders | XML RelationSpec / X: wire resolve via text walk. |
| 2026-12-12 06:46:15 | [AIGuiders.Platform.Execution.LanguageIntelligence](https://www.nuget.org/packages/AIGuiders.Platform.Execution.LanguageIntelligence) | 0.32.2 | AI Guiders | LanguageIntelligence contracts — IRelationResolver + Modeling seam (GUIDERS-ADR… |
| 2026-12-12 06:46:17 | [AIGuiders.Platform.Execution.LanguageIntelligence.Bundled](https://www.nuget.org/packages/AIGuiders.Platform.Execution.LanguageIntelligence.Bundled) | 0.32.2 | AI Guiders | Bundled editor slash commands and catalog projections (GUIDERS-ADR-0025 P1, ADR… |
| 2026-12-12 06:46:18 | [AIGuiders.Platform.Execution.LanguageIntelligence.Edit](https://www.nuget.org/packages/AIGuiders.Platform.Execution.LanguageIntelligence.Edit) | 0.32.2 | AI Guiders | Editor buffer context and command registry (GUIDERS-ADR-0025 P1, ADR-0043). |
| 2026-12-12 06:46:19 | [AIGuiders.Platform.Execution.LanguageIntelligence.Line](https://www.nuget.org/packages/AIGuiders.Platform.Execution.LanguageIntelligence.Line) | 0.32.2 | AI Guiders | Line-range parse and text ops (GUIDERS-ADR-0025 P1, ADR-0043). |
| 2026-12-12 06:46:21 | [AIGuiders.Platform.Execution.LanguageIntelligence.Markup](https://www.nuget.org/packages/AIGuiders.Platform.Execution.LanguageIntelligence.Markup) | 0.32.2 | AI Guiders | Text dialects and insert transforms (GUIDERS-ADR-0025 P1, ADR-0043). |
| 2026-12-12 06:46:22 | [AIGuiders.Platform.Execution.LanguageIntelligence.Relations](https://www.nuget.org/packages/AIGuiders.Platform.Execution.LanguageIntelligence.Relations) | 0.32.2 | AI Guiders | Relation wire IR: legacy bracket span projection, family classify, format (code… |
| 2026-12-12 06:46:24 | [AIGuiders.Platform.Execution.MCPlane](https://www.nuget.org/packages/AIGuiders.Platform.Execution.MCPlane) | 0.32.2 | AI Guiders | MCPlane agent ingress envelope — pulse, detail tiers, next hints (GUIDERS-ADR-0… |
| 2026-12-12 06:46:25 | [AIGuiders.Platform.Execution.Presentation.Binding](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Presentation.Binding) | 0.32.2 | AI Guiders | Runtime display binding profile builder (GUIDERS-ADR-0058 v1 stub). |
| 2026-12-12 06:46:27 | [AIGuiders.Platform.Execution.Routing](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Routing) | 0.32.2 | AI Guiders | Route + Execute + test override seam for AI Guiders intent organs. |
| 2026-12-12 06:46:28 | [AIGuiders.Platform.Execution.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Sources) | 0.32.2 | AI Guiders | Platform source contract: ISource, IFormatReader, transport (GUIDERS-ADR-0029). |
| 2026-12-12 06:46:30 | [AIGuiders.Platform.Execution.Sources.File](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Sources.File) | 0.32.2 | AI Guiders | File transport + extension format dispatch for platform sources. |
| 2026-12-12 06:46:31 | [AIGuiders.Platform.Execution.Sources.Toml](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Sources.Toml) | 0.32.2 | AI Guiders | TOML format adapter for platform IFormatReader (Tomlyn). |
| 2026-12-12 06:46:32 | [AIGuiders.Platform.Execution.Utilities.Adoption](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Utilities.Adoption) | 0.32.2 | AI Guiders | Scan federation planet repos for hyperlane pins and conformance specs; emit ado… |
| 2026-12-12 06:46:34 | [AIGuiders.Platform.Execution.Utilities.Adoption.Reports.Markdown](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Utilities.Adoption.Reports.Markdown) | 0.32.2 | AI Guiders | Markdown report writer for adoption alliance tables. |
| 2026-12-12 06:46:35 | [AIGuiders.Platform.Execution.Utilities.Adoption.Sources](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Utilities.Adoption.Sources) | 0.32.2 | AI Guiders | Adoption source adapters: csproj, package.json, conformance specs, planet tree… |
| 2026-12-12 06:46:50 | [AIGuiders.Platform.IntermediateRepresentation.Presentation](https://www.nuget.org/packages/AIGuiders.Platform.IntermediateRepresentation.Presentation) | 0.32.2 | AI Guiders | Presentation topology IR — logical hosts, roles, display binding (GUIDERS-ADR-0… |
| 2026-12-12 06:46:51 | [AIGuiders.Platform.Language.CSharp](https://www.nuget.org/packages/AIGuiders.Platform.Language.CSharp) | 0.32.2 | AI Guiders | Standard ship plugin language.csharp (LRC + activation). |
| 2026-12-12 06:47:14 | [AIGuiders.Platform.Notations.Presentation.Topology](https://www.nuget.org/packages/AIGuiders.Platform.Notations.Presentation.Topology) | 0.32.2 | AI Guiders | Parse presentation topology wires → IR.Presentation (GUIDERS-ADR-0058). |
| 2026-12-12 06:49:11 | [RazorEngineCoreX](https://www.nuget.org/packages/RazorEngineCoreX) | 1.0.0 | RazorEngineCoreX contributors | A fork of RazorEngineCore: a lightweight modern .NET Razor runtime with product… |
| 2026-12-12 06:51:07 | [RazorEngineCoreX.Extensions](https://www.nuget.org/packages/RazorEngineCoreX.Extensions) | 1.0.0 | RazorEngineCoreX contributors | Production-oriented extensions for RazorEngineCoreX: caching, rendering, HTML s… |
| 2026-12-12 06:51:10 | [RazorEngineCoreX.Tooling](https://www.nuget.org/packages/RazorEngineCoreX.Tooling) | 1.0.0 | RazorEngineCoreX.Tooling | CLI tooling for precompiling and verifying RazorEngineCoreX template packages. |
| 2026-12-12 06:58:11 | [Wwwxiz.MigrationDoctor](https://www.nuget.org/packages/Wwwxiz.MigrationDoctor) | 1.0.0 | wwwxiz | Zero-database ORM migration safety & zero-downtime linter (C# Entity Framework… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
