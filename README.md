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

## Latest list — 2026-12-05 18:22 UTC

New packages created between 2026-12-05 17:20 UTC and 2026-12-05 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T18-22-11-442955Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 17:38:41 | [SwilleyLabs.Corpus](https://www.nuget.org/packages/SwilleyLabs.Corpus) | 1.1.0 | Robert Swilley | The corpus command: a local-first knowledge system that indexes your markdown n… |
| 2026-12-05 17:42:34 | [DynamicPDF.Flow](https://www.nuget.org/packages/DynamicPDF.Flow) | 2027.1.0-beta | ceTe Software | Generate PDF documents using the DynamicPDF Flow fluent API. Release Notes: * I… |
| 2026-12-05 17:43:53 | [CodeDesignPlus.Net.ValueObjects](https://www.nuget.org/packages/CodeDesignPlus.Net.ValueObjects) | 0.12.1 | CodeDesignPlus | A Domain-Driven Design (DDD) Shared Kernel providing enterprise-grade, immutabl… |
| 2026-12-05 17:44:17 | [CodeDesignPlus.Net.ServiceBus](https://www.nuget.org/packages/CodeDesignPlus.Net.ServiceBus) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.ServiceBus provides a robust framework for integrating Azure… |
| 2026-12-05 17:44:17 | [CodeDesignPlus.Net.Resilience](https://www.nuget.org/packages/CodeDesignPlus.Net.Resilience) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.Resilience provides transversal resilience patterns (retry,… |
| 2026-12-05 17:44:19 | [CodeDesignPlus.Net.ServiceBus.Abstractions](https://www.nuget.org/packages/CodeDesignPlus.Net.ServiceBus.Abstractions) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.ServiceBus.Abstractions provides essential interfaces and ab… |
| 2026-12-05 17:44:20 | [CodeDesignPlus.Net.Resilience.Abstractions](https://www.nuget.org/packages/CodeDesignPlus.Net.Resilience.Abstractions) | 0.12.1 | CodeDesignPlus | Abstractions for the CodeDesignPlus.Net.Resilience library providing retry, cir… |
| 2026-12-05 17:44:25 | [CodeDesignPlus.Net.Hangfire](https://www.nuget.org/packages/CodeDesignPlus.Net.Hangfire) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.Hangfire integra Hangfire en el ecosistema CodeDesignPlus co… |
| 2026-12-05 17:44:28 | [CodeDesignPlus.Net.Hangfire.Abstractions](https://www.nuget.org/packages/CodeDesignPlus.Net.Hangfire.Abstractions) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.Hangfire.Abstractions proporciona las abstracciones e interf… |
| 2026-12-05 17:44:38 | [CodeDesignPlus.Net.xUnit](https://www.nuget.org/packages/CodeDesignPlus.Net.xUnit) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.xUnit provides a set of utilities and extensions for enhanci… |
| 2026-12-05 17:44:41 | [CodeDesignPlus.Net.AI](https://www.nuget.org/packages/CodeDesignPlus.Net.AI) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.AI provides a unified multi-provider AI/LLM integration for… |
| 2026-12-05 17:44:44 | [CodeDesignPlus.Net.AI.Abstractions](https://www.nuget.org/packages/CodeDesignPlus.Net.AI.Abstractions) | 0.12.1 | CodeDesignPlus | CodeDesignPlus.Net.AI.Abstractions provides essential interfaces and abstract c… |
| 2026-12-05 17:50:41 | [Enumerated.TablerIcons.Avalonia](https://www.nuget.org/packages/Enumerated.TablerIcons.Avalonia) | 0.1.0 | Brian Butts | Tabler icons enumerated in C# for use with Avalonia, negating the need for a SV… |
| 2026-12-05 17:52:04 | [MyAgents.Templates](https://www.nuget.org/packages/MyAgents.Templates) | 1.5.0 | Michspirit99 | dotnet new templates for scaffolding .NET 10 applications on the MyAgents Commu… |
| 2026-12-05 18:01:16 | [CustomPropertyToolkit.Attributes](https://www.nuget.org/packages/CustomPropertyToolkit.Attributes) | 1.0.0 | lukasprogram | Attributes and validation types for CustomPropertyToolkit. |
| 2026-12-05 18:01:18 | [CustomPropertyToolkit](https://www.nuget.org/packages/CustomPropertyToolkit) | 1.0.0 | lukasprogram | Roslyn source generators for properties with automatic INotifyPropertyChanged i… |
| 2026-12-05 18:03:47 | [WebTools.StcWebLicense](https://www.nuget.org/packages/WebTools.StcWebLicense) | 10.0.0 | WebTools.StcWebLicense | Package Description |
| 2026-12-05 18:12:37 | [WebTools.StcVariedGridStd](https://www.nuget.org/packages/WebTools.StcVariedGridStd) | 10.0.0 | WebTools.StcVariedGridStd | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
