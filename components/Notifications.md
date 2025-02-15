Send a notification to user.

Backing server-side.

```cs
[Notification(Template = "app-my-message", Title = "My Message")]
public class MyMessage : NotificationBase<MyMessageModel> {
}

public record MyMessageModel {
    public string Text { get; set; }
}
```

Utilize [INotificationDispatcher](./INotificationDispatcher).

```cs
public class MyClass(INotificationDispatcher notificationDispatcher) {
    public async Task SendAsync() {
        await notificationDispatcher.SendAsymc(new MyMessageModel {
            Text = "Message!"
        }, "user-identity");
    }
}
```

Angular

```ts
import { InsightComponent, DocumentModel } from '@bizdoc/core';
@Component({ template: `{{message}}` })
@BizDoc({ name: 'app-my-message' })
export class AppComponent implements NotificationComponent<MyMessageModel> {
  message: string;
  onBind(model: MyMessageModel) {
     this.message = model.text;
  }
}
```
