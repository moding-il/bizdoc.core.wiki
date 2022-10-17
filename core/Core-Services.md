| Name |Usage | Namespace
| --- | --- | ---
| [IHttpContext](./IHttpContext) | Current user identity and geo position | BizDoc.Core.Http
| [ICurrencyExchange](./ICurrencyExchange) | Currency exchange
| [IDocumentContext](./IDocumentContext) | Currently handled document | BizDoc.Core.Data
| [IWorkflowInstance](./IWorkflowInstance) | Start and resume document workflow | BizDoc.Core.Workflow
| IWorkflowContext | Currently running workflow context | BizDoc.Core.Workflow
| [ICubeService](./ICubeService) | Query cube and currencies | BizDoc.Core.Data
| [IDataSourceService](./IDataSourceService) | Retrieve data source (Type object values) | BizDoc.Core.Data
| [IDocumentStorage](./IDocumentStorage) | DbContext to BizDoc database | BizDoc.Core.Data
| [IDocumentFactory](./IDocumentFactory) | Create, update and delete document | BizDoc.Core.Data
| [IProfileManager](./IProfileManager) | Access user profile | BizDoc.Core.Identity
| IIdentityManager | Retrieve user information | BizDoc.Core.Identity
| IEmailer | Deliver @ | BizDoc.Core.Messaging
| ISmser | Send SMS | BizDoc.Core.Messaging
| IOptions\<SystemOptions\> | Access configuration | BizDoc.Core.Configuration.Models
| INotificationManager | Send notification to a user | BizDoc.Core.Messaging
| IScheduledTasks | Enqueue delayed execution | BizDoc.Core.Tasks
| [ICallbackService](./ICallbackService) | Push message to client form.

> Note `IDocumentContext`, `IWorkflowInstance` and `IWorkflowContext` are only available within BizDoc context in managed objects.
