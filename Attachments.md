## Storage

`UseFileSystemFileStore()`, `UseDatabaseFileStore()` or `UseAzureFileStore()`.

## Inline

```html
<form [formGroup]=form>
    <bizdoc-file-upload multiple accept=".pdf" formControlName="license">
    </bizdoc-file-upload>
</form>
```

```ts
@Component(templateUrl: `my-component.component.html`)
export class MyComponent {
    readonly form = this._fb.group({
        license: this._fb.control(null)
    });
    constructor(private _fb: FormBuilder) {}
}
```

> Inline attachments are _private_.

## API

Properties

| Name | Usage
| -- | --
| multiple | Default. Boolean.
| accept | File extension, mime or global mime (image/*, etc.)

Attachment mode

| Value | Usage
| -- | --
| Public | Default.
| Private | Hidden from document header.
| CheckedOut |  
| CheckedIn |  

C#

```c#
public class MyBackend : FormBase<MyModel> {
    private readonly IDocumentContext _documentContext;
    public MyBackend(IDocumentContext documentContext) {
        _documentContext = documentContext;
    }
    public override Task UpdateAsync() {
        foreach(var attachment in _documentContext.Document.Attachments) {
            if(attachment.Mode.HasFlag(AttachmentMode.CheckedOut)) {
                ...
            }
        }
    }
}
public class MyModel {
    public int[] License { get; set; }
}
```

> Use `int` as property name for single attachment or a collection of `int` for multiple.

Angular

```ts
export class MyComponent implements FormComponent<MyModel> {
    onBind(data: DocumentModel<MyModel>) {
        data.attachments.filter(a=> (a.mode & AttachmentMode.CheckedOut) == AttachmentMode.CheckedOut).forEach( a=> ...);
    }
}
export interface MyModel {
 license: number[]
}
```

### Intercept upload in form

```c#
public class MyBackend : FormBase<MyModel> {
    public override Task UploadAsync(MyModel model, IFormFile file) {
        ...
    }
}
```
