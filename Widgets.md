## Analysis

```json
{
  "Template": "bizdoc-cube-analysis",
  "Type": "BizDoc.Configuration.Widgets.CubeAnalysis",
  "Name": "cube-analysis",
  "Title": "CubeAnual",
  "ResourceType": "BizDoc.Core.Resources.Strings",
  "Options": {
    "XAxis": [
      "year"
    ],
    "Series": [
      "quarter"
    ],
    "ChartType": "StackingColumn",
    "IndexChartType": "Column",
    "Indices": [
      "budget"
    ]
  }
},
```

Options

| Name | Usage
| -- | --
| xAxis | Required. Primary axes name/s
| series | Axes name/s
| indices | {{variable.indices}}
| chartType | One of 'Line', 'Column', 'Area', 'Bar', 'StackingColumn', 'StackingArea', 'StackingBar', 'StepLine', 'StepArea', 'SplineArea', 'Scatter', 'Spline', 'StackingColumn100', 'StackingBar100', 'StackingArea100', 'Bubble', 'Pareto', 'Polar', 'Radar', 'Pie', 'Pyramid', 'Doughnut' or 'Funnel'. Default to 'Column'
| indicesChartType | Chart type for indices. Default to 'Line'
| filters | Axes map
| exclude | Axes name/s to exclude from filter popup
| scope | {{variable.scope}}
