## Scope

```json
{
    "Mode": "Patterns"
}
```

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
]
```

Properties

| Name | Usage
| -- | -- |
| Type | One of Chart, Pivot, Spreadsheet or Grid
| ChartType | One of Line, Column, Area, Bar, StackingColumn, StackingArea, StackingBar, StepLine, StepArea, SplineArea, Scatter, Spline, StackingColumn100, StackingBar100, StackingArea100, Bubble, Pareto, Polar, Radar, Pie, Pyramid, Doughnut or Funnel. Default to Column.

> Chart type can be set for Pivot or Chart.

## Axis

```ts
@Injectable()
export class MyService {
    constructor(private _cube: CubeService) {}
}
```

### Axis struct

Handles.

## Mapping

### Model Spreading

```c#
public class PurchaseModel {
    [CurrencyCode]
    string CurrencyCode { get; set; }
    string SiteId {get;set;}

    IEnumberable<Line> Lines { get ;set; }
    public class Line {
        public string DepartmentId { get; set; }
        public Date RequestDate { get; set; }
        public Date DueDate { get; set; }
        IEnumberable<Expense> Expenses { get ;set; }

        [CubeMapping(nameof(PurchaseModel.SiteId), nameof(DepartmentId), nameof(Quarter)]
        public class Expense {
            [JsonIgnore]
            public byte Quarter => ExpenseDate.Quarter();
            public Date ExpenseDate { get; set; }
        }
    }
}
```

```c#
public class PurchaseBackend : FormBase<PurchaseModel> {
    public override Task UpdateAsync(model: PurchaseModel, oldModel: PurchaseModel) {
        foreach(var line in model.Lines) {
            var expenses = new List<PurchaseModel.Line.Expense>();
            var date = line.RequestDate;
            do {
                expenses.Add(new PurchaseModel.Line.Expense { ExpenseDate = date });
                date.addMonth(1);
            } while(date < line.DueDate);
            line.expenses = expenses;
        }
    }
}
```

## Scopes

_Positions_, _Patterns_.

### Positions

### Patterns

### API

Angular:

```ts
@Injectable()
export class MyService {
    constructor(private _cube: CubeService) {}
}
```

```c#
public class MyClass {
    private readonly CubeService _cubeService;
    public MyClass(CubeService cubeService) {
        _cubeService = cubeService;
    }
    public Task<IDictionary> GetDepartments () => _cubeService.GetValuesAsync()
}
```

## Components

[components](./Analysis-Components)

## Authorize

## Patterns