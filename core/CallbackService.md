Forward server message to form component.

Use the Deliver method to forward message of any serializable type.

```c#
public class MyForm : FormBase<MyModel> {
    private readonly CallbackService _callback;
    public MyForm(CallbackService callback) {
        _callback = callback;
    }
    private void ForwardMessage(object obj) {
        _callback.Trigger(obj);
    }
}
```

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
