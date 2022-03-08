Documents by cube analysis.

```json
    {
      "Icon": "article",
      "Template": "bizdoc-documents",
      "ArgumentsTemplate": "bizdoc-cube-arguments",
      "Type": "BizDoc.Configuration.Reports.CubeDocuments",
      "Name": "cube-documents",
      "Title": "Documents",
      "ResourceType": "BizDoc.Core.Resources.Strings"
    },
```

Options

| Name | Usage
| -- | --
| Cube | Name
| Scope | Cube scope. 'Positions' or 'Patterns'. Set to override default cube scope.
| Take | Limit returned records
| States | Array of document states
| Filters | Axes map
| Pending | Include opened documents only. Default is true.
