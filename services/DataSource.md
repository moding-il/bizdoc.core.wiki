### C#

Inject `BizDoc.Core.Data.DataSourceService`.

```c#
[ApiController]
public class MyController {
    private readonly DataSourceService _datasource;
    public MyController(DataSourceService datasource) {
        _datasource = datasource;
    }
}

```

Methods

| Name | Usage
| -- | --
| GetValuesAsync()
| GetValueAsync()

GetValuesAsync overloads:

GetValuesAsync(type)
GetValuesAsync\<TArgs>(type, TArgs)
GetValuesAsync\<TArgs>(type, TArgs, SecurityScope)
GetValuesAsync\<TArgs>(type, TArgs, SecurityScope, AxesMap)


