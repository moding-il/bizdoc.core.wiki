## Objects

| Table | Usage |
| -- | -- |
| Documents | Document header and data model
| Recipients | Document recipients
| Events | Events of documents
| Locations | Document geo data
| Attachments | Document attachments (Using BizDocService.UseDatabaseFileStore)
| Comments | Comments of documents
| Entries | Cube Axes mapping of a document
| Log | Document log. May be one of ActionTaken, Submit, Escalate, ModelChange, Downloaded, or StateChange. Log models can be found in BizDoc.Core.Data.Models.Log namespace.
| Cube | Reflects document data from Entries table and data from 3rd party app
| Indices | Indices for cube
| Segments | Account segments code names (default implementation)
| Combinations | Account segments combinations (default implementation)
| Chats | Conversations (when applicable)
| Devices | (Internal, registry of user devices)
| Sequences | (Internal, unique form sequence)

## Low-Level Access

`ExecuteReaderAsync()`, `ExecuteScalarAsync()` and `ExecuteAsync`.