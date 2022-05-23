Service to access active document context.

```c#
public class Form {
  private readonly IDocumentContext _ctx;

  public Form(IDocumentContext ctx) {
    _ctx = ctx;
  }
  private bool Test() {
    return _ctx.GetModel<FormModel>().IsUrgent;
  }
}
```

## Methods

| Name | Usage
| -- | --
| Document Document |
| Recipient? Recipient |
| Form Configuration |
| [IWorkflowInstance](./IWorkflowInstance) GetWorkflow() |
| DateTimeOffset Time |
| CanViewAsync() |
| T GetInstance\<TForm>() where TForm : IForm |
| T GetModel\<TModel>() |
| SetModel\<TModel>(TModel obj) |
| T GetOriginalModel\<TModel>() |
| GetExtraDataAsync\<TExtra>() |
| GetExtraDataAsync() |
| ChangeStateAsync(string state) |
| ChangeStateAsync(string state, string nodeId) |
| UploadAsync(IEnumerable\<IFormFile>) |
| UploadAsync(IEnumerable\<IFormFile>, AttachmentMode) |
| DownloadAsync(name, time) |
| CheckInAsync(attachmentId, IFormFile) |
| CheckOutAsync(attachmentId) |
| DeleteFileAsync(fileId) |
| UpdateEventAsync(id) |
| GetAxes(string cube) | Array of Axis
| IsDirty | Readonly
| MarkAsDirty() |
