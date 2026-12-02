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

## Latest list — 2026-12-02 02:20 UTC

New packages created between 2026-12-02 01:21 UTC and 2026-12-02 02:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T02-20-43-567856Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 01:31:10 | [TenonAdmin.Email.MailKit](https://www.nuget.org/packages/TenonAdmin.Email.MailKit) | 0.8.0 | huguodong | TenonAdmin 邮件可选包:基于 MailKit 的 IEmailSender,支持 465 隐式 TLS、STARTTLS 与匿名中继;在 AddTe… |
| 2026-12-02 01:39:37 | [EyeKit](https://www.nuget.org/packages/EyeKit) | 1.1.0 | Peter van de Pas | EyeKit: the shared foundation of DataEye and InfoEye: an app's own settings fol… |
| 2026-12-02 01:40:11 | [EyeKit.Agents](https://www.nuget.org/packages/EyeKit.Agents) | 1.0.0 | Peter van de Pas | EyeKit.Agents: what DataEye and InfoEye share for AI agents: serving an app's t… |
| 2026-12-02 01:40:42 | [jcamp.MjmlNet](https://www.nuget.org/packages/jcamp.MjmlNet) | 5.0.0 | Liam Riddell, Sebastian Stehl… | A fork of Mjml.Net, the blazingly-fast unofficial port of MJML (by Mailjet) to… |
| 2026-12-02 01:40:43 | [jcamp.MjmlNet.PostProcessors](https://www.nuget.org/packages/jcamp.MjmlNet.PostProcessors) | 5.0.0 | Liam Riddell, Sebastian Stehl… | Optional post processors for jcamp.MjmlNet, a fork of Mjml.Net: inline styles (… |
| 2026-12-02 01:51:10 | [MjmlTailwind](https://www.nuget.org/packages/MjmlTailwind) | 0.2.0 | John Campion Jr | Run mjml-tailwind (Tailwind CSS v4 classes in MJML 6 templates, rewritten to MJ… |
| 2026-12-02 01:51:14 | [MjmlTailwind.DependencyInjection](https://www.nuget.org/packages/MjmlTailwind.DependencyInjection) | 0.2.0 | John Campion Jr | Registers the MjmlTailwind client in an IServiceCollection as a singleton, with… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
