Methods

| Name | Usage
| -- | --
| SendAsync(text, identity): Task<int>
| SendAsync(text, documentId, identity): Task<int>
| SendAsync(text, documentId, recipientId, identity): Task<int>
| SendAsync<T>(T content, identity): Task<int>
| SendAsync<T>(T content, documentId, identity): Task<int>
| SendAsync<T>(T content, documentId, recipientId, identity): Task<int>
| UpdateAsync(text, notificationId)
| UpdateAsync<T>(T content, notificationId)
| DeleteAsync(notificationId)
| ScheduleAsync(text, identity)
| ScheduleAsync(text, documentId, identity)
| ScheduleAsync(text, documentId, recipientId, identity)
