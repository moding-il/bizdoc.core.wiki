Workflow actions.

Options.

```json
{
  "Actions": [{
    "Name": "Reroute",
    "Options": {
      "Roles": ["directManager"]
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

Restarts the w/f from beginning. Open to all pending recipients.

#### Options

Set the `States` option to control the state in which documents may reside.

Set `Roles` to acting roles.

## Log

Actions are logged to document logs as `ActionTaken`.

```c#
foreach (var log in _documentContext.Document.Log.OfType<ActionTaken>())
{
  Debug.Write(log.ActionId);
}
```
