Forward server message to form component.


```c#
public class MyForm : FormBase<MyModel> {
    private readonly ICallbackService _callback;
    public MyForm(ICallbackService callback) {
        _callback = callback;
    }
    private void ForwardMessage(object obj) {
        _callback.Trigger(obj);
    }
}
```

Use the Deliver method to forward message of any serializable type.

## Web app

listen to incoming messages.

```typescript
export class MyFormComponent implements FormComponent<any> {
    constructor(private _snackbar: MatSnackBar) {}
    onMessage(obj) {
        this._snackbar.open('!');
    }
}
```
