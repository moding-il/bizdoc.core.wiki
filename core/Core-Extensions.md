Configure one or more BizDoc extensions in startup.cs to feature your app.

| Method | Usage | Package
| -- | -- | --
| AddFormIdentity | User authentication | BizDoc.Core.AspIdentity
| AddOkta | [Okta](https://www.okta.com/) authentication | BizDoc.Core.Okta
| AddGSuite | [G-Suite](https://workspace.google.com/) | BizDoc.Core.G-Suite
| AddAuth0 | [Auth0](https://auth0.com/) | BizDoc.Core.OAuth0
| AddDirectoryServices | | BizDoc.Core.DirectoryServices
| AddEscalate | Escalate roles
| AddNudge | Nudge pending recipients.
| AddSummaryMail | Send email of pending documents, chats, and notifications
| AddMailExecuteGraph | Microsoft Exchange | BizDoc.Core.Exchange
| AddMailExecutePOP3
| AddMailExecuteIMAP
| UseGmailFeedback | | BizDoc.Core.G-Suite
| AddDbContext | Complementary EF context. See [Database](./Core-Database)
| AddSwagger | Swagger | BizDoc.Core.Swagger
| AddSlack | Slack push | BizDoc.Social.Slack
| AddTeams | Microsoft teams push | BizDoc.Social.Teams
| AddExchangeRate | Currency exchange rate from [data.fixer.io](http://data.fixer.io)
| AddSurvey | see [Nuget](https://www.nuget.org/packages/BizDoc.Survey)
| UseSqlServer | Microsoft Sql Server storage
| UseOracle | Oracle storage | BizDoc.Storage.Oracle
| UsePostgres | Postgres storage | BizDoc.Storage.Postgres
| UseDatabaseFileStore | Save attachments in database.
| UseFileSystemFileStore | Save attachments as OS files.
| UseDatabaseProfileManager | see [IProfileManager](./IProfileManager.md)
| UseFileSystemProfileManager | default
| AddDbContext&lt;T&gt;
