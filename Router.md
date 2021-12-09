BizDoc exposes two routing services, `RouterImpl` and `PanesRouter`.

```ts
@Component({ })
export class AppComponent {
  constructor(private _router: RouterImpl) {}
  open() {
    const cube = 'my-cube',
        view = 'view1';
    this._router.navigate(['cube', cube, 'v', view], {
        state: {}
    })
  }
}
```

### PanesRouter

```ts
@Component({ })
export class AppComponent {
  constructor(private _router: PanesRouter) {}
  open() {
    this._router.navigate(AppComponent, {
      policy: OpenPolicy.Tab
    })
  }
}
```

## State

* State data
* Path parameters
* Query parameters

#### PaneRef

Properties

| Name | Usage
| -- | --
| data | Snapshot
| params | Snapshot
| queryParams | Snapshot

Events

`resize`

`dataChange`

`paramsChange`

`queryParamsChange`
