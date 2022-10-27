BizDoc [managed components](./Components) can be have custom designers, making it manageable from the [architecture](./) utility.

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

```c#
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

Inject `DesignerRef` to access the set of configuration.
 
Note the BizDoc selector has the name of the template defined in class.

In app.module, add component to BizDocModule.
