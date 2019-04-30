data can be queried using LINQ or lambda expressions. most LINQ operations are available. see the mongodb [c# driver linq documentation](http://mongodb.github.io/mongo-csharp-driver/2.7/reference/driver/crud/linq/) for more details.

#### Entity collections:

```csharp
    var author = (from a in DB.Collection<Author>()
                  where a.Name.Contains("Eckhart")
                  select a).FirstOrDefault();
```

#### Reference collections:

```csharp
    var authors = (from a in book.Authors.Collection()
                   select a).ToArray();
```

#### Shortcut for collections:

```csharp
    var authorsQueryable = from a in author.Collection()
                           select a;
```

the `.Collection()` method of entities and references return an `IQueryable` which you can write queries against.
