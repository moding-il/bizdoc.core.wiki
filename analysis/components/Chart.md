```html
<bizdoc-cube-chart
    [cube]='cube'
    [xAxis]='xAxis'
    [series]='series'
    [indices]='indices'
    [filters]='filters'
    [chartType]='chartType'
    [indicesChartType]='indicesChartType'
    width="350px"
    [scope]='scope'
    (explore)='explore($event)'>
</bizdoc-cube-chart>
```

Properties

| Name | Usage
| -- | --
| xAxis | Required. Primary axes name/s
| series | Group axes name/s
| chartType | One of 'Line', 'Column', 'Area', 'Bar', 'StackingColumn', 'StackingArea', 'StackingBar', 'StepLine', 'StepArea', 'SplineArea', 'Scatter', 'Spline', 'StackingColumn100', 'StackingBar100', 'StackingArea100', 'Bubble', 'Pareto', 'Polar', 'Radar', 'Pie', 'Pyramid', 'Doughnut' or 'Funnel'. Default to 'Column'
| indicesChartType | Chart type for indices. Default to 'Spline'
| indices | Index or array of indices
| scope | Positions, Patterns or none
| width, height | Dimensions
| palettes | Array of colors

> `xAxis` and `series` accepts an axis name or array of axes names. If multiple axes are provided, BizDoc group data by the combined value.

Events

`explore()`

See [Explore](/v1/docs/explore)

## Accumulate Chart

```html
<bizdoc-cube-accum
    [cube]='cube'
    [xAxis]='xAxis'
    [filters]='filters'
    [chartType]='chartType'
    size="350px"
    [scope]='scope'
    (explore)='explore($event)'>
</bizdoc-cube-accum>
```

Properties

| Name | Usage |
| -- | --
| xAxis | Required. Primary axes name/s
| chartType | One of 'Pie', 'Doughnut', 'HalfDoughnut' or 'Funnel'. Default to 'Pie'
| scope | Positions, Patterns or none
| palettes | Array of colors

Events

`explore()`

See [Explore](./Cube#explore)
