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

## Latest list — 2026-12-13 20:20 UTC

New packages created between 2026-12-13 19:19 UTC and 2026-12-13 20:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T20-20-44-791682Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 19:32:58 | [Czemi.Numerics](https://www.nuget.org/packages/Czemi.Numerics) | 1.0.0 | Ssemakula Mukiibi | Various numeric functions |
| 2026-12-13 19:33:29 | [Yatt.Templates](https://www.nuget.org/packages/Yatt.Templates) | 1.0.0 | Yatt | dotnet new templates for production-ready .NET 10 services, one per architectur… |
| 2026-12-13 19:35:26 | [Flap.Tui](https://www.nuget.org/packages/Flap.Tui) | 0.2.0 | Devon Burriss | Full-screen terminal UIs for F#. Native AOT and Fable compatible (except the re… |
| 2026-12-13 19:39:09 | [Lab5.Sample.ComplexMath.20261213](https://www.nuget.org/packages/Lab5.Sample.ComplexMath.20261213) | 1.0.0 | Ковалева Алёна Александровна | Lab 5: public API and internal implementation. |
| 2026-12-13 19:40:10 | [ManagedPipeWire](https://www.nuget.org/packages/ManagedPipeWire) | 1.0.0 | Tiglate Pileser III | Managed .NET playback streams and PCM playback controls for PipeWire on Linux. |
| 2026-12-13 19:48:36 | [Meziantou.FuzzTesting.Metadata](https://www.nuget.org/packages/Meziantou.FuzzTesting.Metadata) | 1.0.0 | Gérald Barré | Assembly and portable PDB rewriter built on System.Reflection.Metadata, used by… |
| 2026-12-13 19:48:37 | [Meziantou.FuzzTesting.Core](https://www.nuget.org/packages/Meziantou.FuzzTesting.Core) | 1.0.0 | Gérald Barré | Protocol shared by the fuzzing engine and the agent process. |
| 2026-12-13 19:48:37 | [Meziantou.FuzzTesting.Xunit](https://www.nuget.org/packages/Meziantou.FuzzTesting.Xunit) | 1.0.0 | Gérald Barré | Runs the seeds and the regression inputs of fuzz targets as xUnit v3 tests. |
| 2026-12-13 19:48:37 | [Meziantou.FuzzTesting.Runtime](https://www.nuget.org/packages/Meziantou.FuzzTesting.Runtime) | 1.0.0 | Gérald Barré | Coverage and comparison hooks called by code instrumented by Meziantou.FuzzTest… |
| 2026-12-13 19:48:37 | [Meziantou.FuzzTesting.Solver](https://www.nuget.org/packages/Meziantou.FuzzTesting.Solver) | 1.0.0 | Gérald Barré | Bit-vector constraint solvers (built-in and Z3) used by Meziantou.FuzzTesting. |
| 2026-12-13 19:48:38 | [Meziantou.FuzzTesting.Engine](https://www.nuget.org/packages/Meziantou.FuzzTesting.Engine) | 1.0.0 | Gérald Barré | The fuzzing engine of Meziantou.FuzzTesting: agent processes, corpus, mutations… |
| 2026-12-13 19:48:38 | [Meziantou.FuzzTesting.Runtime.Json](https://www.nuget.org/packages/Meziantou.FuzzTesting.Runtime.Json) | 1.0.0 | Gérald Barré | Comparison hooks of Meziantou.FuzzTesting for System.Text.Json. Loaded in the c… |
| 2026-12-13 19:48:38 | [Meziantou.FuzzTesting.Abstractions](https://www.nuget.org/packages/Meziantou.FuzzTesting.Abstractions) | 1.0.0 | Gérald Barré | Attributes and input API used to write fuzz targets for Meziantou.FuzzTesting. |
| 2026-12-13 19:48:39 | [Meziantou.FuzzTesting.Instrumentation](https://www.nuget.org/packages/Meziantou.FuzzTesting.Instrumentation) | 1.0.0 | Gérald Barré | IL rewriter (System.Reflection.Metadata) adding the coverage, comparison and co… |
| 2026-12-13 20:00:47 | [HoneyDrunk.Flow.Abstractions](https://www.nuget.org/packages/HoneyDrunk.Flow.Abstractions) | 0.1.1 | HoneyDrunk Studios | Contracts for HoneyDrunk workflows: definitions, steps, compensation, the engin… |
| 2026-12-13 20:00:48 | [HoneyDrunk.Flow.Providers.Data](https://www.nuget.org/packages/HoneyDrunk.Flow.Providers.Data) | 0.1.1 | HoneyDrunk Studios | Durable HoneyDrunk workflow state over HoneyDrunk.Data's Entity Framework layer… |
| 2026-12-13 20:00:50 | [HoneyDrunk.Flow.Providers.InMemory](https://www.nuget.org/packages/HoneyDrunk.Flow.Providers.InMemory) | 0.1.1 | HoneyDrunk Studios | In-memory HoneyDrunk workflow state for tests and local development. Not for pr… |
| 2026-12-13 20:07:32 | [DoughnutsPublishing.ScriptRunner.Tool.win-x64](https://www.nuget.org/packages/DoughnutsPublishing.ScriptRunner.Tool.win-x64) | 1.0.29 | S. Doug Hunt | ScriptRunner as a .NET tool: run SQL scripts and migrations against PostgreSQL,… |
| 2026-12-13 20:07:36 | [DoughnutsPublishing.ScriptRunner.Tool](https://www.nuget.org/packages/DoughnutsPublishing.ScriptRunner.Tool) | 1.0.29 | S. Doug Hunt | ScriptRunner as a .NET tool: run SQL scripts and migrations against PostgreSQL,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
