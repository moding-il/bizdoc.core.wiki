Attribue is an *implict* mapping a known _data type_ to a document.
For example, user department can be mapped to departments, driven from company system.

Attribute can be set a data type from admin Architecture tool.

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

