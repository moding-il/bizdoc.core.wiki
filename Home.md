Welcome to the BizDoc wiki!

BizDoc framework.

C# / Angular or Flutter skills.

## Workflow

The most basic unit of work is _document_, which represents a single request form. Each document may have one or more _recipient_ user. To obtain a document from database use the `Store` service. Use [DocumentFactory](./DocumentFactory) to get a runtime context [IDocumentContext](./IDocumentContext) of a document, and [IWorkflowInstance](./IWorkflowInstance) to access its w/f functionalities.

### Positions

Workflows commonly relay on _positions_ assigned to _roles_. Users, then, can be linked to workflow by


#### Escalation

### Emails

Deliver emails when a document needs signing.
[email](./Core-Emails)

Capable of examining email replies and forward workflow accordingly.

### Nodes

### Statistics

## Data Analysis

Scope.

Presentation [views](./Cube/#Views).

[Cube](./Cube).

## Web app

Angular.
[Forms](./Forms),
[Reports](./Reports) or
[Utilities](./Utilities).
[Document views](./Document-Views)
[Cube](./webapp/CubeService)

[Angular](./Angular)
[Packages](./Core-Packages)

## Authentication & Authorization

[Okta](https://www.nuget.org/packages/BizDoc.Core.Okta), Azure Active Directory (AAD), OAuth0, [G-Suite](https://www.nuget.org/packages/BizDoc.Core.G-Suite), Monday.com or credentials.

## Social Hosting

[Monday](https://www.npmjs.com/package/@bizdoc/monday), [Teams](https://www.npmjs.com/package/@bizdoc/teams) and [Slack](https://www.nuget.org/packages/BizDoc.Core.Slack).

## Configuration

[Configuration](./Configuration)

[Extensions](./Core-Extensions)

## Mobile App

[Flutter](https://pub.dev/packages/bizdoc), [Xamarin](https://www.nuget.org/packages/BizDoc.Core.Xamarin/) or Kotlin.

## References

BizDoc rely on [Hangfire](https://docs.hangfire.io/) for background execution. You can add your long-running or periodic jobs using this library. Administrative control available in /hangfire url on your web app server.

BizDoc uses [Syncfusion](https://www.syncfusion.com/angular-ui-components) for charting. If you wish to add charts to your custom components, we recommend using this library. Licensing required.

If you use the currency exchange rate job, register at <http://data.fixer.io> and set the appropriate options in startup.cs.

Issus can be submitted [here](../issues).

> Product updates are released regularly via [npm](https://www.npmjs.com/package/bizdoc.core) and [Nuget](https://www.nuget.org/packages/BizDoc.Core/) packages.
> Keep your project up to date!
