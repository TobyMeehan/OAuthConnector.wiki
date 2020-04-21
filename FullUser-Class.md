**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.User`](https://github.com/TobyMeehan/OAuthConnector/wiki/User-Class)

> Class representing a full user; with roles, transactions and balance.

```cs
public class FullUser : User
```

## Properties

- ### Roles ([`IReadOnlyList<Role>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Role-Class))
> The user's roles.
```cs
public IReadOnlyList<Role> Roles { get; }
```

- ### Transactions ([`IReadOnlyList<Transaction>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Transaction-Class))
> The user's transactions.
```cs
public IReadOnlyList<Transaction> Transactions { get; }
```

- ### Balance (`int`)
> The user's balance.
```cs
public int Balance { get; private set; }
```

## Methods

- ### TrySendTransactionAsync(string, int) (`Task<bool>`)
> Attempts to send a transaction to the user. Returns whether the transaction was successful.
```cs
public override async Task<bool> TrySendTransactionAsync(string description, int amount)
```

This method overrides the default one provided by [`User`](https://github.com/TobyMeehan/OAuthConnector/wiki/User-Class), because `FullUser` defines `Balance`, which will be affected by a successful transaction. If this method is called on a `FullUser` instance, the balance will be automatically adjusted by the amount specified.