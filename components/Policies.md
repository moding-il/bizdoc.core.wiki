A _policy_ is a means to manage programmable parameters via Architecture admin tool, and retrieve the settings by code.

```c#
[Policy(Name = "my-policy")]
public class MyPolicy : PolicyBase {
  [Designer, Display(Name = "My check")]
  public bool MyCheck { get; set; } 
}
```

Programmer can use property annotations to control layout like the example above.

Alternatively, programmer may provide a custom Angular layout using the class Designer attribute.

```typescript
@BizDoc({ template: 'my-policy' })
@Component({ template: `<form>...
</form>`})
export class MyTemplateComponent implements PolicyComponent {
  readonly form = new FormControl({
    myCheck = new FormControl(false)
  });
}
```

To access the settings programmatically, inject the _SystemOptions_.

```c#
public class MyClass {
  public MyClass(IOptions<SystemOptions> options) {
    _options = options.Value;
    var policy = _options.GetPolicy<MyPolicy>();
  }
}
```
