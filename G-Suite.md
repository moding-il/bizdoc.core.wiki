BizDoc G-Suite integration can be configured to handle authentication, email delivery and email feedback.

To integrate G-Suite, first add the following to startup.cs:

```c#
  services.AddBizDoc().
    AddGSuite(options => {
      o.ApplicationName = "your-app-name";
      o.ClientSecrets = "client_secret.json";
      // o.ApiKey = "...";
    });
...

  app.UseBizDoc().
    UseGSuite();
```

### Configure G-Suite

Create a project at Google API Console, enable Gmail API, create credentials.

Download credentials JSON file and place it in your project. Set the file properties Build Action to Content.
Provide the ApplicationName and the file name to ClientSecrets above.

## Email Delivery

To use GMail for outgoing emails, add:

```c#
    AddGSuite().
       UseEmailer();
```


## Email Feedback

To pull email reply, add the following:

```c#
    UseGSuite().
       UseGMailFeedback();
```


## Authentication

To use OAuth2 authentication, add the following:

```c#
  services.AddBizDoc().
    AddGSuite(...).
        AddAuthenticationRedirect();
...
  app.UseBizDoc().
    UseGSuite().
        UseAuthenticationRedirect().
        UseIdentityProvider();
```

> The `UseIdentityProvider` is optional here, and can be replaced with other implementation of IIdentityManager.
