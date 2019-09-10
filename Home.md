This library simplifies access to mongodb by abstracting away the C# mongodb driver and providing some additional features on top of it. The API is clean and intuitive resulting in less lines of code that is more readable/ human friendly than driver code.

### Advantages:
- Never have to deal with `ObjectIds` or `BsonDocuments`. 
- Everything is type safe. No magic strings needed.
- Built-in support for `One-To-One`, `One-To-Many` and `Many-To-Many` relationships.
- Query data using LINQ, lambda expressions, filters and fluent aggregations.
- Sorting, paging and projecting is made convenient.
- Simple data migration framework similar to EntityFramework.
- Programatically define indexes.
- Full text search with text indexes.
- Multi-document transaction support.
- Easy bulk operations.
- Update with aggregation pipeline stages.
- Start a GeoNear aggregation pipeline.
- Use `decimal` type properties without attributes.
- Supported project types: .Net Standard 2 | .Net Core | ASP.Net Core

Check the **wiki pages** on the right in order to get started...