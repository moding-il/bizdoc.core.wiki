_Guides_ are maintained in bizdoc.json configuration.

```json
"Guides": [
  {
    "Name": "myPurchaseGuide",
    "Title": "Purchase",
    "Steps": [
      {
        "Content": "Purchase form help!"
      },
      {
        "Selector": "[data-help=type]",
        "Content": "Type help!",
        "Position": "End"
      }
    ]
  }
]
```

You can set a guide to a form, report, utility, widget or cube view.

```json
"Forms": [
  {
    "Name": "purchase",
    "Title": "Purchase",
    "Guide": "myPurchaseGuide"
  }
]
```

You can set a guide at runtime using `FormRef`, `ReportRef`, `WidgetRef` or `UtilityRef`. For example, a form may provide different guide for line view and header view, or a different guide per user role.

```ts
import {} from '@bizdoc/core';
export class MyFormComponent implements FormComponent<MyModel> {
    constructor(private _formRef: FormRef) {}
    onBind(data: DocumentModel<MyForm>) {
        this._formRef.guide = 'myGuide';
    }
} 
```
