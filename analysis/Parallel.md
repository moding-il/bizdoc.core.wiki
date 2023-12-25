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
| indices | Index or array of indices
| scope | Positions, Patterns or none
| size | Dimensions

Events

`explore()`
