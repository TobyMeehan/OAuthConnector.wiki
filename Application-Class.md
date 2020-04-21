**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.EntityBase`](https://github.com/TobyMeehan/OAuthConnector/wiki/EntityBase-Class)

> Class representing an OAuth application.

```cs
public class Application : EntityBase
```

## Properties

- ### Name (`string`)
> The name of the application.
```cs
public string Name { get; private set; }
```

## Methods

- ### GetScoreboardAsync() ([`Task<Scoreboard>`](https://github.com/TobyMeehan/OAuthConnector/wiki/Scoreboard-Class))
> Gets the scoreboard for the application.
```cs
public async Task<Scoreboard> GetScoreboardAsync()
```