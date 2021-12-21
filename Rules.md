A _rule_ object inherits from `RuleBase`.

```csharp
public class ValueRule : RuleBase<decimal?>
{
    private readonly IDocumentContext _documentContext;
    public ValueRule(IDocumentContext documentContext) => _documentContext = documentContext;

    public override decimal? GetValue() => _documentContext.Document.Value;
}
```

The rule, then, can be used in configuration file _privileges_, diagram `If` node and _form_ _rules_.

```json
{
  "Type": "BizDoc.Configuration.Reports.CubeUsage",
  "Name": "usage",
  "Privileges": {
    "Rule": "valueRule > 1000",
  }
}
```
