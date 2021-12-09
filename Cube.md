## Views

bizdoc.json

```json
"Cubes": [
    {
        "Name": "cube-1",
        "Title": "Cube 1",
        "Views": [
            {
                "XAxis": "quarter",
                "Series": [
                "year",
                "month"
                ],
                "ChartType": "Bar",
                "Type": "Pivot",
                "Name": "view1",
                "Title": "Q / Y"
            }
        ]
    }
}
```
Properties

| Name | Usage
| -- | -- |
| Type | One of Chart, Pivot, Spreadsheet or Grid
| ChartType | One of Line, Column, Area, Bar, StackingColumn, StackingArea, StackingBar, StepLine, StepArea, SplineArea, Scatter, Spline, StackingColumn100, StackingBar100, StackingArea100, Bubble, Pareto, Polar, Radar, Pie, Pyramid, Doughnut or Funnel. Default to Column.

> Chart type can be set for Pivot or Chart.
