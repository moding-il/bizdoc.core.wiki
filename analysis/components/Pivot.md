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
| indices | Index or array of indices
| scope | Positions, Patterns or none
| filters | Axes map
| chartType | One of 'Line', 'Column', 'Area', 'Bar' or none
| width, height | Dimensions
| palettes | Array of colors

Events

`explore()`

Returns `AxisClickEvent`

See [Explore](/v1/docs/explore)

`loading()`

Returns a boolean value.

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
