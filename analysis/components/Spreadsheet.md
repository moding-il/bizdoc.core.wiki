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
| filters | Axes map
| indices | Index or array of indices
| scope | Positions, Patterns or none
| width, height | Dimensions

Events

`explore()`

See [Explore](/v1/docs/explore)
