BizDoc [managed components](./Core-Components) can be have custom designers, making it manageable from the _architecture_ tool.

Choose one of two ways:

* Apply designer to specific component properties.
* Apply designer to the component type.

## Property Designer

```c#
public class MyCustomers: TypeBase {
  [Designer(), Display(Name = "Starting year", Description = "Filter customers by starting year")]
  public short? StartingYear { get; set; }
}
```

## Type Designer

```csharp
[Designer(Template = "app-customers-designer")]
public class MyCustomers: TypeBase {
  public short? StartingYear { get; set; }
  public short? EndingYear { get; set; }
}
```

In angular:

```ts
@Component({template: `Designer here!`})
@BizDoc({selector: 'app-customers-designer'})
export class CustomersDesignerComponent implements ElementDesignerComponent {
  mode: DesignMode;
  readonly form = new FormGroup({
    startingYear: 0,
    endingYear: 2024
  });
}
```

The _selector_ has the same name as the _template_ defined in class.

Inject `DesignerRef` to access the configuration set.

In app.module, add component to BizDocModule.
