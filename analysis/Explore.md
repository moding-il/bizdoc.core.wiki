Declare a model for your 3rd party objects (PO, etc.).


```c#
public class PO {

}
```

Override the ExploreType() method in _cube_ object and return the model type if request matches the axes.

```csharp
public class MyCube : CubeBase, CubeBase.IBrowsable<PO> {
  private const byte BalanceAxisPosition = 4;
  public override ExploreType(params string[] axes) {
      if (axes.ElementAt(BalanceAxisPosition).
      Equals(Balance.PO.ToString())
        return typeof(PO);
      return base.ExploreType();
  }
}
```

Then, implement the CubeBase.IBrowsable&lt;T&gt; QueryAsync() on the _cube_ object to populate the 3rd party data.

```csharp
public class MyCube : CubeBase, CubeBase.IBrowsable<PO> {
  public override async Task<IEnumerable<PO>> QueryAsync(params Axis[][] axes) {
    ...
  }
}
```

The QueryAsync implementation should be able to handle different Axis kinds, including range, arrays and patterns.
Use the CubeService.FormatAxisPhrase() method of to build an SQL phrase that supports these patterns.
