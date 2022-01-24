Methods

| Name | Usage
| -- | --
| IDocumentContext GetInstance(Recipient) |
| IDocumentContext GetInstance(Document) |
| CreateAsync\<TModel>(TModel) |
| \<IDocumentContext> CreateAsync\<TModel>(TModel, IEnumerable\<IFormFile>) |
| \<IDocumentContext> CreateAsync\<TModel>(TModel, parent) |
| UpdateAsync(IDocumentContext) |
| \<IDocumentContext> CopyAsync(Document) |
| \<IDocumentContext> CopyAsync(Document, int) |
| DeleteAsync(IDocumentContext) |
| SynchronizeMappingAsync() | Recreate Entries and Cube tables, see [database](./Core-Database)

[IDocumentContext](./IDocumentContext)

```c#
public class MyService {
    private readonly Store _store;
    private readonly Store _factory;
    public MyService(Store store, DocumentFactory factory) {
        _store = store;
        _factory = factory;
    }
    public async Task AccessAsync() {
        var document = await _store.GetDocumentAsync(1);
        var ctx = _factory.GetContext(document);
        ...
        await ctx.UpdateAsync();
    }
}
```

## Document chaining
