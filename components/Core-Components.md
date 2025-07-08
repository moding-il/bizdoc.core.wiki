BizDoc configures both *managed* and *unmanaged* server-side components. 

## Managed components

BizDoc manages to following component types:

* [Form](./Forms) - Application details.
* [Insight](./Insights) - Document insight.
* [Widget](./Widgets) - Dashboard tile.
* [Report](./Reports) - Retrieve and present data.
* [Analysis](./Analysis) - Analysis model of form's content.
* [Notification](./Notifications) - Send to user.
* [Utility](./Utilities) - Administrative procedure.
* [FlowAction](./Actions) - Workflow user option.
* [FlowNode](./Flow-Nodes) - Workflow node.
* [Source](./Source) - Source for universal search.
* [Type](./Types) - Data source of list of values.
* [DocumentAttribute](./Attributes) - Attribute document
* [Control](./Controls) - designer
* [Rule](./Rules) - Server-side expression.
* [Policy](./Policies) - General purpose settings instance.

### Components

Developer can add new components or extend existing ones.

```csharp
using BizDoc.Core.Components;
public class MyRule: RuleBase<boolean> {
    ...
}
```

Components properties.

```csharp
using BizDoc.Core.Components;
using BizDoc.Core.Components.Annotations;
[Rule(Title = "My Rule")]
public class MyRule: RuleBase<boolean> {
    ...
}
```

## Unmanaged components

In addition to the managed components, BizDoc facilitates server side objects which doesn't have a backend object, called unmanaged objects:

* [Folders](./Folders) - Trays of documents and possible display columns.
* States - Document statuses.
* [Roles](./Roles) - Positions in the organization.
* [Guides](./Guides) - Step-by-step user guides.
* Currencies - Exchange rate.

## Configure components

Components are registered in bizdoc.json file in first run. Learn more on how to manage [configuration files](./Core-Configuration).

[designers](./Designers).
