This library simplifies access to mongodb by abstracting away the C# mongodb driver and providing some additional features on top of it. The API is clean and intuitive resulting in less lines of code that is more readable/ human friendly than driver code.

### Advantages:
- Never have to deal with `ObjectIds` or `BsonDocuments`. 
- Everything is type safe. No magic strings needed.
- Model your entities in either **Document/NoSQL** stye or **Relational/SQL** style or a mix of both.
- Built-in automatic support for `One-To-One`, `One-To-Many` and `Many-To-Many` relationships.
- Data can be queried using either LINQ, lambda expressions or filters.
- Sorting, paging and projecting is convenient.
- Programatically define indexes.
- Full text search with text indexes.
- Supports `decimal` type without attributes.
- Supports both `ASP.Net Core` and `.Net Core` applications.

Check the **wiki pages** on the right in order to get started...