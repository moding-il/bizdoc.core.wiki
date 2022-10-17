Configure one or more BizDoc extensions in startup.cs to feature your app.

| Method | Usage | Package
| -- | -- | --
| AddAspIdentity | User authentication | BizDoc.Core.AspIdentity
| AddOkta | [Okta](https://www.okta.com/) authentication | BizDoc.Core.Okta
| AddGSuite | [G-Suite](https://workspace.google.com/) | BizDoc.Core.G-Suite
| AddOffice | 365 | BizDoc.Core.Office365
| AddAuth0 | [Auth0](https://auth0.com/) | BizDoc.Core.OAuth0
| AddDirectoryServices | | BizDoc.Core.DirectoryServices
| AddEscalate | Escalate roles
| AddNudget | Nudge pending recipients.
| AddSummaryMail | Send email of pending documents, chats, and notifications
| AddMailExecuteGraph | Microsoft Exchange | BizDoc.Core.Exchange
| AddMailExecutePOP3
| AddMailExecuteIMAP
| UseGmailFeedback | | BizDoc.Core.G-Suite
| AddDbContext | Complementary EF context. See [Database](./Core-Database)
| AddSwagger | Swagger | BizDoc.Core.Swagger
| AddSlack | Slack push | BizDoc.Core.Slack
| AddTeams | Microsoft teams push | BizDoc.Core.Teams
| AddExchangeRate | Currency exchange rate from [data.fixer.io](http://data.fixer.io)
| UseSqlServer | Microsoft Sql Server storage
| UseOracle | Oracle storage | BizDoc.Core.Oracle
| UseDatabaseFileStore | Save attachments in database.
| UseFileSystemFileStore | Save attachments as OS files.
| UseDatabseProfile | see [IProfileManager](./IProfileManager.md)
| UseComputerVision | Ocr reader, see [computer-vision](https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/) | BizDoc.Invy
| UseAbbyy | Ocr reader | BizDoc.Invy
