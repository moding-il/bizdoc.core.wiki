## Sum

Show active axis totals, previous and following. 

```html
<bizdoc-cube-sum
    xAxis="month" 
    parentAxis="year"
    [filters]='filters' 
    [scope]='scope' 
    [indices]='indices'
    (explore)='explore($event)'>
</bizdoc-cube-sum>
```
```ts
@Component()
export class PivotComponent implements OnInit {
    filters: AxesMap;
    ngOnInit() { 
        const today = new Date();
        this.filters = {
            year: today.getFullYear(),
            month: 'M' + ('0' + today.getMonth()).slice(-2))
        };
    }
}
```

Properties

| Name | Usage
| -- | --
| cube | Cube name
| primaryAxis | Required. Axis name
| parentAxis | Level above primary axis 
| periodPolicy | Strict or Fish. Default to Fish
| indices | 
| filters | Axes map
| scope | 

> Period policy 'Strict', 'Fish'.

## Parallel Sparkline

Show mini charts side-by-side.

```html
<bizdoc-cube-parallel 
    [filters]='filters'
    [chartType]='chartType'
    [xAxis]='xAxis'
    [series]='series'
    [scope]='scope'
    [indices]='indices'
    size="150px"
    (explore)='explore($event)'>
</bizdoc-cube-parallel>
```
```ts
@Component()
export class AppComponent {
    filters: AxesMap = { year: new Date().getFullYear() };
    readonly series = 'quarter';
    readonly xAxis = 'costCenter';
}
```

Properties

| Name | Usage
| -- | --
| cube | Cube name
| series | Required. Axis name
| xAxis | Required. Axis name
| chartType | One of Pie, Area, Line or Column. Default to Pie
| filters | Axes map
| indices | 
| scope | 
| size

Events

`explore()`

## Grid

```html
<bizdoc-cube-grid
    [cube]='cube'
    [xAxis]='xAxis' 
    [series]='series' 
    [indices]='indices' 
    [filters]='axes'
    [scope]='scope'
    (explore)='explore($event)'
    [(loading)]='loading'>
</bizdoc-cube-grid>
```

Properties

| Name | Usage
| -- | --
| xAxis | Columns axis name
| series | Rows axis name
| filters | Axis map
| indices |
| scope | 

Events

`explore()`

`loading()`

## Pivot

```html
<bizdoc-cube-pivot
    [xAxis]='xAxis'
    [series]='series'
    [filters]='axes'
    (explore)='explore($event)'>
</bizdoc-cube-pivot>
```

```ts
@Component()
export class PivotComponent {
    readonly xAxis = ['year', 'quarter', 'month'];
    readonly series = ['company', 'region', 'department'];
    filters: AxesMap;
    explore(evt: AxisClickEvent) { }
}
```
Pivot can be viewed in one of two ways: grid or chart. To show  data as chart, set the `chartType` property.

```ts
@Component()
export class PivotComponent {
    readonly xAxis = ['year', 'quarter', 'month'];
    readonly series = ['company', 'region', 'department'];
    filters: AxesMap;
    readonly chartType: ChartType = 'Bar';
    explore(evt: AxisClickEvent) { }
}
```

Properties

| Name | Usage
| -- | --
| cube | Cube name. Default to first cube
| xAxis | Required. Columns axes names
| series | Required. Rows axes names
| indices | 
| filters | Axes map
| chartType | One of 'Line', 'Column', 'Area', 'Bar' or none
| width, height | Dimentions

Events

#### `explore()`

Returns `AxisClickEvent`

See [Explore](/v1/docs/explore)

#### `loading()`

Returns a boolean value

```html
<bizdoc-cube-pivot
    [xAxis]='xAxis'
    [series]='series'
    [(loading)]='loading'>
</bizdoc-cube-pivot>
```

```ts
@Component()
export class PivotComponent {
    loading: boolean;
    readonly xAxis = ['year', 'quarter', 'month'];
    readonly series = ['company', 'region', 'department'];
}
```

## Chart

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
| indices | 
| chartType | One of 'Line', 'Column', 'Area', 'Bar', 'StackingColumn', 'StackingArea', 'StackingBar', 'StepLine', 'StepArea', 'SplineArea', 'Scatter', 'Spline', 'StackingColumn100', 'StackingBar100', 'StackingArea100', 'Bubble', 'Pareto', 'Polar', 'Radar', 'Pie', 'Pyramid', 'Doughnut' or 'Funnel'. Default to 'Column'
| indicesChartType | Chart type for indices. Defualt to 'Spline'
| scope | 
| width, height | Dimentions

> `xAxis` and `series` accepts an axis name or array of axes names. If multiple axes are provided, BizDoc group data by the combined value.

Events

`explore()`

See [Explore](/v1/docs/explore)

## Matrix

```html
<bizdoc-cube-matrix
    [cube]='cube'
    [xAxis]='xAxis' 
    [series]='series'
    [indices]='indices' 
    [sum]='sum' 
    [filters]='axes'
    [scope]='scope'
    (explore)='explore($event)'
    [(loading)]='loading'>
</bizdoc-cube-matrix>
```

Properties

| Name | Usage
| -- | --
| xAxis | Columns axis name
| series | Rows axis name
| filters | Axes map
| sum | Summary or array of summary settings
| indices | {{variable.indices}}
| scope | {{variable.scope}}

Sum
```ts
@Component()
export class AppComponent {
  readonly sum = { 
    title: 'YTD',
    axis: 'xAxis',
    value: 'M03'
  } as SumSettings;
}
```
| Name | Usage
| -- | --
| value | Axis value to sum
| axis | Required. 'xAxis' or 'series'
| calculate | 'month', 'quarter', 'year' or a function
| accumulate | Set to false to disable totals
| format | One of 'currency', 'number' or 'percent'
| precision | Angular digits info expression
| title | Required. Title

### Calculate Function

```ts
@Component()
export class AppComponent {
  private _avg(key: string, data: { [series: string]: { [xAxis: string]: number; }) : number {
    const series = data[key];
    const total = Object.keys(series).sum(key => 
        series[key] || 0);
    return total / Object.keys(series).length;
  }
  readonly sum = [{ 
    title: 'Avg.',
    axis: 'xAxis',
    calculate: this._avg;
  }] as SumSettings[];
}
```

Events

`explore()`

Accepts `AxisClickEvent`

`loading()`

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

| Name | Usage 
| -- | --
| chartType | One of 'Pie', 'Doughnut', 'HalfDoughnut' or 'Funnel'. Default to 'Pie'
| scope | {{variable.scope}}

Events

`explore()`

See [Explore](/v1/docs/explore)

## Spreadsheet

## Records

```html
<bizdoc-cube-spreadsheet
    [xAxis]='columns'
    [filters]='axes'
    (explore)='explore($event)'>
</bizdoc-cube-spreadsheet>
```

```ts
@Component()
export class AppComponent {
    readonly columns = ['company', 'region', 'department'];
    filters: AxesMap;
    explore(evt: AxisClickEvent) { }
}
```
## Cross-Axes

```html
<bizdoc-cube-spreadsheet
    [xAxis]='xAxis'
    [series]='series'
    [filters]='axes'
    (explore)='explore($event)'>
</bizdoc-cube-spreadsheet>
```

```ts
@Component()
export class AppComponent {
    readonly xAxis = 'year';
    readonly series = ['company', 'region'];
    filters: AxesMap;
    explore(evt: AxisClickEvent) { }
}
```
Properties

| Name | Usage
| -- | --
| cube | Cube name. Default to first cube
| xAxis | Required. Columns axes name/s
| series | Rows axes name/s
| indices | 
| filters | Axes map
| width, height | Dimentions
| scope | 

Events

`explore()`

See [Explore](/v1/docs/explore)