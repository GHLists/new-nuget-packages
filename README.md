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

## Latest list — 2026-12-09 06:20 UTC

New packages created between 2026-12-09 05:19 UTC and 2026-12-09 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T06-20-11-064859Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 05:33:37 | [Rasm.Analyzers](https://www.nuget.org/packages/Rasm.Analyzers) | 0.1.1 | Bardia Samiee | Roslyn analyzers, code fixes, and source generators that keep C# functional ove… |
| 2026-12-09 05:38:45 | [HkdfGuard.Abstractions](https://www.nuget.org/packages/HkdfGuard.Abstractions) | 0.9.2 | Torin Blair | Interfaces and data types shared by the HkdfGuard packages: IKeyRing, IKeyWrapp… |
| 2026-12-09 05:38:47 | [HkdfGuard.Cache](https://www.nuget.org/packages/HkdfGuard.Cache) | 0.9.2 | Torin Blair | Protected caches for HkdfGuard. ProtectedCache keeps values encrypted under a k… |
| 2026-12-09 05:38:49 | [HkdfGuard.Cache.AwsSecretsManager](https://www.nuget.org/packages/HkdfGuard.Cache.AwsSecretsManager) | 0.9.2 | Torin Blair | HkdfGuard cache over AWS Secrets Manager. Fetches a secret the first time it is… |
| 2026-12-09 05:38:51 | [HkdfGuard.Cache.AzureKeyVault](https://www.nuget.org/packages/HkdfGuard.Cache.AzureKeyVault) | 0.9.2 | Torin Blair | HkdfGuard cache over Azure Key Vault secrets. Fetches a secret the first time i… |
| 2026-12-09 05:38:52 | [HkdfGuard.Cache.GoogleSecretManager](https://www.nuget.org/packages/HkdfGuard.Cache.GoogleSecretManager) | 0.9.2 | Torin Blair | HkdfGuard cache over Google Cloud Secret Manager. Fetches a secret the first ti… |
| 2026-12-09 05:38:54 | [HkdfGuard.Cache.HashiCorpVault](https://www.nuget.org/packages/HkdfGuard.Cache.HashiCorpVault) | 0.9.2 | Torin Blair | HkdfGuard cache over a HashiCorp Vault KV secrets engine (version 1 or 2). Fetc… |
| 2026-12-09 05:38:55 | [HkdfGuard.Cache.JsonSecretsFile](https://www.nuget.org/packages/HkdfGuard.Cache.JsonSecretsFile) | 0.9.2 | Torin Blair | HkdfGuard read-only cache over one JSON file of already-encrypted secrets, as a… |
| 2026-12-09 05:38:57 | [HkdfGuard.CryptoProvider.AesGcm256](https://www.nuget.org/packages/HkdfGuard.CryptoProvider.AesGcm256) | 0.9.2 | Torin Blair | AES-256-GCM crypto provider for HkdfGuard. Holds a cipher session over a data e… |
| 2026-12-09 05:38:58 | [HkdfGuard.DataEncryptionKey](https://www.nuget.org/packages/HkdfGuard.DataEncryptionKey) | 0.9.2 | Torin Blair | The application-facing HkdfGuard API: KeyRing and KeyRingBuilder, and IDataProt… |
| 2026-12-09 05:38:59 | [HkdfGuard.DependencyInjection](https://www.nuget.org/packages/HkdfGuard.DependencyInjection) | 0.9.2 | Torin Blair | Builds an HkdfGuard KeyRing and registers it as a singleton in an IServiceColle… |
| 2026-12-09 05:39:01 | [HkdfGuard.Diagnostics](https://www.nuget.org/packages/HkdfGuard.Diagnostics) | 0.9.2 | Torin Blair | Telemetry for the HkdfGuard packages: an ActivitySource and Meter per component… |
| 2026-12-09 05:39:02 | [HkdfGuard.EncryptedConfiguration](https://www.nuget.org/packages/HkdfGuard.EncryptedConfiguration) | 0.9.2 | Torin Blair | Wraps an IConfigurationRoot so that configuration holds only ciphertext. Values… |
| 2026-12-09 05:39:04 | [HkdfGuard.Integration.ConfigurationResolver](https://www.nuget.org/packages/HkdfGuard.Integration.ConfigurationResolver) | 0.9.2 | Torin Blair | ConfigurationResolver value provider over HkdfGuard protected caches, so ${name… |
| 2026-12-09 05:39:06 | [HkdfGuard.Integration.HashiCorpVault](https://www.nuget.org/packages/HkdfGuard.Integration.HashiCorpVault) | 0.9.2 | Torin Blair | HashiCorp Vault HTTP API client for .NET, a port of vault-client-go: generic re… |
| 2026-12-09 05:39:07 | [HkdfGuard.KeyWrapping.AwsKms](https://www.nuget.org/packages/HkdfGuard.KeyWrapping.AwsKms) | 0.9.2 | Torin Blair | HkdfGuard key wrapper that wraps and unwraps data encryption keys under a symme… |
| 2026-12-09 05:39:08 | [HkdfGuard.KeyWrapping.AzureKeyVault](https://www.nuget.org/packages/HkdfGuard.KeyWrapping.AzureKeyVault) | 0.9.2 | Torin Blair | HkdfGuard key wrapper over Azure Key Vault. An RSA key wraps each data encrypti… |
| 2026-12-09 05:39:10 | [HkdfGuard.KeyWrapping.GoogleKms](https://www.nuget.org/packages/HkdfGuard.KeyWrapping.GoogleKms) | 0.9.2 | Torin Blair | HkdfGuard key wrapper that wraps and unwraps data encryption keys under a symme… |
| 2026-12-09 05:39:11 | [HkdfGuard.KeyWrapping.HashiCorpVault](https://www.nuget.org/packages/HkdfGuard.KeyWrapping.HashiCorpVault) | 0.9.2 | Torin Blair | HkdfGuard key wrapper that wraps and unwraps data encryption keys under a key i… |
| 2026-12-09 05:39:13 | [HkdfGuard.KeyWrapping.V1](https://www.nuget.org/packages/HkdfGuard.KeyWrapping.V1) | 0.9.2 | Torin Blair | HkdfGuard key wrapper over the native HkdfGuard KMS library for the current ope… |
| 2026-12-09 05:39:15 | [HkdfGuard.Options](https://www.nuget.org/packages/HkdfGuard.Options) | 0.9.2 | Torin Blair | Options and validation for binding the identity, policy and key files of an Hkd… |
| 2026-12-09 05:39:16 | [HkdfGuard.Options.Certificate](https://www.nuget.org/packages/HkdfGuard.Options.Certificate) | 0.9.2 | Torin Blair | Options and a loader for opening an X509Certificate2 and its private key from a… |
| 2026-12-09 05:39:18 | [HkdfGuard.Pipeline](https://www.nuget.org/packages/HkdfGuard.Pipeline) | 0.9.2 | Torin Blair | Base of the HkdfGuard secret pipeline writers. Reads named secrets from a secre… |
| 2026-12-09 05:39:19 | [HkdfGuard.Pipeline.AwsSecretsManager](https://www.nuget.org/packages/HkdfGuard.Pipeline.AwsSecretsManager) | 0.9.2 | Torin Blair | HkdfGuard secret pipeline writer for AWS Secrets Manager: reads named secrets i… |
| 2026-12-09 05:39:21 | [HkdfGuard.Pipeline.AzureKeyVault](https://www.nuget.org/packages/HkdfGuard.Pipeline.AzureKeyVault) | 0.9.2 | Torin Blair | HkdfGuard secret pipeline writer for Azure Key Vault: reads named secrets in a… |
| 2026-12-09 05:39:22 | [HkdfGuard.Pipeline.GoogleSecretManager](https://www.nuget.org/packages/HkdfGuard.Pipeline.GoogleSecretManager) | 0.9.2 | Torin Blair | HkdfGuard secret pipeline writer for Google Cloud Secret Manager: reads named s… |
| 2026-12-09 05:39:24 | [HkdfGuard.Pipeline.HashiCorpVault](https://www.nuget.org/packages/HkdfGuard.Pipeline.HashiCorpVault) | 0.9.2 | Torin Blair | HkdfGuard secret pipeline writer for a HashiCorp Vault KV secrets engine (versi… |
| 2026-12-09 05:39:25 | [HkdfGuard.SecureFile](https://www.nuget.org/packages/HkdfGuard.SecureFile) | 0.9.2 | Torin Blair | Reads key files, secret files and certificates only from trusted locations. A f… |
| 2026-12-09 05:39:27 | [HkdfGuard.SystemdCredentials](https://www.nuget.org/packages/HkdfGuard.SystemdCredentials) | 0.9.2 | Torin Blair | Linux only. Encrypts and decrypts systemd credentials with systemd-creds, reads… |
| 2026-12-09 05:41:32 | [OpenMaui.Controls.Linux.FFImageLoading](https://www.nuget.org/packages/OpenMaui.Controls.Linux.FFImageLoading) | 11.0.20.1 | MarketAlly Pte Ltd, David H.… | Runs FFImageLoading.Maui's CachedImage on Linux. FFImageLoading's platform-neut… |
| 2026-12-09 05:57:04 | [ChilliCream.Build.Cache](https://www.nuget.org/packages/ChilliCream.Build.Cache) | 0.1.0 | ChilliCream.Build.Cache | Project-level build cache for MSBuild graph builds. Skips projects whose inputs… |
| 2026-12-09 05:57:05 | [ChilliCream.Build.Cache.Tool](https://www.nuget.org/packages/ChilliCream.Build.Cache.Tool) | 0.1.0 | ChilliCream.Build.Cache.Tool | Installs and configures ChilliCream.Build.Cache, the local build cache for dotn… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
