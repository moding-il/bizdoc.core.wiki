Workflow actions.

Options.

```json
{
  "Actions": [{
    "Name": "myAction",
    "Options": {
    }
  }]
}
``` 

## Actions

### Approve

Forward w/f.

### Reject

Ends w/f and change document state.

### Reroute

Restarts the w/f from beginning.

#### Options

Set the `States` option to control the state in which documents may reside.

## Log

Actions are logged to document logs as `ActionTaken`.

```c#
foreach (var log in _documentContext.Document.Log.OfType<ActionTaken>())
{
  Debug.Write(log.ActionId);
}
```
