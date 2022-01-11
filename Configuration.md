BizDoc configures both *managed* and *unmanaged* server-side objects in bizdoc.json file.

BizDoc manages to following objects:

* Form - Application details.
* Report - Retrieve and present data.
* Widget - Dashboard tile.
* View - Document info.
* Utility - Administrative procedure.
* [Type](./Configuration/Types) - Data source of list of values.
* Cube - Index to form's data.
* FlowAction - Workflow possible user option.
* FlowNode - Workflow node.
* [Rule](./Configuration/Rules) - Server-side JavaScript expression.

In addition to the managed objects above, BizDoc facilitates server side objects which doesn't have a backend object:

* [Folders](./Configuration/Folders) - Trays of documents and possible display columns.
* States - Document statuses.
* Roles - Positions in the organization.
* [Guides](./Configuration/Guides) - Step-by-step user guides.
* Currencies - Exchange rate.

Managed objects accepts .Net Core services using Dependency Injection (DI). BizDoc provides its own services to access its functionalities, as listed in the [services](../Core/Services).

BizDoc built-in objects can be found under the following namespaces:

* BizDoc.Workflow.Activities,
* BizDoc.Workflow.Actions,
* BizDoc.Configuration.Types,
* BizDoc.Configuration.Rules,
* BizDoc.Configuration.Views,
* BizDoc.Configuration.Reports and
* BizDoc.Configuration.Widgets.

The configuration file is updated upon initial run by BizDoc, registering all managed objects found in any of project assemblies or referenced assemblies, by administrative utilities, or edited from test editor.

When the configuration changes, a copy of the previous configuration is kept in the /backups directory.

## Splitting across multiple files

## Access from code

IOptions\<SystemOptions>
