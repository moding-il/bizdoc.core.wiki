## Custom provider

Implement IIdentityProvider.

```csharp
using BizDoc.Core.Identity;
public class MyProvider:  IIdentityProvider {

}
```
in Program.cs.

```csharp
AddBizDoc(options => ..., configure =>
    configure.AddIdentityManager<MyProvider>());
```
