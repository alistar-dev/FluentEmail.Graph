# FluentEmail.Graph

> ⚠️ v5 is now using [jcamp-code/FluentEmail](https://github.com/jcamp-code/FluentEmail) instead of the abandoned [lukencode/FluentEmail](https://github.com/lukencode/FluentEmail)

Sender for [FluentEmail](https://github.com/jcamp-code/FluentEmail) that
uses [Microsoft Graph API](https://docs.microsoft.com/en-us/graph/api/resources/mail-api-overview?view=graph-rest-1.0).

![Nuget](https://img.shields.io/nuget/v/FluentEmail.Graph)

[![CI](https://github.com/alistar-dev/FluentEmail.Graph/actions/workflows/ci.yml/badge.svg)](https://github.com/ESC-BV/FluentEmail.Graph/actions/workflows/ci.yml)
[![Publish](https://github.com/alistar-dev/FluentEmail.Graph/actions/workflows/publish.yml/badge.svg)](https://github.com/ESC-BV/FluentEmail.Graph/actions/workflows/publish.yml)

## Usage

Call one of the `AddGraphSender` extension methods.

```csharp
var graphSenderOptions = this.Configuration
    .GetSection("GraphSenderOptions")
    .Get<GraphSenderOptions>();
services.AddFluentEmail("alias@test.com")
    .AddRazorRenderer()
    .AddGraphSender(graphSenderOptions);
```

Example config in `appsettings.json`

```json
{
  "GraphSenderOptions": {
    "TenantId": "your tenant id",
    "ClientId": "your app id",
    "Secret": "your secret here"
  }
}
```

## v5

Changed from using the abandoned [lukencode/FluentEmail](https://github.com/lukencode/FluentEmail) to better maintained [jcamp-code/FluentEmail](https://github.com/jcamp-code/FluentEmail).

Moved from .NET Standard 2.0 to .NET 10.0 (jcamp-code/FluentEmail is .NET 8.0)

## v2

The original version only used
the [user: sendMail](https://docs.microsoft.com/en-us/graph/api/user-sendmail?view=graph-rest-1.0&tabs=http) Graph API
endpoint. This could not handle attachments over 3MB.

Starting with v2, if you have included any attachments, the implementation will switch to the following:

- A [draft message](https://docs.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0&tabs=http) is
  created
- Attachments are added
  using [attachment: createUploadSession](https://docs.microsoft.com/en-us/graph/api/attachment-createuploadsession?view=graph-rest-1.0&tabs=http)
- The mail is sent
  using [message: send](https://docs.microsoft.com/en-us/graph/api/message-send?view=graph-rest-1.0&tabs=http).

⚠️BREAKING: The `Mail.ReadWrite` permission is required when adding attachments.

[Microsoft Docs on using the Graph API to send large attachments](https://docs.microsoft.com/en-us/graph/outlook-large-attachments?tabs=csharp)

⚠️REMOVED: Unfortunately, the Microsoft Graph API `Send` method does not have a `SaveSentItems` argument like
the `SendMail` method
that was previously used. The `SaveSentItems` option has been removed and there is no way to disable this anymore. (
See [Link 1](https://docs.microsoft.com/en-us/answers/questions/337574/graph-sdk-i-want-to-send-the-saved-draft-mail-but.html)
, [Link 2](https://docs.microsoft.com/en-us/graph/api/message-send?view=graph-rest-1.0&tabs=http),
and [Link 3](https://github.com/microsoftgraph/msgraph-sdk-dotnet/issues/743)).

Uploading attachments to a draft message was contributed by [@huntmj01](https://github.com/huntmj01).

## Graph API Permissions

The `Mail.Send` permission must be granted.

Adding attachments? Then the `Mail.ReadWrite` permissions is also required.

## Release

Create a GitHub release with a new tag on the `main` branch. The
[publish workflow](https://github.com/alistar-dev/FluentEmail.Graph/actions/workflows/publish.yml)
will run automatically and push the package to GitHub Packages and nuget.org.

The workflow can also be started manually when needed.

## Testing

Run `dotnet test` with the .NET 10 SDK or later. Tests use MSTest and Microsoft Testing Platform.
