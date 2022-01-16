Configure one or more BizDoc extensions in startup.cs to feature your app.

| Method | Usage | Package
| -- | -- | --
| AddAspIdentity | User authentication | BizDoc.Core.AspIdentity
| AddOkta | Okta authentication | BizDoc.Core.Okta
| AddOffice | 365 | BizDoc.Core.Office365
| AddDirectoryServices | | BizDoc.Core.DirectoryServices
| AddEscalate | Escalate roles
| AddSummaryMail | Send email
| AddMailExecuteGraph | Microsoft Exchange | BizDoc.Core.Exchange
| AddMailExecutePOP3
| AddMailExecuteIMAP
| AddDbContext | Complementary EF context. See [Database](./Core-Database)
| AddSwagger | Swagger | BizDoc.Core.Swagger
| AddSlack | Slack push | BizDoc.Core.Slack
| AddTeams | Microsoft teams push | BizDoc.Core.Teams
| AddExchangeRate | Currency exchange rate from [data.fixer.io](http://data.fixer.io)
| UseSqlServer | Microsoft Sql Server storage
| UseOracle | Oracle storage | BizDoc.Core.Oracle
| UseDatabaseFileStore
| UseFileSystemFileStore
| UseComputerVision | Ocr reader, see [computer-vision](https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/) | BizDoc.Invy
| UseAbbyy | Ocr reader | BizDoc.Invy
