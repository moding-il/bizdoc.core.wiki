An attribute is an *implicit* mapping a known _data type_.

For example, user department can be mapped to departments, driven from company system.

# Custom

```csharp
[Attribute(DataType = typeof(Ages))]
public class Age: AttributeBase<byte?> {
    private readonly IDocumentContext _ctx;
    public override Task<byte?> GetValueAsync() {
        var profile = UserPrincipal.GetById(_ctx.Document.OwnerId);
        return profile.Age;
    }
}
```

Attributes can be managed from admin Architecture tool.
