**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.EntityBase`](https://github.com/TobyMeehan/OAuthConnector/wiki/EntityBase-Class)

> Class representing a transaction.

```cs
public class Transaction : EntityBase
```

## Properties

- ### Sender (`string`)
> The name of the application which sent the transation.
```cs
public string Sender { get; private set; }
```

- ### Description (`string`)
> Extra detail about the transaction.
```cs
public string Description { get; private set; }
```

- ### Amount (`int`)
> The amount the transaction changed the user's balance.
```cs
public int Amount { get; private set; }
```