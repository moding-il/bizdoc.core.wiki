Methods

| Name | Usage
| -- | --
| Diagram | Configuration
| StartAsync() |
| ResumeAsync(nodeId) |
| ResumeAsync(nodeId, action, args) |
| ResumeAsync\<TArgs>(nodeId, action, TArgs) |
| Reset() |
| Finish() |
| EscalateAsync(recipientId, userId) |
| EscalateAsync(recipientId, userId, note) |
| PositionInfo[] GetPositions() |
| string[] GetPositions(role) |
| GetPositions(role, key) |
| string[] GetActions(nodeId) |
| WorkflowInfo GetInfoAsync() |
| Notify(Recipient recipient) |
| Context | Access [IWorkflowContext](#IWorkflowContext)
## Workflow Info

Properties

| Name | Usage
| -- | --
| Nodes
| Connectors
| Recipients
| Log

The elements of the workflow info has an Estimate property indicating the element is a future route.

## IWorkflowContext

Context of the currently executing w/f.

| Name | Usage
| -- | --
| Jump() |
| Time
| Throw() | Raise an exception
| Resume()
| Pause()
| Note | Set a note in document log record of the executing action or node
| GetActionArgs<T>
| ExecutionMode | Trace, Info or Realtime