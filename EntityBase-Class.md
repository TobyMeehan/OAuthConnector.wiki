**Namespace:** `OAuth.Models`
> Base class representing an entity.
```cs
public abstract class EntityBase
```

The `EntityBase` class is used to represent entities, which essentially correspond to database records. It is possible to use different API endpoints, or the same endpoint at different times, to get the same entity, however this entity will be represented as a different object instance, so comparing to an entity with the exact same origin (ID) will come out false. This class addresses this by overriding the the `Equals` method, and `==` operator to compare IDs. Since IDs are unique universally across the entire database, not just within tables, this means if two objects which inherit `EntityBase` have the same ID, they **must** represent the same entity, and therefore comparing them will return true.

## Properties

- ### Id (`string`)
> Internal ID of the entity.
```cs
public string Id { get; protected set; }
```