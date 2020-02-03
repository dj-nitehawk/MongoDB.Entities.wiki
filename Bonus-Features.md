### The 'Date' Type
there's a special `Date` type that you can use to store date/time values in mongodb instead of the regular **System.DateTime** type. the benefits of using it would be:
- preserves date/time precision
- can query using ticks
- can extend it by inheriting
- implicitly assignable to and from _System.DateTime_
#### Examples:
```csharp
// define the entity
    public class Book : Entity
    {
        public Date PublishedOn { get; set; }
    }

// save the entity
    new Book
    {
        PublishedOn = DateTime.UtcNow
    }
    .Save();

// query with 'Ticks'
    var book = DB.Find<Book>()
                 .Match(b => b.PublishedOn.Ticks < DateTime.UtcNow.Ticks)
                 .Execute()
                 .FirstOrDefault();;

// query with 'DateTime'
    var book = DB.Find<Book>()
                 .Match(b => b.PublishedOn.DateTime < DateTime.UtcNow)
                 .Execute()
                 .FirstOrDefault();;

// assign to 'DateTime' from 'Date'
    DateTime dt = book.PublishedOn;

// assign from 'DateTime' to 'Date'
    Date date = dt;

// set/change value with 'Ticks'
    date.Ticks = DateTime.UtcNow.Ticks;

// set/change value with 'DateTime'
    date.DateTime = DateTime.UtcNow;
```

### The 'Prop' Class
this static class has several handy methods for getting string property paths from lambda expressions. which can help to eliminate all magic strings from your code during advanced scenarios.

#### Prop.Dotted()
returns the full dotted path for a given expression.
> Authors[0].Books[0].Title > Authors.Books.Title
```csharp
    var path = Prop.Dotted<Book>(b => b.Authors[0].Books[0].Title);
```

#### Prop.PosFiltered()
returns a path with filtered positional identifiers $[x] for a given expression.
> Authors[0].Name > Authors.$[a].Name

> Authors[1].Age > Authors.$[b].Age

> Authors[2].Books[3].Title > Authors.$[c].Books.$[d].Title

index positions start from [0] which is converted to $[a] and so on.


***
page under construction...

check back soon!

***

