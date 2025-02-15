BizDoc analysis _cube_.

DI [ICubeService](./ICubeService).

## Scopes

_Positions_, _Patterns_ or none.
Set Cube Scope property in bizdoc.json file.

```json
{
  "Mode": "Positions"
}
```

## Configuration

```json
"Cubes": [
  {
    "Axes": [
      {
        "DataType": "years",
        "Name": "year",
        "Title": "Year"
      },
      {
        "DataType": "quarters",
        "Name": "quarter",
        "Title": "Quarter"
      }
    ],
    "Views": [
      {
        "XAxis": [
          "year",
          "month"
        ],
        "Series": "balance",
        "Indices": "budget",
        "ChartType": "StackingColumn",
        "Name": "balance",
        "Title": "Balance"
      }
    ],
    "Indices": [
      {
        "Name": "budget",
        "Title": "Budget"
      }
    ],
    "Name": "myCube",
    "Title": "My cube"
  }]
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

## Mapping

```csharp
[CubeMapping(nameof(Year), nameof(Quarter), nameof(Month), nameof(Balance))]
public class Line {
  public DateTime Date { get; set; }
  [JsonIgnore, ListType(typeof(Years))]
  public short Year => (short)Date.Year;
  [JsonIgnore, ListType(typeof(Months))]
  public byte Month => (byte)Date.CubeMonth(); // extension method
  [JsonIgnore, ListType(typeof(Quarters))]
  public byte? Quarter => Date.Quarter(); // extension method

  [ListType(typeof(Balances)), ValueResolver(typeof(StateAxisResolver<Balance?>))]
  public Balance? Balance { get; set; }
  [Value, JsonIgnore]
  public decimal Total => Amount * Qty;
  public decimal Amount { get; set; }
  public decimal Qty { get; set; }
}
```

The `Value` attribute directs BizDoc which property holds the cube value. You can also set the `Currency`, `ExchangeRate` and `Percentage` attributes.

The `StateAxisResolver` above finds the Balance in the configuration file that matches the document _state_. Set the *Axis* attribute of state *Options*:

> `CubeMapping` axes should match the ordinal of the _Axes_ declared in configuration file.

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

## Explore

Declare a model for your 3rd party objects (PO, etc.).

```c#
public class PO {

}
```

Override the ExploreType() method in _cube_ object and return the model type if request matches the axes.

```csharp
public class MyCube : AnalysisBase, AnalysisBase.IBrowsable<PO> {
  private const byte BalanceAxisPosition = 4;
  public override ExploreType(params string[] axes) {
      if (axes.ElementAt(BalanceAxisPosition).
      Equals(Balance.PO.ToString())
        return typeof(PO);
      return base.ExploreType();
  }
}
```

Then, implement the AnalysisBase.IBrowsable&lt;T&gt; QueryAsync() on the _cube_ object to populate the 3rd party data.

```csharp
public class MyCube : AnalysisBase, AnalysisBase.IBrowsable<PO> {
  public override async Task<IEnumerable<PO>> QueryAsync(params Axis[][] axes) {
    ...
  }
}
```

The QueryAsync implementation should be able to handle different Axis kinds, including range, arrays and patterns.
Use the [CubeService.FormatAxesPhrase()](./CubeService#Format-Axis) method of to build an SQL phrase that supports these patterns.

## Patterns

A cube may declare _patterns_. Each _pattern_ represents a set of axes values which can be assigned permissions to one or more _user roles_ and _rules_.

Use patterns to restrict access to cube data.
For example, to restrict view to years 20` for companies 201 and 202 and regions 11 through 99 to system role, add the following configuration:

```json
    "Patterns": [
      {
        "Axes": {
          "year": "20*",
          "company": [201, 202],
          "region": "11-99"
        },
        "Roles": [
          "System"
        ],
        "Name": "y2",
        "Title": "20`"
      }
    ]
```

Mask value accepts a dot (.) for a single character, asterisk (*) for more than one character and hashtag (#) for replacing an individual character with a character at the same position in a previously selected combination.
Hashtags patterns enable drilling up from a base combination.

In addition to roles, a pattern can be set a programmatic _rule_ expression. See [Rules](./Configuration-Rules) section on how to add an expression.

The built-in CubePatternUsage report uses patterns to selectively show data relevant to the user.

You can test if the user has privileges to a certain set of axes using the Authorize() method of the `CubeService` service.

By default, the cube CanView() method uses patterns to restrict access to cube data.

Patterns can be modified using the designated administration utility or by manually editing the configuration file.

## API

Angular:

```ts
@Injectable()
export class MyService {
    constructor(private _cube: ICubeService) {}
}
```

```c#
public class MyClass {
    private readonly ICubeService _cubeService;
    public MyClass(ICubeService cubeService) {
        _cubeService = cubeService;
    }
    public Task<IDictionary> GetDepartments () => _cubeService.GetValuesAsync()
}
```

### Components

[components](./Analysis-Components)

### Authorize

### Database

| Table | Usage |
| -- | -- |
| Entries | Cube Axes mapping for a document
| Cube | Reflects document data from Entries table and data from 3rd party app
| Indices | Indices for cube

| Segments | Account segments code names (default implementation)
| Combinations | Account segments combinations (default implementation)

> As Cube and Indices tables grow significantly large, consider adding indexes to the axes you are using to filter requests.

### Axis structure

Handles.

Methods

| Name | Usage
| -- | --
| Contains(Axis) |
| Join(Axis) |
| Combine(params Axis[])
| FromValue(value) | Static
| FromRange(start, end) | Static
| FromArray(params value[]) | Static
| Negate()
| Unwrap(params chars[])
| Equals(Axis)
| IsInclusive
| IsEmpty

To create an axis expression of range 1-3, but not 2, use:

```c#
Axis.Combine(Axis.FromRange(1, 3), Axis.FromValue(2).Negate());
```
