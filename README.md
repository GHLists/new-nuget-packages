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

## Latest list — 2026-12-20 17:23 UTC

New packages created between 2026-12-20 16:34 UTC and 2026-12-20 17:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T17-23-09-723391Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 16:36:15 | [Api.Response.Mapping](https://www.nuget.org/packages/Api.Response.Mapping) | 1.0.0 | ApiMapping | API response standardisation |
| 2026-12-20 16:37:40 | [Depa.Processor.Component](https://www.nuget.org/packages/Depa.Processor.Component) | 0.1.0 | Depa.Processor.Component | Standard component adapter and manifest protocol. |
| 2026-12-20 16:37:44 | [Depa.Processor.Dispatch](https://www.nuget.org/packages/Depa.Processor.Dispatch) | 0.1.0 | Depa.Processor.Dispatch | Composable message dispatch engine and Ant-style path matching. |
| 2026-12-20 16:37:47 | [Depa.Processor.Router](https://www.nuget.org/packages/Depa.Processor.Router) | 0.1.0 | Depa.Processor.Router | Generic path and action/path routers. |
| 2026-12-20 16:38:30 | [ReeveWorkflow.Machine](https://www.nuget.org/packages/ReeveWorkflow.Machine) | 1.6.0 | grzonu | The workflow machine core: a compiled workflow lowered to a flat instruction li… |
| 2026-12-20 16:38:31 | [ReeveWorkflow.Machine.Testing](https://www.nuget.org/packages/ReeveWorkflow.Machine.Testing) | 1.6.0 | grzonu | Test support for the workflow machine core: an in-memory reference driver on a… |
| 2026-12-20 16:58:03 | [DylansTechStack.Pro.Outbound](https://www.nuget.org/packages/DylansTechStack.Pro.Outbound) | 0.43.0 | Dylan Snel | Decides per outgoing message with the environment of the host (IHostEnvironment… |
| 2026-12-20 16:58:21 | [DylansTechStack.Pro.Communication](https://www.nuget.org/packages/DylansTechStack.Pro.Communication) | 0.43.0 | Dylan Snel | Notifications in the application, their deliveries by mail and other channels w… |
| 2026-12-20 16:58:23 | [DylansTechStack.Pro.Communication.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Communication.EntityFramework) | 0.43.0 | Dylan Snel | Stores Communication with Entity Framework Core: the tables of the application'… |
| 2026-12-20 16:58:25 | [DylansTechStack.Pro.Communication.Razor](https://www.nuget.org/packages/DylansTechStack.Pro.Communication.Razor) | 0.43.0 | Dylan Snel | Renders the mail of a notification type from a Razor component with the type's… |
| 2026-12-20 17:09:02 | [Altibiz.OrchardCore.AutosyncRecipes](https://www.nuget.org/packages/Altibiz.OrchardCore.AutosyncRecipes) | 1.0.0 | Altibiz | Applies *.autosync.recipe.json content recipes on Orchard Core tenant start whe… |
| 2026-12-20 17:16:30 | [MinApiLib.Oidc.Identity](https://www.nuget.org/packages/MinApiLib.Oidc.Identity) | 2.0.0 | MinApiLib.Oidc.Identity | ASP.NET Core Identity for MinApiLib.Oidc.Server: the users' claims in the token… |
| 2026-12-20 17:16:30 | [MinApiLib.Scim](https://www.nuget.org/packages/MinApiLib.Scim) | 2.0.0 | MinApiLib.Scim | SCIM 2.0 (RFC 7643, RFC 7644) server endpoints for ASP.NET Core: /Users and /Gr… |
| 2026-12-20 17:16:31 | [MinApiLib.Oidc.Identity.EntityFramework](https://www.nuget.org/packages/MinApiLib.Oidc.Identity.EntityFramework) | 2.0.0 | MinApiLib.Oidc.Identity.Entit… | ASP.NET Core Identity stores on Entity Framework Core for MinApiLib.Oidc: users… |
| 2026-12-20 17:16:32 | [MinApiLib.Ldap](https://www.nuget.org/packages/MinApiLib.Ldap) | 2.0.0 | MinApiLib.Ldap | A managed LDAPv3 client (RFC 4511) without native libraries: simple bind, paged… |
| 2026-12-20 17:16:33 | [MinApiLib.Ldap.Server](https://www.nuget.org/packages/MinApiLib.Ldap.Server) | 2.0.0 | MinApiLib.Ldap.Server | A read-only LDAPv3 server (RFC 4511) for ASP.NET Core hosts, over your own user… |
| 2026-12-20 17:16:33 | [MinApiLib.Scim.MongoDB](https://www.nuget.org/packages/MinApiLib.Scim.MongoDB) | 2.0.0 | MinApiLib.Scim.MongoDB | MongoDB for MinApiLib.Scim: translates SCIM 2.0 filters and sorts into MongoDB… |
| 2026-12-20 17:16:34 | [MinApiLib.Oidc.Identity.MongoDB](https://www.nuget.org/packages/MinApiLib.Oidc.Identity.MongoDB) | 2.0.0 | MinApiLib.Oidc.Identity.Mongo… | ASP.NET Core Identity stores on MongoDB: users with passwords, lockout, e-mail… |
| 2026-12-20 17:16:35 | [MinApiLib.Scim.EntityFramework](https://www.nuget.org/packages/MinApiLib.Scim.EntityFramework) | 2.0.0 | MinApiLib.Scim.EntityFramework | Translates the filters and sorts of MinApiLib.Scim into LINQ expressions that E… |
| 2026-12-20 17:16:36 | [MinApiLib.Oidc.Redis](https://www.nuget.org/packages/MinApiLib.Oidc.Redis) | 2.0.0 | MinApiLib.Oidc.Redis | Redis replay caches for MinApiLib.Oidc: DPoP proofs and client assertions accep… |
| 2026-12-20 17:16:38 | [MinApiLib.Saml](https://www.nuget.org/packages/MinApiLib.Saml) | 2.0.0 | MinApiLib.Saml | SAML 2.0 for identity providers on ASP.NET Core: reads the requests and the met… |
| 2026-12-20 17:16:38 | [MinApiLib.Oidc.Server.EntityFramework](https://www.nuget.org/packages/MinApiLib.Oidc.Server.EntityFramework) | 2.0.0 | MinApiLib.Oidc.Server.EntityF… | Entity Framework Core stores for MinApiLib.Oidc.Server on any relational provid… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
