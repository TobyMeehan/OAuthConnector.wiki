**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.User`](https://github.com/TobyMeehan/OAuthConnector/wiki/User-Class)

> Class representing a user that can be authenticated.

```cs
public class AuthenticatedUser : User
```

`AuthenticatedUser` is an implementation of [`User`](https://github.com/TobyMeehan/OAuthConnector/wiki/User-Class) with an attached authentication context.

## Properties

- ### IsSignedIn (`bool`)
> Whether a user is signed in.
```cs
public bool IsSignedIn { get; private set; }
```

- ### AccessToken (`string`)
> If the user is authenticated, gets the API access token for the connection between the user and this application.
```cs
public string AccessToken { get; private set; }
```

This property is for forward compatibility, in case of an update which allows an OAuth session to continue between sessions of your application. In this case, the access token would be persisted somehow, and then used to sign in again when the application starts up.