**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.EntityBase`](https://github.com/TobyMeehan/OAuthConnector/wiki/EntityBase-Class)

> Class representing a scoreboard objective.

```cs
public class Objective : EntityBase
```

Note that when setting a score, or deleting an objective using this class, any parent scoreboard object is not notified, so if you have a scoreboard instance that you'd like to keep up to date, make sure to reset it, using [`Application.GetScoreboardAsync()`](https://github.com/TobyMeehan/OAuthConnector/wiki/Application-Class), which will populate the scoreboard with the most recent data.

## Properties

- ### Name (`string`)
> Name of the objective.
```cs
public string Name { get; private set; }
```

## Methods

- ### SetScoreAsync(int) (`Task`)
> Updates the user's score for this objective. This will not update any parent scoreboard object.
```cs
public async Task SetScoreAsync(int score)
```

- ### DeleteAsync() (`Task`)
> Deletes this objective. This will not update any parent scoreboard object.
```cs
public async Task DeleteAsync()
```

This method only deletes the objective from the database. Nothing is changed in any local instances of the scoreboard, or the `Objective` instance it is called from.