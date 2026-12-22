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

## Latest list — 2026-12-22 09:20 UTC

New packages created between 2026-12-22 08:18 UTC and 2026-12-22 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T09-20-18-510392Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 08:21:07 | [Calculator_Nirisha](https://www.nuget.org/packages/Calculator_Nirisha) | 1.0.1 | Nirisha | My first reusable C# utility package. |
| 2026-12-22 08:22:30 | [RecursiveTextSplitter.AI](https://www.nuget.org/packages/RecursiveTextSplitter.AI) | 2.0.0 | Hamed Fathi | Semantic chunking for RecursiveTextSplitter: splits where the meaning changes,… |
| 2026-12-22 08:22:32 | [E3.AI.Gateway](https://www.nuget.org/packages/E3.AI.Gateway) | 1.0.0 | KaivnD | Provider-agnostic LLM gateway library for ASP.NET Core: SSE chat streaming, ima… |
| 2026-12-22 08:22:50 | [RecursiveTextSplitter.Html](https://www.nuget.org/packages/RecursiveTextSplitter.Html) | 2.0.0 | Hamed Fathi | HTML splitting for RecursiveTextSplitter: text in document order, sections by h… |
| 2026-12-22 08:23:07 | [RecursiveTextSplitter.Roslyn](https://www.nuget.org/packages/RecursiveTextSplitter.Roslyn) | 2.0.0 | Hamed Fathi | C# syntax-aware splitting for RecursiveTextSplitter: chunks follow namespaces,… |
| 2026-12-22 08:23:17 | [RecursiveTextSplitter.Tokenizers](https://www.nuget.org/packages/RecursiveTextSplitter.Tokenizers) | 2.0.0 | Hamed Fathi | Token-based chunk sizes for RecursiveTextSplitter using Microsoft.ML.Tokenizers… |
| 2026-12-22 08:25:57 | [AdaskoTheBeAsT.FileTransfer](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | AdaskoTheBeAsT FileTransfer ecosystem, core contracts, staged validation pipeli… |
| 2026-12-22 08:25:59 | [AdaskoTheBeAsT.FileTransfer.AspNetCore](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.AspNetCore) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | ASP.NET Core HTTP upload/download endpoints, buffered form source, executors, a… |
| 2026-12-22 08:26:00 | [AdaskoTheBeAsT.FileTransfer.AsyncScan](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.AsyncScan) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Mode 2B cloud async scan/verdict pipeline, HMAC webhook endpoint, Layer 0 messa… |
| 2026-12-22 08:26:02 | [AdaskoTheBeAsT.FileTransfer.DependencyInjection](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.DependencyInjection) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Fluent dependency injection and named registrations for AdaskoTheBeAsT.FileTran… |
| 2026-12-22 08:26:04 | [AdaskoTheBeAsT.FileTransfer.Detector.FileSignatures](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Detector.FileSignatures) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Content-based MIME detection for AdaskoTheBeAsT.FileTransfer using FileSignatur… |
| 2026-12-22 08:26:06 | [AdaskoTheBeAsT.FileTransfer.Detector.Libmagic](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Detector.Libmagic) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Content-based MIME detection for AdaskoTheBeAsT.FileTransfer using libmagic. |
| 2026-12-22 08:26:08 | [AdaskoTheBeAsT.FileTransfer.Detector.ManagedCodeMimeTypes](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Detector.ManagedCodeMimeTypes) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Content-based MIME detection for AdaskoTheBeAsT.FileTransfer using ManagedCode.… |
| 2026-12-22 08:26:09 | [AdaskoTheBeAsT.FileTransfer.JobStore.Dapper](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.JobStore.Dapper) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Durable multi-pod Dapper implementation of IUploadJobStore with optimistic conc… |
| 2026-12-22 08:26:11 | [AdaskoTheBeAsT.FileTransfer.Notification.SignalR](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Notification.SignalR) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Authenticated user-scoped SignalR real-time upload notification transport for A… |
| 2026-12-22 08:26:13 | [AdaskoTheBeAsT.FileTransfer.Notification.Sse](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Notification.Sse) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Authenticated user-scoped Server-Sent Events (SSE) real-time upload notificatio… |
| 2026-12-22 08:26:15 | [AdaskoTheBeAsT.FileTransfer.Scanner.FileScan](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Scanner.FileScan) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Unified Layer 2 AdaskoTheBeAsT.FileScan malware scanner adapter for AdaskoTheBe… |
| 2026-12-22 08:26:17 | [AdaskoTheBeAsT.FileTransfer.Source.Grpc](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Source.Grpc) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | gRPC client-streaming and bidirectional-progress upload source for AdaskoTheBeA… |
| 2026-12-22 08:26:18 | [AdaskoTheBeAsT.FileTransfer.Source.HotChocolate](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Source.HotChocolate) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | HotChocolate GraphQL Upload scalar source for AdaskoTheBeAsT.FileTransfer. |
| 2026-12-22 08:26:20 | [AdaskoTheBeAsT.FileTransfer.Source.Multipart](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Source.Multipart) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Streaming multipart/form-data upload source for AdaskoTheBeAsT.FileTransfer. |
| 2026-12-22 08:26:22 | [AdaskoTheBeAsT.FileTransfer.Source.Tus](https://www.nuget.org/packages/AdaskoTheBeAsT.FileTransfer.Source.Tus) | 1.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Resumable Tus 1.0.0 upload source for AdaskoTheBeAsT.FileTransfer. |
| 2026-12-22 08:27:54 | [Tuni.CarlaAPI](https://www.nuget.org/packages/Tuni.CarlaAPI) | 0.1.0 | Oleg Špakov | CARLA Python API wrapper for C# |
| 2026-12-22 08:33:08 | [RAIISharp](https://www.nuget.org/packages/RAIISharp) | 0.0.1-alpha | RAIISharp | Rust-inspired ownership analysis for disposable ref structs. |
| 2026-12-22 08:33:54 | [CompuMaster.Excel.Cellwright](https://www.nuget.org/packages/CompuMaster.Excel.Cellwright) | 2026.12.22 | CompuMaster GmbH | Convert legacy XLS workbooks in memory with Cellwright.Xls and edit them in Com… |
| 2026-12-22 08:33:56 | [CompuMaster.Excel.NpoiApacheEdition](https://www.nuget.org/packages/CompuMaster.Excel.NpoiApacheEdition) | 2026.12.22 | CompuMaster GmbH | Import Excel 97-2003 XLS workbooks into CompuMaster.Excel.OpenXml with a conver… |
| 2026-12-22 08:33:58 | [CompuMaster.Excel.OpenXml.Import](https://www.nuget.org/packages/CompuMaster.Excel.OpenXml.Import) | 2026.12.22 | CompuMaster GmbH | Shared workbook import result and diagnostics for CompuMaster.Excel.OpenXml imp… |
| 2026-12-22 08:33:58 | [CompuMaster.Excel.ExcelDataReader](https://www.nuget.org/packages/CompuMaster.Excel.ExcelDataReader) | 2026.12.22 | CompuMaster GmbH | Import stored values from binary Excel workbooks with ExcelDataReader into Comp… |
| 2026-12-22 08:38:04 | [Tedd.LLM](https://www.nuget.org/packages/Tedd.LLM) | 0.1.0 | Tedd Hansen | Pure-C# GGUF Large Language Model (LLM) inference engine for .NET with AVX2/FMA… |
| 2026-12-22 08:44:04 | [IegTools.DecisionMonitor](https://www.nuget.org/packages/IegTools.DecisionMonitor) | 0.0.0-alpha1 | Ing. Ernst Greiner | A lightweight decision monitoring library for recording boolean state changes a… |
| 2026-12-22 08:44:54 | [CodeBook.Umbraco.ArabicRtl](https://www.nuget.org/packages/CodeBook.Umbraco.ArabicRtl) | 1.0.0 | codeBook | Completes the Arabic translation of the Umbraco backoffice and switches the bac… |
| 2026-12-22 08:49:25 | [OKF4net.Catalog.S3](https://www.nuget.org/packages/OKF4net.Catalog.S3) | 0.9.0 | Julien CHABLE | Declare a bundle in Amazon S3 or an S3-compatible store as a source of an OKF4n… |
| 2026-12-22 08:49:26 | [OKF4net.Catalog.EmbeddedResources](https://www.nuget.org/packages/OKF4net.Catalog.EmbeddedResources) | 0.9.0 | Julien CHABLE | Declare a bundle embedded in your assemblies as a source of an OKF4net knowledg… |
| 2026-12-22 08:50:02 | [OrgPlusChartReader](https://www.nuget.org/packages/OrgPlusChartReader) | 0.1.0 | Hugh Bellamy | Reads, writes, edits, lays out and draws the .opx and .ops charts of Microsoft… |
| 2026-12-22 08:53:03 | [LibODTC.NetStandard](https://www.nuget.org/packages/LibODTC.NetStandard) | 1.2.1 | spx | Inheco PCR驱动.NET Standard版本。 |
| 2026-12-22 08:53:43 | [Synergit.Web.Components](https://www.nuget.org/packages/Synergit.Web.Components) | 1.0.0 | Synergit s.r.o. | Blazor components without application dependencies: a stack of modal dialogs wi… |
| 2026-12-22 08:58:51 | [XenoAtom.ShaderCompiler.Native](https://www.nuget.org/packages/XenoAtom.ShaderCompiler.Native) | 2.0.0 | Alexandre Mutel | This package provides the native library shaderc for Windows, Linux (glibc and… |
| 2026-12-22 09:05:44 | [RedmentCore.MediatR.Caching](https://www.nuget.org/packages/RedmentCore.MediatR.Caching) | 10.0.0 | RedmentCore.MediatR.Caching | Package Description |
| 2026-12-22 09:05:47 | [RedmentCore.MediatR.Logging](https://www.nuget.org/packages/RedmentCore.MediatR.Logging) | 10.0.0 | RedmentCore.MediatR.Logging | Package Description |
| 2026-12-22 09:09:30 | [dotnet-ide.linux-x64](https://www.nuget.org/packages/dotnet-ide.linux-x64) | 0.1.0 | nuskey | Roslyn-powered C# code navigation and semantic rename for coding agents. Find d… |
| 2026-12-22 09:09:32 | [dotnet-ide.osx-arm64](https://www.nuget.org/packages/dotnet-ide.osx-arm64) | 0.1.0 | nuskey | Roslyn-powered C# code navigation and semantic rename for coding agents. Find d… |
| 2026-12-22 09:09:36 | [dotnet-ide.win-arm64](https://www.nuget.org/packages/dotnet-ide.win-arm64) | 0.1.0 | nuskey | Roslyn-powered C# code navigation and semantic rename for coding agents. Find d… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
