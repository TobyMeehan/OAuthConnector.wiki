**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.EntityBase`](https://github.com/TobyMeehan/OAuthConnector/wiki/EntityBase-Class)

> Class representing a simple user.
```cs
public class User : EntityBase
```

The `User` class acts as a base class for the two implementations of a user; [`AuthenticatedUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/AuthenticatedUser-Class), and [`FullUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/FullUser-Class). 

## Properties

- ### Username (`string`)
> The username of the user.
```cs
public string Username { get; protected set; }
```

## Methods

- ### TrySendTransactionAsync(string, string) (`Task<bool>`)
> Attempts to send a transaction to the user. Returns whether the transaction was successful.
```cs
public virtual async Task<bool> TrySendTransactionAsync(string description, int amount)
```

- ### GetDownloadsAsync() ([`Task<IReadOnlyList<Download>>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Download-Class))
> Gets every download created by the user.
```cs
public async Task<IReadOnlyList<Download>> GetDownloadsAsync()
```

- ### GetDownloadAsync(string) ([`Task<Download>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Download-Class))
> Gets the download with the specified ID, provided the user is an author.
```cs
public async Task<Download> GetDownloadAsync(string id)
```