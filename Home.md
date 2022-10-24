Welcome to the BizDoc wiki!

BizDoc framework allows.

Server. DI [services](./Core-Services) C#.

Angular or Flutter.

## Components

The foundation components BizDoc supports:

Action,
FlowNode,
Form,
Attribute,
Cube,
View,
Widget,
Report,
Utility,
Source,
and Policy.

In addition roles, guides, folders, states and currencies.

Refer to [components](./Core-Components).

## Context

The most basic unit of work is _document_, which represents a single request form. Each document may have one or more _recipient_ users.
To obtain a document or recipient use the [IDocumentStorage](./IDocumentStorage) service.

Use [IDocumentFactory](./IDocumentFactory) to get a runtime context [IDocumentContext](./IDocumentContext) of a document, and [IWorkflowInstance](./IWorkflowInstance) to access its w/f functionalities. The workflow instance share context via the IWorkflowContext service.

Extend functionality to workflow by implementing FlowNode and FlowAction.

### Positions

Workflows commonly relay on _positions_ assigned to _roles_.
Positions may apply to a group of values, or pattern.
Add roles as w/f nodes.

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

Web app [views](./Cube/#Views).

## Web app

Angular.
[Forms](./Forms),
[Reports](./Reports) or
[Utilities](./Utilities).
[Views](./Views) and
[Cube](./Cube)

Writing [guidelines](./Angular).

Support [packages](./Angular-Packages).

## Authentication & Authorization

[Okta](https://www.nuget.org/packages/BizDoc.Authentication.Okta), Azure Active Directory (AAD), [OAuth0](), [G-Suite](https://www.nuget.org/packages/BizDoc.Authentication.G-Suite), Monday.com or credentials.

## Social Hosting

[Monday](https://www.npmjs.com/package/@bizdoc/monday), [Teams](https://www.npmjs.com/package/@bizdoc/teams) and [Slack](https://www.nuget.org/packages/BizDoc.Social.Slack).

## Configuration

[Configuration](./Configuration-Files)

[Extensions](./Core-Extensions)

## Mobile App

[Flutter](https://pub.dev/packages/bizdoc), [Xamarin](https://www.nuget.org/packages/BizDoc.Xamarin.Core/) or Kotlin.

## References

BizDoc rely on [Hangfire](https://docs.hangfire.io/) for background execution. You can add your long-running or periodic jobs using this library. Administrative control available in /hangfire url on your web app server.

BizDoc uses [Syncfusion](https://www.syncfusion.com/angular-ui-components) for charting. If you wish to add charts to your custom components, we recommend using this library. Licensing required.

If you use the currency exchange rate job, register at <http://data.fixer.io> and set the appropriate options in startup.cs.

Issus can be submitted [here](../issues).

> Product updates are released regularly via [npm](https://www.npmjs.com/package/bizdoc.core) and [Nuget](https://www.nuget.org/packages/BizDoc.Core/) packages.
> Keep your project up to date!
