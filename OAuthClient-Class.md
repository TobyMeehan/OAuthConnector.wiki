**Namespace:** `OAuth`

> The OAuthClient class provides the primary interface between your application and the API. All functionality roots from the client.

```cs
public class OAuthClient
```

## Properties
- ### Application ([`Application`](https://github.com/TobyMeehan/OAuthConnector/wiki/Application-Class))
> The current registered application.
```cs
public Application Application { get; private set; }
```

- ### User ([`AuthenticatedUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/AuthenticatedUser-Class))
> The current authenticated user.
```cs
public AuthenticatedUser User { get; }
```

## Methods
- ### SignInAsync(string, int, [string]) (`Task`)
> Signs in the user using the PKCE OAuth extension, and obtains an access token for use with further requests to the API.
```cs
public async Task SignInAsync(string clientId, int port, string customSuccessFilePath = null)
```

This overload should be used to authenticate a user in a native application. 

The `customSuccessFilePath` parameter allows for a custom HTML file to be displayed once authentication has succeeded. This could be a huge, amazingly styled document, or simply contain some javascript to automatically close the tab.

- ### SignInAsync(string, string, string, string) (`Task`)
> Signs in the user using the traditional authorization code grant with a client secret. This method should only be used with server apps and requires an already obtained auth code.
```cs
public async Task SignInAsync(string clientId, string redirectUri, string secret, string authCode)
```

- ### SignOut
> Signs out the current signed in user.
```cs
public void SignOut()
```

- ### GetSignedInUserAsync() ([`Task<FullUser>`](https://github.com/TobyMeehan/OAuthConnector/wiki/FullUser-Class))
> Gets the full information on the current signed in user.
```cs
public async Task<FullUser> GetSignedInUserAsync()
```

Where the `OAuthClient.User` property can be used to access basic user information (ID and username), this method supplies a [`FullUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/FullUser-Class) object, which contains the user's balance, roles and transaction history.