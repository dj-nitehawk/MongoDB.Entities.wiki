### The 'Date' Type
there's a special `Date` type that you can use to store date/time values in mongodb instead of the regular **System.DateTime** type. the benefits of using it would be:
- preserves date/time precision
- can query using ticks
- can extend it by inheriting
- implicitly assignable to and from _System.DateTime_
##### Example:
```csharp
// define the entity
    public class Book : Entity
    {
        public string Title { get; set; }
        public Date PublishedOn { get; set; }
    }

// save the entity
    new Book
    {
        Title = "The Power Of Now",
        PublishedOn = DateTime.UtcNow
    }
    .Save();

// query with ticks
    var book = DB.Find<Book>()
                 .Match(b => b.PublishedOn.Ticks < DateTime.UtcNow.Ticks)
                 .Execute()
                 .FirstOrDefault();;

// query with DateTime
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

***
page under construction...

check back soon!

***

