```c#
[Table("Accounts")]
public class Account
{
    public string Id { get; set; }
    public string Name { get; set; }
}

public class MyDb : DbContext {
    public DbSet<Account> Accounts { get; set; }
}
```

```c#
/// <summary>
/// Accounts data source
/// <summary>
public class Accounts : TypeBase<string>
{
    private readonly MyDb _store;

    public Accounts(MyDb customStore) => _store = customStore;

    public override Task<Dictionary<string, string>> GetValuesAsync(Void args) =>
        _store.Accounts.ToDictionaryAsync(a => a.Id, a => a.Name);
}
```

```json
{"Types": [
  {
    "Name": "accounts",
    "Type": "Accounts",
    "Assignable": true
  }
]
}
```

Type can be associated with a data model property by setting the property `ListType` attribute.

```csharp
[ListType(typeof(Accounts))]
public string AccountId {get; set }
```

## Configure

### Built-in types

#### Months

#### Quarters

#### Years

```json
```

#### SqlDataSource

```json
{"Types": [
  {
    "Name": "products",
    "Type": "BizDoc.Configuration.Types.SqlDataSource",
    "Options":{
      "ConnectionString": "<connection name here>",
      "CommandText": "SELECT Id, Name FROM Products"
    }
  }
]
}
```

#### ConfigurationDataSource

```json
{
  "Types":[{
    "Type": "BizDoc.Configuration.Types.ConfigurationDataSource",
    "Name": "types",
    "Options": {
      "Items": {
          "Type1": "Type 1",
          "Type2": "Type 2"
      }
    }
  }]
}
```
