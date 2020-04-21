**Namespace:** `OAuth.Models`

**Inherits:** [`OAuth.Models.EntityBase`](https://github.com/TobyMeehan/OAuthConnector/wiki/EntityBase-Class)

> Class representing a download.

```cs
public class Download : EntityBase
```

This class, as with all download functionality in the library currently, is fairly limited. This is because I am planning an upgrade to the download system which will introduce breaking changes to most parts of it, and I don't want to commit to something now, then have to completely change it later.

## Properties

- ### Title (`string`)
> Title of the download.
```cs
public string Title { get; private set; }
```

- ### ShortDescription (`string`)
> Short description of the download.
```cs
public string ShortDescription { get; private set; }
```

- ### LongDescription (`string`)
> Long description of the download.
```cs
public string LongDescription { get; private set; }
```