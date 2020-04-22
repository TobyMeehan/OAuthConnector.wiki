The scoreboard is a way of persisting user-specific data between sessions. This page covers the usage of the scoreboard, including when it should be used, and how to use the connector to make use of it.

The data you store in your scoreboard is entirely up to you. Its whole purpose is for your application and only that. Every application has a single scoreboard, which is divided into an unlimited number of objectives. Each user can have a single score in every objective. This score could be anything, for example a literal score in a minigame, or it could be a serialised string. If you want to represent money, I would recommend using the transactions system, which is specifically designed to handle numeric values for that purpose, but otherwise there are no limitations.

## Using the Connector

The scoreboard is accessible in the library through the [`Scoreboard`](https://github.com/TobyMeehan/OAuthConnector/wiki/Scoreboard-Class) class. Use [`Application.GetScoreboardAsync()`](https://github.com/TobyMeehan/OAuthConnector/wiki/Application-Class) to get the scoreboard for your application. The API allows you to set a score for the current signed in user, and create & delete objectives for your application.

```cs
async Task Foo()
{
    var scoreboard = await OAuthClient.Application.GetScoreboardAsync();
}
```

### Create an Objective

To create an objective, use the `CreateObjectiveAsync` method of [`Scoreboard`](https://github.com/TobyMeehan/OAuthConnector/wiki/Scoreboard-Class).

```cs
string name = "bar"; // name of the new objective
scoreboard.CreateObjectiveAsync(name);
```

### Delete an Objective

To delete an objective, use the `DeleteAsync` method of the [`Objective`](https://github.com/TobyMeehan/OAuthConnector/wiki/Objective-Class) instance you want to delete.

```cs
var objective = scoreboard.Objectives.Single(o => o.Name == "bar"); // Use LINQ to get the 'bar' objective
await objective.DeleteAsync();
```

To get an objective when you have a name or ID, but not a reference, you can use LINQ to filter the list of objectives and find the one you want.

### Set a User's Score

To set the score for the signed in user, use the `SetScoreAsync` method on the [`Objective`](https://github.com/TobyMeehan/OAuthConnector/wiki/Objective-Class) you want the new score to be set under. If the user did not previously have a score for that objective, it is added automatically.

```cs
int score = 420;
var objective = scoreboard.Objectives.Single(o => o.Name == "bar"); // Use LINQ to get the 'bar' objective
await objective.SetScoreAsync(score);
```

### Reacting to Changes

When you set a user's score, or delete an objective from the [`Objective`](https://github.com/TobyMeehan/OAuthConnector/wiki/Objective-Class), its parent scoreboard is not notified. If you need the most up to date scoreboard immediately after you have changed an objective, call `GetScoreboardAsync` again to populate it with your new changes.

```cs
// after DeleteAsync() or SetScoreAsync() have been called
scoreboard = await OAuthClient.Application.GetScoreboardAsync();
```