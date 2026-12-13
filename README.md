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

## Latest list — 2026-12-13 02:18 UTC

New packages created between 2026-12-13 01:18 UTC and 2026-12-13 02:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T02-18-41-910639Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 01:19:53 | [WebSpark.HttpClientUtility.OpenTelemetry](https://www.nuget.org/packages/WebSpark.HttpClientUtility.OpenTelemetry) | 5.0.0 | MakeBoldSolutions,Mark Hazlet… | OpenTelemetry tracing for WebSpark.HttpClientUtility: registers the library's a… |
| 2026-12-13 01:20:01 | [WebSpark.TaskListProcessor](https://www.nuget.org/packages/WebSpark.TaskListProcessor) | 5.0.0 | MakeBoldSolutions,Mark Hazlet… | A modern, enterprise-grade .NET 10 and .NET 11 library for orchestrating asynch… |
| 2026-12-13 01:20:22 | [AdaskoTheBeAsT.Messaging.Abstractions](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.Abstractions) | 1.0.0 | AdaskoTheBeAsT | Payload-agnostic, bidirectional messaging abstractions (IMessageSource, IMessag… |
| 2026-12-13 01:20:24 | [AdaskoTheBeAsT.Messaging.AwsEventBridge](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.AwsEventBridge) | 1.0.0 | AdaskoTheBeAsT | Amazon EventBridge message publisher for AdaskoTheBeAsT.Messaging. |
| 2026-12-13 01:20:26 | [AdaskoTheBeAsT.Messaging.AwsSns](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.AwsSns) | 1.0.0 | AdaskoTheBeAsT | Amazon SNS topic message publisher for AdaskoTheBeAsT.Messaging. |
| 2026-12-13 01:20:28 | [AdaskoTheBeAsT.Messaging.AwsSqs](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.AwsSqs) | 1.0.0 | AdaskoTheBeAsT | Amazon SQS message source (with visibility timeout renewal, optional SNS notifi… |
| 2026-12-13 01:20:29 | [AdaskoTheBeAsT.Messaging.AzureEventHubs](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.AzureEventHubs) | 1.0.0 | AdaskoTheBeAsT | Azure Event Hubs message source (EventProcessorClient with Azure Blob checkpoin… |
| 2026-12-13 01:20:31 | [AdaskoTheBeAsT.Messaging.AzureServiceBus](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.AzureServiceBus) | 1.0.0 | AdaskoTheBeAsT | Azure Service Bus message source (queue and topic subscription with PeekLock, l… |
| 2026-12-13 01:20:33 | [AdaskoTheBeAsT.Messaging.AzureStorageQueue](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.AzureStorageQueue) | 1.0.0 | AdaskoTheBeAsT | Azure Storage Queue message source (visibility renewal, optional Base64 decodin… |
| 2026-12-13 01:20:34 | [AdaskoTheBeAsT.Messaging.GoogleCloudPubSub](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.GoogleCloudPubSub) | 1.0.0 | AdaskoTheBeAsT | Google Cloud Pub/Sub message source (with ack deadline renewal and dead-letter… |
| 2026-12-13 01:20:36 | [AdaskoTheBeAsT.Messaging.Kafka](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.Kafka) | 1.0.0 | AdaskoTheBeAsT | Apache Kafka message source (manual offset commit, seek-on-abandon, dead-letter… |
| 2026-12-13 01:20:37 | [AdaskoTheBeAsT.Messaging.RabbitMq](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.RabbitMq) | 1.0.0 | AdaskoTheBeAsT | RabbitMQ AMQP 0-9-1 message source (manual ack/nack, dead-letter exchange forwa… |
| 2026-12-13 01:20:39 | [AdaskoTheBeAsT.Messaging.RabbitMq.Streams](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.RabbitMq.Streams) | 1.0.0 | AdaskoTheBeAsT | RabbitMQ Streams binary protocol message source (offset storage, local retry, d… |
| 2026-12-13 01:20:41 | [AdaskoTheBeAsT.Messaging.Webhook](https://www.nuget.org/packages/AdaskoTheBeAsT.Messaging.Webhook) | 1.0.0 | AdaskoTheBeAsT | HTTPS webhook message publisher with SSRF IP validation, configurable HMAC-SHA2… |
| 2026-12-13 01:25:03 | [TensorStack.LLM](https://www.nuget.org/packages/TensorStack.LLM) | 0.18.0 | sa_ddam213 | Shared language model classes for the TensorStack backends: prompt formatters,… |
| 2026-12-13 01:25:19 | [TensorStack.FastFlowLM](https://www.nuget.org/packages/TensorStack.FastFlowLM) | 0.18.0 | sa_ddam213 | .NET Wrapper API for FastFlowLM |
| 2026-12-13 01:33:58 | [AdaskoTheBeAsT.Storage.Abstractions](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Abstractions) | 1.0.0 | AdaskoTheBeAsT | Segregated, streaming-first storage abstractions (IReadStorage, IWriteStorage,… |
| 2026-12-13 01:34:00 | [AdaskoTheBeAsT.Storage.Artifactory](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Artifactory) | 1.0.0 | AdaskoTheBeAsT | JFrog Artifactory storage provider for AdaskoTheBeAsT.Storage with SHA-256 inte… |
| 2026-12-13 01:34:02 | [AdaskoTheBeAsT.Storage.AwsS3](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.AwsS3) | 1.0.0 | AdaskoTheBeAsT | Amazon S3 and S3-compatible storage provider for AdaskoTheBeAsT.Storage with si… |
| 2026-12-13 01:34:04 | [AdaskoTheBeAsT.Storage.AzureBlob](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.AzureBlob) | 1.0.0 | AdaskoTheBeAsT | Azure Blob Storage provider for AdaskoTheBeAsT.Storage with chunked block uploa… |
| 2026-12-13 01:34:06 | [AdaskoTheBeAsT.Storage.AzureFiles](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.AzureFiles) | 1.0.0 | AdaskoTheBeAsT | Azure Files SMB share storage provider implementing IReadStorage and IWriteStor… |
| 2026-12-13 01:34:07 | [AdaskoTheBeAsT.Storage.Box](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Box) | 1.0.0 | AdaskoTheBeAsT | Box streaming read (with secure 302 CDN redirect) and direct/chunked SHA-1 writ… |
| 2026-12-13 01:34:09 | [AdaskoTheBeAsT.Storage.Dropbox](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Dropbox) | 1.0.0 | AdaskoTheBeAsT | Dropbox streaming read and chunked upload-session write storage provider for Ad… |
| 2026-12-13 01:34:11 | [AdaskoTheBeAsT.Storage.FileSystem](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.FileSystem) | 1.0.0 | AdaskoTheBeAsT | Local filesystem storage provider for AdaskoTheBeAsT.Storage with jailed path r… |
| 2026-12-13 01:34:13 | [AdaskoTheBeAsT.Storage.Ftp](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Ftp) | 1.0.0 | AdaskoTheBeAsT | FTPS (TLS by default with optional SHA-256 certificate pinning) and opt-in FTP… |
| 2026-12-13 01:34:15 | [AdaskoTheBeAsT.Storage.GoogleCloud](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.GoogleCloud) | 1.0.0 | AdaskoTheBeAsT | Google Cloud Storage provider for AdaskoTheBeAsT.Storage with backpressure-boun… |
| 2026-12-13 01:34:17 | [AdaskoTheBeAsT.Storage.GoogleDrive](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.GoogleDrive) | 1.0.0 | AdaskoTheBeAsT | Google Drive v3 storage provider implementing IReadStorage and IWriteStorage fo… |
| 2026-12-13 01:34:18 | [AdaskoTheBeAsT.Storage.NuGet](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.NuGet) | 1.0.0 | AdaskoTheBeAsT | NuGet v3 feed storage provider for AdaskoTheBeAsT.Storage supporting native .nu… |
| 2026-12-13 01:34:20 | [AdaskoTheBeAsT.Storage.OneDrive](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.OneDrive) | 1.0.0 | AdaskoTheBeAsT | Microsoft OneDrive (Personal and Business via Microsoft Graph) storage provider… |
| 2026-12-13 01:34:22 | [AdaskoTheBeAsT.Storage.Sftp](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Sftp) | 1.0.0 | AdaskoTheBeAsT | SFTP streaming read (with byte-range support) and atomic write storage provider… |
| 2026-12-13 01:34:24 | [AdaskoTheBeAsT.Storage.SharePoint](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.SharePoint) | 1.0.0 | AdaskoTheBeAsT | SharePoint and Microsoft Graph document library storage provider implementing I… |
| 2026-12-13 01:34:26 | [AdaskoTheBeAsT.Storage.Smb](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.Smb) | 1.0.0 | AdaskoTheBeAsT | Direct SMB2/SMB3 storage provider for AdaskoTheBeAsT.Storage without requiring… |
| 2026-12-13 01:34:28 | [AdaskoTheBeAsT.Storage.WebDav](https://www.nuget.org/packages/AdaskoTheBeAsT.Storage.WebDav) | 1.0.0 | AdaskoTheBeAsT | WebDAV (RFC 4918) storage provider for AdaskoTheBeAsT.Storage with atomic PUT+M… |
| 2026-12-13 01:37:29 | [Lolitacoding.Aspire.Hosting.Nacos](https://www.nuget.org/packages/Lolitacoding.Aspire.Hosting.Nacos) | 17.0.1 | Lolitacoding | Aspire hosting integration for Nacos: orchestrate a Nacos server container from… |
| 2026-12-13 01:37:29 | [Lolitacoding.Aspire.Hosting.RocketMQ](https://www.nuget.org/packages/Lolitacoding.Aspire.Hosting.RocketMQ) | 17.0.1 | Lolitacoding | Aspire hosting integration for Apache RocketMQ 5.x: run the official NameServer… |
| 2026-12-13 01:37:31 | [Lolitacoding.Aspire.RocketMQ](https://www.nuget.org/packages/Lolitacoding.Aspire.RocketMQ) | 17.0.1 | Lolitacoding | Aspire client integration for Apache RocketMQ 5.x: register a ClientConfig and… |
| 2026-12-13 01:50:45 | [AIGuiders.Platform.Execution.Graphs.Mermaid](https://www.nuget.org/packages/AIGuiders.Platform.Execution.Graphs.Mermaid) | 0.32.9 | AI Guiders | Out-of-process Mermaid CLI (mmdc) renderer with pure Modeling.Graphs built-in S… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
