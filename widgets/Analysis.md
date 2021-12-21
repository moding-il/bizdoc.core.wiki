Chart.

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
| XAxis | Required. Primary axes name/s
| Series | Axes name/s
| Indices | Index name/s
| ChartType | One of 'Line', 'Column', 'Area', 'Bar', 'StackingColumn', 'StackingArea', 'StackingBar', 'StepLine', 'StepArea', 'SplineArea', 'Scatter', 'Spline', 'StackingColumn100', 'StackingBar100', 'StackingArea100', 'Bubble', 'Pareto', 'Polar', 'Radar', 'Pie', 'Pyramid', 'Doughnut' or 'Funnel'. Default to 'Column'
| IndicesChartType | Chart type for indices. Default to 'Line'
| Filters | Axes map
| Exclude | Axes name/s to exclude from filter popup


The Cube widgets provided by BizDoc can be customized from the configuration file.

For example, the `CubeAnalysis` can be set to display a certain chart type for a certain cube axis:

Widgets include `CubeAnalysis`, `CubeDocuments` and `CubePatternDocuments` from the BizDoc.Configuration.Widgets namespace.
 