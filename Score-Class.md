**Namespace:** `OAuth.Models`

> Class representing a scoreboard score.

```cs
public class Score
```

Note that this class does not inherit [`EntityBase`](https://github.com/TobyMeehan/OAuthConnector/wiki/EntityBase-Class). This is an oversight on my part but luckily I can't see many use cases where a score object needs to be compared with anything else.

## Properties

- ### Objective ([`Objective`](https://github.com/TobyMeehan/OAuthConnector/wiki/Objective-Class))
> Objective the score belongs to.
```cs
public Objective Objective { get; private set; }
```

- ### User ([`User`](https://github.com/TobyMeehan/OAuthConnector/wiki/User-Class))
> The user associated with the score.
```cs
public User User { get; private set; }
```

- ### Value (`int`)
> The value of the score.
```cs
public int Value { get; private set; }
```