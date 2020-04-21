**Namespace:** `OAuth.Models`

> Class representing a scoreboard score.

```cs
public class Score
```

Note that this class does not inherit `EntityBase`. This is an oversight on my part but luckily I can't see many use cases where a score object needs to be compared with anything else.

## Properties

- ### Objective (`Objective`)
> Objective the score belongs to.
```cs
public Objective Objective { get; private set; }
```

- ### User (`User`)
> The user associated with the score.
```cs
public User User { get; private set; }
```

- ### Value (`int`)
> The value of the score.
```cs
public int Value { get; private set; }
```