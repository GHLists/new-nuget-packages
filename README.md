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

## Latest list — 2026-11-30 02:20 UTC

New packages created between 2026-11-30 01:20 UTC and 2026-11-30 02:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T02-20-20-32798Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 01:27:51 | [F4Forge](https://www.nuget.org/packages/F4Forge) | 0.4.2 | F4Forge contributors | Managed SDK for writing C# Fallout 4 plugins for the F4Forge F4SE host. |
| 2026-11-30 01:29:49 | [FiscalTributarioBrasil](https://www.nuget.org/packages/FiscalTributarioBrasil) | 0.3.1 | FiscalTributarioBrasil | Package Description |
| 2026-11-30 01:48:28 | [Ferrous](https://www.nuget.org/packages/Ferrous) | 1.2.0 | Brad Westness | Metapackage bundling all Ferrous runtime libraries, source generators, and Rosl… |
| 2026-11-30 01:48:28 | [Ferrous.Annotations](https://www.nuget.org/packages/Ferrous.Annotations) | 1.2.0 | Brad Westness | Roslyn diagnostic analyzer enforcing [MustUse] on methods, constructors, and ty… |
| 2026-11-30 01:48:29 | [Ferrous.CodeFixes](https://www.nuget.org/packages/Ferrous.CodeFixes) | 1.2.0 | Brad Westness | Roslyn IDE code fix providers for Ferrous diagnostics (FE0001 explicit discard,… |
| 2026-11-30 01:48:29 | [Ferrous.Core](https://www.nuget.org/packages/Ferrous.Core) | 1.2.0 | Brad Westness | Shared attribute contracts for the Ferrous suite ([MustUse], [DiscriminatedUnio… |
| 2026-11-30 01:48:30 | [Ferrous.Guard](https://www.nuget.org/packages/Ferrous.Guard) | 1.2.0 | Brad Westness | Zero-allocation stack-allocated RAII scope guards for .NET (Rust drop/defer pat… |
| 2026-11-30 01:48:34 | [Ferrous.Ownership](https://www.nuget.org/packages/Ferrous.Ownership) | 1.2.0 | Brad Westness | Flow-sensitive Roslyn analyzer enforcing Rust-style affine move semantics ([Con… |
| 2026-11-30 01:48:35 | [Ferrous.Pedantic](https://www.nuget.org/packages/Ferrous.Pedantic) | 1.2.0 | Brad Westness | Clippy-style pedantic Roslyn analyzers for .NET (FE0400 exhaustive enums, FE040… |
| 2026-11-30 01:48:36 | [Ferrous.Results](https://www.nuget.org/packages/Ferrous.Results) | 1.2.0 | Brad Westness | Allocation-free Result<T, TError> and Option<T> structs inspired by Rust. |
| 2026-11-30 01:48:37 | [Ferrous.States](https://www.nuget.org/packages/Ferrous.States) | 1.2.0 | Brad Westness | Roslyn diagnostic analyzer enforcing linear typestate protocols ([Typestate] an… |
| 2026-11-30 01:48:38 | [Ferrous.Tool](https://www.nuget.org/packages/Ferrous.Tool) | 1.2.0 | Brad Westness | The `dotnet fe` CLI tool: expand [DiscriminatedUnion] generated code, visualize… |
| 2026-11-30 01:48:39 | [Ferrous.Unions](https://www.nuget.org/packages/Ferrous.Unions) | 1.2.0 | Brad Westness | Roslyn incremental source generator for zero-boxing discriminated unions with e… |
| 2026-11-30 01:49:56 | [F4Forge.Templates](https://www.nuget.org/packages/F4Forge.Templates) | 0.4.2 | F4Forge contributors | Project templates for writing C# Fallout 4 plugins for F4Forge. |
| 2026-11-30 01:52:24 | [Gabonet.Hubble.MySql](https://www.nuget.org/packages/Gabonet.Hubble.MySql) | 0.6.0 | Gabriel Caraballo | MySQL and MariaDB storage provider for Gabonet.Hubble: stores HTTP logs, ILogge… |
| 2026-11-30 02:05:31 | [FunGoo.Metro](https://www.nuget.org/packages/FunGoo.Metro) | 0.10.0 | Angel D. Munoz | Native Metro design system for Goo and FunGoo. |
| 2026-11-30 02:07:11 | [TensorStack.VisionCpp](https://www.nuget.org/packages/TensorStack.VisionCpp) | 0.16.0 | sa_ddam213 | .NET Wrapper API for vision.cpp and ncnn |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
