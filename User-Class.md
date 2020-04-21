**Namespace:** `OAuth.Models`

**Inherits:** `OAuth.Models.EntityBase`

> Class representing a simple user.
```cs
public class User : EntityBase
```

The `User` class acts as a base class for the two implementations of a user; `AuthenticatedUser`, and `FullUser`. 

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

- ### GetDownloadsAsync() (`Task<IReadOnlyList<Download>>`)
> Gets every download created by the user.
```cs
public async Task<IReadOnlyList<Download>> GetDownloadsAsync()
```

- ### GetDownloadAsync(string) (`Task<Download>`)
> Gets the download with the specified ID, provided the user is an author.
```cs
public async Task<Download> GetDownloadAsync(string id)
```