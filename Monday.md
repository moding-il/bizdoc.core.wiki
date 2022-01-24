BizDoc extension for Monday enable interacting with BizDoc *components* embedded into Monday.com user interface:

# Setup

1. Install Nuget:

```bash
dotnet add package BizDoc.Core.Monday
```

2.  Create Monday app.

Add `me.read`, `users.read`, `teams.read` scopes. Set redirect uri to server.

> Use ngrok for development.

3. Configure service in startup.cs

```c#
  builder.Services.AddBizDoc(...).
    AddMonday(options => {
        options.ApiKey = "api-key-here"; 
        options.BoardId = (context) => ...;
        options.GroupId = (context) => ...;
        options.ClientId = "client-id-here";
        options.ClientSecret = "client-secret-here";    
      }).
      UseIdentityProvider();
  ...
  app.UseBizDoc().
    UseMonday();
```

Replace the client-id, client-secret and api-key above with those of your Monday app.

> If you wish to implement a custom Identity Provider, replace the UseIdentityProvider() with AddBizDoc().UseIdentityProvider<MyProvider>() and implement your provider as MyProvider.

4. Utilize `MondayService` service to create an Item in Monday.

```c#
public class MyForm : FormBase<MyFormModel> {
  private readonly MondayService _service;
  private readonly IDocumentContext _context;
  public MyForm(MondayService service, IDocumentContext context) {
    _service = service;
    _context = context;
  }
  public override Task CreateAsync(MyFormModel model) {
    _service.CreateItemAsync(_context.Document.Id, model.Subject);
  }
}
```

Call ChangeItemStauseAsync() and UpdateItemAsync() to to change state or add an update.
