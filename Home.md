Welcome to the BizDoc wiki!

BizDoc developer framework .

Server DI [services](./Core-Services) C#.

Angular or Flutter.

## Components

The foundation components include:

Action,
FlowNode,
Form,
Attribute,
Notifications,
Analysis,
Insight,
Widget,
Report,
Utility,
Source,
Control,
and Policy.

In addition to the above, BizDoc manage roles,tags, guides, folders, states and currencies.

Refer to [components](./Core-Components).

## Code flow

The most basic unit of work is _document_, which represents a single request form. Each document may have one or more _recipient_ users.
To obtain a document or recipient use the [IDocumentStorage](./IDocumentStorage) service.

Use [IDocumentFactory](./IDocumentFactory) to get a runtime context [IDocumentContext](./IDocumentContext) of a document, and [IWorkflowInstance](./IWorkflowInstance) to access its w/f functionalities. The workflow instance share context via the IWorkflowContext service.

Extend functionality to workflow by implementing FlowNode and FlowAction.

### Escalation

Set escalation duration and _role_ in w/f properties. Escalation using AddEscalate() in program.cs.  

### Emails

Deliver emails when a document needs signing.
See [email](./Core-Emails) options.

Listen to email reply and forward workflow accordingly by utilizing one of the [email jobs](./Core-Extensions).

## Data Analysis

[Cube](./Cube).

Scope.

Dashboard. Extend.

## Web app

Angular.

[Forms](./Forms),
[Reports](./Reports) or
[Utilities](./Utilities).
[Views](./Views).

Support [packages](./Angular-Packages).

## Mobile App

[Flutter](https://pub.dev/packages/bizdoc), [Xamarin](https://www.nuget.org/packages/BizDoc.Xamarin.Core/).

Kotlin.

## Authentication & Authorization

[Okta](https://www.nuget.org/packages/BizDoc.Authentication.Okta),
[PingOne](https://www.nuget.org/packages/BizDoc.Authentication.PingOne), [Microsoft Entra (Azure Active Directory)](https://www.nuget.org/packages/BizDoc.Authentication.Azure), [Auth0](https://www.nuget.org/packages/BizDoc.Authentication.Auth0), [G-Suite](https://www.nuget.org/packages/BizDoc.Authentication.G-Suite), Monday.com or [credentials](https://www.nuget.org/packages/BizDoc.Authentication.FormIdentity).

## Social Hosting

[Monday](https://www.npmjs.com/package/@bizdoc/monday), [Teams](https://www.npmjs.com/package/@bizdoc/teams) and [Slack](https://www.nuget.org/packages/BizDoc.Social.Slack).

## ERP

[Hi Bob](https://www.nuget.org/packages/BizDoc.Infrastructure.HiBob), [SAP](https://www.nuget.org/packages/BizDoc.Infrastructure.SAP), [Mfg](https://www.nuget.org/packages/BizDoc.Infrastructure.Mfg) and [Priority](https://www.nuget.org/packages/BizDoc.Infrastructure.Priority).

## Configuration

[Configuration](./Core-Configuration)

## References

BizDoc rely on [Hangfire](https://docs.hangfire.io/) for background execution. You can add your long-running or periodic jobs using this library. Administrative control available in /hangfire url on your web app server.

BizDoc uses [Syncfusion](https://www.syncfusion.com/angular-ui-components) for charting. If you wish to add charts to your custom components, we recommend using this library. Licensing required.

If you use the currency exchange rate job, register at <http://data.fixer.io> and set the appropriate options in startup.cs.

Issus can be submitted [here](../issues).

> Product updates are released regularly via [npm](https://www.npmjs.com/package/bizdoc.core) and [Nuget](https://www.nuget.org/packages/BizDoc.Core/) packages.
> Keep your project up to date!
