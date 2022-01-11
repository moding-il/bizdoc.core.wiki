Methods

| Name | Usage
| -- | --
| CreateAsync\<TModel>(string form, TModel model) |
| \<IDocumentContext> CreateAsync\<TModel>(string form, TModel model, IEnumerable\<IFormFile> files) |
| \<IDocumentContext> CreateAsync\<TModel>(string form, TModel model, int parent) |
| IDocumentContext GetInstance(Recipient recipient) |
| IDocumentContext GetInstance(Document document) |
| UpdateAsync(IDocumentContext context) |
| \<IDocumentContext> CopyAsync(Document document) |
| \<IDocumentContext> CopyAsync(Document document, int parentId) |
| DeleteAsync(IDocumentContext context) |
| SynchronizeMappingAsync() |

[IDocumentContext](./IDocumentContext)
