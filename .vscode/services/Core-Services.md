| Name |Usage | Namespace
| --- | --- | ---
| [IHttpContext](./IHttpContext) | Current user identity and geo position | BizDoc.Core
| [IDocumentContext](./IDocumentContext) | Currently handled document | BizDoc.Core.Data
| [IWorkflowInstance](./IWorkflowInstance) | Start and resume document workflow | BizDoc.Core.Workflow
| IWorkflowContext | Currently running workflow context | BizDoc.Core.Workflow
| [ICubeService](./ICubeService) | Query cube and currencies | BizDoc.Core.Data
| [IDataSourceService](./IDataSourceService) | Retrieve data source (Type object values) | BizDoc.Core.Data
| [IDocumentStorage](./IDocumentStorage) | DbContext to BizDoc database | BizDoc.Core.Data
| [IDocumentFactory](./IDocumentFactory) | Create, update and delete document | BizDoc.Core.Data
| [IProfileManager](./IProfileManager) | Access user profile | BizDoc.Core.Identity
| [IIdentityProvider](./IIdentityProvider) | Retrieve user information | BizDoc.Core.Identity
| IEmailer | Deliver @ | BizDoc.Core.Messaging
| ISmser | Send SMS | BizDoc.Core.Messaging
| IOptions\<SystemOptions\> | Access configuration for read | BizDoc.Core.Configuration.Models
| IConfigureOptions\<SystemOptions\> | Manipulate configuration | BizDoc.Core.Configuration.Models
| [INotificationManager](./INotificationManager) | Send notification to a user | BizDoc.Core.Messaging
| ITransactionScope | Enqueue delayed execution | BizDoc.Core
| [ICurrencyExchange](./ICurrencyExchange) | Currency exchange
| [ICallbackService](./ICallbackService) | Push message to client form.
| ITransactionScope | Persists delayed tasks | BizDoc.Core

> Note `IDocumentContext`, `IWorkflowInstance` and `IWorkflowContext` are only available within BizDoc context in managed objects.
