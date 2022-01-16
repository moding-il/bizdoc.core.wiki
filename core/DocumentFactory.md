Methods

| Name | Usage
| -- | --
| IDocumentContext GetInstance(Recipient recipient) |
| IDocumentContext GetInstance(Document document) |
| CreateAsync\<TModel>(string form, TModel model) |
| \<IDocumentContext> CreateAsync\<TModel>(string form, TModel model, IEnumerable\<IFormFile> files) |
| \<IDocumentContext> CreateAsync\<TModel>(string form, TModel model, int parent) |
| UpdateAsync(IDocumentContext context) |
| \<IDocumentContext> CopyAsync(Document document) |
| \<IDocumentContext> CopyAsync(Document document, int parentId) |
| DeleteAsync(IDocumentContext context) |
| SynchronizeMappingAsync() | Recreate Entries and Cube tables, see [database](./Core-Database)

[IDocumentContext](./IDocumentContext)
