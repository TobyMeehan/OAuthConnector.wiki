**Namespace:** `OAuth.Models`

> Class representing an application scoreboard.

```cs
public class Scoreboard
```

## Properties

- ### Objectives ([`IReadOnlyList<Objective>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Objective-Class))
> All the objectives in the scoreboard.
```cs
public IReadOnlyList<Objective> Objectives { get; }
```

- ### Scores ([`IReadOnlyList<Score>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Score-Class))
> The scores for each objective and user.
```cs
public IReadOnlyList<Score> Scores { get; }
```

## Methods

- ### CreateObjectiveAsync(string) (`Task`)
> Creates a new objective with the specified name.
```cs
public async Task CreateObjectiveAsync(string name)
```