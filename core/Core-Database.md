Access database context as DI service.

```c#
using BizDoc.Core.Data;
public class MyClass {
    private readonly Store _store;
    public MyClass(Store store) {
        _store = store;
    }
    private void MyMethod() {
        var docs = _store.Documents.Where(d=> d.Issued >= DateTime.UtcNow.AddMonth(-1));
        ...
    }
}
```

## Objects

| Table | Usage |
| -- | -- |
| Documents | Document header and data model
| Recipients | Document recipients
| Events | Events of documents
| Locations | Document geo data
| Attachments | Document attachments (Using BizDocService.UseDatabaseFileStore)
| Comments | Comments of documents
| Entries | Cube Axes mapping for a document
| Log | Document log. May be one of ActionTaken, Submit, Escalate, ModelChange, Downloaded, CheckOut, CheckIn, or StateChange. Log models can be found in BizDoc.Core.Data.Models.Log namespace.
| Cube | Reflects document data from Entries table and data from 3rd party app
| Indices | Indices for cube
| Segments | Account segments code names (default implementation)
| Combinations | Account segments combinations (default implementation)
| Chats | Conversations (when applicable)
| Notifications | One of Text, StateChanged, ...
| Devices | (Internal, registry of user devices)
| Sequences | (Internal, unique form sequence)

> Use `DocumentFactory` to manipulate documents and document -related data such as recipients and attachments.

## Low-Level Access

`ExecuteReaderAsync()`, `ExecuteScalarAsync()` and `ExecuteAsync`.
