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
| indices | Index or array of indices
| scope | Positions, Patterns or none

Events

`explore()`

`loading()`
