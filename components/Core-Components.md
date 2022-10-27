BizDoc configures both *managed* and *unmanaged* server-side objects in bizdoc.json file.

BizDoc manages to following objects:

* Form - Application details.
* Cube - Analysis model of form's content.
* View - Document perspective.
* Widget - Dashboard tile.
* Report - Retrieve and present data.
* Tool - Administrative procedure.
* FlowAction - Workflow user option.
* FlowNode - Workflow node.
* Listing - Source for universal search.
* Control - designer
* [Attribute](./Attributes.md) - Add to document
* [Type](./Types) - Data source of list of values.
* [Rule](./Rules) - Server-side expression.
* Policy - General purpose settings instance.

In addition to the managed objects above, BizDoc facilitates server side objects which doesn't have a backend object, called unmanaged objects:

* [Folders](./Folders) - Trays of documents and possible display columns.
* States - Document statuses.
* Roles - Positions in the organization.
* [Guides](./Guides) - Step-by-step user guides.
* Currencies - Exchange rate.

BizDoc built-in objects can be found under the following namespaces:

* BizDoc.Workflow.Activities,
* BizDoc.Workflow.Actions,
* BizDoc.Configuration.Types,
* BizDoc.Configuration.Rules,
* BizDoc.Configuration.Views,
* BizDoc.Configuration.Controls.
* BizDoc.Configuration.Forms.
* BizDoc.Configuration.Reports and
* BizDoc.Configuration.Widgets.
