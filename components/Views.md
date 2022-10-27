## Matrix

```json
  "Views": [
    {
      "Template": "bizdoc-cube-matrix",
      "Type": "BizDoc.Configuration.Views.CubeMatrix",
      "Name": "cubeTable",
      "Title": "CubeTable",
      "ResourceType": "BizDoc.Core.Resources.Strings",
      "Options": {
        "xAxis": "quarter",
        "Series": "balance",
        "Filters": ["year"]
      }
    },
]
```

Options

| Name | Usage
| -- | --
| xAxis | Required. An axis name
| series | Required. An axis name
| filters | Array of axes user filter
| indices | Index name or indices names
| aggregate |
| sum | Calculated row / column

`sum`

## Parallel

View configuration:

```json
    {
      "Template": "bizdoc-parallel-view",
      "Type": "BizDoc.Configuration.Views.CubeParallel",
      "Name": "cube-parallel",
      "Title": "CubeParallel",
      "Options": {
        "xAxis": "quarter",
        "Indices": [
          "budget"
        ],
        "Series": "month",
        "aggregate": [
          "year",
          "month"
        ]
      }
    }
```

## Sum

```json
    {
      "Template": "bizdoc-cube-sum",
      "Type": "BizDoc.Configuration.Views.CubeSummary",
      "Name": "cubeSummary",
      "Title": "Summary",
      "ResourceType": "BizDoc.Core.Resources.Strings",
      "Options": {
        "xAxis": "month",
        "parentAxis": "year",
        "aggregate": [
          "quarter"
        ]
      }
    },
```

## Chart

Analytics chart based on common document axes.

```json
    {
      "Template": "bizdoc-chart-view",
      "Type": "BizDoc.Configuration.Views.CubeChart",
      "Name": "cubeChart",
      "Title": "CubeChart",
      "Options": {
        "xAxis": "quarter",
        "Indices": [
          "budget"
        ],
        "chartType": "StackingBar",
        "Series": [
          "month"
        ],
        "aggregate": [
          "year"
        ]
      }
    }
```

Options

| Name | Usage
| -- | --
| xAxis
| series
| aggregate
| chartType
| indices |

## Pivot

View configuration:

```json
    {
      "Template": "bizdoc-pivot-view",
      "Type": "BizDoc.Configuration.Views.CubePivot",
      "Name": "cube-pivot",
      "Title": "CubePivot",
      "Options": {
        "chartType": "Bar",
        "xAxis": [
          "quarter",
          "month"
        ],
        "series": ["company", "department"]
      }
    }
```

## Develop a view

Backing server-side.

```cs
[View(Template = "app-my-view", Title = "My View")]
public class MyView : ViewBase {
}
```

Angular

```ts
import { DocumentViewComponent, DocumentModel } from '@bizdoc/core';
@Component({ ... })
@BizDoc({ name: 'app-my-view' })
export class AppComponent implements DocumentViewComponent {
  onBind(model: DocumentModel<any>) {
     ...
  }
}
```

> Template name on both Angular side and server-side has to match.

### Options

bizdoc.json `Views`.

```json
  "Views": [
    {
      "Template": "app-my-view",
      "Type": "MyProject.MyView",
      "Name": "myView",
      "Title": "My View",
      "Options": {
      }
    }
]
```
