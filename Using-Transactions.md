Applications cannot directly change a user's balance. Instead, they use transactions, which allow users to monitor changes to their balance, and see where their money is going. Balance is the preferred way to represent money, as it is a universal system which is available to all applications. This page covers using transactions with the connector.

### Reading Balance

Users' balance is exposed with the `Balance` property of the [`FullUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/FullUser-Class) class.

```cs
async Task Foo()
{
    var user = await OAuthClient.GetSignedInUserAsync();
    int balance = user.Balance;
}
```

### Sending Transactions

The [`User`](https://github.com/TobyMeehan/OAuthConnector/wiki/User-Class) class defines the `TrySendTransactionAsync` method, which sends a transaction to the user. Both [`FullUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/FullUser-Class) and [`AuthenticatedUser`](https://github.com/TobyMeehan/OAuthConnector/wiki/AuthenticatedUser-Class) inherit from `User`, so you can send a transaction from any user implementation. Since `FullUser` defines `Balance`, it overrides this method to adjust the balance by the specified amount if the transaction succeeds.

```cs
string description = "bar";
int amount = 420;
bool success = await user.TrySendTransactionAsync(description, amount);

if (success)
{
    Console.WriteLine($"Your new balance is {user.Balance}");
}
else
{
    Console.WriteLine("Transaction failed.");
}
```

### Transaction Description

The description of a transaction should not be anything too detailed. It is simply a further clarification for the user about where the transaction came from, for example a particular minigame or subsection of your application.