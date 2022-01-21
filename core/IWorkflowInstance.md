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

## Workflow Info

Properties

| Name | Usage
| -- | --
| Nodes
| Connectors
| Recipients
| Log

The elements of the workflow info has an Estimate property indicating the element is a future route.
