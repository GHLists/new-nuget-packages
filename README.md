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

## Latest list — 2026-12-09 14:22 UTC

New packages created between 2026-12-09 13:21 UTC and 2026-12-09 14:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T14-22-46-590349Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 13:39:12 | [CK.Xml.Transform](https://www.nuget.org/packages/CK.Xml.Transform) | 4.0.0 | Signature Code | The XML language of CK.Transform: a strict analyzer that keeps the source text… |
| 2026-12-09 13:39:14 | [CK.AppBuilder.Abstractions](https://www.nuget.org/packages/CK.AppBuilder.Abstractions) | 33.0.0 | Signature Code | Deprecated: replaced by CK.AppIdentity.Abstractions (documentation). |
| 2026-12-09 13:39:32 | [CK.AuthenticationInfo](https://www.nuget.org/packages/CK.AuthenticationInfo) | 15.0.0 | Signature Code | Minimal immutable authentication model of the CK stack: who is logged in, how s… |
| 2026-12-09 13:39:33 | [CK.AuthenticationInfo.Oidc](https://www.nuget.org/packages/CK.AuthenticationInfo.Oidc) | 15.0.0 | Signature Code | OpenID Connect contract of the CK stack, between the authentication center that… |
| 2026-12-09 13:39:34 | [CK.AuthenticationInfo.Passkey](https://www.nuget.org/packages/CK.AuthenticationInfo.Passkey) | 15.0.0 | Signature Code | Passkey (WebAuthn) contracts of the CK stack, between the authentication center… |
| 2026-12-09 13:39:45 | [CK.ConfigurationReader](https://www.nuget.org/packages/CK.ConfigurationReader) | 0.1.0 | Signature Code | The configuration models: a class that implements IConfigurationModel is the mo… |
| 2026-12-09 13:39:46 | [CK.ConfigurationReader.Engine](https://www.nuget.org/packages/CK.ConfigurationReader.Engine) | 0.1.0 | Signature Code | The engine side of the configuration models: generates, in the code of an engin… |
| 2026-12-09 13:39:46 | [CK.TypeCache](https://www.nuget.org/packages/CK.TypeCache) | 36.0.2 | Signature Code | The assemblies of the BinPaths and the cache of their types (AssemblyCache, Glo… |
| 2026-12-09 13:39:56 | [TraktSharp.NetStandard2.Extensions.DependencyInjection](https://www.nuget.org/packages/TraktSharp.NetStandard2.Extensions.DependencyInjection) | 1.0.0 | William Warby | Registers TraktSharp's TraktClient with Microsoft.Extensions.DependencyInjectio… |
| 2026-12-09 13:40:01 | [CK.Engine.Core](https://www.nuget.org/packages/CK.Engine.Core) | 36.0.2 | Signature Code | The scopes of the CKomposable engine run (GenContext, AppGenContext) and its co… |
| 2026-12-09 13:40:01 | [CK.Engine.ReaDI](https://www.nuget.org/packages/CK.Engine.ReaDI) | 36.0.2 | Signature Code | Calls the [ReaDI] methods of the engine handlers when what their parameters req… |
| 2026-12-09 13:40:02 | [CK.Poco.Engine](https://www.nuget.org/packages/CK.Poco.Engine) | 36.0.2 | Signature Code | The Poco type system of the CKomposable engine: the types that the IPoco of an… |
| 2026-12-09 13:40:03 | [CK.TypeSet](https://www.nuget.org/packages/CK.TypeSet) | 36.0.2 | Signature Code | The types of the BinPaths for the CK engine: the BinPaths grouped by the types… |
| 2026-12-09 13:40:20 | [CK.Testing.Engine](https://www.nuget.org/packages/CK.Testing.Engine) | 37.0.0 | Signature Code | Test helpers that run the CKomposable engine: engine configuration, shared engi… |
| 2026-12-09 13:40:45 | [CK.Globalization.Abstractions](https://www.nuget.org/packages/CK.Globalization.Abstractions) | 4.0.0 | Signature Code | The back-end translations of a CKomposable application: the attributes that bri… |
| 2026-12-09 13:40:45 | [CK.AppDeployment](https://www.nuget.org/packages/CK.AppDeployment) | 37.0.1 | Signature Code | Builds the deployments of a CKomposable solution (the "Deployment" folder next… |
| 2026-12-09 13:40:46 | [CK.AppIdentity.Engine](https://www.nuget.org/packages/CK.AppIdentity.Engine) | 4.0.0 | Signature Code | The engine of CK.AppIdentity: it generates the content of the PartyComponentOpt… |
| 2026-12-09 13:40:47 | [CK.AppIdentity.PartyClient](https://www.nuget.org/packages/CK.AppIdentity.PartyClient) | 4.0.0 | Signature Code | The "PartyClient" feature of CK.AppIdentity: the clients of a party (the applic… |
| 2026-12-09 13:40:48 | [CK.AppIdentity.PartyClient.Engine](https://www.nuget.org/packages/CK.AppIdentity.PartyClient.Engine) | 4.0.0 | Signature Code | The engine of the "PartyClient" feature (CK.AppIdentity.PartyClient): the clien… |
| 2026-12-09 13:41:05 | [CK.IO.Authentication](https://www.nuget.org/packages/CK.IO.Authentication) | 3.0.0 | Signature Code | The authentication session commands of the CK.AuthenticationInfo model: passwor… |
| 2026-12-09 13:41:05 | [CK.IO.Authentication.Basic](https://www.nuget.org/packages/CK.IO.Authentication.Basic) | 3.0.0 | Signature Code | The basic login command (user name and [Sensitive] password) of the CK.Authenti… |
| 2026-12-09 13:41:06 | [CK.IO.Authentication.Passkey](https://www.nuget.org/packages/CK.IO.Authentication.Passkey) | 3.0.0 | Signature Code | The passkey (WebAuthn) login and registration commands of the CK.Authentication… |
| 2026-12-09 13:41:07 | [CK.IO.Authentication.Weak](https://www.nuget.org/packages/CK.IO.Authentication.Weak) | 3.0.0 | Signature Code | The weak actor login command (by name, no secret, at most Unsafe level) of the… |
| 2026-12-09 13:41:07 | [CK.IO.Authentication.WeakZone](https://www.nuget.org/packages/CK.IO.Authentication.WeakZone) | 3.0.0 | Signature Code | Extends the weak actor login command with the ZoneId of the weak actor (a weak… |
| 2026-12-09 13:41:08 | [CK.IO.DynamicConfiguration](https://www.nuget.org/packages/CK.IO.DynamicConfiguration) | 3.0.0 | Signature Code | The commands of the dynamic configuration of an application: an operator lists… |
| 2026-12-09 13:41:15 | [CK.AppHost](https://www.nuget.org/packages/CK.AppHost) | 25.0.0 | Signature Code | The bootstrap of a CKomposable application host, the same for every party. |
| 2026-12-09 13:41:16 | [CK.AppIdentity.HttpEndpoint](https://www.nuget.org/packages/CK.AppIdentity.HttpEndpoint) | 25.0.0 | Signature Code | The "HttpEndpoint" AppIdentity feature: the web server of a party. |
| 2026-12-09 13:41:16 | [CK.AppIdentity.HttpEndpoint.InProcess](https://www.nuget.org/packages/CK.AppIdentity.HttpEndpoint.InProcess) | 25.0.0 | Signature Code | The "InProcess" option of the "HttpEndpoint" AppIdentity feature: the web appli… |
| 2026-12-09 13:41:19 | [CK.Testing.Engine.HttpEndpoint](https://www.nuget.org/packages/CK.Testing.Engine.HttpEndpoint) | 25.0.0 | Signature Code | Starts a party (a Generic Host with its "HttpEndpoint" feature) from its StObjM… |
| 2026-12-09 13:41:24 | [CK.Testing.Engine.TypeScript](https://www.nuget.org/packages/CK.Testing.Engine.TypeScript) | 4.0.0 | Signature Code | Test helpers for the generated TypeScript: generate the TypeScript of a test in… |
| 2026-12-09 13:41:29 | [CK.Cris.Authentication](https://www.nuget.org/packages/CK.Cris.Authentication) | 3.0.0 | Signature Code | Gives the Cris authentication parts of CK.IO.Auth their meaning with the CK.Aut… |
| 2026-12-09 13:41:30 | [CK.Cris.Authentication.Basic](https://www.nuget.org/packages/CK.Cris.Authentication.Basic) | 3.0.0 | Signature Code | The endpoint handler of the "Basic" login (IBasicLoginCommand): it opens the se… |
| 2026-12-09 13:41:31 | [CK.Cris.Authentication.Passkey](https://www.nuget.org/packages/CK.Cris.Authentication.Passkey) | 3.0.0 | Signature Code | The endpoint handlers of the passkey (WebAuthn) commands: they run the passkey… |
| 2026-12-09 13:41:31 | [CK.Cris.Authentication.Weak](https://www.nuget.org/packages/CK.Cris.Authentication.Weak) | 3.0.0 | Signature Code | The endpoint handler of the "Weak" login (IWeakLoginCommand, also extended with… |
| 2026-12-09 13:41:33 | [CK.Cris.DynamicConfiguration](https://www.nuget.org/packages/CK.Cris.DynamicConfiguration) | 3.0.0 | Signature Code | The dynamic configuration of an application: the [Run] values of its configurab… |
| 2026-12-09 13:41:33 | [CK.Cris.DynamicConfiguration.Engine](https://www.nuget.org/packages/CK.Cris.DynamicConfiguration.Engine) | 3.0.0 | Signature Code | The engine of CK.Cris.DynamicConfiguration: generates the accessors of the [Run… |
| 2026-12-09 13:41:36 | [CK.Testing.Engine.Cris.Authentication](https://www.nuget.org/packages/CK.Testing.Engine.Cris.Authentication) | 3.0.0 | Signature Code | Test helpers of the authentication: a fake actor database, a fake authenticatio… |
| 2026-12-09 13:41:50 | [CK.TS.AspNet.Clients](https://www.nuget.org/packages/CK.TS.AspNet.Clients) | 4.0.0 | Signature Code | The "Hosting" client feature: a party serves its client applications under the… |
| 2026-12-09 13:42:04 | [CK.Testing.Engine.SqlServer](https://www.nuget.org/packages/CK.Testing.Engine.SqlServer) | 37.0.0 | Signature Code | Test helpers that run the CKomposable engine with the SqlServer aspect: EnsureS… |
| 2026-12-09 13:42:05 | [CK.Ng.Markdown](https://www.nuget.org/packages/CK.Ng.Markdown) | 4.0.0 | Signature Code | Renders Markdown in an Angular application with the standalone MarkdownComponen… |
| 2026-12-09 13:42:25 | [CK.Testing.Engine.Sqlite](https://www.nuget.org/packages/CK.Testing.Engine.Sqlite) | 19.0.0 | Signature Code | Test helpers that run the CKomposable engine with the Sqlite aspect: EnsureSqli… |
| 2026-12-09 13:42:36 | [CK.Cris.AspNet.Authentication](https://www.nuget.org/packages/CK.Cris.AspNet.Authentication) | 4.0.0 | Signature Code | The HTTP side of the CK.AuthenticationInfo model: the "/.cris/auth" route of th… |
| 2026-12-09 13:42:37 | [CK.Cris.AspNet.Authentication.Passkey](https://www.nuget.org/packages/CK.Cris.AspNet.Authentication.Passkey) | 4.0.0 | Signature Code | The passkey (WebAuthn) logins of the client applications, on the TypeScript sid… |
| 2026-12-09 13:42:40 | [CK.Ng.Cris.AspNet.Authentication](https://www.nuget.org/packages/CK.Ng.Cris.AspNet.Authentication) | 4.0.0 | Signature Code | The Angular side of CK.Cris.AspNet.Authentication: the AuthService provider, th… |
| 2026-12-09 13:42:40 | [CK.Ng.Cris.AspNet.Authentication.Basic](https://www.nuget.org/packages/CK.Ng.Cris.AspNet.Authentication.Basic) | 4.0.0 | Signature Code | The Basic login form (user name and password) of CK.Ng.Cris.AspNet.Authenticati… |
| 2026-12-09 13:42:41 | [CK.Ng.Cris.AspNet.Authentication.Passkey](https://www.nuget.org/packages/CK.Ng.Cris.AspNet.Authentication.Passkey) | 4.0.0 | Signature Code | The passkey (WebAuthn) buttons of CK.Ng.Cris.AspNet.Authentication: "Sign in wi… |
| 2026-12-09 13:42:42 | [CK.Ng.Cris.AspNet.Authentication.Weak](https://www.nuget.org/packages/CK.Ng.Cris.AspNet.Authentication.Weak) | 4.0.0 | Signature Code | The Weak login form (a weak actor name, no password) of CK.Ng.Cris.AspNet.Authe… |
| 2026-12-09 13:42:58 | [CK.IO.User.UserOidc](https://www.nuget.org/packages/CK.IO.User.UserOidc) | 31.0.0 | Signature Code | The self-service commands of a user's OpenID Connect identities (CK.DB.User.Use… |
| 2026-12-09 13:43:02 | [CK.AppHost.Desktop](https://www.nuget.org/packages/CK.AppHost.Desktop) | 0.0.1 | Signature Code | The runner of a CKomposable desktop application: a native window (InfiniFrame)… |
| 2026-12-09 13:43:02 | [CK.AppHost.DesktopNgApp](https://www.nuget.org/packages/CK.AppHost.DesktopNgApp) | 0.0.1 | Signature Code | A CKomposable application as a desktop application whose window shows one of it… |
| 2026-12-09 13:43:03 | [CK.AppHost.DesktopNgApp.Engine](https://www.nuget.org/packages/CK.AppHost.DesktopNgApp.Engine) | 0.0.1 | Signature Code | Engine of CK.AppHost.DesktopNgApp: makes the endpoint of a desktop application… |
| 2026-12-09 13:43:04 | [CK.IO.AppHost.Desktop](https://www.nuget.org/packages/CK.IO.AppHost.Desktop) | 0.0.1 | Signature Code | The commands of a desktop application (CK.AppHost.DesktopNgApp handles them): I… |
| 2026-12-09 13:43:04 | [CK.Ng.AppHost.DesktopNgApp](https://www.nuget.org/packages/CK.Ng.AppHost.DesktopNgApp) | 0.0.1 | Signature Code | The Angular side of a CKomposable desktop application whose window shows an Ang… |
| 2026-12-09 13:43:52 | [CK.AppIdentity.AuthCenter](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter) | 4.0.0 | Signature Code | The core of the "AuthCenter" feature of CK-AppIdentity: the party that centrali… |
| 2026-12-09 13:43:53 | [CK.AppIdentity.AuthCenter.Enlistment](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Enlistment) | 4.0.0 | Signature Code | The part of the Authentication Center in the enlistment of a CK-AppIdentity par… |
| 2026-12-09 13:43:54 | [CK.AppIdentity.AuthCenter.Local](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Local) | 4.0.0 | Signature Code | The Local side of the CK-AppIdentity "AuthCenter" feature: a local party that d… |
| 2026-12-09 13:43:54 | [CK.AppIdentity.AuthCenter.Oidc](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Oidc) | 4.0.0 | Signature Code | The OpenID Connect logins of the CK Authentication Center: the authorization co… |
| 2026-12-09 13:43:55 | [CK.AppIdentity.AuthCenter.Passkey](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Passkey) | 4.0.0 | Signature Code | The passkey (WebAuthn) logins of the CK Authentication Center: the "Passkey" sc… |
| 2026-12-09 13:43:56 | [CK.AppIdentity.AuthCenter.Password](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Password) | 4.0.0 | Signature Code | The password login of the CK Authentication Center: the "Password" option of th… |
| 2026-12-09 13:43:57 | [CK.AppIdentity.AuthCenter.Remote](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Remote) | 4.0.0 | Signature Code | The Remote side of the CK-AppIdentity "AuthCenter" feature: a local party relay… |
| 2026-12-09 13:43:57 | [CK.AppIdentity.AuthCenter.Weak](https://www.nuget.org/packages/CK.AppIdentity.AuthCenter.Weak) | 4.0.0 | Signature Code | The weak logins of the CK Authentication Center: the "Weak" option of the Authe… |
| 2026-12-09 13:43:58 | [CK.AppIdentity.BlobChannel](https://www.nuget.org/packages/CK.AppIdentity.BlobChannel) | 4.0.0 | Signature Code | A minimal CK-AppIdentity channel that carries opaque byte arrays between two pa… |
| 2026-12-09 13:43:59 | [CK.AppIdentity.CKey](https://www.nuget.org/packages/CK.AppIdentity.CKey) | 4.0.0 | Signature Code | CKey: the local, low-level user interface of the AppIdentity store of a running… |
| 2026-12-09 13:43:59 | [CK.AppIdentity.Cris](https://www.nuget.org/packages/CK.AppIdentity.Cris) | 4.0.0 | Signature Code | A CK-AppIdentity channel that carries Cris commands between parties, with a loc… |
| 2026-12-09 13:44:00 | [CK.AppIdentity.Cris.Authentication](https://www.nuget.org/packages/CK.AppIdentity.Cris.Authentication) | 4.0.0 | Signature Code | The identity of the users across the CK-AppIdentity Cris channels: a received c… |
| 2026-12-09 13:44:01 | [CK.AppIdentity.DynamicConfiguration](https://www.nuget.org/packages/CK.AppIdentity.DynamicConfiguration) | 4.0.0 | Signature Code | The dynamic configuration of a CK-AppIdentity application: the changes of its r… |
| 2026-12-09 13:44:02 | [CK.AppIdentity.KeyManagement](https://www.nuget.org/packages/CK.AppIdentity.KeyManagement) | 4.0.0 | Signature Code | The identity keys of CK-AppIdentity parties: each local party proves its identi… |
| 2026-12-09 13:44:02 | [CK.AppIdentity.Enlistment](https://www.nuget.org/packages/CK.AppIdentity.Enlistment) | 4.0.0 | Signature Code | The approval of a party that waits to be enlisted in a CK-AppIdentity System: t… |
| 2026-12-09 13:44:03 | [CK.AppIdentity.KeyManagement.Cng](https://www.nuget.org/packages/CK.AppIdentity.KeyManagement.Cng) | 4.0.0 | Signature Code | CngCoreKeyStore: an ICoreKeyStore that keeps the identity keys of CK-AppIdentit… |
| 2026-12-09 13:44:03 | [CK.AppIdentity.Tenants](https://www.nuget.org/packages/CK.AppIdentity.Tenants) | 4.0.0 | Signature Code | The run-time tenant domains of a CK-AppIdentity System, managed by an operator:… |
| 2026-12-09 13:44:04 | [CK.AppIdentity.Transport.MutualTls](https://www.nuget.org/packages/CK.AppIdentity.Transport.MutualTls) | 4.0.0 | Signature Code | The "mtls" transport of CK-AppIdentity: the "0 Protocol" handshake inside a mut… |
| 2026-12-09 13:44:05 | [CK.AppIdentity.TransportLayer](https://www.nuget.org/packages/CK.AppIdentity.TransportLayer) | 4.0.0 | Signature Code | The transport of CK-AppIdentity parties: listeners and connections, the "0 Prot… |
| 2026-12-09 13:44:06 | [CK.DB.AppIdentity](https://www.nuget.org/packages/CK.DB.AppIdentity) | 4.0.0 | Signature Code | PartyActors are system wide Actors that represent CK-AppIdentity parties: they… |
| 2026-12-09 13:44:06 | [CK.IO.AppIdentity.Enlistment](https://www.nuget.org/packages/CK.IO.AppIdentity.Enlistment) | 4.0.0 | Signature Code | The commands of the enlistment of a party in a CK-AppIdentity System: the appro… |
| 2026-12-09 13:44:07 | [CK.IO.AppIdentity.Tenants](https://www.nuget.org/packages/CK.IO.AppIdentity.Tenants) | 4.0.0 | Signature Code | The commands of the run-time tenant domains of a CK-AppIdentity System: an oper… |
| 2026-12-09 13:44:07 | [CK.IO.AuthCenter](https://www.nuget.org/packages/CK.IO.AuthCenter) | 4.0.0 | Signature Code | The commands between the parties of a CK-AppIdentity System and their Authentic… |
| 2026-12-09 13:44:08 | [CK.Testing.AppIdentity.Cris](https://www.nuget.org/packages/CK.Testing.AppIdentity.Cris) | 4.0.0 | Signature Code | Deprecated: replaced by CK.Testing.Engine.AppIdentity.Cris. |
| 2026-12-09 13:44:09 | [CK.Testing.AppIdentity.TransportLayer](https://www.nuget.org/packages/CK.Testing.AppIdentity.TransportLayer) | 4.0.0 | Signature Code | Test helpers for the CK-AppIdentity transport layer: CreateApplicationServiceAs… |
| 2026-12-09 13:44:10 | [CK.Testing.Engine.AppIdentity.AuthCenter](https://www.nuget.org/packages/CK.Testing.Engine.AppIdentity.AuthCenter) | 4.0.0 | Signature Code | Test helpers for an application that is its own Authentication Center and its H… |
| 2026-12-09 13:44:10 | [CK.Testing.Engine.AppIdentity.Cris](https://www.nuget.org/packages/CK.Testing.Engine.AppIdentity.Cris) | 4.0.0 | Signature Code | Test helpers that run two CK-AppIdentity applications talking over a Cris chann… |
| 2026-12-09 13:44:31 | [CK.DB.User.UserPasskey](https://www.nuget.org/packages/CK.DB.User.UserPasskey) | 0.1.0 | Signature Code | Stores the passkeys (WebAuthn) of the users verified by the authentication cent… |
| 2026-12-09 13:44:31 | [CK.DB.User.UserPasskey.Tests](https://www.nuget.org/packages/CK.DB.User.UserPasskey.Tests) | 0.1.0 | Signature Code | This package contains tests for CK.DB.User.UserPasskey (uses CK.DB.Tests.NUnit). |
| 2026-12-09 13:44:32 | [CK.IO.User.UserPasskey](https://www.nuget.org/packages/CK.IO.User.UserPasskey) | 0.1.0 | Signature Code | The passkey management commands of CK.DB.User.UserPasskey: list, rename and del… |
| 2026-12-09 13:44:52 | [CK.AppIdentity.MailRelay.Local](https://www.nuget.org/packages/CK.AppIdentity.MailRelay.Local) | 15.0.0 | Signature Code | The Local side of the CK-AppIdentity "MailRelay" feature: a local party that de… |
| 2026-12-09 13:44:53 | [CK.AppIdentity.MailRelay.Remote](https://www.nuget.org/packages/CK.AppIdentity.MailRelay.Remote) | 15.0.0 | Signature Code | The Remote side of the CK-AppIdentity "MailRelay" feature: each remote that dec… |
| 2026-12-09 13:44:53 | [CK.IO.MailRelay](https://www.nuget.org/packages/CK.IO.MailRelay) | 15.0.0 | Signature Code | The [Internal] command ISendMailCommand (and its ISendMailResult) that a CK-App… |
| 2026-12-09 13:45:16 | [DotCraft.Telemetry](https://www.nuget.org/packages/DotCraft.Telemetry) | 0.18.0 | DotHarness | OpenTelemetry export of DotCraft runtime telemetry. |
| 2026-12-09 13:50:23 | [ParoIT.PSTFileFormat](https://www.nuget.org/packages/ParoIT.PSTFileFormat) | 1.4.0 | ROM Knowledgeware,paro IT GmbH | Read and write Outlook PST files and read Unicode OST files in C#, without Outl… |
| 2026-12-09 14:01:28 | [CK.Configurator](https://www.nuget.org/packages/CK.Configurator) | 0.1.0 | Signature Code | The backend of the configurator: the handlers of the CK.IO.Configurator command… |
| 2026-12-09 14:01:50 | [Winnovative.Pdf.Next.Client](https://www.nuget.org/packages/Winnovative.Pdf.Next.Client) | 21.1.0 | Winnovative Software | Winnovative PDF Next Client for .NET brings the API of the Winnovative PDF Next… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
