A _policy_ is a means to manage programmable parameters via Architecture admin tool, and retrieve the settings by code.

```c#
[Policy(Name = "my-policy")]
public class MyPolicy : PolicyBase {
  [Designer, Display(Name = "My check")]
  public bool MyCheck { get; set; } 
}
```

Programmer can use property annotations to control layout like the example above.

To access the settings programmatically, inject _ComponentInitializer_.

```c#
public class MyClass {
  public MyClass(ComponentInitializer initializer) {
    var policy = initializer.GetInstance<MyPolicy>();
  }
}
```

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

