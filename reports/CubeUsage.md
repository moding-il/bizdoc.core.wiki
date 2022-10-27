Present usage as either chart or pivot.

Configure in bizdoc.json.

```json
{"Reports": [{
    "Type": "BizDoc.Configuration.Reports.CubeUsage",
    "Name": "cube-chart-usage",
    "Title": "Usage",
    "Options": {
    "Series": [
        "year",
        "month"
    ],
    "XAxis": [
        "costCenter", 
        "department"
    ],
    "ChartType": "Column"
  }
}]
}
```

Options

| Name | Usage
| -- | --
| Cube | Cube name
| Series | Array of axes, required
| XAxis | Array of axes, required if no chart
| ChartType | 'Line', 'Column', 'Area' or 'Bar'
| Scope | 'Positions' or 'Patterns'
| Indices | Array of cube indices
| Filters | Map of axes name and value
| collapse
