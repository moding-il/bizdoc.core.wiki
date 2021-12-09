bizdoc.json.

```json
{
  "Icon": "inbox",
  "Columns": [
    {
      "Name": "number",
      "Title": "No."
    },
    {
      "Name": "state",
      "Title": "State",
      "ResourceType": "BizDoc.Core.Resources.Strings"
    },
    {
      "Name": "receivedAgo",
      "Title": "Received",
      "ResourceType": "BizDoc.Core.Resources.Strings"
    },
    {
      "Name": "subject",
      "Title": "Subject",
      "ResourceType": "BizDoc.Core.Resources.Strings"
    }
  ],
  "Filters": {
    "Axes": [
      "month",
      "quarter"
    ]
  },
  "Name": "ib",
  "Title": "Inbox",
  "ResourceType": "BizDoc.Core.Resources.Strings"
},
```
Properties

| Name | Usage
| -- | --
| Icon | One of [Material Icons](https://fonts.google.com/icons?selected=Material+Icons)
| Name | Unique identity
| Title |
| ResourceType | Internationalization class type
| Columns | Override default folder columns
| Filters | Add analytics axes to filters options

:::(Info) (Resource type)
Setting ResourceType localize the Title property from a resource class.
:::
Columns

Column name can be one of 'number', 'subject', 'value', 'owner', 'sender', 'received', 'receivedAgo', 'replied', 'state', 'issued' or 'issuedAgo'.

### Model-based Columns

To present a document model property as a folder column, set the name of the column to the property name.
