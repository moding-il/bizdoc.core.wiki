Methods

| Name | Usage
| -- | --
| Document Document |
| Recipient? Recipient |
| Form Configuration |
| [IWorkflowInstance](./IWorkflowInstance) GetWorkflow() |
| DateTimeOffset Time |
| CanViewAsync() |
| T GetInstance\<T>() where T : IForm |
| T GetModel\<T>() |
| SetModel\<T>(T obj) |
| T GetOriginalModel\<T>() |
| GetExtraDataAsync\<T>() |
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
