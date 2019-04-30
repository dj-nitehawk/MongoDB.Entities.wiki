## Entities

#### Creating entities:

create your entities by inheriting the `Entity` base class.

```csharp
    public class Book : Entity
    {
        public string Title { get; set; }
    }
```
#### Ignoring properties:

if there are properties of entities you don't want persisted to mongodb, simply use the `IgnoreAttribute` 
```csharp
    public class Book : Entity
    {
        [Ignore]
        public string SomeProperty { get; set; }
    }
```

#### Saving entities:

call `Save()` on any entity to save the changes. new entities are automatically assigned an `ID` when they are persisted to the database.

```csharp
    var book = new Book { Title = "The Power Of Now" }; 
    book.Save();
```

#### Embedding entities as documents:

to store an unlinked copy of an entity,  call the `ToDocument()` method. doing so will store an independant duplicate of the original entity that has no relationship to the original entity.

```csharp
    book.Author = author.ToDocument();
    book.OtherAuthors = (new Author[] { author2, author3 }).ToDocuments();
```

#### Deleting entities:

```csharp
    book.OtherAuthors.DeleteAll()
    book.Delete();
```

to delete entities in bulk, use a lambda expression as follows:

```csharp
    DB.Delete<Book>(b => b.Title.Contains("Trump"));
```